# @cloudlessopenlabs/pulumix AWS Infrastructure Patterns

## Quick Setup

**Key Distinction**: 
- Use `unwrap()` for AWS SDK calls that return regular Promises (e.g., `Secret.get()`, `Parameter.get()`)
- Use `.apply()` for Pulumi Outputs from resources
- Use `pulumi.all()` to combine multiple values (both wrapped and Outputs)

```javascript
const pulumi = require('@pulumi/pulumi')
const aws = require('@pulumi/aws')
const awsx = require('@pulumi/awsx')
const { aws: { 
  VPC, SecurityGroup, EC2, Lambda, rds, sqs, sns, s3, Secret, Parameter, 
  apiGateway, appSync, cognito, dynamodb, efs, eventbridge, cloudwatch,
  route53, ses, stepfunctions, ecr 
}, getProject, getStack, unwrap } = require('@cloudlessopenlabs/pulumix')
const { resolve, join } = require('path')

// Standard project setup
const BACKEND = { backend: 's3' }
const { project: PROJ, stack: ENV, createResourceName } = getProject(BACKEND)
const PROJECT = `${PROJ}-${ENV}`
const tags = { Project: PROJ, Env: ENV }
```

## When to Use unwrap vs apply

```javascript
// ✅ Use unwrap for AWS SDK operations
const githubToken = unwrap((async () => {
  const { data } = await Secret.get('github-token') // AWS SDK call
  return data.github_access_token
})())

// ❌ Don't use unwrap for Pulumi Outputs
// const vpcId = unwrap(vpc.id) // WRONG - vpc.id is already a Pulumi Output

// ✅ Use apply for Pulumi Outputs
const policy = bucket.arn.apply(arn => createPolicy(arn))

// ✅ Combine unwrap with pulumi.all
const config = pulumi.all([
  unwrap(Secret.get('db-password')), // Non-Pulumi promise
  aurora.endpoint, // Pulumi Output
  vpc.id // Pulumi Output
]).apply(([password, endpoint, vpcId]) => ({
  password,
  endpoint,
  vpcId
}))

// ✅ Direct async in pulumi.all().apply() - alternative pattern
const asyncData = pulumi.all([
  (async () => {
    const { data } = await Secret.get('github-token')
    return data.github_access_token
  })(),
  storageStack.getOutput('dockerArgs'),
  vpc.id
]).apply(([token, dockerArgs, vpcId]) => ({
  token,
  dockerArgs,
  vpcId
}))

// ✅ Array destructuring with Promise.all inside unwrap
const secrets = unwrap((async () => {
  const [{ data: { secret_key } }, { data: { public_key } }] = await Promise.all([
    Secret.get('stripe_secret_key'), 
    Secret.get('stripe_public_key')
  ])
  return { STRIPE_SECRET_KEY: secret_key, STRIPE_PUBLIC_KEY: public_key }
})())
```

## Core Patterns

### Stack References
```javascript
const STACK_META = { org: '', stack: ENV, ...BACKEND }
const networkStack = getStack({ project: 'infra-network', ...STACK_META })
const storageStack = getStack({ project: 'infra-storage', ...STACK_META })
const vpc = networkStack.getOutput('vpc')
const dbConfig = storageStack.getOutput('dbConfig')
```

### Async Operations
```javascript
// Use unwrap for non-Pulumi async operations (AWS SDK calls)
const dbPassword = unwrap((async () => {
  const { data } = await Secret.get('db-password') // AWS SDK call, not a Pulumi Output
  return data.password
})())

// Use pulumi.all + apply for Pulumi Outputs
const config = pulumi.all([
  networkStack.getOutput('vpcId'), // Pulumi Output
  storageStack.getOutput('dbEndpoint') // Pulumi Output
]).apply(([vpcId, dbEndpoint]) => ({ vpcId, dbEndpoint }))

// Combining non-Pulumi promises with Pulumi Outputs
const lambdaConfig = pulumi.all([
  unwrap(Secret.get('github-token')), // Non-Pulumi promise wrapped
  storageStack.getOutput('dockerArgs'), // Pulumi Output
  vpc.id // Pulumi Output
]).apply(([token, dockerArgs, vpcId]) => ({ token, dockerArgs, vpcId }))
```

## Network Infrastructure

### VPC with Subnets
```javascript
const vpc = new VPC({
  name: PROJECT,
  subnets: [
    { type: 'public' },   // Internet Gateway attached, public IPs
    { type: 'private' },  // NAT Gateway for outbound internet
    { type: 'isolated' }  // No internet access, internal only
  ],
  numberOfAvailabilityZones: 3, // Default: 2, Max depends on region
  numberOfNatGateways: 1, // 0 = no internet from private, 1 = single NAT, 'all' = one per AZ
  cidrBlock: '10.0.0.0/16', // Default, supports /16 to /28
  protect: false,
  tags
})
// Outputs: vpc.id, vpc.publicSubnets, vpc.privateSubnets, vpc.isolatedSubnets
// Note: Subnet updates cause replacement - plan infrastructure carefully
```

### VPC Endpoints
```javascript
// Gateway endpoint for S3
const s3Endpoint = new aws.ec2.VpcEndpoint('s3-endpoint', {
  vpcId: vpc.id,
  serviceName: `com.amazonaws.${aws.config.region}.s3`,
  routeTableIds: vpc.privateSubnets.apply(subnets => 
    subnets.map(subnet => subnet.routeTableId)
  ),
  vpcEndpointType: 'Gateway',
  policy: JSON.stringify({
    Version: '2012-10-17',
    Statement: [{
      Effect: 'Allow',
      Principal: '*',
      Action: 's3:*',
      Resource: '*'
    }]
  }),
  tags
})

// Interface endpoints for Lambda and SSM
const createInterfaceEndpoint = (name, service) => {
  return new aws.ec2.VpcEndpoint(name, {
    vpcId: vpc.id,
    subnetIds: vpc.privateSubnets.apply(s => s.map(x => x.id)),
    serviceName: `com.amazonaws.${aws.config.region}.${service}`,
    vpcEndpointType: 'Interface',
    privateDnsEnabled: true,
    securityGroupIds: [endpointSg.id],
    tags
  })
}

const lambdaEndpoint = createInterfaceEndpoint('lambda-endpoint', 'lambda')
const ssmEndpoint = createInterfaceEndpoint('ssm-endpoint', 'ssm')
const ec2MessagesEndpoint = createInterfaceEndpoint('ec2messages-endpoint', 'ec2messages')
const ssmMessagesEndpoint = createInterfaceEndpoint('ssmmessages-endpoint', 'ssmmessages')
```

### Security Group
```javascript
const sg = new SecurityGroup({
  name: createResourceName('app'),
  description: 'Application security group',
  vpcId: vpc.id,
  ingress: [
    { protocol: 'tcp', fromPort: 443, toPort: 443, cidrBlocks: ['0.0.0.0/0'] },
    { protocol: 'tcp', fromPort: 3306, toPort: 3306, securityGroups: [dbAccessSg.id] }
  ],
  egress: [{
    protocol: '-1',
    fromPort: 0,
    toPort: 0,
    cidrBlocks: ['0.0.0.0/0']
  }],
  tags
})

// Dynamic security group from subnet CIDR blocks
const dynamicSg = new SecurityGroup({
  name: createResourceName('dynamic'),
  vpcId: vpc.id,
  ingress: vpc.privateSubnets.apply(subnets => 
    subnets.map(subnet => ({
      protocol: 'tcp',
      fromPort: 443,
      toPort: 443,
      cidrBlocks: [subnet.cidrBlock]
    }))
  ),
  tags
})
```

### VPC Endpoints with Route Table Configuration

#### Complete VPC Endpoints Setup (Gateway + Interface)
```javascript
// Complex pattern using pulumi.all() with subnet arrays
const vpcEndpoints = pulumi.all(vpc.privateSubnets).apply(privateSubnets => {
  // 1. Create S3 Gateway endpoint with route tables
  const routeTableIds = pulumi.all(privateSubnets.map(ps => 
    aws.ec2.getRouteTable({ subnetId: ps.id })
  )).apply(routeTables => routeTables.map(rt => rt.routeTableId))
  
  const s3GatewayEndpoint = new aws.ec2.VpcEndpoint('s3-gateway-endpoint', {
    vpcId: vpc.id,
    serviceName: `com.amazonaws.${aws.config.region}.s3`,
    routeTableIds: routeTableIds,
    vpcEndpointType: 'Gateway', // IMPORTANT: "Gateway" for S3
    policy: JSON.stringify({
      Version: '2012-10-17',
      Statement: [{
        Effect: 'Allow',
        Principal: '*',
        Action: '*',
        Resource: '*'
      }]
    }),
    tags: {
      ...tags,
      Name: `${PROJECT}-s3-vpc-gateway-endpoint`
    }
  })

  // 2. Create security group for HTTPS access from private subnets
  const httpsAccessSg = new SecurityGroup({ 
    name: `${PROJECT}-endpoint-sg`,
    description: `HTTPS access to VPC endpoints from private subnets`,
    vpcId: vpc.id,
    ingress: privateSubnets.map(ps => ({
      protocol: 'tcp',
      fromPort: 443,
      toPort: 443,
      cidrBlocks: [ps.cidrBlock]
    })),
    egress: [{
      protocol: '-1',
      fromPort: 0,
      toPort: 0,
      cidrBlocks: ['0.0.0.0/0']
    }],
    protect: false,
    tags
  })
  
  // 3. Helper to create Interface endpoints
  const createInterfaceEndpoint = (name, service, subnetIds, securityGroupIds) => {
    return new aws.ec2.VpcEndpoint(name, {
      vpcId: vpc.id,
      subnetIds,
      serviceName: `com.amazonaws.${aws.config.region}.${service}`,
      vpcEndpointType: 'Interface',
      privateDnsEnabled: true,
      securityGroupIds,
      tags: {
        ...tags,
        Name: name
      }
    })
  }
  
  // 4. Create required endpoints
  const lambdaEndpoint = createInterfaceEndpoint(
    `${PROJECT}-lambda-vpc-endpoint`, 
    'lambda', 
    privateSubnets.map(x => x.id),
    [httpsAccessSg.id]
  )
  
  // Required for SSM Session Manager on EC2
  const ssmEndpoints = {
    ssm: createInterfaceEndpoint(`${PROJECT}-ssm-vpc-endpoint`, 'ssm', [privateSubnets[0].id], [httpsAccessSg.id]),
    ec2Messages: createInterfaceEndpoint(`${PROJECT}-ec2messages-vpc-endpoint`, 'ec2messages', [privateSubnets[0].id], [httpsAccessSg.id]),
    ssmMessages: createInterfaceEndpoint(`${PROJECT}-ssmmessages-vpc-endpoint`, 'ssmmessages', [privateSubnets[0].id], [httpsAccessSg.id])
  }
  
  return {
    s3Gateway: s3GatewayEndpoint,
    lambda: { endpoint: lambdaEndpoint, sg: httpsAccessSg },
    ssm: ssmEndpoints
  }
})
```

#### Simple VPC Endpoints Pattern
```javascript
// Get route tables for private subnets
const routeTableIds = pulumi.all(vpc.privateSubnets).apply(async subnets => {
  const routeTables = await Promise.all(
    subnets.map(subnet => aws.ec2.getRouteTable({ subnetId: subnet.id }))
  )
  return routeTables.map(rt => rt.routeTableId)
})

// Create S3 Gateway endpoint with route tables
const s3Endpoint = new aws.ec2.VpcEndpoint('s3-endpoint', {
  vpcId: vpc.id,
  serviceName: `com.amazonaws.${aws.config.region}.s3`,
  routeTableIds: routeTableIds,
  vpcEndpointType: 'Gateway',
  policy: JSON.stringify({
    Version: '2012-10-17',
    Statement: [{
      Effect: 'Allow',
      Principal: '*',
      Action: 's3:*',
      Resource: '*'
    }]
  }),
  tags
})
```

## Compute Services

### EC2 Instance with SSM
```javascript
const { getPubKeySync } = require('./utils')

const bastion = new EC2({
  name: createResourceName('bastion'),
  instanceType: 't3.micro',
  ami: 'ami-0c94855ba95c574c0', // Amazon Linux 2
  vpcId: vpc.id,
  subnetId: vpc.publicSubnets[0].id,
  publicKey: getPubKeySync('~/.ssh/id_rsa.pub'),
  ssm: { 
    vpcId: vpc.id,
    vpcDefaultSecurityGroupId: vpc.defaultSecurityGroupId
  },
  tags
})
// Outputs: bastion.id, bastion.publicIp, bastion.privateIp

// EC2 with user data and instance profile
const webServer = new EC2({
  name: createResourceName('web-server'),
  instanceType: 't3.small',
  ami: 'ami-0c94855ba95c574c0',
  vpcId: vpc.id,
  subnetId: vpc.privateSubnets[0].id,
  userData: `#!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "<h1>Hello from ${PROJECT}</h1>" > /var/www/html/index.html
  `,
  iamInstanceProfile: new aws.iam.InstanceProfile('web-profile', {
    role: webRole.name
  }),
  rootBlockDevice: {
    volumeSize: 20,
    volumeType: 'gp3',
    encrypted: true
  },
  additionalBlockDevices: [{
    deviceName: '/dev/sdf',
    volumeSize: 100,
    volumeType: 'gp3',
    encrypted: true,
    deleteOnTermination: false
  }],
  tags
})

// IAM role for EC2
const webRole = new aws.iam.Role('web-role', {
  assumeRolePolicy: JSON.stringify({
    Version: '2012-10-17',
    Statement: [{
      Action: 'sts:AssumeRole',
      Effect: 'Allow',
      Principal: {
        Service: 'ec2.amazonaws.com'
      }
    }]
  }),
  tags
})

// Attach policies to role
const s3Access = new aws.iam.RolePolicyAttachment('s3-access', {
  role: webRole.name,
  policyArn: 'arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess'
})
```

### Lambda Function
```javascript
const lambda = new Lambda({
  name: createResourceName('processor'),
  fn: {
    runtime: 'nodejs18.x',
    dir: resolve('./app'),
    handler: 'index.handler'
  },
  timeout: 300,
  memorySize: 512,
  environment: {
    variables: {
      DB_ENDPOINT: dbConfig.endpoint,
      QUEUE_URL: queue.url
    }
  },
  vpcConfig: {
    subnetIds: vpc.privateSubnets.apply(subnets => subnets.map(s => s.id)),
    securityGroupIds: [sg.id],
    allResponsesAllowed: true // Allow Lambda to respond even if in private subnet
  },
  policies: [{
    name: 'db-access',
    policy: JSON.stringify({
      Version: '2012-10-17',
      Statement: [{
        Effect: 'Allow',
        Action: ['rds-db:connect'],
        Resource: dbConfig.arn
      }]
    })
  }],
  cloudwatch: true,
  logsRetentionInDays: 7,
  tags
})
```

### Lambda with Container
```javascript
const containerLambda = new Lambda({
  name: createResourceName('container-app'),
  fn: {
    type: 'image',
    dir: resolve('./docker-app')
  },
  timeout: 900,
  memorySize: 2048,
  tags
})

// Container with build args
const dockerLambda = new Lambda({
  name: createResourceName('docker-app'),
  fn: {
    type: 'image',
    dir: resolve('./docker-app'),
    args: pulumi.all([dockerArgs, githubToken]).apply(([args, token]) => ({
      ...args,
      GITHUB_ACCESS_TOKEN: token,
      LOG_META: JSON.stringify({ api_name: 'docker-app' })
    }))
  },
  tags
})
```

### Lambda Event Sources
```javascript
// SQS trigger
const lambda = new Lambda({
  name: createResourceName('queue-processor'),
  eventSources: [{
    name: 'sqs',
    queue: myQueue,
    batchSize: 10,
    maximumBatchingWindowInSeconds: 5
  }],
  // ... other config
})

// Schedule trigger
const scheduledLambda = new Lambda({
  name: createResourceName('cron-job'),
  eventSources: [{
    name: 'schedule',
    expression: 'rate(5 minutes)' // or 'cron(0 12 * * ? *)'
  }],
  // ... other config
})

// Lambda with reserved concurrent executions (singleton pattern)
const singletonLambda = new Lambda({
  name: createResourceName('singleton'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./singleton') },
  reservedConcurrentExecutions: 1, // Only one instance can run at a time
  timeout: 900,
  tags
})

// SNS event source
const snsLambda = new Lambda({
  name: createResourceName('sns-processor'),
  eventSources: [{
    name: 'sns',
    topic: notificationTopic
  }],
  // ... other config
})
```

### Lambda Advanced Features

```javascript
// Lambda Layers
const utilsLayer = new aws.lambda.LayerVersion('utils-layer', {
  layerName: createResourceName('utils'),
  code: new pulumi.asset.AssetArchive({
    'nodejs': new pulumi.asset.FileArchive('./layers/utils')
  }),
  compatibleRuntimes: ['nodejs18.x', 'nodejs20.x'],
  description: 'Shared utilities'
})

const lambdaWithLayers = new Lambda({
  name: createResourceName('app-with-layers'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./app') },
  layers: [utilsLayer.arn, 'arn:aws:lambda:region:123456789012:layer:shared-lib:1'],
  tags
})

// Lambda versions and aliases
const versionedLambda = new Lambda({
  name: createResourceName('versioned-api'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./api') },
  publish: true, // Create new version on each deployment
  tags
})

const stableAlias = new aws.lambda.Alias('stable', {
  functionName: versionedLambda.name,
  functionVersion: versionedLambda.version,
  name: 'stable',
  routingConfig: {
    additionalVersionWeights: {
      [versionedLambda.version]: 0.1 // 10% traffic to new version
    }
  }
})

// Lambda with Function URL
const publicLambda = new Lambda({
  name: createResourceName('public-api'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./public-api') },
  functionUrl: {
    authorizationType: 'NONE', // or 'AWS_IAM'
    cors: {
      allowOrigins: ['*'],
      allowMethods: ['GET', 'POST'],
      allowHeaders: ['content-type', 'x-api-key'],
      maxAge: 86400
    }
  },
  tags
})
// Outputs: publicLambda.functionUrl

// Lambda with architecture selection (ARM64 for better price/performance)
const armLambda = new Lambda({
  name: createResourceName('arm-processor'),
  fn: { 
    runtime: 'nodejs18.x', 
    dir: resolve('./processor'),
    architecture: 'arm64' // Default in pulumix, use 'x86_64' for x86
  },
  tags
})

// Lambda with post-creation policy attachment
const dataLambda = new Lambda({
  name: createResourceName('data-processor'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./data-app') },
  tags
})

// Attach policy after Lambda creation
const s3ReadPolicy = bucket.arn.apply(arn => 
  new aws.iam.RolePolicyAttachment('s3-read', {
    role: dataLambda.role.name,
    policyArn: new aws.iam.Policy('s3-read-policy', {
      policy: JSON.stringify({
        Version: '2012-10-17',
        Statement: [{
          Effect: 'Allow',
          Action: ['s3:GetObject', 's3:ListBucket'],
          Resource: [arn, `${arn}/*`]
        }]
      })
    }).arn
  })
)
```

## Database

### Aurora PostgreSQL with RDS Proxy
```javascript
// Security group for Aurora access
const auroraAccessSg = new SecurityGroup({ 
  name: `${PROJECT}-aurora-access`,
  description: `Access to Aurora cluster ${PROJECT}`,
  vpcId: vpc.id,
  egress: [{
    protocol: '-1',
    fromPort: 0,
    toPort: 0,
    cidrBlocks: ['0.0.0.0/0']
  }],
  protect: false,
  tags
})

const aurora = new rds.Aurora({
  name: PROJECT,
  engine: 'postgresql',
  engineVersion: '16.2',
  availabilityZones: vpc.availabilityZones,
  backupRetentionPeriod: 30,
  auth: {
    secretId: 'db-credentials-dev' // Pre-created secret in AWS Secrets Manager
  },
  instanceNbr: 1,
  instanceSize: 'db.t4g.medium',
  vpcId: vpc.id,
  subnetIds: vpc.privateSubnets.apply(subnets => subnets.map(s => s.id)),
  ingress: [
    { 
      protocol: 'tcp', 
      fromPort: 5432, 
      toPort: 5432, 
      securityGroups: [bastionSg.id], 
      description: 'Bastion host access' 
    },
    { 
      protocol: 'tcp', 
      fromPort: 5432, 
      toPort: 5432, 
      securityGroups: [auroraAccessSg.id], 
      description: 'Lambda access to RDS',
      rds: false // Important: Set to false for non-RDS security groups
    }
  ],
  proxy: {
    enabled: true,
    iam: true, // Force IAM authentication
    requireTls: true // Require TLS connections
  },
  cloudWatch: true, // Enable CloudWatch logging
  protect: true,
  tags
})
// Outputs: aurora.endpoint, aurora.proxy.endpoint (or aurora.proxyEnpoint), aurora.arn, aurora.clusterResourceId
```

### DynamoDB

```javascript
const { aws: { dynamodb } } = require('@cloudlessopenlabs/pulumix')

// Basic table with partition and sort keys
const table = new dynamodb.Table({
  name: createResourceName('users'),
  hashKey: 'userId',
  rangeKey: 'createdAt',
  attributes: [
    { name: 'userId', type: 'S' },
    { name: 'createdAt', type: 'N' },
    { name: 'email', type: 'S' },
    { name: 'status', type: 'S' }
  ],
  billingMode: 'PAY_PER_REQUEST', // or 'PROVISIONED'
  tags
})

// Table with Global Secondary Index (GSI)
const ordersTable = new dynamodb.Table({
  name: createResourceName('orders'),
  hashKey: 'orderId',
  attributes: [
    { name: 'orderId', type: 'S' },
    { name: 'customerId', type: 'S' },
    { name: 'status', type: 'S' },
    { name: 'createdAt', type: 'N' }
  ],
  globalSecondaryIndexes: [{
    name: 'customer-index',
    hashKey: 'customerId',
    rangeKey: 'createdAt',
    projectionType: 'ALL',
    nonKeyAttributes: []
  }, {
    name: 'status-index',
    hashKey: 'status',
    rangeKey: 'createdAt',
    projectionType: 'INCLUDE',
    nonKeyAttributes: ['customerId', 'amount']
  }],
  tags
})

// Table with DynamoDB Streams
const eventsTable = new dynamodb.Table({
  name: createResourceName('events'),
  hashKey: 'eventId',
  rangeKey: 'timestamp',
  attributes: [
    { name: 'eventId', type: 'S' },
    { name: 'timestamp', type: 'N' }
  ],
  streamSpecification: {
    streamViewType: 'NEW_AND_OLD_IMAGES' // or 'NEW_IMAGE', 'OLD_IMAGE', 'KEYS_ONLY'
  },
  timeToLiveAttribute: 'ttl', // Enable TTL
  pointInTimeRecovery: { enabled: true },
  tags
})

// Lambda processing DynamoDB stream
const streamProcessor = new Lambda({
  name: createResourceName('stream-processor'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./stream-processor') },
  eventSources: [{
    name: 'dynamodb',
    eventSourceArn: eventsTable.streamArn,
    startingPosition: 'LATEST',
    maximumBatchingWindowInSeconds: 5,
    batchSize: 10
  }],
  policies: [{
    arn: 'arn:aws:iam::aws:policy/service-role/AWSLambdaDynamoDBExecutionRole'
  }],
  tags
})
```

## Website Hosting

### Static Website with CloudFront CDN
```javascript
const { aws: { s3: { Website } } } = require('@cloudlessopenlabs/pulumix')

const website = new Website({
  name: createResourceName('website'),
  website: { 
    indexDocument: 'index.html',
    content: {
      dir: resolve('./dist'),              // Local build directory
      ignore: '**/node_modules/**',        // Files to ignore
      existingContent: thisStack.getOutput('files') // Track deployed files
    },
    cloudfront: {
      customDomains: ['app.example.com', 'www.app.example.com'],
      acmCertificateArn: 'auto',           // Auto-provision SSL certificate
      invalidateOnUpdate: true,            // Auto-invalidate cache on updates
      customErrorResponses: [{             // SPA support
        errorCode: 404,
        ttl: 300,
        responseCode: 200,
        responsePagePath: '/'
      }, {
        errorCode: 403,
        ttl: 300,
        responseCode: 200,
        responsePagePath: '/'
      }]
    }
  },
  tags,
  protect: isProd // Protect in production
})
// Outputs: website.url, website.cloudFrontDomain, website.bucketName

// Multi-environment website deployment
const config = new pulumi.Config()
const domains = config.requireObject('domains') // domains from Pulumi.dev.yaml

const appWebsite = new Website({
  name: createResourceName('app', { prefix: 'myapp-' }),
  website: { 
    indexDocument: 'index.html',
    content: {
      dir: join(__dirname, './app/build'),
      remove: true // Remove stale files
    },
    cloudfront: {
      customDomains: domains,
      acmCertificateArn: 'auto',
      invalidateOnUpdate: true
    }
  },
  tags
})
```

## Storage & Messaging

### S3 Bucket
```javascript
const bucket = new s3.Bucket({
  name: createResourceName('assets'),
  acl: 'private',
  versioning: { enabled: true },
  lifecycleRules: [{
    enabled: true,
    noncurrentVersionExpiration: { days: 30 }
  }],
  tags
})

// Static website
const websiteBucket = new s3.Bucket({
  name: createResourceName('website'),
  website: {
    indexDocument: 'index.html',
    errorDocument: 'error.html'
  },
  publicAccessBlock: false,
  tags
})
```

### SQS Queue
```javascript
const queue = new sqs.Queue({
  name: createResourceName('processing'),
  visibilityTimeoutSeconds: 300,
  messageRetentionSeconds: 14 * 24 * 60 * 60,
  redrivePolicy: {
    deadLetterQueue: true,
    maxReceiveCount: 3
  },
  tags
})
// Outputs: queue.url, queue.arn
```

### SNS Topic
```javascript
const topic = new sns.Topic({
  name: createResourceName('notifications'),
  displayName: 'App Notifications',
  tags
})

// Lambda subscription
const subscription = new sns.Subscription({
  name: createResourceName('lambda-sub'),
  topic,
  protocol: 'lambda',
  endpoint: lambda.arn
})
```

### EFS (Elastic File System)

```javascript
const { aws: { efs } } = require('@cloudlessopenlabs/pulumix')

// Create EFS file system
const fileSystem = new efs.FileSystem({
  name: createResourceName('shared-storage'),
  performanceMode: 'generalPurpose', // or 'maxIO'
  throughputMode: 'bursting', // or 'provisioned'
  encrypted: true,
  lifecyclePolicy: {
    transitionToIa: 'AFTER_30_DAYS' // Move to Infrequent Access
  },
  tags
})

// Create mount targets for each subnet
const mountTargets = vpc.privateSubnets.apply(subnets => 
  subnets.map((subnet, index) => new aws.efs.MountTarget(`mount-${index}`, {
    fileSystemId: fileSystem.id,
    subnetId: subnet.id,
    securityGroups: [efsSg.id]
  }))
)

// Security group for EFS (NFS port 2049)
const efsSg = new SecurityGroup({
  name: createResourceName('efs'),
  description: 'EFS mount target',
  vpcId: vpc.id,
  ingress: [{
    protocol: 'tcp',
    fromPort: 2049,
    toPort: 2049,
    securityGroups: [lambdaSg.id] // Allow Lambda access
  }],
  tags
})

// EFS access point for Lambda
const accessPoint = new aws.efs.AccessPoint('lambda-access', {
  fileSystemId: fileSystem.id,
  posixUser: {
    uid: 1000,
    gid: 1000
  },
  rootDirectory: {
    path: '/lambda',
    creationInfo: {
      ownerUid: 1000,
      ownerGid: 1000,
      permissions: '755'
    }
  },
  tags
})

// Lambda with EFS mount
const efsLambda = new Lambda({
  name: createResourceName('efs-processor'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./efs-app') },
  vpcConfig: {
    subnetIds: vpc.privateSubnets.apply(s => s.map(x => x.id)),
    securityGroupIds: [lambdaSg.id]
  },
  fileSystemConfig: {
    arn: accessPoint.arn,
    localMountPath: '/mnt/efs'
  },
  environment: {
    variables: {
      EFS_PATH: '/mnt/efs'
    }
  },
  dependsOn: mountTargets,
  tags
})
```

## API Services

### API Gateway
```javascript
// Enable CloudWatch globally for API Gateway (WARNING: affects entire AWS account)
const apiGatewaySettings = apiGateway.enableCloudwatch('enable-cloudwatch', { tags })

// Helper for CORS
const addCors = methods => ({
  ...methods,
  OPTIONS: {
    mock: {
      responses: [{
        statusCode: 200,
        headers: {
          'Access-Control-Allow-Headers': '*',
          'Access-Control-Allow-Methods': '*',
          'Access-Control-Allow-Origin': '*'
        }
      }]
    }
  }
})

const restApi = new apiGateway.RestApi({
  name: createResourceName('api'),
  resources: {
    users: addCors({
      GET: {
        lambda_proxy: { lambda: getUsersLambda }
      },
      POST: {
        lambda_proxy: { lambda: createUserLambda },
        authorizer: { type: 'COGNITO_USER_POOLS' }
      }
    }),
    'users/{id}': addCors({
      GET: {
        lambda_proxy: { lambda: getUserLambda }
      },
      PUT: {
        lambda_proxy: { lambda: updateUserLambda },
        authorizer: { type: 'COGNITO_USER_POOLS' }
      }
    })
  },
  stages: [{
    name: 'v1',
    cloudwatch: {
      level: 'INFO',
      fullRequestResponse: true,
      logsRetentionInDays: 7
    },
    snapshot: {
      version: '1.0.0',
      description: 'Initial release'
    }
  }],
  userPoolArn: cognitoPool.arn,
  tags
})
// Outputs: restApi.url, restApi.id

// API Gateway with custom domain
const customDomain = new apiGateway.DomainName({
  name: 'api.example.com',
  certificateArn: 'arn:aws:acm:us-east-1:123456789:certificate/abc-123', // Must be in us-east-1 for edge
  securityPolicy: 'TLS_1_2',
  endpointConfiguration: {
    types: ['EDGE'] // or 'REGIONAL'
  },
  tags
})

const basePathMapping = new apiGateway.BasePathMapping({
  domainName: customDomain.domainName,
  restApi: restApi.id,
  stage: 'v1'
})
// Note: Add CNAME/ALIAS record pointing to customDomain.cloudfrontDomainName
```

### AppSync GraphQL
```javascript
// Basic AppSync API
const graphql = new appSync.Api({
  name: PROJECT,
  schema: `
    type Query {
      user(id: ID!): User
    }
    type User {
      id: ID!
      name: String!
    }
  `,
  authConfig: {
    cognito: {
      userPoolId: userPool.id,
      awsRegion: aws.config.region
    }
  },
  resolver: {
    lambdaArns: [resolverLambda.arn]
  },
  cloudwatch: true,
  tags
})

// Advanced AppSync with combined auth (API Key + Cognito)
const graphql = new appSync.Api({
  name: PROJECT,
  schema: schema,
  authConfig: {
    apiKey: true, // Enable API key auth
    cognito: {
      userPoolId: userPool.id,
      awsRegion: aws.config.region
    }
  },
  resolver: {
    lambdaArns: lambdas.map(l => l.arn)
  },
  cloudwatch: true,
  tags
})

// Lambda alias for versioning
const BATCH_INVOKE = 1000
const lambdaAlias = new aws.lambda.Alias(`${PROJECT}-alias`, {
  functionName: resolverLambda.name,
  functionVersion: '$LATEST',
  name: 'live'
})

// Create data source with batch resolvers
const { dataSource, resolvers } = appSync.createDataSourceResolvers({
  name: PROJECT,
  api: { id: graphql.api.id, roleArn: graphql.roleArn },
  schema: {
    value: lambdaSchema,
    includes: ['Query', 'Mutation', 'Subscription']
  },
  functionArn: lambdaAlias.arn,
  maxBatchSize: BATCH_INVOKE,
  tags
})

// Custom field resolvers (for types outside Query/Mutation/Subscription)
const customResolvers = fieldResolvers.map(fieldResolver => {
  const name = `${fieldResolver.type}-${fieldResolver.field}`
  return new appSync.Resolver({
    name,
    api: { id: graphql.api.id },
    type: fieldResolver.type,
    field: fieldResolver.field,
    dataSource: dataSource.name,
    mappingTemplate: {
      operation: fieldResolver.batchEnabled ? 'BatchInvoke' : 'Invoke',
      payload: { field: fieldResolver.field }
    },
    maxBatchSize: BATCH_INVOKE,
    tags
  })
})

// State management for API versioning
const API_STACK_STATE = `${PROJECT}-appsync-state`
await Parameter.createOrUpdate({ 
  name: API_STACK_STATE, 
  value: { 
    lambdas: { count: lambdaCount, data: lambdaData },
    timestamp: new Date().toISOString()
  },
  overWrite: true 
})
```

## Authentication

### Cognito User Pool
```javascript
const userPool = new cognito.UserPool({
  name: PROJECT,
  domain: { name: PROJECT },
  username: {
    use: ['email'],
    caseSensitive: false
  },
  passwordPolicy: {
    minimumLength: 8,
    requireLowercase: true,
    requireNumbers: true,
    requireSymbols: true,
    requireUppercase: true
  },
  defaultApp: {
    oauth: {
      grantTypes: ['code', 'implicit'],
      scopes: ['phone', 'email', 'openid', 'profile']
    },
    allowedUrls: {
      callbacks: ['https://app.example.com/callback'],
      logouts: ['https://app.example.com/logout']
    }
  },
  hooks: {
    preSignUp: { name: preSignupLambda.name, arn: preSignupLambda.arn },
    postConfirmation: { name: postConfirmLambda.name, arn: postConfirmLambda.arn }
  },
  mfa: {
    mode: 'OPTIONAL', // or 'ON', 'OFF'
    methods: ['SMS_MFA', 'SOFTWARE_TOKEN_MFA']
  },
  accountRecovery: {
    recoveryMechanisms: [
      { name: 'verified_email', priority: 1 },
      { name: 'verified_phone_number', priority: 2 }
    ]
  },
  tags
})

// Identity Pool for AWS credentials
const identityPool = new cognito.IdentityPool({
  name: PROJECT,
  allowUnauthenticatedIdentities: false,
  authProviders: [{
    type: 'COGNITO',
    userPoolId: userPool.id,
    clientId: userPool.defaultApp.id
  }],
  authenticatedRole: new aws.iam.Role('authenticated', {
    assumeRolePolicy: JSON.stringify({
      Version: '2012-10-17',
      Statement: [{
        Effect: 'Allow',
        Principal: { Federated: 'cognito-identity.amazonaws.com' },
        Action: 'sts:AssumeRoleWithWebIdentity',
        Condition: {
          StringEquals: {
            'cognito-identity.amazonaws.com:aud': identityPool.id
          },
          'ForAnyValue:StringLike': {
            'cognito-identity.amazonaws.com:amr': 'authenticated'
          }
        }
      }]
    }),
    inlinePolicies: [{
      name: 's3-access',
      policy: JSON.stringify({
        Version: '2012-10-17',
        Statement: [{
          Effect: 'Allow',
          Action: ['s3:GetObject', 's3:PutObject'],
          Resource: `arn:aws:s3:::${userBucket}/$\{cognito-identity.amazonaws.com:sub}/*`
        }]
      })
    }]
  }),
  tags
})
```

## Events & Monitoring

### EventBridge

```javascript
const { aws: { eventbridge } } = require('@cloudlessopenlabs/pulumix')

// Custom event bus
const eventBus = new eventbridge.EventBus({
  name: createResourceName('events'),
  tags
})

// Schedule rule
const scheduledRule = new eventbridge.Rule({
  name: createResourceName('daily-batch'),
  scheduleExpression: 'cron(0 2 * * ? *)', // 2 AM UTC daily
  eventBusName: 'default', // or custom bus
  tags
})

// Event pattern rule
const orderRule = new eventbridge.Rule({
  name: createResourceName('order-events'),
  eventPattern: JSON.stringify({
    source: ['orders.service'],
    'detail-type': ['Order Placed', 'Order Cancelled'],
    detail: {
      amount: [{ numeric: ['>', 100] }]
    }
  }),
  eventBusName: eventBus.name,
  tags
})

// Lambda target
const ruleTarget = new eventbridge.Target({
  name: createResourceName('process-orders'),
  rule: orderRule.name,
  eventBusName: eventBus.name,
  arn: orderProcessor.arn,
  retryPolicy: {
    maximumRetryAttempts: 2,
    maximumEventAge: 3600 // 1 hour
  },
  deadLetterConfig: {
    arn: dlqQueue.arn
  }
})

// SNS target with input transformation
const snsTarget = new eventbridge.Target({
  name: createResourceName('notify-orders'),
  rule: orderRule.name,
  eventBusName: eventBus.name,
  arn: notificationTopic.arn,
  inputTransformer: {
    inputPaths: {
      orderId: '$.detail.orderId',
      amount: '$.detail.amount',
      customer: '$.detail.customerEmail'
    },
    inputTemplate: '"Order <orderId> for $<amount> placed by <customer>"'
  }
})

// Lambda with EventBridge trigger
const eventProcessor = new Lambda({
  name: createResourceName('event-processor'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./event-processor') },
  eventSources: [{
    name: 'eventbridge',
    eventBusName: eventBus.name,
    pattern: {
      source: ['custom.app'],
      'detail-type': ['User Action']
    }
  }],
  tags
})
```

### CloudWatch

```javascript
const { aws: { cloudwatch } } = require('@cloudlessopenlabs/pulumix')

// Custom metric
const errorMetric = new cloudwatch.Metric({
  name: createResourceName('api-errors'),
  namespace: 'MyApp/API',
  dimensions: { Environment: ENV, Service: 'UserAPI' },
  unit: 'Count',
  value: 1
})

// Metric alarm
const highErrorAlarm = new cloudwatch.Alarm({
  name: createResourceName('high-error-rate'),
  comparisonOperator: 'GreaterThanThreshold',
  evaluationPeriods: 2,
  metricName: 'Errors',
  namespace: 'AWS/Lambda',
  period: 300, // 5 minutes
  statistic: 'Sum',
  threshold: 10,
  actionsEnabled: true,
  alarmActions: [alertTopic.arn],
  dimensions: {
    FunctionName: apiLambda.name
  },
  treatMissingData: 'notBreaching',
  tags
})

// Log group with retention
const logGroup = new cloudwatch.LogGroup({
  name: `/aws/lambda/${lambda.name}`,
  retentionInDays: 7,
  tags
})

// Metric filter on logs
const errorFilter = new cloudwatch.MetricFilter({
  name: createResourceName('error-filter'),
  logGroupName: logGroup.name,
  pattern: '[timestamp, level = ERROR, ...]',
  metricTransformation: {
    name: 'ErrorCount',
    namespace: 'MyApp/Logs',
    value: '1',
    defaultValue: 0
  }
})

// Dashboard
const dashboard = new cloudwatch.Dashboard({
  name: createResourceName('api-dashboard'),
  dashboardBody: JSON.stringify({
    widgets: [{
      type: 'metric',
      properties: {
        metrics: [
          ['AWS/Lambda', 'Invocations', { stat: 'Sum' }],
          ['.', 'Errors', { stat: 'Sum' }],
          ['.', 'Duration', { stat: 'Average' }]
        ],
        period: 300,
        stat: 'Average',
        region: aws.config.region,
        title: 'Lambda Performance'
      }
    }]
  }),
  tags
})
```

## State Management

### Parameter Store
```javascript
// Read parameter with versioning
const state = unwrap((async () => {
  const { data } = await Parameter.get({ 
    name: 'api-stack-state', 
    json: true, 
    version: 2 // Specific version
  })
  return data
})())

// Direct usage in pulumi.all() without unwrap
const config = pulumi.all([
  Parameter.get({ name: API_STACK_STATE, json: true, version: REVERT_VERSION }),
  Parameter.get({ name: APPSYNC_API_PROJECTS_PARAMETER_NAME, json: true })
]).apply(([lastState, apiProjectState]) => {
  // Use the parameter values directly
  const latestApiStacks = lastState?.value?.lambdas?.data || []
  const apiProjectNames = apiProjectState?.value || []
  return { latestApiStacks, apiProjectNames }
})

// Create or update parameter
const param = new Parameter({
  name: createResourceName('config'),
  type: 'String', // or 'SecureString'
  value: {
    apiVersion: '1.2.0',
    features: ['auth', 'payments'],
    lastUpdated: new Date().toISOString()
  },
  tags
})

// Conditional update
await Parameter.createOrUpdate({ 
  name: 'log-groups', 
  value: logGroupNames, 
  overWrite: true // Replace if exists
})

// Get parameter with error handling
const config = unwrap((async () => {
  try {
    const { data } = await Parameter.get({ name: 'app-config', json: true })
    return data
  } catch (err) {
    console.log('Parameter not found, using defaults')
    return { defaultConfig: true }
  }
})())
```

### Secrets Manager

```javascript
// Read secret value
const dbPassword = unwrap((async () => {
  const { data } = await Secret.get('rds-password')
  return data.password
})())

// Using pre-created secrets with Aurora
const aurora = new rds.Aurora({
  name: PROJECT,
  engine: 'postgresql',
  auth: {
    secretId: 'db-credentials-prod' // Must be created manually in AWS Console
  },
  // ... other config
})

// Multiple secrets
const apiKeys = unwrap((async () => {
  const [stripe, twilio] = await Promise.all([
    Secret.get('stripe-keys'),
    Secret.get('twilio-keys')
  ])
  return {
    STRIPE_SECRET: stripe.data.secret_key,
    TWILIO_AUTH: twilio.data.auth_token
  }
})())

// Note: Always create secrets manually in AWS Console for security
// Never create secrets through Pulumi to avoid exposing them in state files
```

### State Versioning and Rollback
```javascript
// Store state with versioning
const API_STACK_STATE = `${PROJECT}-state-${ENV}`
const currentState = {
  lambdas: {
    count: apiStacks.length,
    data: apiStacks
  },
  timestamp: new Date().toISOString()
}

const stateParam = new Parameter({
  name: API_STACK_STATE,
  value: currentState,
  tags
})

// Rollback pattern using version
const REVERT_VERSION = process.env.REVERT_VERSION
if (REVERT_VERSION) {
  const previousState = await Parameter.get({ 
    name: API_STACK_STATE, 
    json: true, 
    version: REVERT_VERSION 
  })
  // Use previousState.data to restore configuration
}

// State diffing pattern (implement your own diff logic)
const getStateDiff = (oldState, newState) => {
  // Custom implementation to compare states
  const added = newState.filter(n => !oldState.find(o => o.id === n.id))
  const removed = oldState.filter(o => !newState.find(n => n.id === o.id))
  const modified = newState.filter(n => {
    const old = oldState.find(o => o.id === n.id)
    return old && JSON.stringify(old) !== JSON.stringify(n)
  })
  return { added, removed, modified }
}
```

## Additional Services

### Route53 (DNS)

```javascript
const { aws: { route53 } } = require('@cloudlessopenlabs/pulumix')

// Hosted zone for domain
const hostedZone = new route53.HostedZone({
  name: 'example.com',
  comment: 'Managed by Pulumi',
  tags
})

// A record for load balancer
const wwwRecord = new route53.Record({
  name: 'www',
  zoneId: hostedZone.id,
  type: 'A',
  aliases: [{
    name: alb.dnsName,
    zoneId: alb.zoneId,
    evaluateTargetHealth: true
  }],
  ttl: 300
})

// CNAME record
const apiRecord = new route53.Record({
  name: 'api',
  zoneId: hostedZone.id,
  type: 'CNAME',
  records: [apiGateway.domainName],
  ttl: 300
})
```

### SES (Simple Email Service)

```javascript
const { aws: { ses } } = require('@cloudlessopenlabs/pulumix')

// Verify domain
const emailDomain = new ses.DomainIdentity({
  domain: 'mail.example.com'
})

// Email template
const welcomeTemplate = new ses.Template({
  name: 'welcome-email',
  subject: 'Welcome to {{appName}}!',
  html: '<h1>Welcome {{name}}!</h1><p>Thanks for joining {{appName}}.</p>',
  text: 'Welcome {{name}}! Thanks for joining {{appName}}.'
})

// Configuration set for tracking
const configSet = new ses.ConfigurationSet({
  name: createResourceName('email-tracking'),
  reputationTrackingEnabled: true,
  eventDestination: {
    name: 'sns-destination',
    enabled: true,
    snsDestination: {
      topicArn: emailEventsTopic.arn
    },
    matchingEventTypes: ['bounce', 'complaint', 'delivery', 'reject']
  }
})

// Lambda to send emails
const emailSender = new Lambda({
  name: createResourceName('email-sender'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./email-sender') },
  policies: [{
    name: 'ses-send',
    policy: JSON.stringify({
      Version: '2012-10-17',
      Statement: [{
        Effect: 'Allow',
        Action: ['ses:SendEmail', 'ses:SendTemplatedEmail'],
        Resource: '*'
      }]
    })
  }],
  tags
})
```

### Step Functions

```javascript
const { aws: { stepfunctions } } = require('@cloudlessopenlabs/pulumix')

// State machine definition
const stateMachine = new stepfunctions.StateMachine({
  name: createResourceName('order-workflow'),
  definition: JSON.stringify({
    Comment: 'Order processing workflow',
    StartAt: 'ValidateOrder',
    States: {
      ValidateOrder: {
        Type: 'Task',
        Resource: validateLambda.arn,
        Next: 'CheckInventory'
      },
      CheckInventory: {
        Type: 'Task',
        Resource: inventoryLambda.arn,
        Next: 'ProcessPayment',
        Catch: [{
          ErrorEquals: ['OutOfStock'],
          Next: 'NotifyOutOfStock'
        }]
      },
      ProcessPayment: {
        Type: 'Task',
        Resource: paymentLambda.arn,
        End: true,
        Retry: [{
          ErrorEquals: ['States.TaskFailed'],
          IntervalSeconds: 2,
          MaxAttempts: 3,
          BackoffRate: 2
        }]
      },
      NotifyOutOfStock: {
        Type: 'Task',
        Resource: notifyLambda.arn,
        End: true
      }
    }
  }),
  roleArn: stepFunctionRole.arn,
  type: 'EXPRESS', // or 'STANDARD'
  loggingConfiguration: {
    level: 'ALL',
    includeExecutionData: true,
    destinations: [{
      cloudWatchLogsLogGroup: {
        logGroupArn: stepFunctionLogGroup.arn
      }
    }]
  },
  tags
})
```

### ECR (Elastic Container Registry)

```javascript
const { aws: { ecr } } = require('@cloudlessopenlabs/pulumix')

// Container registry
const registry = new ecr.Repository({
  name: createResourceName('app'),
  imageScanningConfiguration: {
    scanOnPush: true
  },
  imageTagMutability: 'MUTABLE',
  lifecyclePolicy: {
    rules: [{
      rulePriority: 1,
      description: 'Keep last 10 images',
      selection: {
        tagStatus: 'any',
        countType: 'imageCountMoreThan',
        countNumber: 10
      },
      action: {
        type: 'expire'
      }
    }]
  },
  tags
})

// Build and push image
const image = new awsx.ecr.Image('app-image', {
  repositoryUrl: registry.repositoryUrl,
  path: './docker-app',
  args: {
    NODE_ENV: 'production'
  }
})

// Use in ECS or Lambda
const containerLambda = new Lambda({
  name: createResourceName('container-app'),
  fn: {
    type: 'image',
    imageUri: image.imageUri
  },
  timeout: 900,
  memorySize: 2048,
  tags
})
```

## Common Patterns

### Lambda with Database Access
```javascript
// RDS Proxy IAM policy
const dbPolicy = rds.policy.createConnectPolicy({
  name: createResourceName('db-access'),
  rdsArn: aurora.proxy.arn
})

const dbLambda = new Lambda({
  name: createResourceName('db-worker'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./db-app') },
  vpcConfig: {
    subnetIds: vpc.privateSubnets.apply(s => s.map(x => x.id)),
    securityGroupIds: [dbConfig.sgId]
  },
  environment: {
    variables: {
      DB_HOST: aurora.proxy.endpoint,
      DB_NAME: 'myapp'
    }
  },
  policies: [dbPolicy],
  tags
})
```

### Cross-Stack Database Connection
```javascript
// Multiple stack references
const STACK_META = { org: '', stack: ENV, ...BACKEND }
const networkStack = getStack({ project: 'infra-network', ...STACK_META })
const storageStack = getStack({ project: 'infra-storage', ...STACK_META })
const authserverStack = getStack({ project: 'authserver', ...STACK_META })

// Get outputs from multiple stacks
const vpc = networkStack.getOutput('vpc')
const dbConfig = storageStack.getOutput('dbConfig')
const userPool = authserverStack.getOutput('user_pool')

// Access nested stack outputs
const proxyArn = storageStack.getOutput('aurora').proxy.arn
const proxyEndpoint = storageStack.getOutput('aurora').proxy.endpoint

const appLambda = new Lambda({
  name: createResourceName('app'),
  vpcConfig: {
    id: vpc.id,
    subnets: vpc.privateSubnets
  },
  environment: {
    variables: {
      DB_ENDPOINT: dbConfig.endpoint,
      DB_PROXY_ENDPOINT: dbConfig.proxyEndpoint
    }
  },
  dbAccess: {
    toggle: true,
    securityGroupId: dbConfig.sgId,
    rdsArn: dbConfig.arn,
    rdsResourceId: dbConfig.rdsResourceId
  },
  tags
})
```

### Scheduled Job Pattern
```javascript
const scheduledJob = new Lambda({
  name: createResourceName('daily-report'),
  fn: { runtime: 'nodejs18.x', dir: resolve('./jobs/daily-report') },
  timeout: 900,
  memorySize: 1024,
  eventSources: [{
    name: 'schedule',
    expression: 'cron(0 2 * * ? *)' // 2 AM UTC daily
  }],
  environment: {
    variables: {
      REPORT_BUCKET: reportBucket.bucket,
      NOTIFICATION_TOPIC: notificationTopic.arn
    }
  },
  policies: [
    { arn: 'arn:aws:iam::aws:policy/AmazonS3FullAccess' },
    { arn: 'arn:aws:iam::aws:policy/AmazonSNSFullAccess' }
  ],
  tags
})
```

### Multi-Environment Configuration
```javascript
const config = new pulumi.Config()
const isProd = ENV === 'prod'

const lambda = new Lambda({
  name: createResourceName('api'),
  timeout: isProd ? 30 : 300,
  memorySize: isProd ? 1024 : 512,
  reservedConcurrentExecutions: isProd ? 100 : undefined,
  environment: {
    variables: {
      LOG_LEVEL: isProd ? 'ERROR' : 'DEBUG',
      NODE_ENV: isProd ? 'production' : 'development'
    }
  },
  tags
})
```

## Resource Dependencies

```javascript
// Explicit dependencies
const lambda = new Lambda({
  name: createResourceName('app'),
  dependsOn: [sg, dbProxy, bucket],
  // ... config
})

// Output dependencies
module.exports = {
  vpc: {
    id: vpc.id,
    publicSubnets: vpc.publicSubnets,
    privateSubnets: vpc.privateSubnets
  },
  dbConfig: {
    endpoint: aurora.endpoint,
    proxyEndpoint: aurora.proxy.endpoint,
    arn: aurora.arn,
    sgId: dbSg.id,
    rdsResourceId: aurora.clusterResourceId
  }
}
```

## Error Handling Patterns

```javascript
// Use unwrap ONLY for non-Pulumi async operations
const secretValue = unwrap((async () => {
  try {
    const { data } = await Secret.get('api-key') // AWS SDK call
    return data.key
  } catch (err) {
    console.error('Failed to get secret:', err)
    return 'default-key' // Fallback
  }
})())

// For Pulumi resources, use apply for error handling
const s3Policy = bucket.arn.apply(arn => {
  try {
    return new aws.iam.Policy('policy', {
      policy: JSON.stringify({/* ... */})
    })
  } catch (err) {
    console.error('Failed to create policy:', err)
    throw err // Let Pulumi handle the error
  }
})

// Conditional resource creation
const prodOnlyResource = isProd ? new Lambda({
  name: createResourceName('prod-only'),
  // ... config
}) : null
```

## Advanced Patterns

### State Diffing and Rollback
```javascript
const { getStateDiff } = require('./utils')

// Get state diff for rollback scenarios
const REVERT_VERSION = process.env.REVERT_VERSION
if (REVERT_VERSION) {
  const state = await Parameter.get({ 
    name: API_STACK_STATE, 
    json: true, 
    version: REVERT_VERSION 
  })
  const diff = getStateDiff(currentState, state.data)
  console.log('State differences:', diff)
}
```

### SSH Key Management
```javascript
const { getPubKeySync } = require('./utils')

// Read SSH public key for EC2 instances
const publicKey = getPubKeySync('~/.ssh/id_rsa.pub')
const ec2Instance = new EC2({
  name: createResourceName('instance'),
  publicKey,
  // ... other config
})
```

### Resource Naming
```javascript
// Basic naming
const name = createResourceName('api')
// Output: 'myproject-dev-api'

// With prefix
const websiteName = createResourceName('app', { prefix: 'web-' })
// Output: 'web-myproject-dev-app'

// With null as first argument and options
const resourceName = createResourceName(null, { 
  prefix: 'goanna-'
})
// Output: 'goanna-myproject-dev'

// No arguments - uses project name only
const defaultName = createResourceName()
// Output: 'myproject-dev'

// Complex naming patterns
const timestampedName = createResourceName('resource', { 
  prefix: 'temp-',
  suffix: `-${Date.now()}`
})
// Output: 'temp-myproject-dev-resource-1234567890'
```

### Helper Utilities
```javascript
// Check if production environment
const isProd = ENV === 'prod'
const isStaging = ENV === 'staging'
const isDev = !isProd && !isStaging

// Environment-based configuration
const config = {
  instanceType: isProd ? 't3.large' : 't3.micro',
  minInstances: isProd ? 2 : 1,
  maxInstances: isProd ? 10 : 2,
  enableMonitoring: isProd || isStaging,
  protectResources: isProd
}

// Stack organization
const thisStack = getStack({ project: PROJ, ...STACK_META })
const existingFiles = thisStack.getOutput('files')
```

## Complex Policy Patterns

### Creating Policies from Stack Outputs
```javascript
// Policy creation from output ARN
const snsPolicy = pulumi.output(topic.arn).apply(arn => 
  new aws.iam.Policy('sns-publish', {
    name: createResourceName('sns-publish'),
    policy: JSON.stringify({
      Version: '2012-10-17',
      Statement: [{
        Effect: 'Allow',
        Action: ['sns:Publish'],
        Resource: arn
      }]
    })
  })
)

// Policy from cross-stack output
const invoke_fetch_lambda_policy_name = createResourceName('fetch-lambda') 
const invoke_fetch_lambda_policy = fetchStack.getOutput('lambda').arn.apply(arn => 
  new aws.iam.Policy(invoke_fetch_lambda_policy_name, {
    name: invoke_fetch_lambda_policy_name,
    description: 'IAM policy for invoking fetch lambda',
    path: '/',
    policy: JSON.stringify({
      Version: '2012-10-17',
      Statement: [{
        Action: ['lambda:InvokeFunction'],
        Resource: arn,
        Effect: 'Allow'
      }]
    }),
    tags: {
      ...tags,
      Name: invoke_fetch_lambda_policy_name
    }
  })
)

// Multiple outputs combined
const lambdaInvokePolicy = pulumi.all([
  lambda1.arn,
  lambda2.arn,
  lambda3.arn
]).apply(([arn1, arn2, arn3]) => 
  new aws.iam.Policy('lambda-invoke', {
    policy: JSON.stringify({
      Version: '2012-10-17',
      Statement: [{
        Effect: 'Allow',
        Action: ['lambda:InvokeFunction'],
        Resource: [arn1, arn2, arn3]
      }]
    })
  })
)
```

## Module Organization

### Stack Exports Pattern
```javascript
// Define clear exports for cross-stack references
module.exports = {
  // Network outputs
  vpc: {
    id: vpc.id,
    publicSubnets: vpc.publicSubnets,
    privateSubnets: vpc.privateSubnets,
    isolatedSubnets: vpc.isolatedSubnets,
    availabilityZones: vpc.availabilityZones
  },
  // Database configuration
  dbConfig: {
    endpoint: aurora.endpoint,
    proxyEndpoint: aurora.proxy.endpoint,
    arn: aurora.arn,
    proxyArn: aurora.proxy.arn,
    sgId: dbAccessSg.id,
    rdsResourceId: aurora.clusterResourceId,
    port: aurora.port
  },
  // Lambda functions
  lambdas: {
    processor: {
      name: processorLambda.name,
      arn: processorLambda.arn,
      invokeArn: processorLambda.invokeArn
    }
  },
  // State tracking
  files: website.files // For tracking deployed files
}
```

## Best Practices

### Cross-Stack Error Handling
```javascript
// Safely get stack outputs with validation
const getStackOutput = (stack, outputName, defaultValue = null) => {
  return stack.getOutput(outputName).apply(value => {
    if (!value && !defaultValue) {
      throw new Error(`Required output '${outputName}' not found in stack`)
    }
    return value || defaultValue
  })
}

const vpc = getStackOutput(networkStack, 'vpc')
const dbConfig = getStackOutput(storageStack, 'dbConfig')
```

### Resource Tagging Strategy
```javascript
// Base tags
const baseTags = {
  Project: PROJ,
  Environment: ENV,
  ManagedBy: 'Pulumi',
  Stack: pulumi.getStack(),
  LastUpdated: new Date().toISOString()
}

// Resource-specific tags
const createTags = (resourceType, additionalTags = {}) => ({
  ...baseTags,
  ResourceType: resourceType,
  ...additionalTags
})

// Usage
const lambda = new Lambda({
  name: createResourceName('processor'),
  tags: createTags('Lambda', { Team: 'DataEngineering' })
})
```

## GraphQL Schema Stitching with AppSync

### Using graphql-schemax for Schema Management
```javascript
// Example schemax definition (./app/schemax.js)
const Message = { message: 'String' }

const Page = type => ({
  count: 'Int',
  data: `[${type}]`,
  version: 'ID!'
})

const phone = {
  code: 'Int!',
  number: 'Float!'
}

const schemax = {
  ignoreRules: ['Unknown directive'],
  defs: [
    'type Organization', {
      id: 'ID!',
      plan: ['free', 'premium', 'organization'],
      plan_purchase_date: 'String',
      plan_expiry_date: 'String',
      plan_history: '[Plan]',
      plan_auto_renew: 'Boolean',
      go_weather_credit: 'Float',
    },
    'type Plan', {
      plan: ['free', 'premium', 'organization'],
      plan_purchase_date: 'String',
      plan_expiry_date: 'String'
    },
    'type User', {
      id: 'String!',
      auth_id: 'String!',
      stripe_customer_id: 'ID',
      first_name: 'String',
      last_name: 'String',
      email: 'String!',
      phone: { ':': phone },
      username: 'String!',
      metadata: 'String',
      default_tower_id: 'ID',
      create_date: 'String!',
      organizations: '[Organization]'
    },
    'type Query @aws_cognito_user_pools', {
      users: { 
        me: 'Boolean',
        where: { id: 'ID', auth_id: 'ID' }, 
        sort: { dir: ['asc', 'desc'] }, 
        limit: 'Int', 
        ':': Page`User`
      },
      all_users: { ':': '[UserReport]' }
    },
    'type Mutation @aws_cognito_user_pools', {
      user_update: { 
        first_name: 'String', 
        last_name: 'String', 
        phone, 
        default_tower_id: 'ID',
        plan_auto_renew: 'Boolean',
        metadata: 'String',
        ':': { ...Message, data: 'User' }
      }
    }
  ]
}

// Field resolvers for nested types
const fieldResolvers = [{ 
  type: 'User',
  field: 'organizations',
  operation: 'BatchInvoke' // 'Invoke' (default) or 'BatchInvoke'
}]

module.exports = { schemax, fieldResolvers }
```

### AppSyncLambda Class for Domain-Driven GraphQL APIs

> `AppSyncLambda.js` details in the Annex.

```javascript
const { AppSyncLambda } = require('./AppSyncLambda')
const { unwrap } = require('@cloudlessopenlabs/pulumix')
const { Schemax } = require('graphql-schemax')
const { schemax, fieldResolvers } = require('./app/schemax')

// Lambda that serves as AppSync resolver with schema registration
const lambda = pulumi.all([
  get_stripe_secret(STRIPE_SECRET_NAME, STRIPE_PUBLIC_KEY_SECRET_NAME), 
  storageStack.getOutput('dockerArgs'),
  fetchStack.getOutput('lambda').arn
]).apply(([secret_key, args, fetch_lambda_arn]) => {
  const dockerArgs = {
    ...args,
    ...secret_key,
    FETCH_LAMBDA_ARN: fetch_lambda_arn
  }
  
  return new AppSyncLambda({
    api: 'user', // API name for analytics
    project: PROJ, // Pulumi project name
    env: ENV, // Environment (dev, prod, etc.)
    dir: join(__dirname, './app'), // Docker project directory
    timeout: 300,
    memorySize: 128,
    publish: process.env.PUBLISH == 'publish', // Publish new version
    schemax, // GraphQL schema definition
    fieldResolvers, // Custom field resolvers
    dbAccess: {
      toggle: true,
      securityGroupId: storageStack.getOutput('dbConfig').sgId,
      rdsArn: storageStack.getOutput('dbConfig').arn,
      rdsResourceId: storageStack.getOutput('dbConfig').rdsResourceId
    },
    vpcConfig: {
      id: vpc.id,
      subnets: vpc.privateSubnets
    },
    environment: {
      LOG_LEVEL: 'WARN',
      LOG_INTERVAL_IN_MIN: 240
    },
    dockerArgs,
    appSyncProjectsParameterName: APPSYNC_API_PROJECTS_PARAMETER_NAME,
    logGroupsParameterName: LOG_GROUPS_PARAMETER_NAME,
    gitHubTokenSecretName: GITHUB_TOKEN_SECRET_NAME,
    schedule: 'rate(10 minutes)',
    policies: [invoke_fetch_lambda_policy]
  })
})
```

### Complete AppSync API with Multiple Lambda Resolvers
```javascript
// In the main AppSync stack
const { dataSource, resolvers } = appSync.createDataSourceResolvers({
  name: resolverName,
  api: {
    id: graphql.id,
    roleArn: graphql.role.arn
  },
  schema: {
    value: lambdaSchema,
    includes: ['Query', 'Mutation', 'Subscription'] // Auto-create resolvers for these types
  },
  functionArn: aliasArn,
  maxBatchSize: 500,
  tags
})

// Add custom field resolvers
if (fieldResolvers && fieldResolvers.length) {
  for (const fieldResolver of fieldResolvers) {
    if (fieldResolver && fieldResolver.type && fieldResolver.field) {
      const resolver = new appSync.Resolver({
        name: `${apiStack.name}-${fieldResolver.type}-${fieldResolver.field}-${ENV}`,
        api: {
          id: graphql.id,
          roleArn: graphql.role.arn
        },
        type: fieldResolver.type,
        field: fieldResolver.field,
        dataSource,
        mappingTemplate: {
          operation: fieldResolver.operation == 'BatchInvoke' ? 'BatchInvoke' : 'Invoke',
          payload: { field: fieldResolver.field }
        },
        maxBatchSize: 500,
        tags
      })
      resolvers.push(resolver)
    }
  }
}
```

# How to create a new Pulumi project

1. Confirm the name. The name can only contain alphanumeric characters and dashes and must be lowercase. This name will almost always be the root directory's name.
2. Confirm the short high-level project description. Auto-generate it based on the current context if possible and simply prompt the user to confirm or adjust.
3. Confirm the AWS S3 bucket name. We need this information to know where to maintain the Pulumi checkpoint files.
4. Confirm the AWS region (default `ap-southeast-2`).
5. Confirm the production AWS account ID.
6. Create a `Pulumi.yaml` file in the project's root as follows:
```yaml
name: <PROJECT_NAME>
runtime: nodejs
description: <SHORT_HIGH_LEVEL_PROJECT_DESCRIPTION>
backend:
  url: s3://<PULUMI_CHECKPOINT_BUCKET_NAME>
```

Replace the following tokens as follows:
- `<PROJECT_NAME>` is the project name defined in step 1.
- `<SHORT_HIGH_LEVEL_PROJECT_DESCRIPTION>` is the short high-level project description defined in step 2.
- `<PULUMI_CHECKPOINT_BUCKET_NAME>` is the bucket name defined in step 3.

7. Create a new `Pulumi.<PROJECT_NAME>.prod.yaml` (where `<PROJECT_NAME>` is the project name defined in step 1) in the project's root as follows: 
```yaml
config:
  aws:region: <AWS_REGION>
  aws:allowedAccountIds:
  - "<AWS_ACCOUNT_ID>"
```

Replace the following tokens as follows:
- `<AWS_REGION>` is the AWS region defined in step 4.
- `<AWS_ACCOUNT_ID>` is the production AWS account ID defined in step 5. **IMPORTANT: As you can see in the YAML template above, this value must be wrapped in double quotes. Otherwise, account IDs that start with 0 would lose that leading 0.**

8. Update the `package.json` (or create it if it does not exist yet) and set its properties as follows:
  1. `name` is the project name defined in step 1.
  2. `description` is the short high-level project description defined in step 2.
  3. `scripts` is set up like this template (replace all occurrences of `PROJECT_NAME` with the project name defined in step 1):
  ```json
  {
    "scripts": {
        "tag": "func() { git add --all; git commit -am \"deploy to $1\"; git tag -a $(date -u +%Y%m%d-%H%M%S-$1) -m $(date -u +%Y%m%d-%H%M%S-$1); }; func",
        "up": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi up -s PROJECT_NAME.$1 -y;[ $? == 0 ] && npm run tag $1; }; func",
        "prev": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi preview -s PROJECT_NAME.$1; }; func",
        "out": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi stack output -s PROJECT_NAME.$1 --json; }; func",
        "refresh": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi refresh -s PROJECT_NAME.$1 -y; }; func",
        "cancel": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi cancel -s PROJECT_NAME.$1 -y; }; func",
        "blast": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi destroy -s PROJECT_NAME.$1; }; func",
        "clean": "func() { cp Pulumi.PROJECT_NAME.$1.yaml Pulumi.PROJECT_NAME.$1.backup.yaml; export PULUMI_CONFIG_PASSPHRASE=;pulumi stack rm PROJECT_NAME.$1; cp Pulumi.PROJECT_NAME.$1.backup.yaml Pulumi.PROJECT_NAME.$1.yaml; rm -rf Pulumi.PROJECT_NAME.$1.backup.yaml; }; func",
        "import": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi stack export -s PROJECT_NAME.$1 > stack.json; }; func",
        "export": "func() { export PULUMI_CONFIG_PASSPHRASE=;pulumi stack import -s PROJECT_NAME.$1 --file stack.json; }; func",
        "rm_pending_ops": "func() { node -e \"require('fs').writeFileSync('./stack.json',JSON.stringify((()=>{const s=require('./stack.json');delete(s.deployment.pending_operations);return s;})(), null, '  '));\"; }; func",
        "unlock": "func() { npm run import $1;npm run rm_pending_ops;npm run export $1;rm -rf ./stack.json; }; func",
        "dev": "TZ=UTC NODE_ENV=dev node index.js",
        "lint": "eslint index.js src/ test/ app/ app_ip_logger/ --fix",
        "push": "git push --follow-tags origin master",
        "push:npm": "git push --follow-tags origin master && npm publish",
        "rls": "standard-version --release-as",
        "start": "TZ=UTC NODE_ENV=production node index.js",
        "test": "mocha --exit",
        "v": "node -e \"console.log(require('./package.json').version)\""
    }
  }
  ```

9. Install `@cloudlessopenlabs/pulumix`: `npm i @cloudlessopenlabs/pulumix`
10. Create an empty `index.js` file that will contain the code to provision the Pulumi stack.
11. Optionally, if an app is part of the project, create an empty `app` directory that will contain the app project.

# Annex
## `AppSyncLambda.js`

**AppSyncLambda.js**
```js
const pulumi = require('@pulumi/pulumi')
const { Schemax } = require('graphql-schemax')
const { unwrap, aws: { 
  Lambda,
  Secret, 
  rds:{ policy: { createConnectPolicy } },
  ssm: { Parameter }
} } = require('@cloudlessopenlabs/pulumix')
const { compress } = require('shrink-string')
const git = require('./git')

class AppSyncLambda extends Lambda {
  /**
   * 
   * @param {String}        api               API name (e.g., 'user')
   * @param {String}        project             Pulumi project name (e.g., 'workloads-api-user'). This is just a Pulumi convention to name resources using this name as a prefix.
   * @param {String}        env               e.g., 'prod' or 'dev'.
   * @param {String}        dir               Path to the Docker project.
   * @param {String}        schedule            e.g., 'rate(1 minute)'
   * @param {Object}        vpcConfig
   * @param {Output<String>}      .id
   * @param {Output<[String]>}    .subnetIds
   * @param {Output<[Subnet]>}    .subnets
   * @param {Object}        dbAccess      
   * @param {Boolean}         .toggle           Default true.
   * @param {Output<String>}      .securityGroupId      Security group that grants access to the DB
   * @param {Output<String>}      .rdsArn           RDS ARN of the cluster or the RDS proxy. This is used to create a User ARN for the lambda so it is allowed to executes SQL queries against that RDS cluster, instance or proxy.
   * @param {Output<String>}      .rdsResourceId        Required if you're connecting directly to RDS without the RDS proxy
   * @param {Output<Object>}    dockerArgs
   * @param {Output<String>}      .DB_HOST
   * @param {Output<String>}      .DB_NAME
   * @param {Output<String>}      .DB_PORT
   * @param {Output<String>}      .DB_REGION
   * @param {Output<String>}      .DB_USERNAME
   * @param {String}        logGroupsParameterName      AWS Parameter Store variable that stores all the CloudWatch log groups that must be monitored.
   * @param {String}        appSyncProjectsParameterName  AWS Parameter Store variable that stores all the Pulumi projects that host a GraphQL domain API.
   * @param {String}        gitHubTokenSecretName     AWS Secret Manager variable name. This variable stores the GitHub token used to install GitHub private NPM packages in the Lambda.
   * @param {Number}        timeout             Default 5 (sec) 
   * @param {Number}        memorySize            Default 128 (MB)
   * @param {Boolean}       publish       
   * @param {Object}        tags        
   * @param {Object}        schemax             Please refer to the graphql-schemax constructor doc: https://www.npmjs.com/package/graphql-schemax#constructor
   * @param {[Object]}      fieldResolvers[]        Array of fields that must need to be explicitly resolved.
   * @param {String}          .type           e.g., 'Tower'
   * @param {String}          .field            e.g., 'devices'
   * @param {[Output<Policies>]}  policies
   *
   * @return {Output<Lambda>}   lambda
   * @return {Output<String>}     .id
   * @return {Output<String>}     .name
   * @return {Output<String>}     .arn
   * @return {Output<Object>}     ...           
   * @return {Output<Role>}     .role
   * @return {Output<LogGroup>}   .logGroup
   * @return {Object}         .schedule
   * @return {Output<EventRule>}      .eventRule            
   * @return {Output<EventTarget>}    .eventTarget
   * @return {Output<Permission>}     .permission
   * @return {Output<Parameter>}    .parameterStore
   */
  constructor({ api, environment, schedule, project, env, dir, vpcConfig, dbAccess, dockerArgs:_dockerArgs, logGroupsParameterName, appSyncProjectsParameterName, gitHubTokenSecretName, timeout=5, memorySize=128, publish, tags:_tags, schemax, fieldResolvers, policies:_policies }) {
    if (!api)
      throw new Error('Missing required \'api\' argument.')
    if (!project)
      throw new Error('Missing required \'project\' argument.')
    if (!env)
      throw new Error('Missing required \'env\' argument.')
    if (!dir)
      throw new Error('Missing required \'env\' argument.')
    if (!schemax)
      throw new Error('Missing required \'schemax\' argument.')
    if (!appSyncProjectsParameterName)
      throw new Error('Missing required \'appSyncProjectsParameterName\' argument.')

    // Validate the schema
    const schema = new Schemax(schemax)
    schema.toString() // The 'toString' validates the schema

    const PROJECT = `${project}-${env}`

    const tags = {
      ...(_tags||{}),
      Project: project,
      Env: env
    }

    // Gets the GitHub token required to npm install private libraries.
    const asyncData = pulumi.all([
      _getGitHubAccessToken(gitHubTokenSecretName), 
      _dockerArgs,
      dbAccess?.securityGroupId,
      dbAccess?.rdsArn,
      dbAccess?.rdsResourceId||null
    ]).apply(([{ github_access_token }, __dockerArgs, dbAccessSgId, rdsArn, rdsResourceId]) => {
      const policies = [...(_policies||[])]
      const securityGroupIds = []
      let dockerArgs = {
        LOG_META: JSON.stringify({ api_name:api }),
        GITHUB_ACCESS_TOKEN: github_access_token
      }

      // Get the DB access resources.
      if (dbAccess && (dbAccess.toggle === undefined || dbAccess.toggle)) {
        if (!dbAccessSgId)
          throw new Error('Missing required \'dbAccess.securityGroupId\' argument. This argument is required when \'dbAccess.toggle\' is true.')
        if (!rdsArn)
          throw new Error('Missing required \'dbAccess.rdsArn\' argument. This argument is required when \'dbAccess.toggle\' is true.')

        dockerArgs = { ...dockerArgs, ...(__dockerArgs||{}) }
        securityGroupIds.push(dbAccessSgId)
        policies.push(createConnectPolicy({ 
          name:`${project}-${env}-access-rds`, 
          rdsArn, 
          resourceId:rdsResourceId 
        }))
      }

      return {
        policies,
        securityGroupIds,
        dockerArgs
      }
    })

    // Create Lambda
    super({
      name: PROJECT,
      fn: { 
        dir,
        args: asyncData.dockerArgs
      },
      timeout, 
      memorySize,
      environment,
      eventSources: !schedule ? null : [{
        name: 'schedule',
        expression: schedule,
        payload: {
          schedule: true
        }
      }],
      vpcConfig: {
        vpcId: vpcConfig?.id,
        subnets: vpcConfig?.subnets,
        subnetIds: vpcConfig?.subnetIds,
        securityGroupIds: asyncData.securityGroupIds,
        allResponsesAllowed: true
      },
      policies: asyncData.policies,
      cloudwatch: true,
      logsRetentionInDays: 7,
      publish,
      tags
    })

    // 1. Creates a new AWS Parameter Store variable called `${PROJECT}` and store the current state into it (if publish mode)
    // 2. Register the Lambda' log group into the AWS Parameter Store variable called `${logGroupsParameterName}`.
    const output = pulumi.all([
      this.logGroup.name,
      this.version,
      compress(JSON.stringify(schemax)),
      Promise.all([git.rev.getHead(), git.remote.getOrigin()]),
      Parameter.get({ name:PROJECT }),
      logGroupsParameterName ? Parameter.get({ name:logGroupsParameterName, json:true }) : null,
      Parameter.get({ name:appSyncProjectsParameterName, json:true })
    ]).apply(([
      logGroupName, 
      version, 
      compressedSchemax, 
      [[hashErrors, hash], [originErrors, origin]],
      projectParam,
      logGroupsParam,
      appSyncProjectsParam
    ]) => {
      if (!logGroupName)
        throw new Error('Missing log group name')
      if (logGroupsParameterName && !logGroupsParam) 
        throw new Error(`Parameter Store '${logGroupsParameterName}' not found. To fix this, please manually create this AWS Parameter Store via the AWS console.`)
      if (!appSyncProjectsParam) 
        throw new Error(`Parameter Store '${appSyncProjectsParameterName}' not found. To fix this, please manually create this AWS Parameter Store via the AWS console.`)

      // Stores the latest stable version
      let value
      if (publish) { // Publish a new version
        if (!version)
          throw new Error('The lambda output failed to return a \'version\' property.')

        if (hashErrors)
          console.log(`WARNING: Failed to get the git HEAD short hash. Details: ${(hashErrors[0]||{}).message}`)
        if (originErrors)
          console.log(`WARNING: Failed to get the git remote origin. Details: ${(originErrors[0]||{}).message}`)

        value = JSON.stringify({
          version,
          git: {
            origin: origin||'',
            hash: hash||''
          },
          schemax: compressedSchemax,
          fieldResolvers: fieldResolvers || null
        })
      } else { // Get the current version to maintain the status quo
        if (!projectParam)
          throw new Error(`Parameter Store '${PROJECT}' not found. To fix this, publish this API first.`)
        if (!projectParam.value)
          throw new Error(`Parameter Store '${PROJECT}' not found. To fix this, publish this API first.`)
        value = projectParam.value
      }

      // Save stable state in Parameter Store
      const state = new Parameter({
        name: PROJECT,
        value,
        tags
      })

      // Make sure the log group is saved into AWS Parameter Store 
      const logGroupsValues = logGroupsParam?.value||[]
      // Register the log group to Parameter Store if it is not there already.
      const registerLogGroup = logGroupsParameterName && !logGroupsValues.some(x => logGroupName == x)
      if (registerLogGroup)
        logGroupsValues.push(logGroupName)

      // Make sure that this Pulumi stack is listed in the 'appSyncProjectsParameterName' AWS Parameter Store variable.
      const appSyncProjectsValues = appSyncProjectsParam?.value||[]
      // Register the this Pulumi stack to Parameter Store if it is not there already.
      const registerAppSyncStack = !appSyncProjectsValues.some(s => s && s == project)
      if (registerAppSyncStack)
        appSyncProjectsValues.push(project)

      return pulumi.all([
        registerLogGroup ? Parameter.createOrUpdate({ name:logGroupsParameterName, value:logGroupsValues, overWrite:true }) : null,
        registerAppSyncStack ? Parameter.createOrUpdate({ name:appSyncProjectsParameterName, value:appSyncProjectsValues, overWrite:true }) : null
      ]).apply(() => {
        return {
          parameterStore: state
        }
      })
    })

    this.parameterStore = output.parameterStore
  }
}

const _getGitHubAccessToken = gitHubTokenSecretName => unwrap((async () => {
  if (!gitHubTokenSecretName)
    return null
  const { data: { github_access_token } } = await Secret.get(gitHubTokenSecretName)
  if (!github_access_token)
    throw new Error('\'github_access_token\' property not found in secret ID \'github-read-packages-access-token\'.')
  return { 
    github_access_token
  }
})())

module.exports = {
  AppSyncLambda
}
```

**git.js**
```js
const { error:{ catchErrors, wrapErrors } } = require('puffy-core')
const cp = require('child_process')

const exec = cmd => new Promise((next,fail) => cp.exec(cmd, (error, stdout) => error ? fail(error) : next(stdout)))

const isGitError = error => {
  if (!error)
    return false

  if (!error.message)
    return true

  return /(fatal:|error:)/.test(error.message.toLowerCase())
}

const execCommand = (cmd, errMsg) => catchErrors((async () => {
  try {
    const msg = await exec(cmd)
    return (msg||'').replace(/\n/g,'')
  } catch (err) {
    throw wrapErrors(errMsg, [err])
  }
})())

/**
 * Git get HEAD short hash.
 * 
 * @return {String}  short hash
 */
const getHead = () => execCommand('git rev-parse --short HEAD', 'Failed to get the HEAD hash')
const getOrigin = () => execCommand('git remote get-url origin', 'Failed to get the Git remote origin')

// getOrigin().then(console.log)

module.exports = {
  rev: {
    getHead
  },
  remote: {
    getOrigin
  },
  isGitError
}
```

## Basic App `Dockerfile` and `.gitignore` examples
### NodeJS project

> Full AWS Docker images list at https://hub.docker.com/r/amazon/aws-lambda-nodejs

**.gitignore:**

```
node_modules
.git
*.log
Dockerfile
*.md
tests/
```
**Dockerfile**

```Dockerfile
FROM amazon/aws-lambda-nodejs:20.2025.04.26.12-arm64
ARG FUNCTION_DIR="/var/task"
ARG GITHUB_ACCESS_TOKEN
ARG HELLO_WORLD

ENV HELLO_WORLD=$HELLO_WORLD

# Create function directory
RUN mkdir -p ${FUNCTION_DIR}

# Setup access to the private GitHub package
RUN echo "//npm.pkg.github.com/:_authToken=$GITHUB_ACCESS_TOKEN" >> ~/.npmrc
COPY .npmrc ${FUNCTION_DIR}

# Install all dependencies
COPY package*.json ${FUNCTION_DIR}
RUN npm install --only=prod --prefix ${FUNCTION_DIR}

# Copy app files
COPY . ${FUNCTION_DIR}

# Set the CMD to your handler (could also be done as a parameter override outside of the Dockerfile)
CMD [ "index.handler" ]
```

### Python project

> Full AWS Docker images list at https://hub.docker.com/r/amazon/aws-lambda-python

**.gitignore:**

```
Dockerfile
README.md
LICENSE
.env
.git
*.log
*.md
tests/
```
**Dockerfile**

```Dockerfile
FROM amazon/aws-lambda-python:3.10
ARG GITHUB_ACCESS_TOKEN
ARG HELLO_WORLD

ENV HELLO_WORLD=$HELLO_WORLD

COPY prod-requirements.txt  .
RUN  pip3 install -r prod-requirements.txt --target "${LAMBDA_TASK_ROOT}"

# Fix scikit_learn bug. Without this env var, scikit_learn throws "cannot allocate memory in static TLS block"
ENV LD_PRELOAD "/var/task/sklearn/__check_build/../../scikit_learn.libs/libgomp-d22c30c5.so.1.0.0" 

# Copy app files
COPY src/app/. ${LAMBDA_TASK_ROOT}

# Set the CMD to your handler (could also be done as a parameter override outside of the Dockerfile)
CMD [ "main.handler" ]
```