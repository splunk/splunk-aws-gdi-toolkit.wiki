# Multi-Account CloudTrail

[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) is a service designed to track and log events made in AWS accounts.  It can be helpful from a security perspective to help monitor for unwanted or unauthorized access, a compliance perspective to monitor for inappropriate changes, and an operational perspective to troubleshoot AWS-based issues.

## CloudTrail Data Ingestion Overview

Using this toolkit, an Organization-wide Trail is created, with events being sent to a single S3 bucket.  From there, a Lambda function is invoked to retrieve the events from the S3 bucket, uncompress them, format them appropriately for Splunk, then send the events to a Kinesis Data Firehose.  Kinesis Data Firehose forwards the events to Splunk over the HTTP Event Collector (HEC).

[![](https://mermaid.ink/img/pako:eNp1Uslu3DAM_RVCpxTInHKbAgFmsiBAUmRxgB7sOXAkjq1alhwtKdI4_156SUZAUR8sm3x875HUu5BOkViL2mPfwPP2e2WrGNJ-_t_8LKAgmbyOb7CR0iUbR4Dz9bNHbcp7X6PVfzBqZ9GsDL2SgQvjkpryML13EylZ9Q_3nath42WjXymnD2fbJFuK5UlGVZzBHP22qyzwwyiUbegNhqY8udaeGhcIjsEMz5wvoSweC3hMlGiKGOz2Csu76YDrZOXYxZRq1aG81ZaCDnCJkbML-y63t1qdDz8oBKwJnAW3_0UywkOKA4stmiNmUfAUveYBBRh9dHNhGGYbR0NZhSJDkfGfWPjdkIXeO8kBUl8ymZ-jFjsetbIJHrT5jx57fiLpvNpilM3A7ecb602ybVlMxy5f_1jKa5k6Xjws0xszN1cXw1w772sJ31s4cG3yBIEVtK0hOpjZh3yn4lR05DvUiu_n-8hRidhQR5VY86dC31aish-MS73CSFdKszWxPqAJdCowRVe8WSnW0Sf6BF1q5PvXLaiPv-kOGo8)](https://mermaid.live/edit#pako:eNp1Uslu3DAM_RVCpxTInHKbAgFmsiBAUmRxgB7sOXAkjq1alhwtKdI4_156SUZAUR8sm3x875HUu5BOkViL2mPfwPP2e2WrGNJ-_t_8LKAgmbyOb7CR0iUbR4Dz9bNHbcp7X6PVfzBqZ9GsDL2SgQvjkpryML13EylZ9Q_3nath42WjXymnD2fbJFuK5UlGVZzBHP22qyzwwyiUbegNhqY8udaeGhcIjsEMz5wvoSweC3hMlGiKGOz2Csu76YDrZOXYxZRq1aG81ZaCDnCJkbML-y63t1qdDz8oBKwJnAW3_0UywkOKA4stmiNmUfAUveYBBRh9dHNhGGYbR0NZhSJDkfGfWPjdkIXeO8kBUl8ymZ-jFjsetbIJHrT5jx57fiLpvNpilM3A7ecb602ybVlMxy5f_1jKa5k6Xjws0xszN1cXw1w772sJ31s4cG3yBIEVtK0hOpjZh3yn4lR05DvUiu_n-8hRidhQR5VY86dC31aish-MS73CSFdKszWxPqAJdCowRVe8WSnW0Sf6BF1q5PvXLaiPv-kOGo8)

Mermaid code:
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

## Deployment Instructions
1. Install the [Splunk Add-on for Amazon Web Services (AWS)](https://splunkbase.splunk.com/app/1876/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from AWS Kinesis Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/8.2.2202/Data/AboutHECIDXAck) turned on, in Splunk to ingest the CloudTrail events.
	- Make sure to enable indexer acknowledgment.
	- Set the sourcetype to `aws:cloudtrail`
	- Select an index you want to send data to.
	- AWS Kinesis Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [cloudTrailInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/multi-account-cloudtrail/Multi-Account%20-%20CloudTrail/cloudTrailInS3ToSplunk.yml) CloudFormation Template.
	- This will create the necessary resources to pick up the CloudTrail events in an S3 bucket and send them to Splunk.
	- There are several parameters that need to get populated, that may need further explanation:
		- contact: Username or email address for AWS resource tagging purposes.
		- splunkHECEndpoint: Event endpoint of the receiving Splunk server.  This needs to be the URL and the port formatted in this particular way: `https://{{url}}:{{port}}`
			- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
			- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
		- splunkHECToken: The value of the HEC token from step 3.
5. Deploy the [cloudTrailToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20-%20CloudTrail/cloudTrailToS3.yml) CloudFormation Template.  We recommend deploying this in the AWS Security Account.
	- This will create the Organization trail.
	- There are several parameters that need to get populated, that may need further explanation:
		- contact: Username or email address for AWS resource tagging purposes.
		- cloudTrailS3BucketName: `{{accountId}}-cloudtrail-org-bucket`, where `{{accountId}}` is the AWS Account ID where the previous template was deployed to.
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{destinationIndex}} sourcetype=aws:cloudtrail | head 100`, where `{{destinationIndex}}` is the destination index selected in step 3.


## Example Deployment Code via AWS CLI
- Deploy cloudTrailInS3ToSplunk.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-cloudtrail-ingest --capabilities CAPABILITY_NAMED_IAM --template-body file://cloudTrailinS3ToSplunk.yml --parameters ParameterKey=stage,ParameterValue=prod ParameterKey=contact,ParameterValue=jsmith ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````
- Deploy cloudTrailToS3.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-cloudtrail-ingest-org --template-body file://cloudTrailToS3.yml --parameters ParameterKey=stage,ParameterValue=prod ParameterKey=contact,ParameterValue=jsmith ParameterKey=cloudTrailS3BucketName,ParameterValue=012345678901-cloudtrail-org-bucket
````

## Example Deployment Screenshots via AWS Console
- Deploy cloudTrailInS3ToSplunk.yml: 
<img width="1272" alt="CleanShot 2022-05-16 at 15 20 29@2x" src="https://user-images.githubusercontent.com/2223909/168692363-80f7f14a-fe8b-4af4-9b6d-908352e978d7.png">


- Deploy cloudTrailToS3.yml: 
<img width="1271" alt="CleanShot 2022-05-16 at 15 21 33@2x" src="https://user-images.githubusercontent.com/2223909/168692345-916a55c3-7f80-4884-add3-cc9fa34fa04e.png">

## Uninstallation Instructions
1. Delete the CloudFormation stack that deployed the resources in cloudTrailToS3.yml.
2. Empty the bucket named `{{accountId}}-cloudtrail-org-bucket` of all files.
3. Delete the CloudFormation stack that deployed the resources in cloudTrailInS3ToSplunk.yml.
4. Delete the HEC token that was deployed to Splunk to ingest the `aws:cloudtrail` data.
5. Remove any firewall exceptions that were created for Kinesis Data Firehose to send to Splunk over HEC.

## Troubleshooting Steps
- If data is being sent to Splunk:
	- Verify that the CloudFormation templates deployed correctly.
	- Verify that the correct HEC token and correct HEC endpoint were selected.
	- Verify that the firewall or IP allowlist was opened for the correct source IP.
- If you're unable to deploy the CloudFormation templates:
	- Verify that you're using an AWS account or role that has the proper permissions to create the resources.
	- Verify that the correct HEC token and correct HEC endpoint were selected.


## FAQ
- Why is there no encryption for the SQS queue?  Because [Cloudformation doesn't support SQS-SSE yet](https://github.com/aws-cloudformation/cloudformation-coverage-roadmap/issues/989), and KMS encryption hasn't been build-out in the CloudFormation templates yet.
- Why SQS then Lambda instead of just S3-->Lambda?  For the batching features that the SQS-Lambda integration provides, to reduce Lambda invocations and therefore reduce costs.
- Why not use CloudWatch Logs, then send to Firehose from CloudWatch Logs?  CloudWatch Logs can get expensive and we wanted to keep costs for this solution down.
- How can I see statistics about data coming in through CloudTrail?  There's [code for a dashboard located that you can use](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20-%20CloudTrail/cloudTrailSplunkDashboard.json).

## Design decisions
- Event-driven architecture to only use resources when needed.
- Decouple as much as possible to allow for better scaling and troubleshooting.  This was done by having clear demarcation points inside of the microservices such as CloudTrail-->S3, S3-->SQS, Lambda-->Firehose.
- AWS Account ID was included in the bucket name because the S3 bucket name needs to be globally-unique across all AWS accounts.