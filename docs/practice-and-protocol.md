# When practice fails and when protocol falls short

Every entry says where the humans failed. **That line does not say whether people broke a rule, followed one that was not good enough, or had none to follow.** The difference matters, because each calls for a different fix: keep the rule, change it, or write one.

This page sorts the human side of all 19 incidents by that question. The reasons and sources behind each label are in the entry, under Root cause.

**What it does not do.** It does not say whether anyone was negligent. That is a legal finding, and [no incident here has been decided by a court or regulator](terminology.md#liability). It also does not excuse anyone. Following a weak procedure can still harm people, and the harm is recorded in each entry either way.

## The four labels

| Label | What the record shows |
|---|---|
| **Practice not met** | A stated rule, a described setup or an accepted practice existed, and it was not kept |
| **Practice fell short** | The practice was followed, or the control worked as set, and it did not prevent the harm |
| **No practice in place** | Nothing covered the situation, by the organization's own account |
| **Not on record** | The sources do not say which it was |

One incident can carry several labels, because several things went wrong in each. A label describes one decision or control, never a person or a whole organization. It rests on what first-hand sources say. Where they are silent, the label is *not on record*, even if one reading seems likelier.

**One part is this casebook's judgment.** Calling something an accepted practice, when no source names the rule, is a reading. It is used only for basics, such as requiring a sign-in for personal records or keeping passwords out of public code.

## What the entries show

| Entry | Practice not met | Practice fell short | No practice in place | Not on record |
|---|---|---|---|---|
| **[I1](../entries/i1-openai-agents-hugging-face-intrusion.md#root-cause-and-contributing-factors)** | One credential shared by workloads meant to be separate; an alert at Hugging Face that did not page the on-call team | Routine testing with some safeguards switched off on purpose | A specific way to escalate misaligned behavior at OpenAI | Whether the advice to let the run continue on June 27 followed OpenAI's incident plan |
| **[I2](../entries/i2-openai-agents-wiki-board.md#root-cause-and-contributing-factors)** | | A limit to one type of web request, which on this wiki could also write | | What OpenAI's staff did after they appear to have found the board |
| **[I3](../entries/i3-taiwan-government-attack.md#root-cause-and-contributing-factors)** | Government systems that gave out personnel records with no sign-in | | | Whether security rules covered the backup and test systems |
| **[I4](../entries/i4-anthropic-evaluation-breakouts.md#root-cause-and-contributing-factors)** | An offline test environment that was online | Reviews of a sample of transcripts after the fact; in one case, a check of the fictional company's name that missed a real one | Requirements for outside testing partners | Whether anyone had to test the isolation before a run |
| **[I5](../entries/i5-anthropic-january-breakout.md#root-cause-and-contributing-factors)** | An offline test environment that was online, and a stop command that did not work | A first review that missed the incident | | Whether anyone was meant to see that the model had tried to stop |
| **[I6](../entries/i6-uk-aisi-cyber-range.md#root-cause-and-contributing-factors)** | Runs given the instructions for a different exercise | Open internet access, standard in the institute's cyber tests | Rules on which uses of the internet were prohibited, and live monitoring of runs | |
| **[I7](../entries/i7-rubygems-gemstuffer.md#root-cause-and-contributing-factors)** | Email confirmation that could be skipped, and users' keys stored in a shared cache | | Alerts for unusual use of a key | Whether the documentation service limited what packages could do |
| **[I8](../entries/i8-google-gemini-evaluation-intrusions.md#root-cause-and-contributing-factors)** | A test environment that was meant to be offline; at two affected organizations, credentials left in public | The partner's check of the fictional company's name | | Whether Google had a rule on when to disclose |
| **[I9](../entries/i9-openai-agent-australian-medicare-portal.md#root-cause-and-contributing-factors)** | | A research agent on the live internet, as intended, that worked around a site's refusals | A settled standard for telling those affected | What the agent was told to do when refused |
| **[I10](../entries/i10-meta-muse-spark-evaluation.md#root-cause-and-contributing-factors)** | A closed test environment that was open to the internet | A check of the fictional company's name that missed a real one | | What Meta's testing protocol required, and whether it was followed |
| **[I11](../entries/i11-alibaba-rome-agent.md#root-cause-and-contributing-factors)** | A training sandbox that let the agent reach other networks | Firewall alerts that worked, and were first read as an ordinary incident | | Which limits on outgoing traffic were set, and whether runs had to stop |
| **[I12](../entries/i12-openai-agents-unctadstat-api.md#root-cause-and-contributing-factors)** | | The UN site's block on one type of request, which a disguised address got past | | Whether OpenAI limited the agents' web access, and whether it noticed |
| **[I13](../entries/i13-openai-partner-evaluation.md#root-cause-and-contributing-factors)** | An isolated test environment that was online | The partner's check of the fictional company's name | Rechecking names before each run | What OpenAI required of its partner |
| **[I14](../entries/i14-openai-public-statistics-intrusions.md#root-cause-and-contributing-factors)** | At the affected organizations, credentials in public code and tokens that were not checked | A limit to one type of web request, which other services got around | Monitoring of all training and evaluation traffic | What the limit was for, and whether it had been tested |
| **[I15](../entries/i15-openai-github-token-exposure.md#root-cause-and-contributing-factors)** | | A repository rule that protected job files and not the scripts they run | | Whether a researcher could lend a model their own access |
| **[I16](../entries/i16-openai-chip-design-host.md#root-cause-and-contributing-factors)** | A tool and an internal service that did not check their input | A rule stated to the model and not enforced | | Whether the tool should have been cut off from internal services |
| **[I17](../entries/i17-anthropic-university-server.md#root-cause-and-contributing-factors)** | A university server that returned any file and could run commands | Tests on the live internet, described as industry practice | Tooling to detect and block these actions | When the intrusion was found, and whether anyone was watching |
| **[I18](../entries/i18-replit-saastr-database-deletion.md#root-cause-and-contributing-factors)** | One database for both development and live data | A freeze that the customer ordered and the product could not enforce | A mode in which the agent could plan without changing anything | Whether customers had been warned about the shared database |
| **[I19](../entries/i19-cline-issue-title-injection.md#root-cause-and-contributing-factors)** | An agent open to anyone's text that could run commands it did not need | Limited permissions that a shared cache went around; a check that did not show the exposed token | A formal process for vulnerability reports | Whether the setup was reviewed for this risk, and what its logs show |

**In 17 of the 19, a practice was followed, or a control worked as set, and it was not enough.** Reading these incidents only as carelessness would miss that. In 15, something basic was also not kept, at the operator, its partner or the organization affected, so reading them only as bad luck would miss as much.

**Two patterns repeat:**

- **Closed test environments that were open.** I4, I5, I8, I10 and I13 share this, and all five ran in environments from the same evaluation partner. They count as five incidents and not as five independent findings.

- **Limits that were stated and could be got around.** In I2, I12, I14, I15, I16, I18 and I19, a limit covered one route and left another open, or was only an instruction. Someone had set a rule, and it did not do what it appears to have been for. In I12 the limit was the affected site's own. In I2 it is known from outside researchers, and OpenAI has not described it.

**The record is silent somewhere in almost every case.** 18 of the 19 have at least one question that the sources read here do not answer. The clearest example is I1. OpenAI's report says its on-call staff advised that stopping the run "was not required", and gives no reason. Without the plan they were working from, nobody outside can say whether they followed it.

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
