# Serverless Task Manager API

A complete CRUD REST API built entirely on serverless AWS services — a good
reference project for a cloud computing internship.

## Architecture

```
Client
  │
  ▼
API Gateway (REST API)
  │
  ├── POST   /tasks           → CreateTaskFunction  (Lambda)
  ├── GET    /tasks           → ListTasksFunction    (Lambda)
  ├── GET    /tasks/{taskId}  → GetTaskFunction      (Lambda)
  ├── PUT    /tasks/{taskId}  → UpdateTaskFunction   (Lambda)
  └── DELETE /tasks/{taskId}  → DeleteTaskFunction   (Lambda)
                                     │
                                     ▼
                              DynamoDB (tasks-table)
```

Everything is defined as infrastructure-as-code in `template.yaml` using the
**AWS Serverless Application Model (SAM)** — no manual console clicking
required. All Lambda functions use Node.js 20.x and the AWS SDK v3.

## Project structure

```
serverless-task-api/
├── template.yaml              # SAM/CloudFormation infra definition
├── package.json
├── src/
│   ├── handlers/
│   │   ├── createTask.js      # POST   /tasks
│   │   ├── listTasks.js       # GET    /tasks
│   │   ├── getTask.js         # GET    /tasks/{taskId}
│   │   ├── updateTask.js      # PUT    /tasks/{taskId}
│   │   └── deleteTask.js      # DELETE /tasks/{taskId}
│   └── lib/
│       ├── dynamoClient.js    # shared DynamoDB Document Client
│       └── response.js        # shared HTTP response/CORS helper
└── tests/
    └── createTask.test.js     # example Jest unit test with mocked AWS SDK
```

## Prerequisites

- An AWS account
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configured (`aws configure`)
- [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
- Node.js 20.x
- Docker (only needed for `sam local` testing)

## 1. Install dependencies

```bash
npm install
```

## 2. Run and test locally (no AWS account calls needed)

```bash
npm test
```

This runs the Jest suite against a **mocked** DynamoDB client
(`aws-sdk-client-mock`), so it costs nothing and needs no AWS credentials.

To run the API locally against a simulated API Gateway + Lambda (requires Docker):

```bash
sam build
sam local start-api
# then in another terminal:
curl -X POST http://127.0.0.1:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn AWS SAM"}'
```

## 3. Deploy to AWS

```bash
sam build
sam deploy --guided
```

`--guided` walks you through:
- Stack name (e.g. `task-api-dev`)
- AWS Region
- Confirming IAM role creation (SAM creates least-privilege roles per function)

After deploy, SAM prints the `ApiEndpoint` output — that's your live base URL.

## 4. Try the live API

```bash
BASE_URL="<ApiEndpoint from deploy output>"

# Create a task
curl -X POST "$BASE_URL/tasks" \
  -H "Content-Type: application/json" \
  -d '{"title": "Finish internship report", "description": "Due Friday"}'

# List tasks
curl "$BASE_URL/tasks"

# Get one task
curl "$BASE_URL/tasks/<taskId>"

# Update a task
curl -X PUT "$BASE_URL/tasks/<taskId>" \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'

# Delete a task
curl -X DELETE "$BASE_URL/tasks/<taskId>"
```

## API reference

| Method | Path             | Body                                          | Response          |
|--------|------------------|------------------------------------------------|--------------------|
| POST   | /tasks           | `{ "title": string, "description"?: string }` | 201 + task object  |
| GET    | /tasks           | –                                              | 200 + `{items, count}` |
| GET    | /tasks/{taskId}  | –                                              | 200 + task object, 404 if missing |
| PUT    | /tasks/{taskId}  | any of `title`, `description`, `status`       | 200 + updated task, 404 if missing |
| DELETE | /tasks/{taskId}  | –                                              | 200 + confirmation, 404 if missing |

Valid `status` values: `pending`, `in-progress`, `done`.

## Design notes worth mentioning in a writeup

- **Pay-per-request DynamoDB billing** — no capacity planning, scales to zero cost when idle.
- **Least-privilege IAM** — each Lambda gets only the DynamoDB permissions it needs (`DynamoDBCrudPolicy` / `DynamoDBReadPolicy`), scoped to the one table.
- **CORS** is enabled at the API Gateway level so a frontend (e.g. hosted on S3/CloudFront) can call it directly from a browser.
- **X-Ray tracing** (`Tracing: Active`) is enabled for request tracing across API Gateway → Lambda → DynamoDB.
- **Cold starts**: functions are small and dependency-light (only the DynamoDB SDK) to keep cold start time low; for production you could add Provisioned Concurrency.
- **Optimistic existence checks**: `UpdateTask`/`DeleteTask` use DynamoDB `ConditionExpression: attribute_exists(taskId)` to return a proper 404 instead of silently succeeding.

## Possible extensions

- Add Amazon Cognito for authenticated users, scope tasks per user (`userId` as part of the key)
- Add a GitHub Actions workflow to run `sam build && sam deploy` on push to `main`
- Add a `GSI` on `status` to query tasks by status instead of scanning
- Front it with a simple static site on S3 + CloudFront

## Cleanup

To avoid ongoing AWS charges (should be near $0 at low usage, but still):

```bash
sam delete
```
