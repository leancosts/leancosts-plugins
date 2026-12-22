# leancosts

Two skills that let Claude Code act on [leancosts](https://leancosts.com), the cloud cost product: take one savings opportunity from the register to executed, and connect a cloud account to its first sync.

## Setup

1. Install the plugin.

```text
/plugin install leancosts --marketplace leancosts/leancosts-plugins
```

2. Sign in: run `/mcp`, pick leancosts, choose Authenticate and approve in the browser. The connection acts with your own leancosts permissions.

## What it connects to

The plugin adds one MCP server, `https://api.leancosts.com/api/mcp`, which you sign in to with OAuth. Every leancosts step a skill takes is a call to that server's tools.

## What the tools write or send

The leancosts tools write to your leancosts workspace, and some act outside it:

- **remediate** calls tools that record your decision on an opportunity (accept, defer, reject, resume, withdraw a won't-fix), create, submit and approve a change request, and record an execution. The skill asks you before it accepts an opportunity.
- **connect** calls tools that create a cloud connection (Azure, AWS or Oracle Cloud), update its setup, store an Oracle Cloud user and start a sync. For Oracle Cloud, `create_oci_connection` generates an API key pair: leancosts keeps the private key and shows you the public key to add to your Oracle Cloud user. For Azure, `start_azure_oauth` has leancosts create an app registration with reader role assignments in your Azure tenant once you sign in and consent. `request_admin_handoff` creates a link for your cloud admin and, when you give an address, leancosts e-mails it to them.

Once a cloud is connected, leancosts reads it on a schedule with the access you granted.

## What runs on your machine

Except for the Azure sign-in described above, you run the commands that change your cloud yourself, in your own terminal, with your own cloud credentials, so they reach your cloud provider (AWS, Azure, Google Cloud or Oracle Cloud).

- **remediate**: Claude gives you the approved change request's page in leancosts. You download its script there, review it, run its dry run (the `--dry-run` flag), which prints the commands without applying them, then the script itself. With the report-back token from the same page, the script reports its receipt to `api.leancosts.com`.
- **connect**: Claude runs one command to show which cloud identity you are signed in to (`aws sts get-caller-identity`, `az account show --query ...` or `gcloud config list account project`), then shows the grant commands leancosts returns for you to run.

Each skill handles one item per run.

## Docs

https://docs.leancosts.com/how-to/use-with-an-agent/

## License

MIT (see LICENSE).
