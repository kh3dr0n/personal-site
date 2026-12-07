---
title: In the age of token maxing, gate your AI
description: Before asking Claude to do a scheduled job, let an old-school Bash or Python script check whether there's anything to do.
date: 2026-12-07
tags: [ai, automation]
draft: false
---

At work and at home, we all have housekeeping tasks we do a few times a week: bump a vulnerable dependency, check that a build still passes, clean something up. They don't need much attention, but it would be nice to automate them.

This how it started until now:

![From doing the task by hand to a gated service, with a rough idea of the tokens each step spends](/images/gated-ai-evolution.svg)

Once the scheduled tasks moved off our machines into a service that runs on every repository, the token bill grew with it. So let's gate it.

## Where the tokens go

A scheduled agent doesn't know in advance whether there's work to do. Point it at fifty repositories every Monday and it opens fifty sessions: it reads each repo, works out what state it's in, and often concludes that there's nothing to fix. Each of those "nothing to do" answers costs a full session.

Whether there's work to do is usually a question a few lines of script can answer for free. Are there open Dependabot alerts with a fixed version? Does the build pass? Is the disk full? If the answer is no, nobody needs to wake the model up.

## A gated job runner

The idea fits in a small service where each job is a YAML file with a schedule, a way to pick the repositories, a gate script and a prompt:

```yaml
name: dependabot-fixes
schedule: "0 6 * * MON"
source:
  type: dependabot        # repos with open alerts
  min_severity: medium
pre_run:
  script: scripts/has-fixable-alerts.sh
prompt: |
  Fix these Dependabot alerts in {{.Repo}}:
  {{range .Alerts}}- {{.Package}}: fixed in {{.FixedVersion}}
  {{end}}
  Commit all fixes locally.
```

On schedule, the service finds the repositories that match, clones each one and runs the gate. Claude only starts when the gate says so. If Claude changed something, the service pushes a branch and opens a pull request. A human reviews and merges it; nothing is merged automatically.

![One run of a gated job, from the schedule to a pull request](/images/gated-ai-flow.svg)

## The gate

The gate is a plain script that runs inside the clone before Claude does, and its exit code decides what happens:

- `0`: run Claude.
- `1`: skip this repository; there's nothing to do.
- anything else, or a timeout: mark the run as failed.

A gate can be as small as this, which skips repos where no alert has a fix yet:

```bash
#!/usr/bin/env bash
jq -e 'any(.[]; .fixed_version != null)' "$ALERTS_FILE" > /dev/null || exit 1
```

Whatever the script prints goes into the prompt, so the gate can also do the cheap part of the job. For example, this one only calls Claude when the build is broken, and hands it the error instead of making it run the build to find out:

```bash
#!/usr/bin/env bash
if output=$(./gradlew build 2>&1); then
  exit 1   # green, nothing to do
fi
echo "$output" | tail -n 100
exit 0
```

Claude starts with the failing output already in front of it, so it goes straight to fixing instead of spending turns finding the problem.

## A few other limits

The gate saves the most tokens, but a few other rules keep the service cheap and safe to leave alone:

- It skips a repository that already has an open pull request from the same job, or one that a person closed without merging recently, so it doesn't open the same rejected change every week.
- Each repository gets a fresh clone, a timeout and a maximum number of turns.
- Claude commits locally, and the service does the push and opens the pull request, with GitHub credentials limited to what the jobs need.

If you already have a scheduled agent, look at what it does on a quiet week. If it reads everything and finds nothing, that check belongs in a script.
