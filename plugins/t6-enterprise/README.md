# T6 Enterprise for Claude

Connects Claude Code through the shared T6 Enterprise MCP service. After you sign in, Claude can use the tools your selected tenant exposes for Explorer, forms, data tables, workflows and scenarios. Each call runs with your T6 Enterprise permissions.

## Screen design skill

When you ask Claude for a screen on your tenant (a data-entry page, an approval list, a workspace for a role, a dashboard), the `t6-screen-design` skill loads on its own. The screen then uses the product components, follows the light, dark or custom theme of your tenant, and starts from a finished recipe. Ask for another look and you get that look.

The recipes, and the current text of the guide, come from your tenant through the `read_guide` tool. On a tenant version without that tool, Claude uses the text shipped with the plugin.

## Sign in

Open the list of MCP servers in Claude Code, choose the T6 Enterprise server and select **Authenticate**. Enter your company name or registered tenant address on the shared T6 Enterprise page. The service redirects only to the sign-in site of an enabled tenant. Sign in there and approve the consent request for Claude Code. You can review and revoke connected clients in T6 Enterprise under Profile, Options, External Access.

## Requirements

- The tenant administrator has turned on the **MCP Server** preview feature.
- Your user has the **Access MCP server** permission.
- The tenant is available through the shared T6 Enterprise MCP service.

## Switch tenants

The plugin connects to one tenant at a time. To change it, open the list of MCP servers, choose the T6 Enterprise server, clear its authentication, then authenticate again and select the other company.

## Tenants outside the shared service

An on-premises or private tenant that is not available through the shared service needs a direct connection instead of this plugin. Ask your administrator for the tenant address. The [setup guide](https://github.com/t6-enterprise/claude-plugins#readme) explains how to connect to it, and how to move from version 1.0.1.

## Data and privacy

Tech6 operates the shared MCP gateway and hosts the company selector. The gateway receives the company name or tenant address you enter and directs you to your tenant's site for sign-in and consent. The gateway handles every MCP request and response between Claude Code and your selected tenant, including tool inputs and results that may contain business data. Claude Code manages the sign-in session.

The relay streams responses back to Claude Code. Its routing logs can record the request path, resolved tenant, source and destination environments, HTTP status and forwarding errors. When tenant security auditing is enabled, the tenant's audit trail can record the user, client, tool name, duration, outcome and error details. For questions about operational logging and retention, contact [Tech6's data protection officer](mailto:dpo@tech6group.com).

- [Tech6 privacy policy](https://tech6group.com/en/home-en/privacy-policy/)
- [Support](https://tech6group.com/en/home-en/contact/)
