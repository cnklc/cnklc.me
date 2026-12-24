---
layout: post
lang: en
permalink: /en/blog/ajan-kod-inceleme-darbogazi/
translation_url: /blog/ajan-kod-inceleme-darbogazi/
title: "Agents Write More Code. Why Isn't Finished Work Keeping Up?"
date: 2026-12-24
summary: "Two Harvard researchers looked at data from 655 companies. After coding agents arrived, pull requests went up 35.7%, and the time it takes to merge them went up 56.1%. Here's why the bottleneck moved to code review, how to measure it on your own team, and where to start."
tags: [ai-agents, code-review, engineering-teams, productivity]
---

> The figures come from the December 16, 2026 version of a paper by Fiona Chen and
> James Stratton of Harvard University. The authors are still updating it, so some
> numbers you've seen in the news may come from an older version. The commentary and
> the suggestions are mine.

Two Harvard researchers looked at software teams in 655 companies. Twelve months after
coding agents arrived, the number of pull requests (PRs, code changes submitted for
review) opened per person was up 35.7%. The number of issues resolved was up only 13.7%,
and that figure is too uncertain to tell apart from zero.

So where is the extra code waiting? The paper's answer is short: in review. In this post
I'll explain why the bottleneck moved there, how to measure it on your own team with a
twenty-line script, and where you can start shortening the queue.

## What do the numbers say?

The data comes from Jellyfish, a platform companies use to track their engineering
teams. It covers GitHub, Jira, and calendar records for 720,000 workers between January
2021 and August 2026. The researchers compared companies that adopted agents earlier
with those that adopted them later.

| 12 months after agents | Change | How certain? |
|---|---|---|
| Commits (per person) | +36.0% | Significant |
| PRs opened (per person) | +35.7% | Significant |
| Issues resolved (Jira) | +13.7% | Uncertain |
| Epics resolved (Jira) | +18.0% | Uncertain |
| Time from opening a PR to merging it | +56.1% | Significant |

In the rows marked "uncertain," the real effect could be zero. For issues resolved, the
authors rule out an increase above 30.7%. Even at the optimistic end, work didn't speed
up as much as code did.

Part of the reason is that writing code isn't the whole day. Based on the activity
records, engineers spend about 41% of their time writing code. Planning, review,
testing, and meetings don't shrink at the same pace.

One more detail matters. The generation before agents, the assistants that complete
lines as you type, also raised the number of PRs, but review time showed no significant
increase. The queue grew when agents arrived.

## Why does it get stuck in review?

The delay comes from two places. Among PRs that get comments, the first one from a human
used to take 2.8 days on average, and that grew by 1.7 days. The stretch from first
comment to merge, about 4 days, grew by 2.3 days. Comments per PR went up 38.6%.

The obvious explanation is that PRs got bigger. The data doesn't support it: there's no
significant change in size. There are more of them, and each one takes more discussion.

Why not just put more people on review? Because reviewers need to know the code. In the
study, 82.8% of reviews happened in a repo where the reviewer had already written code.
An agent can produce code on day one in a repo it has never seen. The person who has to
approve that code is one of the two or three developers who know the repo. One developer
the authors interviewed described a project where a single senior engineer was allowed
to approve changes and could only get to their code once a week.

It gets worse as the number of repos grows. When companies are split into thirds by repo
count, time to merge rose 69.7% in the top third and 25.4% in the bottom third.

Anthropic saw a similar shift, and one of the parts under strain there was source
control. I covered that in [the Scion post]({{ '/en/blog/anthropic-scion-kaynak-kontrolu/' | relative_url }}). Speed up one step and
the load lands on the next one.

## Can't we hand review to an agent too?

Most companies have started trying. As of July 2026, 79.1% of the firms had used an AI
tool in code review. Yet only 10.8% of PRs received a comment from AI. The tool is
installed, and the load is still on people. The paper doesn't separately measure how
much these tools shorten the queue.

I think agent review is a good idea as a first pass: a forgotten error check, a missing
test, inconsistent naming. By the time a PR reaches a person, that sorting is done.
Handing over the approval is a different decision, because someone on the team still
owns the consequences of that change.

There's a trap here: telling the agent that wrote the code to "now review this" in the
same session. Code written on a set of assumptions gets approved on the same
assumptions. The rule from [the post on having AI write tests]({{ '/en/blog/ai-a-test-yazdirmak/' | relative_url }}) applies here too: verification has to
be independent of production.

## Measure your own queue first

Other companies' averages don't describe your team. The script below looks at the last
50 closed PRs in a repo and prints the median of two durations in days: the wait until
the first human review, and the time from that review to the merge.

```javascript
// Usage: GITHUB_TOKEN=... node review-times.mjs owner/repo
const repo = process.argv[2];
const headers = process.env.GITHUB_TOKEN
  ? { Authorization: `Bearer ${process.env.GITHUB_TOKEN}` } : {};
const get = async (path) => {
  const res = await fetch(`https://api.github.com/repos/${repo}/pulls${path}`, { headers });
  if (!res.ok) throw new Error(`GitHub API: ${res.status}`);
  return res.json();
};
const days = (from, to) => (new Date(to) - new Date(from)) / 86_400_000;
const median = (xs) => xs.sort((a, b) => a - b)[Math.floor(xs.length / 2)]?.toFixed(1);

const waiting = [], inReview = [];
for (const pr of (await get("?state=closed&per_page=50")).filter((p) => p.merged_at)) {
  const first = (await get(`/${pr.number}/reviews`))
    .find((r) => r.user?.type === "User" && r.user.login !== pr.user.login);
  if (!first) continue; // merged without a human review
  waiting.push(days(pr.created_at, first.submitted_at));
  inReview.push(days(first.submitted_at, pr.merged_at));
}
console.log({ prs: waiting.length, waiting: median(waiting), inReview: median(inReview) });
```

A read-only token is enough. It also runs without one, but GitHub cuts you off at 60
requests an hour, and 50 PRs will nearly use that up. For PRs opened as drafts, the
script counts the days spent in draft as waiting, so keep that in mind.

If `waiting` is high, the problem is capacity or priority: the code is ready and nobody
is looking. If `inReview` is high, the incoming work is debatable: the scope is unclear,
or the change doesn't explain itself. If `prs` is well below 50, look into that too. The
missing PRs were either closed without merging or never got a human review.

## Four changes that shorten the queue

These are my suggestions, not findings from the paper.

**Cap the number of open PRs.** Two per person is a good place to start. If both are
waiting, you review someone else's PR instead of giving the agent a third task. Nothing
breaks when an agent sits idle, while code sitting in a queue goes stale.

**Hand out tasks in reviewable sizes.** Google's review guide calls 100 lines reasonable
and 1,000 lines usually too large. In the invoice tracking project, if you hand over
"add late fees" as one task, the agent changes the database, the calculation, and the
screen in the same PR. Ask for three PRs, and the person who knows the calculation
reviews only the calculation. I wrote about splitting work in [the post on single-task
prompts]({{ '/en/blog/spesifik-prompt-tek-gorev/' | relative_url }}).

**Ask for evidence along with the PR.** The description of the PR that changes the late
fee calculation should say what changed, which tests ran, and where the agent wasn't
sure. Writing this once in `CLAUDE.md` is enough. The reviewer can then focus on whether
the code is right instead of working out what it does.

**Put review on the calendar.** The same guide asks for a response to a review request
within one business day at most. That only works if review is planned work. Training a
second person who knows each repo belongs in that time too, because when your only
approver goes on vacation, the queue stops completely.

## What doesn't this paper tell us?

The sample is made up of medium-to-large, established companies, averaging 249 active
engineers each. A five-person team may see something different. The study measures the
first twelve months after agents arrive, and habits can take longer than that to change.

It also doesn't show that agent code is buggier. The authors found no significant change
in the number of bug reports per person. Review may be doing its job, and maybe that's
why it takes so long. That last sentence is my reading; the paper doesn't test it.

The authors' warning to companies is clear, though: lines of code and commit counts
overstate the gains from AI. If you're going to report what agents bring you, look at
the time from a request to its release in production.

## Final thoughts

Before buying more agent licenses, I'd ask one question: how many people on this team
can say "yes" to a change? As writing code gets cheaper, that yes gets more valuable. If
the answer is "one," new agents will only make that person's queue longer.

If you're planning to bring agents into your team, you can reach me through [the
services page](/en/services/).

*Sources:*

- [Artificial Intelligence in the Firm: Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf), Fiona Chen and James Stratton, Harvard University, December 16, 2026 version (PDF)
- [Speed of Code Reviews](https://google.github.io/eng-practices/review/reviewer/speed.html), Google Engineering Practices
- [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), Google Engineering Practices
- [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control), Anthropic, October 13, 2026
- [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), GitHub Docs
