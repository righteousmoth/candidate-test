# Code Review Exercise — Candidate Copy

**Role:** Full-Stack Developer
**Format:** We'll look at three excerpts from a Go service together and talk through them. This is a *review*, not a quiz — read each one, tell us what it does, and tell us anything that concerns you or that you'd raise in a pull request. There may or may not be issues in any given excerpt; we're interested in how you reason, not in catching you out. Think out loud.

---

## About the system

This is the backend of a **financial reconciliation tool**. Finance users upload a bank statement and a cash-book (internal ledger) for a given date, and the system matches transactions between the two sides so that anything unmatched can be investigated.

The flow these excerpts come from:

1. A statement file (CSV) is uploaded. Each row is split into columns and passed through a chain of **filters** and **transformers** before becoming a transaction. *(Example 1)*
2. Accounts hold dated **balances** and **transactions**; the system looks these up when preparing a reconciliation. *(Example 2)*
3. A **reconciliation** pairs two accounts for a date, after validating some business rules. *(Example 3)*

The language is **Go**. Money is represented with `decimal.Decimal` (a fixed-point decimal type), never floats.

---

## Example 1 — Statement filters & transformers

**Where this lives:** the statement-import pipeline. After a CSV row is split into `[]string` (one entry per column), the importer runs a chain of *filter functions* (decide whether to drop the row) and *transform functions* (clean a value in place). Each function below is a **factory**: it takes configuration (e.g. which column) and returns the actual filter/transform closure.

**Supporting type definitions:**

```go
// Returns true if the row should be DROPPED.
type FilterFunction func([]string) (bool, error)

// Returns the (possibly modified) row.
type TransformFunction func([]string) ([]string, error)
```

**The code:**

```go
func BlankLineFilterer(accountIdentifierPosition int, currencyPosition int, datePosition int, amountPosition int, narrative1Position int) filesource.FilterFunction {
	return func(data []string) (bool, error) {
		if data[accountIdentifierPosition] == "" && data[currencyPosition] == "" && data[datePosition] == "" && data[amountPosition] == "" && data[narrative1Position] == "" {
			return true, nil
		}
		return false, nil
	}
}

func AccountingNegativeTransformer(position int) filesource.TransformFunction {
	return func(data []string) ([]string, error) {
		if !strings.Contains(data[position], "(") && !strings.Contains(data[position], ")") {
			return data, nil
		}
		data[position] = strings.Replace(strings.Replace(data[position], "(", "-", 1), ")", "", -1)
		return data, nil
	}
}

func AccountingRemoveComma(position int) filesource.TransformFunction {
	return func(data []string) ([]string, error) {
		if !strings.Contains(data[position], ",") {
			return data, nil
		}
		data[position] = strings.Replace(data[position], ",", "", -1)
		return data, nil
	}
}

// A generic filter function that checks if a specific column matches a given identifier.
func SingleColumnFilterer(column int, identifier string) filesource.FilterFunction {
	return func(data []string) (bool, error) {
		if len(data) < column+1 {
			return true, nil
		}
		if data[column] != identifier {
			return true, nil
		}
		return false, nil
	}
}
```

**Questions:**

1. Explain what each of these four functions does, and how they'd be used together when importing a bank statement CSV.
2. `BlankLineFilterer` and `SingleColumnFilterer` both return `true` to mean "drop this row" — but they handle a short or malformed row very differently. What's the difference, and what actually happens at runtime for each if a row has fewer columns than expected?
3. Trace the value `(1,234)` through both `AccountingNegativeTransformer` and `AccountingRemoveComma`. Does the final result depend on which transformer runs first? Now consider a European-format amount like `1.234,50` — what would these transformers do to it?
4. How would you make this set of functions robust against malformed input rows? Sketch your approach.

---

## Example 2 — Account balance lookups

**Where this lives:** the `Account` domain type. An account holds a slice of dated `Balance` records and a slice of `Transaction`s. These methods are used when building a reconciliation — to find the balance on a date and to sum transaction movements.

**Supporting type definitions:**

```go
type Balance struct {
	AccountID uint64
	Date      time.Time
	Balance   decimal.Decimal
}

type Account struct {
	ID           uint64
	Name         string
	Transactions []Transaction
	Balances     []Balance
	// ... other fields omitted
}
```

**The code:**

```go
func (a *Account) GetBalance(date time.Time) (decimal.Decimal, error) {
	for _, balance := range a.Balances {
		if balance.Date == date {
			return balance.Balance, nil
		}
	}
	return decimal.Zero, errors.New("balance not found")
}

func (a *Account) GetClosestBalanceOnOrBefore(date time.Time) (Balance, error) {
	var closest Balance
	found := false

	for _, balance := range a.Balances {
		if !balance.Date.After(date) {
			if !found || balance.Date.After(closest.Date) {
				closest = balance
				found = true
			}
		}
	}

	if !found {
		return Balance{}, fmt.Errorf("no balance found on or before %s", date)
	}
	return closest, nil
}

// GetTransactionValueInRange sums all transaction amounts where the transaction date is after startDate
// and on or before endDate (exclusive start, inclusive end).
func (a *Account) GetTransactionValueInRange(startDate, endDate time.Time) decimal.Decimal {
	transactionValue := decimal.Zero
	for _, transaction := range a.Transactions {
		if transaction.Date.After(startDate) && !transaction.Date.After(endDate) {
			transactionValue = transactionValue.Add(transaction.Amount)
		}
	}
	return transactionValue
}
```

**Questions:**

1. Describe what each method returns. What's the difference between `GetBalance` and `GetClosestBalanceOnOrBefore`?
2. `GetBalance` compares dates with `balance.Date == date`, while `GetClosestBalanceOnOrBefore` uses `.After()`. Is `==` a safe way to compare two `time.Time` values? Can you think of a case where `GetBalance` would fail to find a balance that is, logically, present?
3. The comment on the range method says the start is exclusive and the end inclusive. Read the condition and confirm whether the code matches the comment. What happens to a transaction dated exactly on `startDate`?
4. Each of these scans the whole slice on every call. If an account had two million transactions and these were called inside a loop, what would you change?

---

## Example 3 — Reconciliation constructor & validation

**Where this lives:** the reconciliation domain. A reconciliation pairs an **internal** account (cash-book) with an **external** one (bank) for a date. Account `Type` distinguishes them (internal vs external). This constructor enforces the business rules before a reconciliation can exist.

**Supporting context:** `Account` has fields `Type int`, `Entity string`, `Name string`, `ID uint64`, plus the balance/transaction methods from Example 2. `ReconciliationConfiguration` carries the matching rules and a `TransactionMatchTolerance`.

**The code:**

```go
func NewReconciliation(accountA account.Account, accountB account.Account, date time.Time, recConfig ReconciliationConfiguration) (*Reconciliation, error) {

	// Verify one account is internal and the other external
	if accountA.Type == accountB.Type {
		return &Reconciliation{}, fmt.Errorf("error creating reconciliation: both accounts are the same type")
	}

	// Verify that both accounts belong to the same entity
	if strings.Compare(accountA.Entity, accountB.Entity) != 0 {
		return &Reconciliation{}, fmt.Errorf("error creating reconciliation: accounts belong to different entities")
	}

	// Verify there is a balance for the date on both accounts
	accountABalance, err := accountA.GetBalance(date)
	if err != nil {
		return nil, fmt.Errorf("error creating reconciliation: error getting bank balance for account %s(%d) rec date: %s", accountA.Name, accountA.ID, err)
	}

	accountBBalance, err := accountB.GetBalance(date)
	if err != nil {
		return nil, fmt.Errorf("error creating reconciliation: error getting cashbook balance for account %s(%d) rec date: %s", accountB.Name, accountB.ID, err)
	}

	// Find the most recent balance strictly before the reconciliation date for each account
	accountAPrevBal, errA := accountA.GetClosestBalanceOnOrBefore(date.AddDate(0, 0, -1))
	accountBPrevBal, errB := accountB.GetClosestBalanceOnOrBefore(date.AddDate(0, 0, -1))

	// If previous balances exist, verify that balance movements have corresponding transactions
	if errA == nil {
		if !accountABalance.Equal(accountAPrevBal.Balance) && accountA.GetTransactionValueInRange(accountAPrevBal.Date, date).Equal(decimal.Zero) {
			return nil, fmt.Errorf("error creating reconciliation: bank balance movement for account %s(%d) but no transactions", accountA.Name, accountA.ID)
		}
	}

	if errB == nil {
		if !accountBBalance.Equal(accountBPrevBal.Balance) && accountB.GetTransactionValueInRange(accountBPrevBal.Date, date).Equal(decimal.Zero) {
			return nil, fmt.Errorf("error creating reconciliation: cashbook balance movement for account %s(%d) but no transactions", accountB.Name, accountB.ID)
		}
	}

	return &Reconciliation{
		ID:                        0,
		AccountA:                  accountA,
		AccountB:                  accountB,
		StatementBalanceA:         accountABalance,
		StatementBalanceB:         accountBBalance,
		Date:                      date,
		Matchers:                  recConfig.Matchers,
		MultiMatchers:             recConfig.MultiMatchers,
		Open:                      true,
		TransactionMatchTolerance: recConfig.TransactionMatchTolerance,
		Entity:                    accountA.Entity,
	}, nil
}
```

**Questions:**

1. Walk through the validation rules this constructor enforces before it returns a reconciliation. In business terms, why might each rule exist?
2. Look closely at what the function returns on each error path. Is it consistent across all of them? What does a caller actually receive, and what could go wrong if a caller isn't careful?
3. The entity check is written as `strings.Compare(accountA.Entity, accountB.Entity) != 0`. Is there a simpler, more idiomatic way to write that in Go? Does the current version behave any differently?
4. The "balance moved but no transactions" rule only runs when a previous balance exists. Can you think of a scenario where a transaction set would pass this check but shouldn't — or one the check never looks at?
