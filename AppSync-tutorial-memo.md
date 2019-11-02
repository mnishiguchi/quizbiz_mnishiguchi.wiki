## Tutorial

- https://learn.acloud.guru/course/intro-aws-appsync/dashboard
- https://github.com/ACloudGuru-Resources/Course_Introduction_to_AWS_AppSync

## Creating a new API

- 1. Create IAM role
  - Data source role: grants AppSync access to DynamoDB tables or other data sources [example](https://github.com/mnishiguchi/quizbiz_mnishiguchi/wiki/Data-source-access-policy-example)
  - Logging role: grants AppSync access to send logs to CloudWatch
- 2. Create an AppSync API instance
  - Enable logging in Settings section
  - Design a schema in Schema section
- 3. Create data source (DynamoDB)
- 4. Register data source in the AppSinc instance
- 5. Connect to the API
  - Attach resolvers to schema
- 6. Run test queries
  - Create a record
  - Get a single item by id
  - Get a list of all items

## Terms

- Role: IAM object that lets AppSync access other services
  - Data source role: grants AppSync access to DynamoDB tables or other data sources
  - Logging role: grants AppSync access to send logs to CloudWatch
- API: all the components behind an endpoint
- Data Source: any onf the AppSync-supported providers for user data, such as DynamoDB or ElasticSearch
- Resolver: a transformation written using Velocity Template Language(VTL) that changes the output from a data source to match the output of a schema

## DynamoDB

- A fully-managed database that offers NoSQL key-value and query operations
- Scaling is up to your throughput settings
- All fields EXCEPT keys are optional
- Queries should be planned in advance
- requires forethought and schema design

### Query

- executed against a pre-selected field or pair of fields
- must have an index created in advance
- eliminates need to scan entire database

### Global index

- have independent read/write capacity

## Velocity Template Language(VTL)

- A simple programming language.
- Your input is variables such as `$context` and the output is a JSON document.
- Strings, lists, maps and numbers can be altered in VLT
- Can be used to:
  - set defaults
  - normalize values using built-in functions such as `String.upper()` or `$util.defaultNull`
- Because GraphQL can include Cognito user and group information, resolvers can perform object-level authorization.

## Resolver

- a transformation written using Velocity Template Language(VTL)
- consists of:
  - request mapping template
  - response mapping template

```
                         _______schama________
                        |                     |
client -> request template  -> data source -> response template -> client
           $ctx.args.input     (DynamoDB etc)  $ctx.result
           Format request                      Dump JSON
```

- docs: https://docs.aws.amazon.com/appsync/latest/devguide/resolver-util-reference.html

## Queries

- example queries: https://gist.github.com/mnishiguchi/afdb9863cefdea21f9543871c2f4991b

## Create an APP

```bash
npx create-react-app quizbiz_mnishiguchi
cd quizbiz_mnishiguchi
yarn add lodash async-retry semantic-ui-css semantic-ui-react aws-amplify-react aws-amplify
```

## Set up Amplify

- Create IAM user with `AdministratorAccess` policy or equivalent group
  - Get credentials
- Run `amplify init`
  - `Do you want to use an AWS profile?: No`
  - Paste in credentials
  - (Apmlify will create CloudFormation stack and resources)

```bash
$ amplify status

Current Environment: dev

| Category | Resource name | Operation | Provider plugin |
| -------- | ------------- | --------- | --------------- |
```

## Add static site housting

### S3

- simple
- no caching
- less management

### S3 + CloudFront

- content is cached close to users
- fine-grained control over cache lifecycles
- custom SSL certifications
- multiple domain names

```bash
amplify status

amplify hosting add
amplify publish

amplify status
```

## push vs publish

### Both

- Update resources in CloudFormation
- Pushes API, CDN and other changes

### Only Publish

- Build React app
- Publishes static content to S3

## Amplify Schema Annotations

- GraphQL transform doc: https://aws-amplify.github.io/docs/cli-toolchain/graphql
- can be added either on a type or attribute

```
type MyType @HERE {
  AttributeWhatever: SomeType @HERE
}
```

### `@model`

- Create a DynamoDB table
- Create a bunch of methods for queries, mutations and subscriptions

### `@versioned`

- Add an increamenting counter to a model
- Great for offline conflict resolution

### `@auth`

- requires Cognito
- can automatically add an `owner` field to a model
- can access Cognito groups, user name and ID
- can restrict to a custom cognito group as in `@auth(rules: [{allow: owner}])`

### `@connection`

- support for one-to-one or one-to-many relationships
- used for objects that have children such as quizzes with questions
- can help avoid DynamoDB record size limit

### `@searchable`

- automatically streams records to ElasticSearch
- search by match, matchPhrase, multiMatch etc
- DynamoDB still maintains records but ElasticSearch is used for searches

