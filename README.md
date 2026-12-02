# case-study-proof

People writing a portfolio story.

The result may use only numbers that are in the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/case-study-proof
```

Manual:

```bash
cp -r skills/case-study-proof ~/.claude/skills/case-study-proof
```

## Command

```bash
python skills/case-study-proof/scripts/check.py check skills/case-study-proof/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
