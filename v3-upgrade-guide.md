> **Note:** v3 is currently in prerelease. Details may change before the stable release.

v3 of the ElevenLabs JS SDK renames the ElevenAgents namespace, replaces the hand-written realtime clients with generated WebSocket clients for every realtime product, ships a dual CJS/ESM build, and removes long-deprecated endpoints.

## Requirements

- **Node.js ≥ 18** — the SDK now uses the built-in `fetch` (the `node-fetch` dependency was removed).
- Install with `npm install @elevenlabs/elevenlabs-js@3` (or `@beta` during the prerelease period).

## `conversationalAi` is now `agents`

The `conversationalAi` namespace is renamed to `agents`, matching the ElevenAgents product name. API URLs are unchanged (`/v1/convai/*`) — only the SDK surface moves. The former `agents` sub-resource is flattened onto the group, so agent CRUD loses one level:

Old method | New method
-- | --
`client.conversationalAi.agents.create` | `client.agents.create`
`client.conversationalAi.agents.get` | `client.agents.get`
`client.conversationalAi.agents.update` | `client.agents.update`
`client.conversationalAi.agents.delete` | `client.agents.delete`
`client.conversationalAi.agents.list` | `client.agents.list`
`client.conversationalAi.agents.widget.get` | `client.agents.widget.get`
`client.conversationalAi.agents.link.get` | `client.agents.link.get`
`client.conversationalAi.conversations.*` | `client.agents.conversations.*`
`client.conversationalAi.knowledgeBase.*` | `client.agents.knowledgeBase.*`
`client.conversationalAi.tools.*` | `client.agents.tools.*`
`client.conversationalAi.tests.*` | `client.agents.tests.*`
`client.conversationalAi.phoneNumbers.*` | `client.agents.phoneNumbers.*`
`client.conversationalAi.batchCalls.*` | `client.agents.batchCalls.*`
`client.conversationalAi.mcpServers.*` | `client.agents.mcpServers.*`
`client.conversationalAi.twilio.*` | `client.agents.twilio.*`
`client.conversationalAi.settings.*` | `client.agents.settings.*`
`client.conversationalAi.secrets.*` | `client.agents.secrets.*`
`client.conversationalAi.llmUsage.calculate` | `client.agents.llmUsage.calculate`
`client.conversationalAi.agents.llmUsage.calculate` | `client.agents.agents.llmUsage.calculate` (per-agent variant)

Every other `client.conversationalAi.<x>` path becomes `client.agents.<x>` the same way.

## Realtime speech-to-text: generated WebSocket client

The hand-written `ScribeRealtime` client (`client.speechToText.realtime.connect(...)`) is replaced by a generated WebSocket client with full parameter coverage.

**Before:**

```ts
import { AudioFormat, RealtimeEvents } from "@elevenlabs/elevenlabs-js";

const connection = await client.speechToText.realtime.connect({
    modelId: "scribe_v2_realtime",
    audioFormat: AudioFormat.PCM_16000,
    sampleRate: 16000,
});

connection.on(RealtimeEvents.Transcript, (message) => console.log(message));
connection.sendAudio(chunk);
```

**After:**

```ts
const socket = await client.speechToText.realtime({
    modelId: "scribe_v2_realtime",
    audioFormat: "pcm_16000",
});

socket.on("message", (message) => console.log(message));
socket.on("error", (error) => console.error(error));
await socket.waitForOpen();
socket.sendPublish({ audioBase64: chunk.toString("base64") });
socket.close();
```

Notes:

- `RealtimeConnection`, `RealtimeEvents`, `AudioFormat`, `CommitStrategy`, `AudioOptions`, `UrlOptions` and the related message types are no longer exported from the package root. Message types are generated and exported from the API namespace instead (e.g. `ElevenLabs.ReceiveTranscription`).
- URL-based streaming (the `url` option, which shelled out to ffmpeg) is not part of the generated client. Stream the audio yourself and send chunks with `sendPublish`.
- The generated socket wraps a reconnecting WebSocket; pass `debug: true` to log socket activity.

## New realtime WebSocket clients

Every realtime product now has a generated client with the same shape:

```ts
const tts = await client.textToSpeech.realtime({ voiceId, modelId: "eleven_flash_v2_5" });
const multi = await client.textToSpeechMultiContext.realtime({ voiceId });
const dialogue = await client.textToDialogue.realtime({});
const translate = await client.translate.realtime({});
```

These replace hand-rolling `ws` connections against `wss://api.elevenlabs.io/v1/.../stream-input`.

## Removed endpoints

All endpoints that were marked deprecated in v2 are removed:

Removed | Replacement
-- | --
`client.voices.getAll` | `client.voices.search`
`client.textToVoice.createPreviews` | `client.textToVoice.design`
`client.conversationalAi.addToKnowledgeBase` | `client.agents.knowledgeBase.documents.createFromFile` / `createFromUrl` / `createFromText`
`client.conversationalAi.agents.simulateConversation` (+ `Stream`) | agent-testing endpoints (`client.agents.tests.*`)
`client.conversationalAi.mcpServers.approvalPolicy.update` | `client.agents.mcpServers.update`
`client.usage.get` | `client.workspace.analytics` usage queries
`client.dubbing.transcript.getTranscriptForDub` | `client.dubbing.transcripts.get`
`client.dubbing.resource.*` (entire deprecated resource sub-API) | Dubbing Studio endpoints
`cloudStorageUrl` parameter on `client.speechToText.convert` | `sourceUrl`

## Module format: dual CJS/ESM with an `exports` map

The package now ships both CommonJS and ESM builds with a full `exports` map. `require()` and `import` both work. If you deep-imported internal build paths (e.g. `@elevenlabs/elevenlabs-js/dist/...`), switch to the documented subpath exports (e.g. `@elevenlabs/elevenlabs-js/agents`).

## Serialization: `undefined` fields are no longer sent as `null`

Request-object properties that are explicitly set to `undefined` are now omitted from the JSON body (matching `JSON.stringify` semantics) instead of being serialized as `null`. If you relied on `field: undefined` to clear a server-side value, pass an explicit `null` where the API accepts it.

## Speech Engine: `attach()` takes an options object

`attach` now follows the `ws` library's `{ server, path }` shape:

**Before:**

```ts
engine.attach(httpServer, "/ws", {
    async onTranscript(transcript, signal, session) { /* ... */ },
});

elevenlabs.speechEngine.attach("seng_123", httpServer, "/ws", { /* callbacks */ });
```

**After:**

```ts
engine.attach({
    server: httpServer,
    path: "/ws",
    async onTranscript(transcript, signal, session) { /* ... */ },
});

elevenlabs.speechEngine.attach("seng_123", { server: httpServer, path: "/ws", /* callbacks */ });
```

## Removed deep imports

The unexported `Conversation`, `ClientTools`, `DefaultAudioInterface` classes under `src/api/resources/conversationalAi/conversation/` are deleted. For voice conversations with agents, use [`@elevenlabs/client`](https://www.npmjs.com/package/@elevenlabs/client) (browser/edge) or the ElevenAgents WebSocket API directly.

## Renamed request helper types

Per-endpoint request helper types are renamed verb-first, e.g.:

Old type | New type
-- | --
`AgentsListRequest` | `ListAgentsRequest`
`ConversationsGetRequestFormat` | `GetConversationsRequestFormat`
`SpeechToTextConvertResponse` | `ConvertSpeechToTextResponse`

If a type import breaks, search for the same words in verb-first order.
