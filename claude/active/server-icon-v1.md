# The server's icon, v1

Status (2026-12-20): works. claude.ai shows the icon in the board's header
inside the chat, beside "Open board", which the guidelines do not mention.
It also shows in the side panel's title bar, but the panel's tab keeps a
generic icon. Settings shows ngrok's logo, as expected. Not yet reported:
the typecheck and full screen.

## Goal

Claude shows mcp64's icon on the board, in the title bar of the side panel
and in full screen, instead of the connector's generic icon.

## Facts

From Anthropic's MCP Apps design guidelines, "Declare an app icon for
Claude" (read 2026-12-20):

- The icon goes in the `icons` list of the server's `serverInfo`, as an
  inline `data:` URI, PNG or JPEG. SVG is not accepted; URLs are not
  fetched.
- 64 to 128 px, under 10 KB. If the whole `serverInfo` passes about 16,000
  characters of JSON, Claude drops all of it.
- Not available in every organization or conversation; a rejected icon
  gives no error.

Settings > Connectors is out of reach: users report (claude-ai-mcp issue
152) that it uses Google's favicon of the registrable domain, which is
ngrok's.

## Design

- `assets/mcp64-icon.svg` is the source: the twin of Aio64's icon (same
  tile, board and colors), with a plug and an amber cable. The plug lies on
  its side: the first version, upright and tilted, looked like a devil
  (prongs as horns, cable as tail).
- `assets/mcp64-icon.png`, 128 px, is made from it by hand with one command
  and committed. The icon rarely changes, so it needs no build step and no
  new dependency.
- `src/server.ts` reads the PNG at startup and declares it. A missing or
  too large file stops the server with a message, because Claude would
  ignore it silently.
- The license's additional term covers both files.

## Steps

1. Developer: make the PNG
   (`npx sharp-cli -i assets/mcp64-icon.svg -o assets/mcp64-icon.png resize 128 128`).
2. `src/server.ts`: read, check and declare the icon.
3. `README.md`: the license term names `assets/mcp64-icon.*`.

## Checks (developer)

- [ ] `npm run typecheck` passes;
- [x] the server starts and sends the icon;
- [x] the icon shows in the board's header inside the chat;
- [x] the icon shows in the side panel's title bar;
- [ ] the icon shows in full screen.
