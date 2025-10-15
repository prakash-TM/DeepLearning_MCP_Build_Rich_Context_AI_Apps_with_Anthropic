- cd /mcp_project
- uv init (not available, install ```bash pip install uv ``` )
- uv venv
- source .venv/Scripts/activate

# research_server.py
- uv add mcp arxiv
- npx @modelcontextprotocol/inspector uv run research_server.py

# mcp_chatbot.py

- uv add anthropic python-dotenv nest_asyncio
- uv run mcp_chatbot_for_single_server.py
- uv run mcp_chatbot_for_multi_server.py

