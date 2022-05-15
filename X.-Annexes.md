
# Table of contents

> * [Common Pulumi code snippets](#common-pulumi-code-snippets)
>	- [Cross referencing stacks](#cross-referencing-stacks)
>	- [Project config](#project-config)
> * [Helper methods](#helper-methods)
>	- [Unwrapping `Output<T>`](#unwrapping-outputt)
>	- [Getting consistent names and stack references regardless of the backend type](#getting-consistent-names-and-stack-references-regardless-of-the-backend-type)
> * [NPM `package.json` scripts](#npm-packagejson-scripts)
>	- [Core scripts](#core-scripts)
>	- [AWS scripts](#aws-scripts)
> * [Automation API](#automation-api)
>	- [Setting it up in Docker](#setting-it-up-in-docker)
>		- [Dockerfile for Automation API in a Lambda](#dockerfile-for-automation-api-in-a-lambda)
>	- [Setting the adequate IAM policies](#setting-the-adequate-iam-policies)
>	- [Using the Automation API in your code](#using-the-automation-api-in-your-code)
> * [Connecting TablePlus to RDS with SSH port-forwarding using AWS SSM](#connecting-tableplus-to-rds-with-ssh-port-forwarding-using-aws-ssm)
> * [Installing `session-manager-plugin`](#installing-session-manager-plugin)

# Common Pulumi code snippets
## Cross referencing stacks

```js
const yourStack = new pulumi.StackReference('your-stack-name')
```

The `yourStack` object is similar to this:

```js
{
	id: 'some-string',
	name: 'some-string',
	outputs: {
		'aurora-endpoint': 'some-string',
		'aurora-readonly-endpoint': 'some-string',
		'instance-1-endpoint': 'some-string',
		'private-bucket': 'some-string',
		'public-file-bucket': 'some-string',
		services: [
				'some-string',
				'some-string',
				'some-string',
				'some-string'
		]
	},
	urn: 'some-string'
}
```

Outputs cannot be accessed explicitly. Instead, you must use the __`getOutput`__ method:

```js
const endpoint = yourStack.getOutput('aurora-endpoint')
```

## Project config

```js
const pulumi = require('@pulumi/pulumi')
const aws = require('@pulumi/aws')

const ENV = pulumi.getStack()
const PROJ = pulumi.getProject()
const PROJECT = `${PROJ}-${ENV}`
const REGION = aws.config.region
const ACCOUNT_ID = aws.config.allowedAccountIds[0]
```

# Helper methods
## Unwrapping `Output<T>`

The `unwrap` is similar to `pulumi.ouput` and `pulumi.all`, but goes the extra mile by also unwrapping the object's properties (if they were also outputs). This is especially usefull when dealing with Output of arrays. `unwrap` signature:

```js
unwrap(o:Object[, fn:Function|props:[String]]): Output
```

Where:
- `o` is expected to be a Pulumi Output, but it could also be any object or promise.
- `fn` is a mapping function that maps `o` to another object (no primitive types allowed). If the underlying type of `o` is an array, this mapping function is applied to each array item.
- `props`: Filtered list of mapping properties. For example, `unwrap(o, x => ({ id:x.id, name:x.name }))` is similar to `unwrap(o, ['id', 'name'])`

Examples:

```js
const { unwrap } = require('@cloudlessopenlabs/pulumix')

const resource01 = ... // Output of type { id: Output<Number>, name:Output<String>, ...  }
const resource02 = ... // Output of arrays of items of type { id: Output<Number>, name:Output<String>, ... }

unwrap(resource01).apply(console.log) // -> { id:1, name:'hello', age:40 }
unwrap(resource02).apply(console.log) // -> [{ id:1, name:'hello', age:40 }, { id:2, name:'world', age:50 }]
unwrap(resource01, x => ({ id:x.id })).apply(console.log) // -> { id:1 }
unwrap(resource01, ['id']).apply(console.log) // -> { id:1 }
unwrap(resource02, x => ({ id:x.id })).apply(console.log) // -> [{ id:1 }, { id:2 }]
unwrap(resource02, ['id']).apply(console.log) // -> [{ id:1 }, { id:2 }]
```

## Getting consistent names and stack references regardless of the backend type

Something that is really poorly engineered in Pulumi is the cross-stack referencing. By default, the Pulumi backend is managed by Pulumi itself at https://app.pulumi.com/. You must first create an account there (and possibly an organization). Moving from there, when you which to reference a project's stack into another, you use the following API:

```js
const myOtherProdStack = new pulumi.StackReference('my-org/my-project/prod')
```

This convention creates the illusion that this stack is located under a file structure, but this is misleading. In reality, this stack's state (refered as the _checkpoint_ file) only contains the stack (`prod` in our case). This file is stored under the propritary Pulumi backend which looks like a filesystem.

However, Pulumi is configured to use a different backend, this filesystem feature is lost. A custom backend is just a plain storage. It can only store checkpoint files, which are flat, which means that the input of the `StackReference` API can only be a stack rather than the combination of an organization, project and stack (NOTE: organizations are not supported with custom backends). 

To overcome, this issue, the hack consists in including the project name in the stack name. Instead of using a stack named `prod`, use a stack named `my-project.prod`.

Referencing this stack becomes:

```js
const myOtherProdStack = new pulumi.StackReference('my-project.prod')
```

Because this is inconsistent, we created a 

# NPM `package.json` scripts

This sections describe 2 categories of NPM scripts:
- [Core scripts](#core-scripts): Those scripts helps managing Pulumi (e.g., deployement, unblocking stack, ...).
- [AWS scripts](#aws-scripts): Those scripts helps managing AWS specific tasks (e.g., starting a port-forwarding via AWS SSM).

## Core scripts

```js
{
	"scripts": {
		"up": "func() { pulumi up -s YOUR_ORG/$1 -y; }; func",
		"prev": "func() { pulumi preview -s YOUR_ORG/$1; }; func",
		"out": "func() { pulumi stack output -s YOUR_ORG/$1; }; func",
		"refresh": "func() { pulumi refresh -s YOUR_ORG/$1 -y; }; func",
		"blast": "func() { pulumi destroy -s YOUR_ORG/$1; }; func",
		"clean": "func() { cp Pulumi.$1.yaml Pulumi.$1.backup.yaml; pulumi stack rm YOUR_ORG/$1; cp Pulumi.$1.backup.yaml Pulumi.$1.yaml; rm -rf Pulumi.$1.backup.yaml; }; func",
		"import": "func() { pulumi stack export -s YOUR_ORG/$1 > stack.json; }; func",
		"export": "func() { pulumi stack import -s YOUR_ORG/$1 --file stack.json; }; func",
		"rm_pending_ops": "func() { node -e \"require('fs').writeFileSync('./stack.json',JSON.stringify((()=>{const s=require('./stack.json');delete(s.deployment.pending_operations);return s;})(), null, '  '));\"; }; func",
		"unlock": "func() { npm run import $1;npm run rm_pending_ops;npm run export $1;rm -rf ./stack.json; }; func",
		...
	}
}
```

> __NOTE__: When your stack lives under an organization, the stack must be prefixed with your organization's name. In the samples above, replace `YOUR_ORG` with your organization's name. If you wish to use your default Pulumi account, then delete the `YOUR_ORG/` prefix.

- `npm run up dev`: Deploys the dev stack.
- `npm run prev dev`: Previews the dev stack.
- `npm run out dev`: Prints the dev stack's outputs. 
- `npm run refresh dev`: Update the Pulumi stack using the real stack as reference. Used to remove drift. This has no consequences on your physical files.
- `npm run blast dev`: Destroys the dev stack.
- `npm run remove dev`: Removes the dev stack.
- `npm run import dev`: Imports the Pulumi dev state into a local `./stack.json` file. Use this to inspect all resources or to fix a `pending_operations` issues.
- `npm run export dev`: Exports the local `./stack.json` file to the Pulumi dev state.
- `npm run rm_pending_ops`: Removes the `deployment.pending_operations` property from the `./stack.json` file. This is usefull when we're trying to unlock a Pulumi deployment.
- `npm run unlock dev`: Runs the following operations in sequence:
	- `npm run import dev`: Pulls the `./stack.json`.
	- `npm run rm_pending_ops`: Updates the `./stack.json` by removing its `deployment.pending_operations` property.
	- `npm run export dev`: Uploads the `./stack.json` back to the Pulumi project to fix the `pending_operations` issue.
	- `rm -rf ./stack.json`: Deletes the `./stack.json` file.

## AWS scripts

> __WARNING:__ Those scripts assume that the following CLI tools are installed:
>	- `AWS CLI v2`
>	- `Session Manager plugin` for the AWS CLI. This is required by the `ssh` and `pf` script below. To learn how to install this plugin, please refer to the [Installing `session-manager-plugin`](#installing-session-manager-plugin) section.
>	- The user is using an AWS profile that grant enough access to their AWS account (TIP: Execute `npx switch-profile` in your terminal to ease that process).  

```js
{
	"scripts": {
		"id": "func() { aws ec2 describe-instances --region ap-southeast-2 --filter \"Name=tag:Name,Values=name-tag-on-EC2-$1\" --query \"Reservations[].Instances[?State.Name == 'running'].InstanceId[]\" --output text; }; func",
		"rds": "func(){ aws rds describe-db-clusters --region ap-southeast-2 --query 'DBClusters[].{DBClusterIdentifier:DBClusterIdentifier,Endpoint:Endpoint,ReaderEndpoint:ReaderEndpoint} | [?DBClusterIdentifier == `rds-cluster-name-'$1'`]' | grep -Eo '\"Endpoint\":\\s\"(.*?)\\.com' | cut -c 14-; };func",
		"ssh": "func() { aws ssm start-session --region ap-southeast-2 --target $(npm run id $1 | tail -1); }; func",
		"pf": "func(){ echo Forwarding traffic from local port $2 to $1 EC2 on port 22; aws ssm start-session --region ap-southeast-2 --target $(npm run id $1 | tail -1) --document-name AWS-StartPortForwardingSession --parameters '{\"portNumber\":[\"22\"], \"localPortNumber\":[\"'$2'\"]}'; };func",
		"conn": "func(){ ssh ec2-user@localhost -p $3 -N -L $2:$(npm run rds $1 | tail -1):3306 -i ~/.ssh/your_id_rsa; }; func",
		...
	}
}
```

Where the following tokens must be replaced with your own:
- `name-tag-on-EC2`: The bastion server is supposed to run in an EC2 instance that has a `Name` tag that uses this naming convention: `<name-tag-on-EC2>-${env}`.
- `rds-cluster-name`: The RDS cluster name should uses this naming convention: `<rds-cluster-name>-${env}`.

Commands description:
- `npm run id dev`: Gets the EC2 instance ID. __IMPORTANT NOTE:__ This script assumes that:
	- The EC2 instance has been tagged with a `Name`, and that name is configured in that script.
	- The region is `ap-southeast-2`. Change this if that's not the case.
- `npm run rds dev`: Gets the RDS endpoint. __IMPORTANT NOTE:__ This script assumes that:
	- The region is `ap-southeast-2`. Change this if that's not the case.
- `npm run ssh dev`: SSH to the EC2 instance via SSM session manager. __IMPORTANT NOTE:__ This script assumes that:
	- The region is `ap-southeast-2`. Change this if that's not the case.
- `npm run pf dev 9999`: Starts a port-forwarding session via SSM. Traffic sent to `127.0.0.1:9999` is forwarded to the EC2 on port 22. __IMPORTANT NOTE:__ This script assumes that:
	- The region is `ap-southeast-2`. Change this if that's not the case.
- `npm run conn dev 3306 9999`: Starts a port-forwarding from `127.0.0.1:3306` to `127.0.0.1:9999`. Then, the traffic is sent via SSM to the bastion server where it forwarded to RDS. This command is usefull if you wish to test your SQL code locally. __IMPORTANT NOTE:__ This script assumes that:
	- The region is `ap-southeast-2`. Change this if that's not the case.
	- `npm run pf dev 9999` has been executed on another process to establish the secure connection via SSM on port `9999`.
	- There is a valid private RSA key in path `~/.ssh/your_id_rsa`.

> To learn how to configure Table Plus for port-forwarding, please refer to the [Connecting TablePlus to RDS with SSH port-forwarding using AWS SSM](#connecting-tableplus-to-rds-with-ssh-port-forwarding-using-aws-ssm) section.

# Automation API
## Setting it up in Docker
### Dockerfile for Automation API in a Lambda

The following example shows what a `Dockerfile` for an AWS Lambda would look like:

```dockerfile
FROM amazon/aws-lambda-nodejs:14.2021.09.29.20
ARG FUNCTION_DIR="/var/task"

# Pulumi setup
## 1. Configure the Pulumi environment variables
ENV PULUMI_SKIP_UPDATE_CHECK true
ENV PULUMI_HOME "/tmp"
ENV PULUMI_CONFIG_PASSPHRASE "your-passphrase"
## 2. Install Pulumi dependencies
RUN yum install -y \
	which \
	tar \
	gzip
## 3. Install Pulumi. All version at https://www.pulumi.com/docs/get-started/install/versions/
RUN curl -fsSL https://get.pulumi.com/ | bash -s -- --version 3.10.0 && \
	mv ~/.pulumi/bin/* /usr/bin

# Create function directory
RUN mkdir -p  ${FUNCTION_DIR}

# Install all dependencies
COPY package*.json ${FUNCTION_DIR}
RUN npm install --only=prod --prefix ${FUNCTION_DIR}

# Copy app files
COPY . ${FUNCTION_DIR}

# Set the CMD to your handler (could also be done as a parameter override outside of the Dockerfile)
CMD [ "index.handler" ]
```

Notice:
1. Environment variables:
	- `PULUMI_SKIP_UPDATE_CHECK` must be set to true to prevent the pesky warnings to update Pulumi to the latest version.
	- `PULUMI_HOME` must be set to a folder where the Lambda has write access (by default, it only has write access to the `/tmp` folder. Use EFS to access more options). The default PULUMI_HOME value is `~`. Unfortunately, Lambda don't have access to that folder. Not configuring the PULUMI_HOME variable would result in a `failed to create '/home/sbx_userxxxx/.pulumi'` error message when the lambda executes the `pulumi login file:///tmp/` command. For a detailed example of what files are contained inside this folder, please refer to [this document](https://gist.github.com/nicolasdao/6cdd85d94b8ee992297d351c248f4092#pulumi-files).
	- `PULUMI_CONFIG_PASSPHRASE` must be set, even if you don't use secrets, otherwise, you'll receive an `passphrase must be set with PULUMI_CONFIG_PASSPHRASE or PULUMI_CONFIG_PASSPHRASE_FILE environment variables` error message durin the `pulumi up` execution.
2. `bash -s -- --version 3.10.0`: Use the explicit version to make sure Pulumi's update don't break your code.
3. `mv ~/.pulumi/bin/* /usr/bin` moves the the executable files to where the lambda can access them (i.e., `/usr/bin`). 

## Setting the adequate IAM policies

Because Pulumi relies on the standard AWS SDK to access AWS's APIs, the appropriate policies must be set in your hosting environment. For example, in order to provision S3 buckets, the following policy must be attached:

```js
const createBucketsPolicy = new aws.iam.Policy(`create-bucket`, {
	path: '/',
	description: 'Allows the creation of S3 buckets',
	policy: JSON.stringify({
		Version: '2012-10-17',
		Statement: [{
			Action: [
				's3:CreateBucket',
				's3:Delete*',
				's3:Get*',
				's3:List*',
				's3:Put*'
			],
			Resource: '*',
			Effect: 'Allow'
		}]
	})
})
```

## Using the Automation API in your code

In you Lambda code, you can know use the Automation API, or call Pulumi via the `child_process` (which is actually what the automation API does):

```js
const { automationApi, aws:{ s3 } } = require('@cloudlesslabs/pulumix')

const main = async () => {
	const [errors, result] = await automationApi.up({ 
		project: 'my-project-name',
		provider: {
			name:'aws',
			version: '4.17.0' // IMPORTANT: This cannot be any version. Please refer to the note below.
		},
		stack: {
			name: 'dev',
			config: {
				'aws:region': 'ap-southeast-2',
				'aws:allowedAccountIds': [123456]
			}
		}, 
		program: async () => {
			const myBucket = await s3.bucket({
				name:'my-unique-website-name',
				website: {
					indexDocument: 'index.html'
				}
			})
			return myBucket
		} 
	})

	console.log(`Pulumi home dir: ${result.stack.workspace.pulumiHome}`)
	console.log(`Pulumi work dir(contains checkpoints): ${result.stack.workspace.workDir}`)
	console.log(`Pulumi output:`)
	console.log(result.outputs.myBucket.value)
	// Example
	// { 
	// 	id: 'lu-20210922kogrikvuow',
	// 	arn: 'arn:aws:s3:::lu-20210922kogrikvuow',
	// 	bucket: 'lu-20210922kogrikvuow',
	// 	bucketDomainName: 'lu-20210922kogrikvuow.s3.amazonaws.com',
	// 	bucketRegionalDomainName: 'lu-20210922kogrikvuow.s3.ap-southeast-2.amazonaws.com',
	// 	websiteDomain: 's3-website-ap-southeast-2.amazonaws.com',
	// 	websiteEndpoint: 'lu-20210922kogrikvuow.s3-website-ap-southeast-2.amazonaws.com'
	// }
}

```

console.log('RESULT')
	console.log(result)
	console.log('RESULT OUTPUTS')
	console.log((result||{}).outputs)

	// Clean Pulumi checkpoints
	const workspace = ((result||{}).stack||{}).workspace||{}
	const { pulumiHome, workDir } = workspace

> IMPORTANT: The `provider.version` required and is tied to the Pulumi version you're using (`3.10.0` in this example). Configuring the wrong AWS version will throw an error similar to [no resource plugin 'aws-v4.17.0' found in the workspace or on your $PATH](#no-resource-plugin-aws-v4170-found-in-the-workspace-or-on-your-path). To know which AWS version to use, set one up, deploy, and check the error message.

# Connecting TablePlus to RDS with SSH port-forwarding using AWS SSM

This assumes that:
- An RDS instance is hosted in a private subnet.
- A bastion with ID `i-12345` host hosted in the private subnet has been with AWS SSM to access the RDS instance in the `ap-southeast-2` region.

Run this command:

```
aws ssm start-session --region ap-southeast-2 --target i-12345 --document-name AWS-StartPortForwardingSession --parameters '{"portNumber":["22"], "localPortNumber":["9999"]}'
```

> FYI, this command is scripted in the [AWS scripts](#aws-scripts) section. Using those scripts:
>	- Use `npm run rds prod` to get the hostname of the RDS database, then use it to setup TablePlus.
>	- Use `npm run pf prod` to start port-forwarding using AWS SSM.

This starts a post-forwarding listener on 127.0.0.1:9999. Then configure Table Plus as follow:

<img width="500" alt="Screen Shot 2019-09-21 at 12 29 24" src="https://user-images.githubusercontent.com/3425269/163516840-ea94f2b5-5d2f-434b-b291-d3da5c34cadb.jpg">

# Installing `session-manager-plugin`

> Prerequisite: AWS CLI version 2 must be installed.

To use SSM locally, the `Session Manager plugin for AWS CLI` must be installed. You can check if that plugin is already installed by executing the following command:

```
session-manager-plugin
```

If the plugin is installed, a successfull message should be returned.

Otherwise, install this plugin as follow (for other OS than MacOS, please refer to [this doc](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)):

```
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac/sessionmanager-bundle.zip" -o "sessionmanager-bundle.zip"
unzip sessionmanager-bundle.zip
sudo ./sessionmanager-bundle/install -i /usr/local/sessionmanagerplugin -b /usr/local/bin/session-manager-plugin
```

Once that's done, configure your default AWS profile with a profile that can access your EC2 instance (tip: Use `npx switch-profile`), then run the following command:

```
aws ssm start-session --target <INSTANCE ID>
```

> __TIP__: Use the instance tag name rather then the instance ID. 
