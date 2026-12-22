# Weilliptic Copilot Plugin for Linux

GitHub Copilot plugin that audits AI-assisted code changes on Weilchain. Automatically records every file edit, prompt and commit as a receipt, giving tamper-proof provenance for AI-generated code. Works with the Copilot CLI and with Copilot in VS Code (including VS Code Remote). This is the Linux build, for Linux machines and **WSL on Windows**, on x86_64 and arm64; on macOS use [`copilot-receipts-plugin`](https://github.com/weilliptic-public/copilot-receipts-plugin), on Windows [`copilot-receipts-plugin-windows`](https://github.com/weilliptic-public/copilot-receipts-plugin-windows).

## Setup

### Prerequisites

- Linux on x86_64 or arm64 (any distribution: the hooks are static binaries), or WSL 2 on Windows
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli) 1.0.125 or later on that machine, signed in (`npm install -g @github/copilot`)
- `git`
- Your Weilliptic wallet, exported from the browser extension as `wallet.wc`

**Where the wallet goes:** the plugin looks for `wallet.wc` in your Downloads folder (`~/Downloads`, or the one your desktop names). **In WSL** it also finds it in your **Windows** Downloads folder, where the browser on Windows saves it. To keep the wallet somewhere else, link it into Downloads (`ln -s /path/to/wallet.wc ~/Downloads/wallet.wc`) or set `WEILLIPTIC_ACCOUNT_FILE` in `~/.bashrc` or `~/.profile`.

### Install

The plugin is listed in the Weilliptic Copilot marketplace ([`copilot-receipts-plugin`](https://github.com/weilliptic-public/copilot-receipts-plugin)), next to the macOS and Windows ones:

```bash
copilot plugin marketplace add weilliptic-public/copilot-receipts-plugin
copilot plugin install weilliptic-receipts-linux@weilliptic-copilot
```

**VS Code:** VS Code's Copilot agent uses the plugins Copilot CLI installed **on the machine where VS Code runs extensions**: with VS Code Remote (WSL, SSH) that is the remote side, so install there. Restart VS Code afterwards; **Ctrl+Shift+P** → *customizations* → **Plugins** lists it.

The first session in a repository installs the git hooks (`post-commit` and `reference-transaction`). The hooks keep their local ledger in `.weilliptic/` in the project; add `.weilliptic/` to the project's `.gitignore`.

### Update

```bash
copilot plugin marketplace update weilliptic-copilot
copilot plugin update weilliptic-receipts-linux@weilliptic-copilot
```

### Remove

```bash
copilot plugin uninstall weilliptic-receipts-linux@weilliptic-copilot
```

## What it does

| Hook | Trigger | Purpose |
|---|---|---|
| `copilot-pretooluse-hook` | Every Bash/Edit/Write/Create tool use (pre) | Checks token balance / audit quota before allowing the tool |
| `copilot-audit-hook` | Every Bash/Edit/Write/Create tool use (post) | Records each file edit as a blockchain receipt and debits tokens |
| `copilot-user-prompt-submit-hook` | Prompt submitted | Records the prompt for the turn's receipts |
| `copilot-stop-hook` | End of turn | Debits the turn's remaining LLM calls and links the prompt to its receipts |
| `copilot-session-start-hook` | Session start | Installs the git hooks in the project |
| `copilot-session-end-hook` | Session end | Session cleanup |
| `git-commit-hook` | Git post-commit | Persists the receipt ledger on commit |

The hooks are in `bin/x86_64/` and `bin/aarch64/`; each machine runs the ones for its processor. `bin/<arch>/SHA256SUMS.txt` lists their SHA-256. Hook logs: `/tmp/copilot-hooks.log`.

## View Receipts

[Codensics](https://codensics.weilliptic.ai) lets you load any GitHub repository and view the audit receipts for each commit: who changed what, when, and with which AI session.

## License

MIT
