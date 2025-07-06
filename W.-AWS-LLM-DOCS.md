# @cloudlessopenlabs/pulumix AWS Infrastructure Patterns

## Quick Setup

**Key Distinction**: 
- Use `unwrap()` for AWS SDK calls that return regular Promises (e.g., `Secret.get()`, `Parameter.get()`)
- Use `.apply()` for Pulumi Outputs from resources
- Use `pulumi.all()` to combine multiple values (both wrapped and Outputs)

```javascript
const pulumi = require('@pulumi/pulumi')
const aws = require('@pulumi/aws')
const { aws: { VPC, SecurityGroup, EC2, Lambda, rds, sqs, sns, s3, Secret, Parameter, apiGateway, appSync, cognito }, getProject, getStack, unwrap } = require('@cloudlessopenlabs/pulumix')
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
  subnets: [{ type: 'public' }, { type: 'private' }],
  numberOfAvailabilityZones: 3,
  numberOfNatGateways: 0, // 0 for cost savings, >0 for internet access from private
  protect: false,
  tags
})
// Outputs: vpc.id, vpc.publicSubnets, vpc.privateSubnets, vpc.isolatedSubnets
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
    securityGroupIds: [sg.id]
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
```

## Database

### Aurora PostgreSQL with RDS Proxy
```javascript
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
  subnetIds: vpc.isolatedSubnets.apply(subnets => subnets.map(s => s.id)),
  proxy: {
    enabled: true,
    iam: true, // Force IAM authentication
    requireTls: true // Require TLS connections
  },
  cloudWatch: true, // Enable CloudWatch logging
  protect: true,
  tags
})
// Outputs: aurora.endpoint, aurora.proxy.endpoint, aurora.arn, aurora.clusterResourceId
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

// Complex naming patterns
const resourceName = createResourceName(null, { 
  prefix: 'goanna-',
  suffix: `-${Date.now()}`
})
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