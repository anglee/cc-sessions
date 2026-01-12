# Implementation Plan: cc-sessions

## Overview

Build `cc-sessions`, a TypeScript/React clone of `claude-code-transcripts` that:
- Provides a CLI with terminal-based interactive session picker
- Launches a local dev server to display sessions in the browser
- Reads Claude Code session files from `~/.claude/projects/*.jsonl`
- Displays sessions with pagination, tool usage stats, and commit detection

## Tech Stack

- **CLI**: Node.js, TypeScript, Commander, @inquirer/prompts, execa
- **Web**: Vite, React, Tanstack Start/Query/Router, TailwindCSS, Ant Design
- **Architecture**: Monorepo with npm workspaces

## Project Structure

```
cc-sessions/
├── package.json                    # Workspace root
├── packages/
│   ├── cli/                        # CLI application
│   │   ├── src/
│   │   │   ├── index.ts           # Entry point, command handler
│   │   │   ├── scanner.ts         # Scan ~/.claude/projects
│   │   │   ├── picker.ts          # Interactive terminal UI
│   │   │   └── server.ts          # Launch Vite dev server
│   │   └── package.json
│   │
│   ├── web/                        # React web application
│   │   ├── app/
│   │   │   ├── routes/            # Tanstack Start routing
│   │   │   │   ├── __root.tsx     # Root layout
│   │   │   │   ├── index.tsx      # Home page
│   │   │   │   └── session.$sessionId.tsx  # Session viewer
│   │   │   ├── components/        # React components
│   │   │   │   ├── SessionViewer.tsx
│   │   │   │   ├── MessageList.tsx
│   │   │   │   ├── MessageItem.tsx
│   │   │   │   ├── ToolUseCard.tsx
│   │   │   │   ├── ToolResultCard.tsx
│   │   │   │   ├── Pagination.tsx
│   │   │   │   └── SessionStats.tsx
│   │   │   ├── api/               # API routes (server-side)
│   │   │   │   └── session.ts     # Serve session data
│   │   │   └── contexts/
│   │   │       └── SessionContext.tsx
│   │   ├── vite.config.ts
│   │   └── package.json
│   │
│   └── shared/                     # Shared utilities
│       ├── src/
│       │   ├── types/
│       │   │   ├── session.ts     # Session type definitions
│       │   │   └── message.ts     # Message type definitions
│       │   ├── parser/
│       │   │   ├── jsonl.ts       # JSONL reader
│       │   │   ├── session.ts     # Session parser
│       │   │   └── stats.ts       # Statistics calculator
│       │   └── utils/
│       │       └── pagination.ts
│       └── package.json
```

## Key Architectural Decisions

### 1. Monorepo with Workspaces
- Enables code sharing between CLI and web app
- Shared package contains parsing logic used by both
- Single version control and dependency management

### 2. Data Flow: CLI → Web App
```
1. CLI scans ~/.claude/projects/*.jsonl
2. User selects session via terminal picker
3. CLI passes session file path via environment variable
4. CLI launches Vite dev server
5. Web app API route reads JSONL file (server-side)
6. Browser fetches parsed session data from API
7. React components render session with pagination
```

### 3. Session Parsing
Port Python parsing logic to TypeScript:
- Read JSONL line by line
- Parse each line as JSON (type: user/assistant)
- Extract metadata (sessionId, timestamp, slug)
- Normalize content (string vs array format)
- Calculate stats (tool usage, commits, duration)

### 4. UI Components
- **Ant Design**: Pre-built components (Card, Pagination, Collapse, Tag)
- **TailwindCSS**: Utility classes for layout and spacing
- **Tanstack Query**: Data fetching and caching
- **React Context**: UI state (current page, filters)

### 5. Pagination Strategy
Match original tool: 5 user prompts per page
- Count user messages only for pagination
- Include associated assistant responses on same page
- Show tool uses, tool results, and thinking blocks

## Implementation Steps

### Phase 1: Foundation Setup (Critical)

1. **Initialize monorepo**
   ```bash
   npm init -y
   mkdir -p packages/{cli,web,shared}/src
   ```

2. **Configure workspaces in root package.json**
   ```json
   {
     "workspaces": ["packages/*"],
     "scripts": {
       "dev:cli": "npm run dev -w @cc-sessions/cli",
       "dev:web": "npm run dev -w @cc-sessions/web",
       "build": "npm run build --workspaces"
     }
   }
   ```

3. **Set up TypeScript configs**
   - Root: tsconfig.json with shared compiler options
   - Each package: extends root config, adds package-specific settings

4. **Configure ESLint and Prettier**

### Phase 2: Shared Package (Critical)

5. **Define TypeScript types** (`packages/shared/src/types/`)
   ```typescript
   // session.ts
   export interface SessionEntry {
     type: 'user' | 'assistant';
     timestamp: string;
     uuid: string;
     message?: Message;
     sessionId?: string;
     slug?: string;
   }

   export interface Message {
     role: 'user' | 'assistant';
     content: string | ContentBlock[];
   }

   export interface ContentBlock {
     type: 'text' | 'tool_use' | 'tool_result' | 'thinking';
     text?: string;
     name?: string;
     input?: any;
     content?: any;
   }

   export interface ParsedSession {
     metadata: SessionMetadata;
     messages: ConversationMessage[];
     stats: SessionStats;
   }
   ```

6. **Implement JSONL parser** (`packages/shared/src/parser/session.ts`)
   - Read file content and split by newlines
   - Parse each line as JSON
   - Filter valid entries (type: user/assistant)
   - Extract metadata from first user message
   - Group messages into conversations
   - Calculate statistics (tool counts, commits, duration)

### Phase 3: CLI Implementation (Critical)

7. **Set up CLI with Commander** (`packages/cli/src/index.ts`)
   ```typescript
   import { Command } from 'commander';
   const program = new Command();
   program
     .name('cc-sessions')
     .command('local', { isDefault: true })
     .action(async () => { /* ... */ });
   ```

8. **Implement session scanner** (`packages/cli/src/scanner.ts`)
   - Read `~/.claude/projects/` directory
   - Find all *.jsonl files (exclude agent-*.jsonl)
   - Parse summary from first user message
   - Get file stats (mtime, size)
   - Sort by modification time (newest first)
   - Return top N sessions

9. **Create interactive picker** (`packages/cli/src/picker.ts`)
   - Use `@inquirer/prompts` select()
   - Format choices: "[slug] first prompt... (project path)"
   - Show descriptions with message count and date
   - Return selected session

10. **Build server launcher** (`packages/cli/src/server.ts`)
    - Set environment variable with session file path
    - Use `execa` to run `npm run dev` in web package
    - Wait for server to be ready (poll localhost:3000)
    - Use `open` package to launch browser
    - Keep process running

11. **Configure CLI as executable**
    - package.json: `"bin": {"cc-sessions": "./dist/index.js"}`
    - Build with tsup for ESM output
    - Add shebang: `#!/usr/bin/env node`

### Phase 4: Web App Foundation

12. **Initialize Vite + Tanstack Start**
    ```bash
    cd packages/web
    npm create @tanstack/start@latest
    ```

13. **Configure Vite** (`packages/web/vite.config.ts`)
    - Add React plugin
    - Add Tanstack Router plugin
    - Configure aliases (@/, @shared/)
    - Set port to 3000

14. **Set up TailwindCSS**
    ```bash
    npm install -D tailwindcss postcss autoprefixer
    npx tailwindcss init -p
    ```
    - Configure content paths in tailwind.config.js
    - Disable preflight to avoid Ant Design conflicts
    - Import in main CSS file

15. **Install Ant Design**
    ```bash
    npm install antd @ant-design/icons
    ```
    - Wrap app with ConfigProvider
    - Configure theme if needed

16. **Install Tanstack Query**
    ```bash
    npm install @tanstack/react-query
    ```
    - Create QueryClient
    - Wrap app with QueryClientProvider

### Phase 5: Web App Routing

17. **Create root layout** (`packages/web/app/routes/__root.tsx`)
    - Ant Design Layout component
    - Header with title
    - Content area with Outlet
    - Apply global styles

18. **Create home page** (`packages/web/app/routes/index.tsx`)
    - Simple landing page
    - Instructions to use CLI

19. **Create session route** (`packages/web/app/routes/session.$sessionId.tsx`)
    - Use Route.useParams() to get sessionId
    - Use Tanstack Query to fetch session data
    - Render SessionViewer component
    - Show loading state

### Phase 6: API Routes

20. **Create session API route** (`packages/web/app/api/session.ts`)
    ```typescript
    // Server-side route that reads JSONL file
    export async function GET(request: Request) {
      const sessionPath = process.env.CC_SESSION_PATH;
      const content = await readFile(sessionPath, 'utf-8');
      const parsed = parseSession(content);
      return Response.json(parsed);
    }
    ```

### Phase 7: UI Components

21. **SessionContext** (`packages/web/app/contexts/SessionContext.tsx`)
    - Current page state
    - Messages per page (5)
    - Show/hide filters
    - Provide via Context API

22. **SessionViewer** (`packages/web/app/components/SessionViewer.tsx`)
    - Container component
    - Wrap with SessionProvider
    - Render SessionStats, MessageList, Pagination

23. **SessionStats** (`packages/web/app/components/SessionStats.tsx`)
    - Ant Design Card with Row/Col
    - Statistics: total messages, duration, tool count, commits
    - Display tool usage as Tags

24. **MessageList** (`packages/web/app/components/MessageList.tsx`)
    - Get current page from context
    - Calculate which user messages to show (5 per page)
    - Include associated assistant messages
    - Map to MessageItem components

25. **MessageItem** (`packages/web/app/components/MessageItem.tsx`)
    - Ant Design Card
    - Header: icon (user/assistant), timestamp
    - Body: render content blocks
    - Different background colors: blue for user, gray for assistant
    - Render tool uses and tool results

26. **ToolUseCard** (`packages/web/app/components/ToolUseCard.tsx`)
    - Purple card (bg-purple-50)
    - Tool name as Tag
    - Collapsible input parameters (JSON)

27. **ToolResultCard** (`packages/web/app/components/ToolResultCard.tsx`)
    - Green card for success, red for errors
    - Truncatable content (show more/less)
    - Special rendering for commits (orange cards)

28. **Pagination** (`packages/web/app/components/Pagination.tsx`)
    - Ant Design Pagination component
    - Current page from context
    - Total based on user message count
    - 5 messages per page
    - Show quick jumper

### Phase 8: Polish and Testing

29. **Add markdown rendering**
    - Install react-markdown
    - Render text blocks as markdown
    - Apply syntax highlighting for code blocks

30. **Add timestamp formatting**
    - Format ISO timestamps to relative time
    - "Today at 3:45 PM", "Yesterday", "3 days ago"

31. **Add keyboard shortcuts**
    - Left/Right arrow for pagination
    - Escape to close modals
    - Use useEffect with event listeners

32. **Error handling**
    - Try/catch in API routes
    - Error boundaries in React
    - Friendly error messages

33. **Add loading states**
    - Ant Design Spin component
    - Skeleton loading for cards
    - Progress indicators

34. **Mobile responsiveness**
    - Test on small screens
    - Adjust Ant Design breakpoints
    - Responsive TailwindCSS classes

35. **Write README**
    - Installation instructions
    - Usage examples
    - Development guide
    - Architecture overview

## Critical Files to Create/Modify

### Shared Package (Foundation)
1. `packages/shared/src/types/session.ts` - Type definitions
2. `packages/shared/src/parser/session.ts` - JSONL parser

### CLI Package (User Entry Point)
3. `packages/cli/src/index.ts` - CLI entry point
4. `packages/cli/src/scanner.ts` - Session discovery
5. `packages/cli/src/picker.ts` - Interactive UI
6. `packages/cli/src/server.ts` - Server launcher

### Web Package (Display)
7. `packages/web/vite.config.ts` - Vite configuration
8. `packages/web/app/routes/__root.tsx` - Root layout
9. `packages/web/app/routes/session.$sessionId.tsx` - Session viewer route
10. `packages/web/app/api/session.ts` - API endpoint for session data
11. `packages/web/app/components/SessionViewer.tsx` - Main container
12. `packages/web/app/components/MessageList.tsx` - Message display with pagination

## Verification Steps

### 1. Test CLI Session Scanning
```bash
npm run dev:cli
# Should show list of recent sessions from ~/.claude/projects
# Use arrow keys to navigate, Enter to select
```

### 2. Test Session Loading
- CLI should launch browser at http://localhost:3000/session/{sessionId}
- Browser should show session data
- Check browser console for errors

### 3. Test Pagination
- Navigate through pages using Ant Design pagination
- Verify 5 user prompts per page
- Verify assistant responses appear with their prompts

### 4. Test Tool Rendering
- Verify tool uses show in purple cards with collapsible inputs
- Verify tool results show in green/red cards
- Check special tools (Write, Edit, Bash) render correctly

### 5. Test Session Stats
- Verify stats bar shows correct counts
- Check tool usage tags
- Verify duration calculation

### 6. Test Responsive Design
- Resize browser window
- Check mobile view (< 768px)
- Verify Ant Design responsive grid

### 7. Test Error Handling
- Try with invalid session file
- Test with empty JSONL file
- Verify error messages appear

### 8. End-to-End Test
```bash
# From project root
npm run build
npm link ./packages/cli
cc-sessions
# Select a session, verify full flow works
```

## Success Criteria

- ✅ Running `cc-sessions` shows interactive terminal picker
- ✅ Selecting a session opens browser with session view
- ✅ Session displays with proper pagination (5 prompts/page)
- ✅ Tool uses and results render correctly with appropriate styling
- ✅ Statistics show accurate counts for messages, tools, commits
- ✅ UI is responsive on mobile and desktop
- ✅ Error states are handled gracefully
- ✅ Browser can navigate between pages smoothly

## Future Enhancements (Not in Initial Scope)

- Search functionality across sessions
- Export to HTML (like original tool)
- Support for `web`, `json`, `all` commands
- GitHub integration for commit links
- Dark mode toggle
- Session comparison view
