# Multi-Account VPC Flow Log

[AWS VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) are a logging source, designed to capture network traffic metadata from AWS VPCs, subnets, and/or ENIs.  VPC Flow Logs can be thought of as a combination of netflow and basic firewall logs, in the cloud.  It can be helpful from a security perspective to help monitor for unwanted or unauthorized [network](https://en.wikipedia.org/wiki/NetFlow) access, a compliance perspective to record network traffic, and an operational perspective to troubleshoot networking issues.

## VPC Flow Log Data Ingestion Overview
Using this toolkit, a flow log is created for each source, with events being sent to a single S3 bucket for the entire Organization.  From there, a Lambda function is invoked to retrieve the events from the S3 bucket, uncompress them, format them appropriately for Splunk, then send the events to a Kinesis Data Firehose.  Kinesis Data Firehose forwards the events to Splunk over the HTTP Event Collector (HEC).

[![](https://mermaid.ink/img/pako:eNqtU01v2zAM_SuETi2QHlrfMmBA0ibYsG5r52E72DkoEh1rtiVPHymGuv99lO0sToFgh80XmeTje08m_cyEkcjmbGd5W8LX5Ztc596F7RAvvqewEMIE7eE6VvatWNfm6d7sri--PdxCDIAiKKxpgDIzoGaNfgbGwurT-8vYhVqepb05pb35T7TJKW3yj7SxaWFFqfZ4kOgxyTKICn12Sp8mMOQvN7kGegjHReXamrsyu1gri6VxCMfkBE-sP12WPqbwGDBgn6l5s5U8u-8PWActvDK6L1WyyD4ojU45uOOeqiP7Zmrw6upt9xGd4zsEo8Fsf6Dw8BB8R2KjZsSMCha9VbhHB9FHMzS6brBxNDTpkFijJ_wBC08lamitEZRA-Udm4ueoRY6jVhG_Xx3Ho-ozauT4Cwpj5ZJ7UXZ0-enE2jroKkv7Y_NqXWM3zaW_8mji1eb9FZGcQZCLWHm3uu0GC8PQx_RnDQVXdbAIjowqvQNvYDDZTReDzViDtuFK0v_4HDly5ktsMGdzepXcVjnL9QvhQiu5x5VU3lg2L3jtcMZ48Cb9pQWbexvwALpTnNa4GVEvvwGubWnC)](https://mermaid.live/edit#pako:eNqtU01v2zAM_SuETi2QHlrfMmBA0ibYsG5r52E72DkoEh1rtiVPHymGuv99lO0sToFgh80XmeTje08m_cyEkcjmbGd5W8LX5Ztc596F7RAvvqewEMIE7eE6VvatWNfm6d7sri--PdxCDIAiKKxpgDIzoGaNfgbGwurT-8vYhVqepb05pb35T7TJKW3yj7SxaWFFqfZ4kOgxyTKICn12Sp8mMOQvN7kGegjHReXamrsyu1gri6VxCMfkBE-sP12WPqbwGDBgn6l5s5U8u-8PWActvDK6L1WyyD4ojU45uOOeqiP7Zmrw6upt9xGd4zsEo8Fsf6Dw8BB8R2KjZsSMCha9VbhHB9FHMzS6brBxNDTpkFijJ_wBC08lamitEZRA-Udm4ueoRY6jVhG_Xx3Ho-ozauT4Cwpj5ZJ7UXZ0-enE2jroKkv7Y_NqXWM3zaW_8mji1eb9FZGcQZCLWHm3uu0GC8PQx_RnDQVXdbAIjowqvQNvYDDZTReDzViDtuFK0v_4HDly5ktsMGdzepXcVjnL9QvhQiu5x5VU3lg2L3jtcMZ48Cb9pQWbexvwALpTnNa4GVEvvwGubWnC)


Mermaid code:
```mermaid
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

## Deployment Instructions
1. Install the [Splunk Add-on for Amazon Web Services (AWS)](https://splunkbase.splunk.com/app/1876/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from AWS Kinesis Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/8.2.2202/Data/AboutHECIDXAck) turned on, in Splunk to ingest the VPC Flow Log events.
	- Make sure to enable indexer acknowledgment.
	- Set the sourcetype to `aws:cloudwatchlogs:vpcflow`
	- Select an index you want to send data to.
	- AWS Kinesis Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [vpcFlowLogInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20VPC%20Flow/vpcFlowLogInS3ToSplunk.yml) CloudFormation Template.
	- This will create the necessary resources to pick up the VPC Flow Log events in an S3 bucket and send them to Splunk.
	- There are several parameters that need to get populated, that may need further explanation:
		- contact: Username or email address for AWS resource tagging purposes.
		- splunkHECEndpoint: Event endpoint of the receiving Splunk server.  This needs to be the URL and the port formatted in this particular way: `https://{{url}}:{{port}}`
			- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
			- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
		- splunkHECToken: The value of the HEC token from step 3.
5. Deploy the [vpcFlowLogToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20VPC%20Flow/vpcFlowLogToS3.yml) CloudFormation Template, for each flow log you'd like to create.  This means you may need to deploy this template in multiple accounts, and/or multiple times per-account.  See the FAQ for information on where flog logs can be created.
	- This will create a flow log and send the events to the S3 bucket created with the deployment of the CloudFormation stack in step 4.
	- There are several parameters that need to get populated, that may need further explanation:
		- contact: Username or email address for AWS resource tagging purposes.
		- vpcFlowLogS3BucketName: `{{accountId}}-vpcflowlog-bucket`, where `{{accountId}}` is the AWS Account ID where the previous template was deployed to.  This S3 bucket was created in step 4.
		- vpcFlowLogResourceId: The ID of the subnet, network interface, or VPC for which you want to create a flow log. Taken straight from the parameter named `resourceId` in the [AWS documetnation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-flowlog.html).
		- vpcFlowLogResourceType: The type of resource for which to create the flow log. Select NetworkInterface if you specified an ENI for vpcFlowLogResourceId, "Subnet" if you specified a subnet ID for vpcFlowLogResourceId, or "VPC" if you specified a VPC ID for vpcFlowLogResourceId" 
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{destinationIndex}} sourcetype=aws:cloudwatchlogs:vpcflow | head 100`, where `{{destinationIndex}}` is the destination index selected in step 3.


## Example Deployment Code via AWS CLI
- Deploy vpcFlowLogInS3ToSplunk.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-vpcflowlog-ingest --capabilities CAPABILITY_NAMED_IAM --template-body file://vpcFlowLogInS3ToSplunk.yml --parameters ParameterKey=stage,ParameterValue=prod ParameterKey=contact,ParameterValue=jsmith ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````
- Deploy vpcFlowLogToS3.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-vpcflow --template-body file://vpcFlowLogToS3.yml --parameters ParameterKey=stage,ParameterValue=prod ParameterKey=contact,ParameterValue=jsmith ParameterKey=vpcFlowLogResourceId,ParameterValue=vpc-0123456789abcdef0 ParameterKey=vpcFlowLogS3BucketName,ParameterValue=012345678901-vpcflowlog-bucket
````

## Example Deployment via AWS Console
- Deploy vpcFlowLogInS3ToSplunk.yml: 
<img width="1273" alt="CleanShot 2022-05-19 at 10 09 05@2x" src="https://user-images.githubusercontent.com/2223909/169358345-98c976a6-9f2c-407b-af97-0d5b377ed46d.png">


- Deploy vpcFlowLogToS3.yml: 
<img width="638" alt="CleanShot 2022-05-19 at 10 09 56@2x" src="https://user-images.githubusercontent.com/2223909/169358367-b0883e93-7df3-46fc-b326-cd1b0b75c983.png">


## Uninstallation Instructions
1. Delete the CloudFormation stack that deployed the resources in vpcFlowLogToS3.yml.
2. Empty the bucket named `{{accountId}}-vpcflowlog-bucket` of all files.
3. Delete the CloudFormation stack that deployed the resources in vpcFlowLogInS3ToSplunk.yml.
4. Delete the HEC token that was deployed to Splunk to ingest the `aws:cloudwatchlogs:vpcflow` data.
5. Remove any firewall exceptions that were created for Kinesis Data Firehose to send to Splunk over HEC.


## Troubleshooting Steps
- If data is not being sent to Splunk:
	- Verify that the CloudFormation templates deployed correctly.
	- Verify that the correct HEC token and correct HEC endpoint were selected.
	- Verify that the firewall or IP allowlist was opened for the correct source IP.
- If you're unable to deploy the CloudFormation templates:
	- Verify that you're using an AWS account or role that has the proper permissions to create the resources.
	- Verify that the correct HEC token and correct HEC endpoint were selected.


## FAQ
- How can I capture events from multiple VPCs, or multiple AWS accounts?  You'll need to deploy the vpcFlowLogToS3.yml template into each VPC you want to capture flow logs from.  It's not possible to (easily) create flow logs for every VPC in an account or Organization.
- Where can flow logs be created?  VPC Flow Logs can be created at either the VPC level (to capture all network traffic inside of a VPC including inside of subnets and to/from each ENI in that VPC), subnet level (to capture all network traffic inside of a subnet and to/from each ENI in that subnet), or ENI level (to capture all network traffic to/from that particular ENI).
- I want to capture all of the traffic inside of a VPC.  Where should I create the flow log?  At the VPC level, specifying a VPC ID in the resourceId parameter of vpcFlowLogToS3.yml.
- I want to capture all of the traffic inside of a subnet.  Where should I create the flow log?  At the subnet level, specifying a subnet ID in the resourceId parameter of vpcFlowLogToS3.yml.
- I want to capture all of the traffic for a specific host.  Where should I create the flow log?  At the ENI level, specifying a ENI ID in the resourceId parameter of vpcFlowLogToS3.yml.

## Design decisions
- Event-driven architecture to only use resources when needed.
- Decouple as much as possible to allow for better scaling and troubleshooting.  This was done by having clear demarcation points inside of the microservices such as VPC flow-->S3, S3-->SQS, Lambda-->Firehose.
- AWS Account ID was included in the bucket name because the S3 bucket name needs to be globally-unique across all AWS accounts.