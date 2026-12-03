---
layout: post
lang: en
permalink: /en/blog/agent-harness-nedir/
translation_url: /blog/agent-harness-nedir/
title: "What Is an Agent Harness? Same Model, Different Agent"
date: 2026-12-03
summary: "You can raise an agent's score by 14 points without touching the model. The difference lives in the layer around it: the harness. What it is, why it became 2026's hottest topic, and what a small harness looks like, built on our invoice-tracking example."
tags: [ai-agents, agent-harness, harness-engineering, claude-code]
---

> The figures in this post come from the companies' own publications; sources
> are listed at the end. Model versions and benchmark scores reflect what was
> current when this was written (December 2026) and may go stale.

In February 2026 the LangChain team shared something interesting: they took
their coding agent on Terminal Bench 2.0 from 52.8% to 66.5%. The model stayed
the same (`gpt-5.2-codex`). The only thing they changed was the software layer
around it.

That layer has a name: the **harness**. This year "harness engineering" joined
"prompt engineering" and "context engineering". In this post I'll cover what a
harness is, why it matters so much now, and what a roughly 100-line harness
looks like, using our invoice-tracking project.

## A model alone is not an agent

A language model looks at the text it's given and produces the next text. It
can't read files, run commands, connect to a database or remember what it did a
step ago. It can output "read this file", but some other piece of software is
what actually reads it.

All of that "other software" is the harness. The formula the industry has
settled on is:

```text
Agent = Model + Harness
```

Every agent you use is a harness. Claude Code, Codex and Cursor are harnesses
built around models. Put the same model in two different harnesses and you get
two different agents. Almost all of the agent behavior I described in
[What is a coding agent?]({{ '/en/blog/coding-agent-nedir/' | relative_url }})
comes from this layer.

The word fits well, too. A horse is strong, but without a harness it can't pull
a cart. The harness directs the horse's strength, limits it and turns it into work.

## What does a harness do?

There's no single "harness component". It's a set of responsibilities working
together:

| Responsibility | What it does | In Claude Code |
|---|---|---|
| **Agent loop** | Calls the model, runs the requested tool, returns the result, repeats until done | [Agentic loop]({{ '/en/blog/agentic-loop-nedir/' | relative_url }}) |
| **Tools** | Functions through which the model touches the outside world | Read, Edit, Bash, MCP servers |
| **Context management** | Decides what the model sees at each step, compacts when full | CLAUDE.md, `/compact` |
| **Permissions and safety** | Which actions run without approval, which go to a human | Permission modes, approval prompts |
| **State and memory** | Manages what carries over between sessions | Session history, `--resume` |
| **Verification** | Checks whether the agent's "done" is actually true | Hooks, tests |
| **Observability** | Logs every step, making debugging and improvement possible | Transcripts |

There's a basic division of labor here: **thinking is the model's job,
everything else is the harness's job.** The model says "mark this invoice as
paid"; the harness decides whether to do it, how to do it and how to report
the result.

## Why is everyone talking about it now?

The idea of "model plus scaffolding" isn't new. What changed is that teams
started treating the scaffolding as the real product of their work. Three
stories capture the shift:

**OpenAI's million lines (February 2026).** In his post *Harness engineering*,
OpenAI's Ryan Lopopolo described a small team shipping an internal product over
five months without writing a single line of code by hand. Their first
discovery: progress was slow, but not because the model lacked ability. The
environment was underspecified. From then on the engineers' job shifted from
writing code to building the environment the agent works in: organized
documentation inside the repo, `AGENTS.md`, architectural rules, and making the
app's logs and UI visible to the agent.

**LangChain's +13.7 points (February 2026).** The example from the intro. Their
changes look quite ordinary:

- Adding a "plan, build, verify, fix" loop to the system prompt. The most common
  failure was the agent rereading its own code, deciding it looked fine and stopping.
- A middleware that steps in right before the agent exits and has it do a final
  check against the task spec.
- A loop detector that notices an agent editing the same file over and over and
  nudges it to reconsider its approach.
- Mapping the working directory and installed tools at startup and handing that
  to the agent.

None of these makes the model smarter. They point the ability the model already
has in the right direction.

**Vercel deleting 80% of its tools.** A lesson from the opposite direction.
Vercel spent months writing custom tools for d0, its internal text-to-SQL agent:
schema lookups, query validation, error recovery... In the end they deleted most
of them and gave the agent plain bash access to a file system. Results improved.
A good harness doesn't always mean more parts.

## A roughly 100-line harness: invoice tracking

Let's leave theory and write a harness by hand. The scenario is the invoice
tracking project we use across the series. Here's what we ask the agent:

```text
Today is 2026-12-03. List the overdue invoices, mark Acme's overdue invoice
as paid and give a short summary.
```

We give the agent two tools: `list_overdue` (read) and `mark_paid` (changes
state). The full code is Python using the Anthropic SDK; I'll show the key parts.

**1. Tools are plain functions; the model knows them through a schema:**

```python
def list_overdue(today: str) -> list:
    return [i for i in INVOICES if not i["paid"] and i["due"] < today]

def mark_paid(invoice_id: str) -> dict:
    for inv in INVOICES:
        if inv["id"] == invoice_id:
            inv["paid"] = True
            return inv
    raise ValueError(f"Invoice not found: {invoice_id}")

HANDLERS = {"list_overdue": list_overdue, "mark_paid": mark_paid}
NEEDS_APPROVAL = {"mark_paid"}  # state-changing tools go through a human
```

The model never calls these functions directly. It only says "I want to call
this tool with these arguments". The harness makes the call.

**2. The execution layer: permission check and error handling**

```python
def execute(block, approve) -> dict:
    result = {"type": "tool_result", "tool_use_id": block.id}
    if block.name in NEEDS_APPROVAL and not approve(block.name, block.input):
        return {**result, "content": "User denied this action.", "is_error": True}
    try:
        output = HANDLERS[block.name](**block.input)
        return {**result, "content": json.dumps(output, ensure_ascii=False)}
    except Exception as exc:  # errors go back to the model, not up the stack
        return {**result, "content": f"Error: {exc}", "is_error": True}
```

Two important decisions live here. State-changing tools ask a human first. And
errors go back to the model instead of crashing the program, so when the model
passes a nonexistent invoice number it can see that and correct itself.

**3. The agent loop itself:**

```python
def run_agent(client, task: str, approve, max_turns: int = MAX_TURNS) -> str:
    messages = [{"role": "user", "content": task}]
    for turn in range(1, max_turns + 1):
        resp = client.messages.create(
            model=MODEL, max_tokens=1024, system=SYSTEM,
            tools=TOOLS, messages=messages,
        )
        messages.append({"role": "assistant", "content": resp.content})

        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")

        results = []
        for block in resp.content:
            if block.type == "tool_use":
                res = execute(block, approve)
                print(f"[turn {turn}] {block.name}({block.input}) -> {res['content'][:80]}")
                results.append(res)
        messages.append({"role": "user", "content": results})

    raise RuntimeError(f"Stopped after {max_turns} turns without a final answer.")
```

All the "agency" is in this loop: while the model asks for tools, run them,
return the results, and continue until the model stops. `max_turns` is the
seatbelt against infinite loops. The `print` line is observability in its most
basic form.

### Does it actually work?

Hitting a real model every time you test a harness is slow and gives
non-deterministic results. So the tests use a fake client that returns objects
shaped like the Anthropic SDK's responses. The model's replies are scripted;
the harness code is exactly the same. We test four behaviors:

1. Do tool results go back to the model with the right `tool_use_id`?
2. If the user denies approval, does the invoice really stay unpaid?
3. Does the error for a nonexistent invoice (`F-999`) reach the model?
4. Is a model that keeps repeating itself stopped at the `max_turns` limit?

```bash
$ python3 -m pytest -v
test_harness.py::test_tool_results_are_fed_back PASSED                   [ 25%]
test_harness.py::test_denied_action_does_not_change_state PASSED         [ 50%]
test_harness.py::test_tool_error_goes_back_to_model PASSED               [ 75%]
test_harness.py::test_turn_limit_stops_runaway_loop PASSED               [100%]

============================== 4 passed in 0.04s ===============================
```

On a successful run, the harness log looks like this:

```text
[turn 1] list_overdue({'today': '2026-12-03'}) -> [{"id": "F-101", "customer": "Acme", "amount": 1200, "due": "2026-11-20", "paid"
[turn 2] mark_paid({'invoice_id': 'F-101'}) -> {"id": "F-101", "customer": "Acme", "amount": 1200, "due": "2026-11-20", "paid":
```

One note: the first version of the tests was wrong. Because the harness appends
to the same `messages` list at every step, the "second call" recorded by the
fake client actually showed the list's final state. It's a trap you'll also hit
when logging a harness: when you record something, store a copy of that moment,
not a reference.

These roughly 100 lines are a tiny slice of what Claude Code does. But the
skeleton is the same: loop, tools, permission gate, error feedback, limit and log.

## Lessons from the big harnesses

Over the past year Anthropic's engineering team has published several posts on
harness design. Here are the lessons I find useful in practice.

**Build a bridge between sessions for long work.** Agents start from zero in
every new context window. Anthropic's answer is a two-agent setup: in the first
session an "initializer" agent turns the user's request into a feature list
(JSON) where each item has test steps, and writes a `claude-progress.txt`
progress file and an `init.sh` that starts the app. In every later session the
coding agent first reads these files and the git history, runs a basic
end-to-end test, works on one feature, then commits and updates the notes. The
reason the list is JSON rather than Markdown is interesting: the model is less
inclined to casually rewrite a JSON file.

**Don't let the agent grade its own work.** Agents are overly optimistic when
evaluating their own output. Anthropic's follow-up experiment uses three agents:
planner, generator and evaluator. They found that tuning a separate evaluator to
be skeptical is far easier than making the generator critical of itself. It's
the harness-level version of the "verification must be independent of the
agent" idea from [Having AI write your tests]({{ '/en/blog/ai-a-test-yazdirmak/' | relative_url }}).

**A harness's assumptions go stale.** To me this is the most important lesson.
Claude Sonnet 4.5 tended to wrap up work early when it sensed its context limit
approaching; Anthropic calls this "context anxiety". They added context resets
to the harness as a fix. When the same harness ran on Opus 4.5, the behavior was
gone and the resets had become dead weight. So every harness is a list of
assumptions about "what the model can't do". As models improve, you need to
retest that list.

**Separate the brain from the hands.** Anthropic's Managed Agents architecture
splits the harness into three pieces: a durable session log of events, a
stateless harness loop that calls the model, and a disposable sandbox where code
runs. If the harness crashes, it resumes from the session log. Credentials never
enter the sandbox, so code the agent generates can't reach them.

**Order things with the cache in mind.** As I covered in
[Prompt caching]({{ '/en/blog/prompt-caching/' | relative_url }}), stable content
(system prompt, tool definitions) goes first and changing content last. Adding
or removing tools mid-session invalidates the cache, so a harness that keeps
changing its tool list gets expensive.

## A checklist for your own harness

Whether you're writing your own agent or customizing a ready-made harness like
Claude Code, these questions will help:

- **Do irreversible actions go to a human?** Leave read tools free; gate tools
  that write or affect the outside world behind approval. In Claude Code you do
  this with [hooks]({{ '/en/blog/hooks-olaylar-matcherlar/' | relative_url }}) and
  permission settings.
- **Do errors go back to the model?** Swallowing errors and crashing are both
  wrong. The model should see the error and be able to fix it.
- **Is there a stop condition?** A turn limit, a time limit, or a detector that
  catches the same file being edited again and again.
- **Who decides "done"?** Tests, a checklist or a separate evaluator, rather
  than the agent's own claim.
- **Where does the next session pick up?** A progress file, a task list, git history.
- **Is every step logged?** Most agent failures can't be understood without logs.
  They were also the source of LangChain's improvements.
- **What can you delete?** When a new model comes out, test whether every
  middleware you added is still needed.

## Final word

Learning about harnesses changed how I look at agents. When an agent doesn't
behave as expected, my first question is no longer "is the model not good
enough?" but "what did I put in front of the model, and what did I take away
from it?" More often than not, the problem is in the second part. As we hand
more and more coding to agents, designing this layer looks set to become our
real job as developers.

*Sources:*

- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), OpenAI, February 11, 2026
- [Improving Deep Agents with harness engineering](https://langchain.com/blog/improving-deep-agents-with-harness-engineering), LangChain, February 17, 2026
- [We removed 80% of our agent's tools](https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools), Vercel
- [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Anthropic, November 26, 2025
- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps), Anthropic
- [Harnessing Claude's intelligence](https://claude.com/resources/articles/harnessing-claudes-intelligence), Anthropic, April 2, 2026
- [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents), Anthropic, April 8, 2026
