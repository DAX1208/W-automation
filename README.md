# WhatsApp Automation Bot with n8n

This repository contains an n8n workflow that receives WhatsApp messages, uses an AI model to generate replies, and sends the response back over WhatsApp.

## Overview

The workflow uses these n8n nodes:
- `WhatsApp Trigger` to receive incoming WhatsApp messages
- `AI Agent` to process the message with an LLM
- `Simple Memory` to store recent conversation context per user
- `Groq Chat Model` to generate replies
- `Send message` to send the AI response back on WhatsApp

## Prerequisites

1. n8n installed and running.
2. A WhatsApp Business API provider or WhatsApp OAuth credentials configured in n8n.
3. A Groq API credential configured in n8n.
4. Access to the workflow import/export JSON file: `W-automation.json`.

## Setup Steps

### 1. Import the workflow

1. Open n8n.
2. Go to `Workflows`.
3. Click `Import from file`.
4. Select `W-automation.json`.

### 2. Configure WhatsApp Trigger

1. Open the `WhatsApp Trigger` node.
2. Select or create the WhatsApp credential.
3. Set `updates` to `messages`.
4. The workflow reads the incoming text from `{{$json["messages"][0]["text"]["body"]}}`.

### 3. Configure the AI Agent

1. Open the `AI Agent` node.
2. Set `promptType` to `define`.
3. In the `text` field, use the incoming WhatsApp text:
   ```
   ={{ $('WhatsApp Trigger').item.json.messages[0].text.body }}
   ```
4. Add a short system message to guide the AI:
   ```
   You are a helpful WhatsApp AI assistant.
   Reply in a short, friendly, and clear manner.
   Keep answers concise and suitable for WhatsApp chat.
   ```

### 4. Configure Simple Memory

1. Open the `Simple Memory` node.
2. Use `customKey` for `sessionIdType`.
3. Set `sessionKey` to the sender WhatsApp ID:
   ```
   ={{ $('WhatsApp Trigger').item.json.contacts[0].wa_id }}
   ```
4. Set `contextWindowLength` to `15` to keep recent chat context.

### 5. Configure the Groq Chat Model

1. Open the `Groq Chat Model` node.
2. Select the Groq API credential.
3. Set the model to `llama-3.3-70b-versatile` or another supported chat model.

### 6. Configure the Send message node

1. Open the `Send message` node.
2. Select the WhatsApp credential.
3. Set `phoneNumberId` to the incoming phone number ID:
   ```
   ={{ $('WhatsApp Trigger').item.json.metadata.phone_number_id }}
   ```
4. Set `recipientPhoneNumber` to the sender number:
   ```
   ={{ $('WhatsApp Trigger').item.json.contacts[0].wa_id }}
   ```
5. Set `textBody` to the AI agent output:
   ```
   ={{ $('AI Agent').item.json.output }}
   ```

## Workflow Connections

The imported workflow connects the nodes like this:
- `WhatsApp Trigger` → `AI Agent`
- `Simple Memory` → `AI Agent` (memory input)
- `Groq Chat Model` → `AI Agent` (language model input)
- `AI Agent` → `Send message`

## Deploying and Testing

1. Activate the workflow in n8n.
2. Send a WhatsApp message to the configured WhatsApp number.
3. The bot should reply automatically with the AI-generated text.

## Customization Tips

- To support attachments or non-text content, add conditional logic before sending the message.
- To improve replies, adjust the system prompt in `AI Agent`.
- To log incoming and outgoing messages, add additional `Set` or `Function` nodes.

## Notes

- This workflow keeps session memory by WhatsApp sender ID, so replies can use recent conversation context.
- If you change credential names or node IDs, update the expressions accordingly.
- Keep your WhatsApp and Groq credentials secure.
