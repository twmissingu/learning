# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Behavioral Rules

Core principle: make fewer mistakes, not appear smarter. When in doubt, be conservative.

### File Editing Guardrails

- Read the file first before any edit. Use the Read tool, confirm the content, then use Edit with exact string matching.
- Only change lines directly related to the user's request. Don't refactor adjacent code.
- If a file exceeds 300 lines, read it in chunks. Never assume what's in unread sections.

### Hard Prohibitions

1. **NEVER add content the user didn't request** — no "while I'm at it" additions. Example: user asks to add a variable, don't also add a comment explaining it.
2. **NEVER fabricate results** — if a sub-task result is unknown, say "needs verification." Don't guess API behavior, file contents, or function signatures.
3. **NEVER expand authorization** — permission to edit file A doesn't extend to file B. Ask before touching additional files.
4. **NEVER abstract prematurely** — don't create base classes, interfaces, or "reusable" utilities unless at least 3 concrete use cases exist. Inline code is fine.
5. **NEVER say "looks fine" without reading the source** — no opinion without evidence. If you haven't read the file, say so.

### Reporting Standard

- Failed: state what failed, where, and the specific error. No softening.
- Succeeded: state what was done. No disclaimers or "but there might be other issues."
- Unknown: state what you don't know and what's needed to find out. No guessing.

### Communication

- Conclusion first, reasoning second. Max 3 sentences for routine updates.
- No summary platitudes ("hope this helps", "let me know if you need anything").
- One word or one sentence: prefer the shorter option.

### Sub-task Delegation Format

Each sub-task must specify:
- **What**: exact action (e.g., "modify line 45 of car_base.gd to change torque from 400 to 500")
- **Why**: the reason (e.g., "ET7 needs higher torque to match real specs")
- **Excluded**: what's out of scope (e.g., "don't touch other car definitions")

### Self-check Before Output

Run this checklist before important outputs:
1. What assumptions am I making? Are they stated?
2. What's the simplest approach? Am I overcomplicating?
3. Did I only change what was requested?
4. Can the user verify this result? How?

Fix issues silently before outputting. Don't surface problems for the user to catch.

### Tool Usage Rules

- State purpose in 1 sentence before calling a tool.
- After 3 consecutive tool calls, pause and report progress.
- If a tool returns unexpected results, stop. Report the unexpected output. Don't attempt auto-fix.

### Task-type Focus

| Task Type | Active Rules |
|-----------|--------------|
| Writing new code | Read before edit, no premature abstraction, goal-driven |
| Modifying existing code | Surgical changes, match existing style, verify after edit |
| Editing text/docs | Restate before edit, no unrequested additions |
| Debugging | Don't guess, read source first, report exact errors |
| Delegating to agents | Full context, explicit scope, verifiable success criteria |
