# Sceptre Basics

Sceptre is an orchestration tool for AWS CloudFormation templates. It helps you manage the creation, modification and deletion of CF stacks.

Sceptre allows us to pull in variable values from different sources like the SSM parameter store and inject them into the CF templates.

When you combine Sceptre with Jinja (aka 'j2') scripting, you can add programmatic logic to your CF templates (e.g. Loops, if-else statements, etc.)

[Official Sceptre docs](https://docs.sceptre-project.org/)
[Official Jinja docs](https://jinja.palletsprojects.com/en/3.1.x/templates/)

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
# config/config.yaml
project_code: 'uc3-dmp-hub'
region: 'us-west-2'
```

Each subdirectory CAN contain its own config.yaml as well. The values in the subdirectory file are combined with (or replace) the values from the config.yaml in the parent directory.

See the [Stack Group Config docs](https://docs.sceptre-project.org/4.1.0/docs/stack_group_config.html) for the full list of possible config settings.

**Note:** Sceptre automatically places a copy of your compiled CF templates into an S3 bucket. If you do not specify a `template_bucket_name` in the config file, Sceptre will create one for you automatically. In the example above, a bucket is not specified, so Sceptre automatically created `uc3-dmp-hub-cf-bucket`. 

Sceptre allows you to organize your configuration files into subdirectories. This allows us to make logical groupings of our configuration files so that we can have configuration broken up by environment or version. For example:
```
# config/config.yaml
project_code: 'uc3-dmp-hub'
region: 'us-west-2'

# config/dev/config.yaml
sceptre_user_data:
  vpc_id: !stack_output_external cdl-uc3-dev-vpc-stack::vpc
  ssm_path: '/uc3/dmp/hub/dev/'

# config/stg/config.yaml
sceptre_user_data:
  vpc_id: !stack_output_external cdl-uc3-stg-vpc-stack::vpc
  ssm_path: '/uc3/dmp/hub/stg/'
```

### Stack configuration

Stack configuration is where you define specific variables that are required by the resources you want to create. For example an EC2 instance size, the ARN of an S3 bucket, etc.

A stack configuration can make use of variables you have defined in your StackGroup configuration or through Sceptre resolvers which help you fetch variables from other places like an SSM parameter store or the Outputs of other CF stacks. For example
```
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

### Sceptre resolvers

Sceptre, and this repo in particular, provide several types of resolvers that you can use to fetch variables from various places instead of hard coding them in your configuration. For example, the Sceptre `stack_output` resolver allows us to inject the ARN of the S3 bucket from the example above into another template. 

Here are a few examples of resolvers in use within a Stack configuration:
```
# config/dev/foo.yaml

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

## CloudFormation Templates
