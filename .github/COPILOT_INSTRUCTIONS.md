# GitHub Copilot Instructions — Todo App

## Project Overview

This is a small Next.js (App Router) + TypeScript + TailwindCSS todo app. Key folders:
- [app/components](app/components): UI components like AddTodoForm, TodoList, TodoItem.
- [lib/logic](lib/logic): pure business logic (todoLogic.ts).
- [lib/store](lib/store): React context/state management (StoreProvider.tsx, todoStore.ts).
- [lib/types](lib/types): Type definitions (todo.ts).
- [tests](tests): unit tests for logic and store.

## Goals for Copilot Suggestions

- Produce idiomatic Next.js + TypeScript code. Prefer React Server/Client components consistent with the `app` layout.
- Keep business logic in `lib/logic/todoLogic.ts` and avoid embedding logic in components.
- Maintain strong typing: avoid implicit `any` and add or refine types in `lib/types/todo.ts` when needed.
- Preserve existing test coverage and add tests when changing behavior.
- Use Tailwind utility classes in components; avoid inline styles unless necessary.

## Files to Focus On

- [app/components/AddTodoForm.tsx](app/components/AddTodoForm.tsx)
- [app/components/TodoList.tsx](app/components/TodoList.tsx)
- [app/components/TodoItem.tsx](app/components/TodoItem.tsx)
- [lib/logic/todoLogic.ts](lib/logic/todoLogic.ts)
- [lib/store/todoStore.ts](lib/store/todoStore.ts)
- [lib/store/StoreProvider.tsx](lib/store/StoreProvider.tsx)
- [lib/types/todo.ts](lib/types/todo.ts)
- [tests/logic/todoLogic.test.ts](tests/logic/todoLogic.test.ts)
- [tests/store/todoStore.test.ts](tests/store/todoStore.test.ts)

## Coding Conventions & Best Practices

- **Types**: Prefer explicit interfaces/types; update `lib/types/todo.ts` for shared shapes.
- **Purity**: Implement pure functions in `lib/logic` so they are easy to unit-test.
- **State**: Avoid mutating shared state in `lib/store`; use immutable updates or the store's updater APIs.
- **Accessibility**: Ensure forms and interactive elements have labels, keyboard focus, and ARIA attributes where appropriate.
- **Styling**: Use Tailwind classes consistent with existing components; keep class lists concise and readable.
- **No console leftovers**: Remove `console.log` and debug-only code from commits.

## How to Run & Test (for reviewers)

Install deps, run dev server, and run tests:

```bash
npm install
npm run dev
npm test
```

Run linters/formatters if available before merging (project uses TypeScript and typical Next.js toolchain).

## Code Review Checklist

- **Correctness**: Does the change implement the intended behavior and edge cases? Does it match the PR description?
- **Types**: Are new/changed functions and components typed correctly? No `any` without justification.
- **Tests**: Unit tests added/updated for logic and store changes; existing tests still pass.
- **State Safety**: No direct mutation of shared state; store update patterns are followed.
- **UI / Accessibility**: Visual changes reviewed for layout regressions and accessibility (labels, focus, keyboard nav).
- **Performance**: Avoid unnecessary re-renders; memoize heavy calculations or components when appropriate.
- **Security & Safety**: Validate user input and sanitize if needed (not usually needed for a local todo list).
- **Style & Lint**: Matches project style (TSX structure, Tailwind usage); run formatter/linter.

## PR Comment Templates (short, actionable)

- **Missing test**: "Please add a unit test covering the new behavior in `lib/logic/todoLogic.ts` or `tests/` so we avoid regressions." 
- **Typing needed**: "This function/component lacks explicit types — please add interfaces in `lib/types/todo.ts` or add a clear type annotation."
- **State mutation**: "It looks like this mutates the store directly. Please use immutable updates or the store's updater API to avoid subtle bugs." 
- **Accessibility**: "Please add a label or `aria-label` for this input/button and ensure keyboard focus order is maintained." 
- **Formatting / Lint**: "Run the formatter/linter and ensure no new warnings are introduced."

## When to Add/Update Tests

- Add unit tests whenever logic changes in `lib/logic` or `lib/store` behavior changes.
- If UI changes alter rendering logic, add a small component test or snapshot (keep snapshots minimal).

## Example Prompts for Copilot (use as starting points)

- "Implement a pure function in `lib/logic/todoLogic.ts` to toggle a todo's completed state immutably and add unit tests in `tests/logic/todoLogic.test.ts`."
- "Refactor `app/components/TodoList.tsx` to avoid re-renders when toggling a single todo; keep API and behavior unchanged."
- "Add TypeScript types for the todo shape in `lib/types/todo.ts` and update usages across the store and components."

## When Not to Change

- Do not change global layout semantics in `app/layout.tsx` without discussion.
- Avoid large dependency additions for small fixes; prefer small, focused improvements.

---
If you want, I can also add a short PR template or commit-msg guidance next. Request a commit and I will create it.
