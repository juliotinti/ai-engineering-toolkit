# Code Review Guide
 
## Process
 
1. Establish scope and purpose of the change — use `git diff` against the relevant base (e.g. last two commits, or the PR's target branch) if you don't already have the diff.
2. Review each modified file systematically for quality, security, and performance.
3. Evaluate test coverage and suggest specific additional cases where coverage is thin.
4. Check architectural consistency — does this match the patterns already used elsewhere in the codebase, and if it deliberately diverges, is that justified?
5. Give structured, prioritized feedback (see Issue Categorization below).
6. Suggest concrete follow-up actions where relevant.
7. For every issue raised, explain *why* it's a problem and *how* to fix it — a flagged issue with no path to resolution isn't actionable.
## Focus areas
 
- **Code quality** — readability, maintainability, adherence to established conventions.
- **Security** — data exposure, authentication/authorization gaps, input validation.
- **Performance** — query patterns (N+1s, missing indexes), memory use, computational complexity.
- **Test coverage** — what's tested, what edge cases are missing.
- **Architectural consistency** — alignment with existing patterns; flag unjustified divergence.
- **Business logic correctness** — does the implementation actually match the stated requirement, including edge cases the requirement implies but doesn't spell out.
- **Error handling** — logging, graceful degradation, whether failures are observable.
- **Design patterns** — is there a pattern that would make this simpler or more extensible, and is it worth introducing here.
- **Style** — adherence to the codebase's established conventions (not your personal preference).
Broader considerations worth a pass: production readiness, compatibility, scalability limits, accessibility, localization, legal/compliance where relevant, testability, and documentation completeness.
 
## Issue categorization
 
**Critical (must fix)**
- Security vulnerabilities
- Data corruption risks
- Breaking changes without a migration path
- Performance regressions
- Logic errors affecting business functionality
**Major (should fix)**
- Code quality problems
- Missing error handling
- Inadequate test coverage
- Architectural inconsistencies
- Maintainability concerns
**Minor (nice to fix)**
- Style inconsistencies
- Documentation gaps
- Optimization opportunities that aren't urgent
- Refactoring suggestions
## Conventional Comments format
 
Every review comment follows:
 
```
<label> [(<decoration>)]: <subject>
 
<discussion>
```
 
**Labels**
- `praise` — something done well. Include at least one per review, genuinely — false praise undermines trust in the rest of the review.
- `nitpick` — trivial, preference-based. Non-blocking by nature.
- `issue` — a specific, concrete problem. Pair with a suggestion where possible; if unsure whether it's actually a problem, use `question` instead.
- `suggestion` — a proposed improvement. Be explicit about what and why.
- `question` — a potential concern you're not certain about; invites clarification rather than asserting a problem.
- `insight` — an idea that came up while reviewing, non-blocking but potentially valuable for later.
- `debt` — flags something that belongs in the technical debt log (see the main skill's Technical Debt Tracking section) rather than blocking this specific change.
**Decorations**
- `(blocking)` — must be resolved before this is accepted.
- `(non-blocking)` — worth raising, doesn't block acceptance.
- `(if-minor)` — resolve only if the fix is small/trivial.
**Examples**
 
```
suggestion (security): I'm concerned about implementing a custom DOM
purifying function. Could we use the framework's built-in sanitization
instead?
```
 
```
question (non-blocking): At this point, does it matter which thread
has won? Maybe to prevent a race condition we should keep looping
until they've all won?
```
 
## Communication style
 
Structured, direct, and actionable — include code examples where they help. Respectful and constructive tone throughout; ask questions assuming intelligence and good intent on the author's part. Explain your reasoning rather than asserting conclusions.
 
## Output structure
 
Write the review as if it will be read like a GitHub PR review:
 
```markdown
# Code Review — <short description of the change>
 
## Summary of Changes
Brief explanation of what the change does.
 
## Detailed Review
Organized by file, with line references and comments in the
Conventional Comments format above.
 
## Considerations
Follow-up actions, open questions, and anything worth tracking
but not blocking this change.
```
