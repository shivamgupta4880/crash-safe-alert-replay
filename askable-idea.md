# Task idea for Askable (draft, not submitted)

Status: draft only. Nothing here has been built, tested or sent to Askable yet.
The five fields below match `agentic_coding_submit_idea`.

## title

Crash-safe alert replay for an incident CLI

## summary

The codebase is `incidentd`, a small Node.js command-line tool (no third-party
runtime dependencies) in `/app`. It reads monitoring alerts from a JSONL log,
groups them into incidents, keeps its progress in a state directory, and writes
`incidents.json`. On a clean, ordered log it works. After a crash, a log rotation
or a late alert it loses, repeats or misgroups incidents.

The agent must repair `/app` so that
`node /app/bin/incidentd.js ingest --log <file> --state <dir> --out <file>`
meets all of these:

1. If the process dies at any point and the same command is run again, the final
   `incidents.json` is byte-identical to the one from an uninterrupted run.
2. An event id counts once, including when the repeat arrives in a later run.
3. Events up to 300 seconds late, by event timestamp, give the same incidents as
   the same events in timestamp order. Events later than that are listed under
   `rejected` in the output.
4. A warning is suppressed while a critical alert is open for the same service.
   A late critical or late resolve corrects suppression already decided.
5. If the log was rotated to `<file>.1` between runs, the unread rest of the old
   file is read before the new file. A last line with no newline is left for the
   next run.

Done means that all five hold for logs the agent has not seen, and that the
existing command-line options and output format are unchanged.

## stack

["javascript", "nodejs"]

## whyHard

Each rule is simple alone, but they share one piece of state. The read position,
the seen event ids, the open incidents and the suppression decisions must be
saved as one unit, or a crash between two writes breaks a rule that passes in
isolation. Late events also mean that a suppression decision cannot be final
until the lateness window has passed. A weak model tends to fix each symptom
separately, for example by making one file write atomic, and still fails when a
crash lands between two writes or on a rotated log.

## verification

`tests/test.sh` runs in a separate offline container and runs the agent's CLI as
an unprivileged child process. The deciding process never imports the agent's
code; it only compares output files.

- Crash check: a test-owned Node preload counts file-changing calls and exits the
  process at call number k. The test repeats this for every k, reruns the
  command, and compares the output bytes with an uninterrupted run. There is no
  timing, no signal race and no sleep.
- Ordering check: fixed event logs are shuffled within the 300-second window from
  fixed seeds and must give the same incidents as the sorted log.
- Rotation, torn last line, repeated id and suppression checks use fixed logs
  with expected results written by hand from the rules in the instruction.
- The original code must score 0 and the reference solution must score 1.

No secrets, network or model judgement are needed.

## Before building

- The difficulty target is 1 or 2 solves out of 3 by GPT-6.2 Sol. That cannot be
  measured before submitting, so it is the main risk.
- If all 3 attempts solve it, strengthen rules 4 and 5. If none do, drop rule 5.
- The "Relevant experience" section of the README must describe the applicant's
  own real experience, in their words.
