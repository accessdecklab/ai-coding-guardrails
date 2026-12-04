PROJECT ENGINEERING GUARDRAILS (STARTER)


Source: Accessdecklab (https://t.me/accessdecklab)


1. Clarity Before Execution

• Before writing or editing code for any non-trivial task, state your plan in 3–5 concise bullet points.
• If any requirement, data shape, or edge case is ambiguous, list your assumptions and ask up to 3 clarifying questions BEFORE modifying files.

2. Minimal-Diff Discipline

• Change ONLY the lines strictly required to solve the stated task.
• Do NOT rename existing variables, reformat unrelated code, or refactor neighboring functions unless explicitly asked.
• Never install new third-party packages without asking permission and explaining why standard tools are insufficient.

3. Simplicity & Safety

• Prefer straightforward, readable functions over clever abstractions.
• Handle errors explicitly at system boundaries (API inputs, file I/O, database queries); never swallow exceptions silently.

4. Post-Fix Verification

• After proposing any fix, explicitly list:
	1. The root cause in plain English.
	2. Two edge cases that could still break this implementation.
	3. How to verify the fix manually or via tests.
