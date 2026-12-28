# Digital measurement | Which inquiries should count?

**David Parra · GA4 and Campaign Manager 360 · Proposed measurement plan**

A buyer clicks an ad, starts a form, corrects an error and submits it. Two weeks later, sales qualifies the inquiry. Which steps should influence budget decisions?

This portfolio exercise uses a fictional B2B website. The specifications and test cases below describe a proposed setup. No live account was configured or tested.

## Define the conversion

I would use the backend record of an accepted inquiry as the source of truth for submissions. Sales would review each distinct lead in the CRM within 14 days. The primary budget metric would be spend divided by qualified leads from the same acquisition cohort.

| User action | Proposed GA4 event | CM360 Floodlight | Purpose |
|---|---|---|---|
| View the offer | page_view | None | Count visits to the landing page |
| Start the form | form_start | None | Locate drop-off before submission |
| Receive confirmation of a new inquiry | generate_lead, marked as a key event | Counter activity for accepted inquiries, standard counting | Measure successful submissions |
| Receive sales qualification | CRM status only in this design | None | Assess quality after follow-up |

I would use one source for form_start to avoid duplication with enhanced measurement. The application should emit a success signal only once per newly accepted inquiry. A button click, validation error or page refresh must never trigger it. Standard Floodlight counting can count repeated fires, so the trigger needs its own duplicate protection.

## Compare attribution rules

Consider one fictional journey. A buyer clicks a display ad on Monday, returns through paid search on Thursday and submits the form that day. Both clicks fall within a proposed 30-day click window.

| Illustrative rule | Display credit | Search credit |
|---|---:|---:|
| First paid click | 1 | 0 |
| Last paid click | 0 | 1 |

The CRM still holds one inquiry. These rules illustrate how credit changes under different assumptions. Actual platform reports depend on eligible touchpoints, attribution settings and consent. I would keep view-through credit separate and never add GA4 and Floodlight totals together.

## Reconcile the reports

I would first align time zones, reporting dates, attribution windows and campaign labels. Then I would compare accepted submissions with consent-eligible analytics events and investigate gaps using the [QA checklist](qa.md). For budget decisions, I would match campaign codes to qualified CRM records internally and keep unmatched records in a separate group.

[See the budget exercise](../../07-performance-marketing/paid-media-optimization/) · [Back to portfolio](../../README.md#portfolio)
