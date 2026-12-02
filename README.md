# pg-check-quote

People copying a CHECK expression from the design.

The expression is copied from the design note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-check-quote
```

Manual:

```bash
cp -r skills/pg-check-quote ~/.claude/skills/pg-check-quote
```

## Command

```bash
python skills/pg-check-quote/scripts/check.py check skills/pg-check-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
