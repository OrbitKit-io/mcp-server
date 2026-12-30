# OrbitKit MCP server

[OrbitKit](https://orbitkit.io) generates and hosts the web pages and files the App Store and Google Play ask for: privacy policy, support page, data deletion page, terms of use, `apple-app-site-association`, `assetlinks.json` and `PrivacyInfo.xcprivacy`.

This [Model Context Protocol](https://modelcontextprotocol.io/) server lets Claude, ChatGPT, Codex, Gemini CLI, VS Code, Grok and any other MCP client manage them for you: edit pages and privacy answers, check what blocks publishing, and publish.

The server is hosted by OrbitKit. There's nothing to install or run, and this repository holds its documentation, not its source code.

| | |
|---|---|
| **Server URL** | `https://mcp.orbitkit.io/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 in the browser, or an OrbitKit API key |
| **MCP Registry** | [`io.orbitkit/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.orbitkit/mcp) |
| **Full documentation** | https://orbitkit.io/api/mcp-server/ |

## Configure

Add the server, then sign in to OrbitKit with Google or GitHub when the browser opens. OrbitKit creates the account if it's new. Signing in needs no API key and no card.

### GitHub Copilot in VS Code

Run *Chat: Open Customizations*, open *MCP Servers*, click *Add Server (+)* and choose *HTTP*. Or add the server yourself, in `.mcp.json` at the root of your workspace or in `~/.copilot/mcp-config.json` for every workspace:

```json
{
  "mcpServers": {
    "orbitkit": {
      "type": "http",
      "url": "https://mcp.orbitkit.io/mcp",
      "tools": ["*"]
    }
  }
}
```

Click *Authenticate* when VS Code offers it ([VS Code's guide](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)).

### Claude Code

```bash
claude mcp add --transport http orbitkit https://mcp.orbitkit.io/mcp
```

Run `/mcp` in a session and pick *orbitkit* to sign in.

### Codex

```bash
codex mcp add orbitkit --url https://mcp.orbitkit.io/mcp
codex mcp login orbitkit
```

### Gemini CLI

```bash
gemini mcp add --transport http orbitkit https://mcp.orbitkit.io/mcp
```

The browser opens on first use.

### Grok Build

```bash
grok mcp add --transport http orbitkit https://mcp.orbitkit.io/mcp
```

The browser opens on first use.

### Claude, ChatGPT and grok.com

Add `https://mcp.orbitkit.io/mcp` as a custom connector and sign in when asked. The [documentation](https://orbitkit.io/api/mcp-server/#setup-by-client) has the steps for each app.

### With an API key

For scripts and shared setups, create a key on your [Account page](https://orbitkit.io/account/) under *API Keys* (this needs a card on file, which isn't charged) and send it as a bearer token. Keep the key in an environment variable, not in the file:

```json
{
  "mcpServers": {
    "orbitkit": {
      "type": "http",
      "url": "https://mcp.orbitkit.io/mcp",
      "headers": { "Authorization": "Bearer ${ORBITKIT_API_KEY}" },
      "tools": ["*"]
    }
  }
}
```

## Use

Ask in your own words:

- "Create an app called Tide Clock for the App Store and Google Play."
- "What still blocks publishing Tide Clock?"
- "My app collects email addresses for sign-in and crash logs for diagnostics. Update the privacy answers."
- "Add support@example.com and an FAQ about syncing to the support page, then show me a preview."
- "Turn on Universal Links for team ABCDE12345 and com.example.tideclock."
- "Publish Tide Clock."

Creating and previewing are free. Publishing a site needs a [subscription](https://orbitkit.io/pricing/), which you start on the OrbitKit website; the tools can't start or change a plan.

## Tools

| Area | Tools |
|------|-------|
| Account | `whoami`, `get-status` |
| Apps | `list-apps`, `create-app`, `delete-app`, `get-overview`, `get-profile`, `update-profile` |
| Site and publishing | `get-site`, `update-site`, `get-custom-homepage-html`, `set-custom-homepage-html`, `get-app-ads-txt`, `set-app-ads-txt`, `preview-site`, `deploy`, `unpublish`, `list-deploys`, `get-deploy` |
| Privacy policy | `get-policy`, `update-policy`, `list-policy-versions`, `get-policy-version` |
| Support, deletion and terms pages | `get-support-page`, `update-support-page`, `get-deletion-page`, `update-deletion-page`, `get-terms`, `update-terms` |
| Apple | `get-aasa`, `update-aasa`, `get-banner`, `update-banner`, `upload-well-known-file`, `remove-well-known-file` |
| Android | `get-assetlinks`, `update-assetlinks`, `preview-assetlinks` |
| Privacy manifest | `get-privacy-manifest`, `update-privacy-manifest`, `update-required-reason-apis`, `download-privacy-manifest`, `get-privacy-manifest-reference` |
| Custom domains | `set-domain`, `remove-domain`, `check-domain-status` |
| Beta testing | `get-testflight`, `update-testflight` |
| Subscription | `cancel-subscription`, `list-invoices` |

Every tool tells the client whether it only reads and whether it can publish or delete something, so the client can ask you first.

## What it can and can't do

- **Can:** read and change your apps, sites, pages and files; publish a site and take it offline; list invoices; cancel your subscription at the end of the billing period.
- **Can't:** start or change a plan, manage payment methods, delete your account, or create or revoke API keys.

To disconnect an AI app, open *Connected Apps* on your [Account page](https://orbitkit.io/account/).

## Help

- Documentation: https://orbitkit.io/api/mcp-server/
- Email: help@orbitkit.io
- [Privacy policy](https://orbitkit.io/privacy/) and [terms](https://orbitkit.io/terms/)
