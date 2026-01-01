# Serverless URL Shortener

A Bitly-style URL shortener service built on AWS using API Gateway, Lambda, and DynamoDB. This project creates short links via `POST /shorten` and redirects users via `GET /{code}`.

## Overview

This serverless application provides a cost-effective, scalable URL shortening service that runs entirely on AWS Free Tier. It demonstrates core serverless patterns including API Gateway integration, Lambda function development, and DynamoDB operations.

## Architecture

```
                                    +------------------+
                                    |    DynamoDB      |
                                    | (UrlShortener)   |
                                    +--------+---------+
                                             |
+----------+      +---------------+    +-----+------+
|  Client  | ---> | API Gateway   | -> |   Lambda   |
|          |      | (REST API)    |    |  (Python)  |
+----------+      +---------------+    +------------+
```

**Data Flow:**
1. Client sends `POST /shorten` with a long URL
2. API Gateway routes request to Lambda
3. Lambda generates a unique short code and stores mapping in DynamoDB
4. Client receives short code
5. Client accesses `GET /{code}`
6. Lambda retrieves original URL from DynamoDB and returns 301 redirect

## Features

- **URL Shortening**: Generate unique short codes for any URL
- **URL Redirection**: Fast redirects with click tracking
- **Collision-free codes**: Conditional writes ensure unique short codes
- **Serverless**: Zero server management, auto-scaling
- **Cost-effective**: Designed for AWS Free Tier

## Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| API Layer | AWS API Gateway | REST API with Lambda proxy integration |
| Compute | AWS Lambda | Python 3.9+ runtime |
| Database | AWS DynamoDB | NoSQL storage for URL mappings |
| Infrastructure | AWS IAM | Permissions and security |

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/shorten` | Create a short URL from a long URL |
| GET | `/{code}` | Redirect to the original URL |

### POST /shorten

**Request:**
```json
{
  "long_url": "https://example.com/very/long/url/path"
}
```

**Response:**
```json
{
  "short_code": "abc123",
  "short_url": "https://your-api-url/abc123"
}
```

### GET /{code}

**Response:** 301 Redirect to original URL

## Prerequisites

- AWS Account with IAM admin user (not root) with MFA enabled
- Default region configured (us-east-1 or us-west-2 recommended)
- Budget alert configured (e.g., $5/month)
- AWS CLI installed and configured (optional but recommended)
- Python 3.9+

## Project Structure

```
serverless-url-shortener/
├── README.md
├── docs/
│   └── IMPLEMENTATION_PLAN.md
├── src/
│   └── lambda_function.py
├── tests/
│   ├── test_shortener.py
│   └── test_integration.py
├── infrastructure/
│   └── cloudformation.yaml (optional)
└── scripts/
    └── deploy.sh
```

## Quick Start

1. Clone the repository
2. Follow the implementation plan in `docs/IMPLEMENTATION_PLAN.md`
3. Deploy to AWS using the console or CLI

## Cost Estimation

This project is designed to operate within AWS Free Tier limits:
- Lambda: 1M free requests/month
- DynamoDB: 25 GB storage, 25 RCU/WCU
- API Gateway: 1M API calls/month (first 12 months)

## Future Enhancements

- Custom domain via Route 53 + ACM
- S3 static frontend for web interface
- CloudWatch metrics and alerts
- URL analytics dashboard
- URL expiration feature

## License

MIT License

## Author

Sakeeb Rahman (rahman.sakeeb@gmail.com)
