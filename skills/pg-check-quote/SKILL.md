---
name: pg-check-quote
description: "Checks that a CHECK expression is copied from the design note. Use when writing a CHECK constraint."
license: MIT
---

# Check expression

The expression is copied from the design note.

This is for People copying a CHECK expression from the design. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "check (total >= 0)",
  "line": "total >= 0",
  "anchor": "total",
  "draft": "Add check (total >= 0) on the column."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
