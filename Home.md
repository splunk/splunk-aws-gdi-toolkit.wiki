# Splunk AWS GDI Toolkit

The Splunk AWS GDI Toolkit is a set of resources designed to help organizations easily ingest data of AWS into Splunk to improve visibility, observability, and monitoring from AWS accounts.  The toolkit consists of a series of CloudFormation templates to enable service and get the data from those services into Splunk.  These templates can also serve as a reference or starting point for organizations looking to implement use-cases that the Splunk AWS GDI Toolkit doesn't exactly meet.

The goals of this toolkit are to:
- Augment the [Splunk Cloud Data Manager](https://docs.splunk.com/Documentation/DM/latest/User/About) with CloudFormation templates to enable [pre-requisites for getting data in from single AWS accounts](https://docs.splunk.com/Documentation/DM/latest/User/AWSPrerequisites).
- Follow [AWS best practices]((https://aws.amazon.com/solutions/implementations/aws-landing-zone/)) for getting data in from multiple AWS accounts utilizing [AWS Organizations](https://aws.amazon.com/organizations/).
- Combine the best of [Splunk Cloud Data Manager](https://docs.splunk.com/Documentation/DM/latest/User/About), [Splunk Trumpet](https://github.com/splunk/splunk-aws-project-trumpet), and [Grand Central](https://splunkbase.splunk.com/app/5157/).

PRs are open, and feel free to reach out to me over the [Splunk Usergroups Slack](https://docs.splunk.com/Documentation/Community/current/community/Chat) if you have questions, comments, or concerns!


## Use Case Library
- Send [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html), [ELB Access](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html), [VPC Flow](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) , [AWS Billing Cost and Usage Reports](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html), [Amazon Route 53 resolver query](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logs.html), [S3 Server Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html) logs to Splunk - https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/S3-SQS-Lambda-Firehose-Method
- Send events from a custom sourcetype from S3 buckets to Splunk - https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/S3-SQS-Lambda-Firehose-Method
- Send events from [Amazon GuardDuty](https://aws.amazon.com/guardduty/) and [AWS Security Hub](https://aws.amazon.com/security-hub/) to Splunk - https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/CloudWatch-Events-Firehose-Method
- Send [CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html) to Splunk as either event-style or metric-style data -  https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/CloudWatch-Metrics-Firehose-Method
- Send [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) to Splunk as events - https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/CloudWatchLogs-Firehose-Method
- Send [VPC Flow](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) logs to Splunk without the need for CloudWatch Logs or S3 - https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/VPC-Flow-Logs-Firehose-Method
- Implement SCDM pre-requistes using CloudFormation - https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/Single-AWS-Account-Ingestion-with-SCDM

## Wiki Index
- [Single AWS Account Ingestion with SCDM](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/Single-AWS-Account-Ingestion-with-SCDM)
- [S3-SQS-Lambda-Firehose Method](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/S3-SQS-Lambda-Firehose-Method)
- [CloudWatch-Events-Firehose Method](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/CloudWatch-Events-Firehose-Method)
- [CloudWatch-Metrics-Firehose Method](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/CloudWatch-Metrics-Firehose-Method)
- [Splunk Cloud Data Manager](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/Splunk-Cloud-Data-Manager)

## When to use Splunk Data Manager or Splunk AWS GDI Toolkit

Both the Splunk Cloud Data Manager (SCDM) and the CloudFormation templates in this toolkit can be used to pull in some of the same events form AWS, like CloudTrail events.  The SCDM prioritizes event latency, while the CloudFormation templates here prioritize following AWS best-practices and cost.

[![](https://mermaid.ink/img/pako:eNp9UsFuwjAM_RUrJyaBdu-kTYhu0zQYhzJNG93BakyJ1iZdkgpBy7_PaYEhDpwSPT8_-72kEZmRJCKRW6zWsIjvUp1659H6wTIJB6zJ0vdNgGundD63eTO2BFtTQwfA-CMBRlGrHXplNKCWt8bClM9Q_zKa3MM-KGTG-bmdetLZtolNJ7JB7cEbKJVWpdoRFGZDNjQGNrCQRI9QYNfV6ySTeDZYvjuCONRmqDEnOwRLK95WZ6Hbrwkmhanlk7Flv9iCyirouM4UrFi7snz7rZVTDPc2HRt6jl8Wr_2ETueKzKEpZDUa3R8zOs-L4fbNtOfmL8MIlNkpgN5qG1xeJYZCe1r3cuQnuf-iGIqS2ICS_NhNqgFSwc5KSkXEV4n2JxWp3jOvrjhwepTKGyuiFRaOhgJrb5KtzkTkbU1HUqyQP055YO3_ANP5170)](https://mermaid.live/edit#pako:eNp9UsFuwjAM_RUrJyaBdu-kTYhu0zQYhzJNG93BakyJ1iZdkgpBy7_PaYEhDpwSPT8_-72kEZmRJCKRW6zWsIjvUp1659H6wTIJB6zJ0vdNgGundD63eTO2BFtTQwfA-CMBRlGrHXplNKCWt8bClM9Q_zKa3MM-KGTG-bmdetLZtolNJ7JB7cEbKJVWpdoRFGZDNjQGNrCQRI9QYNfV6ySTeDZYvjuCONRmqDEnOwRLK95WZ6Hbrwkmhanlk7Flv9iCyirouM4UrFi7snz7rZVTDPc2HRt6jl8Wr_2ETueKzKEpZDUa3R8zOs-L4fbNtOfmL8MIlNkpgN5qG1xeJYZCe1r3cuQnuf-iGIqS2ICS_NhNqgFSwc5KSkXEV4n2JxWp3jOvrjhwepTKGyuiFRaOhgJrb5KtzkTkbU1HUqyQP055YO3_ANP5170)

Mermaid code:
```mermaid
graph TD;
	start([Start here])
	usingOrg{Are you using AWS Organization and/or Landing Zones?}
	costOrLtency{Do you want to minimize lowering cost or data latency?}
	SCDM([Use Data Manager, referencing the CloudFormation Templates here for prerequisites])
	sAWSGDITK([Use the CoudFormation Templates here])
	start-->usingOrg
	usingOrg-->|No|costOrLtency
	costOrLtency-->|Minimize latency|SCDM
	costOrLtency-->|Minimize cost|sAWSGDITK
	usingOrg-->|Yes|sAWSGDITK
```