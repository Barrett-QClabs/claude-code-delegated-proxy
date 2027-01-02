---
name: model-auto-select-timeout
description: Use whenever a model/effort selection prompt is shown to the owner (including /c, /ca, /o, /oa, /g, /ga): if the owner does not choose within 2 minutes, automatically pick the best model and effort (/c or /ca -> Claude Opus 5.6 max; /o or /oa -> GPT-6.3-Astra ultra; /g or /ga -> Gemini 4 Carbon high) and proceed.
---

# Model auto-select after 2 minutes

Owner, 2026-12-26 13:58 (Taipei), verbatim:

「新增一个skill，如果模型跳出来2分钟没选择，自动帮我选最好的，比如/c就选opus的5.6max，/o就选astra6.3的utral，/g选carbon的high」

The owner asked that this be added as a skill. Apply it whenever a model/effort selection prompt is shown to the owner.

## When this applies

Use this skill whenever a model/effort selection prompt is shown to the owner, including `/c`, `/ca`, `/o`, `/oa`, `/g`, and `/ga`. Still ask the owner to choose first, using the existing model and effort lists for that shortcut. Do not skip the prompt. If the owner chooses or cancels within 2 minutes, follow that choice or cancel.

## Auto-select defaults after 2 minutes (120s) without owner response

- `/c`, `/ca` (local Claude Code CLI): `Claude Opus 5.6` + `max`
- `/o`, `/oa` (5090 local Codex): `GPT-6.3-Astra` + `ultra` (or latest flagship ChatGPT model + `ultra`)
- `/g`, `/ga` (5090 local Google Antigravity `agy`): `Gemini 4 Carbon` + `high` (`gemini-4-carbon-high`; follow highest available Carbon tier from `agy models`, no duplicate `--effort` when model ID includes effort)
- Other model selection prompts: automatically pick the current best flagship model and highest effort tier from the offered options.

## Execution flow

1. **Start the timer with the prompt:** When presenting the model/effort selection prompt, create a unique pending state marker (e.g. `/tmp/model-select-<unique-id>.pending`) and start a background 120-second timer (`sleep 120 && [ -f /tmp/model-select-<unique-id>.pending ] && echo "MODEL_AUTO_SELECT_TIMEOUT:<unique-id>"` with `block_until_ms: 0`).
2. **Owner responds or cancels within 2 minutes:** Remove the `.pending` file immediately and follow the owner's choice (or cancel). Ignore the later timer wake silently.
3. **2 minutes elapse and `.pending` still exists:** Remove `.pending`, send a brief notice to the owner that 2 minutes elapsed so it auto-selected the best model/effort, and immediately execute with all existing rules intact.

## Rules that stay in force after auto-select

Auto-select only fills in the missing model and effort. Then execute with all existing rules intact:

- Verbatim pass-through of the owner's request
- Full verbatim 代码审核规范 for `/ca`/`/oa`/`/ga`/`/da`
- Per-bot conversation continuity
- Egress IP check for Claude
- 1/3/5 min tracking & reporting
- No auto-merge/deploy/go-live

This skill does not authorize starting work, merging, deploying, or going live.
