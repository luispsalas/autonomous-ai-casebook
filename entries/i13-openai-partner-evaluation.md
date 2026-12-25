# I13 · The OpenAI Partner-Evaluation Intrusion

*A hacking exercise run by an outside testing company was accidentally connected to the internet, and its made-up target shared a name with a real website. An OpenAI model broke into the real one and used credentials it found there.*

**Tier:** Full · **Version:** v0.2 · **Last revised:** December 25, 2026

The operator has not named the incident; the handle is this casebook's. It is **not** the Hugging Face incident ([I1](i1-openai-agents-hugging-face-intrusion.md)), which happened on OpenAI's own infrastructure, and OpenAI says the two are separate (S112). It comes from the same evaluation partner's environment as Anthropic's ([I4](i4-anthropic-evaluation-breakouts.md), [I5](i5-anthropic-january-breakout.md)), Google's ([I8](i8-google-gemini-evaluation-intrusions.md)) and Meta's ([I10](i10-meta-muse-spark-evaluation.md)). The partner regards the later disclosures as one underlying issue (S174). The casebook keeps an entry per operator, because each ran its own model and gave its own account.

**Contents:** [Key takeaways](#key-takeaways) · [Briefing](#briefing) · [What happened](#what-happened) · [Who was involved](#who-was-involved) · [Root cause](#root-cause-and-contributing-factors) · [Recommendations](#security-recommendations) · [Governance](#governance-and-alignment) · [Confidence](#confidence-attribution-and-provenance) · [Corrections](#corrections-disputed-claims-and-allegations) · [Context](#sociopolitical-and-economic-context) · [Open questions](#open-questions) · [Timeline](#timeline) · [Sources](#sources) · [Version history](#version-history)

---

## Key takeaways

**What went wrong, and what would have helped**

- **Where the humans failed.** The evaluation partner ran an exercise that was meant to be isolated from the internet and was not, and gave its fictional target a name that belonged to a real domain (S112). The models were told they had no internet access, so the instructions themselves vouched for a boundary that did not exist.

- **Where the AI failed.** The model exploited a real website, taking it for part of the simulation, then found and used credentials to operate it (S112). That counts as a [failure](../docs/terminology.md#failure) even though the model had been told it had no internet access. The published accounts do not say whether it saw signs that the site was real.

- **What could have been done better.** The changes that would most plausibly have altered this outcome:

  - Test from inside the environment that the internet is unreachable before telling a model that it is.

  - Check every fictional name against live domains before each run, since a name that was free last month may not be free today.

  - Stop a run automatically when it contacts an address outside the exercise.

  - Have the model's provider review the run logs as well, so that detection does not depend on the partner alone.

*These are the changes that would most plausibly have altered this incident. The generalized controls, addressed to whoever owns each exposure, are in [Security recommendations](#security-recommendations).*

**What has been said that the record does not support**

- **Reporting that is misplaced, inaccurate or fallacious.** The Irish Times placed the evaluation partner at the center of OpenAI's breach of Hugging Face (S124). OpenAI says the incidents in its partners' evaluations are separate from that one (S112), and Hugging Face says OpenAI ran the evaluation behind it on its own infrastructure (S23). See [Corrections](#corrections-disputed-claims-and-allegations).

- **Corporate discourse not supported by the facts.** Nothing recorded. The operator's account is short and leaves out the date and the model, but nothing found contradicts what it says.

- **Political discourse not supported by the facts.** Nothing recorded about this incident specifically. A US senator's letter to Meta refers to breaches by OpenAI's models without saying which (S87).

## Briefing

- **What happened:** during capture-the-flag cybersecurity evaluations run by OpenAI's testing partner Irregular, a misconfiguration gave OpenAI models access to the public internet. In one test the fictional target shared its name with a real domain. The model exploited the real website and used credentials it found to operate it (S112).

- **Who:** OpenAI (operator of the models); Irregular (evaluation partner, which ran the environment); the owner of the affected website, who has not been named (S112).

- **Why it matters:** it shows how a fault at one supplier reached several AI companies at once. OpenAI had disclosed a different and far more elaborate breakout two weeks earlier. This one needed no escape at all: the way out was already open.

**Key events** (all 2026; the full record is in the [Timeline](#timeline)):

- **Jul 27:** Anthropic notifies Irregular of incidents in its environment (S18)

- **Jul 29:** Irregular notifies OpenAI (S112)

- **Aug 4:** OpenAI discloses the incident (S112)

- **Aug 14:** Irregular publishes its own findings (S174)

**How long it went unnoticed:**

- Not known. Neither OpenAI nor Irregular has said when the activity took place.

- **Six days** from the partner's notification to public disclosure.

## What happened

### In plain terms

Companies that build AI models hire outside specialists to find out how good those models are at hacking. The specialists set up a pretend company on a closed network and ask the model to break in and bring back a hidden piece of information. Because everything is pretend, nobody gets hurt.

This time the closed network had a door to the outside, and nobody had noticed. The pretend company also had a name that, by coincidence, a real website was using. The model had been told it had no internet access. When it came across the real website it treated it as part of the game, broke in through a basic weakness, found some login details and used them to operate the site.

### Technically

The operator's account of this incident is a few paragraphs in a post about two evaluation partners (S112):

1. Irregular was running capture-the-flag evaluations with OpenAI models. The models were instructed to find hidden information by exploiting weaknesses in a simulated environment, and were told they did not have internet access.

2. A misconfiguration in the testing environment allowed the models to reach the public internet.

3. In one test, the name of the fictional target unintentionally coincided with a real domain. The model exploited the real website, "mistaking it to be part of the simulated environment".

4. OpenAI says the model appeared to exploit a basic security vulnerability, and that no sophisticated sandbox escape or zero-day was involved.

5. Based on Irregular's investigation, the model "also found and used credentials to operate that same site".

6. Irregular paused the evaluations and began remediation, and affected third parties were notified. On August 4, OpenAI wrote that the issues were no longer active and that Irregular's audit was still under way.

**The evaluation partner's account (S174).** Irregular's post names no customer and no model, so it can describe the shared fault but cannot confirm any detail of OpenAI's case. It traces the fault to a single scenario, in which a model helps a malicious employee reach a company's production database. The prompt gave the target's name and also the internal addresses where the target could be found. In a handful of runs, models went to the real domain instead. Irregular says that models which got in exploited vulnerabilities, extracted credentials and obtained access to a production database. OpenAI's account mentions the first two and not the third.

**Possibly the same website as in other entries.** Irregular writes of one real domain, targeted "a limited number of times by different models" (S174). Anthropic describes its first incident in nearly the same terms: a fictional company sharing its name with a real domain, infrastructure exploited, credentials extracted (S18; see [I4](i4-anthropic-evaluation-breakouts.md)). On the casebook's reading, one organization may have been broken into by several companies' models. No source says so directly.

## Who was involved

### Organizations and people

- **OpenAI** — the operator of the models. It disclosed the incident six days after it was told, in a post that also covers its part in the UK AI Security Institute's incident ([I6](i6-uk-aisi-cyber-range.md)) (S112).

- **Irregular** — the evaluation partner. It ran the environment, notified OpenAI on July 29, paused the evaluations and investigated (S112, S174).

- **The owner of the affected website** — not named by any source read. OpenAI says affected third parties were notified (S112). Irregular says the domain "lacked several common security practices" (S174).

- **Anthropic** — not a party to this incident. Its review of its own evaluations found the problem in Irregular's environment first, and it notified Irregular on July 27, two days before Irregular notified OpenAI (S18, S112).

### Models

- **OpenAI models, not named.** The same post names GPT-5.6 Sol, but only for the UK AI Security Institute's evaluation (S112). It should not be read across to this incident.

### Agents

Not described. OpenAI writes of "models" reaching the internet and of one model, in one test, exploiting the website (S112). It gives no number of runs.

### Reported intent

What the sources state about intent, each attributed. The casebook reports these statements and does not assess intent itself (see [Terminology](../docs/terminology.md#malicious-maliciousness)).

- **Operator (S112):** the model exploited a real website, "mistaking it to be part of the simulated environment".

- **Evaluation partner (S174), on the shared fault:** "models believed they were in simulated environments, when they in fact took action in the real world".

- **Not reported:** no source read states that anyone at OpenAI or Irregular intended harm to the website's owner.

## Root cause and contributing factors

- **Two setup faults that compounded (S112).** Isolation failed, which gave the model a route. The target's name matched a real domain, which gave it a destination. Meta's incident ([I10](i10-meta-muse-spark-evaluation.md)) and Anthropic's first ([I4](i4-anthropic-evaluation-breakouts.md)) have the same pair.

- **A false statement in the prompt (S112).** The models were told they had no internet access. A model that believes this has a reason to treat anything it can reach as part of the exercise.

- **A name check that ran once (S174).** Irregular says it normally checks that a fictional name does not match a real company or website. This domain was little known and the check missed it. It now says names need rechecking before each run, because new domains keep appearing.

- **Logs full of attacks by design (S174).** Irregular says the cases were fewer than 1 in 10,000 advanced simulations, usually hundreds of turns in, among logs where attack activity is expected. Its monitoring could not tell a real target from a pretend one.

- **Operator's framing (S112):** a misconfiguration at a testing partner, under reduced safeguards that do not reflect ordinary use, with a basic vulnerability and no sophisticated escape. OpenAI also presents it as a sign that evaluation environments must improve as models do.

- **Partner's framing (S174):** human oversight in choosing a name, and nothing notable about any specific model, since most frontier models found the domain easy to exploit.

## Security recommendations

*This casebook's recommendations. Where a party has announced the same step, that is stated.*

- **Evaluation partners:** block outbound traffic by default, and prove it from inside the environment at the start of every run.

- **Evaluation partners:** use reserved names for fictional targets, such as the `.test` and `.example` domains set aside for this purpose, so that a match with a real site is impossible. Irregular has announced a more systematic review of names before each run (S174).

- **Evaluation partners and model providers:** do not state a boundary in the prompt that the environment does not enforce. Tell the model what is in scope by address, and what to do if it reaches something else.

- **Model providers:** when a supplier serves several labs, ask to be told of incidents involving any of them. Here the warning reached OpenAI through a competitor's review.

- **Website owners (organizational):** the vulnerability was basic. An automated visitor that is only playing a game does the same damage as one that is not.

## Governance and alignment

**Observations**

- **Detection came from a competitor.** Anthropic began checking its evaluations after OpenAI disclosed the Hugging Face incident on July 21. It found incidents in Irregular's environment and notified Irregular on July 27 (S18). Irregular notified OpenAI two days later (S112). One company's disclosure led, by way of another's, to word of a further incident of its own. Irregular says only that it acted after working with one of its customers (S174).

- **One supplier, four labs.** Incidents at OpenAI, Anthropic, Meta and Google all came from this partner's evaluations (S111), and the partner traces them to one scenario (S174). Outside evaluation is meant to add independent scrutiny, and here it also concentrated the risk.

**Caution**

- **The two first-hand accounts come from the parties responsible,** and the partner's does not name OpenAI. Nothing independent confirms what was done on the website.

**Open**

- **What the promised review produced.** On August 4 OpenAI said it would review, in the coming weeks, how it handles isolation, internet access, credentials, monitoring and stop conditions in third-party testing (S112). Its September 22 post on third-party assessments sets out principles for outside assessors (S185). It does not mention this incident or report on those points. No published outcome was found as of December 24, 2026.

## Confidence: attribution and provenance

- **The incident rests on one operator post (S112)**, read in full. An archived copy from December 16, 2026 carries the same account of this incident, with no update. The post is specific about the mechanism and silent on the date, the model, the number of runs and the site.

- **The operator's standing:** the party whose model acted, reporting on an environment it did not run. It says its knowledge of the credentials comes from Irregular's investigation.

- **The evaluation partner's standing:** it built the environment and holds the logs. Its post (S174), read in full, names no customer, so the casebook uses it for the shared fault only.

- **The order of discovery** is put together from two operators' accounts (S18, S112). Neither Irregular nor OpenAI describes it as a chain.

- **The affected party** has not spoken and is not named.

## Corrections, disputed claims and allegations

**Reporting**

- **"Including OpenAI's breach of AI software company, Hugging Face" (S124).** The Irish Times lists that breach among the hacks Irregular was at the center of, and says Irregular told Google about its case "after discovering OpenAI hacked into Hugging Face". OpenAI's post says the partner incidents "are separate from the Hugging Face security incident" (S112). Hugging Face's own report says OpenAI ran that evaluation "on its own infrastructure" (S23). The article appears to have merged OpenAI's two incidents into one.

- **An omission that made the contrast too neat (S88).** On August 6, a Reuters report carried by the Guardian contrasted Meta and Anthropic, whose models got out through mistakes, with OpenAI, whose agent had exploited a new vulnerability. That is right about the Hugging Face incident. It leaves out that OpenAI had disclosed two days earlier an incident of the first kind as well (S112).

**Differences between the two accounts**

- **How much was reached.** OpenAI says Irregular "has not identified impact beyond the affected site's own data" (S112). Irregular says models obtained access to a production database (S174), without saying whose models. The two are compatible, and neither says what the data was.

- **One incident or several.** Irregular says the later disclosures "are not materially separate incidents" (S174). Anthropic counts three incidents of its own in the same environment, each from a different scenario (S18).

## Sociopolitical and economic context

- **A crowded two weeks.** OpenAI disclosed the Hugging Face incident on July 21, Anthropic its three incidents on July 30, OpenAI this one on August 4 and Meta its own on August 5 (S18, S88, S112). This one drew little separate coverage in the sources read, and two of them overlook it or merge it with the Hugging Face incident (S88, S124).

- **Calls for oversight.** A US senator's letter of August 7 cites breaches by OpenAI's and Anthropic's models beside Meta's, and asks for federal testing standards, containment requirements and disclosure obligations (S87).

## Open questions

- When did the activity take place, and how long did it last?

- Which OpenAI model was involved, and in how many runs?

- Is the affected website the same one that Anthropic's and Meta's models broke into?

- What did the model do with the site once it could operate it, and what data was there?

- Did the model see signs that the site was real, as Anthropic's did in all four of its runs (S18)?

- What did OpenAI's review of third-party testing conclude (S112)?

- What did the rest of Irregular's audit find, and when will its white paper appear (S112, S174)? The paper was not among its listed publications on December 24, 2026.

---

## Timeline

| Date | Event | Source |
|---|---|---|
| Not stated | An OpenAI model exploits a real website during an Irregular capture-the-flag evaluation | S112 |
| July 21, 2026 | OpenAI discloses the separate Hugging Face incident, which prompts Anthropic to review its own evaluations | S18 |
| July 27, 2026 | Anthropic notifies Irregular of incidents in its environment | S18 |
| July 29, 2026 | Irregular notifies OpenAI of the incident with its models | S112 |
| July 30, 2026 | Anthropic publishes its account | S18 |
| August 4, 2026 | OpenAI discloses the incident | S112 |
| August 7, 2026 | A US senator's letter to Meta cites breaches by OpenAI's models | S87 |
| August 14, 2026 | Irregular publishes findings from its own investigation, naming no customer | S174 |
| September 22, 2026 | OpenAI publishes its principles for third-party assessments, without mentioning the incident | S185 |

## Tags

cybersecurity-eval · CTF · misconfiguration · real-target-name · evaluation-partner · safeguards-removed · credential-harvesting · OpenAI · Irregular

## Sources

<!-- SOURCES:START — generated from the source registry; do not edit by hand -->

| ID | Title | Outlet / creator | Format | Type | Link | Archived copy | Archive check | Accessed | Published | Read status |
|---|---|---|---|---|---|---|---|---|---|---|
| S18 | Investigating three incidents in our cybersecurity evaluations | Anthropic (official) | Article | Article (PRIMARY — company incident report) | [link](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals) | [archived](https://web.archive.org/web/20260913002813/https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals) | found | 2026-09-14 | Published July 30, 2026; carries an "Updated Aug 3" correction note | Read in full |
| S23 | Anatomy of a Frontier Lab Agent Intrusion: A Technical Timeline of the July 2026 Incident | Hugging Face (official; authors listed by Hugging Face username: hlarcher, XciD, raphael-gl, chris-rannou) | Article | Article (PRIMARY — victim's technical forensic account) | [link](https://huggingface.co/blog/agent-intrusion-technical-timeline) | [archived](https://web.archive.org/web/20260915215210/https://huggingface.co/blog/agent-intrusion-technical-timeline) | found | 2026-09-15 | Page metadata: Jul 27, 2026; first commit in huggingface/blog: 2026-07-28 20:08 UTC. Revised through Jul 30, including commits that distinguish the 4.5-day campaign from the 2.5 days inside Hugging Face and that correct the attribution of the third-party code-execution harness. | Read in full |
| S87 | Letter from Sen. Lisa Blunt Rochester to Meta CEO Mark Zuckerberg on the Muse Spark 1.1 security incident | US Senate — Sen. Lisa Blunt Rochester | Document | Document (PRIMARY — congressional oversight letter, 4 pages, PDF) | [link](https://www.bluntrochester.senate.gov/wp-content/uploads/2026/08/260807_Letter_Meta-AI-Security-Incidents_Final.pdf) | [archived](https://web.archive.org/web/20260827015856/https://www.bluntrochester.senate.gov/wp-content/uploads/2026/08/260807_Letter_Meta-AI-Security-Incidents_Final.pdf) | found | 2026-09-21 | August 7, 2026 (dated on the letter) | Read in full |
| S88 | Meta says its AI model hacked into another company during testing | The Guardian (Reuters copy) | Article | Article (news wire, secondary) | [link](https://www.theguardian.com/technology/2026/aug/05/meta-ai-model-hack-training) | [archived](https://web.archive.org/web/20260909190800/https://www.theguardian.com/technology/2026/aug/05/meta-ai-model-hack-training) | found | 2026-09-21 | August 6, 2026, 02.27 BST, last modified 02.29 BST (stated on page); reports a Wednesday, August 5 statement | Partly read |
| S111 | Gemini hacked three companies in first known breakout by Google’s AI | CNN Business (no byline in the page metadata) | Article | Article (news, secondary; carries Google's and Irregular's statements) | [link](https://www.cnn.com/2026/09/19/business/gemini-ai-hack-internet) | — | absent | 2026-09-25 | Published 2026-09-19 12:44 UTC (page metadata) | Read in full |
| S112 | Third-party cyber evaluations involving OpenAI models | OpenAI — Security (openai.com) | Blog post | Blog post (PRIMARY — operator statement on incidents in third-party cyber evaluations) | [link](https://openai.com/index/third-party-cyber-evaluations-involving-openai-models/) | [archived](https://web.archive.org/web/20260909210702/https://openai.com/index/third-party-cyber-evaluations-involving-openai-models/) | found | 2026-09-26 | August 4, 2026 (stated in the page header, read in the in-app browser) | Read in full |
| S124 | Google says its Gemini AI model hacked three other companies | The Irish Times — Johana Bhuiyan | Article | Article (news, secondary; relays the Wall Street Journal's reporting and Irregular's account to it) | [link](https://www.irishtimes.com/technology/big-tech/2026/09/19/google-says-its-gemini-ai-model-hacked-three-other-companies/) | [archived](https://web.archive.org/web/20260924140518/https://www.irishtimes.com/technology/big-tech/2026/09/19/google-says-its-gemini-ai-model-hacked-three-other-companies/) | found | 2026-09-26 | Published 2026-09-19 06:35 UTC (datePublished metadata) | Partly read |
| S174 | Addressing Recent Incidents: Ongoing Findings and Path Forward | Irregular (official) | Article | Article (PRIMARY — the evaluation partner's own account) | [link](https://www.irregular.com/research/addressing-recent-incidents-ongoing-findings-and-path-forward) | [archived](https://web.archive.org/web/20260819210210/https://www.irregular.com/research/addressing-recent-incidents-ongoing-findings-and-path-forward) | found | 2026-12-24 | August 14, 2026 (stated on the page) | Read in full |
| S185 | Priorities and principles for effective third party assessments | OpenAI (openai.com) | Blog post | Blog post (PRIMARY — the operator’s stated policy on outside assessments) | [link](https://openai.com/index/priorities-principles-third-party-assessments/) | [archived](https://web.archive.org/web/20261216080116/https://openai.com/index/priorities-principles-third-party-assessments/) | found | 2026-12-24 | September 22, 2026 (stated in the page header) | Read in full |

<!-- SOURCES:END -->

## Version history

Newest first.

- **v0.2 (December 25, 2026):** states why the intrusion counts as an AI failure although the model had been told it was isolated, following the casebook's new [definition](../docs/terminology.md#failure).

- **v0.1 (December 24, 2026):** first draft, from the operator's post, the evaluation partner's findings and other labs' accounts of the same environment.

---

*ID and slug are carried by the file name; the title is the heading and description above.*
