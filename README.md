# Slippy V.1

A prototype workflow for receiving bank transfer slip images through LINE OA. It uses n8n to coordinate webhook verification, OCR/LLM processing, and Google Sheets storage to help classify and record information extracted from slips.

> **Important scope:** Slippy reads and classifies information from images only. It does not check with a bank or confirm that funds have actually reached an account. OCR/LLM output is not proof of payment.

## 1. Project Overview

Slippy V.1 is a workflow automation project designed to receive images sent through LINE OA, validate the incoming image event, send the image to Typhoon OCR, and use an LLM to structure the extracted information as JSON. It then records the result in Google Sheets and sends a status message through LINE.

This project demonstrates how n8n can connect multiple services and process text and image data in sequence. The workflow published in this repository is **inactive**, and its complete end-to-end behavior has not been confirmed in a runtime environment.

## 2. Problem Statement

Manually reviewing slips and copying their details into a spreadsheet involves repetitive steps: opening an image, reading the amount, time, and sender name, recording the information, and replying to the sender. Unclear images or images that are not slips can also lead to incorrect records.

Slippy brings image intake, extraction and structuring, duplicate event checks, and result logging into one workflow. The model is instructed to return `null` when information cannot be read and to route non-slip classifications away from the save path. However, the current workflow does not include a manual review queue for unclear data.

## 3. Key Features

- Receives LINE webhooks as POST requests with the raw request body
- Validates `X-Line-Signature` using HMAC-SHA256 and a constant-time comparison before accepting an event
- Filters image events, downloads image content from LINE, and assigns filenames based on the detected JPEG/PNG MIME type
- Sends images to Typhoon OCR, then sends the OCR text to an LLM to classify and structure transfer details as JSON
- Instructs the LLM to return `null` for missing or unclear information and not to invent values
- Supports processing image batches with `image_set_id`, `image_index`, and `image_total`
- Checks `message_id` against the `Transactions` tab before recording an entry
- Appends entries to `Transactions` through the Google Sheets REST API and records `SAVED`/`INVALID` results in `ProcessingLog`
- Uses JavaScript `Map` and `Set` to aggregate image batch state and calculate saved/unsuccessful counts
- Sends image acknowledgements, non-slip notifications, and save summaries through LINE according to the workflow paths

## 4. Tech Stack

| Technology | Purpose |
|---|---|
| LINE Messaging API | Receives events, downloads images, and sends reply or push messages |
| n8n | Coordinates webhook handling, HTTP requests, conditions, loops, Code nodes, and Google Sheets connections |
| Docker Compose | Runs n8n as a service with a persistent volume for n8n data |
| Node.js / JavaScript | Validates HMAC signatures, transforms events, parses JSON, and tracks image groups with `Map`/`Set` |
| Typhoon OCR API | Converts images to OCR text |
| Typhoon Chat Completions API | Classifies OCR text and extracts transfer fields according to the prompt |
| Google Sheets API v4 | Appends rows to `Transactions` through the REST API |
| Google Sheets OAuth 2.0 | Authenticates the Google Sheets connection configured in n8n |

## 5. System Architecture

```mermaid
flowchart LR
    U[LINE OA user] -->|Sends image| L[LINE Messaging API]
    L -->|Webhook: raw body + signature| N[n8n on Docker]
    N -->|Validate HMAC-SHA256| V{Valid signature?}
    V -->|Invalid| R[Reject request]
    V -->|Valid| E[Parse events and image groups]
    E -->|Download image| L
    E --> O[Typhoon OCR]
    O --> T[Typhoon LLM: Structured JSON]
    T --> D{Is it a slip?}
    D -->|Yes| G[Check message_id and save]
    G --> S[(Google Sheets: Transactions)]
    G --> P[(Google Sheets: ProcessingLog)]
    D -->|No| P
    G -->|Summarize image batch status| N
    N -->|Status message| L
    L --> U
```

## 6. Workflow

1. LINE sends a POST event to the `/line-events` webhook, with `rawBody` enabled in the workflow.
2. A Code node calculates HMAC-SHA256 from the raw body using `LINE_CHANNEL_SECRET` and compares it with `X-Line-Signature`. A mismatch is rejected; a match is acknowledged before event processing continues.
3. The workflow extracts event data such as `messageId`, `replyToken`, `userId`, and image batch information. If there are no image events, it sends a welcome message.
4. When images are present, the system sends an acknowledgement with the image count and processes each image in a loop. It checks `message_id` in `Transactions` before downloading, skipping entries already found.
5. The system downloads each image from LINE, sends the binary data to Typhoon OCR, and then sends the OCR text to Typhoon Chat Completions with a prompt to classify the slip and extract fields.
6. A Code node uses `JSON.parse` to parse the response and adds the timestamp, message ID, and image batch metadata. Responses with `is_slip` set to true are appended to `Transactions` through the Google Sheets REST API. Non-slip cases are recorded as `INVALID` in `ProcessingLog`, and a message asks the sender to submit another image.
7. Successful saves are logged as `SAVED`. After processing an image batch, the workflow reads the log entries for its `image_set_id`, uses `Map`/`Set` to aggregate the number of processed and saved images, and sends a summary message.

The current workflow relies on prompt-specified JSON fields and `JSON.parse`; it does not include a JSON Schema validator or a separate confidence validation rule.

## 7. Project Structure

```text
.
├── docker-compose.yml       # n8n service, environment, and persistent volume
├── .env.example             # Example configuration variables (placeholders)
├── .gitignore               # Excludes environment files, n8n data, logs, and other files
└── Flow/
    └── slippy-v1.json       # Published workflow (inactive)
```

The local `.env` file stores actual values and must not be published to the repository.

## 8. Installation & Setup

### Prerequisites

- Docker and Docker Compose
- A LINE OA configured for the Messaging API and webhooks
- API keys for Typhoon OCR/LLM
- A Google Spreadsheet with tabs and column headers as described in [Google Sheets Configuration](#10-google-sheets-configuration)
- Google Sheets OAuth 2.0 credentials created and assigned to the nodes in n8n

### Steps

1. Clone the repository and create a configuration file from the example:

   ```bash
   cp .env.example .env
   ```

2. Replace the placeholders in `.env` with values for your environment. Generate a random `N8N_ENCRYPTION_KEY` and keep this file local.
3. Start n8n:

   ```bash
   docker compose up -d
   ```

4. Open `http://localhost:5678`, create an owner account, and import `Flow/slippy-v1.json`.
5. Assign Google Sheets OAuth 2.0 credentials to the Google Sheets nodes and the HTTP Request node that calls the Google Sheets API. Then verify the Spreadsheet ID and tab names.
6. Check the environment values, connections, and test data before activating the workflow; the workflow in this repository is inactive.
7. To receive LINE webhooks over the internet, configure an HTTPS reverse proxy to n8n and set `WEBHOOK_URL`, `N8N_HOST`, and `N8N_PROTOCOL` to match the external URL. Do not expose the n8n UI directly to the public internet.

These steps are a starting guide, not evidence that the system has passed runtime testing or is production-ready.

## 9. Environment Variables

The values below are based on `.env.example` and `docker-compose.yml`. Do not put actual values in the README or commit the `.env` file.

| Variable | Purpose |
|---|---|
| `N8N_VERSION` | Specifies the n8n image version |
| `N8N_ENCRYPTION_KEY` | Encrypts credential data stored by n8n |
| `N8N_HOST` | Hostname that n8n uses to identify itself |
| `N8N_PORT` | n8n port; Compose binds it to `127.0.0.1` using the configured value |
| `N8N_PROTOCOL` | Protocol used by n8n, such as `http` locally or `https` behind a proxy |
| `WEBHOOK_URL` | Base URL n8n uses to generate webhook URLs |
| `GENERIC_TIMEZONE` | Timezone for n8n workflows |
| `TZ` | Container timezone |
| `N8N_CONCURRENCY_PRODUCTION_LIMIT` | Limits the number of concurrent production executions |
| `LINE_CHANNEL_SECRET` | Validates LINE webhook signatures |
| `LINE_CHANNEL_ACCESS_TOKEN` | Calls the LINE API to download images and send messages |
| `TYPHOON_API_KEY` | Authenticates with the Typhoon OCR and Chat Completions APIs |
| `GOOGLE_SHEETS_SPREADSHEET_ID` | Identifies the target spreadsheet referenced by the workflow through `$env` |

Compose sets `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` and `NODE_FUNCTION_ALLOW_BUILTIN=crypto` so Code nodes can read environment variables and use Node.js `crypto`. Access to n8n and permission to edit workflows should be restricted.

## 10. Google Sheets Configuration

Create tabs named `Transactions` and `ProcessingLog`, matching the capitalization and names referenced by the workflow. Set their column headers in the following order.

### `Transactions`

| Order | Column |
|---:|---|
| 1 | `received_at` |
| 2 | `line_user_id` |
| 3 | `message_id` |
| 4 | `amount` |
| 5 | `currency` |
| 6 | `transfer_datetime` |
| 7 | `sender` |
| 8 | `receiver` |
| 9 | `bank` |
| 10 | `reference_id` |
| 11 | `confidence` |
| 12 | `status` |
| 13 | `review_note` |
| 14 | `image_ref` |
| 15 | `is_slip` |
| 16 | `image_set_id` |
| 17 | `image_index` |
| 18 | `image_total` |

The workflow uses `message_id` as a lookup key before appending, helping it skip events already recorded. Rows are appended through Google Sheets REST API v4 using the `googleSheetsOAuth2Api` OAuth credential type. Credential instances are not embedded in the published file and must be configured again in n8n.

### `ProcessingLog`

| Order | Column |
|---:|---|
| 1 | `logged_at` |
| 2 | `message_id` |
| 3 | `stage` |
| 4 | `result` |
| 5 | `details` |
| 6 | `line_user_id` |
| 7 | `image_set_id` |
| 8 | `image_index` |
| 9 | `image_total` |

The current workflow uses this log to summarize image batch status and records `SAVED` or `INVALID` results. The published file does not contain a node for a `ReviewQueue` tab.

## 11. Security & Data Privacy

- Validates the signature from the raw request body using HMAC-SHA256 and compares signatures with `timingSafeEqual` before processing events.
- Stores API keys, LINE tokens, the channel secret, and Spreadsheet ID in the environment; configure Google OAuth credentials separately in n8n and do not publish `.env`.
- Uses `N8N_ENCRYPTION_KEY` and a persistent Docker volume for n8n data. `.gitignore` excludes `.env`, n8n data, logs, and the specified source files.
- Compose binds the n8n port to loopback (`127.0.0.1`) by default. Use an HTTPS reverse proxy for external webhooks, and do not expose the n8n UI directly to the public internet.
- Google Sheets stores `line_user_id`, `message_id`, and information extracted from slips. Restrict spreadsheet access and define data retention/deletion periods before real use.
- Do not use OCR/LLM output to confirm payment without verification from another system or source of evidence.

The current workflow does not show controls for image/data retention periods, automated deletion, or a retention policy.

## 12. Technical Challenges & Solutions

| Challenge | Approach | Rationale and scope |
|---|---|---|
| Verify that a webhook came from LINE | Calculate HMAC-SHA256 from the raw body and compare it with `X-Line-Signature` using a constant-time comparison | Helps prevent acceptance of payloads not signed with the channel secret; the raw body must preserve the exact bytes sent by LINE |
| Extract data from images with varying layouts | Separate OCR from classification/data extraction by passing OCR text to an LLM for JSON output | Keeps text recognition and interpretation as distinct steps and instructs the model to return `null` when information is unclear; real images in a range of formats still need testing |
| Prevent duplicate events | Look up `message_id` in `Transactions` before downloading and saving | Reuses LINE's message identifier; lookup followed by append is not an atomic transaction when executions run concurrently |
| Track images submitted as a batch | Group by `image_set_id` and use `Map`/`Set` to track processed/saved indexes | Supports deduplicated counting and a batch summary message; results depend on event metadata and available logs |
| Reduce coupling to a specific spreadsheet | Read the Spreadsheet ID from `$env.GOOGLE_SHEETS_SPREADSHEET_ID` and reference tab names | Allows configuration values to differ by environment; the OAuth credential must still be configured in n8n |
| Connect services with different authentication methods | Use environment variables for LINE/Typhoon and OAuth 2.0 credentials for Google Sheets | Separates secrets from the workflow export and lets n8n manage OAuth; the repository does not include credentials for testing |

## 13. Current Limitations

- The workflow is inactive and there is no evidence of end-to-end runtime testing.
- Parsing uses `JSON.parse`, but there is no schema validation or comprehensive handling for malformed response formats.
- The prompt requests `is_slip`, amount, currency, date/time, sender/receiver, bank, and reference ID, but the workflow has no confidence threshold or manual review path; the `confidence`, `status`, `review_note`, and `image_ref` columns are left empty when values are unavailable.
- The published workflow has no `ReviewQueue` tab or node.
- The duplicate check is a lookup before append and does not prevent race conditions between concurrent executions.
- Reading image batches from `ProcessingLog` and summarizing their status still needs testing with duplicate events, missing images, and varied outcomes.
- Although the workflow calls the LINE reply/push and Google Sheets APIs, credentials still need to be configured and tested with real accounts in a controlled environment.
- The system reads and classifies images; it does not check actual balances with a bank or confirm that funds have reached an account.
- The workflow has no retention or deletion controls for images and personal data.

## 14. Future Improvements

- Add JSON Schema validation, timeouts/retries, and paths for API/parse errors.
- Add confidence/required-field rules and a `ReviewQueue` for incomplete or unclear data.
- Make duplicate protection atomic or use a datastore that supports unique keys and concurrency.
- Add tests for valid/invalid signatures, malformed JSON, duplicate events, multiple images, and API failures.
- Apply a retention policy for storing/deleting images and reduce personal data in logs.
- Add monitoring, alerting, backups, and deployment documentation for an HTTPS reverse proxy.
- Evaluate transfer verification from a trusted source if needed and authorized, without treating OCR output as evidence.

## 15. Demo & Screenshots

Space for adding demo materials later. Use mock data or redact personal information before publishing.

### n8n Workflow

<!-- Add a workflow image, e.g.: ![Slippy V.1 workflow](docs/images/workflow-overview.png) -->

### Example Image Submission and Response

<!-- Add screenshots after removing LINE user IDs, QR codes, reference IDs, and real transaction data. -->

### Demo Video

<!-- Add a demo video link after recording and reviewing the information shown in the video. -->
