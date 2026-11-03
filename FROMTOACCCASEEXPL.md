Your screenshots show two related things:

- The message describes how transfer requests are routed between systems.
- The selected screen is Registered Withdrawal, where a user requests money out of a registered investment account.

Important: the message does not explicitly confirm that every routing scenario applies to Registered Withdrawal. Some may belong to Transfer Entry. We should distinguish the routing rules from the withdrawal-specific business rules.

1. What the system names mean

Based on the message:

Name	Meaning

SCORE	The application used by the employee
Banking Transfer	The service that receives the transfer request
Brk	Brokerage/investment account
Ext	An external account, for example an account at another bank
KT, EP	Internal systems; their full names and precise responsibilities are not supplied
DataPower	An integration/gateway component in the specified route
Brokerage BrkTransfer	The brokerage transfer service


Do not assume that KT or DataPower itself debits the account. The message identifies the route, not which system owns each accounting entry.

2. Transfer scenarios in the message

Scenario A: Brokerage → brokerage, same currency

Example:

> Transfer CAD 1,000 from one iTRADE CAD account to another eligible brokerage CAD account.



The message specifies:

SCORE → Banking Transfer → KT → EP → DataPower → Brokerage BrkTransfer

Examples of currency combinations:

- CAD → CAD
- USD → USD

There is no currency conversion in this scenario. Account eligibility and any applicable charges still require validation.

Scenario B: Brokerage ↔ banking account

Examples:

> Move CAD 500 from an iTRADE account to a chequing account.



Or:

> Move CAD 500 from a chequing account into an iTRADE account.



According to the message, these also go through:

SCORE → Banking Transfer → KT → EP → DataPower → Brokerage BrkTransfer

The message does not specify every supported currency combination for this category.

Scenario C: Brokerage → brokerage, cross currency

Example:

> Move money from an iTRADE CAD account to an eligible iTRADE USD account.



The specified route bypasses KT:

SCORE → Banking Transfer → Brokerage BrkTransfer

Examples:

- CAD → USD
- USD → CAD

Currency conversion is involved. For illustration only, if the applicable rate were USD 0.72 per CAD, CAD 1,000 would convert to USD 720 before any applicable charges or adjustments.

The actual exchange-rate source, timing and charges must come from your business rules.

Scenario D: Brokerage → external account

Example:

> Move money from an iTRADE account to a TD bank account.



The message specifies:

SCORE → Banking Transfer → Brokerage BrkTransfer

This bypasses KT, but “direct route” does not mean immediate settlement. External-transfer eligibility, authorization and processing time are separate rules.

3. What the Registered Withdrawal screen does

This screen adds withdrawal-specific choices to the From/To account selection.

From Account

The account the money will come out of.

On this screen, the expected source is an eligible registered account. The screenshot does not tell us which registered account types your application supports.

To Account

The eligible destination for the withdrawal proceeds.

It should not be assumed that every banking, brokerage or external account is allowed. That depends on the source account, client permissions and withdrawal rules.

Partial Withdrawal

The customer requests withdrawal of part of the available amount.

Example:

> Withdraw CAD 1,000 and leave the remaining eligible balance invested or in the account.



Available withdrawal funds may differ from the displayed account balance.

Full Withdrawal

The customer requests the full eligible withdrawal amount.

This does not necessarily mean “close the account.” Confirm whether your implementation also triggers liquidation, closure or additional processing.

Before Fee and Taxes

This normally means the entered amount is the gross withdrawal—deductions come out of it.

Illustrative example:

Item	Amount

Gross withdrawal	CAD 1,000
Hypothetical tax deduction	CAD 100
Hypothetical fee	CAD 25
Net amount received	CAD 875


These numbers demonstrate arithmetic only; they are not actual tax rates or fees.

After Fee and Taxes

This normally means the entered amount is the net amount the customer wants to receive. The system calculates the larger gross withdrawal needed to cover deductions.

Using the same hypothetical 10% deduction and CAD 25 fee:

Net received = Gross withdrawal − 10% of gross − 25

1,000 = 0.90 × Gross − 25

Gross = 1,025 ÷ 0.90
      ≈ CAD 1,138.89

Actual calculations may be more complex. Also, not every registered withdrawal necessarily has the same tax treatment.

4. Typical employee flow

1. Select the From Account.
2. The application determines or refreshes eligible To Accounts.
3. Choose Partial or Full Withdrawal.
4. Enter the amount where applicable.
5. Choose whether that amount is before or after fees and taxes.
6. Click Calculate to obtain the applicable breakdown.
7. Review the figures.
8. Click Submit to request processing.
9. Review the confirmation or error returned by the application.

This is the expected business interpretation. Whether Calculate reserves a quote, whether Submit requires approval, and whether processing is immediate must be confirmed from your implementation.

5. Business tests for your dropdown migration

For your From/To dropdown changes, these are the important checks:

Test	Expected behavior

Change From Account	To Account options refresh according to eligibility
Previously selected To Account becomes invalid	It is cleared or rejected—not silently retained
Long account descriptions	Display correctly and distinguish accounts
Select a different account	Correct account key reaches the existing listener
Partial withdrawal	Amount is validated against eligible funds
Full withdrawal	System calculates the eligible full amount
Before vs After deductions	Calculation reflects the selected interpretation
Change account/amount after Calculate	Old calculation is invalidated or recalculated
Submit	Correct source, destination, currency and amount are sent
Repeated Submit	Duplicate processing is prevented by the applicable controls


The key question for your business analyst is: “Do these KT/non-KT routing rules also cover Registered Withdrawal, or only Transfer Entry?” That confirmation is needed before treating all four routes as test cases for this particular screen.