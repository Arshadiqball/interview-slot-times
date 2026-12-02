---
name: interview-slot-times
description: "Checks interview times against the order they were offered. Use when replying with the slots you can do."
license: MIT
---

# Interview slots

The slots stay in the order given, and the times increase.

This is for Candidates repeating the slots a recruiter offered. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the entries with clock times in the order they happened.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "at": "10:00",
      "note": "First slot with Nia"
    },
    {
      "at": "11:30",
      "note": "Second slot with Nia"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the log in time order.

Ask: Ship it, or change it?
