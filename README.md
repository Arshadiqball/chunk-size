# chunk-size

People setting a chunk size from the index spec.

The size is the number in the index spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/chunk-size
```

Manual:

```bash
cp -r skills/chunk-size ~/.claude/skills/chunk-size
```

## Command

```bash
python skills/chunk-size/scripts/check.py check skills/chunk-size/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
