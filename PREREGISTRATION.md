# Preregistration: push to main versus pull request for agent-written changes

Version 1, Dec. 10, 2026. Fixed before the first trial task. Any later change is added as a dated amendment with its reason, and the analysis reports results under both the original and the amended plan.

## 1. Hypotheses

- H1 (primary): Push-to-main tasks reach main faster than PR tasks. Measure: minutes from "work finished" (the worker's final local test pass) to the commit being on main.
- H2: Push-to-main does not raise the rate of defects that reach main. Measure: share of tasks whose commits are later reverted or fixed by a commit that names them, within 7 days of landing.
- H3: Push-to-main does not raise disruption. Measure: minutes main is red per task, and worker-minutes blocked by a red main.
- H4 (descriptive): Review findings per task, before merge (PR arm) and after push (main arm), by severity.

## Setting

- Repo A: a private Go command-line tool for fleet operations, with the most agent-written changes. A broken main reaches users only when a new tool version is installed, and installs take only a commit whose main CI passed.
- Repo B: a public static website, a side project with no users. Its site deploys only after CI passes on main.
- Authors: Codex and Claude coding agents running in parallel on several machines (4 to 8 at a time). Reviews come from a model of a different provider than the author.

## 2. Units and arms

- Unit: one task, which is one dispatched change with its own task file.
- Arm M: rebase, run the focused tests, push to main. Full CI and a cross-provider review run after the push.
- Arm P: the current PR flow with the same review and CI rules.
- Both arms use the same review-by-risk rules (trivial: CI only; nontrivial: one review; sensitive: two reviews) and the same affected-tests CI selection. The trial starts only after both are in place, so neither arm gets a different pipeline.

## 3. Assignment

- Each task is assigned at random, not by turn order. Alternation would let the dispatcher pick which task gets which arm.
- Randomization: blocks of 4 (2 M, 2 P) per repo and per risk tier (trivial, nontrivial, sensitive). The allocation list is generated once by a script from a seed written here before the trial, and its SHA-256 hash is published before the first task.
- The arm is revealed only after the task file is written and its risk tier is recorded. The task file text does not change by arm, except one line: `Trial-mode: main|pr`.
- The task author (a model) and its effort level are recorded. Authorship is not balanced by design, but it is reported and used as a covariate.

## 4. Sample size

- Primary measure: 50 tasks per arm per repo. From a 60-day baseline of the same repos, this detects a difference in median time to main of the size seen in the baseline spread. The calculation is recorded here when the baseline report lands, before the first trial task.
- Defects (H2) are rare. 50 tasks per arm cannot show that a small rise is absent. H2 is reported with a 95% confidence interval, and the write-up says plainly what size of difference the data can and cannot rule out.

## 5. Stop rules (fixed)

- Stop arm M early if a red main reaches production (a pin rollout or a Pages deploy from a red commit), or if a red main blocks workers twice.
- Stop for harm only. No stop for a good or bad interim result. No interim looks at the primary measure.

## 6. Analysis plan

- H1: difference in median minutes, with a bootstrap 95% CI (10,000 resamples, fixed seed), per repo and pooled with repo as a stratum. Secondary: a regression of log minutes on arm, repo, risk tier, diff size (lines changed) and author model.
- H2, H3: proportions and rates per arm with Wilson or exact 95% CIs.
- Every task assigned is analysed in its assigned arm (intention to treat), including tasks that switched arm or were abandoned. A per-protocol result is shown second.
- Outliers are not removed. Tasks affected by an outside outage (GitHub down, a node down) are flagged from logs and reported with and without them.

## 7. Data and code

- Raw data: one row per task, collected by the metrics script from GitHub and the fleet logs, never typed by hand. The script, its version and the exact commands are published with the data.
- Scrubbing replaces private names with fixed labels. The scrub map stays private. The scrubbed data reproduces every number in the write-up.
- A replication kit: the allocation script and seed format, the metrics script, the analysis notebook, and a runbook for another team to repeat the trial on their own repos.

## 8. Known limits

- Two repos and one team. The results may not transfer to other teams.
- Arms run in the same repos at the same time, so a red main caused by arm M also slows arm P tasks. That cost is counted against arm M.
- Workers and reviewers are not blind to the arm.

## Amendment 1 (Dec. 10, 2026, before the first trial task)

Reason: the 60-day baseline arrived, and a worker asked what "the same test selection" in section 2 means.

### 1a. CI in each arm

Both arms get the full CI suite on main after their change lands. Arm P also runs the affected-tests CI on its pull request before the merge. That earlier run is part of the PR process under test, not a difference between the arms' pipelines. Section 2's "same affected-tests CI selection" means that the selection rules are identical wherever they run.

### 1b. Baseline (Oct. 11 to Dec. 10, 2026, merged pull requests)

- Repo A: 847 merged PRs. 65 (7.7%) had a failed PR check before the merge. A sample of 8 failures held 5 real defects, so roughly 5 to 7% of PRs had a real defect caught by PR CI. Median time from PR open to merge was 17 minutes (90th percentile 1.6 hours). Median CI time was 10 minutes.
- Repo B: 320 merged PRs. 12 (3.8%) had a failed PR check. 1 of the 12 was a verified real defect (0.3 to 2.2% of PRs). Median open to merge was 20 minutes (90th percentile 2.3 hours).
- Across all 67 repos in the census, a sample of 99 failed PRs held 40 real defects, 21 infrastructure failures, 13 other failures and 25 with an unresolved cause.

### 1c. Sample size

The time-to-main distribution is skewed, so H1 uses a rank test (Mann-Whitney U, two-sided, alpha 0.05). With 50 tasks per arm per repo, the test has about 80% power to detect a shift where a random arm-M task lands faster than a random arm-P task about 66% of the time (a standardized effect of about 0.57). The confidence interval for the median difference (section 6) is still the main result.

At a 5 to 7% real-defect rate, about 3 of 50 arm-M tasks in Repo A are expected to break main. That is the expected cost that H3 measures.

### 1d. Note

The baseline census recommended a merge queue, not direct pushes, for both trial repos. The trial goes ahead because it tests that recommendation directly.

## Amendment 2 (Dec. 10, 2026, before the first trial task)

The coordinator keeps the seed private during assignment so the allocation remains concealed. The seed commitment establishes that the seed was fixed before the first task. The allocation list has its own digest before dispatch, as specified in section 3.

The seed file was generated at `2026-12-10T16:07:50Z`. Its SHA-256 digest is `d823bd16535586dcedac98f4ec4eeea7fc18a9a7514133ea720ae1fe578abcc6`. The digest covers the UTF-8 bytes of 64 lowercase hexadecimal characters followed by one line feed, including the line feed.
