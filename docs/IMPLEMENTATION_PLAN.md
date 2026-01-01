# Implementation Plan: Serverless URL Shortener

## Expert Role

**AWS Cloud Engineer / Serverless Backend Developer**

This role is optimal because the project requires expertise in:
- AWS serverless services (Lambda, API Gateway, DynamoDB)
- RESTful API design patterns
- Python backend development
- Infrastructure as code concepts
- Cost optimization for AWS Free Tier

---

## System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SERVERLESS URL SHORTENER                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌──────────┐         ┌─────────────────┐         ┌──────────────────┐   │
│    │          │  HTTPS  │                 │ Invoke  │                  │   │
│    │  Client  │────────>│  API Gateway    │────────>│     Lambda       │   │
│    │          │         │  (REST API)     │         │    (Python)      │   │
│    │  - curl  │<────────│                 │<────────│                  │   │
│    │  - web   │   JSON  │  POST /shorten  │  JSON   │  - make_code()   │   │
│    │  - app   │   301   │  GET /{code}    │  301    │  - put_mapping() │   │
│    └──────────┘         └─────────────────┘         │  - get_mapping() │   │
│                                                     └────────┬─────────┘   │
│                                                              │             │
│                                                     DynamoDB │             │
│                                                        CRUD  │             │
│                                                              ▼             │
│                                             ┌──────────────────────────┐   │
│                                             │       DynamoDB           │   │
│                                             │    (UrlShortener)        │   │
│                                             │                          │   │
│                                             │  PK: shortCode           │   │
│                                             │  ─────────────────────   │   │
│                                             │  longUrl: string         │   │
│                                             │  clicks: number          │   │
│                                             │  createdAt: timestamp    │   │
│                                             │  lastAccessed: timestamp │   │
│                                             └──────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        POST /shorten (Create Short URL)                    │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   Client                API Gateway              Lambda              DDB   │
│     │                       │                      │                  │    │
│     │ POST /shorten         │                      │                  │    │
│     │ {"long_url": "..."}   │                      │                  │    │
│     │──────────────────────>│                      │                  │    │
│     │                       │                      │                  │    │
│     │                       │  Invoke (proxy)      │                  │    │
│     │                       │─────────────────────>│                  │    │
│     │                       │                      │                  │    │
│     │                       │                      │  Generate code   │    │
│     │                       │                      │  "abc123"        │    │
│     │                       │                      │                  │    │
│     │                       │                      │  PutItem         │    │
│     │                       │                      │  (conditional)   │    │
│     │                       │                      │─────────────────>│    │
│     │                       │                      │                  │    │
│     │                       │                      │<─────────────────│    │
│     │                       │                      │  Success         │    │
│     │                       │<─────────────────────│                  │    │
│     │                       │  {"short_code":...}  │                  │    │
│     │<──────────────────────│                      │                  │    │
│     │  200 OK               │                      │                  │    │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────┐
│                        GET /{code} (Redirect)                              │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   Client                API Gateway              Lambda              DDB   │
│     │                       │                      │                  │    │
│     │ GET /abc123           │                      │                  │    │
│     │──────────────────────>│                      │                  │    │
│     │                       │                      │                  │    │
│     │                       │  Invoke (proxy)      │                  │    │
│     │                       │─────────────────────>│                  │    │
│     │                       │                      │                  │    │
│     │                       │                      │  GetItem         │    │
│     │                       │                      │─────────────────>│    │
│     │                       │                      │                  │    │
│     │                       │                      │<─────────────────│    │
│     │                       │                      │  {longUrl:...}   │    │
│     │                       │                      │                  │    │
│     │                       │                      │  UpdateItem      │    │
│     │                       │                      │  (clicks++)      │    │
│     │                       │                      │─────────────────>│    │
│     │                       │<─────────────────────│                  │    │
│     │                       │  301 + Location      │                  │    │
│     │<──────────────────────│                      │                  │    │
│     │  301 Redirect         │                      │                  │    │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Technology Selection

| Component | Choice | Rationale | Tradeoffs | Fallback |
|-----------|--------|-----------|-----------|----------|
| **Compute** | AWS Lambda (Python 3.9) | Free tier: 1M requests/month, Python is beginner-friendly | Cold starts (~100-500ms), 15min timeout | N/A (core requirement) |
| **API** | API Gateway REST | Free tier: 1M calls/month, native Lambda integration | More complex than HTTP API, but better documentation | HTTP API (cheaper but less features) |
| **Database** | DynamoDB | Free tier: 25GB + 25 RCU/WCU, serverless, single-digit ms latency | NoSQL requires thinking about access patterns upfront | N/A (core requirement) |
| **IAM** | IAM Role with least privilege | Security best practice, no credentials in code | Requires understanding IAM policies | IAM User (less secure) |
| **Testing** | pytest + moto | Free, well-documented, moto mocks AWS services | Moto may not cover all AWS features | localstack (heavier) |
| **Deployment** | AWS Console (manual) | Easiest for learning, visual feedback | Not repeatable, error-prone | AWS CLI / CloudFormation |

### Key Design Decisions

1. **Short Code Generation**: Using `random.choices()` with alphanumeric characters (62 chars). 6-character codes = 62^6 = 56 billion possibilities.

2. **Collision Handling**: DynamoDB conditional writes (`attribute_not_exists`) ensure uniqueness without locks.

3. **URL Validation**: Basic regex validation for `https://` URLs to prevent invalid data.

4. **Click Tracking**: Atomic increment on redirect using DynamoDB `UpdateExpression`.

---

## Phased Implementation Plan

### Phase 1: DynamoDB Setup

**Objective**: Create the DynamoDB table with proper schema

**Deliverables**:
- DynamoDB table `UrlShortener` in chosen region
- Partition key: `shortCode` (String)
- On-demand capacity mode (pay-per-request, free tier friendly)

**Tasks**:
- [ ] Log into AWS Console
- [ ] Navigate to DynamoDB service
- [ ] Create table with name `UrlShortener`
- [ ] Set partition key to `shortCode` (String)
- [ ] Select On-demand capacity mode
- [ ] Verify table status is ACTIVE

**Verification**:
```bash
aws dynamodb describe-table --table-name UrlShortener --query "Table.TableStatus"
# Expected: "ACTIVE"
```

**Definition of Done**:
- Table exists and status is ACTIVE
- Partition key is `shortCode` of type String
- Screenshot saved to portfolio folder

**Estimated Time**: 15-20 minutes

---

### Phase 2: Lambda Function Development

**Objective**: Create and test the URL shortener Lambda function locally

**Deliverables**:
- `src/lambda_function.py` with handler
- Local tests passing with mocked DynamoDB

**Technical Implementation**:

📄 **File:** `src/lambda_function.py`

```python
import json
import os
import string
import random
import re
import time
import boto3
from botocore.exceptions import ClientError

# Initialize DynamoDB
dynamodb = boto3.resource('dynamodb')
TABLE_NAME = os.environ.get('TABLE_NAME', 'UrlShortener')
table = dynamodb.Table(TABLE_NAME)

# Configuration
SAFE = string.ascii_letters + string.digits
CODE_LEN = 6
URL_RE = re.compile(r'^https?://', re.I)
MAX_URL_LEN = 2048  # Basic sanity limit


def _make_code(length=CODE_LEN):
    """Generate a random short code."""
    return ''.join(random.choices(SAFE, k=length))


def _put_unique_mapping(long_url, retries=5):
    """
    Create unique shortCode via conditional write; retry on collision.
    """
    code = _make_code()
    for _ in range(retries):
        try:
            table.put_item(
                Item={
                    'shortCode': code,
                    'longUrl': long_url,
                    'clicks': 0,
                    'createdAt': int(time.time()),
                    'lastAccessed': 0
                },
                ConditionExpression='attribute_not_exists(shortCode)'
            )
            return code
        except ClientError as e:
            if e.response['Error']['Code'] == 'ConditionalCheckFailedException':
                code = _make_code()  # Collision, try new code
            else:
                raise
    raise Exception('Failed to generate unique code after retries')


def _get_mapping(code):
    """Retrieve URL mapping and increment click count."""
    response = table.get_item(Key={'shortCode': code})
    item = response.get('Item')

    if item:
        # Increment click count
        table.update_item(
            Key={'shortCode': code},
            UpdateExpression='SET clicks = clicks + :inc, lastAccessed = :now',
            ExpressionAttributeValues={
                ':inc': 1,
                ':now': int(time.time())
            }
        )
    return item


def lambda_handler(event, context):
    """Main Lambda handler for API Gateway proxy integration."""
    http_method = event.get('httpMethod', '')
    path = event.get('path', '')

    # POST /shorten - Create short URL
    if http_method == 'POST' and path == '/shorten':
        try:
            body = json.loads(event.get('body', '{}'))
            long_url = body.get('long_url', '')

            # Validate URL
            if not long_url:
                return {
                    'statusCode': 400,
                    'headers': {'Content-Type': 'application/json'},
                    'body': json.dumps({'error': 'long_url is required'})
                }

            if not URL_RE.match(long_url):
                return {
                    'statusCode': 400,
                    'headers': {'Content-Type': 'application/json'},
                    'body': json.dumps({'error': 'Invalid URL format. Must start with http:// or https://'})
                }

            if len(long_url) > MAX_URL_LEN:
                return {
                    'statusCode': 400,
                    'headers': {'Content-Type': 'application/json'},
                    'body': json.dumps({'error': f'URL exceeds maximum length of {MAX_URL_LEN}'})
                }

            # Create short URL
            short_code = _put_unique_mapping(long_url)

            # Get the API Gateway base URL from the event
            headers = event.get('headers', {})
            host = headers.get('Host', 'your-api-url')
            stage = event.get('requestContext', {}).get('stage', 'prod')

            return {
                'statusCode': 200,
                'headers': {'Content-Type': 'application/json'},
                'body': json.dumps({
                    'short_code': short_code,
                    'short_url': f'https://{host}/{stage}/{short_code}',
                    'long_url': long_url
                })
            }

        except json.JSONDecodeError:
            return {
                'statusCode': 400,
                'headers': {'Content-Type': 'application/json'},
                'body': json.dumps({'error': 'Invalid JSON in request body'})
            }
        except Exception as e:
            return {
                'statusCode': 500,
                'headers': {'Content-Type': 'application/json'},
                'body': json.dumps({'error': str(e)})
            }

    # GET /{code} - Redirect
    elif http_method == 'GET' and path.startswith('/'):
        code = path.lstrip('/')

        if not code or code == 'shorten':
            return {
                'statusCode': 400,
                'headers': {'Content-Type': 'application/json'},
                'body': json.dumps({'error': 'Short code required'})
            }

        item = _get_mapping(code)

        if not item:
            return {
                'statusCode': 404,
                'headers': {'Content-Type': 'application/json'},
                'body': json.dumps({'error': 'Short URL not found'})
            }

        return {
            'statusCode': 301,
            'headers': {
                'Location': item['longUrl'],
                'Cache-Control': 'no-cache'
            },
            'body': ''
        }

    # Unsupported method/path
    return {
        'statusCode': 405,
        'headers': {'Content-Type': 'application/json'},
        'body': json.dumps({'error': 'Method not allowed'})
    }
```

**Tasks**:
- [ ] Create `src/` directory
- [ ] Create `lambda_function.py` with above code
- [ ] Create `tests/` directory
- [ ] Create `test_shortener.py` with unit tests
- [ ] Run tests locally with moto

**Verification**:
```bash
cd serverless-url-shortener
python -m pytest tests/ -v
# All tests should pass
```

**Definition of Done**:
- Lambda function handles POST /shorten and GET /{code}
- Input validation for URL format
- Unit tests pass with mocked DynamoDB
- No hardcoded credentials

**Estimated Time**: 45-60 minutes

---

### Phase 3: Lambda Deployment

**Objective**: Deploy Lambda function to AWS

**Deliverables**:
- Lambda function deployed in AWS
- IAM role with DynamoDB permissions
- Environment variable TABLE_NAME configured

**Tasks**:
- [ ] Create IAM role for Lambda execution
- [ ] Attach DynamoDB policy to role
- [ ] Create Lambda function via console
- [ ] Set Python 3.9 runtime
- [ ] Upload code (zip or inline)
- [ ] Configure environment variable TABLE_NAME=UrlShortener
- [ ] Test function with test event

**IAM Policy for Lambda**:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "dynamodb:GetItem",
                "dynamodb:PutItem",
                "dynamodb:UpdateItem"
            ],
            "Resource": "arn:aws:dynamodb:REGION:ACCOUNT_ID:table/UrlShortener"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "*"
        }
    ]
}
```

**Test Event (POST /shorten)**:
```json
{
    "httpMethod": "POST",
    "path": "/shorten",
    "headers": {"Host": "test.execute-api.us-east-1.amazonaws.com"},
    "requestContext": {"stage": "prod"},
    "body": "{\"long_url\": \"https://www.example.com/test\"}"
}
```

**Verification**:
- Execute test event in Lambda console
- Check CloudWatch logs for execution
- Verify DynamoDB item created

**Definition of Done**:
- Lambda function executes without errors
- DynamoDB item created on test
- CloudWatch logs showing execution

**Estimated Time**: 30-45 minutes

---

### Phase 4: API Gateway Setup

**Objective**: Create REST API with Lambda integration

**Deliverables**:
- REST API with two resources
- Lambda proxy integration
- Deployed to `prod` stage

**Tasks**:
- [ ] Navigate to API Gateway console
- [ ] Create new REST API named `url-shortener-api`
- [ ] Create resource `/shorten`
- [ ] Create POST method with Lambda proxy integration
- [ ] Create resource `/{code}` (path parameter)
- [ ] Create GET method with Lambda proxy integration
- [ ] Enable CORS (optional, for browser access)
- [ ] Deploy API to `prod` stage
- [ ] Note the Invoke URL

**Verification**:
```bash
# Test POST /shorten
curl -X POST https://YOUR_API_ID.execute-api.REGION.amazonaws.com/prod/shorten \
  -H "Content-Type: application/json" \
  -d '{"long_url": "https://www.google.com"}'

# Test GET /{code}
curl -I https://YOUR_API_ID.execute-api.REGION.amazonaws.com/prod/ABC123
```

**Definition of Done**:
- API responds to POST /shorten with short code
- API redirects on GET /{code}
- Screenshots of API Gateway configuration saved

**Estimated Time**: 30-45 minutes

---

### Phase 5: End-to-End Testing and Portfolio

**Objective**: Validate full flow and create portfolio artifacts

**Deliverables**:
- Working demo (curl or Postman)
- Screenshots of all components
- Demo GIF of shorten and redirect flow

**Tasks**:
- [ ] Test POST /shorten with various URLs
- [ ] Test GET /{code} redirect in browser
- [ ] Test error cases (invalid URL, not found)
- [ ] Screenshot DynamoDB table items
- [ ] Screenshot API Gateway methods
- [ ] Create demo GIF showing flow
- [ ] Update README with actual API URL

**Test Cases**:
| Test | Input | Expected |
|------|-------|----------|
| Valid URL | `https://google.com` | 200 + short_code |
| Missing URL | `{}` | 400 error |
| Invalid URL | `not-a-url` | 400 error |
| Valid redirect | GET /{valid_code} | 301 redirect |
| Invalid code | GET /nonexistent | 404 error |

**Definition of Done**:
- All test cases pass
- Portfolio folder contains all artifacts
- README updated with working examples

**Estimated Time**: 30-45 minutes

---

## Risk Assessment

| Risk | Likelihood | Impact | Early Warning | Mitigation |
|------|------------|--------|---------------|------------|
| **IAM Permission Errors** | 🟡 Medium | 🔴 High | Lambda execution fails with AccessDenied | Double-check policy ARNs, use Policy Simulator |
| **DynamoDB Capacity Issues** | 🟢 Low | 🟡 Medium | Throttling errors in logs | Use On-demand mode (free tier handles this) |
| **Lambda Cold Starts** | 🟢 Low | 🟢 Low | First request slow (~500ms) | Acceptable for learning project |
| **API Gateway CORS Issues** | 🟡 Medium | 🟡 Medium | Browser requests fail | Enable CORS in API Gateway |
| **URL Validation Bypass** | 🟡 Medium | 🟢 Low | Malformed URLs stored | Strengthen regex, add URL normalization |
| **Code Collision** | 🟢 Very Low | 🟢 Low | Retry exhaustion | 5 retries with 62^6 space is sufficient |
| **Exceeding Free Tier** | 🟢 Low | 🟡 Medium | AWS billing alerts | Budget alert configured, monitor usage |

---

## Testing Strategy

### Test Levels

| Level | Scope | Tools | Coverage Target |
|-------|-------|-------|-----------------|
| Unit | Individual functions | pytest + moto | 80%+ |
| Integration | Lambda + DynamoDB | AWS Console test events | Key paths |
| System | Full API flow | curl/Postman | All endpoints |
| Validation | Portfolio requirements | Manual review | All artifacts |

### First Three Tests to Write

📄 **File:** `tests/test_shortener.py`

```python
import pytest
import json
import os
import sys
from unittest.mock import patch, MagicMock
from moto import mock_aws
import boto3

# Add src to path
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'src'))


@mock_aws
def test_shorten_valid_url():
    """Test creating a short URL with valid input."""
    # Setup mock DynamoDB
    dynamodb = boto3.resource('dynamodb', region_name='us-east-1')
    dynamodb.create_table(
        TableName='UrlShortener',
        KeySchema=[{'AttributeName': 'shortCode', 'KeyType': 'HASH'}],
        AttributeDefinitions=[{'AttributeName': 'shortCode', 'AttributeType': 'S'}],
        BillingMode='PAY_PER_REQUEST'
    )

    # Import after moto setup
    from lambda_function import lambda_handler

    event = {
        'httpMethod': 'POST',
        'path': '/shorten',
        'headers': {'Host': 'test.execute-api.us-east-1.amazonaws.com'},
        'requestContext': {'stage': 'prod'},
        'body': json.dumps({'long_url': 'https://www.example.com'})
    }

    response = lambda_handler(event, None)

    assert response['statusCode'] == 200
    body = json.loads(response['body'])
    assert 'short_code' in body
    assert len(body['short_code']) == 6


@mock_aws
def test_shorten_missing_url():
    """Test error handling when URL is missing."""
    dynamodb = boto3.resource('dynamodb', region_name='us-east-1')
    dynamodb.create_table(
        TableName='UrlShortener',
        KeySchema=[{'AttributeName': 'shortCode', 'KeyType': 'HASH'}],
        AttributeDefinitions=[{'AttributeName': 'shortCode', 'AttributeType': 'S'}],
        BillingMode='PAY_PER_REQUEST'
    )

    from lambda_function import lambda_handler

    event = {
        'httpMethod': 'POST',
        'path': '/shorten',
        'headers': {},
        'requestContext': {},
        'body': json.dumps({})
    }

    response = lambda_handler(event, None)

    assert response['statusCode'] == 400
    body = json.loads(response['body'])
    assert 'error' in body


@mock_aws
def test_redirect_existing_code():
    """Test redirect for existing short code."""
    dynamodb = boto3.resource('dynamodb', region_name='us-east-1')
    table = dynamodb.create_table(
        TableName='UrlShortener',
        KeySchema=[{'AttributeName': 'shortCode', 'KeyType': 'HASH'}],
        AttributeDefinitions=[{'AttributeName': 'shortCode', 'AttributeType': 'S'}],
        BillingMode='PAY_PER_REQUEST'
    )

    # Insert test item
    table.put_item(Item={
        'shortCode': 'test12',
        'longUrl': 'https://www.example.com',
        'clicks': 0,
        'createdAt': 1234567890,
        'lastAccessed': 0
    })

    from lambda_function import lambda_handler

    event = {
        'httpMethod': 'GET',
        'path': '/test12',
        'headers': {},
        'requestContext': {}
    }

    response = lambda_handler(event, None)

    assert response['statusCode'] == 301
    assert response['headers']['Location'] == 'https://www.example.com'
```

### Running Tests

```bash
# Install dependencies
pip install pytest moto boto3

# Run tests
python -m pytest tests/ -v

# Run with coverage
python -m pytest tests/ -v --cov=src --cov-report=term-missing
```

---

## Concepts Requiring Deeper Understanding

Before coding, ensure you understand these concepts:

1. **API Gateway Lambda Proxy Integration**: How event structure maps to HTTP request
2. **DynamoDB Conditional Writes**: `ConditionExpression` for uniqueness
3. **IAM Roles vs Policies**: Trust relationships and permission boundaries
4. **Lambda Execution Environment**: Cold starts, environment variables
5. **HTTP Status Codes**: 200 (success), 301 (redirect), 400 (client error), 404 (not found), 500 (server error)

---

## First Concrete Task

### Start Here

**File to Create**: `src/lambda_function.py`

**First Function to Write**:
```python
def _make_code(length=6):
    """Generate a random short code."""
    import string
    import random
    SAFE = string.ascii_letters + string.digits
    return ''.join(random.choices(SAFE, k=length))
```

**Verification**:
```python
# Quick test in Python REPL
code = _make_code()
print(code)  # Should print 6 alphanumeric characters
assert len(code) == 6
assert code.isalnum()
```

**First Commit Message**:
```
feat: Add short code generation function

- Implement _make_code() with alphanumeric characters
- Use random.choices() for uniform distribution
- Default length of 6 characters (56B combinations)
```

---

## Summary Checklist

- [ ] Phase 1: DynamoDB table created
- [ ] Phase 2: Lambda function developed and tested locally
- [ ] Phase 3: Lambda deployed with IAM role
- [ ] Phase 4: API Gateway configured and deployed
- [ ] Phase 5: End-to-end testing complete
- [ ] Portfolio: All artifacts collected

**Total Estimated Time**: 2.5-3.5 hours

---

## Quick Reference

| Resource | Link |
|----------|------|
| AWS Lambda Console | https://console.aws.amazon.com/lambda |
| DynamoDB Console | https://console.aws.amazon.com/dynamodb |
| API Gateway Console | https://console.aws.amazon.com/apigateway |
| AWS Free Tier | https://aws.amazon.com/free |
| Boto3 Documentation | https://boto3.amazonaws.com/v1/documentation/api/latest/index.html |
