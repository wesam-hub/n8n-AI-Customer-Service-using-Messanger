# AI Customer Service — Facebook Messenger & n8n

An AI-powered customer service automation for a training academy. It answers course inquiries in Egyptian Arabic, collects registration details, requests confirmation, and saves confirmed registrations to Google Sheets.

## Features

- Facebook Messenger integration through GET and POST webhooks.
- Meta webhook verification and HMAC signature validation using the Crypto node.
- Early HTTP acknowledgement and filtering of text messages and message echoes.
- AI Agent powered by Google Gemini.
- Session-specific conversation context using Simple Memory (20 interactions).
- Google Sheets registration tool for name, phone, and email.
- Automated Messenger replies through the Graph API.

## Workflow architecture

```mermaid
flowchart TD
    W[Webhook] -->|GET| T[Verify token]
    T -->|Valid| C[Return challenge]
    T -->|Invalid| F[403 Forbidden]
    W -->|POST| H[Crypto HMAC]
    H --> V[Verify signature]
    V -->|Invalid| X[403 Invalid Signature]
    V -->|Valid| A[200 EVENT_RECEIVED]
    A --> M[Filter Messages]
    M -->|Text, not echo| E[Edit Fields]
    E --> AI[AI Agent]
    G[Google Gemini] -.-> AI
    S[Simple Memory] -.-> AI
    GS[Google Sheets Append Row] -.-> AI
    AI --> R[HTTP Request: Messenger reply]
```

## Getting started

1. Import `workflow.json` into a compatible n8n instance. Keep it unpublished until configuration and testing are complete.
2. Create a Meta developer app with Messenger integration and connect your Facebook Page. Obtain the App Secret and Page Access Token.
3. Replace `REPLACE_WITH_YOUR_VERIFY_TOKEN` in the verification IF node with your own secret token. Use that same value in Meta's webhook configuration. Do not commit it to GitHub.
4. Configure the Crypto credential with the Meta App Secret and verify HMAC-SHA256, hexadecimal output, and raw binary input (`data`).
5. Configure the HTTP Request node with a Header Auth credential: `Authorization: Bearer YOUR_PAGE_ACCESS_TOKEN`. Replace `YOUR_PAGE_ID` and confirm the supported Graph API version.
6. Connect Google Gemini credentials and select a model available to your account.
7. Create a Google spreadsheet with the headers `name`, `phone`, `email`. Connect your Google Sheets OAuth2 credential and select your spreadsheet and tab in the Append Row node. Verify the column mappings.
8. Publish the configured workflow and use its production webhook URL as the Meta callback URL. Verify the callback and subscribe the page to the `messages` event.
9. Test with an authorized Meta test account. Public customer access requires the relevant Meta permissions and approvals.

## Project status and limitations

This is a training/portfolio prototype, not a production-ready customer service system. The original workflow was tested with Messenger and Google Sheets; this sanitized export has not been executed after redaction. All credentials and private identifiers must be configured again.

- Simple Memory provides limited conversation context and is not durable storage.
- Duplicate registration prevention is prompt-based, not guaranteed by database constraints.
- The workflow currently processes the first messaging event in a webhook payload.
- Production use should add robust validation, idempotency, error handling, privacy controls, and persistent memory as needed.

## Technologies

n8n · Google Gemini · Meta Messenger Platform · Graph API · Webhooks · HMAC · Google Sheets · OAuth2

## Demo

Add a workflow screenshot and a demonstration video using fictional customer data here.
