# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

<!-- Name all twelve fields, in order, and say which are required. Copy the names from given/signature.json: its "inputs" lists them in order, and "required": true marks a required one. -->
All twelve are required: true, and each is a double:

filing_status "required": true
wages_amt "required": true
taxable_interest_amt "required": true
other_income_amt "required": true
total_income "required": true
agi_amt "required": true
deduction_amt "required": true
deduction_missing "required": true
total_tax_amt "required": true
withholding_amt "required": true
tax_to_agi "required": true
deduction_to_agi "required": true

## Back on success

<!-- The status code (a number, such as 200), and where the score is in the response. The last line of get_score in scoring.py shows where it reads the score. -->

The status code is 200.
The score is the first value under predictions in the response JSON. That is where the last line of get_score reads it (r.json()["predictions"][0]).
The score is yes or no. Call it a score or relative risk indicator, never a finding.

## Back on failure

<!-- What get_score returns when the call is refused, gets a bad request, or gets no answer in time. Name each case and its status code; the description of get_score in scoring.py lists them. -->

In every case below, get_score returns "no score now" (the constant NO_SCORE) and never makes up a score:

Refused: status 401 or 403, for example a wrong or missing token.
Bad request: status 400 or another 4xx, for example a required field left out.
No answer in time: there's no status code, because the call hit the TIMEOUT_SECONDS limit (30 seconds) and the timeout error was caught.
