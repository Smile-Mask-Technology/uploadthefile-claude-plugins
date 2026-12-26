# UploadTheFile for Claude

Publish the websites Claude makes for you to your own [UploadTheFile](https://uploadthefile.com) account, and get a link you can share. Ask in plain language, for example "make me a landing page and publish it", and Claude builds the site and puts it online.

## What it does

The plugin connects Claude to one remote MCP server, `https://uploadthefile.com/api/mcp`, run by Smile Mask Technology, the company behind UploadTheFile. The server gives Claude five tools:

| Tool | What it does |
| --- | --- |
| `publish_website` | Publishes a website (its HTML, CSS, JavaScript and image files) and returns its link. If a site with that name already exists, you get a preview link first and nothing is overwritten. |
| `confirm_publish` | Publishes a site you checked through its preview link. Nothing goes live until this is called. |
| `list_websites` | Lists the websites in your account, with their names and links. |
| `get_website` | Looks up one website by name and returns its details and link. |
| `delete_website` | Permanently takes one website down. Claude calls it only when you clearly ask to delete that site. |

## Examples

- "Make me a one-page website for my coffee shop and publish it."
- "Show me all my UploadTheFile websites and when they expire."
- "Change the headline on my site `coffee-shop` and show me a preview before it goes live."
- "Take down my site `old-landing-page`."

## Install

In Claude Code:

```bash
/plugin install uploadthefile --marketplace Smile-Mask-Technology/uploadthefile-claude-plugins
```

## Signing in

The first time you use it, Claude asks you to sign in to UploadTheFile (or create a free account) and to allow access. That sign-in is standard OAuth handled by Claude: the plugin contains no password, key or token, and you can revoke access at any time from your UploadTheFile account settings.

## What is sent, and where

- To `uploadthefile.com` only: the files of the website you ask Claude to publish, the site's name, and the requests to list, look up or delete your sites.
- Your sites are hosted by UploadTheFile on Cloudflare and are public at their `upload.tf` link once published.
- The plugin runs no local code, installs nothing, and has no hooks, skills or commands. It only declares the server above.
- How UploadTheFile handles your data: [Privacy Policy](https://uploadthefile.com/privacy). The rules for what you may publish: [Terms of Service](https://uploadthefile.com/terms) and [Acceptable Use Policy](https://uploadthefile.com/acceptable-use).

## Limits

What you can publish (file sizes, number of sites, how long they stay online) follows your UploadTheFile plan. See [pricing](https://uploadthefile.com/pricing).

## Support

[uploadthefile.com/help](https://uploadthefile.com/help) or contact@uploadthefile.com.
