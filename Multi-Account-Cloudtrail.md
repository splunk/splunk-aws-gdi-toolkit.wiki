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
    s3Backsplash[(Firehose Backsplash Bucket)]
	sqs[SQS Queue]
	lambda[Lambda Function]
	kdf[Kinesis Data Firehose]
	s3Bucket-->|Message on object Put|sqs
	sqs-->|Lambda retrieves SQS messages|lambda
	lambda-->|Lambda deletes messages when processed|sqs
	s3Bucket-->|Lambda retireves CloudTrail files|lambda
	lambda-->|PutRecordBatch|kdf
	end
	splunk[Splunk]
	orgTrail-->|S3 Put|s3Bucket
	kdf-->|HEC|splunk
    kdf-->|On failure sending to Splunk|s3Backsplash
```

## FAQ
- Why is there no encryption for the SQS queue?  Because [Cloudformation doesn't support SQS-SSE yet](https://github.com/aws-cloudformation/cloudformation-coverage-roadmap/issues/989), and KMS encryption hasn't been build out in the CloudFormation tempates yet.
- Why SQS then Lambda instead of just S3-->Lambda?  For the batching features that the SQS-Lambda integration provides, to reduce Lambda invocations and therefore reduce costs.
- Why not use CloudWatch Logs, then send to Firehose from CloudWatch Logs?  CloudWatch Logs can get expensive and we wanted to keep costs for this solution down.

## Design decisions
- Event driven architecture to only use resources when needed.
- Decouple as much as possible to allow for better scaling and troubleshoot.  This was done by having clear demarcation points inside of the microservices such as CloudTrail-->S3, S3-->SQS, Lambda-->Firehose.