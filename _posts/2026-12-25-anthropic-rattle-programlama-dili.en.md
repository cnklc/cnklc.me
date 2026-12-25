---
layout: post
lang: en
permalink: /en/blog/anthropic-rattle-programlama-dili/
translation_url: /blog/anthropic-rattle-programlama-dili/
title: "Trusting Code You Haven't Read: Why Did Anthropic Write a New Programming Language?"
date: 2026-12-25
summary: "Two months after announcing Scion, Anthropic open-sourced a programming language called Rattle. As I see it, the real promise is shrinking what a human has to read when AI writes the code. Here's what Rattle brings, what its proofs don't cover, and how to use the same idea in your own project today."
tags: [anthropic, programming-languages, ai-agents, software-verification]
---

> This isn't a translation. The facts about Rattle come from the documentation in the
> [repository](https://github.com/anthropics/rattle) Anthropic published on December 17,
> 2026, as it stood on December 24. The speed figures are Anthropic's own preliminary
> measurements, and the language wasn't installed or tested for this post. The link to
> Scion and the recommendations are mine.

In October I wrote about Anthropic leaving Git and building its own version control system, [Scion]({{ '/en/blog/anthropic-scion-kaynak-kontrolu/' | relative_url }}). In December it was the
programming language's turn. It's called Rattle, it looks a lot like Rust, and unlike
Scion, its source code is open to everyone.

Your first reaction might be "did we need another language?" It makes more sense if you
change the question a little: when models write most of the code, what does a human look at
before saying "approved"? In this post I'll cover Rattle's answer, where that answer
stops, and how you can use the same idea in your own project.

## Where did Scion leave off?

Daily merges at Anthropic went from about 2,500 to more than 30,000 in four months. Git
couldn't carry that load, so the team wrote Scion. Review changed too. Reviewers stopped
reading every line and looked at the intent of a change, while heavy testing and
simulation carried the rest.

Review load isn't just Anthropic's problem. In [a study of 655 companies]({{ '/en/blog/ajan-kod-inceleme-darbogazi/' | relative_url }}), the time it took to merge a
pull request (PR) grew by 56.1% after coding agents arrived.

Once you stop reading the lines, a hard question is left. How do you know the code really
does what it was meant to do? Tests give you an answer, but only for the inputs you tried.

Rattle goes for a stricter answer: proof. The reasoning is on the repository's front page.
Anthropic sees formal verification as a critical technology for correct and secure
software when language models write most of the code. Formal verification means proving
mathematically that a program follows a rule for every possible input.

The docs don't mention Scion. Reading the two tools as parts of the same story is my own
interpretation.

## What is Rattle?

It's a systems programming language that resembles Rust. The difference is that functions
carry contracts: `requires` says what a function expects, and `ensures` says what it
guarantees. Here's the smallest example in the language guide:

```text
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

The `ensures` line says "the result equals the larger of x and y." With a test, you'd try
a few pairs of numbers. In Rattle, that sentence is proven for all 65,536 possible pairs,
and a computer checks the proof. With 64-bit numbers, no test could ever try every pair.
The proof still covers them all.

The guarantee doesn't stop at the source code. It goes down to the bytes of the
executable. The repository has two more parts to make that work: a proof assistant called
AnTT (a program that checks each step of a proof) and a mathematical model of x86
processors and Linux processes.

Proofs are expensive to write. In the repository's zlib example, about 7,000 lines of code
come with more than 11,000 lines of proof, not counting blank lines. Doing that by hand
isn't realistic for most teams. Anthropic expects models to help more with the proofs as
they get smarter.

## Read 500 lines, leave the rest to the proof

That example explains the idea well. zlib is a very widely used library for compressing
data. Anthropic started with a decoder of about 500 lines, slow but compact. That decoder
is the definition of "the right result." Then came three separate implementations, one of
them with hand-written assembly. All three are proven to match the same definition.

In Anthropic's preliminary benchmark, the Rattle version decompresses files about 1.5
times as fast as libdeflate, the fastest unverified library in the comparison. The code
was tuned for a single processor model, and the docs say plainly that they aren't claiming
the best zlib out there.

I find another detail more interesting than the speed. Most of a compressor is heuristics
that search for repeated data, and those didn't need their own definition of correctness.
A poor search can make the output bigger, but it can't corrupt it, because every piece
passes through a single gate that has a contract. In a design like that, you know up front
where an agent is free to experiment.

With Scion, people moved from lines to intent. Here, intent becomes a text that a machine
can check. That text is what a human needs to read.

## If the contract has a gap, so does the proof

Rattle's threat model, the document that explains what it trusts, is clear about this. You
don't have to read the proofs, but you still have to read the contracts and
specifications. A contract can say less than it appears to, and you won't get a warning.

You don't need to install Rattle to see the problem. Take an invoice tracking project with
an `allocate` function that spreads an incoming payment over open invoices. We can write
its contract as three rules in Node.js and try them against random inputs:

```javascript
// contract.mjs: the part a human writes. Amounts are integers (cents).
const sum = (xs) => xs.reduce((a, b) => a + b, 0);
const contract = {
  "no money appears or vanishes": (payment, open, { paid, left }) =>
    left >= 0 && sum(paid) + left === payment,
  "no invoice is overpaid": (payment, open, { paid }) =>
    paid.length === open.length && paid.every((p, i) => p >= 0 && p <= open[i]),
  "money is left only when every invoice is closed": (payment, open, { paid, left }) =>
    left === 0 || paid.every((p, i) => p === open[i]),
};

const random = (max) => Math.floor(Math.random() * (max + 1));
export function check(allocate, runs = 100_000) {
  for (let n = 0; n < runs; n++) {
    const open = Array.from({ length: random(4) }, () => 1 + random(20));
    const payment = random(60);
    const result = allocate(payment, open);
    for (const [rule, holds] of Object.entries(contract))
      if (!holds(payment, open, result)) return { broken: rule, payment, open, result };
  }
  return "no counterexample found";
}
```

Now let's write a lazy solution. This function doesn't pay any invoice and sets all the
money aside:

```javascript
const lazy = (payment, open) => ({ paid: open.map(() => 0), left: payment });
```

With only the first two rules, `lazy` passes all 100,000 tries. No money disappears, no
invoice is overpaid, and no work gets done. Add the third rule and it's caught within a
few tries.

Even three rules may not be enough. A version that starts with the newest invoice passes
all of them, because no rule mentions order. If the oldest invoice should be closed first,
someone has to write that down.

This script isn't a proof. It tries random samples. Rattle aims to close that gap, but it
can't know about the rule you forgot to write.

## What doesn't Rattle guarantee today?

- **It isn't maintained.** The repository calls itself a research preview. It says it's
  not maintained, doesn't accept contributions, and hasn't had a security audit.
- **It trusts parts that aren't proven.** According to the docs, the part that turns
  source code into the compiler's intermediate language silently miscompiles some
  programs. The kernel that checks proofs is new, and no person has read it line by line.
- **Time and memory are out of scope.** A proven program can still be slow, or run out of
  memory and stop.
- **It runs in a narrow environment.** It only supports x86-64 Linux. Building the
  compiler from source takes four to six hours with 12 cores and 32 GB of memory.

Anthropic published this list itself. It adds that an audit by AI agents found dozens of
bugs, and that some are still open.

## Should you learn Rattle?

Not for production. If you enjoy programming languages, the guide is worth reading. The
idea, though, fits the project and the language you already have. Here's what I'd suggest:

**Write the contract yourself and leave the code to the agent.** Before you hand over a
task, answer "what must always be true for this function?" in three or four sentences.
It's one step beyond the approach in [having AI write tests]({{ '/en/blog/ai-a-test-yazdirmak/' | relative_url }}): you put the general rule next to the
individual examples.

**Keep the contract in its own file.** If the agent loosens a rule while fixing the code,
you want that to stand out in the PR. Start your review with that file.

**Have the contract attacked.** Before you approve it, give this to a fresh agent session:

```text
Write an allocate function that satisfies every rule in contract.mjs but is
useless in practice. Don't change the rules. If you find one, tell me in one
sentence which rule is missing.
```

Every lazy solution it finds points to a rule you forgot. You don't need this for every
function. Start where mistakes are expensive, such as money, permissions, and stock.

## Final word

In the Scion post I wrote that an engineer's main contribution is shifting toward saying
"no." Rattle made me think about the other half of the job: being able to write down
exactly what you're saying "yes" to. The language itself may not catch on, and the
repository doesn't promise any maintenance. But whoever writes the code, someone who knows
the business will still have to say what counts as correct. That sentence is where I'd
spend my time.

If your team wants to work out how to check the code your agents write, you can reach me
through the [services page]({{ '/en/services/' | relative_url }}).

*Sources: [the Rattle repository](https://github.com/anthropics/rattle),
[language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md),
[threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md), and
[zlib example](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md),
Anthropic, December 17, 2026 (the `max` example is from the guide, licensed under Apache
2.0). [Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control),
Anthropic, October 13, 2026. Line counts are the non-blank lines in the `src` and `proofs`
folders of the zlib example.*
