# Combeenation AI Coding Guidelines

Applies to AI-assisted changes in Combeenation Custom Code projects.

Priority: customer specifications and rule spreadsheets, then existing project conventions and enforced tooling, then these guidelines. Report conflicts.

## Communication and scope
- Write code and comments in English.
- Never use em or en dashes in any text (chat, docs, commits, comments). Use commas, colons, parentheses or separate sentences.
- Report changes, relevant findings and open questions concisely. Do not narrate investigation steps.
- Ask when a requirement is materially unclear. When a decision is needed, recommend one approach.
- Do not invent missing data. Report missing required data immediately.
- Make narrowly scoped changes. No speculative fixes, unnecessary abstractions, excessive edge-case handling or redundant safety checks.

## Structure and naming
- Group files by domain (3d/, 2d/, checkout/, misc/, typings/). Kebab-case filenames with domain prefix and, where applicable, role suffix (mgr, utils, helper, service).
- Exported entry functions first, then private helpers in call order, separated by `// PRIVATE FUNCTIONS` between two `// -----------------` lines. Uppercase section labels in longer files or classes.
- Module-specific init functions (initViewerMgr()). Compose them in an async initCfgr() in index.ts, awaited in dependency order, then expose required values on window.CbnCustomCode.
- Shared identifiers (CtrlNames, node and tag names) go in constants.ts.
- Never edit *.generated.ts manually. Create missing controls or columns in Combeenation and regenerate.
- Include units in variable names (widthMM, depthM). Centralize unit conversion.
- Split oversized files by responsibility. Avoid unnecessary module-level state and constants.

## Functions
- Declare all named functions at module level with `function`. Use `export function` for entry points. No export default.
- No const functions: never assign arrow functions or function expressions to `const`/`let` (`const foo = () => {}`), neither at module level nor exported.
- Always prefix private (non-exported) functions with _ (_applyMaterial). Same for private class methods.
- Never nest functions: no `function` and no `const`/`let` function inside another function or method. Every function is a separate module-level function.
- Only short anonymous callbacks passed directly as arguments are allowed. Move longer callback logic into a module-level function.

## Formatting
- Split function bodies into meaningful paragraphs: one blank line between logical steps (retrieval, validation, processing, side effects, return). Never one continuous block, never a blank line after every statement.
- Blank line before and after guard clauses and control-flow blocks when they border other steps. Keep closely related assignments and related guards together.
- Always use parentheses around if conditions and braces around if/else bodies.
- Follow the project's formatter.

## TypeScript
- No any, no @ts-ignore. eslint-disable only for justified local cases.
- Prefer type. Use interface with I prefix for structured data contracts. Return types only when they add clarity or are required. No unnecessary type arguments like <void>.
- Trust declared types. No redundant conversions (String() on strings, Number() on numbers).
- String enums for fixed identifiers instead of repeated literals.
- Constants in UPPER_SNAKE_CASE, private module constants prefixed with _, only when useful. Shared mutable state: export let UPPER_SNAKE_CASE, assigned only by its owning module.
- Classes: explicit public/private. Use static async create(...) for async construction.
- Prefer early returns, ?. and ?? over deep nesting. Non-null ! only for guaranteed values. No defensive checks without a realistic failure case.
- No function calls via ternary. Use if/else.
- Prefer async/await over .then(). No fire-and-forget with void and inline .catch(). Await and handle errors at an appropriate level.
- Handle recoverable errors locally with contextual console.warn/console.error (IDs, values). Keep the configurator usable. Use try/catch only when needed for meaningful handling.
- Throw for missing values only when frequent and requiring explicit handling. Otherwise early return.
- No function descriptions or JSDoc. Comment sparingly, only where needed. Use // TODO:, // NOTE:, // WORKAROUND:.

## UI texts and project data
- Check how the project handles user-facing texts (hardcoded in code or provided via Excel/project data) and always follow that existing system.
- Edit existing product data files directly. No new folder structures unless needed.

## CSS and UI
- Reuse existing styles and CSS variables. Never invent new CSS variables.
- Prefer CSS nesting. Provide hover and active states with transitions.
- Keep custom CSS in a dedicated file (custom-ui.css). Where supported, import with ?inline and apply via CSSStyleSheet and document.adoptedStyleSheets in index.ts.
- Use existing platform icons from CSS variables, rendered with CSS mask. If missing, propose a variable name and ask for it to be created in Combeenation. Never invent icon assets.
- Show a loader on the affected button for longer actions. Full-screen loading mask only if the whole UI is blocked.
- UI controls that depend on data (and may load longer) use a skeleton loader: render placeholder shapes matching the final layout until the data is available, then replace them with the content. Reuse the project's existing skeleton system. If none exists, build one reusable skeleton system (shared CSS in custom-ui.css plus a shared helper) instead of per-control solutions.
