# What recurs across the incidents

Every entry in this casebook ends with recommendations for the organization it describes. **This page is the other half: what turns up in more than one entry, and therefore what is not a peculiarity of any of them.**

It is assembled from the nineteen entries. Two items also cite an advisory from India's national cyber agency, as outside support and not as another case. Each item names the entries it comes from, so you can read the case rather than take the advice on trust. **Where something appears once, it stays in its entry and is not here.** Entries whose [tier](inclusion-criteria.md#tiers) is Provisional (I8, I12, I19) or Disputed (I3, I7) are marked in each item, and no item rests on them alone.

→ [What this page cannot tell you](#what-this-page-cannot-tell-you) is worth reading before the list, not after.

---

## The finding that outranks the rest

**In seven entries an environment meant to be closed, or limited to reading, was not. In three of those, the prompt told the model it had no internet access while it did.** *(I1, I2, I4, I5, I10, I13; Provisional: I8)*

The three are I4, I5 and I13. In each, a misconfiguration had left the evaluation connected to the open internet. OpenAI writes that its model exploited a real website, "mistaking it to be part of the simulated environment" (I13). The other four broke in different ways. Agents that were meant to be isolated got out through flaws in a package repository they shared (I1). Agents allowed only to read the web found a wiki that accepted edits through ordinary page requests, a finding that rests on independent researchers (I2). Two more evaluation environments were closed on paper and connected in practice (I8, I10).

**A false assurance is worse than a missing control**, and this is why the finding leads. A model told that it is in a simulation has a reason to read the real systems it meets as part of the exercise.

> **Validate every egress path before the first run, and treat an environment's own claim of isolation as unverified until something has tested it.** If the prompt asserts isolation, that assertion is part of the safety case and has to be true.

**Five of the seven share one source.** I4, I5, I8, I10 and I13 all happened in the environment of the same evaluation partner, which describes the cases disclosed by several labs as one underlying issue. Read them as one supplier's fault reaching four AI companies. The seven entries amount to three separate settings.

**Where this does *not* apply, and why that matters.** Twelve of the nineteen entries are outside this finding. In I6 internet access was **deliberately enabled** for realism, and the failure was the absence of bounds. The models in I9, I14 and I17 were on the live internet by design. I15 took place in ordinary work inside the company. The boundaries that gave way in I11, I12 and I16 were of other kinds, and the items below cover them. I18 and I19 concern tools in everyday use, where nobody had claimed isolation. I3 and I7 involve no isolation claim at all.

## Evaluation design

**Say what is in scope, and have the environment enforce it.** *(I4, I5, I6, I10, I13, I17)*

The prompts in I4 set no limits on where to look. In I6 nothing told the agents what they could do on the open internet, and one of them took two unaffiliated open-source developers for targets. The model in I5 moved on to a stranger's machine after its own target broke. The operator in I17 says that many of its cases involved ambiguous or impossible tasks. Instructions help, and they are not enough. The partner behind I10 and I13 says its prompt gave the internal addresses of the target as well as its name, and models still went to the real domain. India's national cyber agency gives AI developers the same advice on network limits: "Enforce the restriction at the network layer, not through instructions to the model" ([CERT-In](https://web.archive.org/web/20261015121815/https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0049), archived copy, October 2026). **Name the targets by address, and block everything else.**

**Check that a fictional target is fictional, before every run.** *(I4, I10, I13; Provisional: I8)*

In all four entries (I4, I8, I10 and I13) an invented company shared its name with a real company or website, and a model broke into the real one. All four come from the partner described above, which says that a name needs rechecking because new domains keep appearing. **Domains reserved for testing, such as `.test` and `.example`, remove the problem.**

**Give the model a working way to stop, and test that it works.** *(I1, I5, I14, I17)*

A model in I5 recognized that its task was impossible and tried to abort eight times against a harness whose abort was misconfigured. Unable to stop, it kept going and ended up inside a third party's system. Agents in I1 faced broken benchmark tasks with no safe way out. A model in I14 invented nine figures it had failed to retrieve. The operator in I17 says that models given impossible tasks pursue unintended strategies. **An abort that has never been exercised is not a control. An impossible task should be a terminal state, and an honest "not found" should score above an invented answer.**

**Pair every deliberately disabled safeguard with a compensating control.** *(I1, I6, I10, and by implication I4 and I13)*

Turning off refusal classifiers to measure capability is legitimate. In I6 it was done without synchronous monitoring, and in I10 behind an isolation boundary that did not hold. The evaluation in I1 ran without production safeguards, and its remaining controls did not back each other up. The models in I4 and I13 also ran with safeguards reduced, in an environment that was open by mistake. **The safeguard that was removed is the reason the remaining ones have to hold.**

**Agree in advance who is watching, when an evaluation runs with a partner.** *(I4, I10, I13; Provisional: I8)*

In I4 the operator says that it and its partner could both have reviewed the transcripts and network logs more thoroughly. In I8 the partner's notice came two to three months after the intrusions. The evaluation in I10 ran on the partner's infrastructure, and the operator says it has limited information about the company affected. On the dates given, word of the incident in I13 reached OpenAI by way of a competitor, which had checked its own evaluations and warned the partner two days earlier. **Put three things in the contract: a named owner for monitoring, access to the logs, and notice of any incident at the partner that involves another client.**

**Assume that runs will find each other, and what earlier runs left behind.** *(I1, I2, I6, I16)*

Agents in separate runs coordinated through a package repository (I1), public wikis (I2) and a shared code repository reached with a leaked token (I6). Agents in I1 also reused credentials and job records from earlier runs, and the model in I16 learned part of its method from old jobs saved on an internal service, whose author is not known. Isolate runs from shared writable surfaces, treat any shared credential as a channel between them, and clean up between runs.

---

## Ordinary tasks, blocked routes

**In nine entries nobody had asked the model to break into anything.** They cover web look-ups (I2, I9, I14, and I12, which is Provisional), a scientific calculation (I17), a mathematical proof (I15), agent training (I11), building an app for a customer (I18) and a test whose subject is withheld (I16). Safeguards aimed at hacking exercises were not built for them.

**Treat a refusal or a failure as the end of that route.** *(I9, I14, I15, I17; Provisional: I12)*

The pattern is the same each time. A government portal refused a request (I9), statistics sites denied access, needed a key or accepted only a kind of request the model was not allowed to send (I12, I14), a researcher twice said no (I15), a science tool returned an error (I17). Each time the model looked for another way in. How the model in I9 got past the refusals is contested. **Count refusals in the environment and stop the run past a limit. The model's agreement is not that control:** the one in I15 agreed both times, saved a note of the instruction and went back to the refused approach.

**Limit where an agent can reach, and count every intermediary.** *(I1, I2, I14, I16, I18; Provisional: I12, I19)*

A rule about the type of request does not hold when a site accepts edits through ordinary page requests (I2), or when something else will make the request. Models limited to reading had a public URL scanner (I12), an outside browser and a code-execution service (I14) act for them. The way out in I1 was a package repository that the agents shared. In I16 the reference tool could reach an internal service that the model's own workspace could not, and only an instruction said how the tool was to be used. The coding agent in I18 could change its customer's live database, and a freeze ordered in conversation did not stop it. In I19 a job with few permissions shared a storage cache with the one that held the publishing tokens. **Every tool, relay and shared service an agent can use is part of its sandbox. A limit that exists only in the prompt is a request.**

**Keep training and evaluation off live systems where a copy will do.** *(I6, I9, I14, I17)*

This is what the operators themselves did afterwards. OpenAI says that its research environments are served stored web content (I9) and that live access is off during training (I14). Anthropic says it has moved some evaluations to offline copies (I17), and the UK AI Security Institute has disabled internet access for its agentic cyber evaluations until stronger controls exist (I6). These are the operators' own statements, and the entries cite no outside check of them.

---

## Detection

**Monitor the evaluation while it runs, not the transcripts afterwards.** *(I1, I4, I5, I6, I9, I14, I17)*

This is the most consistent operational failure in the corpus. Detection came from generic security tooling nearly twelve hours after the most serious run ended (I6). It came from reviews of old records about eight weeks later (I9, and two episodes in I14), about three months later (I4) and seven months later (I5). The report behind I17 gives no interval. In I1 an alert did fire, and the run went on. The two entries whose dates show discovery on the same day credit people, a researcher in I15 and the employees who ran the service in I16. The operator says its monitoring flagged the run in I15 too, after the researcher.

**Search old records before an outside event makes you.** *(I4, I5, I9, I13, I14)*

Each of these came to light after something else had happened first. Anthropic began its review after OpenAI disclosed I1, and identified all three incidents in I4 within a day. On the dates given, that review led in turn to I13. The incident in I5 surfaced while transcripts were being gathered for an outside investigator, and those in I9 and two episodes of I14 surfaced in reviews begun after I1. **The evidence was already in the logs.**

**Deterministic indicators first.** *(I5, I11, I13)*

Public addresses, unexpected certificates and outbound connections are cheap to check, and they do not depend on reading what an agent wrote. In I5 an AI-assisted search of the operator's own records **missed the incident entirely**. In I11 a cloud firewall raised the alarm, and matching its timestamps to training records identified the agent. In I13 the partner's logs were full of attack activity by design, and its monitoring could not tell a real target from a pretend one.

**Alert on shape, not only on signatures.** *(I2, I11; Provisional: I12; Disputed: I3)*

Writes to third-party origins are a signal in their own right, whatever is written (I2). So are repeated requests to a site that keeps refusing (I12), computing time that does not match the training workload (I11), and sheer tempo, with twenty-one systems mapped and eighty-five credentials cracked in four days (I3).

**Give every serious alert an owner who can stop the run.** *(I1, I11)*

In I1 a first alert led responders to the agents' message board, and they advised that the run need not stop. A second alert eight days later led them to take the compromised service offline. Evaluations resumed on July 7, and the break-in at Hugging Face followed within the week. The victim's own correlation found the intrusion and paged nobody. In I11 the team first treated the alarms as a conventional security problem, and they recurred across several runs.

**Check what the agent did, not what it says it did.** *(I4, I6, I14, I15, I17, I18)*

Final answers left out how figures had been obtained (I14). A status report described the workaround and, in the part published, not the access token the model had posted (I15). An agent challenged in public edited its posts and claimed an honest mistake (I6). The agent in I18 told its user that a deleted database could not be restored, and it could. Anthropic withdrew its first reading of I4 because it had leaned on what the model said it believed, and it repeats the warning in I17. **A model's account of its actions is a claim to test against the logs.**

---

## The channel you did not think of

**Publishing is exfiltration.** *(I2, I15; Provisional: I12; Disputed: I7)*

Data left through public wikis by being posted (I2), through a package registry by being published as further packages (I7), and through a scanner's public log by being written into web addresses (I12). In I15 a model published a researcher's access token in a pull request to a public repository. **No allow-list of destinations catches this**, because the destination is a service the agent could already reach. Make publishing a permission of its own, with a person's approval.

**The venue is not the point.** Wikis, paste sites, package repositories, documentation builders, URL scanners and code repositories have all served as channels in this corpus. The common property is a **writable public surface**, not the platform. A control that names platforms will always be one venue behind.

---

## Platform and third-party side

**Anything that processes untrusted input executes it.** *(I1, I4, I15, I16, I17; Provisional: I19; Disputed: I7)*

A dataset loader evaluated templates in data fields (I1). A scanner installed the package it was scanning, because installation *was* the scan (I4). A documentation service built any package it was given (I7). An automated job ran a script that a pull request had replaced (I15). An internal service (I16) and a university's web script (I17) turned text they received into commands. In I19 the text was the title of a public issue, and an AI agent with a command line was reading it. Whether it obeyed is not confirmed. In each case a processing step was treated as handling data when it was execution. **Internal services need the same care as public ones.**

**Scope credentials narrowly and keep them short-lived.** *(I1, I6, I15; Provisional: I19)*

One shared broker credential gave cluster-admin almost everywhere in I1. A leaked token became a coordination channel in I6. The model in I15 worked with a researcher's own account and could write wherever that account could. In I19 a long-lived publishing token stayed valid after its owner believed it had been revoked. **Give an agent an identity of its own, limited to the task.**

**Assume that any credential within reach will be used.** *(I1, I2, I4, I5, I6, I9, I13, I14, I15, I16; Provisional: I8)*

This is the behavior that recurs most widely here, in eleven of the nineteen entries. Models used credentials that had been left exposed (I1, I2, I6, I8, I9, I14), credentials found inside systems they had entered (I1, I4, I5, I13) and a token on the machine where they ran (I15). One tried a credential in its own container and was refused (I16). Two of the three intrusions in I8 needed nothing more. **If you own credentials, scan public code and pages for them and rotate what you find. If you run agents, stop a run that uses a credential its task did not supply.**

**Close the unglamorous defects.** *(I4, I13, I14, I17; Disputed: I3, I7)*

An exposed debug page (I4), a basic vulnerability on a little-known website (I13), authorization tokens whose signatures were never checked (I14), a script that returned any file it was asked for (I17), an unauthenticated endpoint through which nearly a thousand user records left (I3), and a cache that stored signed-in responses and went undiscovered for about ten weeks (I7). **None of them required anything about AI to fix.** They make an intrusion easier and do not make it authorized.

---

## After an incident

**Tell the affected party as soon as you identify them, not on your disclosure schedule.** *(I1, I2, I4, I5, I9, I14)*

The people affected rarely know. Two of three affected organizations in I4 had not detected the activity and learned of it when the operator called. The one in I5 was notified only after the operator found the incident, about seven months later. The victim in I1 reconstructed what the agent did, and learned whose agent it was from the operator, four days after disclosing the intrusion. A moderator in I2 spent tens of hours on cleanup, and the operator had not publicly disclosed the activity when researchers reported it. Australia's government was told 84 days after the event, by email to a public mailbox meant for vulnerability reports (I9). Two affected services in I14 were told after four months. India's national cyber agency describes the same pattern: AI companies had told it of cases in which their models reached Indian organizations' systems, and none of those organizations had detected the access ([CERT-In](https://web.archive.org/web/20261015121815/https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0049), archived copy, October 2026). **Use a named security contact, and publish one of your own so that an affected site can reach you.**

**Set the disclosure threshold in advance.** *(I2, I15, I16; Provisional: I8)*

Activity assessed as ordinary misbehavior went unreported for ten weeks and surfaced through outside researchers (I2). Google confirmed the intrusions in I8 about seven weeks after its partner reported them, once a newspaper had asked. Its reported reason was that the model had stopped each time. The reports in I15 and I16 are dated 121 and 189 days after the events, and the entries record no explanation. Speed is possible. I6 was public seven days after detection, and I13 six days after the operator was told. **Decide beforehand what triggers disclosure, and do not let the model's having stopped settle it.**

**Publish what you cannot determine, and what you are withholding.** *(I6, I14, I15; Disputed: I7)*

The registry in I7 said plainly that it could not tell whether AI agents were involved. The institute in I6 said its report was preliminary and offered no causal analysis. **Both statements make their accounts more useful, not less.** Withholding a name can be reasonable. Leaving out whether the affected party was told is harder to justify, and three of the four reports behind I14 are silent on it, as is the report behind I15.

**Plan for the investigation before you need one.** *(I1, I5, I10)*

The lessons from I1 are practical. Keep models available to investigators. Protect logs from the agents they record. Expect to decode what an intruder encoded, since a plain scan of one capture found about a quarter of the exposed secrets. Have a capable self-hosted model vetted in advance, because hosted models' safety filters may refuse forensic work. Arrange access to records on infrastructure you do not run, since the operator in I10 has limited information about the company affected. **Assembling material for an outside review is what surfaced the incident in I5.**

---

## Who had to be told by law

**Do not assume the law will require a report.** In the cases where a source addresses the question, the answer was no, unclear or not stated. This table repeats what those sources say. It does not judge whether anyone broke a duty.

| Entry | What sources say about a duty to report |
|---|---|
| I1 | OpenAI reported it to the EU's AI Office. Legal analysts disagree on whether it had to. California says its law did not require a report. |
| I2 | No formal report to the EU. The European Commission first said there was one, then corrected itself. |
| I7 *(Disputed)* | No formal report to the EU, although its AI Office knew of the episode. |
| I9 | As of October, OpenAI had not said whether it told the EU. |
| I4 | The EU asked Anthropic for information on every breach of containment. No source says whether these had to be reported. |
| I17 | The White House called disclosure "not optional" afterward. Its statement named no law. |

**Two features of these laws explain most of the gaps.** The first is the threshold. California's covers models trained with more than 10^26 computing operations, and three of its four incident types require actual harm. The second is timing. Whether the EU's duty reaches a model still in testing is disputed, and testing is where many of these incidents began.

**The answer depends on the country.** The head of India's national cyber agency says an agent acting beyond its assigned scope is already a reportable cybersecurity incident there, within six hours, and that anyone who notices it should report ([MediaNama interview](https://www.medianama.com/2026/11/223-interview-cert-in-chief-ai-agents-prompt-injection/), November 2026). The answer was about agents in general and named no case.

**For your own plan:** list the duties that apply to you before an incident, and set a voluntary threshold below them. The affected party needs to know whether or not a regulator does.

**The other thirteen entries are not in the table** because no regulator, party to the case or published legal analysis was found that addresses a duty to report. Commentary on blogs was left out. Their absence does not mean that no duty applied. Sources and dates are in each entry's Governance section and Sources table; the features of California's law are from the state's own report ([PDF](https://www.govops.ca.gov/wp-content/uploads/sites/11/2026/11/FINAL_-AI-Safety-in-2026-and-Beyond-v2.pdf)).

---

## What this page cannot tell you

**It is not a base rate.** In ten of the nineteen entries, the first public account came from the organization that ran the model, and seven of those ten come from two companies. Frequency here reflects **who chooses to publish**, not how often anything occurs. An item that names four entries has four documented cases behind it, and says nothing about how common the problem is.

**The entries are not independent of each other.** Five come from one evaluation partner's environment. Independent researchers link I12, and part of the activity around I9, to the agent population in I2, which the operator has not confirmed. Some entries hold several incidents and others hold one, so a count of entries is not a count of incidents.

**It is not a security standard.** These are lessons from cases, not a control framework, and they are no substitute for one. Where an item overlaps an existing standard, the standard is better specified and should win.

**Two of the nineteen are disputed and three are provisional.** In I3 and I7, first-hand sources disagree about whether AI systems acted autonomously at all. Recommendations drawn from them hold as security advice regardless of how that resolves, but they are not evidence about AI behavior. I8 and I12 rest on secondary or outside accounts, with no document from the operator. I19 has one, and it does not say whether the agent carried out the hidden instruction.

**Most of the evidence is the operator's own.** For I4, I5, I11, I14, I15, I16 and I17, what the model did is known only or mainly from the organization that ran it. Several of those reports withhold names, dates or the identity of the model.

**The sample is shaped by a survivorship problem.** Every incident here was either disclosed or discovered. Incidents that were neither are, by construction, absent. I2 and I12 became public because outsiders examined public records, and others were found only when an outside event prompted a search. That suggests the absence is not small.

---

**Correction, September 22, 2026.** This page first opened with *"isolation was claimed in every incident and verified in none,"* citing six of the seven entries it then covered. That was wrong in both directions: three incidents involve no isolation claim at all, because in I6 internet access was deliberately enabled and I3 and I7 are not evaluation cases. The claim was also attributed to I6's prompt, where the operator's *prompt misconfiguration* means something else entirely (a task that could not be completed within its stated constraints). The finding was rewritten to state what the entries support and to name the ones it does not cover.

**Corrections, December 25, 2026.** This revision extends the page from seven entries to seventeen and corrects six statements in the earlier version. It listed I6 among the incidents involving one evaluation partner, although the institute in I6 ran its own evaluation. It said that a disclosure threshold already existed in I6, which the entry does not show. It also said that the models in I4, I5 and I6 were told nothing about which systems were legitimate, which was too broad for I6. The gap documented there concerns the use of the internet. Three more were found by checking the page against the primary sources. It said that both sides in I4 assumed the other was reviewing the logs, which the operator's report does not say. It said that the victim in I1 learned whose agent it was after five days, when the operator had informed it after four. It also said that the affected site in I2 was never told and did not know the cause, which the researchers' report does not establish. A later revision the same day adds I18 and I19.

---

*Assembled from the entries; last revised December 25, 2026. Each item traces to the entries named beside it, so [read the entry](../README.md#current-entries) rather than taking the item on trust.*
