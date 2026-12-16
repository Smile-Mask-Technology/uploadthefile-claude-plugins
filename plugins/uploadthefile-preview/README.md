# UploadTheFile Preview for Claude

Publish a website that Claude makes for you as a temporary preview link that anyone can open, with no account and no sign-in. Ask in plain language, for example "make me a landing page and give me a link to preview it", and Claude builds the site and puts it online for 20 minutes.

## What it does

The plugin connects Claude to one remote MCP server, `https://preview.uploadthefile.com/api/mcp`, run by Smile Mask Technology, the company behind [UploadTheFile](https://uploadthefile.com). The server needs no sign-in and gives Claude one tool:

| Tool | What it does |
| --- | --- |
| `publish_preview` | Publishes a website (its HTML, CSS, JavaScript and image files) as a new preview with a random address, and returns the link, when it expires and a private claim link. It never changes an earlier preview. |

Before publishing, Claude must ask you to confirm that you are 18 or older and accept the UploadTheFile [Terms of Service](https://uploadthefile.com/terms) and [Acceptable Use Policy](https://uploadthefile.com/acceptable-use). It must never accept them for you.

## Install

In Claude Code:

```bash
/plugin install uploadthefile-preview --marketplace Smile-Mask-Technology/uploadthefile-claude-plugins
```

## Why previews last 20 minutes

A preview is published by Claude's servers, not by your browser, so the bot check and per-browser upload limit that protect anonymous uploads on our website cannot apply. Previews are therefore short-lived: each stays online for 20 minutes, then goes offline and is removed. This is set out in section 5.3A of the Terms.

## Keeping a preview

Each preview comes with a private claim link. Open it and sign in to, or create, an UploadTheFile account before the 20 minutes run out, and the website moves into that account at the same address. From then on it follows your plan's normal rules. The link works once and only for its own preview, so do not share it. After a preview goes offline it can't be claimed.

## What is sent, and where

- To `preview.uploadthefile.com` only: the files of the website you ask Claude to publish and your confirmation of the terms. No cookie is set and no account is involved.
- The preview is hosted by UploadTheFile on Cloudflare and is public at its link while it is online.
- The plugin runs no local code, installs nothing, and has no hooks, skills or commands. It only declares the server above.
- How UploadTheFile handles your data: [Privacy Policy](https://uploadthefile.com/privacy), section 3.6.

## Want sites that stay online?

The separate **UploadTheFile** plugin publishes to your own account, where sites stay online and you can list, update and delete them.

## Support

[uploadthefile.com/help](https://uploadthefile.com/help) or contact@uploadthefile.com.
