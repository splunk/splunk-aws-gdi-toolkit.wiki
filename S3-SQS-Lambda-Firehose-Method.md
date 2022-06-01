# S3 SQS Lambda Firehose Method


## S3-SQS-Lambda-Firehose Method Overview

Many services can send logs to S3 buckets, including internal AWS services such as CloudTrail.  Using this method of taking objects (files) with events from S3, sending object metadata to SQS, using a Lambda function to retrieve the object (file) in S3, sending the events to Firehose, then sending them to Splunk can be a cost-effective, scalable, serverless, event-driven way to send events to Splunk.

Visual overview:
[![](https://mermaid.ink/img/pako:eNp1Uk1PwzAM_StWTkPaTrsVicPYJiRAMMqt3SFL3Da0TUrigNC6_076Aa2QyCWR_fzei-0zE0Yii1hueVPA6_Y61Sm59caLEilZxGsYnlfHVEM4IcVF6ZqKuyJZ7JXFwjiEKTjDB6J3l8SHGA4ePfaRitcnyZOH_oK914KU0X2qlFlyrzQ65WDLKWRH9uPc02p10z6iczxHMBrM6Q0FwbOnNoiNmh1mVLBIVuEHOuh81EOhawcbk6FZhcQK6Q8ePgvU0FgjQgDlr9TM06QXXHd6mar-EQpmX1AYKzecRNGGf_dkTeV1mcT9NfTK5LHxVmBXFCbRf3KUHBvWZe52t-1QPIxoDD9pyLiqvEVwqKXSOZCBgb6dj5EtWY225kqGPTh3HCmjAmtMWRSektsyZam-BJxvJCfcSUXGsijjlcMl455M_KUFi8h6_AFtFQ87VY-oyze0h-DB)](https://mermaid.live/edit#pako:eNp1Uk1PwzAM_StWTkPaTrsVicPYJiRAMMqt3SFL3Da0TUrigNC6_076Aa2QyCWR_fzei-0zE0Yii1hueVPA6_Y61Sm59caLEilZxGsYnlfHVEM4IcVF6ZqKuyJZ7JXFwjiEKTjDB6J3l8SHGA4ePfaRitcnyZOH_oK914KU0X2qlFlyrzQ65WDLKWRH9uPc02p10z6iczxHMBrM6Q0FwbOnNoiNmh1mVLBIVuEHOuh81EOhawcbk6FZhcQK6Q8ePgvU0FgjQgDlr9TM06QXXHd6mar-EQpmX1AYKzecRNGGf_dkTeV1mcT9NfTK5LHxVmBXFCbRf3KUHBvWZe52t-1QPIxoDD9pyLiqvEVwqKXSOZCBgb6dj5EtWY225kqGPTh3HCmjAmtMWRSektsyZam-BJxvJCfcSUXGsijjlcMl455M_KUFi8h6_AFtFQ87VY-oyze0h-DB)


Mermaid code of visual overview:
```mermiad
graph TD;
	s3Bucket[(S3 Bucket)]
    s3Backsplash[(Firehose Backsplash Bucket)]
	sqs[SQS Queue]
	lambda[Lambda Function]
	kdf[Kinesis Data Firehose]
	s3Bucket-->|Message on object Put|sqs
	sqs-->|Lambda retrieves SQS messages|lambda
	lambda-->|Lambda deletes SQS messages when processed|sqs
	s3Bucket-->|Lambda retireves files|lambda
	lambda-->|PutRecordBatch|kdf
	splunk[Splunk]
	logSource-->|S3 Put|s3Bucket
	kdf-->|HEC|splunk
    kdf-->|On failure sending to Splunk|s3Backsplash
```

## S3-SQS-Lambda-Firehose Method Detailed steps:

**Detailed understanding of how this method works isn't necessary to implement it.**

1. Object is placed into log S3 bucket
2. SQS mesage is sent SQS queue from S3 with object (file) metadata
3. Lambda function polls for the SQS messages
4. Lambda function parses the SQS messages and for each message (each object placed into the S3 bucket):
	4a. Retrieves the object metadata (bucket name and key)
	4b. Validates the the file type is supported by the function
	4c. Downloads the object (file) from the S3 bucket
	4d. Uncompresses the downloaded file if it is compressed
	4e. Reads the file contents into memory
	4f. Breaks up the file contents intos eparate events
	4g. For each event:
		4g-1. Gets the timestmap of the event
		4g-2. Constructs the record to send to Firehose from the event and timestamp
		4g-3. Sends the events to Firehose
	4h. Deletes the file with the events

The source code for the Lambda function can be found here: https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/lambda.py .


## Deployment Instructions

Instructions to deploy this ingestion method depend on what type of data (data sourcetype essentially) you are looking to send to Splunk.

### CloudTrail Deployment Instructions

These instructions are for configuring [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) logs to be sent to Splunk.  CloudTrail is a service designed to track and log events made in AWS accounts.  It can be helpful from a security perspective to help monitor for unwanted or unauthorized access, a compliance perspective to monitor for inappropriate changes, and an operational perspective to troubleshoot AWS-based issues.

1. Install the [Splunk Add-on for Amazon Web Services (AWS)](https://splunkbase.splunk.com/app/1876/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from AWS Kinesis Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/Latest/Data/AboutHECIDXAck) turned on, in Splunk to ingest the events, with these specific instructions:
	- Make sure to enable indexer acknowledgment.
	- Leave the sourcetype to `Automatic`.  The Lambda function will set the sourcetype before sending it to Firehose.
	- Select the indexe(s) you want the data to be sent to.
	- AWS Kinesis Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) CloudFormation Template.  This will create the necessary resources to pick up the CloudTrail events in an S3 bucket and send them to Splunk.  Specifically for CloudTrail events to be sent to Splunk, these parameters need to be changed from the default values:
	- existingS3BucketName: If you have CloudTrail events already being sent to an existng S3 bucket, set this parameter to the name of that bucket.  If you set this setting, you'll need to create the [S3 event notification](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html) so that when a new object (file) is put (sent) to the S3 bucket, an SQS message is generatd and sent to the queue.  An example of this in CloudFormation is in the "NotificationConfiguration" properties of the s3Bucket resource in the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) file.
	- logType: `cloudtrail`
	- splunkHECEndpoint: `https://{{url}}:{{port}}`
		- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
		- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
	- splunkHECToken: The value of the HEC token from step 3
	- splunkHost: the `host` field setting on CloudTrail events
	- splunkIndex: the `index` CloudTrail events will be sent to
	- splunkJSONFormat: `eventsInRecords`
	- splunkSource: the `source` field setting on CloudTrail events
	- splunkSourcetype: `aws:cloudtrail`
	- splunkTimePrefix: `eventTime`
	- stage: If this is going into production, set this to something like `prod`
5. If you are not already sending CloudTrail log files to an S3 bucket, deploy the [S3-SQS-Lambda-Firehos-Resources/cloudTrailtoS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/cloudTrailtoS3.yml) CloudFormation Template.  We recommend deploying this in the AWS Security Account.  Deploying this will create the necessary CloudTrail (for the whole Organiation, in every Region by default) to send events to S3.  The following parameter needs to be changed from their default values:
	- cloudTrailS3BucketName: `{{accountId}}-{{region}}-cloudtrail`, where `{{accountId}}` is the AWS Account ID where the previous stack was deployed to, and where `{{region}}` is the AWS region that the previous stack was deployed to.
	- stage: If this is going into production, set this to something like `prod`
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{splunkIndex}} sourcetype=aws:cloudtrail | head 100`, where `{{splunkIndex}}` is the destination index selected in step 3.

#### Example CloudTrail Deployment via AWS CLI:

- Deploy eventsInS3ToSplunk.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-cloudtrail-to-splunk --capabilities CAPABILITY_NAMED_IAM --template-body file://eventsInS3ToSplunk.yml --parameters ParameterKey=logType,ParameterValue=cloudtrail ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef ParameterKey=splunkHost,ParameterValue=aws ParameterKey=splunkIndex,ParameterValue=main ParameterKey=splunkJSONFormat,ParameterValue=eventsInRecords ParameterKey=splunkSource,ParameterValue=aws ParameterKey=splunkSourcetype,ParameterValue=aws:cloudtrail ParameterKey=splunkTimePrefix,ParameterValue=eventTime ParameterKey=stage,ParameterValue=prod ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````

- Deploy cloudTrailToS3.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-cloudtrail-to-s3 --template-body file://cloudTrailToS3.yml --parameters ParameterKey=stage,ParameterValue=prod ParameterKey=contact,ParameterValue=jsmith ParameterKey=cloudTrailS3BucketName,ParameterValue=012345678901-us-west-2-cloudtrail
````


### VPC Flow Log Deployment Instructions

These instructions are for configuring [AWS VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) to be sent to Splunk.  VPC Flow Logs are a logging source, designed to capture network traffic metadata from AWS VPCs, subnets, and/or ENIs.  VPC Flow Logs can be thought of as a combination of netflow and basic firewall logs, in the cloud, similar to what [netflow](https://en.wikipedia.org/wiki/NetFlow) is for on-prem networks.  It can be helpful from a security perspective to help monitor for unwanted or unauthorized network access, a compliance perspective to record network traffic, and an operational perspective to troubleshoot networking issues.

1. Install the [Splunk Add-on for Amazon Web Services (AWS)](https://splunkbase.splunk.com/app/1876/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from AWS Kinesis Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/Latest/Data/AboutHECIDXAck) turned on, in Splunk to ingest the events, with these specific instructions:
	- Make sure to enable indexer acknowledgment.
	- Leave the sourcetype to `Automatic`.  The Lambda function will set the sourcetype before sending it to Firehose.
	- Select the indexe(s) you want the data to be sent to.
	- AWS Kinesis Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) CloudFormation Template.  This will create the necessary resources to pick up the VPC Flow Logs in an S3 bucket and send them to Splunk.  Specifically for VPC Flow Logs to be sent to Splunk, these parameters need to be changed from the default values:
	- existingS3BucketName: If you have VPC Flow Logs already being sent to an existng S3 bucket, set this parameter to the name of that bucket.  If you set this setting, you'll need to create the [S3 event notification](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html) so that when a new object (file) is put (sent) to the S3 bucket, an SQS message is generatd and sent to the queue.  An example of this in CloudFormation is in the "NotificationConfiguration" properties of the s3Bucket resource in the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) file.
	- logType: `vpcflowlog`
	- splunkEventDelimiter: `space`
	- splunkHECEndpoint: `https://{{url}}:{{port}}`
		- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
		- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
	- splunkHECToken: The value of the HEC token from step 3
	- splunkIgnoreFirstLine: `true`
	- splunkHost: the `host` field setting on VPC Flow Log events
	- splunkIndex: the `index` VPC Flow Log events will be sent to
	- splunkSource: the `source` field setting on VPC Flow Log events
	- splunkSourcetype: `aws:cloudwatchlogs:vpcflow`
	- splunkTimeDelineatedField: `10`
	- splunkTimeFormat: `delineated-epoch`
	- stage: If this is going into production, set this to something like `prod`
5. If you are not already sending VPC Flow Logs files to an S3 bucket, deploy the [S3-SQS-Lambda-Firehos-Resources/vpcFlowLogToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/vpcFlowLogToS3.yml) CloudFormation Template for each flow log you'd like to create.  This means you may need to deploy this template in multiple accounts, and/or multiple times per-account.  See the FAQ for information on where flog logs can be created. The following parameter needs to be changed from their default values:
	- vpcFlowLogResourceId: The ID of the subnet, network interface, or VPC for which you want to create a flow log. Taken straight from the parameter named `resourceId` in the [AWS documetnation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-flowlog.html).
	- vpcFlowLogResourceType: The type of resource for which to create the flow log. Select NetworkInterface if you specified an ENI for vpcFlowLogResourceId, "Subnet" if you specified a subnet ID for vpcFlowLogResourceId, or "VPC" if you specified a VPC ID for vpcFlowLogResourceId" 
	- vpcFlowLogS3BucketName: `{{accountId}}-{{region}}-vpcflowlog`, where `{{accountId}}` is the AWS Account ID where the previous stack was deployed to, and where `{{region}}` is the AWS region that the previous stack was deployed to.
	- stage: If this is going into production, set this to something like `prod`
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{splunkIndex}} sourcetype=aws:cloudwatchlogs:vpcflow | head 100`, where `{{splunkIndex}}` is the destination index selected in step 3.

#### Example VPC Flow Log Deployment via AWS CLI:

- Deploy eventsInS3ToSplunk.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-vpcflowlog-to-splunk --capabilities CAPABILITY_NAMED_IAM --template-body file://eventsInS3ToSplunk.yml --parameters ParameterKey=logType,ParameterValue=vpcflowlog ParameterKey=splunkEventDelimiter,ParameterValue=space ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef ParameterKey=splunkIgnoreFirstLine,ParameterValue=true ParameterKey=splunkHost,ParameterValue=aws ParameterKey=splunkIndex,ParameterValue=main ParameterKey=splunkSource,ParameterValue=aws ParameterKey=splunkSourcetype,ParameterValue=aws:cloudwatchlogs:vpcflow ParameterKey=splunkTimeDelineatedField,ParameterValue=10 ParameterKey=splunkTimeFormat,ParameterValue=delineated-epoch ParameterKey=stage,ParameterValue=prod ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````

- Deploy vpcFlowLogToS3.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-vpcflow-to-s3 --template-body file://vpcFlowLogToS3.yml --parameters  ParameterKey=vpcFlowLogResourceId,ParameterValue=vpc-0123456789abcdef0 ParameterKey=vpcFlowLogResourceType,ParameterValue=VPC ParameterKey=contact,ParameterValue=jsmith ParameterKey=vpcFlowLogS3BucketName,ParameterValue=012345678901-vpcflowlog-bucket ParameterKey=stage,ParameterValue=prod 
````


### ELB Access Log Deployment Instructions

These instructions are for configuring [AWS ELB Access Logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html) to be sent to Splunk.  AWS ELB Access Logs contain events related to requests sent to a load balancer.  These logs can be useful from a security perspective to help monitor for unwanted or unauthorized access, a compliance perspective to log access, and an operational perspective to troubleshoot AWS-based issues.


1. Install the [Splunk Add-on for Amazon Web Services (AWS)](https://splunkbase.splunk.com/app/1876/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from AWS Kinesis Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/Latest/Data/AboutHECIDXAck) turned on, in Splunk to ingest the events, with these specific instructions:
	- Make sure to enable indexer acknowledgment.
	- Leave the sourcetype to `Automatic`.  The Lambda function will set the sourcetype before sending it to Firehose.
	- Select the indexe(s) you want the data to be sent to.
	- AWS Kinesis Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) CloudFormation Template, once per-region (but not per-account per-region) you want to ingest logs from.  This will create the necessary resources to pick up the ELB Access Logs in an S3 bucket and send them to Splunk.  Specifically for ELB Access Logs to be sent to Splunk, these parameters need to be changed from the default values:
	- existingS3BucketName: If you have ELB Access Logs already being sent to an existng S3 bucket, set this parameter to the name of that bucket.  If you set this setting, you'll need to create the [S3 event notification](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html) so that when a new object (file) is put (sent) to the S3 bucket, an SQS message is generatd and sent to the queue.  An example of this in CloudFormation is in the "NotificationConfiguration" properties of the s3Bucket resource in the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) file.
	- logType: `elblog`
	- splunkEventDelimiter: `space`
	- splunkHECEndpoint: `https://{{url}}:{{port}}`
		- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
		- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
	- splunkHECToken: The value of the HEC token from step 3
	- splunkHost: the `host` field setting on ELB Access Log events
	- splunkIndex: the `index` ELB Access Log events will be sent to
	- splunkSource: the `source` field setting on ELB Access Log events
	- splunkSourcetype: `aws:elb:accesslogs`
	- splunkTimeDelineatedField: `1`
	- splunkTimeFormat: `delineated-ISO8601`
	- stage: If this is going into production, set this to something like `prod`
5. On each ELB (ALB or NLB) you want to collect logs from, enable logging and configure the logs to be written to the S3 bucket created in step 4 or that's already in use for these logs.
	- The S3 bucket created in step 4 is named  `{{accountId}}-{{region}}-elblog`, where `{{accountId}}` is the AWS Account ID where the previous stack was deployed to.  This S3 bucket was created in step 4 and `{{region}}` is the region these AWS resources are being deployed to.
	- Instructions on how to [enable logging on an application load balancer can be found here](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html), or in the sample CloudFormation template [sampleElbToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/sampleElbTpS3.yml) under the `elbv2` resource (lines 43-64).
	- Instructions on how to [enable logging on a network load balancer can be found here](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-access-logs.htmll), or in the sample CloudFormation template [sampleElbToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/sampleElbTpS3.yml) under the `elbv2` resource (lines 43-64).
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{splunkIndex}} sourcetype=aws:elb:accesslogs | head 100`, where `{{splunkIndex}}` is the destination index selected in step 3.

#### Example ELB Access Log Deployment via AWS CLI:

- Deploy eventsInS3ToSplunk.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-elblog-to-splunk --capabilities CAPABILITY_NAMED_IAM --template-body file://eventsInS3ToSplunk.yml --parameters ParameterKey=logType,ParameterValue=elblog ParameterKey=splunkEventDelimiter,ParameterValue=space ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef  ParameterKey=splunkHost,ParameterValue=aws ParameterKey=splunkIndex,ParameterValue=main ParameterKey=splunkSource,ParameterValue=aws ParameterKey=splunkSourcetype,ParameterValue=aws:elb:accesslogs ParameterKey=splunkTimeDelineatedField,ParameterValue=1 ParameterKey=splunkTimeFormat,ParameterValue=delineated-ISO8601 ParameterKey=stage,ParameterValue=prod ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````


### Custom Log Deployment Instructions

These instructions are for configuring events from a log type to be sent to Splunk, that are not defined in other instructions in this document.  These instructions are longer and more complex to account for different log types.  Several additional log types were tested while building the related Lambda function and CloudFormation, but it's possible that the Lambda and CloudFormation cannot support the log types you want to send.


1. Configure any configuration parameters associated with the Indexing phase of ingestion.  Input and Parsing is taken care of in the Lambda function
	- Information on the different ingestion phases can befoudn in the [Splunk Wiki](https://wiki.splunk.com/Where_do_I_configure_my_Splunk_settings%3F)
	- If there is a TA for these logs, Install the TA [SplunkBase](https://splunkbase.splunk.com/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from AWS Kinesis Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/Latest/Data/AboutHECIDXAck) turned on, in Splunk to ingest the events, with these specific instructions:
	- Make sure to enable indexer acknowledgment.
	- Leave the sourcetype to `Automatic`.  The Lambda function will set the sourcetype before sending it to Firehose.
	- Select the indexe(s) you want the data to be sent to.
	- AWS Kinesis Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) CloudFormation Template.  This will create the necessary resources to pick up the logs in an S3 bucket and send them to Splunk.  Specifically for custom log types to be sent to Splunk, these parameters need to be changed from the default values:
	- existingS3BucketName: If you have the logs already being sent to an existng S3 bucket, set this parameter to the name of that bucket.  If you set this setting, you'll need to create the [S3 event notification](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html) so that when a new object (file) is put (sent) to the S3 bucket, an SQS message is generatd and sent to the queue.  An example of this in CloudFormation is in the "NotificationConfiguration" properties of the s3Bucket resource in the [S3-SQS-Lambda-Firehos-Resources/eventsInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/S3-SQS-Lambda-Firehose-Resources/eventsInS3ToSplunk.yml) file.
	- logType: set this to something descriptive for the log type.  It must match the normal [S3 bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html) but also be less than 23 characters.
	- roleAccessToS3BucketPut: If you are creating a new bucket, enter the ARN of the role that will be putting (copying) files to the new bucket.
	- splunkEventDelimiter: If the logs are delimited based off of a character, enter that here.  Currently supported values are `space` for a space (`U+00A` in Unicode, `\s` in Python), `tab` for a tab (`U+0009` in Unicode, `\t` in Python), `comma` for a comma (`U+002C` in Unicode, `,` in Python), `semicolon` for a semicolon (`U+003B` in Unicode, `;` in Python).
	- splunkHECEndpoint: `https://{{url}}:{{port}}`
		- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
		- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
	- splunkHECToken: The value of the HEC token from step 3
	- splunkHost: the `host` field setting on ELB Access Log events
	- splunkIgnoreFirstLine: Set to true if you don't want the first line sent to Splunk.
	- splunkJSONFormat: If the file ends in `.json`, this value tellsthe Lambda function how to process the event.
	- splunkIndex: the `index` ELB Access Log events will be sent to
	- splunkSource: the `source` field setting on ELB Access Log events
	- splunkSourcetype: `aws:elb:accesslogs`
	- splunkTimeDelineatedField: If the events are delineated, set this numerical value of where the timestamp is set in the event, with the first field being 0 (because arrays start at 0).
	- splunkTimeFormat: Set this to the how the timestamp is formatted.  For delineated events, select one of the values starting with `delineated-`, and for timestamps that have preceding characters or are at the very beginning of the event sepect one starting with `prefix-`.  If the timestamp is in [ISO8601](https://en.wikipedia.org/wiki/ISO_8601) format, select one ending in `ISO8601`, but if the timestamp is in [Unix time](https://en.wikipedia.org/wiki/Unix_time) select one ending in `epoch`.
	- splunkTimePrefix: If the event timestamp is preceeded by characters (such as `eventTime`), enter those characters here.
	- stage: If this is going into production, set this to something like `prod`
5. If the events are not already going to an S3 bucket, configure the events to go to the S3 bucket created in step 4.  This bucket will be named `{{accountId}}-{{region}}-{{logType}}`, where `{{accountId}}` is the AWS Account ID where the previous stack was deployed to, where `{{region}}` is the region the previous stack was deployed to, and `{{logType}}` is the logType parameter set in the previous stack.
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{splunkIndex}} sourcetype={{splunkSourcetype}} | head 100`, where `{{splunkIndex}}` is the destination index selected in step 3, and `{{splunkSourcetype}}` is the splunkSourcetype set in step 3.

#### Example Custom Log Deployment via AWS CLI:

- Deploy eventsInS3ToSplunk.yml for NDJSON Formatted Event: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-ndjson-to-splunk --capabilities CAPABILITY_NAMED_IAM --template-body file://eventsInS3ToSplunk.yml --parameters ParameterKey=logType,ParameterValue=app1 ParameterKey=roleAccessToS3BucketPut,ParameterValue=arn:aws:iam::012345678901:role/app1Servers  ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef  ParameterKey=splunkHost,ParameterValue=app1 ParameterKey=splunkJSONFormat,ParameterValue=NDJSON  ParameterKey=splunkIndex,ParameterValue=app1Logs ParameterKey=splunkSource,ParameterValue=app1 ParameterKey=splunkSourcetype,ParameterValue=app1:logs ParameterKey=splunkTimeFormat,ParameterValue=prefix-ISO8601 ParameterKey=splunkTimePrefix,ParameterValue=eventTime  ParameterKey=stage,ParameterValue=prod ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````

Sample NDJSON events:
```
{"eventTime":"2022-05-26T13:50:08.790Z","cid":"api","channel":"output:DistWorker","level":"info","message":"attempting to connect","host":"appserver1.contoso.com,"port":9103,"tls":true,"rejectUnauthorized":false}
{"eventTime":"2022-05-26T13:50:08.792Z","cid":"api","channel":"output:DistWorker","level":"debug","message":"will retry to connect","nextConnectTime":1653573068792}
{"eventTime":"2022-05-26T13:50:08.793Z","cid":"api","channel":"output:DistWorker","level":"debug","message":"connecting","host":"appserver1.contoso.com,"port":9103,"tls":true,"rejectUnauthorized":false}
```


- Deploy eventsInS3ToSplunk.yml for CSV Formatted Event: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-ndjson-to-splunk --capabilities CAPABILITY_NAMED_IAM --template-body file://eventsInS3ToSplunk.yml --parameters ParameterKey=logType,ParameterValue=app2 ParameterKey=roleAccessToS3BucketPut,ParameterValue=arn:aws:iam::012345678901:role/app2Servers ParameterKey=splunkEventDelimiter,ParameterValue=comma ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef  ParameterKey=splunkHost,ParameterValue=app2 ParameterKey=splunkIgnoreFirstLine,ParameterValue=true  ParameterKey=splunkIndex,ParameterValue=app2Logs ParameterKey=splunkSource,ParameterValue=app2 ParameterKey=splunkSourcetype,ParameterValue=app2:logs ParameterKey=splunkTimeFormat,ParameterValue=delinitated-epoch ParameterKey=stage,ParameterValue=prod ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````

Sample CSV events:
```
1653573068792,api,output:DistWorker,info,attempting to connect,appserver1.contoso.com,9103,true,false
1653573068793,api,output:DistWorker,debug,will retry to connect
1653573068798,api,output:DistWorker,debug,connecting,appserver1.contoso.com,9103,true,false
```

## Uninstallation Instructions
1. On each log source (CloudTraill Trail, ELB, VPC, or custom log source), unconfigure the logging.
	- If you deployed the cloudTrailToS3.yml CloudFormation template, delete the stack that was deployed.
	- If you deployed the vpcFlowLogToS3.yml CloudFormation template, delete the stack that was deployed.
2. Empty the bucket named `{{accountId}}-{{region}}-{{logType}}-bucket` of all files.
	- The logType is `cloudtrail` if you deployed using the CloudTrail instructions.
	- The logType is `vpcflowlog` if you deployed using the VPC Flow Log instructions.
	- The logType is `elblog` if you deployed using the ELB Access Logs instructions.
3. Delete the CloudFormation stack that deployed the resources in elbInS3ToSplunk.yml.
4. Delete the HEC token that was deployed to Splunk to ingest the data.
5. Remove any firewall exceptions that were created for Kinesis Data Firehose to send to Splunk over HEC.

## FAQ
- When would I want to ingest CloudTrail logs through this method instead of using the SCDM? You would want the method described here to ingst AWS CloudTrail logs if any of the following are true:
	- You are currently using AWS Landing Zones
	- You are currently using AWS Organizations
	- You want to ingest CloudTrail events from multiple AWS accounts
	- You want to minimze costs



## Additional Resources
- 