# region-choice

People placing a service in a region the account uses.

The region is one of the account regions.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/region-choice
```

Manual:

```bash
cp -r skills/region-choice ~/.claude/skills/region-choice
```

## Command

```bash
python skills/region-choice/scripts/check.py check skills/region-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
