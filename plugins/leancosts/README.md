# leancosts

Two skills that let Claude Code act on [leancosts](https://leancosts.com), the cloud cost product: take one savings opportunity from the register to executed, and connect a cloud account to its first sync. Apart from the Azure sign-in described below, every cloud change runs from your terminal, with your own cloud credentials, after you confirm it.

## Setup

1. Install the plugin.

```text
/plugin install leancosts --marketplace leancosts/leancosts-plugins
```

2. Sign in: run `/mcp`, pick leancosts, choose Authenticate and approve in the browser. There is no key to copy, and the connection acts with your own leancosts permissions.

## What it connects to

The plugin adds one MCP server, `https://api.leancosts.com/api/mcp`, which you sign in to with OAuth. Every leancosts step a skill takes is a call to that server's tools.

Claude never executes a command or script that the server returns: it saves it and shows it, and you run it yourself with your own cloud CLI, so it reaches your cloud provider (AWS, Azure, Google Cloud or Oracle Cloud) with your credentials. The remediation script then reports its receipt to `api.leancosts.com`. Apart from the handoff e-mail described below, the plugin sends nothing anywhere else.

## What the tools write or send

The leancosts server is not read-only. Its tools change records in your leancosts workspace, with your own leancosts permissions, and the skills ask before each step:

- **remediate**: records your decision on an opportunity (accept, defer, reject, resume, withdraw a won't-fix), creates, submits and approves a change request, mints a one-time receipt token, and records an execution.
- **connect**: for Azure, after you sign in and consent, creates an app registration with reader role assignments in your Azure tenant. It creates a cloud connection (Azure, AWS or Oracle Cloud), updates its setup and skipped steps, stores an Oracle Cloud user, and starts a sync. `request_admin_handoff` creates a single-use link and, when you give an address, e-mails it to your cloud admin.

Apart from that Azure sign-in, leancosts writes nothing to your cloud: every other cloud change is a command you run yourself.

## What runs on your machine

- **remediate**: accepts the opportunity, files and approves its change request, and saves the script leancosts rendered for it. You run `./<script> --dry-run` yourself, which changes nothing, then the script itself after you answer yes. The script posts a receipt to leancosts.
- **connect**: reads which cloud identity you are signed in to (`aws sts get-caller-identity`, `az account show`, `gcloud config list`), the only commands Claude runs itself, then shows the grant commands (reader roles) for you to run.

Each skill handles one item per run and stops on any refusal.

## Docs

https://docs.leancosts.com/how-to/use-with-an-agent/

## License

MIT (see LICENSE).
