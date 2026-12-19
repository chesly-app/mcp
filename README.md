# Chesly MCP server

Chesly's MCP server gives your agent your own messages. It reads, searches and answers the chats you've connected in the Chesly app, photos and files included, on WhatsApp, iMessage, Instagram, Messenger, Telegram, Signal, LINE, WeChat, Discord, Slack, LinkedIn, X, Reddit, TikTok, Snapchat, Google Messages, Google Chat, Grok Bot, OpenAI Dots, Muse and email.

Chesly hosts it and it's always on, so there's nothing to install or keep running on your computer, and it works from cloud agents as well as your own machine.

| | |
|---|---|
| Server URL | `https://mcp.chesly.app/mcp` |
| Transport | Streamable HTTP |
| Sign-in | Your Chesly account (OAuth), or an API key as a bearer token |
| MCP Registry name | `app.chesly/chesly` |

This repository holds this guide only. Chesly hosts the server, and its source code isn't published.

## What your agent can do

| Tool | What it does |
|---|---|
| `list_accounts` | Your connected accounts and their status |
| `list_chats` | Your chats, filtered by unread, a name or a network |
| `catch_up` | Unread chats with their latest messages, on every network or one |
| `read_chat` | The messages in a chat |
| `search_messages` | Search every chat, one chat or one network |
| `get_message` | One message, with its delivery status |
| `get_media` | A file from a message or an email: a photo to look at, a text file or PDF as its text, and a download link |
| `send_message` | Send a message in a chat you already have, with one file if you like |
| `create_upload` | A one-time link to upload a file from your agent's computer, to send it |
| `edit_message` | Change the text of a message you sent from Chesly, for everyone in the chat |
| `delete_message` | Delete a message you sent, from Chesly or the network's own app, for everyone in the chat |
| `mark_read` | Mark a chat as read |
| `find_contact` | Find the people of your direct chats by name |
| `transcribe_voice_note` | Turn a voice note into text |

Files go both ways: your agent can look at a photo someone sent or read their PDF, and send one file with a message, forwarded from your chats, fetched from a public link, or uploaded from its own computer through `create_upload` (for agents that run shell commands). Replies to email take a file too, of up to 25 MB.

What it doesn't do:

- **Start new conversations.** Sends go to chats you already have.
- **Answer message requests.** Your agent can read them, but a reply would accept the request, so the server won't send one.
- **Connect accounts.** You do that once, in the Chesly app on iPhone, Android or Mac.

## Set it up

1. Get the [Chesly app](https://chesly.app/download) and connect at least one account.
2. Start on the free plan: 100 requests and 10 replies a month on your own chats, with no card. For more, compare monthly and yearly API plans on the [pricing page](https://agents.chesly.app/pricing), then choose one in [API billing](https://web.chesly.app/api/billing). Each account gets one 7-day trial and a card is required.
3. Add the server to your MCP client with the URL above.

Read gives your agent read-only access. Starter adds sending, editing and deleting messages where the network supports them. Voice note transcription is available on Personal and Pro.

There are two ways to sign in:

- **Sign in with Chesly.** Clients that support MCP's OAuth sign in with your Chesly account, with nothing to paste. The sign-in page shows who is asking and for what, and offers a plan once the free plan's month is used up.
- **A key.** Send an API key as a bearer token in the `Authorization: Bearer ck_live_…` header. Make a key on the [Keys page](https://web.chesly.app/api/keys). The Read plan and read-only keys have access to 8 tools for accounts, chats, messages, files and contacts.

### VS Code with GitHub Copilot

Run **MCP: Add Server** from the Command Palette, choose **HTTP**, enter `https://mcp.chesly.app/mcp`, and sign in with Chesly when VS Code asks.

### Other clients

Steps for Claude, ChatGPT, Claude Code, Codex, Cursor, n8n, the OpenAI API and more are on the [agent setup page](https://agents.chesly.app/agents).

## Use it

Ask your agent in plain words:

- "What did I miss today?"
- "Find the address Sofia sent me"
- "Tell Mom I landed and I'll call her tonight"
- "What's in the photo Dad sent?"

## Try it without an account

The demo inbox at `https://agents.chesly.app/demo/mcp` serves the same tools over made-up people and messages. It needs no sign-in, nothing you send, edit or delete is kept, and no file is fetched or uploaded.

## You stay in control

- Apps you've signed in to are listed under Connected apps on the [Keys page](https://web.chesly.app/api/keys), where Disconnect signs them out right away.
- What people wrote stays inside each message's `text`, so your agent can tell a message apart from the tool's own words.
- The download links `get_media` gives and the upload links `create_upload` gives work without a key, for 15 minutes at most, even after you disconnect the app that made them. Your agent should keep them out of chats.

## Links

- [Docs](https://agents.chesly.app/docs)
- [Pricing](https://agents.chesly.app/pricing)
- [Privacy](https://chesly.app/privacy) and [terms](https://chesly.app/terms)
- Support: info@chesly.app

---

Chesly is an independent product of Chesly, Inc. It is not affiliated with, endorsed by, or sponsored by any messaging service it works with. Product names are trademarks of their respective owners and are used only to describe compatibility. iMessage is a trademark of Apple Inc., registered in the U.S. and other countries and regions.
