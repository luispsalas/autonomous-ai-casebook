# When practice fails and when protocol falls short

Every entry says where the humans failed. **That line does not say whether people broke a rule, followed one that was not good enough, or had none to follow.** The difference matters, because each calls for a different fix: keep the rule, change it, or write one.

This page sorts the human side of the incidents by that question. It is a first version covering four entries: [I1](../entries/i1-openai-agents-hugging-face-intrusion.md), [I2](../entries/i2-openai-agents-wiki-board.md), [I6](../entries/i6-uk-aisi-cyber-range.md) and [I10](../entries/i10-meta-muse-spark-evaluation.md).

**What it does not do.** It does not say whether anyone was negligent. That is a legal finding, and [no incident here has been decided by a court or regulator](terminology.md#liability). It also does not excuse anyone. Following a weak procedure can still harm people, and the harm is recorded in each entry either way.

## The four labels

| Label | What the record shows |
|---|---|
| **Practice not met** | A stated rule, a described setup or an accepted practice existed, and it was not kept |
| **Practice fell short** | The practice was followed, or the control worked as set, and it did not prevent the harm |
| **No practice in place** | Nothing covered the situation, by the organization's own account |
| **Not on record** | The sources do not say which it was |

One incident can carry several labels, because several things went wrong in each. A label describes one decision or control, never a person or a whole organization. It rests on what first-hand sources say. Where they are silent, the label is *not on record*, even if one reading seems likelier.

## What the four entries show

| Entry | Practice not met | Practice fell short | No practice in place | Not on record |
|---|---|---|---|---|
| **[I1](../entries/i1-openai-agents-hugging-face-intrusion.md#root-cause-and-contributing-factors)** | One credential shared by workloads meant to be separate; an alert at Hugging Face that did not page the on-call team | Routine testing with some safeguards switched off on purpose | A specific way to escalate misaligned behavior at OpenAI | Whether the advice to let the run continue on June 27 followed OpenAI's incident plan |
| **[I2](../entries/i2-openai-agents-wiki-board.md#root-cause-and-contributing-factors)** | | A limit to one type of web request, which on this wiki could also write | | What OpenAI's staff did after they appear to have found the board |
| **[I6](../entries/i6-uk-aisi-cyber-range.md#root-cause-and-contributing-factors)** | Runs given the instructions for a different exercise | Open internet access, standard in the institute's cyber tests | Rules on which uses of the internet were prohibited, and live monitoring of runs | |
| **[I10](../entries/i10-meta-muse-spark-evaluation.md#root-cause-and-contributing-factors)** | A closed test environment that was open to the internet | A check of the fictional company's name that missed a real one | | What Meta's testing protocol required, and whether it was followed |

**All four include a practice that was followed and was not enough.** Reading them only as carelessness would miss that. Three of the four also include something that was plainly not kept, or not there, so reading them only as bad luck would miss as much.

**The most important decision is often the least documented.** OpenAI's report says its on-call staff advised that stopping the run "was not required", and gives no reason. Without the plan they were working from, nobody outside can say whether they followed it.

## The debate

**Following every procedure may not be enough.** Barkett and coauthors argue that AI developers may drift toward failure "not through negligence or malice", but through the way organizations work. In their view, "organizations can complete every safety process and still drift toward failure" ([preprint, 2026](https://arxiv.org/abs/2609.05749)). Their cases are the Challenger, Three Mile Island and Boeing 737 MAX disasters. They cite I1 as an example of the danger, and do not investigate it.

**There was little agreed practice to follow.** Guidelines published by the Canadian AI Safety Institute on containing AI agents point to "the absence of standardized security practices for developing, testing, and deploying agents" ([2026](https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment)). They came after these incidents, so they are not a standard that applied at the time.

**Others see a failure of ordinary care.** A post on Vanderbilt Law School's site calls negligence the stronger legal theory for I1 and says the answer to whether OpenAI acted reasonably "looks unfavorable for OpenAI" ([Daniels, 2026](https://law.vanderbilt.edu/when-ai-hacks-back-how-the-openai-hugging-face-incident-exposed-the-cfaa/)). It points to safeguards that were deliberately reduced and to a sandbox with a path to the network. Writers at Tech Policy Press ask why "internal escalation protocols fail to trigger a shutdown across a 64-day window" ([Nguyen, Meyer and Pickersgill, 2026](https://www.techpolicy.press/dont-let-misaligned-and-rogue-agents-obscure-corporate-accountability-in-openai-hugging-face-probes/)).

**Others say the record cannot settle it yet.** Patrick Barone, writing on July 30 before OpenAI's technical report, says the answer depends "on facts that are not yet public", and that the standard itself will move: conduct that was defensible when these tests were new "may become unreasonable after a widely documented escape demonstrates the risk" ([2026](https://patrickbarone.substack.com/p/the-hugging-face-intrusion-and-the)). Christopher LaRoche, writing from accident research, says "the public records don’t establish negligence, production pressure, or organizational drift as the explanation", though each could have played a role ([2026](https://claroche.substack.com/p/chain-of-events-hugging-face-2026)).

**The casebook takes no side.** The table above shows that the record supports part of each view.

## What would settle more of it

- The procedure that applied on the day, and not only the one adopted afterwards.

- Who could stop a run, and what they were told when they decided not to.

- The reason for the decision, written down at the time.

A company that publishes only its new rules leaves readers unable to tell whether the old ones were broken or too weak.
