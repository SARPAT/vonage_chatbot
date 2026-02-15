# Claude AI Chatbot with Vonage MCP Integration

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

A conversational AI chatbot powered by [Anthropic's Claude API](https://docs.anthropic.com/) that uses the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) to interact with the [Vonage API](https://developer.vonage.com/) in real time. Ask the chatbot to check your account balance, and it will call the Vonage API on your behalf and return the result in natural language.

Built as a companion to the Vonage Developer Blog post: **[Step-by-Step: Adding Vonage APIs to Your AI Agent with MCP](https://developer.vonage.com/en/blog)**.

## How It Works

```
You: "What's my Vonage account balance?"
          |
          v
   +--------------+       tool list + prompt       +----------+
   |   Chatbot    | -----------------------------> | Claude AI|
   | (chatbot.js) | <----------------------------- |  (API)   |
   +--------------+    tool_use: "balance"         +----------+
          |
          v
   +------------------+        Vonage REST API
   | Vonage MCP Server| --------------------------> Vonage
   +------------------+ <--------------------------
          |
          v
   Claude: "Your current balance is $15.67 USD."
```

1. You type a message in the terminal.
2. The chatbot sends the message (plus a list of available MCP tools) to Claude.
3. Claude decides whether a tool is needed. If so, it returns a `tool_use` request.
4. The chatbot executes the tool through the MCP server, which calls the Vonage API.
5. The result is sent back to Claude, which formulates a natural-language response.

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- An [Anthropic API key](https://console.anthropic.com/)
- A [Vonage API account](https://dashboard.nexmo.com/) (API Key and Secret)

## Quick Start

### 1. Clone the repository

```bash
git clone git@github.com:Vonage-Community/blog-mcp-javascript-api_tooling_chatbot.git
cd blog-mcp-javascript-api_tooling_chatbot
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure your Anthropic API key

Create a `.env` file in the project root:

```bash
cp /dev/null .env
echo "ANTHROPIC_API_KEY=your_anthropic_api_key_here" > .env
```

Replace `your_anthropic_api_key_here` with your actual key. The `.env` file is gitignored and will not be committed.

### 4. Configure the Vonage MCP server

Copy the example config and add your Vonage credentials:

```bash
cp mcp-config.json.example mcp-config.json
```

Edit `mcp-config.json` and replace the placeholder values:

```json
{
  "mcpServers": {
    "vonage": {
      "command": "npx",
      "args": ["-y", "@vonage/vonage-mcp-server-api-bindings"],
      "env": {
        "VONAGE_API_KEY": "your_vonage_api_key",
        "VONAGE_API_SECRET": "your_vonage_api_secret"
      }
    }
  }
}
```

The `mcp-config.json` file is gitignored and will not be committed.

### 5. Run the chatbot

```bash
npm start
```

You should see:

```
🤖 Claude Chatbot with MCP Support
Type "models" to see available Claude models
Type "exit" to quit

📡 Connecting to MCP servers...
✅ Connected to 1 server(s), 11 tool(s) available
```

### 6. Try it out

```
You: Can you check my Vonage account balance?
🛠️  Using tool: balance
Claude: Your current balance is $15.67 USD.
```

## Project Structure

```
├── chatbot.js               # Main chatbot application
├── mcp-config.json.example  # Example MCP server configuration
├── package.json             # Project metadata and dependencies
├── .env                     # Anthropic API key (create locally, gitignored)
├── mcp-config.json          # MCP config with real credentials (create locally, gitignored)
├── LICENSE.txt              # MIT License
├── CODE_OF_CONDUCT.md       # Code of conduct
└── CONTRIBUTING.md          # Contribution guidelines
```

## Architecture

### Core Components

| Component | Description |
|-----------|-------------|
| `ClaudeChatbot` class | Orchestrates the conversation loop, MCP connections, and Claude API calls |
| `loadMcpServers()` | Reads `mcp-config.json` and connects to each configured MCP server |
| `connectMcpServer()` | Establishes a stdio transport to an MCP server and discovers its tools |
| `getClaudeResponse()` | Sends the conversation history and tool definitions to Claude |
| `handleToolUse()` | Executes MCP tools when Claude requests them and returns the results |

### Key Design Decisions

- **MCP for tool integration** — Tools are discovered at runtime from MCP servers, so you can add new capabilities without changing the chatbot code.
- **dotenv for secrets** — API keys are loaded from `.env` and never hardcoded.
- **Stdio transport** — The chatbot communicates with MCP servers via stdin/stdout, the standard MCP transport for local processes.

## Configuration

### Changing the Claude Model

The default model is `claude-3-7-sonnet-20250219`. To use a different model, set the `CLAUDE_MODEL` environment variable:

```bash
CLAUDE_MODEL=claude-sonnet-4-5-20250929 npm start
```

Or add it to your `.env`:

```
ANTHROPIC_API_KEY=sk-ant-...
CLAUDE_MODEL=claude-sonnet-4-5-20250929
```

Type `models` in the chatbot to query the Anthropic API for all available models.

### Adding More MCP Servers

Add additional servers to `mcp-config.json`:

```json
{
  "mcpServers": {
    "vonage": {
      "command": "npx",
      "args": ["-y", "@vonage/vonage-mcp-server-api-bindings"],
      "env": {
        "VONAGE_API_KEY": "your_key",
        "VONAGE_API_SECRET": "your_secret"
      }
    },
    "another-server": {
      "command": "npx",
      "args": ["-y", "@example/mcp-server"],
      "env": {}
    }
  }
}
```

The chatbot will connect to all configured servers on startup and make their tools available to Claude.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `ANTHROPIC_API_KEY environment variable required` | Create a `.env` file with your API key (see step 3) |
| `No MCP configuration found` | Copy `mcp-config.json.example` to `mcp-config.json` and add your Vonage credentials |
| `Failed to connect to vonage` | Verify your Vonage API Key and Secret are correct |
| `Model '...' not available` | Set `CLAUDE_MODEL` to a model your API tier can access |
| `punycode` deprecation warning | Harmless Node.js warning from a transitive dependency — safe to ignore |

## Further Reading

- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [Vonage MCP Server (API Bindings)](https://github.com/Vonage-Community/vonage-mcp-server-api-bindings)
- [Available MCP Servers](https://github.com/modelcontextprotocol/servers)
- [Vonage Developer Portal](https://developer.vonage.com/)

## License

This project is licensed under the MIT License — see [LICENSE.txt](LICENSE.txt) for details.
