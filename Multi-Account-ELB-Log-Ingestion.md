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


# Deployment Instructions
1. Install the [Splunk Add-on for Amazon Web Services (AWS)](https://splunkbase.splunk.com/app/1876/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from AWS Kinesis Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/8.2.2202/Data/AboutHECIDXAck) turned on, in Splunk to ingest the ELB logs.
	- Make sure to enable indexer acknowledgment.
	- Set the sourcetype to `aws:elb:accesslogs`
	- Select an index you want to send data to.
	- AWS Kinesis Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [elbInS3ToSplunk.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20ELB/elbInS3ToSplunk.yml) CloudFormation Template, once per-region (but not per-account per-region) you want to ingest logs from.  
	- Since [ELB logs need to be sent to an S3 bucket in the same region the ELB exists in](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html#access-logging-bucket-permissions), it may be necessary to deploy this CloduFormation template multiplet iles.
	- This will create the necessary resources to pick up the ELB log files in an S3 bucket and send them to Splunk.
	- There are several parameters that need to get populated, that may need further explanation:
		- contact: Username or email address for AWS resource tagging purposes.
		- splunkHECEndpoint: Event endpoint of the receiving Splunk server.  This needs to be the URL and the port formatted in this particular way: `https://{{url}}:{{port}}`
			- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
			- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
		- splunkHECToken: The value of the HEC token from step 3.
5. On each ELB (Classic, ALB, or NLB) you want to collect logs from, enable logging and configure the logs to be written to the S3 bucket created in step 4.
	- The S3 bucket created in step 4 is named  `{{accountId}}-{{region}}-elblog-bucket`, where `{{accountId}}` is the AWS Account ID where the previous template was deployed to.  This S3 bucket was created in step 4 and `{{region}}` is the region these AWS resources are being deployed to.
	- Instructions on how to [enable logging on a classic load balancer can be found here](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/enable-access-logs.html), or in the sample CloudFormation template [sampleElbToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20ELB/sampleElbTpS3.yml) under the `classicELB` resource (lines 46 - 49).
	- Instructions on how to [enable logging on an application load balancer can be found here](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html), or in the sample CloudFormation template [sampleElbToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20ELB/sampleElbTpS3.yml) under the `elbv2` resource (lines 86-90).
	- Instructions on how to [enable logging on a network load balancer can be found here](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-access-logs.htmll), or in the sample CloudFormation template [sampleElbToS3.yml](https://github.com/pdreeves/splunk-aws-gdi-toolkit/blob/main/Multi-Account%20ELB/sampleElbTpS3.yml) under the `elbv2` resource (lines 86-90).
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{destinationIndex}} sourcetype=aws:elb:accesslogs | head 100`, where `{{destinationIndex}}` is the destination index selected in step 3.

## Example Deployment Code via AWS CLI
- Deploy elbInS3ToSplunk.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-elblog-ingest --capabilities CAPABILITY_NAMED_IAM --template-body file://elbInS3ToSplunk.yml --parameters ParameterKey=stage,ParameterValue=prod ParameterKey=contact,ParameterValue=jsmith ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com
````


## Example Deployment via AWS Console
<img width="1272" alt="CleanShot 2022-05-24 at 12 30 59@2x" src="https://user-images.githubusercontent.com/2223909/170117524-2d5407a1-7c34-44f6-a621-03ba4d961031.png">


## Uninstallation Instructions
1. On each ELB that is configured to log to the `{{accountId}}-{{region}}-elblog-bucket` bucket, reconfigure them so they are not logging.
2. Empty the bucket named `{{accountId}}-{{region}}-elblog-bucket` of all files.
3. Delete the CloudFormation stack that deployed the resources in elbInS3ToSplunk.yml.
4. Delete the HEC token that was deployed to Splunk to ingest the `aws:elb:accesslogs` data.
5. Remove any firewall exceptions that were created for Kinesis Data Firehose to send to Splunk over HEC.


## Troubleshooting Steps
- If data is not being sent to Splunk:
	- Verify that the CloudFormation templates deployed correctly.
	- Verify that the load balancers are configured to log to the correct bucket.
	- Verify that the correct HEC token and correct HEC endpoint were selected.
	- Verify that the firewall or IP allowlist was opened for the correct source IP.
- If you're unable to deploy the CloudFormation templates:
	- Verify that you're using an AWS account or role that has the proper permissions to create the resources.
	- Verify that the correct HEC token and correct HEC endpoint were selected.


## FAQ
- Why does the elbInS3ToSplunk.yml CloudFormation template need to be deployed to each region separately?  This is a limitation on AWS's side: ELB's can only send logs to S3 buckets in the region they're created in.
- Where did you get the AWS account IDs from in the elbInS3ToSplunk.yml file? https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html#access-logging-bucket-permissions
- What are limitations around ingesting ELB logs?
	- For classic load balancers, there is no existing sourcetpye for classic ELB logs, so some field extractions will not work.
	- For network load balancers, log events will only be generated be generated on load balancers that have a TLS listener and when TLS requests are sent to the load balancer.  This is a [documented limitation](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-access-logs.html) on AWS's side.



## Design decisions
- Event-driven architecture to only use resources when needed.
- Decouple as much as possible to allow for better scaling and troubleshooting.  This was done by having clear demarcation points inside of the microservices such as ELB-->S3, S3-->SQS, Lambda-->Firehose.
- AWS Account ID was included in the bucket name because the S3 bucket name needs to be globally-unique across all AWS accounts.