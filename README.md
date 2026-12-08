# Claude Code plugins by pravnyadv

Add this marketplace once:

```
/plugin marketplace add pravnyadv/claude-plugins
```

Then install what you need:

| Plugin | What it does | Install |
|---|---|---|
| [safekeys](https://github.com/pravnyadv/claude-safekeys) | Give Claude Code your API keys without putting them in the chat. `$:NAME=value` goes to your OS keychain, and Claude only sees `$NAME`. | `/plugin install safekeys@pravnyadv` |
| [monday](https://github.com/pravnyadv/claude-monday) | Work with monday.com from Claude Code: read and update tasks, post updates, and track which session worked on which task and MR. | `/plugin install monday@pravnyadv` |
| [slack](https://github.com/pravnyadv/claude-slack) | Read and reply on Slack as yourself, through your own user token, never a bot. Every message is a draft you approve first. | `/plugin install slack@pravnyadv` |
| [hubspot-php](https://github.com/pravnyadv/hubspot-php) | For PHP projects on the `pravnyadv/hubspot-php` SDK: stops your agent writing HubSpot's official SDK calls and sends it to the SDK's README and source first. | `/plugin install hubspot-php@pravnyadv` |

Run `/reload-plugins` or start a new session after installing.

Each plugin lives in its own repo, and that's where the code, docs and issues are. This repo only lists them, so updates arrive as soon as a plugin's repo changes.

## License

[MIT](LICENSE). Each plugin carries its own license in its repo.
