<div align="center">

# SignalWire Admin MCP

**Inspect phone numbers, diagnose calls, and manage SignalWire from your AI assistant.**

[![npm version](https://img.shields.io/npm/v/%40bradsjm%2Fsignalwire-admin-mcp?color=00675C)](https://www.npmjs.com/package/@bradsjm/signalwire-admin-mcp)
[![Node.js version](https://img.shields.io/node/v/%40bradsjm%2Fsignalwire-admin-mcp?color=00675C)](package.json)
[![MCP over stdio](https://img.shields.io/badge/MCP-stdio-00675C)](https://modelcontextprotocol.io/)
[![MIT license](https://img.shields.io/badge/license-MIT-00675C)](LICENSE)

[Install](#install) · [Tools](#tools) · [Safety](#safety) · [Results](#results) · [Development](#development)

<img src="docs/discovery.svg" width="100%" alt="Example: an assistant uses signalwire_find_resources to look up a project phone number without making changes.">

</div>

## Install

Use Node.js 20.19.0 or later and a [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) client
that supports stdio. Your client runs this command with your SignalWire credentials in the environment:

```sh
npx -y @bradsjm/signalwire-admin-mcp@latest
```

### Connect Your Client

For clients that use `mcpServers`, such as Claude Desktop or Cursor, add this entry to the client configuration.
Replace the sample Space, Project ID, and API token with your SignalWire values.
Give the token only the permissions your tools need.

```json
{
  "mcpServers": {
    "signalwire-admin-mcp": {
      "command": "npx",
      "args": ["-y", "@bradsjm/signalwire-admin-mcp@latest"],
      "env": {
        "SIGNALWIRE_SPACE": "example.signalwire.com",
        "SIGNALWIRE_PROJECT_ID": "00000000-0000-0000-0000-000000000000",
        "SIGNALWIRE_API_TOKEN": "your-scoped-api-token",
        "SIGNALWIRE_MCP_ALLOW_WRITES": "false"
      }
    }
  }
}
```

### Try a Read-Only Lookup

Restart the MCP client. Ask your assistant:

> List up to five phone numbers in my SignalWire project.

The assistant can call `signalwire_find_resources` with `{"resource_type":"phone_number","limit":5}`.
A successful lookup returns `complete` with the numbers in `items`. If nothing matches, the tool returns `not_found`.

<details>
<summary>Environment variables and startup errors</summary>

The server reads the process environment. It does not load `.env` automatically.
Use [`.env.example`](.env.example) as a template if your launcher loads environment files.

| Variable | Value |
| --- | --- |
| `SIGNALWIRE_SPACE` | Required. Use the Space hostname or its HTTPS URL without a path, port, query, fragment, or credentials. |
| `SIGNALWIRE_PROJECT_ID` | Required. Use the Project ID (UUID) from SignalWire. |
| `SIGNALWIRE_API_TOKEN` | Required. Use a scoped API token for the project. |
| `SIGNALWIRE_MCP_ALLOW_WRITES` | Optional. Use the literal string `"true"` or `"false"`. The default is `"false"`. |

If the configuration is invalid, the server reports all configuration problems together on stderr.
It exits with status `1` without printing the token or writing to stdout.

</details>

<details>
<summary>Connect to a local build instead of npm</summary>

Follow the [development instructions](#development) to build the server.
Replace only `command` and `args` in the client configuration. Keep the same `env` values.

```json
{
  "command": "node",
  "args": ["/absolute/path/to/signalwire-admin-mcp/dist/index.js"]
}
```

</details>

## Tools

**Read-only by default.** You can discover resources, search knowledge, and diagnose past interactions
without enabling writes.

| Task | Read-only tool |
| --- | --- |
| Find phone numbers, Fabric resources, or Datasphere documents | `signalwire_find_resources` |
| Search Datasphere for relevant excerpts and scores | `signalwire_search_knowledge` |
| Inspect logs for a past call or SMS | `signalwire_diagnose_interaction` |

With [writes enabled](#safety), you can also:

- 📞 **Route calls.** Connect a number to a Fabric AI Agent, Call Flow, webhook, or RELAY application.
- 📝 **Deploy scripts.** Create or replace a SignalWire Markup Language (SWML) script for calls or messages.
- 🔎 **Index knowledge.** Add a document by URL for asynchronous ingestion into Datasphere.
- 🧪 **Test delivery.** Purchase a development number, place a test call, or send an SMS.
- 🎙️ **Control live calls.** Transfer a call, start a recording, or interact with an active AI session.

<details>
<summary>Tools that require writes and their MCP hints</summary>

The hints tell the client whether a write tool is destructive or idempotent.
The server enforces the write setting separately.

| Tool | Action | Hints |
| --- | --- | --- |
| `signalwire_deploy_ai_agent` | Create or update a Fabric AI Agent and optionally bind a number. | Destructive, idempotent |
| `signalwire_deploy_call_flow_version` | Publish a known version of an existing Call Flow and optionally bind a number. | Destructive |
| `signalwire_deploy_swml_script` | Create or fully replace a managed Calling or Messaging script. | Destructive, idempotent |
| `signalwire_connect_webhook` | Route a number to an external SWML or cXML application at an HTTPS URL. | Destructive, idempotent |
| `signalwire_connect_relay_application` | Create or update a RELAY registration and connect a number. | Destructive, idempotent |
| `signalwire_provision_test_number` | Purchase one exact number from a discovery result. | Neither |
| `signalwire_add_knowledge` | Submit one document URL for retrieval-augmented generation (RAG). | Neither |
| `signalwire_run_call_test` | Place one outbound call that speaks the supplied text and hangs up. | Neither |
| `signalwire_run_message_test` | Send one text-only SMS through the Compatibility API. | Neither |
| `signalwire_control_call` | End or transfer a live test call. | Destructive |
| `signalwire_exercise_call_feature` | Test playback, recording, digit collection, detection, or transcription. | Neither |
| `signalwire_control_ai_call` | Send a message to an active AI session, put it on hold, resume it, or stop it. | Destructive |

</details>

## Safety

> [!WARNING]
> Test calls and SMS messages reach real recipients. Calls, messages, and number purchases can incur charges.
> Check the destination and the requested action before you confirm.

To allow changes, set `SIGNALWIRE_MCP_ALLOW_WRITES` to `"true"` in the client configuration and restart the server.
With writes off, tools that change state return `blocked` and a `next_step` before they call SignalWire.
Some actions also require explicit confirmation. For example, a number purchase requires `confirm_purchase: true`.

<details>
<summary>SDK access, validation, and logging</summary>

- The [capability registry](src/signalwire/capabilities.ts) maps tool actions to methods in the official
  `@signalwire/sdk` REST client (2.0.5). There is no fallback to raw HTTP requests.
- [Strict Zod schemas](src/tools/contracts.ts) reject unknown inputs. Parsers return only defined fields within size limits.
- [Redaction](src/core/redaction.ts) replaces values under sensitive keys such as `token`, `authorization`,
  `secret`, `api_key`, and `signed_url` with `[redacted]` throughout the result.
- stdout carries only MCP JSON-RPC messages. Audit entries on stderr contain the tool name, elapsed time,
  and status, without argument values.

</details>

## Results

Each tool returns the same result in `structuredContent` and as compact JSON in one text block.
Read `status` and `summary` first.

**A test returns `accepted`.** SignalWire accepted the request. This does not prove that someone answered
or that the SMS arrived. Keep the `call_id` or `message_sid` for follow-up.

**A change returns `partial`.** Some steps may have succeeded. Check `operations`, `safe_to_retry`, and
`next_step` before you repeat the request. For example, a number purchase can succeed even if the label update fails.

<details>
<summary>Result fields and status requirements</summary>

The [output schema](src/core/output.ts) validates the result before redaction.
Each list contains at most 20 entries.

```ts
{
  status: "complete" | "unchanged" | "accepted" | "partial"
        | "confirmation_required" | "blocked" | "not_found"
        | "unsupported" | "error",
  summary: string,          // 1 to 1,000 characters
  resource_id?: string,     // Primary resource ID
  call_id?: string,         // Voice test ID
  message_sid?: string,     // SMS test ID
  control_id?: string,      // ID to stop a media feature
  platform_status?: string, // Latest status from SignalWire
  safe_to_retry?: boolean,  // Whether the caller can repeat the request safely
  next_step?: string,       // Recommended action
  resources?: Resource[],   // Resources read back after a change
  items?: Item[],           // Discovery or search results
  operations?: Operation[], // Steps in this request
  evidence?: Evidence[],    // Observed facts
  inferences?: Inference[], // Conclusions and confidence levels
  unknowns?: string[],      // Gaps in the evidence
  error?: Error,            // Sanitized failure details for an error
}
```

| Status | Required in addition to `status` and `summary` |
| --- | --- |
| `accepted` | `resource_id`, `call_id`, or `message_sid` |
| `blocked`, `confirmation_required`, `not_found`, `unsupported` | `next_step` |
| `partial` | A nonempty `operations` list and `safe_to_retry` |
| `error` | `error` |

</details>

## Development

The server uses TypeScript and ECMAScript modules (ESM). For a local build, use Node.js 22.13 or later
with [pnpm](https://pnpm.io/) 11.16.0, the version pinned in [package.json](package.json).

```sh
git clone https://github.com/bradsjm/signalwire-admin-mcp.git
cd signalwire-admin-mcp
pnpm install
pnpm build
```

The build compiles `src/` into `dist/` and marks `dist/index.js` as executable.
For `pnpm dev` and `pnpm start`, set the [environment variables](#install) first.

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Run `src/index.ts` with `tsx`. |
| `pnpm start` | Run the built server with Node.js. |
| `pnpm typecheck` | Check source and test types without emitting files. |
| `pnpm test` | Build the server and run Vitest. |

<details>
<summary>Project layout</summary>

```text
src/
  index.ts            Start the stdio server
  server.ts           Register MCP tools
  config.ts           Read and validate the environment
  signalwire/
    client.ts         Create the SDK REST client
    capabilities.ts   Map actions to SDK methods
  core/
    output.ts         Validate and format results
    schemas.ts        Define shared input limits
    redaction.ts      Redact secrets and write audit entries
    errors.ts         Classify and normalize errors
  tools/
    contracts.ts      Define tool inputs and parse results
    runtime.ts        Check write access and run tools
    inventory.ts      deployment.ts    knowledge.ts
    testing.ts        call-control.ts  diagnostics.ts
tests/
  server-contract.test.ts  stdio.test.ts
  sdk-compositions.test.ts helpers.ts
```

</details>

## License

[MIT License](LICENSE) · [Back to top](#signalwire-admin-mcp)
