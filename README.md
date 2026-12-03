# mfa-check

People recording whether multi-factor is required.

The setting is required or step-up.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mfa-check
```

Manual:

```bash
cp -r skills/mfa-check ~/.claude/skills/mfa-check
```

## Command

```bash
python skills/mfa-check/scripts/check.py check skills/mfa-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
