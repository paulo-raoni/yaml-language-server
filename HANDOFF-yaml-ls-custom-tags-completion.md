# Handoff: custom tags block other completions (redhat-developer/vscode-yaml#237)

- Fix branch (fork): `paulo-raoni/yaml-language-server:fix/custom-tags-completion`
- Base: `redhat-developer/yaml-language-server` `main` @ `bf8ebb5`
- Commits (DCO, author `Paulo Raoni <25442106+paulo-raoni@users.noreply.github.com>`):
  - `791cbea` fix: only suggest custom tags where a tag can be typed
  - `b9316b8` test: cover custom tag completion in sequences and assert empty results
- Prepared on 2026-11-30.

## 1. Which issue and why

**redhat-developer/vscode-yaml#237**: "vscode auto-completion does not work when using yaml custom tags."

- Open since 2019, label `bug`. Reconfirmed on 2026-02-26 (VS Code 1.109.5, vscode-yaml 1.20.0).
- The fix belongs in this repo (the language server), not in vscode-yaml.
- Root cause, confirmed in the code: `YamlCompletion.doComplete` (`src/languageservice/services/yamlCompletion.ts`) calls `getCustomTagValueCompletions` for **every** completion request whenever `customTags` is set, whatever the cursor position or the word being typed, and inside comments too. So the server never returns an empty list.
- Why that matters: VS Code shows word-based suggestions only when no provider returns items. Every request is non-empty, so word-based suggestions (resource names, etc.) never appear. That matches the 2020 maintainer hypothesis (JPinkney) and the reporters' symptom ("as soon as you introduce custom tags, quick suggestions break").

Other candidates considered:
- **yaml-language-server#1216** ("Map comment with trailing content" on complex keys): labeled `upstream`. The maintainer points at eemeli/yaml#646, and eemeli/yaml itself rejects the input, so the cause is in the `yaml` parser, not in this repo. Discarded.
- **Sweep of open `bug` issues with no assignee** (17 issues): none has a linked PR. Most are old, upstream (`yaml` package: #1145, #1216), CI-only (#1352), or support questions. None looked like a better first target than #237.

## 2. Duplicate / claim check (2026-11-30)

| Item | Result |
|---|---|
| vscode-yaml#237 assignee | none |
| vscode-yaml#237 linked PRs / branches | none ("No branches or pull requests") |
| vscode-yaml#237 "I'll take this" / "working on it" | none; last comment 2026-02-26 (reconfirmation) |
| yaml-language-server PRs matching `customTags` | #1262, #1255, #983, #955, #495: all closed/merged, none about this bug |
| yaml-language-server#1216 | no assignee, no PR; labels `bug`, `upstream` |

Checked through the public GitHub web pages (this session had no API access to the upstream repos). **Re-check right before opening the PR.**

## 3. What changed

`src/languageservice/services/yamlCompletion.ts` (1 line changed, 1 added):

```ts
const canBeTag = currentWord === '' || currentWord.startsWith('!');
if (this.customTags && this.customTags.length > 0 && canBeTag && !isInComment(doc.tokens, offset)) {
  this.getCustomTagValueCompletions(collector);
}
```

- Custom tags are offered only when the word being completed is empty or starts with `!`, and never inside a comment.
- `currentWord` and `isInComment(doc.tokens, offset)` were already computed and used in the same function.

`test/autoCompletion.test.ts`: new `describe('Custom tags completion')` with 7 tests:
- tags offered for: empty word after `key: `, `key: !R`, flow sequence `key: [!R`, block sequence `- !R`;
- tags not offered, and the whole list empty, for: `key: !Ref MyBu`, `key: abc`, `# !R`.

Behaviour notes (for reviewers):
- **Partial fix.** At empty-word positions (after `key: `, blank lines, after `- `) the tags are still returned, so word-based suggestions are still suppressed there. This keeps tags discoverable. A stricter variant (offer tags only when the word starts with `!`) is a one-token change if maintainers prefer it.
- Typing `Ref` without the `!` no longer suggests `!Ref`.
- When a schema is attached, schema completions still fill the list (expected; out of scope).
- Not changed: the `"!R` (double-quoted) case still offers tags. That bug existed before this change; `'!R` no longer does.

## 4. What ran and the results

All runs were in this cloud session: Node v22.23.5, `npm ci`.

| Command | Result |
|---|---|
| New tests on **unfixed** source (src change stashed), `node --test out/test/autoCompletion.test.js` | 131 pass, **3 fail** (the 3 negative tests), as expected |
| Same file with the fix | pass, 0 fail (1 pre-existing skip) |
| `npm run lint` (`eslint --max-warnings 0`) | clean |
| `npx prettier --check` on the changed files | clean |
| `npm run build` (clean + lint + compile) | exit 0 |
| `npm test`, full suite, final branch state | **1408 tests, 1403 pass, 0 fail, 0 cancelled, 5 skipped** (skips pre-existing) |

Not run:
- Manual end-to-end check in VS Code with vscode-yaml. No GUI here; the client fallback behaviour is inferred from VS Code's documented word-based suggestion behaviour.
- `npm run coveralls` / c8 coverage, and `npm run check-dependencies`. Not needed for this change.
- Only noise: a harmless `SYNCKIT_GUARD_ORDERING` Node warning during lint/test.

Who did what (workflow note):
- Orchestration, root-cause analysis, verification (re-ran fail-before/pass-after, lint, build, full suite), commits, push and this handoff: main session (Opus).
- Fix and first tests: subagent, Sonnet.
- Independent diff review: subagent, Opus, effort medium. Verdict "ship with changes": tighten the negative tests, add sequence tests, describe as a partial fix.
- Test tightening after the review: subagent, Sonnet.

## 5. PR title and body

**Title:**

```
fix: only suggest custom tags where a tag can be typed
```

**Body:**

```markdown
### What does this PR do?

When `customTags` is configured, `doComplete` added the custom tag items to **every** completion result, whatever was being typed, and even inside comments. So the server never returned an empty list. VS Code only falls back to word-based suggestions when no provider returns items, which is why users see their usual suggestions disappear as soon as they set `yaml.customTags`.

This change only offers custom tags when the word being completed is empty or starts with `!`, and never inside a comment.

- `key: !R` → `!Ref`, `!Sub`, … (unchanged)
- `key: ` / `- !R` / `[!R` → custom tags (unchanged)
- `key: !Ref MyBu`, `key: abc` → no custom tags; with no schema the list is now empty, so the editor's word-based suggestions show again
- `# !R` (comment) → no custom tags

Notes:
- Tags are still offered at empty-word positions (e.g. right after `key: `) to keep them discoverable, so this only partially addresses the issue. If you would rather require the `!` prefix, it is a one-token change.
- Typing `Ref` without the leading `!` no longer suggests `!Ref`.

### What issues does this PR fix or reference?

Partially addresses redhat-developer/vscode-yaml#237

### Is it tested? How?

Added a `Custom tags completion` suite to `test/autoCompletion.test.ts` (7 tests). The 3 negative tests fail without the fix and pass with it. `npm run build` and `npm test` pass locally (1408 tests: 1403 pass, 5 skipped, 0 failed).

AI assistance: I used an AI coding assistant (Claude) to help find the root cause, write the change and tests, and review the diff. I reviewed and verified the result myself and take responsibility for it.
```

## 6. Comment for the issue (vscode-yaml#237)

Post this only after the PR is open, and replace `<PR_NUMBER>`:

```markdown
I looked into this on the language server side: when `customTags` is set, the server adds the tag items to every completion result (even while you type a plain word or inside a comment), so it never returns an empty list and VS Code never falls back to its word-based suggestions.

I opened redhat-developer/yaml-language-server#<PR_NUMBER> so that custom tags are only suggested when the current word is empty or starts with `!` (and not in comments). It's a partial fix: right after `key: ` the tags are still offered, so they stay discoverable.
```

## 7. `gh` commands (run on your machine)

Re-check that the issue is still unclaimed and has no PR:

```bash
gh issue view 237 --repo redhat-developer/vscode-yaml --comments
```

```bash
gh pr list --repo redhat-developer/yaml-language-server --state all --search "customTags"
```

Look at the branch and confirm the DCO sign-off:

```bash
git fetch https://github.com/paulo-raoni/yaml-language-server.git fix/custom-tags-completion && git log --format='%h %an <%ae>%n%b' FETCH_HEAD~2..FETCH_HEAD
```

Save the PR body from section 5 to `pr-body.md`, then open the PR:

```bash
gh pr create --repo redhat-developer/yaml-language-server --base main --head paulo-raoni:fix/custom-tags-completion --title "fix: only suggest custom tags where a tag can be typed" --body-file pr-body.md
```

After the PR exists, comment on the issue (save section 6 to `issue-comment.md` and fill in the PR number):

```bash
gh issue comment 237 --repo redhat-developer/vscode-yaml --body-file issue-comment.md
```
