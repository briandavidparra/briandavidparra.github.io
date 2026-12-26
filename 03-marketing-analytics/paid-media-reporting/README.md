# Weekly paid media reporting | Which campaigns need attention?

**David Parra · Qlik, Excel and PowerPoint**

I presented weekly performance reviews to two regional leadership teams in separate meetings. The question behind each report was which products were falling short of their targets and whether to review the ads, the landing page or both.

> **Confidentiality.** The workflow describes my experience. All figures, targets and channel labels in the example and CSV are fictional. They do not represent client results.

## How I prepared each review

1. **Collect.** I filtered and exported campaign data in Qlik and manually collected metrics from advertising platforms.
2. **Organize.** In Excel, I tracked scheduled posts and themes alongside planned investment, actual spend and conversions by product.
3. **Compare.** I used earlier reporting periods as a reference for each product. I checked lead volume and cost per lead against targets, then reviewed impressions, clicks, click-through rate and cost per click to identify where to investigate.
4. **Recommend.** I presented the findings in PowerPoint. We used the reviews to prioritize campaign adjustments and website changes aimed at generating more inquiries.

## Worked example with synthetic data

Suppose two channels have the same weekly budget and a target cost per lead (CPL) of 50 illustrative currency units. Both meet the target in week one. Which would I review first in week two?

| Week | Channel | Spend | Clicks | Leads | CPL | Click-to-lead rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | A | 1,200 | 300 | 30 | 40 | 10% |
| 2 | A | 1,200 | 300 | 20 | 60 | 6.7% |
| 1 | B | 1,200 | 240 | 24 | 50 | 10% |
| 2 | B | 1,200 | 240 | 30 | 40 | 12.5% |

**Review channel A first.** Spend and clicks held steady, but ten fewer leads pushed CPL 20% above target. I would check form tracking and completion rates by device, then compare the ad promise with the landing page. The figures alone cannot identify the cause.

**Before moving budget**, I would compare how many leads from each channel qualified for sales follow-up. Channel B delivered cheaper leads in week two, but the example contains no qualification data.

[View the synthetic CSV](synthetic-example.csv) · CPL = spend ÷ leads. Click-to-lead rate = leads ÷ clicks, expressed as a percentage.

[Back to portfolio](../../README.md#portfolio)
