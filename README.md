# interview-slot-times

Candidates repeating the slots a recruiter offered.

The slots stay in the order given, and the times increase.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/interview-slot-times
```

Manual:

```bash
cp -r skills/interview-slot-times ~/.claude/skills/interview-slot-times
```

## Command

```bash
python skills/interview-slot-times/scripts/check.py check skills/interview-slot-times/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
