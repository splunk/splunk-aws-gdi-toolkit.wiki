# Splunk AWS GDI Toolkit

The Splunk AWS GDI Toolkit is a set of resources designed to organizations easily ingest data from AWS into Splunk to improve visibility, observability, and monitoring from AWS accounts.  The toolkit consists of a series of CloudFormationt templates to enable service and get the data from those services into Splunk.  These templates can also serve as a reference or starting point for organizations looking for use-cases that aren't exactly met by the Splunk AWS GDI Toolkit.

The goals of this toolkit are to:
- Augment the [Splunk Cloud Data Manager](https://docs.splunk.com/Documentation/DM/latest/User/About) with CloudFormation templates to enable [pre-requisites for getting data in from single AWS accounts](https://docs.splunk.com/Documentation/DM/latest/User/AWSPrerequisites).
- Follow [AWS best practices]((https://aws.amazon.com/solutions/implementations/aws-landing-zone/)) for getting data in from multiple AWS accounts utilizing [AWS Organizations](https://aws.amazon.com/organizations/).
- Combine the best of [Splunk Cloud Data Manager](https://docs.splunk.com/Documentation/DM/latest/User/About), [Splunk Trumpet](https://github.com/splunk/splunk-aws-project-trumpet), and [Grand Central](https://splunkbase.splunk.com/app/5157/).

PRs are open, and feel free to reach out to me over the [Splunk Usergroups Slack](https://docs.splunk.com/Documentation/Community/current/community/Chat) if you have questions, comments, or concerns!


## Wiki index
- [Single AWS Account Ingestion](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/Single-AWS-Account-Ingestion)
- [Multi-Account - CloudTrail](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/Multi-Account-CloudTrail)
- [Splunk Cloud Data Manager](https://github.com/pdreeves/splunk-aws-gdi-toolkit/wiki/Splunk-Cloud-Data-Manager)

## When to use Splunk Data Manager or Splunk AWS GDI Toolkit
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