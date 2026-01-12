# cc-sessions Implementation Plan

A TypeScript/React clone of `claude-code-transcripts` with limited scope (local sessions only).

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      User runs: cc-sessions                      │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CLI Package (@cc-sessions/cli)                │
│  ┌─────────────────┐    ┌──────────────────────────────────┐    │
│  │ Session Scanner │───▶│ Interactive Picker (@inquirer)   │    │
│  │ ~/.claude/      │    │ ↑↓ arrows to select session      │    │
│  │ projects/*.jsonl│    └──────────────────────────────────┘    │
│  └─────────────────┘                     │                      │
│                                          │ Sets CC_SESSION_PATH │
│                                          ▼                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ Server Launcher (execa)                                  │    │
│  │ Spawns Vite dev server + opens browser                   │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Web Package (@cc-sessions/web)                │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ TanStack Start Server (Vite)                             │    │
│  │ API Route: GET /api/session → reads CC_SESSION_PATH      │    │
│  └─────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ React App (TanStack Router + Query)                      │    │
│  │ - Fetches parsed session from API                        │    │
│  │ - Renders messages with pagination                       │    │
│  │ - TailwindCSS + Ant Design styling                       │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                        Browser at localhost:3000
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| CLI Framework | Commander |
| Interactive Prompts | @inquirer/prompts |
| Process Management | execa, open |
| Web Framework | TanStack Start |
| Routing | TanStack Router |
| Data Fetching | TanStack Query |
| UI Components | Ant Design |
| Styling | TailwindCSS |
| Build Tool | Vite |
| Code Quality | ESLint + Prettier |
| Language | TypeScript |

## Project Structure (Monorepo)

```
cc-sessions/
├── package.json                    # Workspace root
├── tsconfig.json                   # Shared TypeScript config
├── .eslintrc.js
├── .prettierrc
├── packages/
│   ├── cli/                        # CLI application
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts            # Entry point with Commander
│   │       ├── scanner.ts          # Scan ~/.claude/projects
│   │       ├── picker.ts           # Interactive session picker
│   │       └── server.ts           # Launch Vite + open browser
│   │
│   ├── web/                        # React web application
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── vite.config.ts
│   │   ├── app.config.ts           # TanStack Start config
│   │   ├── tailwind.config.ts
│   │   ├── postcss.config.js
│   │   └── app/
│   │       ├── routes/
│   │       │   ├── __root.tsx      # Root layout
│   │       │   ├── index.tsx       # Session viewer page
│   │       │   └── api/
│   │       │       └── session.ts  # API endpoint
│   │       ├── components/
│   │       │   ├── SessionViewer.tsx
│   │       │   ├── MessageList.tsx
│   │       │   ├── UserMessage.tsx
│   │       │   ├── AssistantMessage.tsx
│   │       │   └── Pagination.tsx
│   │       └── styles/
│   │           └── app.css
│   │
│   └── shared/                     # Shared utilities
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── types.ts            # TypeScript type definitions
│           └── parser.ts           # JSONL session parser
```

## MVP Scope

**Included:**
- CLI with interactive session picker
- Session file scanning from `~/.claude/projects/`
- JSONL parsing
- Basic session viewing in browser
- User/Assistant message rendering
- Pagination (5 prompts per page)
- Basic text and tool use/result display

**Excluded (Future Enhancements):**
- Session statistics (tool counts, commits, duration)
- Special tool rendering (Write, Edit, Bash cards)
- Markdown rendering
- Mobile responsiveness optimization
- Keyboard shortcuts
- Search functionality
- Export to HTML
- GitHub commit links

---

## Phase 1: Project Foundation

### 1.1 Initialize Monorepo

Create root package.json with npm workspaces:

```bash
mkdir cc-sessions && cd cc-sessions
npm init -y
mkdir -p packages/{cli,web,shared}/src
```

**Root package.json:**
```json
{
  "name": "cc-sessions",
  "private": true,
  "workspaces": ["packages/*"],
  "scripts": {
    "dev": "npm run dev -w @cc-sessions/cli",
    "dev:web": "npm run dev -w @cc-sessions/web",
    "build": "npm run build --workspaces",
    "lint": "eslint packages/*/src",
    "format": "prettier --write packages/*/src"
  }
}
```

### 1.2 Configure TypeScript

**Root tsconfig.json:**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

Each package extends root and adds specific settings.

### 1.3 Configure ESLint + Prettier

Install and configure at root level:
```bash
npm install -D eslint prettier @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

**Verification:**
- `npm run lint` runs without errors
- `npm run format` formats all files

---

## Phase 2: Shared Package

### 2.1 Define TypeScript Types

**packages/shared/src/types.ts:**

```typescript
export interface SessionEntry {
  type: 'user' | 'assistant' | 'summary';
  timestamp: string;
  uuid?: string;
  message?: Message;
  sessionId?: string;
  isMeta?: boolean;
  isCompactSummary?: boolean;
}

export interface Message {
  role: 'user' | 'assistant';
  content: string | ContentBlock[];
}

export interface ContentBlock {
  type: 'text' | 'tool_use' | 'tool_result' | 'thinking';
  text?: string;
  thinking?: string;
  name?: string;
  id?: string;
  input?: Record<string, unknown>;
  content?: string | ContentBlock[];
  is_error?: boolean;
}

export interface ParsedSession {
  filePath: string;
  messages: ParsedMessage[];
  totalUserPrompts: number;
}

export interface ParsedMessage {
  type: 'user' | 'assistant';
  timestamp: string;
  content: ContentBlock[];
}

export interface SessionListItem {
  filePath: string;
  summary: string;
  modifiedAt: Date;
  sizeBytes: number;
}
```

### 2.2 Implement JSONL Parser

**packages/shared/src/parser.ts:**

Key functions:
- `parseSessionFile(filePath: string): Promise<ParsedSession>` - Read and parse JSONL
- `extractSummary(filePath: string): Promise<string>` - Get first user message for display
- `normalizeContent(content: string | ContentBlock[]): ContentBlock[]` - Handle both formats

Logic ported from Python:
1. Read file line by line
2. Parse each line as JSON
3. Filter entries with type 'user' or 'assistant'
4. Skip entries where `isMeta: true`
5. Normalize content to always be ContentBlock[]
6. Return structured ParsedSession

**Verification:**
- Unit tests with sample JSONL files
- Handles both old (string content) and new (array content) formats

---

## Phase 3: CLI Package

### 3.1 Set Up CLI Entry Point

**packages/cli/package.json:**
```json
{
  "name": "@cc-sessions/cli",
  "version": "0.1.0",
  "type": "module",
  "bin": {
    "cc-sessions": "./dist/index.js"
  },
  "scripts": {
    "dev": "tsx src/index.ts",
    "build": "tsup src/index.ts --format esm --dts"
  },
  "dependencies": {
    "@cc-sessions/shared": "*",
    "commander": "^12.0.0",
    "@inquirer/prompts": "^7.0.0",
    "execa": "^9.0.0",
    "open": "^10.0.0"
  },
  "devDependencies": {
    "tsx": "^4.0.0",
    "tsup": "^8.0.0"
  }
}
```

**packages/cli/src/index.ts:**
```typescript
#!/usr/bin/env node
import { Command } from 'commander';
import { scanSessions } from './scanner.js';
import { pickSession } from './picker.js';
import { launchServer } from './server.js';

const program = new Command();

program
  .name('cc-sessions')
  .description('View Claude Code sessions in the browser')
  .version('0.1.0');

program
  .command('local', { isDefault: true })
  .description('Select and view a local session')
  .option('-l, --limit <number>', 'Max sessions to show', '20')
  .action(async (options) => {
    const sessions = await scanSessions(parseInt(options.limit));
    if (sessions.length === 0) {
      console.log('No sessions found in ~/.claude/projects');
      return;
    }
    const selected = await pickSession(sessions);
    if (selected) {
      await launchServer(selected.filePath);
    }
  });

program.parse();
```

### 3.2 Implement Session Scanner

**packages/cli/src/scanner.ts:**

Logic:
1. Get path: `~/.claude/projects/`
2. Recursively find all `*.jsonl` files
3. Exclude files starting with `agent-`
4. For each file:
   - Get file stats (mtime, size)
   - Extract summary (first non-meta user message)
   - Skip if summary is "warmup" or empty
5. Sort by modification time (newest first)
6. Return top N results as `SessionListItem[]`

### 3.3 Implement Interactive Picker

**packages/cli/src/picker.ts:**

```typescript
import { select } from '@inquirer/prompts';
import { SessionListItem } from '@cc-sessions/shared';

export async function pickSession(sessions: SessionListItem[]): Promise<SessionListItem | null> {
  const choices = sessions.map(s => ({
    name: formatSessionChoice(s),
    value: s,
    description: s.filePath
  }));

  return select({
    message: 'Select a session to view:',
    choices,
    pageSize: 15
  });
}

function formatSessionChoice(session: SessionListItem): string {
  const date = session.modifiedAt.toLocaleDateString();
  const time = session.modifiedAt.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
  const sizeKB = Math.round(session.sizeBytes / 1024);
  const summary = session.summary.length > 50
    ? session.summary.slice(0, 47) + '...'
    : session.summary;
  return `${date} ${time}  ${sizeKB.toString().padStart(5)} KB  ${summary}`;
}
```

### 3.4 Implement Server Launcher

**packages/cli/src/server.ts:**

```typescript
import { execa } from 'execa';
import open from 'open';
import { resolve } from 'path';

export async function launchServer(sessionPath: string): Promise<void> {
  const webPackagePath = resolve(__dirname, '../../web');

  console.log('Starting server...');

  // Set session path as environment variable
  const serverProcess = execa('npm', ['run', 'dev'], {
    cwd: webPackagePath,
    env: { ...process.env, CC_SESSION_PATH: sessionPath },
    stdio: 'pipe'
  });

  // Wait for server to be ready, then open browser
  serverProcess.stdout?.on('data', (data) => {
    const output = data.toString();
    if (output.includes('localhost:3000')) {
      console.log('Server ready, opening browser...');
      open('http://localhost:3000');
    }
    process.stdout.write(data);
  });

  serverProcess.stderr?.pipe(process.stderr);

  // Keep running until user exits
  await serverProcess;
}
```

**Verification:**
```bash
cd packages/cli
npm run dev
# Should show session list, allow selection, launch browser
```

---

## Phase 4: Web Package Foundation

### 4.1 Initialize TanStack Start

```bash
cd packages/web
npm create @tanstack/start@latest .
```

Select options:
- TypeScript: Yes
- TailwindCSS: Yes (or configure manually)

### 4.2 Configure Vite

**packages/web/vite.config.ts:**
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { TanStackRouterVite } from '@tanstack/router-vite-plugin';

export default defineConfig({
  plugins: [react(), TanStackRouterVite()],
  server: {
    port: 3000
  },
  resolve: {
    alias: {
      '@': '/app',
      '@shared': '../shared/src'
    }
  }
});
```

### 4.3 Set Up TailwindCSS

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

**tailwind.config.ts:**
```typescript
export default {
  content: ['./app/**/*.{ts,tsx}'],
  theme: { extend: {} },
  plugins: [],
  // Disable preflight to avoid Ant Design conflicts
  corePlugins: {
    preflight: false
  }
};
```

**app/styles/app.css:**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### 4.4 Install Ant Design

```bash
npm install antd @ant-design/icons
```

### 4.5 Install TanStack Query

```bash
npm install @tanstack/react-query
```

**Verification:**
```bash
npm run dev
# Should start Vite server on localhost:3000
```

---

## Phase 5: Web App Routes & API

### 5.1 Create Root Layout

**packages/web/app/routes/__root.tsx:**

- Wrap with QueryClientProvider
- Wrap with Ant Design ConfigProvider
- Basic layout with header and content area
- Import global styles

### 5.2 Create Session API Route

**packages/web/app/routes/api/session.ts:**

```typescript
import { json } from '@tanstack/start';
import { parseSessionFile } from '@cc-sessions/shared';

export async function loader() {
  const sessionPath = process.env.CC_SESSION_PATH;

  if (!sessionPath) {
    return json({ error: 'No session path configured' }, { status: 400 });
  }

  try {
    const session = await parseSessionFile(sessionPath);
    return json(session);
  } catch (error) {
    return json({ error: 'Failed to parse session' }, { status: 500 });
  }
}
```

### 5.3 Create Session Viewer Page

**packages/web/app/routes/index.tsx:**

- Use TanStack Query to fetch `/api/session`
- Show loading state
- Show error state if fetch fails
- Render SessionViewer component with parsed data

**Verification:**
- Set `CC_SESSION_PATH` to a valid JSONL file
- Run `npm run dev`
- Browser shows session data or appropriate error

---

## Phase 6: UI Components

### 6.1 SessionViewer Component

**packages/web/app/components/SessionViewer.tsx:**

Props: `{ session: ParsedSession }`

Responsibilities:
- Manage current page state
- Calculate paginated messages (5 user prompts per page)
- Render MessageList with current page messages
- Render Pagination controls

### 6.2 MessageList Component

**packages/web/app/components/MessageList.tsx:**

Props: `{ messages: ParsedMessage[] }`

Responsibilities:
- Map messages to UserMessage or AssistantMessage components
- Apply appropriate spacing

### 6.3 UserMessage Component

**packages/web/app/components/UserMessage.tsx:**

Props: `{ message: ParsedMessage }`

Responsibilities:
- Render with distinct styling (e.g., blue left border)
- Show timestamp
- Render content blocks (text, tool_result)

### 6.4 AssistantMessage Component

**packages/web/app/components/AssistantMessage.tsx:**

Props: `{ message: ParsedMessage }`

Responsibilities:
- Render with distinct styling (e.g., gray left border)
- Show timestamp
- Render content blocks:
  - `text` → plain text (MVP: no markdown)
  - `thinking` → collapsible thinking block
  - `tool_use` → tool name + collapsible input
  - `tool_result` → collapsible result content

### 6.5 Pagination Component

**packages/web/app/components/Pagination.tsx:**

Props: `{ current: number, total: number, onChange: (page: number) => void }`

Responsibilities:
- Use Ant Design Pagination or custom implementation
- Show page numbers
- Handle page changes

**Verification:**
- Navigate through pages
- Verify 5 user prompts per page
- Check all message types render

---

## Phase 7: Integration & Testing

### 7.1 Wire Everything Together

1. Build shared package: `npm run build -w @cc-sessions/shared`
2. Build CLI package: `npm run build -w @cc-sessions/cli`
3. Test full flow:
   ```bash
   npm run dev
   # Select a session
   # Verify browser opens with session content
   ```

### 7.2 Manual Testing Checklist

- [ ] `cc-sessions` shows list of sessions from `~/.claude/projects/`
- [ ] Arrow keys navigate the session list
- [ ] Enter selects a session
- [ ] Browser opens at localhost:3000
- [ ] Session content loads and displays
- [ ] User messages have distinct styling
- [ ] Assistant messages have distinct styling
- [ ] Tool uses show tool name and input
- [ ] Tool results show content
- [ ] Thinking blocks are collapsible
- [ ] Pagination shows correct page count
- [ ] Page navigation works
- [ ] 5 user prompts shown per page

### 7.3 Error Handling

- Handle missing `~/.claude/projects/` directory
- Handle empty sessions directory
- Handle malformed JSONL files
- Handle server startup failures
- Show user-friendly error messages

---

## Success Criteria

- [ ] Running `cc-sessions` shows interactive terminal picker
- [ ] Selecting a session launches browser with session view
- [ ] Session displays with pagination (5 prompts/page)
- [ ] User and Assistant messages render with distinct styling
- [ ] Tool use and tool result blocks are visible
- [ ] Page navigation works correctly

---

## Future Enhancements (Post-MVP)

- Session statistics (tool counts, commits, duration)
- Special tool rendering (Write/Edit/Bash with syntax highlighting)
- Markdown rendering for text content
- Mobile responsiveness
- Keyboard shortcuts (arrow keys for pagination)
- Search across sessions
- Export to static HTML
- GitHub commit links
- Dark mode
- Session comparison view
