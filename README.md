# Local AI Email Auto-Responder

This project implements a fully local, privacy-preserving AI email auto-responder using **n8n** for workflow automation and **Ollama** for running a local large language model (LLM). It reads incoming emails via IMAP, uses a local `llama3:8b` model to generate contextually relevant responses, and sends replies via SMTP, all while preserving the email thread.

## Architecture

- **n8n**: The core automation engine orchestrating the workflow.
- **Ollama**: A local service that handles LLM inference (`llama3:8b`).
- **Docker Compose**: Used to manage both services and their internal networking.

## Prerequisites

- Docker and Docker Compose installed.
- Valid IMAP and SMTP credentials for an email account you want to automate.

## Getting Started

1. **Configure Environment Variables**
   Rename `.env.example` to `.env` and fill in your email credentials:
   ```bash
   cp .env.example .env
   ```

2. **Start the Services**
   Use Docker Compose to build and run the services in the background:
   ```bash
   docker-compose up -d --build
   ```
   *Note: Ollama will automatically pull the `llama3:8b` model on startup. This may take a few minutes depending on your internet connection. You can check the health status using `docker-compose ps`.*

3. **Import Workflow into n8n**
   - Access the n8n UI at [http://localhost:5678](http://localhost:5678).
   - In the n8n UI, go to **Workflows** -> **Import from URL/File** (or simply copy and paste the contents of `workflow.json` onto the canvas).
   - Set up your IMAP and SMTP credentials within the n8n nodes using the variables defined in your `.env` file.
   - Activate the workflow to start processing incoming emails!

## Features

- **Privacy First**: Emails are processed entirely on your local machine; no data is sent to external API providers.
- **Thread Management**: The system automatically adds `In-Reply-To` and `References` headers using the original email's `Message-ID` so replies appear in the correct thread.
- **Loop Prevention**: Built-in conditional logic to prevent the AI from replying to its own messages.
