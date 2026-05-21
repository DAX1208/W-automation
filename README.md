# WhatsApp Automation Bot with n8n

This repository contains an n8n workflow that receives WhatsApp messages, uses an AI model to generate replies, and sends the response back over WhatsApp.

## What this workflow does

- Receives incoming WhatsApp text messages.
- Sends the message text to an AI agent.
- Uses session memory so the bot keeps recent chat context per user.
- Sends the AI-generated reply back over WhatsApp.

## What you need to run this bot

1. n8n installed and running.
2. A WhatsApp API provider or WhatsApp OAuth credential configured in n8n.
3. A Groq API credential configured in n8n.
4. Access to the workflow JSON file: `W-automation.json`.
5. A public webhook URL or n8n cloud access if WhatsApp messages must reach your local n8n instance.

### What is required and why

- `n8n`: this is the automation platform that runs the workflow.
- `WhatsApp credentials`: WhatsApp messages arrive through the `WhatsApp Trigger` node, so this is required.
- `Groq credentials`: the workflow uses the `Groq Chat Model` node to generate replies.
- `W-automation.json`: the workflow definition itself.
- Public webhook access: required if your n8n instance is running locally and WhatsApp must call it.

> If you already have n8n Cloud or an externally-hosted n8n instance, you do not need ngrok or a tunnel.

## Install n8n

### Option 1: Install with npm

1. Install Node.js 20+ from https://nodejs.org
2. Run:
   ```powershell
   npm install n8n -g
   n8n start
   ```

### Option 2: Run with Docker

1. Install Docker Desktop.
2. Run:
   ```powershell
   docker run -it --rm -p 5678:5678 -v %USERPROFILE%\.n8n:/home/node/.n8n n8nio/n8n
   ```

### Option 3: Use n8n Cloud or n8n Desktop

- n8n Cloud is the easiest if you want public access without setting up hosting.
- n8n Desktop is available for Windows and works locally.

## Configure WhatsApp credentials in n8n

1. Open n8n and go to `Credentials`.
2. Create a new WhatsApp credential using your provider details.
3. If using a local instance, make sure the WhatsApp provider can reach your webhook URL.
4. For the `WhatsApp Trigger` node, set `updates` to `messages`.

### Common providers

- WhatsApp Business API providers
- 360dialog
- Twilio WhatsApp
- Meta/WhatsApp Cloud API

## Configure Groq credentials in n8n

1. Open `Credentials` in n8n.
2. Add your Groq API key.
3. Save it with a name you can select in the `Groq Chat Model` node.

> If you do not want to use Groq, you can replace the `Groq Chat Model` node with another supported LLM node, but this workflow file is built for Groq.

## Import the workflow

1. Open n8n.
2. Go to `Workflows`.
3. Click `Import from file`.
4. Select `W-automation.json`.
5. Save the workflow.

## Configure the workflow nodes

### WhatsApp Trigger

- `updates`: `messages`
- This node receives incoming WhatsApp messages.

### AI Agent

- `promptType`: `define`
- `text`:
  ```
  ={{ $('WhatsApp Trigger').item.json.messages[0].text.body }}
  ```
- `options.systemMessage`:
  ```
  You are a helpful WhatsApp AI assistant.
  Reply in a short, friendly, and clear manner.
  Keep answers concise and suitable for WhatsApp chat.
  ```

### Simple Memory

- `sessionIdType`: `customKey`
- `sessionKey`:
  ```
  ={{ $('WhatsApp Trigger').item.json.contacts[0].wa_id }}
  ```
- `contextWindowLength`: `15`

### Groq Chat Model

- Select your Groq API credential.
- `model`: `llama-3.3-70b-versatile` (or another supported chat model).

### Send message

- `phoneNumberId`:
  ```
  ={{ $('WhatsApp Trigger').item.json.metadata.phone_number_id }}
  ```
- `recipientPhoneNumber`:
  ```
  ={{ $('WhatsApp Trigger').item.json.contacts[0].wa_id }}
  ```
- `textBody`:
  ```
  ={{ $('AI Agent').item.json.output }}
  ```

## Workflow connections

- `WhatsApp Trigger` → `AI Agent`
- `Simple Memory` → `AI Agent` (memory input)
- `Groq Chat Model` → `AI Agent` (language model input)
- `AI Agent` → `Send message`

## Deploying and testing

1. Activate the workflow in n8n.
2. Make sure WhatsApp webhooks are configured and reachable.
3. Send a WhatsApp message to the connected WhatsApp number.
4. The bot should reply automatically.

## Notes for other users

- `n8n` is required because it runs the workflow.
- `WhatsApp credentials` are required to receive and send messages.
- `Groq credentials` are required to generate AI responses.
- A public webhook URL is required only if WhatsApp must reach a local n8n instance.

## Optional improvements

- Add error handling with `IF` or `Webhook Response` nodes.
- Support attachments by checking message type before sending.
- Customize the system prompt for more specific responses.
