---
name: surprise-bill-facts
description: "Checks a billing question against the statement. Use when writing about a surprise medical bill, a facility fee, or an unknown charge."
license: MIT
---

# Surprise bill

The provider and the amount are copied from the statement. No diagnosis.

This is for People questioning a bill they did not expect. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "North Clinic facility fee 220 on 2026-02-18. Account 19.",
  "anchor": "facility fee",
  "fact": "North Clinic",
  "draft": "North Clinic billed a facility fee of 220 on 2026-02-18 for account 19. What is it for?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
