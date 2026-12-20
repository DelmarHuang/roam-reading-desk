# Development and verification

Treat the current repository, requested scope and actual package scripts as authoritative. Read relevant existing code, tests and README before edits. Reproduce defects with synthetic fixtures, add a focused regression test, fix only causes within scope and rerun affected and full checks. Do not waive failures or describe an unrun test as passing. Never test destructive operations on a real Roam graph. Preserve existing settings, UIDs, children, references, native editing and user data. Distinguish built, tested, installed, released and live-client verification. Use isolated branches; no automatic merge, release, version bump, graph modification, licensing or permission changes.

## Reading Desk

- Install locked dependencies with `npm ci`, run `npm test` and `npm run package` (which builds). Verify the generated zip integrity, internal package version, a single reading-desk root, extension JS/CSS, README and licenses; do not install or upload it merely to test packaging.
- Verify affected heading navigation, annotation/native comments, marks and questions, EPUB import/progress, user-approved repair preview consistency, external-reference deletion safeguard, disable/pause, panel size and Folio integration. Use fixtures/test graphs, not live user notes; no actual destructive graph tests.
- Verify actual native interactions separately from test runner results and report any untested clients. 
