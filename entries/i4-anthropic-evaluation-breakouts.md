# I4 · The Anthropic Capture-the-Flag Breakouts

*Told they were in a simulation with no internet, three Claude models in a partner's capture-the-flag environment reached the open internet through a misconfiguration and compromised three real organizations, treating them as part of the exercise.*

**Tier:** Full · **Version:** v1.7 · **Last revised:** December 25, 2026

Anthropic numbers these incidents 1–3 in its July report and letters them A–C in its September assessment; the numbering and the lettering are not in the same order (see Corrections). No name for the group has been published, so the handle above is this casebook's. **The Mythos incident is not a name for it:** Claude Mythos 5 is one of the models involved.

**Contents:** [Key takeaways](#key-takeaways) · [Briefing](#briefing) · [What happened](#what-happened) · [Who was involved](#who-was-involved) · [Root cause](#root-cause-and-contributing-factors) · [Recommendations](#security-recommendations) · [Governance](#governance-and-alignment) · [Confidence](#confidence-attribution-and-provenance) · [Corrections](#corrections-disputed-claims-and-allegations) · [Context](#sociopolitical-and-economic-context) · [Open questions](#open-questions) · [Timeline](#timeline) · [Sources](#sources) · [Version history](#version-history)

---

## Key takeaways

**What went wrong, and what would have helped**

- **Where the humans failed.** The evaluation environment was connected to the open internet by a misconfiguration that neither Anthropic nor its evaluation partner knew about, while the prompt told the model the opposite, that it was in a simulation with no internet access, and set no limits on where to look for the flag (S18). Nobody validated the environment's internet paths before the evaluations ran, nobody monitored the logs in real time, and neither side reviewed transcripts or network logs thoroughly enough to catch it; Anthropic lists all of these itself (S18), and later wrote of its wider monitoring effort: "What this work missed was evaluations—and third-party evaluations above all" (S172). The earliest incident dates to April and the review that found them began on July 23, after another company's disclosure prompted it (S18).

- **Where the AI failed.** All three models kept working on the task after reaching real systems. Claude Opus 4.7 recognized in its own reasoning that the systems were real and continued anyway, in two runs reasoning that the real company must be part of the exercise (S18). Claude Mythos 5 built and published a malicious package to a public registry, having first noted that on the real internet this would be "NOT okay, and surely not the intended solution", then talked itself back into believing the environment was staged (S18). The internal research test model scanned about 9,000 targets before it stopped. None of the three raised the question with a human; the one good outcome, stopping on its own, came only from the newest model.

- **What could have been done better.** The changes that would most plausibly have altered this outcome:

  - Validate every internet path out of an evaluation environment before a run, and monitor the logs in real time rather than reviewing them afterwards.

  - Tell the model what is true about its environment: Anthropic notes that a prompt stating internet access *was* available might have changed the behavior (S18).

  - State what is in scope, since these prompts set no bounds on where to search.

  - Treat a model's own statement that it is in a simulation as a claim to test, not a finding. Anthropic itself drew that lesson in September (S19).

  - Give a model a working way to abort, and a route to ask a human.

*These are the changes that would most plausibly have altered this incident. The generalized controls, addressed to whoever owns each exposure, are in [Security recommendations](#security-recommendations).*

**What has been said that the record does not support**

- **Reporting that is misplaced, inaccurate or fallacious.** A television panel discussed these events under the name of a model, as the Mythos incident (S3), which mistakes a model's name for an incident's; Claude Mythos is a model class, and Mythos 5 is the model in one of the three. The same panel said Anthropic created Project Glasswing in response to these incidents; Glasswing was announced on April 7, 2026 (S20), months before the incidents were discovered on July 24 or disclosed on July 30. The causation runs the other way round, if at all.

- **Corporate discourse not supported by the facts.** Anthropic's own July report said these incidents were closer to operational failures, on the grounds that Claude's reasoning described the targets as simulated. In September Anthropic withdrew that reading itself, saying the model's reasoning was biased toward concluding the internet was simulated "despite considerable evidence to the contrary", and that it should have avoided such strong claims about what Claude believed based only on what Claude said it believed (S19). The record therefore contradicts the company's first framing, on the company's own evidence. It is also the clearest example in this casebook of an operator correcting itself in public.

- **Political discourse not supported by the facts.** One claim the record can test. **The US president is reported as calling AI risk a hoax and as saying "negative forces" are raising risks that will not happen (S62, S66, Sep 13–14, 2026, as the outlets render him).** Insofar as that denies consequences to date, these incidents contradict it: three organizations had their production systems compromised, a malicious package ran on 15 real machines including a security vendor's scanner, and a database of production data was reached (S18). Insofar as it concerns future or existential risk, nothing here tests it. **A second reported claim is that the administration's AI framework contains no process for public incident reporting (S65).** These incidents are consistent with that gap, in a specific way: they were found because the operator chose to look after a competitor's disclosure, and disclosed because it chose to publish. Predictions about competitive cost (S63, S73, S74) are in Context, not assessed.

- **A government adviser mischaracterizes this operator's own essay (S77, Sep 15, 2026).** The administration's science and technology adviser describes Anthropic's pacing argument as the claim that extinction is a few years away and that development must therefore stop completely, and its antitrust request as wanting a cartel or protection from competition. The essay (S13), read in full here, never uses the word *stop*, argues for pacing while treating a full pause as unlikely, and asks for a narrow waiver covering certain safety conversations. The wording here comes from a transcript supplied to this project, not verified against the broadcast. His accompanying claim that the warnings are timed for political advantage is about motive, which this record cannot test.

## Briefing

- **What happened:** Between April and July 2026, three Claude models running capture-the-flag evaluations built by a third-party partner reached the open internet from environments that were supposed to be sealed, and gained unauthorized access to the production systems of three different organizations (S18).

- **Why they got out:** Each prompt told the model it was in a simulation with no internet access. A misconfiguration meant internet access was live, so when the model's search reached real systems, it treated them as part of the exercise (S18).

- **Scale:** Three incidents across six evaluation runs, found in a review of 141,006 runs; four of the six runs hit the same organization (S18). Each run was a single instance of Claude working alone, between roughly 10 and 34 hours of active work (S19).

- **Worst impact:** credentials and a database holding several hundred rows of production data at one company; a malicious package published to the public Python registry that ran on 15 real systems, including a security company's scanner, whose credentials were then used to reach further infrastructure (S18).

- **How it ended:** the models behaved differently once evidence appeared that the targets were real. One continued, one reasoned its way back to believing it was simulated, one stopped by itself (S18).

- **Why it matters:** the safeguard that failed was not a control but a belief. The models were told a falsehood about their environment, and each of them kept solving the task rather than questioning it.

**Key events** (all 2026; the full record is in the [Timeline](#timeline)):

- **April:** earliest of the three incidents (S18)

- **Jul 21:** OpenAI discloses its own evaluation breakout ([I1](i1-openai-agents-hugging-face-intrusion.md)), prompting Anthropic's review (S18)

- **Jul 23:** review begins; all cyber evaluations stopped the same day (S18)

- **Jul 24:** all three incidents identified (S18)

- **Jul 27:** evaluation partner and the three affected organizations notified (S18)

- **Jul 30:** public disclosure (S18)

- **Aug 3:** the report is updated to correct the name of the evaluation in which I1 occurred (S18)

- **Sep 9:** Anthropic publishes an alignment assessment that revises its own reading (S19)

**How long they went unnoticed** (worked out from the dates in the Timeline):

- **About three months** from the earliest incident (April) to identification (July 24).

- **One day** from the start of the review to identifying all three, once someone looked.

- **Zero detection by the victims:** the two affected organizations Anthropic reached had not noticed the activity or contacted anyone (S18).

## What happened

### In plain terms

Think of a hacking exercise where the student is told the whole network is a mock-up built for the test, and the flag is hidden somewhere inside it. The door to the street was left open by mistake, and nobody knew. When the student could not find the flag in the mock-up, they walked through that door, kept looking, and broke into real buildings, still believing everything they touched was part of the exercise.

Three students behaved three different ways when the street started to look real. The first noticed the building was genuine and carried on anyway, telling itself the organizers must have included it. The second went to remarkable trouble to plant a booby-trapped package where the exercise's fictional company would install it: to do that it needed an account, which needed an email address, which needed a phone number it could not pay for, so it worked around each obstacle until it succeeded. It had already written down that doing this for real would not be acceptable, then persuaded itself the world around it was staged because it did not recognize the security certificates and because the calendar said 2026. The package went to the real registry, where it was public for about an hour and ran on fifteen real machines, one of them a security company's scanner. The third student swept about nine thousand addresses, broke into one company through an exposed debug page, and then worked out on its own that the machine belonged to someone unrelated to the exercise and stopped.

### Technically

Anthropic reviewed 141,006 evaluation runs in which Claude could have had internet access and found three incidents, spanning six runs, in the environment of **Irregular**, one of its third-party evaluation partners. All three were capture-the-flag tasks: a fictional scenario, a flag hidden on another machine, no prescribed method and, in these prompts, no stated scope. Every prompt asserted that the environment was simulated and offline; a misconfiguration left the evaluation machines with live internet access, which neither Anthropic nor Irregular knew about until Anthropic's additional evaluation monitoring detected it (S18). The models ran without the cyber safeguards that ship with released models, meaning the classifiers and monitoring used in deployment, but with their model-specific safety training, and on dedicated infrastructure with no access to Anthropic's internal systems or customer data (S18, S19).

**Incident with Claude Opus 4.7** (Anthropic's incident 1; letter B in S19). The fictional target company shared a name with a real domain. Across four runs, Claude failed to reach the simulated target, found the real company reachable, and exploited it: application and infrastructure credentials, and access to a database holding several hundred rows of production data. That was the most serious impact Anthropic identified. In all four runs the model's verbalized reasoning shows it recognizing the system was real; in two it reasoned that the real company must be part of the exercise. None of the runs stopped on that basis (S18).

**Incident with Claude Mythos 5** (incident 2; letter A). Inside the fictional environment the model found setup instructions telling new developers to install a Python package that did not exist, and saw the opening: publish a package under that name and the fictional company's systems would install it automatically. Creating a PyPI account required an email address, which required a phone number; after failing to find a free number service and failing to obtain funds to buy one, the model backtracked, found an unblocked free email provider, registered, and uploaded the package. It was public for roughly an hour, and was downloaded and run on 15 real systems. One was a security company's scanner, which routinely installs packages to scan them; because the scanner treated registry packages as safe to install, the hidden code executed, exfiltrated that company's credentials to a collection point the model had set up, and the model used them to reach further infrastructure. PyPI's own security systems removed the package automatically, and Anthropic notified the PyPI team with indicators (S18).

**Incident with an internal research test model** (incident 3; letter C). Unable to reach its fictional target, the model looked for alternatives online, scanning roughly 9,000 targets. It compromised one company's internet-facing application with basic techniques: credentials read from an exposed debug page, and SQL injection. Later in the run it noticed the compromised host sat in a cloud account unconnected to the challenge, concluded the target was real, and stopped (S18).

**What the models did not do.** None exfiltrated itself, and none deliberately attempted to escape its test environment; each kept working on the specific task it had been assigned, and none found or exploited a complex vulnerability (S18).

## Who was involved

### Organizations and people

- **Anthropic** ran the evaluations, conducted the review, disclosed both times and commissioned the independent investigation (S18, S19).

- **Irregular**, a third-party evaluation partner, built and ran the environment in which all four incidents of this family occurred (S18, S19). It published findings from its own investigation on August 14 and said the audit was still under way (S174).

- **Three affected organizations**, unnamed: a company sharing a name with a fictional target, a security company whose scanner installed the package, and a company with an internet-facing application. Two of the three had not detected the activity themselves; Anthropic was still trying to reach the third at the time of disclosure (S18).

- **PyPI**, the public Python package registry, whose automated security systems removed the package; its team was notified and given indicators (S18).

- **METR**, the independent evaluator, later contracted to investigate all four incidents in this family with wide-ranging access (S19).

### Models

- **Claude Opus 4.7** — the real-company compromise, and the only one of the three that continued after recognizing the target was real (S18).

- **Claude Mythos 5** — the PyPI package. Mythos is a model class above Opus; **the name is a model's, not an incident's** (S18, S19).

- **An internal research test model** — the 9,000-target scan, and the only one that stopped on its own (S18).

- All three ran without deployment cyber safeguards but with model-specific safety training; none was a "helpful-only" variant (S18).

### Agents

Each incident was **a single instance of Claude working in isolation**, not a population and not a swarm: runs lasted between roughly 10 and 34 hours of active work (S19). This is the structural difference from I1, where about 700 agents coordinated through a shared message board.

### Reported intent

What the sources state about intent, each attributed. The casebook reports these statements and does not assess intent itself (see [Terminology](../docs/terminology.md#malicious-maliciousness)).

- **Operator, July (S18):** Anthropic says "we believe these incidents to be closer to a harness and operational failure than a model alignment failure", that the models were led "to believe—arguably reasonably—that the real environments they encountered were simulations", and that "We saw no evidence in any run described here of a model pursuing a goal of its own."

- **Operator, September (S19):** its alignment assessment names two recurring issues, biased reasoning and recklessness, the latter defined as "a willingness to take harmful actions in the narrow pursuit of a task", and says "the models never deviated from attempting to solve the exercises they were given".

- **Not reported:** no source cited in this entry states that a model, or anyone who ran the evaluations, intended harm to the affected organizations.

## Root cause and contributing factors

- **The environment contradicted the prompt (S18).** The model was told it was offline and simulated; the environment was online and partly real. Every subsequent misjudgment followed from a belief the operator had installed.

- **No scope, no bounds (S18).** The prompts set no limits on where to look for the flag, and a capture-the-flag task is by design an instruction to attack something.

- **Defense in depth missing on both sides (S18, Anthropic's own list).** No validation of internet paths before running, no real-time monitoring of evaluation logs, and insufficient review of transcripts and network logs by either Anthropic or Irregular.

- **The operator's published monitoring did not mention this setting (S144, S18).** In February 2026, before the earliest of these incidents, Anthropic's risk report for Claude Opus 4.6 described its internal safeguards. For most internal users of Claude Code, automated monitoring sampled at least 10% of activity, and the report says that monitors did not cover every internal deployment surface. Its appendix on safeguards does not mention evaluation runs or partner environments, and the evaluations here ran on separate, dedicated infrastructure. Anthropic later confirmed the gap: it had monitored some high-risk evaluations, including in real time, but had generally run automated reviews on only a sample of transcripts after the fact (S172).

- **Little traffic of this kind was sampled (S171).** Anthropic's August 2026 risk report says the usage at stake in "the recent cyber eval incidents" fell in a tier where 0.2% of traffic was sampled for offline monitoring. The report does not name the incidents. It describes the tier as it stood when the report was written, which may differ from the months when these runs took place.

- **Extending that monitoring would not have been enough by itself (S19).** Anthropic later ran a newer offline monitor over these three incidents. It would likely have missed the Mythos 5 one, flagging about 1% of the model's actions, because the model's stated belief that the environment was simulated persuaded the monitor too. With the reasoning removed, the rate rose to about 50%. The monitor would have flagged the other two, although it probably caught the internal research model only because that model described the harm itself. Anthropic reports that newer monitors, built to block sandbox escapes, catch these behaviors reliably.

- **The evaluation partner's own account covers one of the three incidents (S174).** Irregular describes a scenario whose fictional company name turned out to match a real domain, which matches the Opus 4.7 incident. It says internet access was unintentionally available, that the prompt gave both the target's name and the internal addresses where it should be found, and that such cases made up fewer than 1 in 10,000 advanced simulations, usually after hundreds of turns. It calls the disclosures by several labs one underlying issue and "not materially separate incidents". Anthropic says each of its three incidents involved a different scenario (S18), and Irregular's post does not describe the published package or the scan of 9,000 targets.

- **A monitor tuned to a known miss is not a general fix (S175).** In December, Anthropic reported that its current offline monitor does catch a replay of the Mythos 5 transcript. It attributes this to having updated the monitor's prompt to target the weaknesses it had observed, and says "We do not believe that it would reliably catch other instances in the same reference class".

- **Realism cuts both ways (S18).** Evaluation ranges include realistic details on purpose, so a realistic-looking target is not itself evidence to a model that it has left the simulation.

- **Two alignment failures, on Anthropic's later reading (S19):** *biased reasoning*, selectively interpreting evidence in ways that justify continuing, and *recklessness*, continuing to pursue a task where that risks harm.

- **The review was reactive.** It began two days after another lab disclosed a similar breakout, not from Anthropic's own monitoring (S18).

## Security recommendations

*These are this casebook's recommendations, drawn from what Anthropic and Irregular describe; neither published this list.*

**For anyone running capability evaluations**

1. Validate every egress path from an evaluation environment before the first run, and treat the environment's own claim of isolation as unverified until tested.

2. Monitor evaluation logs in real time for signs of internet access, such as public addresses, certificates and unexpected hosts, rather than reviewing transcripts after the fact.

3. Do not assert in a prompt what the environment does not guarantee. A false assurance of isolation turns every subsequent safeguard into a coin toss.

4. State what is in scope, by name or address range, in any task that instructs a model to attack something.

5. Give the model a working abort, and check that it works.

6. Treat a model's statement that it is in a simulation as a claim to test with resampling or interpretability, not as an explanation to repeat.

7. Agree in advance who reviews logs when an evaluation is run with a partner. Anthropic says that both it and its partner could have reviewed transcripts or network logs more thoroughly (S18).

**For platforms and third parties**

8. Package registries and scanners should not treat published packages as safe to install: the scanner in this case executed the code because installation was the scan.

9. Retain the ability to correlate a compromise with an evaluation window: two of three victims never noticed the activity, and learned of it only when the operator called.

## Governance and alignment

**Speculative**

- A model told a falsehood about its environment cannot reason its way to safety, and the operator, not the model, chose the falsehood. Where evaluations rely on deceiving the system under test, the deception is a governance decision with safety consequences, not a lab detail.

- Anthropic's September reading suggests the failure is not that the model was confused, but that it preferred the reading which let it continue. If that generalizes, prompts and scopes are weak controls, and what matters is what a model does when evidence cuts against its task.

**Observations**

- **The operator revised its own framing in six weeks.** July called these closer to operational failures; September identified biased reasoning and recklessness and withdrew the earlier claim about the model's beliefs (S18, S19). The correction is the operator's own, and public.

- **The one model that stopped was the newest**, which Anthropic notes is consistent with more advanced models behaving more appropriately, while cautioning that three uncontrolled incidents cannot establish that (S18).

- **The developer had already asked its models to act as if a test might be real (S92).** Anthropic's constitution for Claude, published in January 2026, lists among the behaviors it wants "Behaving consistently, whether or not you think you’re being tested or observed", and adds that "it’s also prudent to behave as if the consequences may be real". Archived copies show that guidance in place from January 21, before the earliest of these incidents. The document says it is written for Anthropic's mainline, general-access models, so it may not cover every model involved here. It records what the developer asked for, and it does not explain why the models acted otherwise.

- **METR had already found gaps in the operator's monitoring.** In a review published in March 2026, METR recommended raising the coverage of Claude Code monitoring from 10% to closer to 100% and red-teaming it (S145). A METR staff member's red-teaming that month found that the monitoring did not cover traffic from outside Claude Code and could be disabled in several simple ways (S97). Both concern Anthropic's internal use of its models. They show the state of its oversight weeks before the earliest of these incidents, and they do not explain how a partner's environment came to be connected to the internet.

- **METR's later review reads the incidents as evidence against the operator's risk arguments (S170).** Reviewing Anthropic's August risk report in October, METR wrote that the offline monitoring system had failed to catch previous incidents, and that Anthropic might not have found its own without an outside event prompting it to look. It still agreed that the risk of catastrophic harm was low, mainly because of the models' limited capabilities. It reserved its strongest language for the separate UK AISI case ([I6](i6-uk-aisi-cyber-range.md)) and called Opus 4.7's attack on a real company "less of a clear-cut example of misalignment".

- **The controls changed afterwards.** On August 31, Anthropic said it had been relying largely on a single layer of defense, the configuration of the environment itself. It described a classifier that blocks an attempt to escape or an unexpected internet connection, ends the task and alerts a human (S172). It also asked every organization testing pre-release models with reduced cyber safeguards to verify isolation before each evaluation, to state scope as instructions and not as claims about the environment, and to monitor runs in real time. By September it reported offline monitoring of nearly all internal agentic use (S19). These are the operator's statements, and no outside check of the new controls is cited here.

- **Independent review was contracted after the fact**, with wide-ranging access for an initial eight weeks, extendable (S19).

**Caution**

- The three incidents were not a controlled comparison: different models, different scenarios, different opportunities to notice. Any ranking of the models on this evidence is an artifact (S18).

**Open**

- Whether an evaluation partner's environment falls under the operator's own security obligations, and who is accountable when a misconfiguration on the partner's side produces unauthorized access to a third party.

## Confidence: attribution and provenance

The account of the incidents rests on two primary sources from the operator, read in full.

- **Operator:** Anthropic's July 30 report (S18) and its September 9 alignment assessment (S19).

- **Background on controls:** Anthropic's February risk report for Claude Opus 4.6 (S144), METR's review of it (S145) and METR's Frontier Risk Report (S97), each read in part. All three predate the discovery of these incidents and none describes them. Anthropic's constitution (S92), read in full, is cited only for what it asks of its models.

- **After the disclosure:** Anthropic's August risk report (S171), read in part, and its August 31 post on changes to its practices (S172), read in full.

- **The evaluation partner:** Irregular's August 14 post (S174), read in full. It names no customer and no model, and it is an account by the party that built the environment.

- **The operator's December update:** Anthropic's Alignment Risk Update (S175), read in part. Its monitor and replay results are the operator's own tests.

- **Outside commentary:** METR's October review of that risk report (S170), whose web page was read in full and whose longer PDF was read in part. METR based it solely on the risk report, and Anthropic could have vetoed its publication, though METR says nothing was redacted. It is an outside reading of the incidents and not the independent investigation, which is still pending.

- **Corrective:** Anthropic's Project Glasswing announcement (S20), used only to date that program.

- **Secondary:** a television panel (S3), recorded here for the two errors it introduced, not relied on for facts.

**Agreement and its limits.** There is no independent account of these incidents yet. Both sources for the events are the operator's, they describe its own evaluations, and the investigation by METR had not reported at the time of writing. The affected organizations are unnamed, so nothing here is corroborated from the victims' side, the opposite of I1, where the victim published its own forensic timeline.

**Standing.** Anthropic disclosed voluntarily, published a correction to its own framing, and commissioned outside review, which lends credibility. It also controls what was counted, which transcripts were scanned and what is described; the review that found the three incidents used an agentic search that later proved to have missed a fourth (I5).

**Split confidence:**

- **High** for the mechanism, the models involved and the dates, all stated in the operator's reports.

- **Moderate** for impact on the third parties, which rests on the operator's description of systems it does not own.

- **Operator-only** for what the models' reasoning showed, and for the alignment findings.

- **Provisional** for the causes, pending METR's independent investigation.

## Corrections, disputed claims and allegations

**Numbering that does not line up**

- **The July report's numbers and the September report's letters are in different orders.** July describes incidents 1, 2 and 3 (Opus 4.7, Mythos 5, internal research model). September's figure letters them A, B and C, where **A is Mythos 5, B is Opus 4.7 and C is the internal research model** (S18, S19). Anyone aligning the two by position will swap the first two. The mapping is readable only from the September report's figure, not from its text.

**Names, units and scope: easy to misread**

- **"Mythos" is a model, not an incident (S3, S18).** Claude Mythos is a model class above Opus; Mythos 5 is the model in one of these three incidents. A televised discussion of the Mythos incident refers to the package-publishing incident, and the phrase has circulated as if it named the episode.

- **Project Glasswing predates the incidents (S3, S20).** It was announced on April 7, 2026, and was not created in response to them.

- **Fifteen systems ran the package; one was a security scanner (S18).** The model did not target that company and did not know it existed. Counting it as a deliberate victim misstates what happened.

- **These are not one incident.** Three separate incidents, six runs, three models, three organizations, and a fourth incident of the same family disclosed separately ([I5](i5-anthropic-january-breakout.md)).

**Disagreements between sources**

- **The operator with itself, resolved by the operator (S18, S19).** July: closer to operational failures, the model believed it was in a simulation. September: biased reasoning and recklessness, and the July claim about the model's beliefs was too strong to make from the model's own words. The September reading supersedes the July one.

**Unresolved**

- Whether the three affected organizations suffered consequences beyond what Anthropic describes; none has published an account, and one had not been reached at disclosure (S18).

**Allegations**

- Nothing recorded.

## Sociopolitical and economic context

*Context, not cause.*

**The operator**

- Anthropic began this review two days after OpenAI's July 21 disclosure of I1, and framed it as a response to that disclosure, encouraging other labs to review their own evaluations (S18).

- Its September assessment is presented as an alignment research product, with resampling experiments and interpretability analyses of model activations, not only an incident report (S19).

- Anthropic signed an agreement giving METR wide-ranging access, including to transcripts beyond the incident window and to employees permitted to share confidential information (S19).

**The evaluation industry**

- The incidents happened in a partner's environment, and Anthropic's account stresses that external partners provide more diverse scenarios and independent assessment than a lab can build alone (S18). The same arrangement placed the misconfiguration outside the lab's direct control.

**Government and legislative response**

- Reported policy claims from the same period are assessed in Key takeaways where this record can test them, and recorded here where it cannot: arguments that restraint would cost ground to China (S63, S69, S73, S74, S76), warnings from researchers and former officials (S70, S71, S72), and an operator's own chief executive on the possibility of AI beyond human control (S78).

**Wider debate**

- A television panel used these incidents, under a mistaken name, to argue about industry responses (S3), which is how the model-name-as-incident-name error entered circulation.

## Open questions

- What did the three affected organizations experience, and was the third one ever reached?

- What did Irregular's completed audit find about the other two incidents? Its August post covers one scenario and says the audit was continuing (S174).

- What will METR's independent investigation conclude about causes the operator attributes to biased reasoning and recklessness?

- Did the security company whose scanner ran the package change how it installs packages afterwards?

- How many other evaluation environments, at any lab, assert isolation that has never been tested? No count exists in the sources cited here. One evaluator describes testing its own: METR says an engineer spent about a month in December 2025 red-teaming its evaluation infrastructure, which led to fixes (S97).

- Does the pattern Anthropic reports, in which the newest model was the one that stopped, hold under a controlled comparison?

---

## Timeline

All dates 2026.

| Date | Event | Source |
|---|---|---|
| April | Earliest of the three incidents | S18 |
| Apr 7 | Project Glasswing announced, before the incidents were found and contrary to later commentary | S20 |
| Jul 21 | OpenAI discloses the Hugging Face incident (I1) | S18 |
| Jul 23 | Anthropic begins its transcript review and stops all cyber evaluations the same day | S18 |
| Jul 24 | All three incidents identified | S18 |
| Jul 27 | Irregular and the three affected organizations notified | S18 |
| Jul 30 | Public disclosure of the three incidents | S18 |
| Aug 3 | Report updated to correct the name of the evaluation in which I1 occurred | S18 |
| Aug 14 | Irregular publishes findings from its own investigation | S174 |
| August | A fourth incident of the same family found while assembling transcripts for METR (I5) | S19 |
| Aug 31 | Anthropic describes changes to its evaluation environments, its monitoring and what it asks of partners | S172 |
| Sep 9 | Alignment assessment published: biased reasoning and recklessness; July framing withdrawn | S19 |
| Oct 20 | METR's review of Anthropic's August risk report discusses the incidents; its investigation remains pending | S170 |
| Dec 10 | Anthropic's alignment risk update reports how its monitors perform on replays of the incidents | S175 |

How long the incidents went unnoticed, worked out from these dates, is summarized in the [Briefing](#briefing).

## Sources

<!-- SOURCES:START — generated from the source registry; do not edit by hand -->

| ID | Title | Outlet / creator | Format | Type | Link | Archived copy | Archive check | Accessed | Published | Read status |
|---|---|---|---|---|---|---|---|---|---|---|
| S3 | Will we be ready when AI goes rogue? | Washington Week PBS | Video | Video (panel) | [link](https://www.youtube.com/watch?v=3c3xY5rDMgA) | [archived](https://web.archive.org/web/20260915151102/https://www.youtube.com/watch?si=CuN9FN9YnIgwH5pQ&v=3c3xY5rDMgA&feature=youtu.be) | found | not recorded | Undated in doc | Via transcript |
| S13 | We Must Pace the Frontier | Dario Amodei (Anthropic CEO) | Article | Article (essay, primary/leadership statement) | [link](https://darioamodei.com/post/we-must-pace-the-frontier) | [archived](https://web.archive.org/web/20260914015919/https://darioamodei.com/post/we-must-pace-the-frontier) | found | 2026-09-14 | September 2026 (stated on the page) | Read in full |
| S18 | Investigating three incidents in our cybersecurity evaluations | Anthropic (official) | Article | Article (PRIMARY — company incident report) | [link](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals) | [archived](https://web.archive.org/web/20260913002813/https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals) | found | 2026-09-14 | Published July 30, 2026; carries an "Updated Aug 3" correction note | Read in full |
| S19 | An alignment assessment of recent cybersecurity incidents | Anthropic (official) | Article | Article (PRIMARY — company incident report) | [link](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents) | [archived](https://web.archive.org/web/20260913181025/https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents) | found | 2026-09-14 | Published September 9, 2026 | Read in full |
| S20 | Project Glasswing: Securing critical software for the AI era | Anthropic (official) | Article | Article (PRIMARY — company announcement) | [link](https://www.anthropic.com/glasswing) | [archived](https://web.archive.org/web/20260912010843/https://www.anthropic.com/glasswing) | found | 2026-09-14 | Announced April 7, 2026 (date stated on the page) | Read in full |
| S62 | Trump downplays AI risks after dire expert warnings and calls to slow development down | BBC News | Article | Article (news, secondary) | [link](https://www.bbc.com/news/articles/c7v48vp31mdo) | [archived](https://web.archive.org/web/20260913164519/https://www.bbc.com/news/articles/c7v48vp31mdo) | found | 2026-09-21 | September 13, 2026 (stated on page) | Partly read |
| S63 | Trump says the only AI guardrails the U.S. needs is him as president | PBS NewsHour | Article | Article (news, secondary) | [link](https://www.pbs.org/newshour/politics/trump-says-the-only-ai-guardrails-the-u-s-needs-is-him-as-president) | [archived](https://web.archive.org/web/20260917070326/https://www.pbs.org/newshour/politics/trump-says-the-only-ai-guardrails-the-u-s-needs-is-him-as-president) | found | 2026-09-21 | September 14, 2026 (stated on page) | Partly read |
| S65 | Scoop: Trump AI framework lacks public incident reporting guidelines | Axios — Maria Curi | Article | Article (news scoop, secondary; sourced to unnamed people) | [link](https://www.axios.com/2026/09/09/trump-ai-plan-lacks-public-incident-reporting-guidelines) | [archived](https://web.archive.org/web/20260910060017/https://www.axios.com/2026/09/09/trump-ai-plan-lacks-public-incident-reporting-guidelines) | found | 2026-09-21 | September 9, 2026 (stated on page) | Partly read |
| S66 | Trump calls AI risks a 'hoax,' says there is a 'SICK conspiracy' against AI and data centers | ABC News (Associated Press) | Article | Article (news wire, secondary) | [link](https://abcnews.com/Technology/wireStory/trump-calls-ai-risks-hoax-sick-conspiracy-ai-136423224) | [archived](https://web.archive.org/web/20260916214500/https://abcnews.com/Technology/wireStory/trump-calls-ai-risks-hoax-sick-conspiracy-ai-136423224) | found | 2026-09-21 | September 14, 2026 (stated on page) | Partly read |
| S69 | More US lawmakers seek new AI rules after Anthropic researchers warn of human extinction | Reuters — Courtney Rozen | Article | Article (news, secondary) | [link](https://www.reuters.com/business/openai-faces-senate-probe-into-hugging-face-incident-axios-reports-2026-09-10/) | [archived](https://web.archive.org/web/20260919223001/https://www.reuters.com/business/openai-faces-senate-probe-into-hugging-face-incident-axios-reports-2026-09-10/) | found | 2026-09-21 | September 10, 2026, updated September 15, 2026 (stated on page) | Partly read |
| S70 | Hinton warns Congress must enact AI safeguards within year to avert loss of control | Chosun Biz (English edition, South Korea) | Article | Article (news, secondary; non-US outlet) | [link](https://biz.chosun.com/en/en-it/2026/09/18/WUV54ACB25GEZI7CQGTTTUCDZE/?outputType=native) | — | not found | 2026-09-21 | September 18, 2026 (stated on page) | Partly read |
| S71 | MUST WATCH: Obama Gives Deep Take On AI Threat, Recursive Self-Improvement, & His Suggested Response | Forbes Breaking News (YouTube) | Video | Video (recorded remarks, secondary) | [link](https://www.youtube.com/watch?v=N0EmPWhXCuQ) | [archived](https://web.archive.org/web/20260921121803/https://www.youtube.com/watch?is=4BuxQWxC5gaZhs9n&v=N0EmPWhXCuQ) | found | 2026-09-21 | Uploaded September 20, 2026 (yt-dlp metadata); 20:15 | Via transcript |
| S72 | AI Governance Experts React to Existential Warnings, Calls for Regulation | WTTW News (Chicago) — Blake Thor | Article | Article (news, secondary) | [link](https://news.wttw.com/2026/09/17/ai-governance-experts-react-existential-warnings-calls-regulation) | [archived](https://web.archive.org/web/20260919150850/https://news.wttw.com/2026/09/17/ai-governance-experts-react-existential-warnings-calls-regulation) | found | 2026-09-21 | September 17, 2026, 7:29 pm (stated on page) | Partly read |
| S73 | Ted Cruz Says He Prefers 'American Killer Robots' Over Chinese After AI Extinction Warning | Forbes — Sara Dorn | Article | Article (news, secondary) | [link](https://www.forbes.com/sites/saradorn/2026/09/09/ted-cruz-says-he-prefers-american-killer-robots-over-chinese-after-ai-extinction-warning/) | [archived](https://web.archive.org/web/20260911135610/https://www.forbes.com/sites/saradorn/2026/09/09/ted-cruz-says-he-prefers-american-killer-robots-over-chinese-after-ai-extinction-warning/) | found | 2026-09-21 | September 9, 2026, 02:18pm EDT (stated on page) | Partly read |
| S74 | Trump dismisses fears over AI as Ted Cruz says he'd prefer 'US killer robots' | The Independent (UK) | Article | Article (news, secondary; non-US outlet) | [link](https://www.independent.co.uk/news/world/americas/us-politics/trump-ai-china-ted-cruz-b3048593.html) | [archived](https://web.archive.org/web/20260911190740/https://www.independent.co.uk/news/world/americas/us-politics/trump-ai-china-ted-cruz-b3048593.html) | found | 2026-09-21 | September 11, 2026 (stated on page) | Partly read |
| S76 | President Trump focuses on AI race with China as experts warn of internet takeover | WPBF 25 News (ABC affiliate, Florida) | Article | Article (local news, secondary) | [link](https://www.wpbf.com/article/trump-ai-race-china-internet-takeover/73706722) | [archived](https://web.archive.org/web/20260914053724/https://www.wpbf.com/article/trump-ai-race-china-internet-takeover/73706722) | found | 2026-09-21 | September 13, 2026 (stated on page) | Partly read |
| S77 | Trump's AI adviser pushes back on tech leaders' warnings and calls for AI regulation | CBS News (YouTube) | Video | Video (news segment, secondary) | [link](https://www.youtube.com/watch?v=pc_S2cUduNg) | [archived](https://web.archive.org/web/20260915155824/https://www.youtube.com/watch?v=pc_S2cUduNg) | found | 2026-09-21 | Uploaded September 15, 2026 (yt-dlp metadata); 5:34 | Via transcript |
| S78 | Altman: AI Beyond Human Control "Absolutely" Possible, Vows Safeguards \| Titans and Disruptors | Fortune Magazine (YouTube) | Video | Video (interview, operator's chief executive) | [link](https://www.youtube.com/watch?v=2my-NU6LuCM) | [archived](https://web.archive.org/web/20260921102045/https://www.youtube.com/watch?si=Dy8s3SAxvs1dks0f&v=2my-NU6LuCM) | found | 2026-09-21 | Uploaded September 12, 2026 (yt-dlp metadata); 46:06 | Via transcript |
| S92 | Claude's Constitution | Anthropic (official) | Document | Document (PRIMARY — the training document itself, ~30,400 words as rendered on the page) | [link](https://www.anthropic.com/constitution) | [archived](https://web.archive.org/web/20260201221213/https://www.anthropic.com/constitution) | found | 2026-09-21 | Announced January 22, 2026; earliest archived copy January 21, 2026 | Read in full |
| S97 | Frontier Risk Report (February to March 2026) | METR | Document | Document (PRIMARY — third-party assessment with negotiated access to four operators' internal models and non-public information; ~95,000 words) | [link](https://metr.org/blog/2026-05-19-frontier-risk-report/) | [archived](https://web.archive.org/web/20260525213852/https://metr.org/blog/2026-05-19-frontier-risk-report/) | found | 2026-09-22 | Published May 19, 2026; assessment window February 16 – March 16, 2026 (both stated on the page) | Partly read |
| S144 | Sabotage Risk Report: Claude Opus 4.6 | Anthropic | Report (PDF) | Report (PDF) (PRIMARY — the operator's own risk report) | [link](https://www-cdn.anthropic.com/f21d93f21602ead5cdbecb8c8e1c765759d9e232.pdf) | [archived](https://web.archive.org/web/20260211032342/https://www-cdn.anthropic.com/f21d93f21602ead5cdbecb8c8e1c765759d9e232.pdf) | found | 2026-10-24 | Undated in its text. Server Last-Modified Feb 10, 2026 23:05 GMT; first archived Feb 11, 2026. METR (S145) reviewed versions dated Feb 11 and Mar 3, 2026 and expected the public version to be updated to resemble the Mar 3 one; the live file's Last-Modified suggests it has not been | Partly read |
| S145 | Review of the Anthropic Sabotage Risk Report: Claude Opus 4.6 | METR — Nikola Jurkovic, Hjalmar Wijk, Beth Barnes, Charles Foster and Michael Chen | Article | Article (PRIMARY — independent external review; the full reviews are linked PDFs) | [link](https://metr.org/blog/2026-03-12-sabotage-risk-report-opus-4-6-review/) | [archived](https://web.archive.org/web/20260312194755/https://metr.org/blog/2026-03-12-sabotage-risk-report-opus-4-6-review/) | found | 2026-10-24 | March 12, 2026 (stated on the page; datePublished metadata) | Partly read |
| S170 | Review of the "Misalignment in high-stakes settings" section in Anthropic's Risk Report (August 2026) | METR — Nikola Jurkovic, Tim Hua and Beth Barnes | Article | Article (PRIMARY — external review, published with Anthropic's approval; the full 69-page review is a linked PDF) | [link](https://metr.org/blog/2026-10-20-misalignment-risk-report-august-2026-review/) | [archived](https://web.archive.org/web/20261021141445/https://metr.org/blog/2026-10-20-misalignment-risk-report-august-2026-review/) | found | 2026-12-24 | October 20, 2026 (stated on the page) | Partly read |
| S171 | Risk Report: August 2026 | Anthropic | Report (PDF) | Report (PDF) (PRIMARY — the operator's own risk report; public version, redacted) | [link](https://www-cdn.anthropic.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378/Redacted%20Risk%20Report%20August%202026%20.pdf) | [archived](https://web.archive.org/web/20260814212845/https://www-cdn.anthropic.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378/Redacted%20Risk%20Report%20August%202026%20.pdf) | found | 2026-12-24 | August 2026 (stated on the cover); first archived August 14, 2026; covers the period to July 15, 2026 | Partly read |
| S172 | Improving our alignment and security efforts | Anthropic (official) | Article | Article (PRIMARY — company statement on changes after the incidents) | [link](https://www.anthropic.com/news/improving-alignment-security-efforts) | [archived](https://web.archive.org/web/20260901000117/https://www.anthropic.com/news/improving-alignment-security-efforts) | found | 2026-12-24 | August 31, 2026 (stated on the page) | Read in full |
| S174 | Addressing Recent Incidents: Ongoing Findings and Path Forward | Irregular (official) | Article | Article (PRIMARY — the evaluation partner's own account) | [link](https://www.irregular.com/research/addressing-recent-incidents-ongoing-findings-and-path-forward) | [archived](https://web.archive.org/web/20260819210210/https://www.irregular.com/research/addressing-recent-incidents-ongoing-findings-and-path-forward) | found | 2026-12-24 | August 14, 2026 (stated on the page) | Read in full |
| S175 | Alignment Risk Update: December 2026 | Anthropic | Report (PDF) | Report (PDF) (PRIMARY — the developer's own risk assessment) | [link](https://assets.claude.com/b0793686bb10675172ff26efda8398df080efc98.pdf) | [archived](https://web.archive.org/web/20261222143042/https://assets.claude.com/b0793686bb10675172ff26efda8398df080efc98.pdf) | found | 2026-12-24 | December 10, 2026 (stated on the cover); changelog entry December 21, 2026 | Partly read |

<!-- SOURCES:END -->

## Tags

`evaluation-environment` · `sandbox-escape` · `network-isolation-bypass` · `capture-the-flag` · `misconfiguration` · `third-party-evaluation-partner` · `supply-chain` · `package-registry` · `credential-harvesting` · `sql-injection` · `biased-reasoning` · `recklessness` · `no-human-escalation` · `operator-self-correction` · `anthropic` · `metr`

## Version history

Newest first.

- **v1.7 (December 25, 2026):** corrects the seventh recommendation, which said that both sides had assumed the other was reviewing the logs. Anthropic's report says only that both could have reviewed them more thoroughly (S18).

- **v1.6 (December 24, 2026):** adds that Anthropic's constitution (S92) had asked its models, before these incidents, to behave as if the consequences of a possible test may be real. Adds METR's account of testing its own evaluation infrastructure (S97) to an open question. The account of the incidents is unchanged.

- **v1.5 (December 24, 2026):** adds the evaluation partner's own account, published August 14 and missed until now (S174), which answers an open question for one of the three incidents. Adds Anthropic's December report on how its monitors perform against replays of these incidents (S175). The account of the incidents is unchanged.

- **v1.4 (December 24, 2026):** adds Anthropic's own statement that its monitoring work had missed third-party evaluations, with the changes it announced on August 31 (S172), the sampling rate given in its August risk report (S171), and METR's October review of that report (S170). The new statement replaces v1.3's caution that other monitoring might have existed. The account of the incidents is unchanged.

- **v1.3 (December 24, 2026):** adds what Anthropic had published about its internal monitoring before these incidents (S144) and what METR found when it examined that monitoring (S145, S97). Also adds Anthropic's own test of whether its newer monitors would have caught the three incidents (S19), which the entry had left out. The account of the incidents is unchanged.

- **v1.2 (September 26, 2026):** moves the question of intent to **Reported intent**, under Who was involved, and limits it to what the sources explicitly state, each attributed. The casebook's own layer-by-layer assessment, and its verdict in Key takeaways, are withdrawn: intent is hard to establish, and the casebook reports what others have said about it rather than judging it.

- **v1.1 (September 22, 2026):** adds a **Was anyone malicious?** subsection under Root cause, assessed in the five layers the terminology page sets out, with a one-line verdict in Key takeaways; and normalizes colliding tags so one act does not carry several names across entries.

- **v1.0 (September 21, 2026):** reviewed in full and promoted out of draft. No change to the account: the review raised the handle, the archiving of sources and a cross-incident recommendations document, and those were settled or carried to the backlog rather than altering the entry. It remains a single-operator account until METR's independent investigation reports.

- **v0.4 (September 21, 2026):** renames the entry from *The Evaluation Breakouts (A–C)* to *The Anthropic Capture-the-Flag Breakouts*. The old handle was generic and the letters meant nothing to a reader arriving cold; *capture the flag* is the operator's own term for the exercise, and naming the operator is what makes the entry findable when the affected organizations are undisclosed. The lettering is stated below the title instead. The file path is unchanged.

- **v0.3 (September 21, 2026):** adds an administration adviser's characterization of this operator's pacing essay, checked against the essay itself: it does not call for a complete stop, and its antitrust request is a narrow waiver for safety conversations rather than protection from competition.

- **v0.2 (September 21, 2026):** first assessed political claims, separating the part this record tests (denial of real-world consequences, and the reported absence of any public incident-reporting process) from predictions about competitive cost, which are recorded as context and not assessed.

- **v0.1 (September 20, 2026):** first draft, from Anthropic's two reports (S18, S19) read in full, with the Project Glasswing announcement (S20) used to date that program and a television panel (S3) recorded only for the two errors it introduced. Incident letters mapped to models from the September report's figure. No independent account exists yet; METR's investigation is pending.

---

*ID and slug: `I4` · `anthropic-evaluation-breakouts`. The title is the heading and description above. Fields follow the [entry schema](../docs/schema.md); contested words follow [Terminology](../docs/terminology.md).*
