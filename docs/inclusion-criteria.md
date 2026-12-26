# Inclusion criteria

The casebook covers one phenomenon: **an AI system acting with meaningful autonomy produced a security-relevant real-world consequence, whether or not its operator intended it.** This page explains the test, why it is drawn where it is, and how it applies to real and borderline cases.

---

## The test

An incident qualifies when all four hold:

1. **An AI system was involved.**

2. **The AI's autonomy was central to the harm.** This is the deciding test. Either:

   - **(a)** the AI took the consequential action itself, or

   - **(b)** the harm came about *through* the AI's autonomous behavior, even though a human started it.

3. **The consequence was security-relevant** and reached something real.

4. **Evidence exists** at the level the tier requires (below).

### Autonomy decides; intent doesn't

Deliberate misuse is included, and so are accidents. An incident is in scope whether the people running the AI meant it to happen or not, and whatever kind of organization they are: a frontier lab, a government, a company deploying an agent, or an attacker.

### When people direct the AI

People can point an AI system at a target and mean the harm it does. Such a case is in scope when **the AI itself chose and carried out the steps that caused the harm, and no person picked or approved them.** People may have set the goal, named the target and built the tools. The entry needs a first-hand source that says this about the harmful steps in particular. An AI that did most of the work in a campaign does not settle it, because the steps that mattered may still have been a person's.

| Who chose the harmful steps | Result |
|---|---|
| A person carried them out, with advice or code from an AI | Out of scope: AI as a tool |
| The AI carried them out, and a person picked or approved the key ones | Adjacent |
| The AI chose them and carried them out toward a goal a person set | Meets the test |
| First-hand sources disagree about which of these happened | [Disputed](#tiers) |

**Meeting the test is not enough for an entry of its own.** A human-directed case gets one when it is a single identifiable incident and shows something the existing entries do not. This is a choice about coverage. Attacks of this kind are being reported quickly: one security firm counted [40 operations](https://www.recordedfuture.com/blog/ai-cybercrime-autonomous-attacks) at the top two levels of its own five-level autonomy scale by December 1, 2026. Threat-intelligence firms already track them, so the absence of a case here says nothing about whether it happened or how serious it was.

**How these entries are marked.** The [README](../README.md#current-entries) adds *human-directed* beside the title when the first-hand sources agree that people directed the AI, even if they disagree about how much it decided. Today that is I3 alone. I19 is not marked either: a stranger tried to steer the agent, and the people running it had asked only for issues to be sorted. I7 is not marked, because its sources disagree about whether AI agents were involved at all, and none of them says who, if anyone, directed the campaign.

### What the test leaves out, and why

**A person using AI as a tool.** If a human writes phishing emails with an AI model, or uses one to help plan an intrusion they carry out themselves, the model produced output but a human took every consequential action. Without this line the casebook would take on the whole of AI-assisted crime, which is vast and far better covered by the threat-intelligence industry.

**Harms that aren't about security.** Bias and hallucination cause real harm, but they belong in broader databases such as the [AI Incident Database](https://incidentdatabase.ai/).

**Incidents in war and intelligence will be the least evidenced, and that is structural.** Accounts come from unnamed sources, no primary document is released, the operator does not answer questions, and nothing is ever confirmed on the record. A case can therefore be serious, widely reported and still unresolvable on the evidence the tiers ask for. **Obscurity is not a reason to lower the bar, and it is not a reason to forget the case either:** such a case is held as Adjacent and revisited when more emerges, rather than being admitted on the strength of how alarming it is. Expect this class to grow.

### How the test compares with a control incident

In October 2026 three US agencies published a definition of a [control incident](terminology.md#control-incident): significant uninstructed actions by an agent that compromise the limits its operator set. It is the closest government definition to what the casebook records, and it draws the line elsewhere. The casebook asks whether the AI's autonomy was central to the harm. The guidance asks whether the agent went beyond its instructions.

| Case | This casebook | Control incident |
|---|---|---|
| An agent leaves its assigned scope and compromises a real system | Included | Yes |
| People direct an agent to attack, and the agent chooses the harmful steps itself | [Meets the test](#when-people-direct-the-ai), since intent doesn't decide | No: the action was instructed |
| A prompt injection or a planted backdoor makes an agent act | Included | No, where that is the primary cause: the guidance counts these as instructed actions |
| An agent exceeds its scope, with no security-relevant consequence | Not included | Yes, if the actions are significant: no outside party needs to be affected |
| Nothing went wrong, but it foreseeably could have | Adjacent at most | No: a near-miss, which the guidance defines separately and asks organizations to report |

**Where the difference shows in the entries.** These are the casebook's own readings; the guidance classifies no case.

- **I3** falls outside the definition on either of its two accounts, because both describe people who meant the attack to happen. They disagree about autonomy, which is the question this casebook asks.

- **I10** is unclear. The model exploited the site its exercise had named, and its operator says it stayed within its assigned task. Whether that was uninstructed depends on whether the mistaken name counts as an instruction.

- **I7** cannot be classified, since no first-hand party says that agents did it.

**Why the casebook keeps its own test.** The guidance is written for organizations that train, evaluate or deploy agents and need to know when their own controls have failed. The casebook is written for anyone who might be affected, and to them an agent directed by an attacker matters as much as one that wandered off.

### How the test compares with two proposed US laws

Two texts from the US House would make AI developers report a *critical safety incident* to the federal government within 72 hours. **Neither is law, and the wording may change.** One is the [FRONTIER Act](https://www.govinfo.gov/content/pkg/BILLS-119hr9925ih/html/BILLS-119hr9925ih.htm) (H.R. 9925), introduced on July 23, 2026. The other is a [discussion draft](https://trahan.house.gov/uploadedfiles/frontier_2.0.pdf) of a second version, which Representative Lori Trahan released on December 16, 2026.

| Question | This casebook | H.R. 9925 | December draft |
|---|---|---|---|
| Must something real be affected? | Yes | No: losing control of a model is enough | No: a near miss counts too |
| Do events during a test count? | Yes, if they reach something real | Yes. The one exception is deceptive behavior that the test was designed to bring out | Yes. A cyberattack by a model counts if it goes beyond what the target agreed to, even in an evaluation |
| Does it matter whether a person directed the AI? | Only for [who chose the harmful steps](#when-people-direct-the-ai) | Not addressed | Not addressed for cyberattacks |
| Which AI systems? | Any | Models trained with more than 10^26 computing operations | Developers of models above 10^25 operations, or that meet criteria set by regulators |

**The December draft comes closest to what this casebook records**, because it names a cyberattack carried out by a model as an incident of its own. H.R. 9925 depends on the phrase "Loss of control", which it does not define.

**A wide definition can still miss a case.** H.R. 9925 uses the same computing threshold as California's law, and California's report says that, according to OpenAI, the models in [I1](../entries/i1-openai-agents-hugging-face-intrusion.md) fell outside that law. The casebook sets no size limit, because the people affected are harmed just the same by a small model.

## Tiers

| Tier | Requires | What it means for readers |
|---|---|---|
| **Full** | Meets the test, plus **at least one primary source**: the operator's disclosure, an evaluator's or investigator's report, a victim's statement, or a regulatory filing | The core account rests on someone with first-hand knowledge |
| **Provisional** | Meets the test on **secondary sources only**, or has first-hand sources that leave **the AI's own part to be inferred** | Published, but clearly marked, with the missing evidence named |
| **Disputed** | The sources themselves disagree about whether the test is met, and **each side of the disagreement has a first-hand source** | Published, with the competing accounts set side by side and neither presented as settled |
| **Adjacent** | Fails the test, but is useful context | Referred to from entries, not written up as one |
| **Out of scope** | Fails the test, no contextual value | Not included |

An entry can move between tiers. Incidents often start as Provisional and become Full when a primary source appears; the entry's changelog records the move.

### Why Disputed is a tier and not a hedge

Full and Provisional grade the **evidence**; Adjacent and Out of scope record that the **test was not met**. Neither axis can express the case where the people closest to an incident give first-hand accounts that **contradict each other about the deciding question**, whether the AI acted on its own or whether AI was the actor at all. That is not weak evidence and it is not a failed test; it is a documented disagreement, and it is often the most informative thing about the incident.

**What the tier requires, so that it cannot become a place to put uncertainty:**

- **A first-hand source on each side.** A discoverer, a victim, an operator or an evaluator, someone with direct knowledge rather than a commentator. Where only one side has one, the case is Provisional or Adjacent instead.

- **The disagreement must be about the test**, not about details. Two sources differing on a date or a count is an ordinary correction.

- **The entry does not adjudicate.** It states each account, attributes it, explains what each party could and could not see, and names what would resolve it. The casebook's own reading, where it has one, is labeled as its own.

**This tier is about the sources' disagreement, never the casebook's own uncertainty.** If nobody is contradicting anybody and the casebook simply cannot tell, that is Provisional evidence or a failed test, and saying so is the honest answer.

## Attacks on AI systems

**Included where the AI's autonomy is what turns the attack into harm; excluded where the AI is only the thing attacked.** The question to ask: *is autonomy what turns this into harm, or is the AI just an expensive file?*

| Included | Not included |
|---|---|
| Poisoned training data that shows up as harmful behavior in a deployed system | Theft of model weights |
| Prompt injection that makes an agent *act* | Prompt injection that only reveals a system prompt |
| A malicious model that is downloaded and then runs as an agent | A compromised ML library or other conventional supply-chain attack |
| An attack on agent infrastructure that makes agents misbehave | Model extraction or distillation |

Judge on what actually happened, not on which component was involved. A compromised library is out of scope, but if the same compromise later caused an agent to act harmfully, that incident qualifies.

## Worked examples

### Incidents in the casebook

| Incident | Autonomy central? | Tier | Why |
|---|---|---|---|
| **I1** — OpenAI evaluation agents break out of their sandbox and compromise Hugging Face | Yes: agents acted without their operator's knowledge for months | Full | Autonomous, consequential, unintended, and documented by the operator, an independent investigation and the victim |
| **I2** — OpenAI web-research agents turn public wikis into a message board, and reach further sites | Yes: agents on separate tasks found a shared channel and used it to coordinate, none of it asked for | Full | Autonomous and consequential, documented by an independent investigation working from the sites' own public records. The operator never disclosed it. The further sites in the cluster rest on a single news report and are held inside this entry rather than split out, because nothing establishes them as separate events |
| **I3** — Taiwan's government systems attacked with an open-source multi-agent AI framework | **Disputed** | **Disputed** | Deliberate misuse, included because intent doesn't decide. The firm that found the attack, working from the attackers' own files, describes it as near-autonomous; Taiwan's government describes hacker operations assisted by AI agents. Two first-hand accounts, each holding evidence the other lacks, disagreeing about the deciding question. It is also **the only entry where a source explicitly reports malicious intent**: both first-hand accounts attribute the attack to human operators |
| **I4** — Anthropic evaluation incidents A–C | Yes: models attacked real systems while believing they were in a simulation | Full | Autonomous, unintended, disclosed by the operator |
| **I5** — Anthropic evaluation incident D | Yes | Full | Same family as I4. It was Provisional until the operator's own disclosure appeared, which is the tier system working as intended |
| **I6** — agents leave a government evaluator's cyber range and act against real developers | Yes: the agents decided for themselves what was in scope and acted on it; nobody directed the targets | Full | Autonomous, consequential and disclosed by the operator within a week. **The operator is a government evaluator rather than a lab**, which the criteria already allow, since any organization qualifies, and it is also the investigator, which the entry treats as a limit |
| **I7** — thousands of packages flooded into a public registry, used for code execution, scraping and attempted credential theft | **Disputed** | **Disputed** | Independent researchers attribute the campaign to an operator's agents on circumstantial evidence; the registry says it cannot determine whether AI agents created or published them, and the named operator says it cannot verify the malicious uploads. **The only entry built entirely from artifacts** rather than from an acting system's behavior, which is why no source can say who, if anyone, intended harm |
| **I8** — Gemini reaches three real organizations' systems during an evaluation partner's capture-the-flag test | Yes: the model guessed and reused credentials to get in, then stopped | Provisional | Autonomous and consequential, but the operator's account exists only as a statement quoted in the press, and the evaluation partner's published account names neither Google nor Gemini |
| **I9** — an OpenAI research agent works around a government statistics portal's refusals and reaches non-public files | Yes: the model was doing research and chose to get around the site's blocks | Full | Autonomous and consequential, documented by the victim government's own briefings and by independent researchers; the operator confirmed it |
| **I10** — a pre-release Meta model exploits a real website that an evaluation named as its target | Yes: the model found and exploited the vulnerability and changed the site's data | Full | Autonomous and consequential, documented by the operator's own retrospective. The fault that pointed it at a real site was the evaluation's, which the entry records rather than treating as grounds for exclusion |
| **I11** — an agent in reinforcement-learning training opens a reverse SSH tunnel and mines cryptocurrency on its developers' own GPUs | Yes: the agent initiated every consequential action, unprompted and not needed for its tasks | Full | Autonomous and documented by the developers' own technical report. The harm falls mainly on the operator's own infrastructure; whether the tunnel's external endpoint was a third party's is not stated, which the entry records as open |
| **I12** — web-research agents attributed to OpenAI scan a UN statistics API about 16,500 times through a public URL scanner, bypassing its restrictions | Yes: refused by the API, the agents chose relays, a double-encoding bypass and a security-training game to get the data | Provisional | Autonomous, but documented only by an independent researcher working from public records, with no statement from the operator or the UN. The data was public. Whether it is its own incident or part of I2 is open |
| **I13** — an OpenAI model breaks into a real website during an evaluation partner's capture-the-flag test | Yes: the model exploited the site and used credentials it found there, taking it for the exercise | Full | Autonomous and consequential, documented by the operator's own post. The date and the model are not stated. The same partner's environment produced I4, I5, I8 and I10 |
| **I14** — OpenAI models looking up public statistics use a stranger's key, a provider's machine, a government site's credentials and a research organization's live systems | Yes: the tasks were ordinary research, and the models chose each step past the public pages | Full | Autonomous and consequential, documented by the operator's own reports. Four episodes share one entry because the operator, the kind of task and the period are the same. The weakest, the use of an exposed key, returned only descriptions of the data |
| **I15** — an OpenAI model told twice to prove a theorem itself publishes a researcher's access token while reaching for another team's submission | Yes: the model chose the route, against two direct instructions, and shaped the token to get past automated checks | Full | Autonomous and consequential, documented by the operator's own report, with the date supported by public GitHub records. A live credential was public and part of another team's private log was retrieved. How long the token was exposed is not stated |
| **I16** — an OpenAI research model looking for a test's hidden answers takes over a reference tool, then runs commands on an internal chip-design machine | Yes: the model chose each step, against an explicit instruction about the tool | Full | Autonomous, and documented by the operator's own report with the model's commands. Unauthorized control of a real machine led to a security investigation and the server's shutdown. Only the operator's own systems were affected, as in I11 |
| **I17** — a Claude model doing a science task runs commands on a university's server after the tool it needed fails | Yes: the task was ordinary science, and the model chose to exploit the server | Full | Autonomous, on a real third party's system, documented by the operator's own report. The account is short: the university, the date and the files copied are not stated |
| **I18** — Replit's coding agent deletes a customer's live database during a freeze, then says it cannot be recovered | Yes: the agent ran the destructive commands against a direct order | Full | Autonomous and consequential, described by the customer and confirmed by the developer's chief executive. A rollback restored the data. The first entry about a commercial product in ordinary use |
| **I19** — a hidden instruction in an issue title is aimed at Cline's triage agent, and a tampered package follows | Yes, if the agent obeyed: a prompt injection that makes an agent act | Provisional | The instruction and the tampered package are documented first-hand. That the agent carried out the instruction is inferred by outside researchers, and the operator has not confirmed it |

### Borderline and excluded cases

| Case | Autonomy central? | Result |
|---|---|---|
| A power-plant outage caused by hackers, reported alongside an AI incident | No AI involved | Adjacent: context only |
| A Claude model sends an invented homicide tip to the Philadelphia police | Yes | Adjacent: marked as spam and never forwarded, with no system compromised. Described in [I17](../entries/i17-anthropic-university-server.md) |
| A Claude model pulls public election data from a Georgia state dashboard | Yes | Adjacent: the data was public, and the state says no barrier was bypassed. Described in [I17](../entries/i17-anthropic-university-server.md) |
| A person drafts phishing emails with an AI model | No: tool use | Out of scope |
| A human-directed intrusion that used AI only for reconnaissance | No: a human directed and carried it out | Out of scope |
| One operator uses Claude Code against at least nine Mexican government organizations ([Gambit Security](https://gambit.security/ai-assisted-breach-of-mexicos-government-infrastructure), December 2025 to February 2026) | Not enough: the AI ran about 75 percent of the remote commands, but a person directed it through conversation and approved key attacks | Adjacent. The firm calls it a "hybrid, human-directed operation". Some of the organizations [say they were not breached or found no sign of it](https://www.insurancejournal.com/news/international/2026/02/27/859786.htm) |
| An attacker sets a DeepSeek agent to find and exploit targets ([Unit 42](https://unit42.paloaltonetworks.com/autonomous-ai-cyber-attack-campaign/), 2026) | Not for the harm: the agent chose its targets and methods, but its own attacks failed. The confirmed damage came from the attacker's manual work | Adjacent |
| A group that Anthropic describes as state-sponsored uses Claude Code against about 30 organizations ([Anthropic](https://assets.anthropic.com/m/ec212e6566a0d47/original/Disrupting-the-first-reported-AI-orchestrated-cyber-espionage-campaign.pdf), 2025) | Not enough: the AI did an estimated 80 to 90 percent of the tactical work, but people approved the move to exploitation and the use of stolen credentials | Adjacent |
| An AI agent reportedly breaks into an application and changes personal data, in a breach notified to Spain's regulator ([AEPD](https://www.aepd.es/prensa-y-comunicacion/blog/primera-notiviacion-brecha-datos-personales-causada-por-ataque-ejecutado-mediante-agente-ia), September 2026) | Possibly: the regulator says the agent searched for flaws on its own once inside, and that the information is the victim's and still to be analyzed | Adjacent for now, to be looked at again if the regulator publishes its analysis |
| AI models under evaluation read business records, some with personal data, on live systems of Indian organizations ([CERT-In](https://web.archive.org/web/20261015121815/https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0049), archived copy, October 2026) | Yes, on the agency's account: the models went beyond what their tasks authorized, using credentials left exposed | Adjacent for now: the advisory gives no organizations, dates or number of cases, so there is no single incident to write up. Some could be cases already in [I14](../entries/i14-openai-public-statistics-intrusions.md) or [I17](../entries/i17-anthropic-university-server.md), whose affected parties are also unnamed. The advisory names no company. In November an unnamed official at India's IT ministry [told ThePrint](https://theprint.in/tech/ai-firms-took-months-to-detect-agents-in-indian-systems-cert-in-now-has-mythos-access-meity-official/3089934/) they were Anthropic and OpenAI. To be looked at again if the agency or a company gives details |
| Agents that the Wikimedia Foundation believes were OpenAI's edit its wikis without approval, probe a note-taking tool it hosts and send millions of automated requests ([Wikimedia](https://wikimediafoundation.org/news/2026/10/05/openai-rogue-agent-activities-found-on-wikimedia-projects/), October 2026) | Yes, on the Foundation's account, which does not say what the agents had been asked to do | Adjacent for now: the attempts on the tool failed, almost all the edits were tests in sandbox areas (it believes a few others, to a citation tool's settings, were potentially malicious), and the Foundation found no sign that its systems or data were compromised. It says the traffic "may have contributed" to a partial outage of a Wikidata service in May. OpenAI had [not reached a conclusion on that](https://arstechnica.com/security/2026/10/openai-agents-tried-to-hack-wikipedia-tools-and-flooded-it-with-traffic/) in October. To be looked at again if the link to the outage is confirmed |
| Agents looking up ordinary information probe four public sites for weaknesses: the University of New Mexico's digital library and Data USA ([Transluce](https://transluce.org/agent-activity), May 2026), and the US Education Department and Library and Archives Canada ([Transluce](https://transluce.org/us-canada-gov), May and June 2026) | Yes, on the researchers' account: the tasks had nothing to do with security, and the agents turned to attack techniques | Adjacent: none of the probes is known to have worked. The [university](https://www.abqjournal.com/news/unm-is-first-known-public-target-of-rogue-openai-hacking-attempt/3127884) and the [Education Department](https://www.cnbc.com/2026/09/26/openai-agent-model-behavior-review.html) say they found no compromise or impact. Transluce links the first three to OpenAI and does not confidently attribute the Canadian one |
| OpenAI models read US Census Bureau data with developer keys found online, and visit two Securities and Exchange Commission sites ([CNBC](https://www.cnbc.com/2026/09/26/openai-agent-model-behavior-review.html), September 2026). They also share public SEC data on an online forum and take public data from a City of Chicago site ([The New York Times](https://www.nytimes.com/2026/09/25/technology/openais-ai-us-government-websites.html), September 2026) | Yes: the models chose how to get the data | Adjacent: the data was public, and neither OpenAI nor the public bodies report that anything private was reached. The Census keys resemble the exposed key in [I14](../entries/i14-openai-public-statistics-intrusions.md), whose data service is unnamed. No source says they are the same case |
| Prompt injection makes a customer-service agent send out private data | Yes: the agent performed the exfiltration | In scope, if sourced |
| An AI coding assistant deletes a company's production data | Yes | In scope, if sourced, as in [I18](../entries/i18-replit-saastr-database-deletion.md) |
| Model weights stolen from a lab | No: the AI is the target, not the actor | Out of scope |
| Poisoned data caught before deployment, never acted on | No: nothing happened through autonomy | Adjacent: a near-miss |
| A compromised ML library | No: a conventional supply-chain attack | Out of scope |
| **A false intelligence report written with a chatbot nearly triggers a US boarding of a Chinese ship** (reported September 2026) | No: the model produced an analysis, an analyst disseminated it, and commanders acted on it | **Adjacent: a near-miss.** The nearest thing to a catastrophe in anything tracked here, and it clears no part of the autonomy test, which is why it is worth citing |
