# Installing the Referly MCP server

Referly is a **remote** MCP server. Do not clone, build or run anything from this repository: it contains documentation only.

1. Add a remote (Streamable HTTP) MCP server named `referly` with the URL `https://mcp.referly.so/mcp`. In a JSON MCP config this is:

   ```json
   {
     "mcpServers": {
       "referly": {
         "url": "https://mcp.referly.so/mcp"
       }
     }
   }
   ```

   If the client asks for a transport type, choose Streamable HTTP (not SSE).

2. Sign in. If the client supports MCP OAuth, it opens the Referly sign-in in the browser the first time the server is used; the user signs in and picks the program and permissions. No API key is needed.

3. If the client cannot do the browser sign-in, ask the user to create a personal token in Referly (Settings → AI apps & MCP) and add it as a header. Never ask the user to paste the token into chat history if the client has a secrets field:

   ```json
   {
     "mcpServers": {
       "referly": {
         "url": "https://mcp.referly.so/mcp",
         "headers": { "Authorization": "Bearer rfk_..." }
       }
     }
   }
   ```

4. Check the connection by listing the Referly tools (for example `list_programs` or `get_program_overview`).
