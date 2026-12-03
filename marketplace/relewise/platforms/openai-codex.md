# ChatGPT & Codex

## Prepared listing

- Name: **Relewise**
- Description: **Work with your Relewise configuration, analytics and optimization using AI.**
- Category: **Productivity**
- Brand color: **#3764E4**
- Homepage: https://www.relewise.com/
- Support: https://docs.relewise.com/docs/support/

Use the detailed description, requirements, examples, and security text from the parent marketplace content.

## Installation and authentication copy

Open **Plugins** in the ChatGPT desktop app or visit the [plugin directory on the web](https://chatgpt.com/plugins). Search for **Relewise**, open its listing, and select **+** to install it.

Start a new chat and ask “Help me connect Relewise.” In the desktop app, you can do this in Chat, Work, or Codex. Follow the OAuth sign-in prompt to connect your My Relewise account.

For the bundled CLI or direct REST fallback, make a Personal Access Token available to `relewise-agent` as `RELEWISE_AGENT_GATEWAY_TOKEN` through a secure credential provider or persistent user/system environment variable. Never place the PAT in a prompt, command argument, repository file, or log.

The repository marketplace is self-contained and supports Windows x64, Linux x64/ARM64, and macOS x64/ARM64 without downloading executable code during use.

## Publication route

The repository-level `.agents/plugins/marketplace.json` on `main` points directly to the canonical Relewise plugin. Runtime-affecting source changes cannot merge until a maintainer-triggered workflow has committed all five synchronized NativeAOT runtimes and vendor manifests to the same pull request branch. `main` only verifies that committed payload. OpenAI's reviewed public directory remains a separate discovery route.
