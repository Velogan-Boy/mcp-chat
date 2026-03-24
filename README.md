# MCP Chat

Hey there! Welcome to MCP Chat, a fun little command-line tool I built to chat with Claude AI models from Anthropic. It's designed to make interacting with AI feel natural and powerful, especially when you need to pull in documents or run custom commands through the Model Context Protocol (MCP).

## What Makes This Cool?

- **Chat Naturally**: Just type your messages and get responses from Claude, like talking to a smart friend.
- **Pull in Documents**: Use `@filename` to include document content in your chats for better context.
- **Run Commands**: Prefix with `/` to execute tools defined in the MCP server, with handy auto-completion.
- **Extensible**: Built on MCP, so you can add your own tools and servers easily.
- **Nice CLI**: Thanks to prompt-toolkit, the interface is smooth and user-friendly.

## Before You Start

You'll need:
- Python 3.9 or newer
- An API key from Anthropic (grab one from their website if you haven't already)

## Getting Started

### 1. Set Up Your API Key

First things first, let's get your environment ready. Create or open the `.env` file in the project root and add your Anthropic API key:

```
ANTHROPIC_API_KEY=your_secret_key_here
```

Make sure to keep this file safe and never commit it to version control!

### 2. Install Everything

I recommend using `uv` for this—it's super fast and handles dependencies like a champ. If you're not familiar with it, think of it as a speedy alternative to pip.

#### The uv Way (My Favorite)

1. If you don't have uv yet:
   ```bash
   pip install uv
   ```

2. Set up a virtual environment:
   ```bash
   uv venv
   source .venv/bin/activate  # Or on Windows: .venv\Scripts\activate
   ```

3. Install the project:
   ```bash
   uv pip install -e .
   ```

4. Fire it up:
   ```bash
   uv run main.py
   ```

#### The Classic pip Way

If uv isn't your thing, no worries:

1. Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Or on Windows: .venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install anthropic python-dotenv prompt-toolkit "mcp[cli]==1.8.0"
   ```

3. Run the app:
   ```bash
   python main.py
   ```

## How to Use It

Once it's running, you'll see a prompt. Here's what you can do:

### Just Chat

Type anything and hit Enter. Claude will respond, and you can keep the conversation going.

### Include Documents

Want to ask about something in a file? Use `@` followed by the document name:

```
> Tell me about @deposition.md
```

This pulls in the content of `deposition.md` so Claude can reference it in the response.

### Run Commands

For more advanced stuff, use `/` to trigger commands from the MCP server:

```
> /summarize deposition.md
```

Hit Tab for auto-completion—it's a nice touch!

## Hacking on It

Fancy contributing or customizing? Here's how to dive deeper.

### Adding Documents

To include more documents, pop open `mcp_server.py` and add entries to the `docs` dictionary. It's straightforward.

### Building Out MCP Features

The MCP integration is still a work in progress. Check the TODOs in `mcp_server.py` and fill in the gaps in `mcp_client.py` to unlock the full potential.

### Code Quality

Right now, there aren't any linting or type checking rules set up. Feel free to add some if you're into that—mypy or flake8 would be great additions!

If you run into issues or have ideas, open an issue or PR. Let's make this even better together!
