# surprise-bill-facts

People questioning a bill they did not expect.

The provider and the amount are copied from the statement. No diagnosis.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/surprise-bill-facts
```

Manual:

```bash
cp -r skills/surprise-bill-facts ~/.claude/skills/surprise-bill-facts
```

## Command

```bash
python skills/surprise-bill-facts/scripts/check.py check skills/surprise-bill-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
