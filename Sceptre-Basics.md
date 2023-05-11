[<- Home](Home)

# Sceptre basics

Sceptre is an orchestration tool for AWS CloudFormation templates. It helps you manage the creation, modification and deletion of CF stacks.

Sceptre allows us to pull in variable values from different sources like the SSM parameter store and inject them into the CF templates.

When you combine Sceptre with Jinja (aka 'j2') scripting, you can add programmatic logic to your CF templates (e.g. Loops, if-else statements, etc.)

- [Official Sceptre docs](https://docs.sceptre-project.org/)
- [Official Jinja docs](https://jinja.palletsprojects.com/en/3.1.x/templates/)

You can use the [docs/sceptre_basics directory](https://github.com/CDLUC3/uc3-sceptre-utils/tree/main/docs/sceptre_basics) in this repo as a template to start playing around with Sceptre and CloudFormation

## Prerequisites

You will need to install the following on your machine:
- **AWS credentials** You must have your [AWS credentials setup on your system](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html) in order to build the application and infrastructure. When you sign in to the AWS account via SSO you will have the option to copy/paste your credentials into terminal.
- **AWS CLI v2** You will also need to install the [AWS CLI v2](https://aws.amazon.com/cli/)
- **Python** Ensure Python is installed: `python --version`.If not install it via home-brew or whatever package manage you prefer
- **PipEnv** pipenv is a Python package manager. To install it run: `pip install --user pipenv`
- **Sceptre** Then install Sceptre: `pip install sceptre`
- **Uc3 Sceptre Utils** Optionally install the Sceptre hooks and resolvers defined in this repository.
  - Clone this repo
  - Build and install the python based resolvers and hooks for Sceptre: `cd uc3-sceptre-utils && pip install ./`

## Directory structure

Sceptre is divided up into 2 core components. YAML configuration files and CloudFormation templates (yaml or json). It expects all of your configuration files to reside within a `config/` directory and all of the CF templates in a `templates/` directory which both stem off of the project root.

For example:
```
my_project
  |
  |
   ------ config
  |
  |
   ------ templates
```

## Configuration

Sceptre uses configuration YAML files that work in conjunction with standard CloudFormation templates. They allow us to pull in variables from various locations (e.g. SSM, other CloudFormation stacks, etc.) and inject them into the CloudFormation templates as parameters.

Sceptre organizes configuration into 2 types: StackGroup config `config.yaml` and Stack config (e.g. `s3.yaml`).

StackGroup configuration (always named `config.yaml`) is used to define how you want Sceptre to handle your CloufFormation Stacks and acts as a place to define variables that will get used by many stacks in your project. For example, a variable like `vpc_id: !stack_output_external cdl-uc3-dev-vpc-stack::vpc` will likely be used across many of your CF templates/stacks. 

Stack configuration "uses" variables defined in your StackGroup configuration along with variables you define that are specific to the resources you are creating in that particular stack/template. For example `TokenValidityUnits: 'minutes'` is likely only useful to a template defining a Cognito User Pool.

Sceptre allows you to create subdirectories in the `config/` directory to help group your templates logically. For example you could create `config/dev/` and `config/prd/` to organize things by environment, etc. For example:

```
my_project/
  |
   --- config/
         |
          ---- config.yaml
         |
          ---- dev/
                |
                 ----- config.yaml
                |
                 ----- foo/
                          |
                           ---- config.yaml
                          |
                           ---- lambda.yaml
                |
                 ----- foo2/
                          |
                           ---- config.yaml
                          |
                           ---- cloudfront.yaml
```

Sceptre handles your StackGroup configuration files similar to the way a browser handles cascading style sheets, so you should be thoughtful about the way you organize these config directories and where you define certain variables. For example if we defined a `sceptre_user_data` variable `foo: bar` in `config/dev/config.yaml` and also defined it in `config/dev/foo/config.yaml` as `foo: baz` then when we run `sceptre create dev/foo/lambda.yaml` it will use `foo: baz`

### StackGroup configuration

Every project must have a base `config/config.yaml` which defines the name of your project.For example:
```
# ./config/config.yaml
project_code: 'uc3-dmp-hub'
region: 'us-west-2'
```

Each subdirectory CAN contain its own config.yaml as well. The values in the subdirectory file are combined with (or replace) the values from the config.yaml in the parent directory.

See the [Stack Group Config docs](https://docs.sceptre-project.org/4.1.0/docs/stack_group_config.html) for the full list of possible config settings.

**Note:** Sceptre automatically places a copy of your compiled CF templates into an S3 bucket. If you do not specify a `template_bucket_name` in the config file, Sceptre will create one for you automatically. In the example above, a bucket is not specified, so Sceptre automatically created `uc3-dmp-hub-cf-bucket`. 

Sceptre allows you to organize your configuration files into subdirectories. This allows us to make logical groupings of our configuration files so that we can have configuration broken up by environment or version. For example:
```
# ./config/config.yaml
project_code: 'uc3-dmp-hub'
region: 'us-west-2'
```
```
# ./config/dev/config.yaml
sceptre_user_data:
  vpc_id: !stack_output_external cdl-uc3-dev-vpc-stack::vpc
  ssm_path: '/uc3/dmp/hub/dev/'
```
```
# ./config/stg/config.yaml
sceptre_user_data:
  vpc_id: !stack_output_external cdl-uc3-stg-vpc-stack::vpc
  ssm_path: '/uc3/dmp/hub/stg/'
```

### Stack configuration

Stack configuration is where you define specific variables that are required by the resources you want to create. For example an EC2 instance size, the ARN of an S3 bucket, etc.

A stack configuration can make use of variables you have defined in your StackGroup configuration or through Sceptre resolvers which help you fetch variables from other places like an SSM parameter store or the Outputs of other CF stacks. For example
```
# ./config/dev/s3.yaml
template:
  path: s3.yaml
  type: file

parameters:
  SsmPath: !stack_attr sceptre_user_data.ssm_path

  LogBucketObjectLifeSpan: '90'
```

The `template` definition is required! This is where you link the configuration to a CF template. Sceptre assumes that the template lives in the `my_project/templates/` directory.

The `parameters` section MUST match the `Parameters:` defined on the CF template. In the example above, the CF template would look like this:
```
# ./templates/s3.yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: 'S3 buckets both public (app files) and private (CodePipeline, CodeBuild, etc.)'

Parameters:
  SsmPath:
    Type: 'String'

  LogBucketObjectLifeSpan:
    Type: 'Number'
    Default: 30

Resources:
  ...
```

See the [Stack configuration docs](https://docs.sceptre-project.org/4.1.0/docs/stack_config.html) for the full list of available options.

### Resolvers

Sceptre, and this repo in particular, provide several types of resolvers that you can use to fetch variables from various places instead of hard coding them in your configuration. For example, the Sceptre `stack_output` resolver allows us to inject the ARN of the S3 bucket from the example above into another template. 

Here are a few examples of resolvers in use within a Stack configuration:
```
# ./config/dev/foo.yaml
template:
  path: foo.yaml
  type: file

parameters:
  # !stack_attr allows you to access information defined within your StackGroup configuration. This example pulls in the
  # SSM path prefix (e.g. /uc3/dmp/hub/dev/) from the sceptre_user_data dictionary defined in the stack group
  SsmPath: !stack_attr sceptre_user_data.ssm_path

  # !stack_output allows you to pull in the value of another stack's Outputs (the template must be part of the current Sceptre project)
  S3LogBucketId: !stack_output dev/regional/s3.yaml::S3LogBucketId

  # !stack_output_external allows you to pull in the Output value of a stack defined outside of the current project. For example
  # the VPC was defined in a Sceptre project managed by IAS
  VpcId: !stack_output_external cdl-uc3-dev-vpc-stack::vpc  
  
  # !ssm_parameter (provided by this repo) allows you to fetch values from the SSM parameter store
  AdminEmail: !ssm_parameter /uc3/dmp/hub/dev/AdminEmail
```

For more info see the [resolver docs](https://docs.sceptre-project.org/4.1.0/docs/resolvers.html)

### Hooks

Sceptre provides several hooks that you can use to perform actions before or after a stack event. While CloudFormation can build AWS resources for you, it cannot do things like upload files to an S3 bucket or seed a database. To automate those types of activities, you can use hooks.

For example suppose our CF template creates a Dynamo DB Table and we want to seed it with data (assuming we have no snapshot to work with):
```
# ./config/dev/dynamo.yaml
template:
  path: dynamo.yaml
  type: file

parameters:
  DynamoTableClass: 'STANDARD'
  DynamoEnableContributorInsights: 'true'
  DynamoEnablePointInTimeRecovery: 'false'
  DynamoBillingMode: 'PROVISIONED'
  DynamoReadCapacityUnits: '16'
  DynamoWriteCapacityUnits: '60'

hooks:
  after_create:
    # Add seed records to the table
    - !cmd './seed_dynamo.sh dev DMPHub dmphub-dev.cdlib.org'
```
```
# ----------------------
# ./seed_dynamo.sh
if [ $# -ne 1 ]; then
  echo 'Wrong number of arguments. Expecting 1: the environment (e.g. `seed_dynamo.sh dev`)'
  exit 1
fi

SSM_PATH_DYNAMO="/uc3/dmp/hub/$1/DynamoTableName"

echo "Looking for Dynamo Table name at $SSM_PATH_DYNAMO"
echo "----------------------------------------------------------------------------"
DYNAMO_TABLE=$(echo `aws ssm get-parameter --name $SSM_PATH_DYNAMO | jq .Parameter.Value | sed -e "s/\"//g"`)

if [ -z $DYNAMO_TABLE ]; then echo "No Dynamo Table name found in SSM!"; exit 1; fi

echo "Seeding $DYNAMO_TABLE ..."
# Insert the seed record for the DMPTool application
aws dynamodb put-item --table-name $DYNAMO_TABLE  \
    --item \
        "{\"PK\":{\"S\":\"FOO\"},\"SK\":{\"S\":\"BAR\"},\"key1\":{\"S\":\"val1\"},\"key2\":{\"S\":\"val2\"}}"
echo 'Done.'
```

For more info see the [hooks documentation](https://docs.sceptre-project.org/4.1.0/docs/hooks.html)

## CloudFormation Templates

Sceptre expects to find you CF templates in the `my_project/templates/` directory. This directory should not contain subdirectories! 

Guidance on CloudFormation itself is beyond the scope of this wiki page (there are far too many AWS resources!). 

For documentation on CloudFormation see the following:
- [General CF template anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html) Start here!
- [Resource Specific documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)

Example CF template:
```
AWSTemplateFormatVersion: '2010-09-09'
Description: 'WAF for DMPTool/DMPHub'

# This is where your sceptre config's `parameters` are pulled in. They are referenced in the 'Resources' section by using either `!Ref` or `!Sub`
Parameters:
  Scope:
    Type: 'String'
    Default: 'REGIONAL'
    AllowedValues:
      - 'CLOUDFRONT'
      - 'REGIONAL'

  SampledRequestsEnabled:
    Type: 'String'
    Default: 'false'
    AllowedValues:
      - 'true'
      - 'false'

  CloudWatchMetricsEnabled:
    Type: 'String'
    Default: 'false'
    AllowedValues:
      - 'true'
      - 'false'

# This is where you define the resources you want to create/manage
Resources:
  # -----------------------------------------------------------
  # Web Application Firewall (WAF) - Stops malicious actors/bots from reaching application
  #   See: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/AWS_WAFv2.html
  # -----------------------------------------------------------
  WafRegional:
    Type: 'AWS::WAFv2::WebACL'
    Properties:
      Name: !Sub "${AWS::StackName}-Cloudfront-WAF"
      DefaultAction:
        Allow: {}
      Scope: !Ref Scope
      VisibilityConfig:
        SampledRequestsEnabled: !Ref SampledRequestsEnabled
        CloudWatchMetricsEnabled: !Ref CloudWatchMetricsEnabled
        MetricName: !Sub '${AWS::StackName}-waf-metric'
      Rules:
        - Name: 'AWS-AWSManagedRulesAmazonIpReputationList'
          Priority: 0
          OverrideAction:
            Count: {}
          VisibilityConfig:
            SampledRequestsEnabled: true
            CloudWatchMetricsEnabled: true
            MetricName: 'AWS-AWSManagedRulesAmazonIpReputationList'
          Statement:
            ManagedRuleGroupStatement:
              VendorName: 'AWS'
              Name: 'AWSManagedRulesAmazonIpReputationList'
              ExcludedRules: []
        - Name: 'AWS-AWSManagedRulesCommonRuleSet'
          Priority: 1
          OverrideAction:
            Count: {}
          VisibilityConfig:
            SampledRequestsEnabled: true
            CloudWatchMetricsEnabled: true
            MetricName: 'AWS-AWSManagedRulesCommonRuleSet'
          Statement:
            ManagedRuleGroupStatement:
              VendorName: 'AWS'
              Name: 'AWSManagedRulesCommonRuleSet'
              ExcludedRules: []
        - Name: 'AWS-AWSManagedRulesKnownBadInputsRuleSet'
          Priority: 2
          OverrideAction:
            Count: {}
          VisibilityConfig:
            SampledRequestsEnabled: true
            CloudWatchMetricsEnabled: true
            MetricName: 'AWS-AWSManagedRulesKnownBadInputsRuleSet'
          Statement:
            ManagedRuleGroupStatement:
              VendorName: 'AWS'
              Name: 'AWSManagedRulesKnownBadInputsRuleSet'
              ExcludedRules: []

# Outputs can be retrieved via the `!stack_output` or `!stack_output_external` resolvers. The additional 'Export' allows the value to be retrieved via the AWS CLI by the specified name
Outputs:
  WafId:
    Value: !GetAtt WafRegional.Id
  WafArn:
    Value: !GetAtt WafRegional.Arn
    Export:
       Name: !Sub "${AWS::StackName}-waf-arn"
```

## Sceptre commands

Sceptre can be used to create, update or delete CloudFromation stacks. 

You can run it for a single CF template or for a directory of templates (e.g. `sceptre update config/dev` will update every stack defined in that subdirectory)

The CF stack name will be derived from the StackGroup config. For example:
```
# ./config/config.yaml
project_code: 'my-project'
```
```
# ./config/dev/foo.yaml
template:
  path: foo.yaml
  type: file

parameters:
  Foo: bar
```

Will result in a stack name of `my-project-dev-foo`.

Sceptre is smart! If you reference another stack in your Stack configuration (e.g. `S3LogBucketId: !stack_output dev/s3.yaml::S3LogBucketId`) it will perform the same command on that stack as well. For example if you run:
`sceptre update config/dev/foo.yaml` it will first update the `s3.yaml` because it is a dependency of `foo.yaml`

**Warning** when you run `sceptre delete` on a template it will first delete any other stacks that are dependent on it~ For example if you delete the `s3.yaml` in the scenario above it will first delete `foo.yaml`

You can use the following commands:
- `sceptre create dev/` or `sceptre create dev/foo.yaml`
- `sceptre update dev/` or `sceptre create dev/foo.yaml`
- `sceptre delete dev/` or `sceptre create dev/foo.yaml`

**Note:** if you run `sceptre create` and it fails, you will need to run `sceptre delete` prior to re-running `sceptre create`. This is because the AWS CF stack was created even though the resources were not. 

Please refer to the [command line docs](https://docs.sceptre-project.org/4.1.0/docs/cli.html) for details