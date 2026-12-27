# AWS FinOps: investigating a 17.5% cost allocation gap

A self-directed portfolio project in a personal AWS sandbox. The investigation applies financial reconciliation and audit-trail review to a cloud billing problem: how to identify spend that Finance cannot assign to a team, trace it back to provisioning records, and detect missing cost allocation tags earlier.

[Full technical investigation and supporting evidence](https://github.com/AthertHa-FinOps/aws-finops-cost-allocation-investigation)

## Financial findings

The monthly cost figures come from a constructed Cost and Usage Report (CUR) dataset. They are illustrative, not actual AWS charges.

| Service | Total | Allocated | Unallocated |
| --- | ---: | ---: | ---: |
| EC2 | $220 | $180 | $40 |
| RDS | $60 | $60 | $0 |
| S3 | $35 | $20 | $15 |
| **Total** | **$315** | **$260** | **$55** |

The figures reconcile. The allocation gap is $55 ÷ $315 = **17.5%**, rounded to one decimal place. At the same monthly rate, $660 a year would remain unallocated. That is a scenario projection, not realised savings.

## Investigation and root cause

- Used Athena and CUR-shaped data to isolate records missing the required `Environment`, `Project` and `Owner` tags.
- Compared a captured CloudTrail provisioning event with the EC2 console. The required tags were absent from the launch request. The root-account session also lacked a traceable team identity.
- Queried the scenario S3 data in Athena and found partially tagged records.

The EC2 provisioning records are genuine sandbox evidence. The monetary amounts attached to them are synthetic, and the S3 resources are fictional. The linked technical report labels captured evidence, executed queries and illustrative results separately.

## Control design and testing

The historical sandbox prototype connected CloudTrail events to an EventBridge rule and a Lambda function that checked tags and produced a structured alert. A captured Lambda test detected the three missing EC2 tags.

Testing uncovered three issues: the S3 validation occurred too early in the historical tagging workflow, its parser used the wrong field casing, and the EventBridge rule was deployed in a different region from the investigated resource. These findings informed a corrected design. The sandbox deployment was not updated after access ended.

The recommended approach is to detect gaps, identify owners and approved exceptions, then introduce scoped preventive controls. Automatically guessing ownership would compromise the chargeback data.

## Skills demonstrated

Financial and data reconciliation, SQL analysis, CloudTrail forensic review, root-cause analysis, event-driven controls, QA and audit documentation.

The work draws on more than 12 years in regulated business operations, where contract and financial records had to reconcile before transactions could close. It is a portfolio exercise, not a production or client deployment. Slack delivery, live redeployment and sustained compliance measurements remain open.
