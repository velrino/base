---
name: commit-message
description: Write or check Git commit messages using a contextual emoji, an uppercase scope in brackets, and a short English description. Use in repositories that adopt this convention.
---

# Commit messages

Use `EMOJI [CONTEXT] DESC` for the subject. Choose an emoji that fits the change, put the actual affected area in uppercase brackets, and start the short English description with a verb. Follow repository instructions and use an exact subject when the user supplies one.

Use `[BACKEND]` for general server work and a more specific scope such as `[API]`, `[DB]`, or `[AUTH]` when it helps readers locate the change. For a feature spanning frontend and backend, use the feature as the scope, such as `[SEARCH]`.

| Change | Example |
| --- | --- |
| Project start | `🚀 [PROJECT] Start project` |
| Server setup | `🏗️ [BACKEND] Set up the server` |
| API feature | `✨ [API] Add search endpoint` |
| Feature across layers | `✨ [SEARCH] Show results as users type` |
| Design | `🎨 [FRONTEND] Refine the mobile layout` |
| Accessibility | `♿ [FRONTEND] Add keyboard navigation` |
| Database | `🗃️ [DB] Add search indexes` |
| Integration | `🔌 [PAYMENTS] Connect checkout provider` |
| Analytics | `📊 [ANALYTICS] Track completed checkouts` |
| Bug fix | `🐛 [BACKEND] Fix duplicate job creation` |
| Refactor | `♻️ [FRONTEND] Simplify search rendering` |
| Performance | `⚡ [SEARCH] Reduce query latency` |
| Documentation | `📝 [DOCS] Document commit conventions` |

For new commits, write a brief English body explaining what changed and why. Codex must include `Co-authored-by: Codex <codex@openai.com>` on commits it creates or amends. When amending, preserve the human author, existing co-authors, and message content outside the requested edit. Avoid duplicate trailers.

Use this convention for authorized Git actions. Drafting or checking a message does not authorize a commit, amend, or push.
