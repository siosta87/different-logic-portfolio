# DL-001 Customer Intake Automation

## Business problem

Reviewing every inquiry by hand makes it easy to miss a lead or delay a response.

## Solution

Customer Intake V2 qualifies new inquiries by budget, logs each submission in Google Sheets, and sends a Gmail reply for the outcome.

## Technical architecture

An n8n form captures the inquiry. A numeric IF condition routes budgets of 500 or more to Leads and lower budgets to Unqualified Leads. Each Sheets append is followed by a Gmail reply that reads the recipient directly from the intake form. The manual trigger and Edit Fields sit on a separate practice path.

## Workflow steps

### Node 1 · Manual trigger

Starts a run from the editor when an operator chooses to run it.

- Inputs: No upstream step in this capture.
- Outputs: main output 1 → Edit Fields
- Preserved configuration: `{}`

### Node 2 · Edit Fields

Prepares or reshapes values for the nodes that receive them.

- Inputs: Manual trigger (main output 1)
- Outputs: No downstream step in this capture.
- Preserved configuration: `{}`

### Node 3 · Check the budget

Routes budgets of 500 or more to the qualified path.

- Inputs: Receive intake form (main output 1)
- Outputs: True → Append qualified lead, False → Append unqualified lead
- Preserved configuration: `{"conditions": {"combinator": "and", "options": {"caseSensitive": true, "typeValidation": "strict"}}}`

### Node 4 · Receive intake form

Collects a customer name, business, numeric budget, and email address.

- Inputs: No upstream step in this capture.
- Outputs: main output 1 → Check the budget
- Preserved configuration: `{}`

### Node 5 · Append unqualified lead

Adds a row to the Unqualified Leads tab.

- Inputs: Check the budget (False)
- Outputs: main output 1 → Send unqualified reply
- Preserved configuration: `{"operation": "append", "columns": {"mappingMode": "defineBelow"}}`

### Node 6 · Send qualified reply

Sends the branch-specific reply to the address from the original form.

- Inputs: Append qualified lead (main output 1)
- Outputs: No downstream step in this capture.
- Preserved configuration: `{}`

### Node 7 · Send unqualified reply

Sends the branch-specific reply to the address from the original form.

- Inputs: Append unqualified lead (main output 1)
- Outputs: No downstream step in this capture.
- Preserved configuration: `{}`

### Node 8 · Append qualified lead

Adds a row to the Leads tab.

- Inputs: Check the budget (True)
- Outputs: main output 1 → Send qualified reply
- Preserved configuration: `{"operation": "append", "columns": {"mappingMode": "defineBelow"}}`

## Skills demonstrated

- Form input and numeric validation
- Conditional branching
- Google Sheets column mapping
- Cross-node expressions in n8n
- Gmail follow-up automation

## Evidence verified

- The stored published V2 contains eight nodes and six connections.
- Two saved webhook runs for the published revision reached the expected Sheets and Gmail nodes, one per branch.
- Both destination tabs and their headers were checked in Google Sheets.

## Pending tests

- Confirm Gmail replies arrived in the recipients’ inboxes.
- Test the exact budget boundary and service failure handling in a test copy.

## Business value

The workflow moves each inquiry into the right follow-up queue and replies without a manual step. The owner can spend more time on leads that meet the budget and still give other inquiries a response.

## Troubleshooting

### The IF node rejected a numeric-looking budget

Earlier runs failed because a budget arrived as text under strict numeric validation. V2 uses a number field on the intake form. If the issue returns, check the value type entering IF and confirm that the comparison is numeric.

### Keep the email address available after the Sheets append

V2 reads the Gmail recipient directly from the original form. If a reply fails, inspect the Gmail recipient expression and check the form output for that execution. Inspect the Sheets row before retrying so a second append does not create a duplicate.

### Map the budget to the exact sheet header

The qualified mapping in the published configuration contains a trailing space in the budget column key. If a budget or status is missing, refresh the Sheets node’s column list and compare each mapped key with the actual header before testing a copy.

