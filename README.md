# Awareness Code

The control panel for coding agents that keeps secrets out of the prompts.

On-device prompt checks are in development. Today, Awareness Code gives you an open-source desktop workspace to run coding agents, review their diffs, and ship changes.

## Run your agents

Run Claude Code, Codex, OpenCode, or another configured agent. Each agent uses the accounts, settings, and models configured on the machine where it runs. [Provider setup](./docs/user/install.md#providers)

- Keep several threads open and give parallel tasks their own Git worktrees. [Worktree settings](./docs/user/project-settings.md#worktree-settings)
- Run commands in the built-in terminal, inspect diffs, make commits, and open pull requests. [Terminal](./docs/user/terminal.md) · [Source control](./docs/user/source-control.md)
- Connect an OpenAI-compatible endpoint such as Ollama or LM Studio to name threads and draft commit messages. [Text generation](./docs/user/text-generation.md)

## How on-device prompt checks will work

A small model on your device reads the code and text around a suspicious value. That context helps it tell a public test fixture from a credential meant for production. Rules look for familiar formats, like API keys and SSH private keys, along with patterns you define. The planned flow lets you review or redact flagged text before the prompt goes to an AI provider.

We fine-tuned multilingual MiniLMv2 and evaluated two small Qwen models on synthetic coding prompts in multiple languages. We measured how often each model caught the whole secret and how often it flagged harmless text. [MiniLMv2](https://huggingface.co/nreimers/mMiniLMv2-L6-H384-distilled-from-XLMR-Large) · [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) · [Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B)

## Run from source

Install Vite+, then run the following commands. [Vite+ setup guide](https://viteplus.dev/guide/)

```sh
git clone https://github.com/local-intelligence-solutions/awareness-code.git
cd awareness-code
vp i
vp run dev:desktop
```

Build prerequisites and further commands are in the upstream [development guide](./docs/operations/00_development.md).

## Credits

Awareness Code is an independent, unofficial project based on T3 Code, released by T3 Tools Inc. under the MIT License. [T3 Code](https://github.com/pingdotgg/t3code) · [MIT License](./LICENSE) · [Upstream trademark policy](./TRADEMARK.md)

Sybil Solutions' Local Studio inspired our plans for built-in local model discovery and management. Its controller brings engines like vLLM, SGLang, and llama.cpp into one workspace. [Local Studio](https://github.com/sybil-solutions/local-studio)
