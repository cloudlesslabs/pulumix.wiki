
# Table of contents

> * [Pulumi](#pulumi)
>	- [Cross referencing stacks](#cross-referencing-stacks)
>	- [Project config](#project-config)
> * [Helper methods](#helper-methods)
>	- [Resolving `Output<T>`](#resolving-outputt)
> * [Docker](#docker)
>	- [Pushing a new Docker image to a registry](#pushing-a-new-docker-image-to-a-registry)
>		- [Google Cloud Container Registry basic example](#google-cloud-container-registry-basic-example)
>		- [Passing environment variables to the Docker image rather than the Docker container](#passing-environment-variables-to-the-docker-image-rather-than-the-docker-container)
> * [NPM `package.json` scripts](#npm-packagejson-scripts)
>	- [Core scripts](#core-scripts)
>	- [AWS scripts](#aws-scripts)
> * [Automation API](#automation-api)
>	- [Setting it up in Docker](#setting-it-up-in-docker)
>		- [Dockerfile for Automation API in a Lambda](#dockerfile-for-automation-api-in-a-lambda)
>	- [Setting the adequate IAM policies](#setting-the-adequate-iam-policies)
>	- [Using the Automation API in your code](#using-the-automation-api-in-your-code)

# Pulumi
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
## Resolving `Output<T>`

To know more about the issue this helper fixes, please refer to this document: https://gist.github.com/nicolasdao/6cdd85d94b8ee992297d351c248f4092#the-outputt-type-the-pulumiinterpolate-and-apply-functions

```js
const pulumi = require('@pulumi/pulumi')

/**
 * Converts an Output<T> to a Promise<T>
 * 
 * @param  {Output<T>||[Output<T>]} 	resource
 * @return {Promise<T>||Promise<[T]>}
 */
const resolve = resource => new Promise((next, fail) => {
	if (!resource)
		next(resource)
	try {
		if (Array.isArray(resource)) {
			if (resource.every(r => r.apply))
				pulumi.all(resource).apply(data => next(data))	
			else
				Promise.all(resource.map(r => resolve(r))).then(data => next(data)).catch(fail)
		} else if (resource.apply)
			resource.apply(data => next(data))
		else
			next(resource)
	} catch(err) {
		fail(err)
	}
})

module.exports = {
	resolve
}
```

Use this helper as follow:

```js
const getAvailabilityZones = async () => {
	const [subnetsA, subnetsB] = await resolve([vpc.publicSubnets, vpc.privateSubnets])
	const subnets = [...subnetsA, ...subnetsB]
	const azs = []
	for (let i=0;i<subnets.length;i++) {
		const subnet = subnets[i].subnet
		const az = await resolve(subnet.availabilityZone)
		if (azs.indexOf(az) < 0)
			azs.push(az)
	}

	return azs
}
```

# Docker
## Pushing a new Docker image to a registry
### Google Cloud Container Registry basic example
Please refer to the [Google Cloud Run](#cloud-run) example. 

### Passing environment variables to the Docker image rather than the Docker container

The previous link shows how to pass environment variables to the container, which is the best practice when it comes to create flexible and reusable Docker images. It's also better from a security standpoint as you adding secrets in an image could lead to secrets leaking. However, there are scenarios where the image might have to be configured based on specific environment variables. The following code snippet demonstrates how to leverage the native `--build-arg` option in the `docker build` command to achieve that:

```js
const pulumi = require('@pulumi/pulumi')
const gcp = require('@pulumi/gcp')
const docker = require('@pulumi/docker')

const config = new pulumi.Config()

const gcpAccessToken = pulumi.output(gcp.organizations.getClientConfig({}).then(c => c.accessToken))

// Uploads new Docker image with your app to Google Cloud Container Registry (doc: https://www.pulumi.com/docs/reference/pkg/docker/image/)
const dockerImage = new docker.Image('your-image', {
	imageName: pulumi.interpolate`gcr.io/${gcp.config.project}/your-app:v1`,
	build: {
		context: './app',
		extraOptions: [
			'--build-arg',
			`DB_USER='${process.env.DB_USER}'`,
			'--build-arg',
			`DB_PASSWORD='${process.env.DB_PASSWORD}'`
		]
	},
	registry: {
		server: 'gcr.io',
		username: 'oauth2accesstoken',
		password: pulumi.interpolate`${gcpAccessToken}`
	}
})
```

This method means that the `Dockerfile` must also define those variables:
```yaml
FROM node:12-slim
ARG DB_USER
ARG DB_PASSWORD
# ...
```

# NPM `package.json` scripts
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
		"export": "func() { pulumi stack import -s YOUR_ORG/$1 --file stack.json; }; func"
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

## AWS scripts

```js
{
	"scripts": {
		"id": "func() { aws ec2 describe-instances --filter \"Name=tag:Name,Values=your-project-name-$1\" --query \"Reservations[].Instances[?State.Name == 'running'].InstanceId[]\" --output text; }; func",
		"conn": "func() { aws ssm start-session --target $(npm run id $1 | tail -1); }; func",
		"ssh": "func(){ echo Forwarding traffic from local port $2 to $1 EC2 on port 22; aws ssm start-session --target $(npm run id $1 | tail -1) --document-name AWS-StartPortForwardingSession --parameters '{\"portNumber\":[\"22\"], \"localPortNumber\":[\"'$2'\"]}'; };func",
		"rds": "func(){ aws rds describe-db-clusters --query 'DBClusters[].{DBClusterIdentifier:DBClusterIdentifier,Endpoint:Endpoint,ReaderEndpoint:ReaderEndpoint} | [?DBClusterIdentifier == `your-project-name'$1'`]' | grep -Eo '\"Endpoint\":\\s\"(.*?)\\.com' | cut -c 14-; };func"
	}
}
```

- `npm run id dev`: Gets the EC2 instance ID.
- `npm run rds dev`: Gets the RDS endpoint.
- `npm run conn dev`: Connects tp the EC2 instance via SSM session manager.
- `npm run ssh dev 9999`: Starts a port-forwarding session via SSM. Traffic sent to 127.0.0.1:9999 is forwarded to the EC2 on port 22.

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
