# ZecureCode

**AI coding + local models, in one desktop app.**

Think of ZecureCode as a mix of **Codex and LM Studio**: a coding agent that can work on your projects, combined with a workspace for downloading, running, and managing local AI models. Use models on your own computer, connect an API provider, and give your AI the tools it needs to get work done.

ZecureCode is an independent project inspired by both workflows.

**[Download for Windows](https://github.com/Master-Dream404/zecurecode-releases/releases/latest/download/ZecureCode-setup.exe)** · [Latest release & changelog](https://github.com/Master-Dream404/zecurecode-releases/releases/latest) · [Report an issue](https://github.com/Master-Dream404/zecurecode-releases/issues)

## What can it do?

### Run local models or connect an API

- Find and download GGUF models from Hugging Face, or import models you already have.
- Manage your model library, load models, and adjust model settings.
- Run a local model through an OpenAI-compatible API server for use by other applications.
- Connect API models through supported providers, vLLM, and OpenAI-compatible endpoints.
- Adjust thinking levels where the selected model and provider support them, and see generation speed in tokens per second.

Local inference uses your hardware. API models use your chosen provider, so you can also work without a local model loaded.

### Give your AI tools to do the work

Ask ZecureCode to investigate a project, build a feature, fix a bug, or explain unfamiliar code. With the relevant tools enabled, agents can:

- Read, create, and edit project files.
- Run shell commands, PowerShell scripts, builds, and tests.
- Inspect Git repositories, explore GitHub projects, and research information on the web.
- Delegate independent tasks to subagents while the main agent continues working.
- Show tool activity, output, file changes, and generated artifacts as they work.

The selected model's capabilities, your hardware, and any provider limits still affect what the agent can do.

### Connect plugins and add skills

The **Plugins** catalog provides MCP connections that let models work with external services and applications. Connect a plugin, check its connection, and choose **Use in chat** or use `/mcp` to make its enabled tools available for your request.

For example, connect **Autodesk Fusion** and chat in ZecureCode while the AI inspects or works on a design through Fusion's MCP tools. Fusion and its MCP server need to be running and configured on the computer.

The separate **Skills** tab lets you manage reusable instructions for specific workflows. Use `/skill` to request installation of a skill by name or URL, and `/removeskill` to remove an installed personal skill.

Some plugins require an account, API key, OAuth setup, subscription, or a separately running server. The connection's setup information explains its requirements.

### Work with your computer and investigate technical problems

- **Windows computer use:** interact with application windows through desktop tools. Press **Esc** to stop computer-control actions.
- **Cyber mode:** use `/cyber` for a dedicated security-research workflow covering source code, web/network behavior, and native binaries.
- **Debugging and reverse engineering:** inspect binaries and use the available native debugging and WinDbg tools on Windows.

Tool availability depends on your platform, installed dependencies, and the tools you enable.

### Keep the conversation useful

Organize work into chats and projects, attach files and images, queue messages while the AI is working, and edit queued messages before they are sent. Image understanding requires a model that supports vision.

Follow subagent activity, open generated files, answer clarification cards, and use chat-memory compaction to carry useful context into longer tasks. Under Settings, customize the AI's working instructions and Cyber harness while the application continues to manage tool schemas and permissions.

## You control access

Choose the tools and permission mode for your chat, including **Approval First**, **Full Access**, or disabled tools. Configure subagent limits and supported model settings to match the task.

Full Access allows enabled tools to run without ZecureCode's normal approval checkpoints. Operating-system permissions and provider requirements still apply.

## Get started

1. Download and run **[ZecureCode-setup.exe](https://github.com/Master-Dream404/zecurecode-releases/releases/latest/download/ZecureCode-setup.exe)**.
2. Choose your model setup: download/import a local model, or add an API connection with your own endpoint and credentials.
3. Open a chat, select a workspace when working on a project, and choose your tool and permission settings.
4. Describe what you want to build, investigate, or change.
5. Optionally connect plugins or install skills for your workflow.

**Current public downloads:** Windows x64. macOS and Linux packages are not published in this repository yet. Managed local inference on Windows requires a compatible Vulkan GPU and driver; API connections do not require a local GPU. Model downloads and API usage are separate from installing ZecureCode, and provider charges may apply.

## Automatic updates

Updater-enabled installations check for new signed releases in the background. Version **0.1.2 and later** checks every five minutes while the app remains open.

When a newer version is found, a small **download icon appears above Settings**. Click it to download, install, and restart ZecureCode. Running local AI tasks are stopped during the restart.

With automatic updates enabled, downloaded updates can also install at the next launch, before chats and agents start. Manage this under **Settings → Updates**. Installations older than 0.1.1 need an updater-enabled installer once. No GitHub account is required to download updates.

## Your data and this repository

Chat history, settings, and model files are stored locally. When you use an API model or a connected plugin, the information needed for that request is sent to the selected provider or service. Local inference runs on your computer; model downloads, web tools, and connected services still use the network. API credentials are stored through the operating system's credential storage.

This is the **public distribution repository**. It contains the Windows installer, its update signature, and the update manifest. **The application source code is private** and is not included in this repository or its source archives.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Master-Dream404/zecurecode-releases/issues) with your ZecureCode version, operating system, and steps to reproduce it. Remove API keys and private conversation content from any logs or screenshots you share.

Built by [Master-Dream404](https://github.com/Master-Dream404).
