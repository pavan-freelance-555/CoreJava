Worked for 27s

Yes. These screenshots provide actual account options, so we can identify candidate account pairs for your business tests.

Important: appearing in the dropdown does not prove a transfer is permitted or that a particular backend route will be used. Confirm eligibility through Calculate/validation and confirm routing through UAT logs. Do not change option values to force an unavailable scenario.

1. What your account lists contain

The screenshots show:

Dropdown	Visible account categories

From	Registered brokerage accounts, including RRSP, Spousal RRSP and TFSA, with CAD labels
To	Brokerage accounts in CAD/USD and other currencies, plus a Royal Bank of Canada CAD account


For example, the From list contains:

Scotia iTRADE – 5470039 – TFSA – CAD

Its visible option value is:

SDBI54700391TFSACAD

Use the displayed account number, type and currency to choose an account. The complete option value is an internal identifier; do not construct or edit it manually.

2. Account pairs for the routing scenarios

The expected routes below come from your colleague’s message—not from the dropdown HTML.

Case 1: Brokerage → brokerage, CAD to CAD

Choose:

Field	Selection

From	Scotia iTRADE – 5470039 – TFSA – CAD
To	Scotia iTRADE – 5480007 – Cash – CAD


Visible values:

From: SDBI54700391TFSACAD
To:   SDBI54800071RegularCAD

Business meaning:

> Withdraw CAD from the registered source account and send the proceeds to an eligible CAD brokerage cash account.



Your colleague’s general same-currency routing rule predicts:

SCORE → Banking Transfer → KT → EP → DataPower → Brokerage BrkTransfer

Confirm that Registered Withdrawal uses this rule. Registered-account processing may have additional routing or restrictions.

Case 2: Brokerage → brokerage, CAD to USD

Choose:

Field	Selection

From	Scotia iTRADE – 5470039 – TFSA – CAD
To	Scotia iTRADE – 5480007 – Cash – USD


Visible values:

From: SDBI54700391TFSACAD
To:   SDBI54800071RegularUSD

Business meaning:

> Withdraw from the CAD source and send proceeds to an eligible USD destination, requiring currency conversion if supported.



Your colleague’s cross-currency routing rule predicts:

SCORE → Banking Transfer → Brokerage BrkTransfer

Check the currency of the entered amount and any conversion quote. Do not assume the screen supports cross-currency registered withdrawals merely because both options exist.

Case 3: Brokerage → external bank

Choose:

Field	Selection

From	Scotia iTRADE – 5470039 – TFSA – CAD
To	Royal Bank of Canada – CAD, as displayed in your To list


Business meaning:

> Withdraw from the registered brokerage account and send the proceeds to the linked external-bank destination.



Your colleague’s external-transfer rule predicts:

SCORE → Banking Transfer → Brokerage BrkTransfer

Royal Bank of Canada is an external-bank candidate, not the internal banking destination needed for the KT banking-transfer scenario.

3. Cases not covered by the supplied options

Required case	Why it is not currently covered

Brokerage → brokerage, USD to USD	No USD From account is visible in the supplied list
Brokerage → brokerage, USD to CAD	Requires a USD From account
Brokerage → internal banking account	No clearly identified internal banking destination is visible
Internal banking → brokerage	No banking From account is visible; likely requires Transfer Entry rather than this withdrawal page


Request eligible UAT accounts for these cases. Do not add fake <option> values or remove eligibility filters.

4. Step-by-step test procedure

Use an approved UAT client and test amount.

1. Open Registered Withdrawal.
2. Select the From account.
3. Wait for the Ajax refresh to finish.
4. Reopen To Account and check that the intended destination is still available.
5. Select the destination.
6. Select Partial Withdrawal.
7. Enter an approved small test amount—for example, 100 only if the account has sufficient eligible funds.
8. Select Before Fee and Taxes.
9. Click Calculate.
10. Check the source, destination, currencies and calculated figures.
11. Submit only if authorized to create the UAT transaction.
12. Record the transaction/reference number and verify the route in logs.

If the destination disappears after choosing From, or Calculate rejects the pair, record that result. It may be a correct eligibility restriction rather than a UI defect.

5. Additional Registered Withdrawal tests

Repeat with approved eligible accounts for:

Test	Check

Before vs After Fee and Taxes	Calculation follows the selected gross/net interpretation
Partial vs Full Withdrawal	Correct amount handling; do not execute Full without approval
RRSP vs TFSA source	Correct account-specific validation/calculation
Change From after choosing To	Invalid previous destination is cleared or rejected
Change amount after Calculate	Stale calculation is not submitted
Long account descriptions	Account number/type/currency remain distinguishable
Ajax refresh	Correct selected account keys survive the update
Insufficient eligible funds	Clear rejection without transaction creation


Your screenshots support three candidate tests: CAD→CAD brokerage, CAD→USD brokerage, and brokerage→external bank. The remaining routing cases need additional eligible test accounts and confirmation that they belong on this Registered Withdrawal page.