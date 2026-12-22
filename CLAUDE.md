# Infomaniak MCP Server

MCP server for the Infomaniak API (domains, DNS, mail, hosting, kDrive, Swiss Backup, VPS, invoicing) and for kChat.

## Where things are

- `src/index.ts` reads the environment and starts a transport: `src/transports/stdio.ts` (default) or `src/transports/http.ts` (`MCP_TRANSPORT=http`).
- `src/server.ts` holds the tool definitions and their handlers.
- `src/infomaniak-client.ts` and `src/kchat-client.ts` call the APIs. `src/schemas.ts` holds the Zod schemas of the tool inputs.

## Adding a tool

1. Its definition in `src/server.ts`, with a name starting with `infomaniak_`.
2. Its Zod schema in `src/schemas.ts`, and its case in the `switch` of `src/server.ts`.
3. A typed method on the client, returning `ApiResponse<T>`.
4. A test for the schema and for the client method (`src/*.test.ts`, mocked `fetch`).

## Good to know

- `INFOMANIAK_API_TOKEN` is required to start. kChat tools need `KCHAT_HOST` and `KCHAT_TOKEN`.
- Infomaniak allows 60 requests a minute (429 beyond). A 403 means the token lacks a scope.
- The API version is in the path: `/1/`, or `/2/` for kDrive.
- Many tools change or delete real services: try them with mocked tests, not with a real token.

Before committing: `npm run typecheck`, `npm test`, `npm run build`. `npm run inspector` opens the MCP Inspector (needs the token).
