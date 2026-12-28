# Pre-launch QA checklist

**Status — planned tests only.** Use a sandbox and fictional submissions. For this design, analytics and advertising tags remain blocked until the relevant consent is granted.

| Test | Expected GA4 generate_lead events | Expected Floodlight counter fires | Expected new CRM inquiries |
|---|---:|---:|---:|
| Start a form and leave | 0 | 0 | 0 |
| Submit with a required field missing | 0 | 0 | 0 |
| Receive a server error before acceptance | 0 | 0 | 0 |
| Complete one valid submission with consent | 1 | 1 | 1 |
| Double-click submit for one accepted request with consent | 1 | 1 | 1 |
| Refresh the confirmation page after success | 0 additional | 0 additional | 0 additional |
| Complete a valid inquiry with tracking consent denied | 0 | 0 | 1 |

1. Use Tag Assistant to inspect the trigger sequence and consent state. Verify GA4 events in DebugView and inspect the Floodlight request separately.
2. Confirm that URLs, event parameters and tag payloads exclude names, email addresses, phone numbers and free-text answers.
3. Compare with the test CRM record. Record expected and observed counts separately, along with the date, browser and any corrective action.
4. Verify campaign mapping with a fictional source, medium and campaign. Retain only aggregate counts in public evidence.

[Back to the plan](README.md)
