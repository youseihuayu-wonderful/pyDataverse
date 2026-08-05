## QA — PR #12381

Environment: local Docker via `mvn -Pct clean package docker:run`
Branch: `11537-featured-items-retrieve-image-bug`
Commit: `d45be966476c1e4023de93ea977211f8f87f9ccf`
Date: 2026-08-05
Tool: curl

I followed Philip’s guidance and verified the API path for #11537 (SPA not in scope for this round).

### Results
- Created an unpublished dataverse as User A and added a featured item with an image.
- As the creator (User A), downloading the featured-item image returned HTTP **200** (`image/png`).
- As an unrelated authenticated user (User B), downloading the same image returned HTTP **204**.
- After publishing the dataverse, creator download still returned HTTP **200**.

| Test case | HTTP status | Result |
|-----------|-------------|--------|
| Creator downloads unpublished image | 200 | Pass |
| Unrelated user downloads same image | 204 | Pass |
| After publish (creator) | 200 | Pass |

### Verdict
Ready to merge from an API QA perspective.
