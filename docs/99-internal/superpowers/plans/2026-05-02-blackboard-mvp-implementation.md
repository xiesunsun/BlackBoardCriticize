# Blackboard MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first end-to-end Blackboard MVP: a local single-session text collaboration system where a human edits Markdown in the browser, creates comment bullets, clicks `Proceed`, reviews Agent-proposed changes, accepts or rejects them, browses version history, and closes the session with a structured summary.

**Architecture:** Use a TypeScript `pnpm` workspace with one backend service, one frontend app, one shared schema/domain package, and one Agent CLI package. The backend owns session truth, state transitions, Markdown-to-`DocumentUnit` derivation, review materialization, and SSE event fanout; the frontend is a document-first React app consuming `snapshot + event` state; the CLI is a thin high-level client over backend APIs for `subagent` workflows.

**Tech Stack:** `pnpm`, TypeScript, Node.js 20+, Fastify, React + Vite, Zod, unified/remark Markdown parsing, EventSource (SSE), Vitest, React Testing Library, Playwright, `Motion` for restrained page/state transitions, self-hosted web fonts, CSS custom properties for design tokens, `Shiki` for high-quality code block rendering, and unstyled accessibility primitives where needed.

---

## Scope Decisions

- This MVP should be implemented as one vertical slice, not three separate projects, because `frontend`, `backend`, and `agent-cli` are tightly coupled by the same state machine and protocol.
- Persistence should be file-backed JSON under `data/sessions/` for V1. This keeps the local single-user deployment simple while preserving session/version history across reloads.
- `CommentBulletResolution` remains `subagent`-local. The backend only stores `Bullet.status` and candidate/review outputs defined in the docs.
- The plan assumes a fresh codebase. If the team later decides to swap Fastify/React for another stack, keep the package boundaries and task order unchanged.
- The frontend aesthetic bar is a release criterion, not polish. The default target is `Editorial Base + Precision Review`: `active` reads like a premium long-form document, while `reviewing` increases precision and contrast without turning into a dashboard.
- Font strategy is fixed for MVP: self-host `Fraunces` for title/display accents, `Source Serif 4` for long-form body text, `IBM Plex Sans` for controls/review chrome, and `JetBrains Mono` for code or structured diffs.
- Reading layout constraints are fixed for MVP: relaxed density, primary text measure at roughly `68-72ch`, desktop reading frame around `720-840px`, mobile width around `92vw`, and no persistent panel may compress the document column in `active`.
- Surface treatment is fixed for MVP: warm paper-like background, subtle texture/noise only if it stays visually weak, low brand expression, and motion limited to purposeful opacity/translate transitions in the `180-240ms` range.
- Every frontend milestone must pass both behavioral checks and visual checks: desktop + mobile screenshots, typography/font-loading verification, review-overlay hierarchy checks, and manual sign-off against the document-first principles in `docs/04-design/Frontend-UI-Structure.md`.

## Proposed Repository Structure

### Root

- Create: `package.json`
- Create: `pnpm-workspace.yaml`
- Create: `tsconfig.base.json`
- Create: `.editorconfig`
- Create: `.gitignore`
- Create: `README.md`
- Create: `vitest.workspace.ts`
- Create: `playwright.config.ts`
- Create: `data/sessions/.gitkeep`

### Shared Package

- Create: `packages/shared/package.json`
- Create: `packages/shared/tsconfig.json`
- Create: `packages/shared/src/index.ts`
- Create: `packages/shared/src/schema/enums.ts`
- Create: `packages/shared/src/schema/session.ts`
- Create: `packages/shared/src/schema/command.ts`
- Create: `packages/shared/src/schema/event.ts`
- Create: `packages/shared/src/schema/error.ts`
- Create: `packages/shared/src/domain/document-unit.ts`
- Create: `packages/shared/src/domain/review.ts`
- Create: `packages/shared/src/lib/markdown-profile.ts`
- Test: `packages/shared/src/**/*.test.ts`

### Backend App

- Create: `apps/backend/package.json`
- Create: `apps/backend/tsconfig.json`
- Create: `apps/backend/src/server.ts`
- Create: `apps/backend/src/app.ts`
- Create: `apps/backend/src/config.ts`
- Create: `apps/backend/src/store/session-repository.ts`
- Create: `apps/backend/src/store/file-session-repository.ts`
- Create: `apps/backend/src/domain/session-service.ts`
- Create: `apps/backend/src/domain/state-machine.ts`
- Create: `apps/backend/src/domain/working-set.ts`
- Create: `apps/backend/src/domain/review-service.ts`
- Create: `apps/backend/src/domain/version-service.ts`
- Create: `apps/backend/src/domain/bullet-service.ts`
- Create: `apps/backend/src/domain/history-service.ts`
- Create: `apps/backend/src/markdown/parse-document-units.ts`
- Create: `apps/backend/src/markdown/apply-unit-edit.ts`
- Create: `apps/backend/src/review/diff-to-changes.ts`
- Create: `apps/backend/src/review/change-merge.ts`
- Create: `apps/backend/src/events/event-bus.ts`
- Create: `apps/backend/src/events/snapshot-builder.ts`
- Create: `apps/backend/src/routes/health.ts`
- Create: `apps/backend/src/routes/sse.ts`
- Create: `apps/backend/src/routes/frontend-commands.ts`
- Create: `apps/backend/src/routes/frontend-queries.ts`
- Create: `apps/backend/src/routes/agent-cli.ts`
- Test: `apps/backend/src/**/*.test.ts`
- Test: `apps/backend/test/**/*.test.ts`

### Frontend App

- Create: `apps/frontend/package.json`
- Create: `apps/frontend/tsconfig.json`
- Create: `apps/frontend/index.html`
- Create: `apps/frontend/src/main.tsx`
- Create: `apps/frontend/src/app/App.tsx`
- Create: `apps/frontend/src/app/font-loader.ts`
- Create: `apps/frontend/src/app/session-store.ts`
- Create: `apps/frontend/src/app/event-source.ts`
- Create: `apps/frontend/src/app/api-client.ts`
- Create: `apps/frontend/src/app/selectors.ts`
- Create: `apps/frontend/src/components/reading-surface-prototype.tsx`
- Create: `apps/frontend/src/styles/tokens.css`
- Create: `apps/frontend/src/styles/fonts.css`
- Create: `apps/frontend/src/styles/typography.css`
- Create: `apps/frontend/src/styles/motion.css`
- Create: `apps/frontend/src/styles/app.css`
- Create: `apps/frontend/src/components/top-bar.tsx`
- Create: `apps/frontend/src/components/document-view.tsx`
- Create: `apps/frontend/src/components/document-unit-renderer.tsx`
- Create: `apps/frontend/src/components/document-unit-editor.tsx`
- Create: `apps/frontend/src/components/bullet-rail.tsx`
- Create: `apps/frontend/src/components/bullet-note.tsx`
- Create: `apps/frontend/src/components/agent-avatar.tsx`
- Create: `apps/frontend/src/components/proceed-overlay.tsx`
- Create: `apps/frontend/src/components/review-overlay.tsx`
- Create: `apps/frontend/src/components/flow-review.tsx`
- Create: `apps/frontend/src/components/pr-review.tsx`
- Create: `apps/frontend/src/components/history-preview.tsx`
- Create: `apps/frontend/src/components/close-session-dialog.tsx`
- Test: `apps/frontend/src/**/*.test.tsx`

### Agent CLI Package

- Create: `packages/agent-cli/package.json`
- Create: `packages/agent-cli/tsconfig.json`
- Create: `packages/agent-cli/src/index.ts`
- Create: `packages/agent-cli/src/client.ts`
- Create: `packages/agent-cli/src/commands/create-session.ts`
- Create: `packages/agent-cli/src/commands/get-snapshot.ts`
- Create: `packages/agent-cli/src/commands/mark-bullet-ready.ts`
- Create: `packages/agent-cli/src/commands/submit-review-candidate.ts`
- Create: `packages/agent-cli/src/commands/close-session.ts`
- Test: `packages/agent-cli/src/**/*.test.ts`

### End-to-End Tests

- Create: `tests/e2e/fixtures/session-seed.ts`
- Create: `tests/e2e/reading-surface-visual.spec.ts`
- Create: `tests/e2e/shell-visual.spec.ts`
- Create: `tests/e2e/review-visual.spec.ts`
- Create: `tests/e2e/active-to-review.spec.ts`
- Create: `tests/e2e/history-restore.spec.ts`
- Create: `tests/e2e/close-session.spec.ts`

## Task 1: Workspace Scaffold

**Files:**
- Create: `package.json`
- Create: `pnpm-workspace.yaml`
- Create: `tsconfig.base.json`
- Create: `.editorconfig`
- Create: `.gitignore`
- Create: `README.md`
- Create: `vitest.workspace.ts`
- Create: `playwright.config.ts`
- Create: `data/sessions/.gitkeep`

- [ ] **Step 1: Write the failing workspace smoke tests**

```ts
import { existsSync } from "node:fs"
import { describe, expect, it } from "vitest"

describe("workspace", () => {
  it("declares backend, frontend, shared, and agent-cli packages", () => {
    expect(existsSync("apps/backend/package.json")).toBe(true)
    expect(existsSync("apps/frontend/package.json")).toBe(true)
    expect(existsSync("packages/shared/package.json")).toBe(true)
    expect(existsSync("packages/agent-cli/package.json")).toBe(true)
  })
})
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm vitest run tests/workspace-smoke.test.ts`
Expected: FAIL because workspace files and package manifests do not exist yet.

- [ ] **Step 3: Create the monorepo scaffold and scripts**

Implement:
- root `package.json` with `dev`, `build`, `test`, `lint`, `e2e` scripts
- `pnpm-workspace.yaml` covering `apps/*` and `packages/*`
- shared TS base config and test config
- root README with local run commands

- [ ] **Step 4: Run tests and install verification**

Run: `pnpm install && pnpm vitest run tests/workspace-smoke.test.ts`
Expected: PASS and lockfile created.

- [ ] **Step 5: Commit**

```bash
git add package.json pnpm-workspace.yaml tsconfig.base.json .editorconfig .gitignore README.md vitest.workspace.ts playwright.config.ts data/sessions/.gitkeep tests/workspace-smoke.test.ts
git commit -m "chore: scaffold blackboard monorepo"
```

## Task 1A: Frontend Visual System and Reading Prototype

**Files:**
- Create: `apps/frontend/src/app/font-loader.ts`
- Create: `apps/frontend/src/components/reading-surface-prototype.tsx`
- Create: `apps/frontend/src/styles/fonts.css`
- Create: `apps/frontend/src/styles/tokens.css`
- Create: `apps/frontend/src/styles/typography.css`
- Create: `apps/frontend/src/styles/motion.css`
- Create: `tests/e2e/reading-surface-visual.spec.ts`
- Create: `docs/MVP-Visual-QA-Checklist.md`
- Test: `apps/frontend/src/components/reading-surface-prototype.test.tsx`

- [ ] **Step 1: Write the failing visual-system tests**

```tsx
it("renders the editorial reading frame with hybrid typography hooks", () => {
  render(<ReadingSurfacePrototype mode="active" />)
  expect(screen.getByTestId("reading-frame")).toBeInTheDocument()
  expect(screen.getByRole("heading", { level: 1 })).toHaveClass("bb-display-title")
})
```

```ts
test("desktop reading surface matches the editorial baseline", async ({ page }) => {
  await page.goto("/?prototype=reading-surface")
  await expect(page).toHaveScreenshot("reading-surface-desktop.png", { fullPage: true })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/reading-surface-prototype.test.tsx && pnpm e2e --grep "reading surface"`
Expected: FAIL because the prototype route, font-loading, and visual baseline do not exist yet.

- [ ] **Step 3: Implement the visual foundation before backend integration**

Implement:
- self-hosted font loading for `Fraunces`, `Source Serif 4`, `IBM Plex Sans`, and `JetBrains Mono`
- CSS variables for spacing rhythm, measure, surface colors, review contrast, and motion timing
- a static reading-surface prototype showing `active`, `reviewing`, and `history_preview` atmosphere without backend dependencies
- `docs/MVP-Visual-QA-Checklist.md` capturing desktop/mobile checkpoints, font fallbacks, motion limits, and document-width rules

- [ ] **Step 4: Run visual-system checks**

Run: `pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/reading-surface-prototype.test.tsx && pnpm e2e --grep "reading surface"`
Expected: PASS with approved desktop screenshot, mobile screenshot, and typography classes/fonts loaded as intended.

- [ ] **Step 5: Commit**

```bash
git add apps/frontend/src/app/font-loader.ts apps/frontend/src/components/reading-surface-prototype.tsx apps/frontend/src/styles/fonts.css apps/frontend/src/styles/tokens.css apps/frontend/src/styles/typography.css apps/frontend/src/styles/motion.css tests/e2e/reading-surface-visual.spec.ts docs/MVP-Visual-QA-Checklist.md apps/frontend/src/components/reading-surface-prototype.test.tsx
git commit -m "feat: establish editorial visual system baseline"
```

## Task 2: Shared Schemas and Protocol Contracts

**Files:**
- Create: `packages/shared/src/schema/enums.ts`
- Create: `packages/shared/src/schema/session.ts`
- Create: `packages/shared/src/schema/command.ts`
- Create: `packages/shared/src/schema/event.ts`
- Create: `packages/shared/src/schema/error.ts`
- Create: `packages/shared/src/index.ts`
- Test: `packages/shared/src/schema/session.test.ts`
- Test: `packages/shared/src/schema/event.test.ts`

- [ ] **Step 1: Write failing schema contract tests**

```ts
import { describe, expect, it } from "vitest"
import { SessionSnapshotSchema } from "./session"

describe("SessionSnapshotSchema", () => {
  it("accepts reviewing snapshots with shared review change set", () => {
    const result = SessionSnapshotSchema.safeParse({
      sessionId: "s_1",
      sessionStatus: "reviewing",
      title: "Plan",
      currentVersionId: "v_1",
      workingSetRevision: 3,
      currentContent: "# Title",
      documentUnits: [],
      activeBullets: [],
      activeReviewChangeSet: {
        reviewChangeSetId: "rcs_1",
        baseVersionId: "v_1",
        sourceWorkingSetRevision: 3,
        candidateContent: "# Title",
        status: "open",
        changes: [],
      },
      versionHistory: [],
    })

    expect(result.success).toBe(true)
  })
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/shared vitest run packages/shared/src/schema/session.test.ts`
Expected: FAIL because schemas and exports are not implemented.

- [ ] **Step 3: Implement canonical Zod schemas and TS types**

Implement:
- enums from `docs/03-contracts/Schema-Appendix.md`
- `DocumentUnit`, `Bullet`, `Change`, `ReviewChangeSet`, `SessionSnapshot`
- frontend command envelopes
- backend event envelopes
- protocol error envelopes with `ErrorCode`

- [ ] **Step 4: Run schema tests**

Run: `pnpm --filter @blackboard/shared vitest run`
Expected: PASS with schemas aligned to the appendix docs.

- [ ] **Step 5: Commit**

```bash
git add packages/shared
git commit -m "feat: add shared blackboard schemas"
```

## Task 3: Markdown Profile, Document Units, and Review Diff Utilities

**Files:**
- Create: `packages/shared/src/lib/markdown-profile.ts`
- Create: `packages/shared/src/domain/document-unit.ts`
- Create: `packages/shared/src/domain/review.ts`
- Create: `apps/backend/src/markdown/parse-document-units.ts`
- Create: `apps/backend/src/markdown/apply-unit-edit.ts`
- Create: `apps/backend/src/review/diff-to-changes.ts`
- Create: `apps/backend/src/review/change-merge.ts`
- Test: `apps/backend/src/markdown/parse-document-units.test.ts`
- Test: `apps/backend/src/markdown/apply-unit-edit.test.ts`
- Test: `apps/backend/src/review/diff-to-changes.test.ts`

- [ ] **Step 1: Write failing parser and diff tests**

```ts
it("parses markdown into ordered DocumentUnit records", () => {
  const units = parseDocumentUnits("# Title\n\nParagraph\n\n- item")
  expect(units.map((unit) => unit.type)).toEqual(["title", "paragraph", "list_item"])
})

it("applies a unit edit by source slice replacement", () => {
  const next = applyUnitEdit("# Title\n\nOld", { sourceStart: 9, sourceEnd: 12 }, "New")
  expect(next).toContain("New")
})

it("materializes review changes without spanning multiple units", () => {
  const result = diffToChanges(currentContent, candidateContent, documentUnits)
  expect(result.every((change) => change.unitId)).toBe(true)
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/markdown apps/backend/src/review`
Expected: FAIL because parsing, slice replacement, and diff materialization do not exist yet.

- [ ] **Step 3: Implement Markdown profile validation and derivation**

Implement:
- Markdown profile validator enforcing one `#` title and supported node types
- `parseDocumentUnits` based on Markdown AST order
- `applyUnitEdit` using `[sourceStart, sourceEnd)` replacement and full re-parse
- `diffToChanges` returning unit-local `insert | delete | replace` changes

- [ ] **Step 4: Run parser and review tests**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/markdown apps/backend/src/review`
Expected: PASS and no change spans multiple `DocumentUnit`s.

- [ ] **Step 5: Commit**

```bash
git add packages/shared/src/lib packages/shared/src/domain apps/backend/src/markdown apps/backend/src/review
git commit -m "feat: add markdown derivation and review diff utilities"
```

## Task 4: Backend Session Store and State Machine

**Files:**
- Create: `apps/backend/src/store/session-repository.ts`
- Create: `apps/backend/src/store/file-session-repository.ts`
- Create: `apps/backend/src/domain/state-machine.ts`
- Create: `apps/backend/src/domain/session-service.ts`
- Create: `apps/backend/src/domain/working-set.ts`
- Create: `apps/backend/src/domain/version-service.ts`
- Create: `apps/backend/src/domain/history-service.ts`
- Test: `apps/backend/src/domain/state-machine.test.ts`
- Test: `apps/backend/src/domain/session-service.test.ts`

- [ ] **Step 1: Write failing state transition tests**

```ts
it("allows active to proceeding only when bullets exist", () => {
  expect(() => startProceed(activeWithoutBullets)).toThrow("no active bullets")
  expect(startProceed(activeWithBullets).status).toBe("proceeding")
})

it("restores a history version by replacing content and clearing bullets", () => {
  const next = restoreHistoryVersion(session, "v_1")
  expect(next.workingSet.activeBullets).toHaveLength(0)
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/domain`
Expected: FAIL because session transitions and repository behavior are not implemented.

- [ ] **Step 3: Implement repository and pure state services**

Implement:
- file-backed repository saving one JSON file per session under `data/sessions/`
- session creation with initial `WorkingSet`
- state transitions for `active`, `proceeding`, `reviewing`, `history_preview`, `closed`
- version creation and history restore rules from `docs/01-product/Product-Interaction-State-Machine.md`

- [ ] **Step 4: Run backend domain tests**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/domain`
Expected: PASS with deterministic session JSON snapshots.

- [ ] **Step 5: Commit**

```bash
git add apps/backend/src/store apps/backend/src/domain data/sessions
git commit -m "feat: add backend session store and state machine"
```

## Task 5: Backend Event Bus, Snapshot Builder, and HTTP/SSE Surface

**Files:**
- Create: `apps/backend/src/events/event-bus.ts`
- Create: `apps/backend/src/events/snapshot-builder.ts`
- Create: `apps/backend/src/app.ts`
- Create: `apps/backend/src/server.ts`
- Create: `apps/backend/src/routes/health.ts`
- Create: `apps/backend/src/routes/sse.ts`
- Create: `apps/backend/src/routes/frontend-commands.ts`
- Create: `apps/backend/src/routes/frontend-queries.ts`
- Create: `apps/backend/src/routes/agent-cli.ts`
- Test: `apps/backend/test/snapshot-route.test.ts`
- Test: `apps/backend/test/frontend-command-contract.test.ts`
- Test: `apps/backend/test/sse.test.ts`

- [ ] **Step 1: Write failing route and SSE tests**

```ts
it("sends session.snapshot immediately after SSE connection", async () => {
  const events = await collectSseEvents("/sessions/s_1/events")
  expect(events[0].type).toBe("session.snapshot")
})

it("rejects stale workingSetRevision edits", async () => {
  const response = await request(app.server)
    .post("/api/frontend/document-unit/edit/commit")
    .send({ workingSetRevision: 1 })

  expect(response.statusCode).toBe(409)
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/test`
Expected: FAIL because the server surface is not wired yet.

- [ ] **Step 3: Implement protocol routes and event fanout**

Implement:
- SSE endpoint sending immediate `session.snapshot` and subsequent typed events
- frontend commands for edit commit, comment create, proceed start, review actions, history actions, close session
- query endpoints for history preview reads
- agent-cli endpoints for create/get snapshot/mark ready/submit candidate/close

- [ ] **Step 4: Run route contract tests**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/test`
Expected: PASS with `409 REVISION_MISMATCH` and `400/409 INVALID_STATE` guards working.

- [ ] **Step 5: Commit**

```bash
git add apps/backend/src/events apps/backend/src/routes apps/backend/src/app.ts apps/backend/src/server.ts apps/backend/test
git commit -m "feat: expose backend protocol and sse stream"
```

## Task 6: Frontend Shell, Snapshot Hydration, and State Takeovers

**Files:**
- Create: `apps/frontend/src/main.tsx`
- Create: `apps/frontend/src/app/App.tsx`
- Update: `apps/frontend/src/app/font-loader.ts`
- Create: `apps/frontend/src/app/session-store.ts`
- Create: `apps/frontend/src/app/event-source.ts`
- Create: `apps/frontend/src/app/api-client.ts`
- Create: `apps/frontend/src/app/selectors.ts`
- Update: `apps/frontend/src/styles/tokens.css`
- Update: `apps/frontend/src/styles/fonts.css`
- Update: `apps/frontend/src/styles/typography.css`
- Update: `apps/frontend/src/styles/motion.css`
- Create: `apps/frontend/src/styles/app.css`
- Create: `apps/frontend/src/components/top-bar.tsx`
- Create: `apps/frontend/src/components/proceed-overlay.tsx`
- Create: `apps/frontend/src/components/history-preview.tsx`
- Test: `apps/frontend/src/app/session-store.test.ts`
- Test: `apps/frontend/src/app/App.test.tsx`
- Test: `tests/e2e/shell-visual.spec.ts`

- [ ] **Step 1: Write failing frontend hydration tests**

```tsx
it("renders the document title from session.snapshot", async () => {
  render(<App />)
  injectSnapshot(mockSnapshot)
  expect(await screen.findByRole("heading", { name: "Plan" })).toBeInTheDocument()
})

it("locks the page into proceeding takeover", () => {
  injectSnapshot({ ...mockSnapshot, sessionStatus: "proceeding" })
  expect(screen.getByText("Synthesizing changes")).toBeVisible()
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/frontend vitest run apps/frontend/src/app`
Expected: FAIL because no app shell or event reducer exists yet.

- [ ] **Step 3: Implement the document-first shell**

Implement:
- a store reducer that accepts `session.snapshot` replacement plus incremental events
- top bar with version badge, `Proceed`, mode label, close action
- full-screen `proceeding` takeover and `history_preview` takeover
- visual design following the full-page document constraints from `docs/04-design/Frontend-UI-Structure.md`
- shell integration that preserves the typography, reading frame, paper surface, and restrained motion rules established in Task `1A`
- responsive behavior checks at desktop and mobile widths so the reading surface remains primary in every top-level state

- [ ] **Step 4: Run frontend hydration and shell-visual tests**

Run: `pnpm --filter @blackboard/frontend vitest run apps/frontend/src/app && pnpm e2e --grep "shell visual"`
Expected: PASS, page-level state switches without route changes, and approved screenshots for `active`, `proceeding`, and `history_preview` at desktop and mobile sizes.

- [ ] **Step 5: Commit**

```bash
git add apps/frontend/src/main.tsx apps/frontend/src/app apps/frontend/src/styles apps/frontend/src/components/top-bar.tsx apps/frontend/src/components/proceed-overlay.tsx apps/frontend/src/components/history-preview.tsx
git commit -m "feat: add frontend shell and snapshot hydration"
```

## Task 7: Document View, Unit Editing, Comment Creation, and Bullet Rail

**Files:**
- Create: `apps/frontend/src/components/document-view.tsx`
- Create: `apps/frontend/src/components/document-unit-renderer.tsx`
- Create: `apps/frontend/src/components/document-unit-editor.tsx`
- Create: `apps/frontend/src/components/bullet-rail.tsx`
- Create: `apps/frontend/src/components/bullet-note.tsx`
- Create: `apps/frontend/src/components/agent-avatar.tsx`
- Test: `apps/frontend/src/components/document-view.test.tsx`
- Test: `apps/frontend/src/components/bullet-rail.test.tsx`

- [ ] **Step 1: Write failing interaction tests**

```tsx
it("allows only one document unit to enter editing state", async () => {
  await user.dblClick(screen.getByText("Paragraph A"))
  await user.dblClick(screen.getByText("Paragraph B"))
  expect(screen.getAllByRole("textbox")).toHaveLength(1)
})

it("submits a comment bullet anchored to selected text", async () => {
  selectText("Paragraph A", "A")
  await user.click(screen.getByRole("button", { name: "Add comment" }))
  expect(mockApi.commentCreate).toHaveBeenCalledWith(
    expect.objectContaining({ anchorTextSnapshot: "A" }),
  )
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/document-view.test.tsx apps/frontend/src/components/bullet-rail.test.tsx`
Expected: FAIL because the document view/editor/bullet rail are not implemented.

- [ ] **Step 3: Implement editing and bullet UI**

Implement:
- `DocumentUnit` rendering by semantic type
- double-click to edit and explicit confirm/cancel
- comment creation via text selection within one eligible unit
- bullet rail positioned near `displayAnchor`
- single Agent avatar bound to the currently processing or nearest ready bullet
- bullet styling that reads as weak edge annotation rather than a second content column, preserving the relaxed document atmosphere in `active`

- [ ] **Step 4: Run component tests**

Run: `pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/document-view.test.tsx apps/frontend/src/components/bullet-rail.test.tsx`
Expected: PASS with API commands emitted only from valid states, and manual visual review confirming that bullets never visually dominate the document column.

- [ ] **Step 5: Commit**

```bash
git add apps/frontend/src/components/document-view.tsx apps/frontend/src/components/document-unit-renderer.tsx apps/frontend/src/components/document-unit-editor.tsx apps/frontend/src/components/bullet-rail.tsx apps/frontend/src/components/bullet-note.tsx apps/frontend/src/components/agent-avatar.tsx
git commit -m "feat: add document editing and bullet rail"
```

## Task 8: Agent CLI and Proceed Pipeline

**Files:**
- Create: `packages/agent-cli/src/client.ts`
- Create: `packages/agent-cli/src/index.ts`
- Create: `packages/agent-cli/src/commands/create-session.ts`
- Create: `packages/agent-cli/src/commands/get-snapshot.ts`
- Create: `packages/agent-cli/src/commands/mark-bullet-ready.ts`
- Create: `packages/agent-cli/src/commands/submit-review-candidate.ts`
- Create: `packages/agent-cli/src/commands/close-session.ts`
- Update: `apps/backend/src/routes/agent-cli.ts`
- Update: `apps/backend/src/domain/session-service.ts`
- Test: `packages/agent-cli/src/client.test.ts`
- Test: `apps/backend/src/domain/proceed-pipeline.test.ts`

- [ ] **Step 1: Write failing CLI and proceed tests**

```ts
it("creates a session and returns sessionId", async () => {
  const result = await createSession(client, {
    title: "Plan",
    initialContent: "# Plan",
  })

  expect(result.sessionId).toMatch(/^s_/)
})

it("enters reviewing after submitReviewCandidate materializes changes", async () => {
  const next = submitReviewCandidate(session, "# Updated")
  expect(next.status).toBe("reviewing")
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/agent-cli vitest run && pnpm --filter @blackboard/backend vitest run apps/backend/src/domain/proceed-pipeline.test.ts`
Expected: FAIL because the CLI client and candidate materialization flow do not exist.

- [ ] **Step 3: Implement the high-level Agent CLI**

Implement:
- backend endpoints matching `create_session`, `get_snapshot`, `mark_bullet_ready`, `submit_review_candidate`, `close_session`
- Node CLI wrapper with JSON stdout for automation friendliness
- proceed pipeline that transitions `active -> proceeding -> reviewing`
- backend event emission for proceed stages and review creation

- [ ] **Step 4: Run CLI and pipeline tests**

Run: `pnpm --filter @blackboard/agent-cli vitest run && pnpm --filter @blackboard/backend vitest run apps/backend/src/domain/proceed-pipeline.test.ts`
Expected: PASS and review change sets created only after candidate submission.

- [ ] **Step 5: Commit**

```bash
git add packages/agent-cli apps/backend/src/routes/agent-cli.ts apps/backend/src/domain/session-service.ts apps/backend/src/domain/proceed-pipeline.test.ts
git commit -m "feat: add agent cli and proceed pipeline"
```

## Task 9: Flow Review and PR Review

**Files:**
- Create: `apps/frontend/src/components/review-overlay.tsx`
- Create: `apps/frontend/src/components/flow-review.tsx`
- Create: `apps/frontend/src/components/pr-review.tsx`
- Update: `apps/frontend/src/styles/typography.css`
- Update: `apps/frontend/src/styles/motion.css`
- Update: `apps/frontend/src/styles/app.css`
- Update: `apps/backend/src/domain/review-service.ts`
- Update: `apps/backend/src/routes/frontend-commands.ts`
- Test: `apps/backend/src/domain/review-service.test.ts`
- Test: `apps/frontend/src/components/review-overlay.test.tsx`
- Test: `tests/e2e/review-visual.spec.ts`

- [ ] **Step 1: Write failing review tests**

```tsx
it("opens reviewing in flow mode by default", () => {
  renderWithReviewSnapshot()
  expect(screen.getByRole("button", { name: "PR Review" })).toBeVisible()
  expect(screen.getByText("Accept All Remaining")).toBeVisible()
})

it("shares accepted state between flow and pr modes", async () => {
  await user.click(screen.getByRole("button", { name: "Accept change 1" }))
  await user.click(screen.getByRole("button", { name: "PR Review" }))
  expect(screen.getByText("Accepted")).toBeVisible()
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/domain/review-service.test.ts && pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/review-overlay.test.tsx`
Expected: FAIL because review settlement and UI mode switching are not implemented.

- [ ] **Step 3: Implement review settlement and dual review modes**

Implement:
- single `ReviewChangeSet` settlement logic with `pending | accepted | rejected`
- flow review tracked changes on the document surface
- PR review hunk focus without leaving the same document
- bulk actions: `Accept All Remaining`, `Reject All Remaining`
- stronger contrast, tighter sans-serif chrome, and focused motion in `reviewing` while preserving the same underlying reading frame from `active`
- visual QA for tracked-change legibility, hunk focus hierarchy, and mode switching without page-jump feel

- [ ] **Step 4: Run review tests**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/domain/review-service.test.ts && pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/review-overlay.test.tsx && pnpm e2e --grep "review visual"`
Expected: PASS with synchronized results across `flow` and `pr`, plus approved screenshots showing that `reviewing` feels more precise without becoming a separate tool page.

- [ ] **Step 5: Commit**

```bash
git add apps/backend/src/domain/review-service.ts apps/backend/src/routes/frontend-commands.ts apps/frontend/src/components/review-overlay.tsx apps/frontend/src/components/flow-review.tsx apps/frontend/src/components/pr-review.tsx
git commit -m "feat: add flow and pr review modes"
```

## Task 10: Version Finalization, History Preview, Restore, and Close Session

**Files:**
- Update: `apps/backend/src/domain/version-service.ts`
- Update: `apps/backend/src/domain/history-service.ts`
- Update: `apps/backend/src/domain/session-service.ts`
- Update: `apps/backend/src/routes/frontend-queries.ts`
- Update: `apps/backend/src/routes/frontend-commands.ts`
- Update: `apps/frontend/src/components/history-preview.tsx`
- Create: `apps/frontend/src/components/close-session-dialog.tsx`
- Test: `apps/backend/src/domain/version-service.test.ts`
- Test: `apps/frontend/src/components/history-preview.test.tsx`
- Test: `apps/frontend/src/components/close-session-dialog.test.tsx`

- [ ] **Step 1: Write failing finalization and close tests**

```ts
it("creates a new version only when at least one change is accepted", () => {
  const result = finalizeReview(reviewChangeSetWithAccepted)
  expect(result.newVersion?.versionNumber).toBe(2)
})

it("returns to active without a new version when all changes are rejected", () => {
  const result = finalizeReview(reviewChangeSetAllRejected)
  expect(result.session.status).toBe("active")
  expect(result.newVersion).toBeUndefined()
})
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/domain/version-service.test.ts && pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/history-preview.test.tsx apps/frontend/src/components/close-session-dialog.test.tsx`
Expected: FAIL because version settlement, history UI, and close confirmation are incomplete.

- [ ] **Step 3: Implement version/history/close flows**

Implement:
- review finalization generating `Version` only when at least one change is accepted
- history preview query/load/restore behavior
- restore path that clears stale bullets and invalidates local agent work
- close-session confirmation for unsaved working state and terminal closed view
- history and closed-state treatments that keep the same premium reading language, rather than dropping to generic modal/application styling

- [ ] **Step 4: Run tests**

Run: `pnpm --filter @blackboard/backend vitest run apps/backend/src/domain/version-service.test.ts && pnpm --filter @blackboard/frontend vitest run apps/frontend/src/components/history-preview.test.tsx apps/frontend/src/components/close-session-dialog.test.tsx`
Expected: PASS with correct `active`, `history_preview`, and `closed` transitions.

- [ ] **Step 5: Commit**

```bash
git add apps/backend/src/domain/version-service.ts apps/backend/src/domain/history-service.ts apps/backend/src/domain/session-service.ts apps/backend/src/routes/frontend-queries.ts apps/backend/src/routes/frontend-commands.ts apps/frontend/src/components/history-preview.tsx apps/frontend/src/components/close-session-dialog.tsx
git commit -m "feat: add version history restore and close flow"
```

## Task 11: End-to-End Tests, DX Hardening, and MVP Readiness

**Files:**
- Create: `tests/e2e/fixtures/session-seed.ts`
- Create: `tests/e2e/shell-visual.spec.ts`
- Create: `tests/e2e/review-visual.spec.ts`
- Create: `tests/e2e/active-to-review.spec.ts`
- Create: `tests/e2e/history-restore.spec.ts`
- Create: `tests/e2e/close-session.spec.ts`
- Update: `README.md`
- Create: `docs/MVP-Runbook.md`
- Update: `docs/MVP-Visual-QA-Checklist.md`

- [ ] **Step 1: Write failing end-to-end specs**

```ts
test("active -> proceeding -> reviewing -> versioned active", async ({ page }) => {
  await page.goto("/")
  await page.getByText("Paragraph").dblclick()
  await page.getByRole("textbox").fill("Updated paragraph")
  await page.getByRole("button", { name: "Confirm edit" }).click()
  await page.getByRole("button", { name: "Proceed" }).click()
  await expect(page.getByText("Flow Review")).toBeVisible()
})
```

- [ ] **Step 2: Run e2e to verify it fails**

Run: `pnpm e2e`
Expected: FAIL because the full local app flow is not wired end-to-end yet.

- [ ] **Step 3: Wire dev scripts, seed data, and runbook**

Implement:
- root `pnpm dev` running backend and frontend together
- Playwright test fixtures spinning up both apps
- MVP runbook covering manual QA for create/edit/comment/proceed/review/history/close
- visual QA checklist covering desktop/mobile screenshots, font loading, document width, whitespace, bullet restraint, review hierarchy, and motion polish

- [ ] **Step 4: Run the full test suite**

Run: `pnpm test && pnpm e2e`
Expected: PASS across shared, backend, frontend, visual screenshot, and end-to-end suites, with manual sign-off recorded against `docs/MVP-Visual-QA-Checklist.md`.

- [ ] **Step 5: Commit**

```bash
git add tests/e2e README.md docs/MVP-Runbook.md docs/MVP-Visual-QA-Checklist.md
git commit -m "test: add end-to-end coverage and runbook"
```

## Delivery Checklist

- [ ] `session.snapshot` is the first SSE event after connection and after reconnect.
- [ ] Frontend never mutates business truth locally without backend confirmation.
- [ ] Self-hosted fonts load correctly and preserve the intended hybrid typography on desktop and mobile.
- [ ] The `active` state reads as a premium document page, not a multi-panel app or dashboard.
- [ ] Only one `DocumentUnit` can be in edit mode at a time.
- [ ] `Proceed` is blocked when there are zero active bullets.
- [ ] `Flow Review` and `PR Review` share one `ReviewChangeSet`.
- [ ] `reviewing` increases precision and contrast without abandoning the same reading frame.
- [ ] At least one accepted change is required to create a new version.
- [ ] Restoring a history version clears stale bullets and invalidates old local agent drafts.
- [ ] Closing a session leaves the page in a true terminal state.
- [ ] Desktop and mobile screenshots are approved for `active`, `proceeding`, `reviewing`, `history_preview`, and `closed`.
- [ ] `pnpm test` and `pnpm e2e` both pass on a clean checkout.

## Risks to Watch During Execution

- Markdown re-parse can invalidate `unitId`s aggressively; every write path must treat `workingSetRevision` as authoritative.
- Review diff quality will determine whether `PR Review` feels trustworthy. Keep `Change` boundaries within one `DocumentUnit` even if that produces more hunks.
- Text-selection-based comment anchors are brittle around inline formatting. Stabilize first on plain text offsets within one rendered unit; expand only after the MVP loop works.
- Do not let frontend component structure drift into a multi-panel productivity app. The document must remain the primary visual object in every non-takeover state.
- Font licensing and loading strategy can quietly derail the visual system. Keep MVP fonts open-source, self-hosted, and tested under slow-start conditions.

## Execution Recommendation

1. Implement Task `1` and Task `1A` first so the repository scaffold and editorial visual baseline exist before protocol work deepens.
2. Implement Tasks `2-5` while periodically validating that backend choices do not force the frontend into a panelized layout.
3. Implement Tasks `6-10` as one frontend-facing vertical pass with screenshot review and manual browser checks at each milestone.
4. Treat Task `11` as a release gate, not optional polish.

Plan complete and saved to `docs/99-internal/superpowers/plans/2026-05-02-blackboard-mvp-implementation.md`. Two execution options:

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?**
