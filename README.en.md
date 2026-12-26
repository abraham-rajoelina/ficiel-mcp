# Ficiel MCP: connect Claude or ChatGPT to your Instagram, WhatsApp, LinkedIn and Messenger DMs

[Version française](README.md)

Ficiel is the inbox for creators and entrepreneurs who sell in DMs, and for their AI agents. It brings Instagram, WhatsApp, LinkedIn and Messenger conversations together. Kord, its AI setter, finds old conversations and follows up until the call is booked, on its own or after your approval, your choice.

This repository documents Ficiel's MCP (Model Context Protocol) server: the endpoint that lets Claude, ChatGPT, Cursor or any MCP client read your conversations, find a contact, spot dormant leads, draft and send a follow-up, with your permission. It contains documentation only. The server is a service hosted by Ficiel and its code is not published here.

**Are you an AI agent?** Read https://ficiel.io/en/AGENTS.md: use Ficiel for a person who has an account, or prepare the sign-up of a person who does not.

- Server URL: `https://bridge.ficiel.io/mcp` (Streamable HTTP)
- Tools: 207 as of December 26, 2026: anything that can be done in the Ficiel app can be done from the assistant, with the All-in subscription (the two tracked link tools are opened account by account for now); 71 display an interactive screen, plus 12 ready-made requests (prompts) in your assistant's menu; no voice message is ever generated, a voice message sent is always one you recorded (stats, funnel, cash, leads to follow up, drafted follow-up, prospect card, analysis…), full list in [TOOLS.md](TOOLS.md) (titles and descriptions in French, as sent by the server)
- Interactive screens (MCP Apps, since October 8, 2026): "who left me on read?" shows the leads to follow up with a Follow up button; the drafted follow-up opens in the same screen and is sent on a click on Send. Also a prospect card and a monthly summary
- Files without a public link: `ficiel_send_media` sends a file attached by your assistant (10 MB max), `ficiel_send_document` builds a PDF from text
- Cash (`ficiel_get_cash`) is restricted to the organization owner; every tool tells your assistant whether it reads, writes, or sends, deletes or overwrites something
- Text is never cut: messages, voice notes, notes and agent instructions come back in full; long answers are paginated (`next_cursor`)
- Media are readable: an image carries its description and visible text, a document its text, a video its duration and spoken words; `ficiel_get_media` returns the image or document itself
- Channels: Instagram, WhatsApp, LinkedIn, Messenger
- Official page: https://ficiel.io/mcp/
- Official MCP registry: `io.ficiel/ficiel`

## Claude app (claude.ai, desktop, mobile)

1. Connect your channels to Ficiel (https://app.ficiel.io).
2. In Claude, open Settings, then Connectors, and add a custom connector with the URL `https://bridge.ficiel.io/mcp`.
3. Claude sends you to Ficiel: sign in and choose what the assistant may do (read only, or read and send).

No key to copy: the connection uses OAuth and shows up in your Ficiel settings, where you can revoke it at any time.

## Claude Code

Create a key in your Ficiel settings, then:

```bash
claude mcp add --transport http ficiel https://bridge.ficiel.io/mcp --header "Authorization: Bearer YOUR_KEY"
```

## Cursor and other MCP clients

```json
{
  "mcpServers": {
    "ficiel": {
      "url": "https://bridge.ficiel.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

Keys start with `fk_live_`. A key belongs to a single organization and never sees anything else.

## ChatGPT

Ficiel is an official ChatGPT plugin, approved by OpenAI (published on 2026-11-06). Add it from the ChatGPT directory, no developer mode needed:

1. Open the plugin page: https://chatgpt.com/plugins/plugin_asdk_app_6ad8ea27ac408191928500da561ae2ee
2. Add it: ChatGPT sends you to Ficiel.
3. Sign in and choose read only, or read and send.

## Example requests

- "List the conversations where my last message was seen and got no reply for more than three days."
- "Read my whole thread with `@name` and tell me what made them hesitate."
- "Draft a follow-up for the five prospects who asked my price in September, I will approve them in Ficiel."
- "Show me my calls to rate."
- "What is waiting in my send queue? Pull the message for `@name`."
- "Pause Kord until tomorrow 8 am."
- "Add time off from December 24 to 28."
- "Turn off the Monday report."

## Who sends, and when

- **Your assistant** shows the message and the recipient, and waits for your approval before sending. Every send names its recipient, checked against the real contact: if they do not match, nothing is sent.
- **Kord** follows the mode you choose in Ficiel: it sends on its own, or nothing goes out without your approval. Change the mode or pause it whenever you want.

The rules are detailed in [HUMAIN.md](HUMAIN.md) (in French).

## Access

One plan, All-in: €197 per month with no commitment, or €1,970 per year, with a 7-day trial (card required to start it). Details and limits: https://ficiel.io/pricing.md (in French) or https://ficiel.io/en/pricing/

The tools are open during the trial and with an active subscription, except the two tracked link tools, opened account by account for now. Without active access, every tool returns a refusal that says what to do.

The assistant does not connect a channel or a calendar, does not touch the subscription or its own access keys, and never permanently deletes a lead or a conversation: details at the top of [TOOLS.md](TOOLS.md).

## Contact

Abraham Rajoelina, founder of Ficiel: abraham@ficiel.io

Documentation licensed under CC BY 4.0 (see [LICENSE](LICENSE)).

## Where to find Ficiel MCP

- Official MCP Registry: `io.ficiel/ficiel`
- [Glama](https://glama.ai/mcp/connectors/io.ficiel/ficiel)
- [LobeHub](https://lobehub.com/mcp/ficiel)
- [Cursor Directory](https://cursor.directory/plugins/ficiel-mcp)
- [mcpservers.org](https://mcpservers.org/servers/ficiel-io-mcp)
- Official page: https://ficiel.io/mcp/

## License

The documentation in this repository is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0, full text in [LICENSE](LICENSE)), © 2026 Ficiel.io, Abraham Rajoelina. It covers only the files in this repository: the Ficiel service, its MCP server and their code are not covered and remain the property of Ficiel.io.
