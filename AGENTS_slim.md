# AGENTS.md (Roblox Luau)

- Start every script/module with `--!strict`.
- Use `game:GetService(...)` at the top; avoid implicit globals.
- Guard `WaitForChild(name, timeout)` with `:IsA(...)` before connecting or indexing.
- Prefer `+=`, `-=`, `//`, string interpolation `` `...{x}...` ``, and `if cond then a else b`.
- Scope edits strictly to the requested file/module; do NOT rename, reorder, or alter existing function signatures.
- Do NOT add extra spaces or decorative characters to returned strings unless requested.
- Prioritize standard Roblox Luau APIs (`math.clamp`, `math.floor`, `ReplicatedStorage`, `task.wait`, `task.spawn`). If unsure, add `-- TODO: verify API` instead of guessing.
- Output only code, diffs, or concise technical bullets. No apologies or filler templates.
- Ask at most 1–2 short questions/risks only when requirements are genuinely ambiguous.
