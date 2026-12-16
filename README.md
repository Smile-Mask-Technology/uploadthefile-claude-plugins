# UploadTheFile plugins for Claude

Publish the websites Claude makes for you and get a link you can share. This repository holds two plugins by Smile Mask Technology, the company behind [UploadTheFile](https://uploadthefile.com):

| Plugin | Folder | What it does |
| --- | --- | --- |
| UploadTheFile | [`plugins/uploadthefile`](plugins/uploadthefile) | Publishes to your UploadTheFile account, where sites stay online. Lists, checks and deletes your sites. Needs a sign-in. |
| UploadTheFile Preview | [`plugins/uploadthefile-preview`](plugins/uploadthefile-preview) | Publishes a temporary 20-minute preview with no account. A private claim link lets you keep it. |

Each plugin only declares one remote MCP server run by UploadTheFile. Neither runs local code or installs anything. Each folder's README says exactly what the plugin sends and where.

## Install in Claude Code

```bash
/plugin install uploadthefile --marketplace Smile-Mask-Technology/uploadthefile-claude-plugins
/plugin install uploadthefile-preview --marketplace Smile-Mask-Technology/uploadthefile-claude-plugins
```

## Policies and support

[Terms of Service](https://uploadthefile.com/terms), [Privacy Policy](https://uploadthefile.com/privacy), [Acceptable Use Policy](https://uploadthefile.com/acceptable-use). Help: [uploadthefile.com/help](https://uploadthefile.com/help) or contact@uploadthefile.com.

Licensed under the MIT License.
