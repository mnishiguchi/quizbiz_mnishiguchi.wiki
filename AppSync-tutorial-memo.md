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
- amplify generates schema based on a basic schema with annotations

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

## Amplify Schema Generator

```
amplify api add
? Do you have an annotated GraphQL schema? Yes
? Provide your schema file path:

amplify push

| Category | Resource name   | Operation | Provider plugin   |
| -------- | --------------- | --------- | ----------------- |
| Api      | quizbiz         | Create    | awscloudformation |
| Hosting  | S3AndCloudFront | No Change | awscloudformation |
? Are you sure you want to continue? Yes
? Do you want to generate code for your newly created GraphQL API (Y/n) n
```

```
# Example schema.graphql
type Question @model @versioned {
  id: ID!
  text: String!
  tags: [String]
  links: [String]
  explanation: String
  answers: [Answer] @connection(name: "QuestionChoices")
}

type Answer @model @versioned {
  id: ID!
  text: String
  correct: Boolean
  question: Question @connection(name: "QuestionChoices")
}

type Quiz @model(queries: {list: "listQuizzes", get: "getQuiz"}) @versioned {
  id: ID!
  title: String!
  questions: [Question] @connection
}
```

## The amplify directory

- Only place we edit is `amplify/backend/api/[api-name]/schema.graphql` your annoatated graphql schema.

## Cognito

- Identity Pools
  - for self-namaged users
- Identity Provider integrations
  - for social (FB, Twitter, Google and Amazon)
  - requires signup for dev program
- User groups
  - support for [S3 Access Control List(ACL)](https://docs.aws.amazon.com/AmazonS3/latest/dev/acl-overview.html)
- Customize email and SMS messages for Multi-factor authentication
- Customize attributes for your users ex. name, email
- Can switch from Identity Pool to Identity Provider integrations without changing code

## Add authentication using Cognito

```bash
# Set up Congnito
amplify add auth
amplify push

# Verify that Cognito is installed
cat src/aws-exports.js

# Switch from API key to Amazon Cognito User Pool
amplify api update
amplify push
```

In AppSync Queries page, try to run a query

- It is expected to fail.

```
query AllQuestions {
  listQuestions {
    nextToken
    items {
      id
      text
      answers {
        nextToken
      }
      explanation
    }
  }
}
```

```json
{
  "errors": [
    {
      "errorType": "UnauthorizedException",
      "message": "Unable to parse JWT token."
    }
  ]
}
```

In Cognito Console, create:

- a user
- an app client
  - uncheck `Generate client secret`
  - check `Enable username-password (non-SRP) flow for app-based authentication (USER_PASSWORD_AUTH)`
  - get an app client ID

In AppSync Queries page, log in as that user using the app client ID.

- Now I can run queries.

## Authorization for object access in queries and mutations

### authorization checks

- get: If the record's owner is not the same as the logged-in user (via `$ctx.identity.username`), throw `$util.unauthorized()`
- list: Filter `$ctx.result.items` for owned items
- create: Inject the logged-in user's `$ctx.identity.username` as the owner field automatically
- update: Add conditional update that checks the stored owner field is the same as `$ctx.identity.username`
- delete: Checks the stored owner field is the same as `$ctx.identity.username`

### Examples

Reject access unless user is an owner.

```
type MyThing
  @model
  @auth(rules: [{ allow: owner }])
{
  id: ID!
  title: String!
}
```

Authorize the "instructors" group for everything and anthorize the "students" group only for `get` and `list`.

```
type Quiz
  @model(queries: {list: "listQuizzes", get: "getQuiz"})
  @versioned
  @auth(
    rules: [
      { allow: groups, groups: ["instructors"] },
      {
        allow: groups, groups: ["students"],
        mutations: [],
        queries: [get, list]
      },
    ]
  )
{
  id: ID!
  title: String!
  questions: [Question] @connection
}
```

## The `Connect` component

```jsx
  <Connect
    query={graphqlOperation(ListQuizzes)}
    subscription={graphqlOperation(SubscribeToQuizzes)}
    onSubscriptionMsg={(prev, data) => {
      // Updata the old data with new data
    }}
  >
    {({ data: { listItems }, loading, error }) => {
      if (error) return <h1>Error</h1>;
      if (loading || !listItems) return <h3>No data yet...</h3>;

      return <ItemView gqlItems={listItems ? listItems.items : []} />;
    }}
  </Connect>
```

## Cleaning up amplify resources

### Checklist

- `git add and push` for all the changes
  - ex. `schema.graphql`
- Take a back up for database in needed
- Run `amplify delete`
  - All resources managed by Amplify will be deleted such as DunamoDB tables, IAM toles, AppSync resolvers and S3 buckets
- Disable or delete user for Amplify

Alternatively we can manually clean up resources

- Delete AppSync API
- DeleteDynamoDB tables
- Delete IAM roles
  - db access
  - logging

## TODO

- [ ] how to prefix DynamoDB table name? ex: `mnishiguchi-Quiz`
