---
name: case-study-proof
description: "Requires a problem, an action, and a result whose numbers come from the project notes. Use when writing a case study, a portfolio piece, or a project story."
license: MIT
---

# Case study proof

The result may use only numbers that are in the notes.

This is for People writing a portfolio story. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the project notes. Draft problem, action, and result from them.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "problem": "The signup form dropped people on the second step.",
  "action": "I removed two fields and moved the password step later.",
  "result": "Completion rose from 40 percent to 55 percent.",
  "notes": "Completion was 40 percent and then 55 percent."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the three parts and the notes line each number came from.

Ask: Ship it, or change it?
