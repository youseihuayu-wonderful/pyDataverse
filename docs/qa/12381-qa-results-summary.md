# QA Results: PR #12381 / Issue #11537

## Environment
- Local Docker via OrbStack
- Command: `mvn -Pct clean package docker:run`
- Branch: `11537-featured-items-retrieve-image-bug`
- Commit: `d45be966476c1e4023de93ea977211f8f87f9ccf`
- App: locally built `gdcc/dataverse:unstable`
- Date: 2026-08-05

## Philip scope
- No remote QA URL
- Local Docker
- API first (SPA frontend app not required for this round)

## Results
| Test | Result |
|------|--------|
| Creator downloads unpublished featured-item image (`?key=`) | PASS — HTTP 200 image/png |
| Unrelated user downloads same image | PASS — HTTP 204 |
| After publish regression | PASS — HTTP 200 |
| IT `DataversesIT#testListFeaturedItems` | PASS — Tests run: 1, Failures: 0 |
| SPA request path (session cookie / `<img>`, after enabling `api-session-auth`) | PASS — creator 200 / unrelated 204 |

## Verdict
Ready to merge from an API QA perspective.

## Files
- `PHILIP-FULL-REVERIFY.txt` — full Philip checklist
- `SPA-VERIFICATION-REPORT.txt` — SPA session/`<img>` path
- `pr-12381-qa-comment.md` — draft PR comment
- `it-testListFeaturedItems.log` — IT run log
