# Six records written after study 3's run: the governance upgrade before the run, the run's budget, the reviewers, the held analysis, the legacy-load count, and what an A- or S-decision is

Date: 2026-12-07T14:55Z
Subject: The Job `study3_v101_records` (its third transaction) writes down, for readers of the study, six things the committed records did not say or did not explain: why the Comitas 0.10.1 upgrade landed between the freeze and the scored run; when and why the run's dollar ceilings and the alert lines of decision S3 were set; which models made the reviews the lead developer pasted; why the analysis was held for its three output fixes rather than published with an erratum, and where the earlier outputs are kept; how the plan counts legacy load, in plain words; and what an A-decision and an S-decision are. Written after the run; it changes no rule of the plan, no frozen file, no evidence file, no figure, value, table or claim
Status: Historical / non-normative
Provenance: Written on 2026-12-07 (UTC), after study 3's scored run (which ended on 2026-11-25) and after its results were read, by the worker session of the Job (Anthropic Claude Code [Claude Opus 5.5], started by the Migration Coordinator), from the committed records it names, read at main `19afb08cf74df998d1f843f17e6959ba5b3d15b9`, and from the lead developer's statements of 2026-12-07 in the worker session. Dated by the time this entry's text was finished (14:55Z, its draft file's time; `date -u` read 14:53:56Z as it was begun). It explains; it is not evidence. Where it says what was decided, set or known before the run, it names the committed record from before the run that shows it, or says that none exists and gives the statement as the lead developer's account of 2026-12-07. Some of the decisions below were recorded at the time in the Jobs' own records, which were local to the lab's checkout, never committed, and removed when each Job closed; this entry does not cite them. The worker read no question, key, design note, reference solution, transcript or run-bundle text.

## The governance upgrade between the freeze and the run

The freeze ended with commit `9a2459ba416199495999b892847834a03d7f9524` (2026-11-22T19:05:22Z), and the scored run started on 2026-11-24 (the manifest at 18:00:23Z). Three commits came between them:

- `182193d4dac44cc88587c243234af22e27295fca` (2026-11-22T20:24:40Z) changed study 3's analysis code: the forward aggregates as their own descriptive group. The report's Departures already records it ("A change to the analysis code after the freeze and before the run").
- `2e4e06d50bcf9a80326668ce7e3d8337cb86197b` (2026-11-24T03:02:46Z) upgraded the governance to Comitas release 0.10.1. It changed files under `governance/` and `project-governance/config/commit-history.json` only.
- `37124bdb3767d8f244e14c3c28832006a7e5b3ea` (2026-11-24T03:27:03Z) named that release in `README.md` and `docs/PROGRESS.md`, its only files. It is the run's harness commit.

The run's entry ([2026-11-25T05:42Z](2026-11-25T0542Z-study3-scored-run.md), written at the run's end) records that the 11 frozen files hashed as the freeze record lists them, and the 21 files the run executes as its `codeFiles` list them, unchanged since `c5c4d9656daec97268462d3ba04752482ce40912`, checked before the containers started and again before the go.

**Why the upgrade landed then** (the lead developer's statement of 2026-12-07; no record from before the run gives a reason). The lead developer wanted the upgrade's review tools in place for recording study 3's results, and preferred to start using them during the run, a mechanical step, so the process was tried out before the analysis. The upgrade touched only governance files (`2e4e06d50bcf9a80326668ce7e3d8337cb86197b`), and the run's check shows the plan and the run's code unchanged.

## The scored run's budget

In the lead developer's statement of 2026-12-07, decision S2 was taken at 22:45Z and decision S3 at 22:54Z on 2026-11-22, before the run, and both were recorded then in the scored run's Job record, which was local to the lab's checkout, never committed, and removed when the Job closed. The committed records below come from the run's start or later.

- **The ceilings (decision S2).** 70 dollars for Anthropic and 45 for OpenAI, for all of study 3, the preflight included. The run's [`manifest.json`](../study/evidence/study-3/manifest.json) gives them in `ceiling_basis` as "decision S2 (a) of the Job study3_scored_run, by the lead developer on 2026-11-22". The harness wrote the manifest at the run's start; it was committed after the run, in `94b11c974f919798b21fc56aa75e846ec87eaef5`. The freeze's entry ([2026-11-22T02:30Z](2026-11-22T0230Z-study3-freeze.md)) says that the scored run is a later Job, "with its seed, budget and any top-up". **Why those figures** (the lead developer's statement of 2026-12-07; written before the run only in that Job's local record, never committed): about half above the high end of the cost estimate, which is not committed, so that a dearer arm would not stop the run.
- **The balances and the alert lines (decision S3).** The run started on the account balances the lead developer stated, and for each vendor the worker was to say when the room under its balance fell under the estimated rest of the run plus 5 dollars, or under 10 dollars. These are committed only in the run's entry, written at the run's end. **Why** (the lead developer's statement of 2026-12-07; not recorded before the run, in a commit or in that Job's local record): the balances were not raised to the ceilings and were topped up during the run only if needed, because study 2 left money unused in each vendor's account; and the run was long, so two lines gave two levels of alert, an early one and an urgent one.
- **The top-up** during the run followed the first alert line, as the report's Departures describes.

## Who reviewed study 3's plans and code

**The lead developer's statement of 2026-12-07; no record from before the run names the reviewers' model.** The lead developer pasted reviews made with OpenAI models in Codex into the workers' sessions. The reviews of the Job `study3_analysis3` (`9b202511e6d5d890ddb2355c18fe3655ef622b5e`, the draft plan and its scripts) and of earlier Jobs used GPT-6.1 Sol, one of the two models study 3 tested, as study 2's reviews did ([study 2's entry](2026-11-05T1625Z-study2-two-models-and-the-calculation-tool.md)). From the review of the Job `study3_legacy_load` (`27fcdc0c374602111c093cdb81e4bee5c54a5dc1`), at about 17:10Z on 2026-11-19, they used GPT-6.2 Sol.

**What the committed entries show.** Study 3's entries before the run mention relayed or pasted reviews without naming a model: the keys-b3 comparison ([2026-11-17T19:07Z](2026-11-17T1907Z-study3-keys-b3-comparison.md)), the preflight ([2026-11-20T18:35Z](2026-11-20T1835Z-study3-preflight.md)) and the freeze. After the run, the entries name the reviewer where a review ran: the analysis entry ([2026-11-26T03:37Z](2026-11-26T0337Z-study3-analysis.md)) names two Codex reviews, without a model; the design-page entry ([2026-11-26T12:11Z](2026-11-26T1211Z-study3-design-page.md)) a Claude review, not saved because its coverage was partial, then a Codex review and a Claude second round; the scored-set entry ([2026-11-26T19:32Z](2026-11-26T1932Z-study3-scored-set.md)) a Claude review and a Codex second round; the report entry ([2026-11-26T17:01Z](2026-11-26T1701Z-study3-report.md)) names no review. Which model made each earlier review rests on the lead developer's recollection.

## Why the analysis was held rather than published with an erratum

Each of the three fixes (`68584edbbe0dda549770444f38a24333136b0645`, `ce4d042eb891fc344f44b4cf72a31f3d57e096ad` and `72d39c2b3153de19c54f8994d397070d00f19063`) was made before any figure of the analysis was committed or published. Study 3's analysis outputs first entered the repository in `94b11c974f919798b21fc56aa75e846ec87eaef5` (2026-11-26T11:42Z), after the last fix (2026-11-26T03:08Z). The scored run's entry, committed earlier in `5a19c3d9fc0c60a73ab3b2aafefcebbf5f98a271`, named only the SHA-256 values of `legacy3.py`'s first outputs, `legacy-load.json` and `legacy-load.md`, and said the output was not read for figures. There was no published result for an erratum to correct, so the analysis was held until its outputs were right, as the report's honesty note records. In the lead developer's statement of 2026-12-07, publishing first and correcting later was not weighed at the time; holding was the default.

**Where the earlier outputs are.** Outside the repository, on the lead developer's machine and an off-machine copy. The lead developer made that copy on 2026-12-07, after the run; until then the outputs were only on their machine. The copy is `earlier-outputs-study3-20261207.zip` (SHA-256 `49b28e31189e7e9a0249dc3456d547e34eb577e9520a24fe9325f6b456c39c45`, 14 files), with its per-file sums file `SHA256SUMS-earlier-outputs-study3-20261207.txt` (SHA-256 `2b99a2faf662fbde6ca29bbc07c3184c5397017e12d6e5e541136a6a35c650c5`). It is private and not public. Each output is identified by its base commit and the SHA-256 of its main file:

| Base | File | SHA-256 |
| --- | --- | --- |
| `5a19c3d9fc0c60a73ab3b2aafefcebbf5f98a271` | `results.json` | `0ba68fb6d2037b4cfd49128c3687bf4528fc9814cbc328d40082a2abb627e2f9` |
| `5a19c3d9fc0c60a73ab3b2aafefcebbf5f98a271` | `legacy-load.json`, as the scored run's entry also records | `74cd99afc684cdc03a5d200ecaad7ab6dc3119723dc6fe417f15e571b8254cb7` |
| `68584edbbe0dda549770444f38a24333136b0645` | `results.json` | `e56e3a53d69bc296f8bb9ebef4ff634dbd969672a824d6867cd26baf9d0d6116` |

Both bases come before `ce4d042eb891fc344f44b4cf72a31f3d57e096ad`, the fix that dropped the time p-values and changed the legacy-load total; no outputs were made at that commit. The bases are matched by the files' times, because the outputs name no commit.

## How legacy load is counted, in plain words

The rule is [PLAN.md, section 10](../study/analysis3/PLAN.md#10-descriptive-and-exploratory-results-labelled-so), under "Legacy load", items 1 to 7, written in `27fcdc0c374602111c093cdb81e4bee5c54a5dc1` and frozen with the plan. It binds. This section only describes its shape for readers of the study; where the two seem to differ, the plan holds.

- **What it measures.** The requests that Missions, Personnel and Assets receive per scored run in each arm. It is descriptive and supports no claim.
- **Two sources, because the arms reach the systems differently.** The raw arms call the services themselves, so their requests are read from their transcripts and the harness tools' stored results (items 1 and 2). The GraphQL arms reach them through the adapters, so the launch kit saves the adapters' request logs, with no image changed (item 1, and [the launch kit's legacy-load record](../study/launch/README.md#the-legacy-load-record)).
- **Which runs count.** Item 3, as the plan gives it: "The runs of section 3: the scored runs of the core set, their last attempts, with the void-block rule. A vendor error is missing."
- **What counts as one request.** Item 2 counts a request that reached the service, whatever its answer, and lists, for the raw arms, which outcomes meet that and which do not.
- **Placing a logged request.** An adapter's log covers a stack start, not one run, so item 4 places each request by the run windows: the requests before a stack start's first scored run are reported as its block initialization load, and the rest outside every window as unattributed. Item 5 says when a block cannot be counted. Item 6 gives the reason for keeping initialization apart: "The per-question figures describe the prepared system. The total with initialization keeps the cost of starting the adapters visible."
- **A setup difference from study 2.** Item 7 explains why study 3's warm-up reads the Personnel snapshot before the first scored run, and what stays unchanged.
- **The figures.** Item 6 gives the means per scored run and their ratios, with the intervals of section 4's resampling.

## What an A-decision and an S-decision are

A decision named by a letter and a number is a decision of one Job, numbered in that Job's record as the lead developer took it; the letter names the Job's series. Those records were local to the lab's checkout, never committed, and removed when each Job closed. The lab's commits and entries cite the decisions by their labels.

**The A-series** is the decisions of the Job `study3_analysis3`, which wrote study 3's draft analysis plan and its scripts. In the lead developer's statement of 2026-12-07: A1 to A14 were decided on 2026-11-17 (A10 at 20:58Z, A11 at 22:35Z); A15 to A26 were decided in that Job's worker session with the lead developer, minutes not recorded, before the Job landed. The Job landed as `9b202511e6d5d890ddb2355c18fe3655ef622b5e` (2026-11-19T00:00:04Z), whose `study/analysis3/PLAN.md` is the first committed record of A11 and A26. The validation rerun after the cutoff fix (`4d44f05b381b7b7cf6309632b95ffd4b19852174`) reproduced every figure, and the plan was frozen with both decisions in it.

- **Decision A11** is the validation's limits: [PLAN.md, section 12](../study/analysis3/PLAN.md#12-validation-of-the-implemented-analysis), [the design page](../docs/STUDY-3-DESIGN.md) and `study/analysis3/validate3.py`.
- **Decision A26** is the validation's one accepted exception: PLAN.md, section 12, the design page and the report's Departures.
- `validate3.py` also names decision A23.

Their text in the plan is their committed form; the decisions' own records are not committed.

**The S-series of study 3** is the decisions of the Job `study3_scored_run`. In the lead developer's statement of 2026-12-07, all were decided before the paid run's go:

| Decision | Decided (UTC) | What |
| --- | --- | --- |
| S1 | 2026-11-22 21:06Z | the carry of the two paid preflight runs |
| S2 | 2026-11-22 22:45Z | the dollar ceilings |
| S3 | 2026-11-22 22:54Z | the balances and the alert lines |
| S4 | 2026-11-22 21:05Z | NordVPN off for the whole run |
| S5 | 2026-11-22 22:56Z | the seed |
| S6 | 2026-11-22 22:56Z | a free rehearsal of the exact config |
| S7 | 2026-11-22 22:57Z | one go for the whole run |
| S8 | 2026-11-24 03:47Z | a review chosen each time, with every review's findings shown verbatim and waited on |

The run's entry (`5a19c3d9fc0c60a73ab3b2aafefcebbf5f98a271`) describes S1 to S7 as the run followed them, and the manifest gives S2 in its ceiling basis.

**Other labels that are not these.** Study 2's "decision S4 of the Job record" (study 2's PLAN.md, its analysis and its report) is a decision of study 2's own analysis Job, the Bayesian mixed model. S1 to S6 in study 2's PLAN.md and in the tables of both reports, with no "decision", are the analysis's secondary comparisons, for example S3, Apollo Federation over Cosmo Federation.

## What this entry does not change

No rule of the plan, no frozen file, no evidence file, no output, no figure, value, table or claim. `study/analysis3/PLAN.md` is not edited. The design page and the report get dated notes that point here, and the report's Departures a bullet naming this entry.
