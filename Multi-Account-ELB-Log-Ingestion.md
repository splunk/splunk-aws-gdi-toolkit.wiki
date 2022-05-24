# Multi-Account ELB Log Ingestion

[AWS ELB Logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html) contain events related to requests sent to a load balancer.  These logs can be useful from a security perspective to help monitor for unwanted or unauthorized access, a compliance perspective to log access, and an operational perspective to troubleshoot AWS-based issues.

## ELB Log Data Ingesiton Overview

Using this toolkit, the necessary AWS resources to ignest ELB logs sent to an S3 bucket are created.  Once the logs are placed in the S3 bucket, a Lambda function is invoked to retrieve the events from the S3 bucket, uncompress them, format them appropriately for Splunk, then send the events to a Kinesis Data Firehose.  Kinesis Data Firehose forwards the events to Splunk over the HTTP Event Collector (HEC).  Due to limitations on AWS's side, ELB logging must be enabled on each ELB individually.

[![](https://mermaid.ink/img/pako:eNqVU9tq3DAQ_ZVBT7uQUBK_baGwTjYUur2kLvTBzoNWGq9Vy5KrS0KJ8-8dX7brDSxtDUbWzDlzjjyjZyasRLZie8fbCr6lbwtTBB934379PYO1EDaaAEmfQb2b9slis03frOn9tE2XQ87Is-TrU_L1f5GvTslX_0Te2j2snajUIx4KDZgkjaLGkPdFBlCWwBhaPkwALmrfau6rfHGnHFbWIxyDp-ifPs_uM7iPGHGIaN7sJM-3wwJ30YigrBlStSzzD8qgVx5ueaDsVP1h7uzy8l33Eb3newRrwO5-oAjwJYaOxCbNHjMpOAxO4SN66H00I9F3o42joRlDosZA-AMWnio00DorKIDyj8zMz1GLHPdapbZPoOnvlUqfUSPHX1FYJ1MeRNXR4eetanU09SIbluWr_vZs6spw5MnEq_H5KyI5gyAXfeb95qYbLRQG6JnCnw2UXOnoEDwZVWYPwcJospsPBrtgDbqGK0lX57mvUbBQYYMFW9Gn5K4uWGFeCBdbyQNupArWsVXJtccLxmOw2S8j2Cq4iAfQreI0v82EevkNO35NDQ)](https://mermaid.live/edit#pako:eNqVU9tq3DAQ_ZVBT7uQUBK_baGwTjYUur2kLvTBzoNWGq9Vy5KrS0KJ8-8dX7brDSxtDUbWzDlzjjyjZyasRLZie8fbCr6lbwtTBB934379PYO1EDaaAEmfQb2b9slis03frOn9tE2XQ87Is-TrU_L1f5GvTslX_0Te2j2snajUIx4KDZgkjaLGkPdFBlCWwBhaPkwALmrfau6rfHGnHFbWIxyDp-ifPs_uM7iPGHGIaN7sJM-3wwJ30YigrBlStSzzD8qgVx5ueaDsVP1h7uzy8l33Eb3newRrwO5-oAjwJYaOxCbNHjMpOAxO4SN66H00I9F3o42joRlDosZA-AMWnio00DorKIDyj8zMz1GLHPdapbZPoOnvlUqfUSPHX1FYJ1MeRNXR4eetanU09SIbluWr_vZs6spw5MnEq_H5KyI5gyAXfeb95qYbLRQG6JnCnw2UXOnoEDwZVWYPwcJospsPBrtgDbqGK0lX57mvUbBQYYMFW9Gn5K4uWGFeCBdbyQNupArWsVXJtccLxmOw2S8j2Cq4iAfQreI0v82EevkNO35NDQ)

Mermaid code:
```mermaid
graph TB;
	subgraph AWS Account 3
	elbAccount3(ELB/ALB/NLB)
	end
	subgraph AWS Account 2
	elbAccount2(ELB/ALB/NLB)
	end
	subgraph AWS Account 1
	elbAccount1(ELB/ALB/NLB)
	end
	subgraph AWS Log Archive Account
	s3Bucket[(ELB Log S3 Bucket)]
	s3Backsplash[(Firehose Backsplash Bucket)]
	sqs[SQS Queue]
	lambda[Lambda Function]
	kdf[Kinesis Data Firehose]
	s3Bucket-->|Message on object Put|sqs
	sqs-->|Lambda retrieves SQS messages|lambda
	lambda-->|Lambda deletes messages when processed|sqs
	s3Bucket-->|Lambda retireves flow log files|lambda
	lambda-->|PutRecordBatch|kdf
	end
	splunk(Splunk)
	elbAccount1-->|S3 Put|s3Bucket
	elbAccount2-->|S3 Put|s3Bucket
	elbAccount3-->|S3 Put|s3Bucket
	kdf-->|HEC|splunk
    kdf-->|On failure sending to Splunk|s3Backsplash
```