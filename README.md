# T6 Enterprise Claude plugins

Claude Code plugin marketplace for [T6 Enterprise](plugins/t6-enterprise/README.md).

| Plugin | What it does |
|---|---|
| [`t6-enterprise`](plugins/t6-enterprise/) | Connects Claude through the shared T6 Enterprise MCP service and uses the selected tenant's exposed tools with your permissions. Includes a screen design skill. |

## Install

Inside Claude Code:

```
/plugin install t6-enterprise --marketplace t6-enterprise/claude-plugins
```

or from a terminal:

```sh
claude plugin install t6-enterprise --marketplace t6-enterprise/claude-plugins
```

The plugin uses the shared MCP address. Choose your company on the T6 Enterprise page when you authenticate; no tenant URL is needed during installation.

## Sign in

Run `/mcp`, choose `plugin:t6-enterprise:t6` and **Authenticate**. The [plugin README](plugins/t6-enterprise/README.md) covers the requirements and how data is handled.

## Switch tenants

Clear the current authorization, sign in again, and select the other company.

```sh
claude mcp logout plugin:t6-enterprise:t6
claude mcp login plugin:t6-enterprise:t6
```

## Connect outside the plugin

If your Claude app uses custom connectors, add `https://tai-mcp.tech6cloud.com/mcp` for a tenant available through the shared service. For an on-premises or private tenant outside the shared service, use the tenant MCP URL from your administrator. In Claude Code, run these commands from a network that can reach the tenant.

```sh
claude mcp add --transport http t6-direct https://tenant.example.com/mcp
claude mcp login t6-direct
```

## Update from version 1.0.1

Update the plugin and restart Claude Code to load the shared server URL. Authenticate again and choose your company. If your previous `tenant_url` is outside the shared service, use the direct connection above.

Licensed under the [MIT License](LICENSE).
