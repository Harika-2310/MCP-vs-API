# MCP vs API

A small, runnable demo of the difference between calling a plain API and exposing the same functions through the Model Context Protocol (MCP).

<img width="500" height="500" alt="mcp_vs_api" src="https://github.com/user-attachments/assets/bb071af4-341a-4c4f-b6fe-42521ad06d95" />




**MCP sits on top of APIs. It doesn't replace them.** Both demos wrap the same functions in `services.py`.

| | API demo | MCP demo |
|---|---|---|
| Who decides what to call | Developer, at build time | Client, at runtime |
| Adding a new capability | Edit server and client | Edit server only |
| Best for | Fixed, predictable pipelines | Agents using many, changing tools |

## Quick start

```bash
git clone https://github.com/Harika-2310/mcp-vs-api.git
cd mcp-vs-api
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

python api_demo/client.py    # hardcoded calls
python mcp_demo/client.py    # tools discovered at runtime
pytest                       # run tests
```

## What you'll see

The API client calls three fixed endpoints. The MCP client connects to the server, lists the available tools, then picks one per question based on the tool descriptions and fills its arguments from the tool's schema.

## Try it: the key difference

1. Open `mcp_demo/server.py` and uncomment the `shout` tool.
2. Run `python mcp_demo/client.py` again.
3. The client code didn't change, but it now lists the new tool.

With the plain API you would have to edit the client as well.

## Notes

- The "planner" in `mcp_demo/client.py` is a keyword matcher that stands in for an LLM, so the demo runs with no API key. In a real agent, the model reads the discovered tool descriptions and chooses.
- Dynamic tool access has a bigger security surface (prompt injection, tool poisoning). Treat tool output as untrusted input and give each tool the least access it needs.
- Pinned to `mcp<2` (the FastMCP API).

## Author

Harika Podakandla, [LinkedIn](https://www.linkedin.com/in/harika-podakandla2310)
