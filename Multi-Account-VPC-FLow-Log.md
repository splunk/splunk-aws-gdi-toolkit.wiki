# Multi-Account VPC Flow Log

[AWS VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) are a logging source, designed to capture network traffic metadata from AWS VPCs, subnets, and/or ENIs.  VPC Flow Logs can be thought of as a combination of netflow and basic firewall logs, in the cloud.  It can be helpful from a security perspective to help monitor for unwanted or unauthorized [network](https://en.wikipedia.org/wiki/NetFlow) access, a compliance perspective to record network traffic, and an operational perspective to troubleshoot networking issues.

## VPC Flow Log Data Ingesiton Overview
Using this toolkit, a flow log is created for each source, with events being sent to a single S3 bucket for the entier Organization.  From there, a Lambda function is invoked to retrieve the events from the S3 bucket, uncompress them, format them appropriately for Splunk, then send the events to a Kinesis Data Firehose.  Kinesis Data Firehose forwards the events to Splunk over the HTTP Event Collector (HEC).

[![](https://mermaid.ink/img/pako:eNqtU01v2zAM_SuETi2QHlrfMmBA0ibYsG5r52E72DkoEh1rtiVPHymGuv99lO0sToFgh80XmeTje08m_cyEkcjmbGd5W8LX5Ztc596F7RAvvqewEMIE7eE6VvatWNfm6d7sri--PdxCDIAiKKxpgDIzoGaNfgbGwurT-8vYhVqepb05pb35T7TJKW3yj7SxaWFFqfZ4kOgxyTKICn12Sp8mMOQvN7kGegjHReXamrsyu1gri6VxCMfkBE-sP12WPqbwGDBgn6l5s5U8u-8PWActvDK6L1WyyD4ojU45uOOeqiP7Zmrw6upt9xGd4zsEo8Fsf6Dw8BB8R2KjZsSMCha9VbhHB9FHMzS6brBxNDTpkFijJ_wBC08lamitEZRA-Udm4ueoRY6jVhG_Xx3Ho-ozauT4Cwpj5ZJ7UXZ0-enE2jroKkv7Y_NqXWM3zaW_8mji1eb9FZGcQZCLWHm3uu0GC8PQx_RnDQVXdbAIjowqvQNvYDDZTReDzViDtuFK0v_4HDly5ktsMGdzepXcVjnL9QvhQiu5x5VU3lg2L3jtcMZ48Cb9pQWbexvwALpTnNa4GVEvvwGubWnC)](https://mermaid.live/edit#pako:eNqtU01v2zAM_SuETi2QHlrfMmBA0ibYsG5r52E72DkoEh1rtiVPHymGuv99lO0sToFgh80XmeTje08m_cyEkcjmbGd5W8LX5Ztc596F7RAvvqewEMIE7eE6VvatWNfm6d7sri--PdxCDIAiKKxpgDIzoGaNfgbGwurT-8vYhVqepb05pb35T7TJKW3yj7SxaWFFqfZ4kOgxyTKICn12Sp8mMOQvN7kGegjHReXamrsyu1gri6VxCMfkBE-sP12WPqbwGDBgn6l5s5U8u-8PWActvDK6L1WyyD4ojU45uOOeqiP7Zmrw6upt9xGd4zsEo8Fsf6Dw8BB8R2KjZsSMCha9VbhHB9FHMzS6brBxNDTpkFijJ_wBC08lamitEZRA-Udm4ueoRY6jVhG_Xx3Ho-ozauT4Cwpj5ZJ7UXZ0-enE2jroKkv7Y_NqXWM3zaW_8mji1eb9FZGcQZCLWHm3uu0GC8PQx_RnDQVXdbAIjowqvQNvYDDZTReDzViDtuFK0v_4HDly5ktsMGdzepXcVjnL9QvhQiu5x5VU3lg2L3jtcMZ48Cb9pQWbexvwALpTnNa4GVEvvwGubWnC)


Mermaid code:
```
graph TB;
	subgraph AWS Account 1
	vpcFlowLog1(VPC Flow Log from VPC, subnet, or ENI)
	end
	subgraph AWS Account 2
	vpcFlowLog2(VPC Flow Log from VPC, subnet, or ENI)
	end
	subgraph AWS Account 3
	vpcFlowLog3(VPC Flow Log from VPC, subnet, or ENI)
	end
	subgraph AWS Log Archive Account
	s3Bucket[(VPC Flow Log S3 Bucket)]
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
	splunk[Splunk]
	vpcFlowLog1-->|S3 Put|s3Bucket
	vpcFlowLog2-->|S3 Put|s3Bucket
	vpcFlowLog3-->|S3 Put|s3Bucket
	kdf-->|HEC|splunk
    kdf-->|On failure sending to Splunk|s3Backsplash
```

## FAQ
- How can I capture events from multiple VPCs, or multiple AWS accounts?
- What sources can flow logs originate from?