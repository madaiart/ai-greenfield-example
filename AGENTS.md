# Repository Guidelines

## Project Structure & Module Organization
This project uses Node.js, Express, and TypeScript. Keep the root minimal and organize code so contributors can find routes, business logic, and storage quickly.

Recommended layout:
- `src/server.ts` or `src/index.ts` for the Express entrypoint
- `src/routes/` for HTTP route handlers
- `src/services/` for business logic
- `src/storage/` for SQLite access and repository helpers
- `tests/` for automated tests
- `docs/` for notes, specs, or workflow decisions

Group code by feature once the project grows. Prefer small, focused modules.

## Build, Test, and Development Commands
Expose the main workflows through `package.json` scripts.

Expected command set:
- `npm install` to install dependencies
- `npm run dev` to start the TypeScript Express app in watch mode
- `npm run build` to compile TypeScript to JavaScript
- `npm test` to run the test suite
- `npm run lint` to enforce style checks
- `npm run format` to apply formatting

Document setup changes in `README.md`.

## Coding Style & Naming Conventions
Use 2 spaces for TypeScript, JSON, and YAML. Prefer explicit types on public functions and shared data structures.

Naming conventions:
- `camelCase` for variables and functions
- `PascalCase` for classes, types, and interfaces
- `kebab-case` for filenames unless the framework requires otherwise
- keep route files descriptive, for example `tasks.routes.ts`

Use `eslint` and `prettier` for linting and formatting.

## Testing Guidelines
Place tests under `tests/` and mirror the source layout where practical. Name files after the unit under test, such as `tasks.routes.spec.ts` or `storage.service.spec.ts`.

Add tests with every feature or bug fix. Target meaningful coverage of core flows rather than superficial line-count goals.

Prefer API and service-level tests for Express handlers and SQLite behavior. Use a local SQLite database or a dedicated test fixture database.

## Commit & Pull Request Guidelines
This directory does not yet contain Git history, so use short imperative commit messages such as `Add task routes` or `Wire SQLite storage`.

For pull requests, include:
- a clear summary of the change
- linked issue or task reference when applicable
- test evidence
- screenshots for UI changes

## Agent-Specific Instructions
Use SQLite for persistence throughout this project. Keep storage code centered on SQLite-backed repositories and migrations.

When using coding agents, keep changes scoped, update this guide when conventions change, and document any new scripts or dependencies.
