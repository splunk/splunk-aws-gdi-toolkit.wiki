# Multi-Account CloudTrail

[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) is a service designed to track and log events made in AWS accounts.  It can be helpful from a security perspective to help monitor for unwanted or unauthorized access, a compliance perspective to monitor for inappropriate changes, and an operational perspective to troubleshoot AWS-based issues.

## CloudTrail Data Ingestion Overview

Using this toolkit, an Organization-wide Trail is created, with events being sent to a single S3 bucket.  From there, a Lambda function is invoked to retrieve the events from the S3 bucket, uncompress them, format them appropriatly for Splunk, then send the events to a Kinesis Data Firehose.  Kinesis Data Firehose forwards the events to Splunk over the HTTP Event Collector (HEC).

```mermaid
graph TB;
	subgraph AWS Security Account
	orgTrail[Organizational-level CloudTrail Trail];
	end
	subgraph AWS Log Archive Account
	s3Bucket[(CloudTrail S3 Bucket)]
	sqs[SQS Queue]
	lambda[Lambda Function]
	kdf[Kinesis Data Firehose]
	s3Bucket-->sqs
	sqs-->lambda
	lambda-->sqs
	s3Bucket-->lambda
	lambda-->kdf
	end
	splunk[Splunk]
	orgTrail-->s3Bucket
	kdf-->splunk
```


