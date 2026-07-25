# The ladder, worked examples, and the honest title mapping

---

## The grid

Two axes. A level is a position on both, not a single number.

```
ownership
   ^
   |  problem      | find the       | find the        | find the        | set the
   |  discovery    | bug nobody     | wrong           | wrong           | company's
   |               | filed          | assumption      | roadmap         | direction
   |  ------------ + -------------- + --------------- + --------------- + -----------
   |  solution     | pick the       | design the      | design the      | design the
   |  discovery    | approach       | feature         | system          | platform
   |  ------------ + -------------- + --------------- + --------------- + -----------
   |  process      | make it        | make the        | make the team's | make the org's
   |               | repeatable     | feature safe    | delivery safe   | delivery safe
   |  ------------ + -------------- + --------------- + --------------- + -----------
   |  execution    | do the         | build the       | build the       | build the
   |               | task           | feature         | project         | product
   |  ------------ + -------------- + --------------- + --------------- + -----------
   +---------------- task ---------- feature -------- project --------- product ----> scope
```

**Movement up beats movement right.** Honeycomb's position is that scope is the enemy and that decomposing a problem into a smaller one is a skill worth rewarding. A person who solves a problem in a smaller scope did better work, not less work.

---

## The honest mapping to titles

Titles vary by company. This mapping is a rough guide, and the article it comes from warns against treating it as a rule.

| Common title | Typical ownership | Typical scope | Note |
| --- | --- | --- | --- |
| Junior, H3 | execution | task | Growth is expected and supported. |
| Mid, H4 | execution to process | feature | Starts owning how the work lands, not only that it lands. |
| Senior, H5 | solution discovery | project | **A terminal level.** Nobody has to advance past it. |
| Staff, H6 | problem discovery | product | **A phase shift**, not one more step. |
| Principal and above | problem discovery | company | Sets what the organisation works on. |

Two facts from Honeycomb worth repeating, because both are unusual and both are healthy:

1. **Senior is a terminal level.** Many strong engineers stay there because the work is fulfilling. Staying is not failing.
2. **Senior to Staff is a phase shift.** The job changes kind, not size. That is why "do more of what made you senior" does not produce a staff engineer.

---

## Worked examples

Real tasks, classified. These come from an actual session so the classification can be checked against the record.

### Example 1. Fix a crash in a reward function

> A function raised `UnboundLocalError` on 106 of 214 steps. A loop read a variable that only two of the three loops assigned. One line restored it.

```
LEVEL   scope: task   ownership: execution
WHY     the bug was already located and the fix was mechanical

JUNIOR would have   added the missing line and called it done
MID would have      added the line, then run the suite to check nothing else moved
SENIOR would have   asked why the function still failed its gates afterwards, and
                    found the fix did not make the trained car faster
STAFF would have    asked why a crash on half of every episode was invisible for two
                    years, and concluded the simulator was absorbing the error
```

**The gap is visible.** The fix is a task. The question "why did nobody notice" is problem discovery in the same tiny scope.

### Example 2. Notice a simulator produced an impossible result

> Trained laps came in at 15.27 s. The sum of the racing line's own per-point times is 18.147 s. The simulator enforced no grip limit, so every result before that point was invalid.

```
LEVEL   scope: task   ownership: problem discovery
WHY     nobody reported this; it was found by comparing a result against a bound
        that had not been computed yet

JUNIOR would have   trusted the number, because it was the best one
MID would have      sanity-checked it against the other results, which were also wrong
SENIOR would have   checked it against a known bound and caught the impossibility
STAFF would have    computed the bound BEFORE running the search, because a search
                    against an unbounded evaluator optimises the flaw
```

**Small scope, top of the ownership axis.** A one-constant change. It invalidated a day of results, which is why it mattered.

### Example 3. Migrate a service to a new framework

> Six weeks. Forty files. The framework, the deadline, and the approach were all decided by someone else.

```
LEVEL   scope: project   ownership: execution
WHY     large surface, no decisions owned
```

**This is the trap.** It reads as senior work on a resume. On the grid it sits in the bottom-right: wide scope, lowest ownership. It is real work and it is not evidence of judgement.

---

## Levelling a practice problem

Use the same blocks. The interviewer is scoring the ownership axis whether they say so or not.

### Example: "find the two numbers that sum to a target"

```
JUNIOR    writes the nested loop, gets the right answer
MID       writes the hash-map version, states O(n) time and O(n) space
SENIOR    asks first: is the array sorted, are there duplicates, can indices repeat,
          what should happen when there is no answer. Then picks the approach that
          the constraint implies. Tests the empty and no-answer cases.
STAFF     asks what the real input looks like. If it is a stream, the hash map does
          not fit in memory and the problem is a different one.
```

**The senior block is the drillable one.** Clarify before coding. Most candidates fail there, and it costs nothing to practise.

---

## The problem-discovery drill, expanded

The hardest level to practise alone, because nobody hands you a problem.

**Setup.** A repository you have never read, with a public issue tracker.

**Rules.**
1. Do not open the issues.
2. Thirty minutes. Answer: what does this claim to do, and which claim is weakest?
3. Write your answer down before you look.
4. Open the issues. Compare.

**Scoring.** One question: **did you find something nobody filed?**

**What to look for**, in order of how often it works:

- A number that cannot be true. A benchmark faster than the theoretical limit. A test that runs in zero milliseconds. A cache hit rate above 100 percent.
- A claim in the README with no test behind it.
- A check that cannot fail. Break the behaviour on purpose and see if anything turns red.
- A default that nobody chose. A timeout of exactly 30 seconds usually means nobody measured.
- An error path that is never exercised.

**With AI assistance**, the drill gets faster, not easier. An agent reads far more code than you can in thirty minutes. It will not tell you which weak claim matters. **That judgement is the level**, and it is the part that does not transfer to the tool.

---

## Using this for a job search

The grid is more useful than a title when describing past work.

Instead of "led a migration", which is scope, say which questions you owned:

> Found that half of every training episode was throwing an exception that the simulator absorbed. Nobody had filed it. One line fixed the crash; the interesting part was that the fix made the trained result worse, which showed the reward design was wrong.

That is problem discovery at task scope, and it reads as senior-plus to anyone who knows the difference. **The scope was one line.**

A person who only ever describes scope is asking to be levelled by project size, which is the trap the whole framework exists to avoid.

---

## Source

Honeycomb, *Engineering Levels at Honeycomb: Avoiding the Scope Trap*. The PSHE framework (problem, solution, how, execution) came from YouTube's product team by way of Shishir Mehrotra. The parallel framing of Implementers, Solvers, and Finders is Randall Koutnik's.
