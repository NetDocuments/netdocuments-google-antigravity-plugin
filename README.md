# NetDocuments for Google Antigravity

This plugin connects Google Antigravity to NetDocuments through the NetDocuments MCP server. Once connected, the Antigravity agent can work with the documents, folders and workspaces your NetDocuments account can already reach.

The plugin holds configuration only: the address of the NetDocuments MCP server and a setup prompt for your region. It contains no application code, hooks or credentials.

## Requirements

- A NetDocuments account.
- Google Antigravity (App, IDE or CLI).

## Install

Install it from the Legal shelf in the Antigravity Marketplace. Install only the plugin published by NetDocuments there; NetDocuments does not publish this plugin anywhere else.

## Setup: choose your region

NetDocuments runs separate service regions. When you install the plugin, Antigravity asks for your **NetDocuments region**. Enter the code that matches the address you use to sign in to NetDocuments:

| You sign in at | Enter |
|---|---|
| `vault.netvoyage.com` | `us` |
| `eu.netdocuments.com` | `uk` |
| `de.netdocuments.com` | `de` |
| `au.netdocuments.com` | `au` |
| `ca.netdocuments.com` | `ca` |

Enter the code in lowercase, exactly as shown. UK customers enter `uk`, not `eu`. If you are unsure of your region, ask your NetDocuments administrator.

You can change the region later in the plugin's settings in Antigravity.

## Sign-in and permissions

- The first time Antigravity connects, it opens your browser so you can sign in to NetDocuments. Sign-in uses OAuth with PKCE. You never give your NetDocuments password to Antigravity or to this plugin.
- The agent acts as you. It can reach only the content your own NetDocuments account can reach, under the same access controls, ethical walls and permissions.
- No client secret or API key is needed, and none is stored in this repository.
- To disconnect, disable or uninstall the plugin in Antigravity.

## Your data

When you use this plugin, you direct Antigravity to retrieve NetDocuments content on your behalf, and that content is then processed by Google Antigravity. How Google processes that content is governed by your organization's agreement with Google. Check with your firm's IT or risk team before you use the plugin with client content.

## Troubleshooting

- **Sign-in fails or you see the wrong sign-in page:** check the region code against the table above, then update it in the plugin's settings.
- **The plugin shows as off after install:** it stays off until you enter your region.
- **A document you expect is missing:** the agent sees only what your NetDocuments account can open. Check your access in NetDocuments. In advanced configurations, a Data Loss Prevention rule may prevent AI agents from accessing some documents that are visible to human users.

For help, contact NetDocuments Support.

## License and Scope

The Apache License 2.0 applies solely to the files in this repository. It does not grant rights in NetDocuments' trademarks, trade names, or service marks, except as stated in Section 6 of the License. The hosted NetDocuments service, MCP server, APIs, and underlying platform remain proprietary and are governed by NetDocuments' service terms.
