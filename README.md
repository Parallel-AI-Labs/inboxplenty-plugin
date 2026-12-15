# InboxPlenty for Claude and Grok

Connects Claude (Claude.ai, Claude Desktop, Claude Code, Cowork) and Grok Build to
[InboxPlenty](https://inboxplenty.com) through its remote MCP server.

Run sending mailboxes, warm-up and email sequences from Claude and Grok: write email-only sequences, review each email before it goes out, stop a sequence when someone replies, read every reply in one inbox and track warm-up for each mailbox. Mailboxes and domains are bought in the InboxPlenty app.

## What the tools can do

The tools read and change your InboxPlenty account. They can create, edit
and duplicate email sequences and their steps, add and remove people, approve,
regenerate, skip and delete queued emails, send approved emails, send test
emails, read and answer replies in the unified inbox, send new emails and
drafts from your mailboxes, connect mailboxes, turn on warm-up, manage
unsubscribes, create, edit and delete lists and list rows, update sender
profiles and signatures, update your company settings, transfer a mailbox to
another member, leave a company and transfer company ownership to another
member.

In short, the server's tools can send email (sequence emails, replies, new
emails, drafts and test emails), delete (queued emails, sequence members and
list rows) and change access (mailbox ownership, leaving a company or
transferring its ownership). Sequences stop for a person when they reply.
Mailboxes and domains are bought in the InboxPlenty app, not through these
tools.

## Install

**Claude Code**

```
/plugin marketplace add Parallel-AI-Labs/inboxplenty-plugin
/plugin install inboxplenty@inboxplenty-plugin
```

**Gemini CLI**

```
gemini extensions install https://github.com/Parallel-AI-Labs/inboxplenty-plugin
```

**Claude.ai / Desktop / Grok (grok.com):** add a custom connector with this URL:

```
https://app.inboxplenty.com/api/v0/mcp
```

You sign in with your InboxPlenty account the first time a tool is used.

## Network endpoints and credentials

- MCP server: `https://app.inboxplenty.com/api/v0/mcp` (streamable HTTP).
- Sign-in: OAuth 2.0 with PKCE against `https://app.inboxplenty.com`. The plugin stores no
  credentials and asks for no API keys.

## Contents

- `.mcp.json`: the remote MCP server.
- `skills/inboxplenty/SKILL.md`: how to use the tools safely.

## Support

- Website: https://inboxplenty.com
- Email: hello@inboxplenty.com
- Privacy: https://inboxplenty.com/privacy
- Terms: https://inboxplenty.com/terms

## License

MIT
