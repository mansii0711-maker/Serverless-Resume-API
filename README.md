# Serverless Resume REST API on AWS

A student-friendly serverless REST API that exposes resume data as JSON using Amazon API Gateway, AWS Lambda (Python 3.12), and Amazon DynamoDB. The project includes AWS SAM and CloudFormation templates, API-key protection, a usage plan, a local preview dashboard, and unit tests.

> **Before publishing:** Update the placeholders in `src/resume.json`. Do not publish fake contact details, work history, grades, certifications, or project links. The starter profile contains a student-oriented structure and sample project descriptions that must be reviewed for accuracy.

## Features

- REST endpoints for the full resume, personal details, experience, education, skills, certifications, projects, and health.
- Python Lambda handler using API Gateway proxy integration.
- DynamoDB single-table design with string partition key `PK` and sort key `SK`.
- JSON-file fallback when DynamoDB has no matching data or cannot be reached.
- API Gateway API key authentication and a usage plan with configurable throttling and daily quota.
- AWS SAM (`template.yaml`) and standard CloudFormation (`cloudformation.yaml`) templates.
- Local interactive dashboard and JSON API for development.
- Unit tests using Python's built-in `unittest`.

## Architecture

```text
Client
  |
  v
Amazon API Gateway REST API
  |-- API key validation
  |-- Usage plan / throttling
  |
  v
AWS Lambda (Python 3.12)
  |-- reads resume sections
  |-- queries DynamoDB
  |-- falls back to src/resume.json
  |
  v
Amazon DynamoDB (PK + SK)
```

CloudFormation/SAM provisions the AWS resources. The local dashboard is only a development preview; it is not itself an AWS deployment.

## Repository structure

```text
serverless-resume-api/
├── src/
│   ├── app.py
│   ├── dynamodb_service.py
│   ├── response_utils.py
│   ├── resume.json
│   └── ui.html
├── scripts/
│   ├── deploy.ps1
│   ├── deploy.sh
│   ├── create_table.ps1
│   ├── create_table.sh
│   ├── seed_dynamodb.py
│   ├── seed_dynamodb_items.json
│   ├── seed_table.ps1
│   └── seed_table.sh
├── tests/
│   ├── test_handler.py
│   └── events/
├── template.yaml
├── cloudformation.yaml
├── openapi.yaml
├── local_server.py
├── requirements.txt
├── PERSONALIZATION_GUIDE.md
├── README.md
└── .gitignore
```

## API endpoints

The deployed API uses the stage URL provided by CloudFormation.

| Method | Path | API key | Description |
|---|---|---:|---|
| GET | `/` or `/resume` | Required | Complete resume |
| GET | `/personal` | Required | Contact details and summary |
| GET | `/experience` | Required | Work experience |
| GET | `/education` | Required | Education |
| GET | `/skills` | Required | Skills |
| GET | `/certifications` | Required | Certifications |
| GET | `/projects` | Required | Projects |
| GET | `/health` | No | Basic service health check |

All successful API responses are JSON. Protected routes require the `x-api-key` request header when accessed through API Gateway. The local preview server does not simulate API Gateway API-key enforcement.

## 1. Personalize the resume data

Edit `src/resume.json` before running or deploying:

1. The name, email, phone number, and location have been filled with the project owner's supplied details.
2. Add a real LinkedIn, GitHub, or portfolio URL in `src/resume.json` if you want it displayed; these optional links are intentionally left blank until confirmed.
4. Keep `experience` empty if you do not have formal work experience. You can add internships or volunteering only if they are genuine.
5. Check every skill and project description. Remove anything you cannot explain or did not work on.
6. Add only certifications you have actually earned.

See [PERSONALIZATION_GUIDE.md](PERSONALIZATION_GUIDE.md) for the fields to edit.

## 2. Run locally on Windows

Requirements: Python 3.10 or newer. No AWS account is needed for the local preview.

1. Open this project folder in VS Code.
2. Open Terminal → New Terminal.
3. Run:

```powershell
python --version
python local_server.py
```

4. Open `http://127.0.0.1:8000` in your browser.
5. Use the dashboard tabs to view the resume sections.
6. To view raw JSON directly, open:
   - `http://127.0.0.1:8000/resume`
   - `http://127.0.0.1:8000/personal`
   - `http://127.0.0.1:8000/experience`
   - `http://127.0.0.1:8000/education`
   - `http://127.0.0.1:8000/skills`
   - `http://127.0.0.1:8000/health`

Stop the local server with `Ctrl+C` in the terminal.

## 3. Run unit tests

The handler tests use Python's standard library:

```powershell
python -m unittest discover -s tests -p "test_*.py" -v
```

The tests use the bundled JSON fallback. They do not create AWS resources or prove that a cloud deployment works.

## 4. Deploy to AWS using SAM

### Prerequisites

- An AWS account.
- AWS CLI installed and configured with credentials for an IAM user/role that is permitted to create the required resources.
- AWS SAM CLI installed.
- Python 3.12 runtime support in the target AWS region.

**Cost and security:** AWS resources can incur charges. Review the AWS Pricing pages and the CloudFormation change set before deployment. Do not commit AWS access keys, API key values, `.env` files, or other secrets to GitHub. Use a dedicated least-privilege AWS identity. An API key is a usage-control mechanism, not user identity authentication or a substitute for authorization.

### Configure AWS CLI

```powershell
aws configure
aws sts get-caller-identity
```

Do not paste credentials into source files or send them in chat.

### Build and deploy

From the project root:

```powershell
sam build
sam deploy --guided
```

Suggested first-deployment values:

- Stack name: `serverless-resume-api`
- AWS Region: choose a region close to you
- Stage name: `prod`
- Allow SAM to create IAM roles: `Y`
- Save configuration: `Y`

Review the change set carefully before approving it. After deployment, open CloudFormation → Stacks → your stack → Outputs. Copy the API URL and API Key ID. Retrieve the API key value securely from API Gateway; never add it to GitHub.

The included `scripts/deploy.ps1` is an optional convenience script. Review it before running it. The interactive `sam deploy --guided` process is recommended for a first deployment.

### Seed DynamoDB

The Lambda function can read from the bundled `src/resume.json` when the table has not yet been populated. To store the same sections in DynamoDB, install the optional script dependency and run:

```powershell
python -m pip install -r requirements.txt
python scripts/seed_dynamodb.py --table YOUR_TABLE_NAME --region YOUR_AWS_REGION
```

Use the exact table name shown in the CloudFormation stack outputs. The seed script writes section records and a full-resume record.

## 5. Test the deployed API

Set the values in your PowerShell terminal (do not put the real key in a committed file):

```powershell
$API_URL = "https://YOUR_API_ID.execute-api.YOUR_REGION.amazonaws.com/prod/"
$API_KEY = "PASTE_YOUR_API_KEY_IN_THIS_TERMINAL_ONLY"
```

Example:

```powershell
Invoke-RestMethod -Uri "${API_URL}personal" -Headers @{ "x-api-key" = $API_KEY }
Invoke-RestMethod -Uri "${API_URL}experience" -Headers @{ "x-api-key" = $API_KEY }
Invoke-RestMethod -Uri "${API_URL}education" -Headers @{ "x-api-key" = $API_KEY }
Invoke-RestMethod -Uri "${API_URL}skills" -Headers @{ "x-api-key" = $API_KEY }
Invoke-RestMethod -Uri "${API_URL}resume" -Headers @{ "x-api-key" = $API_KEY }
Invoke-RestMethod -Uri "${API_URL}health"
```

Check that a protected endpoint returns `403` when called without the API key. API Gateway may return `429` when the configured usage-plan rate or quota is exceeded; throttling is best-effort and should be tested with care.

## 6. DynamoDB data model

The table uses:

- Partition key: `PK` (String)
- Sort key: `SK` (String)
- Billing mode: `PAY_PER_REQUEST`

Each section is stored with `PK=SECTION#<section>` and `SK=DATA`. The complete resume is stored with `PK=RESUME` and `SK=FULL`.

## 7. Clean up AWS resources

When you have finished testing, delete the CloudFormation stack to avoid ongoing resource charges:

```powershell
sam delete --stack-name serverless-resume-api
```

Confirm the stack name and region before deleting. Check the CloudFormation console to verify that the stack and resources have been removed.

## Evaluation criteria mapping

| Assignment requirement | Project implementation |
|---|---|
| REST API endpoints | API Gateway routes for resume sections |
| Lambda backend | `src/app.py` and supporting modules |
| JSON resume data | `src/resume.json` |
| DynamoDB table | `PK` / `SK` single-table design |
| API key authentication | API Gateway API key requirement |
| Usage plan and throttling | Configurable rate, burst, and daily quota |
| Infrastructure as Code | `template.yaml` (SAM) and `cloudformation.yaml` |
| Testing | `tests/test_handler.py` and deployed endpoint checks |

## Attribution and licence note

This project folder was adapted from the public GitHub repository `https://github.com/shriya0215/Resume-API`. The downloaded source did not include a licence file in the supplied archive. Retain attribution and check with the original author or obtain permission before redistributing or submitting a modified copy as your own work. Document your own changes and testing honestly.
