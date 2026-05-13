# Fix Vite CSS build error: `@import must precede all other statements`

## Information gathered
- `taskflow/frontend/src/index.css` currently has `@tailwind ...` directives first, then `@import url('https://fonts.googleapis.com/...')`.
- Vite/CSS tooling errors with: `@import must precede all other statements (besides @charset or empty @layer)`.

## Plan (code changes)
1. Move the Google Fonts `@import` rule to the very top of `taskflow/frontend/src/index.css`, before any `@tailwind base;`, `@tailwind components;`, or `@tailwind utilities;`.
2. Keep the rest of the file unchanged.

## Dependent files to edit
- `taskflow/frontend/src/index.css`

## Followup steps
1. Re-run the frontend build/dev to confirm the error is gone.

## Status
- ✅ Frontend build succeeded after moving @import to the top.


