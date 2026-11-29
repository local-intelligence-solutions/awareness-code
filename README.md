# Awareness Code

We’re building an open-source coding workspace that lets you decide **what your coding agent can send.**

Awareness Code gives you one desktop interface for coding agents you already use, including Claude Code, Codex, and OpenCode. You can run agent sessions with your existing accounts, review changes, and work in separate Git worktrees.

The project is in development. On-device prompt scanning for possible API keys, private keys, and user-defined sensitive data is planned.

Awareness Code is an independent, unofficial project based on the [T3 Code source code](https://github.com/pingdotgg/t3code). T3 Tools Inc. develops the upstream project.

## Run the desktop app from source

Install [Vite+](https://viteplus.dev/guide/) and clone this repository.

```sh
git clone https://github.com/outsmartchad/awareness-code.git
cd awareness-code
vp i
vp run dev:desktop
```

The [upstream development runbook](./docs/operations/00_development.md) covers desktop build prerequisites. The [upstream provider guide](./docs/user/install.md#providers) explains how to install and sign in to supported coding agents.

## License

The source code is available under the [MIT License](./LICENSE). See the upstream [trademark policy](./TRADEMARK.md) for details about T3 Tools' branding.
