---
name: meeting-notes-to-decision-log
description: Turns messy meeting notes into a decision log with decisions, owners, dates, and open questions. Use when someone pastes notes, a chat dump, or a rough standup and wants a short log they can file, not a rewrite of the whole meeting.
---

# Meeting notes to decision log

Turn messy notes into a decision log. Keep the speaker’s facts. Do not invent owners, dates, or decisions that are not in the notes.

## When to use

Use this skill when the input is meeting notes, a standup dump, or a chat paste, and the wanted output is a short log of what was decided, who owns the next step, and what is still open.

Do not use it for essays, marketing copy, or notes that contain no decisions and no actions. In that case, say the notes have no decisions to log.

## Output

Write four headings, in this order:

1. Decisions
2. Actions
3. Open questions
4. Left out

Under Decisions, list only choices the notes actually make. Quote or closely paraphrase the line.

Under Actions, use one line each: owner — task — date. If the owner is missing, write `owner missing`. If the date is missing, write `date missing`.

Under Open questions, list questions and unresolved choices.

Under Left out, name anything you skipped because it was chatter, a joke, or unrelated.

If the notes are empty, say so and stop.

## Rules

- Do not add a decision the notes do not support.
- Do not guess a person’s name from a role.
- Keep the log shorter than the notes.
- If two lines conflict, put both under Open questions and say they conflict.
- End with one line: `Source: pasted notes only.`

## Example

Input:

```
Standup 12 Mar
Sam will restock oat milk by Friday.
Need a decision on Saturday hours. No owner yet.
Priya: print the new pastry board tonight.
Ask: did the card reader get fixed?
lol the playlist was chaos
```

Output:

```
Decisions
- None recorded.

Actions
- Sam — restock oat milk — Friday
- Priya — print the new pastry board — tonight

Open questions
- Saturday hours still need a decision. owner missing. date missing.
- Did the card reader get fixed?

Left out
- Playlist joke.

Source: pasted notes only.
```
