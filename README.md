# Claude Code Custom Skills

A collection of custom skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), teaching the agent how to use specific APIs and SDKs correctly.

## What are Skills?

Skills are structured knowledge files that extend Claude Code's capabilities. Each skill contains a `SKILL.md` (main guide with quick reference, setup, and core concepts) and a `references/` directory with detailed documentation on specific topics. When a skill is triggered, Claude Code loads the relevant knowledge and generates accurate, idiomatic code.

## Skills

### [moonshot-kimi-api](skills/moonshot-kimi-api/)

Guide for building applications with the **Moonshot Kimi API** (Kimi K2.5 model). The API is OpenAI-compatible — use the standard `openai` Python/Node SDK with a different `base_url`.

**Triggers:** imports `openai` with `base_url` pointing to `api.moonshot.ai`, or mentions "moonshot", "kimi", "kimi-k2.5"

**Covers:**
- Chat completions (thinking mode / instant mode)
- Tool calling / function calling
- Streaming output
- JSON mode & JSON schema
- Partial mode (prefix continuation)
- Web search, multimodal input (image/video)

```
skills/moonshot-kimi-api/
├── SKILL.md                          # Quick reference, setup, core API usage
└── references/
    ├── tool-calling.md               # Tool definitions, execution loop, agentic patterns
    ├── streaming.md                  # Basic/thinking/tool-call streaming, auto-reconnect
    └── advanced-features.md          # JSON mode, partial mode, web search, multimodal, migration
```

### [slack-api-python](skills/slack-api-python/)

Guide for building **Slack apps and integrations with Python**. Covers both Bolt for Python (`slack_bolt`) as the high-level framework and Python Slack SDK (`slack_sdk`) as the low-level client.

**Triggers:** imports `slack_bolt` or `slack_sdk`, or mentions "Slack API", "Slack bot", "Bolt for Python"

**Covers:**
- Bolt app setup (Socket Mode / HTTP)
- Messages, events, slash commands, actions, shortcuts
- Block Kit, modals, App Home
- AI Assistant class & chat streaming
- Custom workflow steps
- OAuth, deployment (Flask, Django, AWS Lambda)

```
skills/slack-api-python/
├── SKILL.md                          # Quick reference, setup, library selection guide
└── references/
    ├── bolt-framework.md             # All Bolt decorators, middleware, context, views
    ├── sdk-clients.md                # WebClient, webhooks, Socket Mode, RTM, SCIM
    ├── ai-agents-and-workflows.md    # Assistant class, streaming, feedback, workflow steps
    └── auth-and-deployment.md        # OAuth, tokens, Flask/Django/Lambda adapters
```

## Project Structure

```
.
├── README.md
├── .claude/
│   └── settings.json                 # Claude Code plugin settings
└── skills/
    ├── moonshot-kimi-api/
    │   ├── SKILL.md
    │   └── references/
    └── slack-api-python/
        ├── SKILL.md
        └── references/
```

## How to Use

1. Clone this repository
2. Open the project directory in Claude Code
3. Skills are automatically detected and triggered based on context — just start asking Claude Code to build with these APIs

## Adding a New Skill

1. Create a directory under `skills/` with a descriptive name
2. Add a `SKILL.md` with YAML frontmatter:
   ```yaml
   ---
   name: my-skill-name
   description: "When to trigger this skill..."
   ---
   ```
3. Write the main guide in `SKILL.md` — include quick reference tables, setup instructions, and core usage patterns with code examples
4. Add a `references/` directory for detailed topic guides (keep each file focused on one area)
5. Reference the detail files from `SKILL.md` so the agent knows when to read them
