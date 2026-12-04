# Rydhm for Claude Code

Set up a [Rydhm](https://rydhm.ai) Guide from Claude Code. The plugin brings:

- **The Rydhm tools** (an MCP server, `npx -y @rydhm/cli@0.1.0 mcp`). You sign in once in your browser; the
  connection lives in your computer's keychain, never in a file.
- **The `rydhm-guide` skill**: how to set up a Guide safely, from your routes and on-screen words to a
  getting-started checklist.
- **`/rydhm:setup`** drafts your Guide and ends with an approval link. **`/rydhm:review`** checks an existing
  Guide against your code.

Nothing an agent does goes live by itself: everything is a draft until an admin presses
**Approve and turn on** in Rydhm.

## Install

In Claude Code:

```text
/plugin marketplace add Ai-Xccelerate/rydhm-claude-code-plugin
/plugin install rydhm@rydhm
```

Then ask: *"Set up a Rydhm Guide for this app."* The first time the tools are used, your browser opens
Rydhm: check the code, choose what the agent may do, and press **Connect**.

You need Node.js 20 or newer. Prefer no plugin? `npx -y @rydhm/cli@0.1.0 login` and
`npx -y @rydhm/cli@0.1.0 mcp add --client claude-code` set up the same tools.

Full guide: [docs.rydhm.ai/engine/set-up-with-your-ai-agent](https://docs.rydhm.ai/engine/set-up-with-your-ai-agent).
Questions: support@rydhm.ai.
