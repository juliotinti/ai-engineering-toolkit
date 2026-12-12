# Commit Message Guide
 
## Format
 
```
<type>(<scope>): <description in imperative mood>
 
[body]
 
[footer(s)]
```
 
- **scope**: a noun naming the section of the codebase affected, in parentheses. Omit only if the change is truly cross-cutting and no single scope fits.
- **description**: imperative mood ("add", "fix", "extract" — not "added", "adds", or "adding"), lowercase, no trailing period.
- **body**: explain *why* the change was needed, not just a restatement of the diff. What problem existed, what was tried, what trade-off was made. This is the part that's actually useful to someone reading `git log` in six months.
- **footer(s)**: breaking changes, issue references, co-authors, as relevant.
## Types
 
- `feat` — adds a new feature
- `fix` — a bug fix
- `improve` — a code change that neither fixes a bug nor adds a feature (refactor, cleanup, extraction)
- `test` — adds or corrects tests
## Examples
 
```
feat(user-profile): implement profile picture upload
 
Users previously had no way to personalize their profile beyond a
display name. Adds an upload endpoint with size/type validation and
wires it into the existing profile settings page.
```
 
```
fix: resolve issue with incorrect date formatting
 
Dates rendered in the user's local timezone instead of UTC, causing
off-by-one-day errors near midnight for users west of UTC.
```
 
```
improve(payment): extract payment processing logic into a separate module
 
The payment logic was embedded directly in the checkout controller,
making it untestable in isolation and coupling it to HTTP concerns
it didn't need.
```
 
```
test(auth): add unit tests for authentication service
 
The authentication service had no direct test coverage; regressions
were only caught via slower integration tests, if at all.
```
 
## When generating a message
 
Base it on the actual diff (`git diff`, or the changes discussed in the conversation), not a guess at what a typical change of this type looks like. If the diff spans concerns that don't share one scope or one clear "why," say so and propose splitting into multiple commits rather than writing one message that papers over unrelated changes.
