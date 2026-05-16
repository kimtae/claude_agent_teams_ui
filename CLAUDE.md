# Claude Agent Teams UI

A new approach to task management with AI agent teams. Assemble agent teams with different roles that work autonomously in parallel, communicate with each other, create and manage their own tasks, review code, and collaborate across teams. You manage everything through a kanban board — like a CTO with an AI engineering team.

Key capabilities:
- **Agent Teams** — create teams with roles, agents work autonomously in parallel
- **Cross-team communication** — agents message each other within and across teams
- **Kanban board** — tasks change status in real-time as agents work
- **Code review** — diff view per task (accept/reject/comment), similar to Cursor
- **Solo mode** — single agent with self-managed tasks, expandable to full team
- **Live process section** — see running agents, open URLs in browser
- **Direct messaging** — send messages to any agent, comment on tasks, add quick actions on kanban cards
- **Deep session analysis** — bash commands, reasoning, subprocesses breakdown
- **Context monitoring** — token usage by category (CLAUDE.md, tool outputs, thinking, team coordination)
- **Built-in code editor** — edit files with Git support without leaving the app
- **MCP integration** — built-in mcp-server for external tools and agent plugins
- **Extensions system** — manage MCP servers, plugins, skills, and API keys from the UI
- **Scheduled tasks** — run agents on a schedule with cron-like configuration
- **SSH filesystem** — connect to remote machines via SSH for file browsing and editing
- **Post-compact context recovery** — restores team-management instructions after context compaction
- **Notification system** — alerts on task completion, agent attention needed, errors
- **Zero-setup onboarding** — built-in Claude Code installation and authentication
- **Standalone mode** — HTTP server deployment option (non-Electron)

100% free, open source. No API keys. No configuration. Runs entirely locally.

## Tech Stack

Electron 40.3.0, React 18.3.1, TypeScript 5.9.3, Tailwind CSS 3.4.1, Zustand 4.5.0

**Additional key libraries**: CodeMirror 6.x (code editor), Tiptap 3.x (rich text), xterm 6.x (terminal), Mermaid 11.x (diagrams), node-pty (terminal subprocess), ssh2 + ssh-config (SSH filesystem), Fastify (HTTP server in standalone mode), Sentry (error tracking)

**Build tooling**: electron-vite 2.3.0, Vite 5.4.2, electron-builder 25.1.8, Vitest 3.1.4

## Commands
Always use pnpm (not npm/yarn) for this project.
Do NOT run `pnpm lint:fix` unless the user explicitly asks for it — it interferes with agents running in parallel.
When running build/typecheck/test commands, pipe through `tail -20` to avoid flooding the context window (e.g. `pnpm typecheck 2>&1 | tail -20`).

- `pnpm install` - Install dependencies
- `pnpm dev` - Dev server with hot reload
- `pnpm build` - Production build
- `pnpm typecheck` - Type checking
- `pnpm lint:fix` - Lint and auto-fix
- `pnpm format` - Format code
- `pnpm test` - Run all vitest tests
- `pnpm test:watch` - Watch mode
- `pnpm test:coverage` - Coverage report
- `pnpm test:coverage:critical` - Critical path coverage
- `pnpm test:chunks` - Chunk building tests
- `pnpm test:semantic` - Semantic step extraction tests
- `pnpm test:noise` - Noise filtering tests
- `pnpm test:task-filtering` - Task tool filtering tests
- `pnpm check` - Full quality gate (types + lint + test + build)
- `pnpm fix` - Lint fix + format
- `pnpm quality` - Full check + format check + knip

## Git commits
Use normal, human-readable messages. Do not add tool-attribution trailers (for example `Made-with: …`) to commit messages.

## Path Aliases
Use path aliases for imports:
- `@main/*` → `src/main/*`
- `@renderer/*` → `src/renderer/*`
- `@shared/*` → `src/shared/*`
- `@preload/*` → `src/preload/*`

## Data Sources
~/.claude/projects/{encoded-path}/*.jsonl - Session files
~/.claude/todos/{sessionId}.json - Todo data

Path encoding: `/Users/name/project` → `-Users-name-project`

## Source Tree

```
src/
├── main/               # Electron main process
│   ├── index.ts        # Entry point (app lifecycle, IPC setup)
│   ├── standalone.ts   # HTTP server entry (non-Electron mode)
│   ├── ipc/            # 27 IPC handler modules
│   ├── services/       # Domain services (10 subdirs, ~98 files)
│   │   ├── analysis/   # Chunk building, semantic step extraction
│   │   ├── discovery/  # Project/session scanning and search
│   │   ├── editor/     # File ops, git status, conflict detection
│   │   ├── error/      # Error detection and trigger matching
│   │   ├── extensions/ # MCP, plugins, skills, API keys (24 files)
│   │   ├── infrastructure/ # CliInstaller, Config, FileWatcher, SSH, HTTP, Notifications (18 files)
│   │   ├── parsing/    # Session/message parsing, CLAUDE.md reading
│   │   ├── schedule/   # Scheduled task execution
│   │   └── team/       # Core team management (42 files)
│   ├── http/           # Fastify HTTP API routes (13 files)
│   ├── utils/          # Main-process utilities (24 files)
│   ├── types/          # Main-process domain types
│   ├── constants/      # messageTags, worktreePatterns
│   └── workers/        # Worker threads (team-fs-worker.ts)
│
├── renderer/           # React renderer process
│   ├── App.tsx         # React root
│   ├── components/     # UI components (~384 files, 14 categories)
│   │   ├── chat/       # Chat/conversation UI (64 files)
│   │   ├── team/       # Team management UI (154 files — largest category)
│   │   ├── extensions/ # MCP/plugin/skill/apikey UI (25 files)
│   │   ├── settings/   # Settings UI (39 files)
│   │   ├── layout/     # App frame, tabs, panes, sidebar (17 files)
│   │   ├── ui/         # Radix UI + custom primitives (33 files)
│   │   ├── sidebar/    # Session list, task list, filters (8 files)
│   │   ├── common/     # ErrorBoundary, ConfirmDialog, overlays (18 files)
│   │   ├── dashboard/  # Home screen with active team indicators (3 files)
│   │   ├── notifications/ # Notification view (2 files)
│   │   ├── report/     # Session analysis report (15 files)
│   │   ├── schedules/  # Schedule view (1 file)
│   │   ├── search/     # Search UI (2 files)
│   │   └── terminal/   # xterm terminal emulation (3 files)
│   ├── store/          # Zustand state (index, types, 22 slices, utils)
│   ├── hooks/          # React hooks (44 files)
│   ├── utils/          # Renderer utilities (62 files)
│   ├── services/       # Renderer-side services (storage, layout)
│   ├── types/          # Renderer type definitions (11 files)
│   ├── contexts/       # React contexts (TabUIContext)
│   ├── constants/      # cssVariables, layout, teamColors, teamRoles
│   ├── lib/            # utils.ts (Tailwind className helpers)
│   └── api/            # HTTP client for standalone mode
│
├── shared/             # Shared between main and renderer
│   ├── types/          # Shared type definitions (includes extensions/)
│   ├── utils/          # Shared utilities (25 files)
│   └── constants/      # Shared constants (11 files)
│
└── preload/            # Electron preload script + IPC channel names
```

## Critical Concepts

### isMeta Flag
- `isMeta: false` = Real user message (creates new chunks)
- `isMeta: true` = Internal message (tool results, system-generated)

### Chunk Structure
Independent chunk types for timeline visualization:
- **UserChunk**: Single user message with metrics
- **AIChunk**: All assistant responses with tool executions and spawned subagents
- **SystemChunk**: Command output/system messages
- **CompactChunk**: System metadata/structural messages

Each chunk has: timestamp, duration, metrics (tokens, cost, tools)

### Task/Subagent Filtering
Task tool_use blocks are filtered when subagent exists.
Keep orphaned Task calls (no matching subagent) for visibility.

### Agent Teams
Claude Code's "Orchestrate Teams" feature: multiple sessions coordinate as a team.
Official docs: https://code.claude.com/docs/en/agent-teams

#### Message Delivery Architecture
- **Lead** reads ONLY stdin (stream-json). Messages to lead must go through `relayLeadInboxMessages()` which converts inbox entries to stdin.
- **Teammates** are independent CLI processes. Claude Code runtime monitors each teammate's inbox file and delivers messages between turns. No relay through lead needed.
- **User → Teammate DM**: UI writes to `inboxes/{member}.json` with `from: "user"`. Teammate reads it directly.
- **Teammate → User response**: Teammate writes to `inboxes/user.json`. UI reads all inbox files including `user.json` via `TeamInboxReader`.
- **`relayMemberInboxMessages` is DISABLED** for teammate DMs (commented out in `teams.ts` and `index.ts`). It caused bugs: lead responding instead of teammate, duplicate messages, relay loops. Code preserved but not called.
- **`relayLeadInboxMessages` is ACTIVE** — lead needs it because lead reads stdin, not inbox files.
- Messages in `user.json` may lack `messageId` — `TeamInboxReader` generates deterministic IDs via sha256(from+timestamp+text).
- See `docs/team-management/research-messaging.md` for full architecture details.

#### Team Protocol Details
- **Process.team?** `{ teamName, memberName, memberColor }` — enriched by SubagentResolver from Task call inputs and `teammate_spawned` tool results
- **Teammate messages** arrive as `<teammate-message teammate_id="..." color="..." summary="...">content</teammate-message>` in user messages (isMeta: false). Detected by `isParsedTeammateMessage()` — excluded from UserChunks, rendered as `TeammateMessageItem` cards
- **Session ongoing detection** treats `SendMessage` shutdown_response (approve: true) and its tool_result as ending events, not ongoing activity
- **Display summary** counts distinct teammates (by name) separately from regular subagents
- **Team tools**: TeamCreate, TaskCreate, TaskUpdate, TaskList, TaskGet, SendMessage, TeamDelete — have readable summaries in `toolSummaryHelpers.ts`
- **Duplicate deduplication**: SendMessage captures from CLI and UI are content-deduplicated to prevent double entries
- **Lead alias merging**: "lead" alias is merged into "team-lead" during member resolution (`TeamMemberResolver`)

### Structured Task References
- **TaskRef**: `{ taskId, displayId, teamName }` — shared typed reference used to persist task mentions across UI and storage
- **Persisted optional fields**: `InboxMessage.taskRefs`, `TaskComment.taskRefs`, `TeamTask.descriptionTaskRefs`, `TeamTask.promptTaskRefs`
- **Request surfaces**: `SendMessageRequest.taskRefs`, `AddTaskCommentRequest.taskRefs`, `CreateTaskRequest.descriptionTaskRefs`, `CreateTaskRequest.promptTaskRefs`, `UpdateKanbanPatch` `request_changes.taskRefs`
- **Renderer flow**: task-aware inputs use `useTaskSuggestions()` with `taskReferenceUtils.ts` to extract refs from text; encoded zero-width metadata preserves exact task identity while keeping visible text readable
- **Main/IPC flow**: `src/main/ipc/teams.ts` and `src/main/ipc/crossTeam.ts` validate structured refs before `TeamDataService`, inbox stores, task stores, and readers persist/rehydrate them
- **Rendering/navigation**: `linkifyTaskIdsInMarkdown()` and `parseTaskLinkHref()` turn persisted refs into stable `task://` links across messages, comments, task descriptions, and activity items

### Visible Context Tracking
Tracks what consumes tokens in Claude's context window across 6 categories (discriminated union on `category` field):

| Category | Type | Source |
|----------|------|--------|
| `claude-md` | `ClaudeMdContextInjection` | CLAUDE.md files (global, project, directory) |
| `mentioned-file` | `MentionedFileInjection` | User @-mentioned files |
| `tool-output` | `ToolOutputInjection` | Tool execution results (Read, Bash, etc.) |
| `thinking-text` | `ThinkingTextInjection` | Extended thinking + text output tokens |
| `team-coordination` | `TeamCoordinationInjection` | Team tools (SendMessage, TaskCreate, etc.) |
| `user-message` | `UserMessageInjection` | User prompt text per turn |

- **Types**: `src/renderer/types/contextInjection.ts` — `ContextInjection` union, `ContextStats`, `TokensByCategory`
- **Tracker**: `src/renderer/utils/contextTracker.ts` — `computeContextStats()`, `processSessionContextWithPhases()`
- **Context Phases**: Compaction events reset accumulated injections, tracked via `ContextPhaseInfo`
- **Display surfaces**: `ContextBadge` (per-turn popover), `TokenUsageDisplay` (hover breakdown), `SessionContextPanel` (full panel)

### Extensions System
Manages four extension types from a unified UI (`ExtensionStoreView`):

| Type | Service | UI path |
|------|---------|---------|
| MCP servers | `McpInstallService`, `McpCatalogAggregator` | `components/extensions/mcp/` |
| Plugins | `PluginInstallService`, `PluginCatalogService` | `components/extensions/plugins/` |
| Skills | `SkillScanner`, `SkillsMutationService` | `components/extensions/skills/` |
| API keys | `ApiKeyService` | `components/extensions/apikeys/` |

- **Catalogs**: aggregated from `OfficialMcpRegistryService` + `GlamaMcpEnrichmentService`
- **Health diagnostics**: `McpHealthDiagnosticsService` reports server status per session
- **Skills**: parsed from `.claude/commands/*.md` files via `SkillMetadataParser`; import/export via `SkillImportService`

### Scheduled Tasks
- **Service**: `SchedulerService` → `ScheduledTaskExecutor` → `JsonScheduleRepository`
- **Storage**: JSON files managed by `JsonScheduleRepository`
- **UI**: `SchedulesView` + team-specific `schedule/` components
- **IPC**: `src/main/ipc/schedule.ts`
- **Shared types**: `src/shared/types/schedule.ts`

### SSH Filesystem
- **Abstract layer**: `FileSystemProvider` in `infrastructure/` — `LocalFileSystemProvider` and `SshFileSystemProvider` implement it
- **Connection management**: `SshConnectionManager` + `SshConfigParser` (reads `~/.ssh/config`)
- **IPC**: `src/main/ipc/ssh.ts`
- **UI**: settings section for SSH connection configuration

### Standalone / HTTP Mode
- **Entry**: `src/main/standalone.ts` — starts a Fastify server instead of an Electron window
- **Routes**: `src/main/http/` (13 route files: config, events, notifications, projects, search, sessions, ssh, subagents, teams, updater, utility, validation)
- **Renderer API client**: `src/renderer/api/httpClient.ts` — used when `window.electron` is absent

### Worker Threads
- **`team-fs-worker.ts`**: offloads blocking team filesystem operations (inbox reads/writes, task state) to a Node.js worker thread via `TeamFsWorkerClient`
- Prevents blocking the main Electron event loop during heavy I/O

## State Management (Zustand)

22 slices in `src/renderer/store/slices/`:

| Slice | Responsibility |
|-------|---------------|
| `sessionSlice` | Project/session list and selection |
| `sessionDetailSlice` | Parsed session content (chunks, messages) |
| `subagentSlice` | Subagent process tracking |
| `teamSlice` | Team state, members, tasks, kanban |
| `conversationSlice` | Active conversation view |
| `tabSlice` | Tab data and ordering |
| `tabUISlice` | Tab UI state (active, pinned) |
| `paneSlice` | Pane split/resize layout |
| `uiSlice` | Global UI flags |
| `notificationSlice` | In-app notifications |
| `configSlice` | User configuration |
| `connectionSlice` | IPC connection status |
| `contextSlice` | Visible context tracking |
| `projectSlice` | Project metadata |
| `repositorySlice` | Git repository info |
| `changeReviewSlice` | Code review state |
| `cliInstallerSlice` | CLI install/auth status |
| `editorSlice` | Built-in editor state |
| `scheduleSlice` | Scheduled tasks |
| `extensionsSlice` | Extensions (MCP/plugins/skills/apikeys) |
| `updateSlice` | App update status |

## IPC Architecture

27 handler modules in `src/main/ipc/`:
`cliInstaller`, `config`, `context`, `crossTeam`, `editor`, `extensions`, `handlers`, `httpServer`, `notifications`, `projects`, `rendererLogs`, `review`, `schedule`, `search`, `sessions`, `skills`, `ssh`, `subagents`, `teams`, `terminal`, `updater`, `utility`, `validation`, `window`, `guards`

IPC channel names are defined in `src/preload/constants/ipcChannels.ts` and exposed to renderer via `src/preload/index.ts`.

## Error Handling
- Main: try/catch, console.error, return safe defaults
- Renderer: error state in Zustand store
- IPC: parameter validation, graceful degradation
- Sentry: integrated in both `src/main/sentry.ts` and `src/renderer/sentry.ts`; `sentryConfig.ts` in shared

## Performance
- **UV_THREADPOOL_SIZE=24**: Set at build time to prevent Windows event loop deadlock with native modules
- **LRU Cache**: Avoid re-parsing large JSONL files
- **Streaming JSONL**: Line-by-line processing
- **Virtual Scrolling**: For large session/message lists
- **Debounced File Watching**: 100ms debounce
- **Worker Thread**: team-fs-worker.ts for blocking team I/O
- **Content deduplication**: SendMessage entries are deduplicated by content hash
- **IPC status cache**: `cliInstaller:getStatus` caches for 5s (`STATUS_CACHE_TTL_MS`)

## Troubleshooting

### Build Issues
```bash
rm -rf dist dist-electron node_modules
pnpm install
pnpm build
```

### Type Errors
```bash
pnpm typecheck
```

### Test Failures
Check for changes in message parsing or chunk building logic.

### Packaged app: CLI / "Not logged in"
Each successful run of **`CliInstallerService.getStatus()`** tries to append one NDJSON line to **`claude-cli-auth-diag.ndjson`** (field **`diagFile`**: full path). Typical location: Electron **`app.getPath('logs')`** — on macOS often `~/Library/Logs/<product name>/` (exact folder is OS- and build-specific). If the file exceeds **512 KiB**, it is **truncated to empty** before the next append (avoids unbounded growth). **No line is written** if the app is not under Electron, log dir cannot be resolved, or disk write fails. **IPC** (`cliInstaller:getStatus`) **dedupes** work for **5s** (`STATUS_CACHE_TTL_MS` in `src/main/ipc/cliInstaller.ts`), so rapid UI polls do **not** each trigger a new file append.

## TypeScript Conventions

### Naming
| Category | Convention | Example |
|----------|------------|---------|
| Services/Components | PascalCase | `ProjectScanner.ts` |
| Utilities | camelCase | `pathDecoder.ts` |
| Constants | UPPER_SNAKE_CASE | `PARALLEL_WINDOW_MS` |
| Type Guards | isXxx | `isParsedRealUserMessage()` |
| Builders | buildXxx | `buildChunks()` |
| Getters | getXxx | `getResponses()` |

### Type Guards
```typescript
// Message type guards (src/main/types/messages.ts)
isParsedRealUserMessage(msg)      // isMeta: false, string content
isParsedInternalUserMessage(msg)  // isMeta: true, array content
isAssistantMessage(msg)           // type: "assistant"

// Chunk type guards
isUserChunk(chunk)          // type: "user"
isAIChunk(chunk)            // type: "ai"
isSystemChunk(chunk)        // type: "system"
isCompactChunk(chunk)       // type: "compact"

// Context injection type guards (component-scoped in ContextBadge.tsx, not exported)
isClaudeMdInjection(inj)          // category: "claude-md"
isMentionedFileInjection(inj)     // category: "mentioned-file"
isToolOutputInjection(inj)        // category: "tool-output"
isThinkingTextInjection(inj)      // category: "thinking-text"
isTeamCoordinationInjection(inj)  // category: "team-coordination"
isUserMessageInjection(inj)       // category: "user-message"
```

### Barrel Exports
`src/main/services/` and its domain subdirectories have barrel exports via index.ts:
```typescript
// Preferred
import { ChunkBuilder, ProjectScanner } from './services';
// Also valid
import { ChunkBuilder } from './services/analysis';
```
Note: renderer utils/hooks/types do NOT have barrel exports — import directly from files.

### Import Order
1. External packages
2. Path aliases (@main, @renderer, @shared)
3. Relative imports

### Storage And Persistence
- New persistence flows should depend on small repository/storage abstractions, not directly on `localStorage`, `IndexedDB`, Electron APIs, or JSON files from UI components/hooks.
- Keep persistence concerns split by responsibility: schema/normalization, repository interface, concrete storage implementation, and UI adapter logic should live in separate modules.
- Prefer designs where the high-level feature code can swap local browser/Electron storage for a server-backed implementation without rewriting the rendering layer.
- Reuse generic persistence/layout infrastructure when adding new draggable/resizable surfaces instead of copying feature-specific storage code. Layout persistence lives in `src/renderer/services/layout-system/`.
