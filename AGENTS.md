# disk_organiser — contributor instructions

Read [README.md](README.md) and [STATUS.md](STATUS.md) before changing the project. Inspect relevant code and callers. Preserve existing interfaces, work in progress and safety checks. Keep changes focused. Justify new dependencies and update lockfiles with the project toolchain. Never commit credentials, local configuration, sensitive user data or generated build products.

## File safety

Read [Guided copies](docs/GUIDED-COPIES.md) before touching file operations. Safety acceptance remains on hold. Default operation is local and read-only. Display the proposed layout, reasons, scope and uncertainty. Keep originals, copies and journals. Never infer permission to move, delete, restore or retry from a preview, a duplicate match or a persisted journal.

The restricted copy path is for explicitly opted-in synthetic development tests only. Preserve the fresh in-process preview, explicit approval and all source, destination and journal checks. Keep legacy execution and automatic removal disabled by default. Test interruption, tampering and failure paths. A successful build does not establish safety.

## Implementation

Follow [the development guide](docs/DEVELOPMENT.md). Keep the backend compatible with Python 3.12 and preserve dual-import fallbacks. Maintain the web client separately. Update API docs and OpenAPI alongside route changes. Keep filesystem access scoped. Avoid exposing private filenames or contents to external services. Treat old model-selection and preference examples as design sketches unless the implementation supports them.

## Checks

Use `pytest -q backend/tests` for backend changes. Run `npm test --silent` and `npm run format:check` for the frontend. For visual tests run `npm run start` and then `npm run test:visual` in a second terminal. Report platform-specific gaps and retain release holds until separately resolved.

Preserve rollback, confirmation, access and privacy controls. Only commit, branch, open a pull request, tag, publish or release on explicit request. Obtain explicit authorisation for destructive operations or history changes. Keep version sources, release notes and packaging consistent when preparing a release. Never claim an unrun check passed or discard a failing test.

## Verification and status

Test changed behaviour, including failures. Start with the focused check and broaden for integration or release risk. Update affected documentation. Report changes, checks run and remaining risks concisely in British English.

Keep [STATUS.md](STATUS.md) current when behaviour, development instructions, risks, verification or next steps change. Record decisions and gaps in the current snapshot. Maintain relevant inline SVG diagrams and visually check labels and arrows. Update both the opening and closing `Last updated: YYYY-MM-DD HH:MM` lines together using Montevideo local time and the existing format.
