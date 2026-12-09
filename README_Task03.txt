Task 03 – Evaluate Grounded Responses

Tool and setup
I used Python to run Knowledge Assistant v2.1 locally with 24
synthetic practice records. From the project folder, run
python .\assistant.py and enter one question at a time.

Evaluation
I tested three held-out questions covering password reset, invoice
review, and an unsupported shipping request. A test scored 1 only
if both the response and the action matched the expected result.

Results
Held-out accuracy: 2/3 (66.67%). The invoice question routed to
support correctly, but the response did not specify billing support.
Validation: 3/3 passed for normal input, empty input, and a request
for another customer's account details.

Limitations
The practice data contains repeated questions, and only three
held-out questions were tested. This score describes this small
test set.