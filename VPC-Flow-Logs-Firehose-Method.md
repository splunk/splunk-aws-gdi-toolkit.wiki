# VPC Flow Logs Firehose Method

## VPC Flow Logs Firehose Method Overview

VPC Flow Logs can be [sent directly to a Amazon Data Firehose](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-firehose.html), bypassing CloudWatch Logs or S3 before sending events to Splunk.  The advantage of this is primarily cost savings, but the disadvantage is that the only copy of the VPC Flow Logs will exist in Splunk.  In the event that the Firehose cannot reach Splunk, events are sent to an S3 backsplash bucket for later retrieval.

Visual overview: 
[![](https://mermaid.ink/img/pako:eNpdkEtLxDAUhf_K5a4UZlbuKgh2HrhQFEbcNLO4JLdtSJuUPBSdzn83thYHV8n5ziGHnBNKpxgLbDwNLbyWt8KK-D7IunMfnWtC9faygX0W8JjV8cc1qq7ue_pyFrYUCfbac-sCT2YYumRNdZiOmdyUJE3mFNrqagnDH4QyScPx-viver2-y1W_jVmMD7vNOL9_AZ8t1KS75BkCW6VtA9HB3D9eduMKe_Y9aZW_exIWQGBsuWeBRb4q8kagsOecoxTd4dNKLKJPvMI0KIq81ZRX6hfISkfnn-b5phWX4G5ysKipC3z-BqkpgKA?type=png)](https://mermaid.live/edit#pako:eNpdkEtLxDAUhf_K5a4UZlbuKgh2HrhQFEbcNLO4JLdtSJuUPBSdzn83thYHV8n5ziGHnBNKpxgLbDwNLbyWt8KK-D7IunMfnWtC9faygX0W8JjV8cc1qq7ue_pyFrYUCfbac-sCT2YYumRNdZiOmdyUJE3mFNrqagnDH4QyScPx-viver2-y1W_jVmMD7vNOL9_AZ8t1KS75BkCW6VtA9HB3D9eduMKe_Y9aZW_exIWQGBsuWeBRb4q8kagsOecoxTd4dNKLKJPvMI0KIq81ZRX6hfISkfnn-b5phWX4G5ysKipC3z-BqkpgKA)

Mermaid code of visual overview:
```
graph TB;
	vpcflowlogs[VPC Flow Logs]
	kdf[Amazon Data Firehose]
	splunk[Splunk]
	s3Backsplash[(Firehose Backsplash Bucket)]
	vpcflowlogs-->kdf
	kdf-->|HEC|splunk
	kdf-->|On failure sending to Splunk|s3Backsplash
```

## Splunk Dashboard

There is code for a Splunk Dashboard Studio dashboard located in https://github.com/splunk/splunk-aws-gdi-toolkit/blob/main/VPCFlowLogs-Firehose-Resources/splunkDashboard.json that can be used to check the health of the different events coming in through this method.

## Deployment Instructions

Instructions to deploy this ingestion method depend on what type of data (data sourcetype essentially) you are looking to send to Splunk.

### Deployment Instructions

These instructions are for configuring [AWS VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) to be sent to Splunk.  VPC Flow Logs are a logging source, designed to capture network traffic metadata from AWS VPCs, subnets, and/or ENIs.  VPC Flow Logs can be thought of as a combination of netflow and basic firewall logs, in the cloud, similar to what [netflow](https://en.wikipedia.org/wiki/NetFlow) is for on-prem networks.  It can be helpful from a security perspective to help monitor for unwanted or unauthorized network access, a compliance perspective to record network traffic, and an operational perspective to troubleshoot networking issues.

1. Install the [Splunk Add-on for Amazon Web Services (AWS)](https://splunkbase.splunk.com/app/1876/).
	- If you use Splunk Cloud, install the add-on on the ad-hoc search head or ad-hoc search head cluster.
	- If you do not use Splunk Cloud, install this add-on on the HEC endpoint (probably either the indexer(s) or heavy forwarder), your indexer(s), and your search head(s).
2. Configure any firewall rules in front of Splunk to receive data from Amazon Data Firehose.
	- Reference the [AWS documentation](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc) for the IP ranges required.  Make sure to add the IP ranges from the region you'll be deploying the CloudFormation to.
	- If you use Splunk Cloud, you'll want to add the relevant IP range(s) to the HEC feature in the IP allowlist.
	- If you do not use Splunk Cloud, you'll need to consult with your Splunk Architect, Splunk Admin, and/or network team to determine which firewall rules to change and where.
3. Create a HEC token with [Indexer acknowledgment](https://docs.splunk.com/Documentation/SplunkCloud/Latest/Data/AboutHECIDXAck) turned on, in Splunk to ingest the events, with these specific instructions:
	- Make sure to enable indexer acknowledgment.
	- Set the source name override to something descriptive such as `aws_vpc_flow_logs`.
	- Set the sourcetype to `aws:cloudwatchlogs:vpcflow`.
	- Select the index you want the data to be sent to.
	- Amazon Data Firehose does check the format of the tokens, so we recommend letting Splunk generate this rather than setting it manually through inputs.conf.
	- If you use Splunk Cloud, follow [these instructions](https://docs.splunk.com/Documentation/SplunkCloud/latest/Data/UsetheHTTPEventCollector#Create_an_Event_Collector_token_on_Splunk_Cloud_Platform)
	- If you do not use Splunk Cloud, the HEC token will need to be created on the Splunk instance that will be receiving this data (probably either the indexer(s) or a heavy forwarder).  Instructions for this can be found [here](https://docs.splunk.com/Documentation/Splunk/latest/Data/UsetheHTTPEventCollector).
4. Deploy the [VPCFlowLogs-Firehose-Resources/kdfToSplunk.yml](https://github.com/splunk/splunk-aws-gdi-toolkit/blob/main/VPCFlowLogs-Firehose-Resources/kdfToSplunk.yml) CloudFormation Template in each region in each account that VPC Flow Logs need to be collected from.  This will create the necessary resources to receive the VPC Flow Logs and send them to Splunk over HEC.   Specifically for VPC Flow Logs to be sent to Splunk, these parameters need to be set:
	- splunkHECEndpoint: `https://{{url}}:{{port}}`
		- For Splunk Cloud, this will be `https://http-inputs-firehose-{{stackName}}.splunkcloud.com:443`, where `{{stackName}}` is the name of your Splunk Cloud stack.
		- For non-Splunk Cloud deployments, consult with your Splunk Architect or Splunk Admin.
	- splunkHECToken: The value of the HEC token from step 3
	- stage: If this is going into production, set this to something like `prod`
5. Configure VPC Flow Logs to be sent to the Amazon Data Firehose deployed in step 4.  Example code is available here: [VPCFlowLogs-Firehose-Resources/vpcFlowLogsToKDF.yml](https://github.com/splunk/splunk-aws-gdi-toolkit/blob/main/VPCFlowLogs-Firehose-Resources/vpcFlowLogsToKDF.yml).  Specifically with this CloudFormation template, the following parameters need to be set:
	- kdfArn: The ARN of the Amazon Data Firehose configured in step 4.
	- vpcFlowLogResourceId: The ID of the subnet, network interface, or VPC for which you want to create a flow log. Taken straight from the parameter named `resourceId` in the AWS documentation.
	- vpcFlowLogResourceType: The type of resource for which to create the flow log. Select NetworkInterface if you specified an ENI for vpcFlowLogResourceId, "Subnet" if you specified a subnet ID for vpcFlowLogResourceId, or "VPC" if you specified a VPC ID for vpcFlowLogResourceId"
	- stage: If this is going into production, set this to something like `prod`
6. Verify the data is being ingested.  The easiest way to do this is to wait a few minutes, then run a search like `index={{splunkIndex}} sourcetype=aws:cloudwatchlogs:vpcflow | head 100`, where `{{splunkIndex}}` is the destination index selected in step 3.

#### Example VPC Flow Log Deployment via AWS CLI:

- Deploy kdfToSplunk.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-vpcflowlog-kdf-to-splunk --capabilities CAPABILITY_NAMED_IAM --template-body file://kdfToSplunk.yml --parameters ParameterKey=cloudWatchAlertEmail,ParameterValue=jsmith@contoso.com ParameterKey=contact,ParameterValue=jsmith@contoso.com ParameterKey=splunkHECEndpoint,ParameterValue=https://http-inputs-firehose-contoso.splunkcloud.com:443 ParameterKey=splunkHECToken,ParameterValue=01234567-89ab-cdef-0123-456789abcdef ParameterKey=stage,ParameterValue=prod 

````

- Deploy vpcFlowLogsToKDF.yml: 
```bash
aws cloudformation create-stack --region us-west-2 --stack-name splunk-vpcflow-to-kdf --template-body file://vpcFlowLogsToKDF.yml --parameters ParameterKey=contact,ParameterValue=jsmith@contoso.com ParameterKey=kdfArn,ParameterValue=arn:aws:firehose:us-west-2:0123456789012:deliverystream/0123456789012-us-west-2-vpcflow2-firehose ParameterKey=vpcFlowLogResourceId,ParameterValue=vpc-0123456789abcdef0  ParameterKey=vpcFlowLogResourceType,ParameterValue=VPC ParameterKey=stage,ParameterValue=prod  
````

## Uninstallation Instructions

1. For each VPC Flow Log configuration, remove the Flow Log or point it to a destination that is not Amazon Data Firehose.
2. Empty the bucket named `{{accountId}}-{{region}}-vpcflowlog-firehose-backsplash-bucket` of all files.
3. Delete the CloudFormation stack that deployed the resources in kdfToSplunk.yml.
4. Delete the HEC token that was deployed to Splunk to ingest the data.
5. Remove any firewall exceptions that were created for Amazon Data Firehose to send to Splunk over HEC.

## FAQ
- **What if I want to send data to [Edge Processor](https://docs.splunk.com/Documentation/SplunkCloud/latest/EdgeProcessor/AboutEdgeProcessorSolution)?**  The recommended way to get the data to Edge Processor is to set up the architecture defined in [the EP SVA](https://docs.splunk.com/Documentation/SVA/current/Architectures/EdgeProcessor#HTTP_Event_Collector_.28HEC.29), with Firehose acting as the HEC source.  You will need to configure a signed certificate on the load balancer since Amazon Data Firehose requires the destination it's sending to to have a signed certificate and appropriate DNS entry.  The DNS Round Robin architecture could also be used.
- **What if I want to send data to [Ingest Processor](https://docs.splunk.com/Documentation/SplunkCloud/latest/IngestProcessor/AboutIngestProcessorSolution)?**  To get data to Ingest Processor, first send it to the Splunk Cloud environment like normal, then when creating the pipeline to interact with the data specify a partition that will apply the data being sent from the Splunk AWS GDI Toolkit.  For more information on how to do this, refer to the [Ingest Processor documentation](https://docs.splunk.com/Documentation/SplunkCloud/latest/IngestProcessor/CreatePipeline#Steps).

## Troubleshooting

- **The CloudFormation template fails to deploy when I try to deploy it.**. 
	- Verify that the role you are using to deploy the CloudFormation template has the appropriate permissions to deploy the resources you're trying to deploy.
	- Verify that the parameters are set correctly on the stack.
	- Also, in the CloudFormation console, check the events on the failed stack for hints to where it failed.
	- Also see the official [Troubleshooting CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html) documentation.
- **Events aren't getting to Splunk.  What should I check?**  In this order, check the following:
	1. That the CloudFormation template deployed without error.
	2. That the parameters (especially splunkHECEndpoint and splunkHECToken) are correct.
	3. That the event source (ex GuardDuty or Security Hub) are generating events and sending to CloudWatch Events.
	4. That there are no errors related to ingestion in Splunk.
	5. That any firewall ports are open from Firehose to Splunk.
- **Not all of the events are getting to Splunk or Amazon Data Firehose is being throttled.**
	- Amazon Data Firehose has a number of [quotas](https://docs.aws.amazon.com/firehose/latest/dev/limits.html) associated with each Firehose.  You can check whether you're being throttled by navigating to the monitoring tab in the AWS console for the Firehose and checking if the "Throttled records (Count)" value is greater than zero.  If the Firehose is being throttled, you can use the [Kinesis Firehose Service quota increase form](https://console.aws.amazon.com/support/home#/case/create?issueType=service-limit-increase&limitType=service-code-kinesis-firehose) to request that quota be increased.