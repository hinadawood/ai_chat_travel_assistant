# AI Chat Travel Assistant

Command-line chat apps that use a model deployed in Microsoft Foundry (Azure OpenAI), including a travel assistant for TellTale Travel.

## Setup

Run all commands from this project folder.

### 1. Create and activate a virtual environment

```bash
python -m venv .venv
```

```bash
source .venv/bin/activate
```

### 2. Install the dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the environment

Create a `.env` file in this folder with these two settings:

```ini
AZURE_OPENAI_ENDPOINT=https://<your-resource-name>.openai.azure.com/openai/v1
MODEL_DEPLOYMENT=<your-model-deployment-name>
```

`.env` is listed in `.gitignore`, so it is not committed.

### 4. Sign in to Azure

The apps authenticate with `DefaultAzureCredential` instead of an API key. For local use, sign in with the Azure CLI, using an account that has access to your Foundry resource:

```bash
az login
```

## Running the apps

Each app clears the console, then prompts you for input. Type `quit` to exit.

### chat-app.py

A basic chat app that uses the **ChatCompletions API**, which takes a JSON collection of messages (a system message and your prompt). Each prompt is answered on its own, with no memory of earlier turns.

```bash
python chat-app.py
```

### chat-async.py

An asynchronous chat app that uses `AsyncOpenAI` and the **Responses API**. It awaits each response and tracks the previous response ID, so the model keeps context across turns.

```bash
python chat-async.py
```

### chat-with-tools-app.py

A travel assistant that uses the **Responses API** with tools:

- **File search:** creates a vector store named `travel-brochures`, uploads the PDFs in the `brochures` folder, and uses them to answer questions about TellTale Travel services.
- **Web search:** finds general destination information and current travel advice.

It streams the response as it is generated and keeps context across turns.

```bash
python chat-with-tools-app.py
```

Each run creates a new vector store and the app does not delete it, so remove unused ones in your Foundry project.

## Other files

| File | Description |
| --- | --- |
| `requirements.txt` | Python packages: `python-dotenv`, `aiohttp`, `azure-identity`, `openai` |
| `brochures/` | PDF travel brochures (Dubai, Las Vegas, London, New York, San Francisco) and TellTale Travel company information |
| `.env` | Your local endpoint and model deployment settings (not committed) |
| `.gitignore` | Keeps `.env` out of Git |
