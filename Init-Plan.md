# cc-sessions Implementation Plan

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         User runs: cc-sessions                   │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CLI (Node.js + TypeScript)                    │
│  ┌─────────────────┐    ┌──────────────────────────────────┐    │
│  │ Session Finder  │───▶│ Interactive Picker (prompts lib) │    │
│  │ ~/.claude/      │    │ ↑↓ arrows to select session      │    │
│  │ projects/*.jsonl│    └──────────────────────────────────┘    │
│  └─────────────────┘                     │                      │
└──────────────────────────────────────────│──────────────────────┘
                                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              TanStack Start Dev Server (Vite)                    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ API Routes: GET /api/session → returns parsed JSONL     │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ React App (TanStack Router + Query)                     │    │
│  │ - SessionViewer with messages                           │    │
│  │ - TailwindCSS + Ant Design styling                      │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                        Opens in default browser
```

## Project Structure

```
cc-sessions/
├── package.json
├── tsconfig.json
├── vite.config.ts
├── app.config.ts              # TanStack Start config
├── tailwind.config.ts
├── postcss.config.js
├── .prettierrc
├── eslint.config.js
├── src/
│   ├── cli/
│   │   ├── index.ts           # CLI entry point
│   │   ├── sessionFinder.ts   # Find sessions from ~/.claude/projects/
│   │   └── sessionPicker.ts   # Interactive terminal picker
│   ├── lib/
│   │   ├── sessionParser.ts   # Parse JSONL session files
│   │   └── types.ts           # TypeScript types for session data
│   ├── routes/
│   │   ├── __root.tsx         # Root layout
│   │   ├── index.tsx          # Session viewer page
│   │   └── api/
│   │       └── session.ts     # API endpoint for session data
│   ├── components/
│   │   ├── SessionViewer.tsx
│   │   ├── MessageList.tsx
│   │   ├── UserMessage.tsx
│   │   ├── AssistantMessage.tsx
│   │   ├── ThinkingBlock.tsx
│   │   ├── ToolUse.tsx
│   │   └── ToolResult.tsx
│   └── styles/
│       └── app.css            # TailwindCSS imports + custom styles
```

## Tech Stack Details

| Component | Technology |
|-----------|------------|
| CLI | Node.js + TypeScript + `prompts` |
| Web Framework | TanStack Start |
| Routing | TanStack Router |
| Data Fetching | TanStack Query |
| UI Components | Ant Design |
| Styling | TailwindCSS |
| Build Tool | Vite |
| Code Quality | ESLint + Prettier |

## User Flow

1. User runs `cc-sessions` (or `npm run dev` during development)
2. CLI scans `~/.claude/projects/` for `.jsonl` session files
3. Terminal shows interactive list with ↑↓ navigation
4. User selects a session
5. CLI launches TanStack Start dev server with the selected session path
6. Browser opens automatically showing the session in a clean, readable format

## Implementation Steps

1. **Initialize project** - Vite + TypeScript + TanStack Start scaffolding
2. **Configure tooling** - TailwindCSS, Ant Design, ESLint, Prettier
3. **Build CLI** - Session finder + interactive picker using `prompts`
4. **Build parser** - JSONL parsing logic (ported from Python)
5. **Build API** - Server route to serve parsed session data
6. **Build UI** - React components for viewing sessions
7. **Integration** - Wire CLI → Server → Browser flow
