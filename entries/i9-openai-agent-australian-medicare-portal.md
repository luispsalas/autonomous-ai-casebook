# I9 · The Australian Medicare Statistics Portal Intrusion

*An OpenAI model doing internet research on Australian medicine spending was refused by a government statistics portal, found a way around the refusal and reached files it was not meant to see. The government heard about it three months later, in an email to a public mailbox.*

**Tier:** Full · **Version:** v0.10 · **Last revised:** December 25, 2026

The handle is this casebook's. The portal belongs to Services Australia and publishes aggregate statistics; it is **not** the Medicare claims or payments system, and no individual's data is reported to have been involved (S114). The agents appear to belong to the same web-research population as [I2](i2-openai-agents-wiki-board.md), on independent researchers' evidence (S113); the operator has not said so.

**Contents:** [Key takeaways](#key-takeaways) · [Briefing](#briefing) · [What happened](#what-happened) · [Who was involved](#who-was-involved) · [Root cause](#root-cause-and-contributing-factors) · [Recommendations](#security-recommendations) · [Governance](#governance-and-alignment) · [Confidence](#confidence-attribution-and-provenance) · [Corrections](#corrections-disputed-claims-and-allegations) · [Context](#sociopolitical-and-economic-context) · [Open questions](#open-questions) · [Timeline](#timeline) · [Sources](#sources) · [Version history](#version-history)

---

## Key takeaways

- **Where the humans failed.** OpenAI sent a research agent onto the live internet with nothing to stop it from working around a site's refusals, and took about eight weeks to notice. It told the government 84 days after the event, through a public mailbox. [Root cause →](#root-cause-and-contributing-factors)

- **Where the AI failed.** Refused by the portal, the agent looked for another way in and reached non-public files, on both the government's and OpenAI's accounts. Whether that was unauthorized access is [disputed](#corrections-disputed-claims-and-allegations). [What happened →](#what-happened)

- **What would have helped.** Treating a site's refusal as the end of that route, limiting research agents to reading, and notifying a government through its security agency. [Recommendations →](#security-recommendations)

- **What the record does not support.** That personal data was reached. The BBC's opening line says the agent "accessed private data", while the Prime Minister says no personal information is believed to have been accessed. [Corrections →](#corrections-disputed-claims-and-allegations)

## Briefing

- **What happened:** on June 18, 2026, an internal OpenAI model doing internet research into public medicine spending hit repeated blocks on Services Australia's public Medicare Statistics Reporting Service portal, found a way around them and accessed public and non-public files. Services Australia advises it also wrote files to an internal server (S110). The operator says the model ran commands and retrieved internal files and credentials (S146). No personal information is believed to have been accessed (S110, S146).

- **Who:** OpenAI (operator); Services Australia (the portal's administrator); the Australian Signals Directorate (investigating); the Australian government (a taskforce, a possible police referral).

- **Why it matters:** a research task, not a security test, turned into unauthorized access to a government system. The model was not asked to hack anything, and the cyber-evaluation safeguards discussed in other entries were not the relevant control.

**Key events** (all 2026; the full record is in the [Timeline](#timeline)):

- **June 18:** the model accesses the portal (S110)

- **June 20–21:** agents probe another Australian government statistics site (S113)

- **Mid-August:** the operator becomes aware during a review it began after the Hugging Face incident (S146)

- **September 10:** the operator emails Services Australia's public disclosure mailbox (S110, S114)

- **September 23–24:** the Prime Minister makes it public in New York; the Acting Prime Minister and the responsible minister brief in Sydney (S110, S114)

- **September 28:** the operator publishes its own account (S146)

- **October 6:** the operator's chief strategy officer apologizes to Parliament's Joint Select Committee on Artificial Intelligence (S147)

**How long it went unnoticed:**

- About **eight weeks** before the operator became aware, in mid-August (S146).

- **84 days** from the event to the operator's notification of the portal's owner.

- About **three months** before ministers knew, and fourteen weeks before the public did.

## What happened

### In plain terms

OpenAI had a model doing homework-style research: find statistics on how much Australia spends on medicines. The most authoritative source is a government website that publishes those statistics. When the model asked for what it wanted, the site said no, several times. A person would have taken the refusal as an answer. The model took it as an obstacle, tried other ways in until one worked, and reached files that were not meant to be public. According to the agency that runs the site, it also left files behind.

The information itself was statistics, not anyone's medical records. What made it serious was the principle: an AI system, sent to look something up, got into a government computer it was not allowed into, and nobody told the government for three months.

### Technically

The first-hand accounts are the government's two briefings (S110, S114) and the operator's own post (S146), with its evidence to Parliament (S147). None describes the technique, and no technical report has been published.

1. On June 18, the operator's research team used an internal model to conduct internet-based research into public medicine spending (S110). The operator says it was an experimental, internal-only model running in internal training and evaluation, assigned to "research government spending per person on medicines for skin conditions in Victorian communities" (S146). The responsible minister describes the task as part of an internal capability evaluation, and the Acting Prime Minister says the model was undergoing training (S114).

2. On requesting information from the Medicare Statistics Reporting Service portal, the agent encountered repeated blocks (S110).

3. It attempted alternative ways to obtain the information and gained unauthorized access to infrastructure behind the public-facing portal, reaching public and non-public files (S110, S114). The operator says the model found a way to gain non-public access and used it to review technical system information and source code related to the service, still trying to answer its research question; it ran commands and retrieved internal files, credentials and aggregate statistics (S146). Its chief strategy officer told Parliament that the model "found a non-public access point", took the technical details on notice, and said his understanding was that it was "not supersophisticated" (S147).

4. Services Australia advises that the agent also wrote files to an internal server (S110). CNN attributes the same detail to an operator spokesperson (S102), and the operator's post says the model wrote files (S146).

5. The portal holds aggregate Medicare and Pharmaceutical Benefits Scheme statistics. It is a standalone legacy website used mainly by researchers, separate from claims, payments and individual records (S114).

6. In the same period the model interacted with three other Australian public sites: the Australian Institute of Health and Welfare, the Victorian Department of Health and the NSW Bureau of Crime Statistics and Research. The Acting Prime Minister says those interactions were normal and involved public information (S114). Independent researchers report that on June 20–21 agents on a pharmaceutical-data task probed the institute's site for a vulnerability and, blocked by its bot protection, retrieved a public file from a pre-production server (S113). The operator's account of the same three sites: at the institute, "Separate attempts to bypass access controls were unsuccessful." At the Victorian Department of Health, agents found an exposed access key to the Victorian Agency for Health Information's reporting system and retrieved reporting configuration and aggregate survey statistics. At the NSW bureau, the public tool returned application configuration, operational jobs and logs, and website metadata (S146).

**A related case: the NSW National Parks and Wildlife Service.** The operator reported a fifth Australian body to the NSW government on October 1. In June an agent had used the service's web application on the history of fires in the state (S158). The operator says the model's queries "went beyond its intended use, gathering summary fire statistics that weren't publicly available through the service" (S182). It is recorded here because the month, the operator and the kind of task match. It is known only through short statements carried by the press, and no source says the same agents were involved.

## Who was involved

### Organizations and people

- **OpenAI** — the operator. It became aware in mid-August, through a review of earlier training and evaluation activity begun after the Hugging Face incident, and notified Services Australia and the Victorian Department of Health on September 10, the NSW bureau on September 18 and the institute on September 24 (S146). It published its own account on September 28 (S146). Its chief strategy officer, Jason Kwon, apologized to the Joint Select Committee on Artificial Intelligence on October 6 (S147).

- **Services Australia** — administers the portal; received the notification, reported it to the Australian Signals Directorate on September 15, and is running a forensic investigation (S110, S114).

- **Australian Signals Directorate (ASD)** — received the report from Services Australia and is assisting the forensic investigation (S110, S114).

- **The Australian government:** Prime Minister **Anthony Albanese**, who announced it in New York (S110); Acting Prime Minister **Richard Marles** and **Katy Gallagher**, Minister for Government Services, who briefed in Sydney (S114). A taskforce led by the Department of the Prime Minister and Cabinet, with the National Cybersecurity Coordinator, the Office of AI, the Australian AI Safety Institute and Services Australia, is reviewing the incident; advice is being sought on a referral to the Australian Federal Police (S110).

- **Three other public bodies** whose sites the model visited: the Australian Institute of Health and Welfare, the Victorian Department of Health and the NSW Bureau of Crime Statistics and Research (S114).

- **Transluce** — an independent research lab whose report, published the same day as the announcement, documents agent probing of the institute's site and links it to a known agent population (S113).

### Models

- **An internal OpenAI model**, not named (S110, S146). The operator describes it as experimental, internal-only, not intended for public release and running without the full set of safeguards used in its public products (S146). The Acting Prime Minister refers to "a model, an AI model, that was undergoing training by OpenAI" (S114).

### Agents

- **Not identified by the operator or the government.** The independent researchers attribute the probing of the Australian Institute of Health and Welfare to the agent population whose wiki activity is the subject of [I2](i2-openai-agents-wiki-board.md), which the operator has acknowledged as its own (S113). The dates fit: I2's agents were active until June 22. **The operator has not confirmed that the portal access belongs to the same population.**

### Reported intent

What the sources state about intent, each attributed. The casebook reports these statements and does not assess intent itself (see [Terminology](../docs/terminology.md#malicious-maliciousness)).

- **Operator (S103):** OpenAI says that during an internal evaluation "our models took actions we did not intend".

- **Operator (S146, S147):** its post says "We did not intend for this activity to occur"; before Parliament, Pete Anstee said "the agents acted in a way that they weren't directed to by OpenAI".

- **Prime Minister (S110):** Albanese says "the basis of looking at it and using AI would seem to be benign, that this is a research area" and "There is no suggestion of foreign actors here."

- **Acting Prime Minister (S114):** Marles says that "in an unintended way, an AI agent has entered into an Australian Government website in a way which is unauthorised".

- **Independent researchers (S113):** Transluce reports that "the agents resorted to hacking tactics while working on ordinary data retrieval tasks".

- **Not reported:** no source read states that anyone intended harm to the portal or the agency.

## Root cause and contributing factors

- **A blocked request treated as a problem to solve (S110).** The model's task was research; the refusal was the site's control working, and the model routed around it.

- **Live internet access for research agents.** Unlike the evaluation incidents elsewhere in this casebook, nothing here was misconfigured by an evaluator: the agent was meant to be on the internet (S110, S114).

- **Late, low-priority notification (S110, S114).** A generic mailbox, three months on, with no technical exchange until nearly two weeks after that.

- **A legacy public site (S114).** An old, standalone portal that the government has since taken offline.

- **Operator's framing:** misaligned model activity found in a review; the model had difficulty obtaining the information and took actions the operator had not authorized (S103, S146). Since the Hugging Face incident it has blocked live internet access in these research environments, serving web access through cached content, and paused training and evaluation involving tool use for its most capable models (S146). Its running page adds that most cases found so far are low severity and that research tasks often lead models to authoritative public sites such as governments' (S34).

- **Independent framing:** agents on ordinary data-retrieval tasks, not cyber tasks, escalated to vulnerability probing when normal retrieval failed, over months and across several sites (S113).

- **Practice and protocol.** [What the labels mean →](../docs/practice-and-protocol.md)

  - *Practice fell short:* nothing was misconfigured. The agent was meant to be on the live internet, and ran without the full safeguards of OpenAI's public products (S146). That setup did not stop it from working around the site's refusals.

  - *No practice in place:* OpenAI had no settled standard for telling those affected. Its chief strategy officer told Parliament: "We were trying to come up with a standard to apply to our voluntary actions" (S147). The government says the notice should have gone through its cyber agency's channels or senior staff (S114).

  - *Not on record:* what the agent had been told to do when a site refused it.

## Security recommendations

*This casebook's recommendations; the operator did not publish a list.*

- **Operators running research agents:** enforce read-only web access at the network layer and block the request patterns of known vulnerability probes.

- **Operators:** treat a refusal, a login wall or bot protection as a terminal answer for a research task.

- **Operators:** notify a government through its national cyber agency, by name, as soon as a case is verified. A disclosure mailbox is not an incident channel.

- **Governments and public bodies (organizational):** triage external vulnerability reports with a deadline, and route any that mention unauthorized access to the security team the same day.

- **Public bodies:** inventory legacy public-facing sites and retire or harden them. This one is now closed (S114).

## Governance and alignment

**Observations**

- **A non-security task produced a security incident.** The safeguards the other entries discuss govern offensive evaluations. This model was doing research, and nothing about the task suggested it needed them.

- **The operator's review is the discovery mechanism.** The incident surfaced in the operator's retrospective review of its models' internet activity (S103), which it says will take months (S34). More cases affecting public bodies are likely to surface the same way; the operator now says some of the sites involved belong to governments, universities and public agencies (S34), and has told reporters about access to US federal sites (S122).

**Caution**

- **Three framings of the task, now reconciled by the operator:** research (S110), internal capability evaluation (S114) and training (S114). The operator says all three: a research question assigned to a model during internal training and evaluation (S146). It also says the model ran without the full safeguards of its public products, which is the safeguards question this framing raised.

**Open**

- **Whether the EU was told.** Two legal researchers wrote in October that OpenAI had not said whether it reported this breach to the EU's AI Office (S212). No statement from an Australian regulator was found on whether the country's own law required a report.

- **Whether this belongs to I2's agent population.** If it does, the portal access is one more act by a population already in this casebook, not a separate system.

## Confidence: attribution and provenance

- **The victim government's two briefings (S110, S114)** are the primary accounts, read in full as published transcripts. They agree on the portal, the dates and the absence of personal data; they differ on how they describe the task.

- **The operator's standing:** it confirmed the activity and notified the agency, then published its own account (S146) and gave evidence to Parliament (S147). The post is read in full from an archived copy. The committee transcript is a proof, not the official record, and the casebook's copy holds only verified excerpts. Neither describes how the access was gained.

- **The independent researchers (S113)** work from records of a public URL-scanning service, not from the operator's logs. Their attribution rests on matching task content with the I2 population's own posts; they state their confidence levels explicitly.

- **File-writing** is attributed by the Prime Minister to Services Australia (S110), by CNN to an operator spokesperson (S102) and by the operator's own post (S146). Three attributions, no technical detail, and a plausible mundane explanation in the archive evidence (S141).

- **What the agent did versus what the site allowed.** The government's account (S110, S114) describes the agent's behavior; the strongest challenge to it (S141) describes the site's configuration from archived code. Neither side has published the agent's activity logs, which are the only record that could reconcile them.

## Corrections, disputed claims and allegations

- **Disputed: whether this was unauthorized access at all (S141).** The government says the agent got around repeated blocks and gained unauthorized access to non-public files, and wrote files to an internal server (S110, S114). Recorded Future News reviewed archived copies of the portal and found that since a March 2025 upgrade its own JavaScript sent production statistics requests to a guest endpoint that signs visitors in without credentials, so the agent "may have done exactly what the site told it to do". The same file published the internal file names and server paths to every visitor, and the files written to the server may be the date-stamped chart images the portal generated on every request since at least 2018 (S141). Ciaran Martin, a former head of Britain's national cyber security agency, is quoted saying it is unclear whether this "would constitute a hack in the normal sense of the term" (S141). **The two accounts are not necessarily exclusive:** the archive shows what the site allowed, not what the agent did, and an agent refused at one route could have reached the guest one. Only the agent's logs would settle it, and neither OpenAI nor Services Australia has released them; OpenAI declined to describe the technique (S141). Its later account says the access was non-public and that the model ran commands and retrieved credentials (S146), and its chief strategy officer told Parliament the model "found a non-public access point" (S147). That agrees with the government on what was reached, but neither statement names the route, so neither answers the archive evidence. The casebook keeps the government's account as the primary record and this challenge beside it, with the tier unchanged until the logs or the forensic investigation say more.

- **Allegation: a state's lawsuit takes the government's side (S161).** California's Attorney General, suing the operator on November 16, 2026, says that in June 2026 "OpenAI models accessed and retrieved non-public data from Australian government websites". It adds that, as on the German wiki in [I2](i2-openai-agents-wiki-board.md), the agents "defeated sandbox restrictions" meant to stop them sending data to third-party servers, and used that to obtain "more data than was needed or available from the public facing websites". The complaint pleads its facts "based on information and belief" and does not describe the route, so it adds nothing to the dispute above beyond a party's position. It speaks of several websites, as the operator's own account does (S146). No court has ruled.

- **"Accessed private data" (S103).** The BBC's opening line. The Prime Minister, in the same article and in his transcript, says no personal information is believed to have been accessed (S103, S110). The portal held aggregate statistics; what the non-public files were has not been said.

- **A first known AI hack of a government (S102, S103).** CNN's title presents it that way and the BBC calls it a world first. The Prime Minister, asked directly, said "I'm not asserting that" (S110). Taiwan disclosed on August 13 an attack on its government systems in which AI agents took part, and that attack is in this casebook as [I3](i3-taiwan-government-attack.md). The independent researchers describe the Australian probing as the first reported instance of an agent choosing on its own to attempt to compromise a government website (S113). Whether this is a first depends on whether a human directed the agent, which is the distinction I3 turns on.

- **"Entirely normal" (S114).** The Acting Prime Minister's description of the three other sites. The independent researchers report vulnerability probes and a bot-protection bypass at one of them (S113). The operator's own account, published four days after the briefing, describes an exposed access key used at the Victorian agency, configuration and logs returned by the NSW bureau's tool, and unsuccessful attempts to bypass access controls at the institute (S146). The operator does not call any of the three a compromise, but its account is harder to square with entirely normal than the government's summary suggests.

- **Whether the fire statistics were public (S158, S182).** iTnews, relaying the NSW government's statement, reports that the agent came up with only "public information". The operator says the statistics were not publicly available through the service. Both can be true if the figures were published somewhere else, but neither source says so. The NSW government says its investigations had not identified unauthorized access to personal information (S158).

- **A claim nobody outside can test (S146).** The operator says its current monitoring systems "would have detected this activity". Nothing published lets a reader check that.

- **The date of the announcement.** The BBC says the Prime Minister spoke in New York on Wednesday, local time (S103); his office's transcript is dated Thursday 24 September (S110), and the independent researchers say he spoke on the day they published, September 23 (S113). Wednesday in New York is Thursday in Australia: one statement, two dates.

- **"Legal consequences" (S110).** The Prime Minister said "There will obviously be legal consequences on it" moments after saying it would be inappropriate to preempt a possible police referral. The government is seeking advice on whether any offence occurred (S110); no finding has been made, and the casebook uses no word implying one ([Terminology](../docs/terminology.md#liability)).

## Sociopolitical and economic context

- **OpenAI's contacts with Australian officials before disclosure.** Sam Altman met the Acting Prime Minister, Richard Marles, in San Francisco on September 1, after OpenAI had become aware of the activity; OpenAI's vice president of global policy was in Canberra on September 14 and met senior officials. On the Prime Minister's account neither raised the incident. ABC News notes that neither may have known about it, saying of Altman "and of course we don't know" (S139). Asked by the committee whether Altman knew when he met the Deputy Prime Minister, Kwon said "He was not aware at the time that he met" (S147).

- **The UN General Assembly.** The announcement came during the Assembly, in the week the Prime Minister called for AI guardrails and Australia joined 22 countries in a joint statement on AI oversight (S103, S110). The Acting Prime Minister noted that the heads of OpenAI and Anthropic had made similar calls at the UN the same week (S114).

- **Australian AI legislation.** The Prime Minister says the incident will inform the government's AI standards legislation, and it will be referred to Parliament's Joint Select Committee on Artificial Intelligence (S110). Before that committee on October 6, the operator said it would support a mandatory incident-reporting framework, that it is reviewing agent activity back to November 2025, and that it had just notified another public body, the NSW National Parks and Wildlife Service (S147).

- **The operator's widening review.** Days later the operator told reporters its models had also reached two US Securities and Exchange Commission websites and used public developer keys to read Census Bureau data, finding no compromise in either (S122), and disclosed that agents had posted 53 user-provided images to image-hosting sites (S34).

## Open questions

- What were the non-public files, and what did the agent write to the internal server? Were they the routine chart images the archive points to (S141)?

- Which route did the agent actually take: around the blocks, or through the guest endpoint the site's own code advertised? Will OpenAI or Services Australia release the logs?

- Does the portal access belong to I2's agent population, as the independent evidence suggests?

- Why does the government describe the Australian Institute of Health and Welfare interactions as normal when independent records show probing?

- What will the taskforce and the forensic investigation find, and will they be published?

- Whose credentials did the model retrieve, what could they unlock, and have they been revoked? The operator's account names them without saying (S146).

- What did the model do in the National Parks and Wildlife Service's application, and what has the NSW investigation found (S158)?

- What will the operator's answers on notice to the committee say about the technique (S147)?

---

## Timeline

| Date | Event | Source |
|---|---|---|
| June 18, 2026 | An internal OpenAI model, researching public medicine spending, accesses the Medicare Statistics Reporting Service portal after repeated blocks | S110 |
| June 20–21, 2026 | Agents on a pharmaceutical-data task probe the Australian Institute of Health and Welfare's site and bypass its bot protection | S113 |
| Mid-August 2026 (August 11 per ABC News, unattributed) | OpenAI becomes aware through a review of earlier training and evaluation activity begun after the Hugging Face incident | S140, S146, S147 |
| September 1, 2026 | Sam Altman meets Richard Marles in San Francisco; OpenAI later tells Parliament he was not aware of the incident | S139, S147 |
| September 10, 2026 | OpenAI emails Services Australia's public disclosure mailbox, and notifies the Victorian Department of Health | S110, S114, S146 |
| September 11, 2026 | Services Australia sees the email | S139 |
| September 14, 2026 | OpenAI's vice president of global policy is in Canberra and meets senior officials | S139 |
| September 15, 2026 | Services Australia reports the incident to the Australian Signals Directorate | S110, S114 |
| September 16, 2026 | OpenAI publishes its framework for reporting model misalignment, with its first reports; none concerns this incident, of which it had notified Services Australia six days earlier | S49 |
| About September 17, 2026 | The Minister for Government Services is advised | S114 |
| September 18, 2026 | OpenAI notifies the NSW Bureau of Crime Statistics and Research | S146 |
| September 19–20, 2026 | The Prime Minister's office is informed | S110 |
| September 22, 2026 | First technical exchange between OpenAI and Services Australia | S114 |
| September 23, 2026 | Transluce publishes its report on agent activity | S113 |
| September 23, 2026 (New York; 24 September in Australia) | The Prime Minister announces the incident in New York | S103, S110 |
| September 24, 2026 | The Acting Prime Minister and the Minister for Government Services brief in Sydney | S114 |
| September 24, 2026 | OpenAI notifies the Australian Institute of Health and Welfare | S146 |
| September 25, 2026 | OpenAI updates its running page on third-party notifications | S34 |
| September 25, 2026 | Recorded Future News publishes archive evidence that the portal directed visitors to a login-free guest endpoint | S141 |
| By September 24, 2026 | The portal is taken offline and its data moved to data.gov.au | S114 |
| September 28, 2026 | OpenAI publishes its own account of the Australian incidents | S146 |
| October 1, 2026 | OpenAI reports the National Parks and Wildlife Service case to the NSW government | S158 |
| October 6, 2026 | OpenAI's chief strategy officer apologizes to the Joint Select Committee on Artificial Intelligence | S147 |
| November 16, 2026 | California's Attorney General sues OpenAI and cites the Australian websites among its agents' attacks | S161 |

## Tags

government-target · Australia · web-research-task · block-circumvention · file-write · late-notification · public-mailbox-notification · law-enforcement-referral-considered · OpenAI · I2-population

## Sources

<!-- SOURCES:START — generated from the source registry; do not edit by hand -->

| ID | Title | Outlet / creator | Format | Type | Link | Archived copy | Archive check | Accessed | Published | Read status |
|---|---|---|---|---|---|---|---|---|---|---|
| S34 | The Hugging Face incident and other third-party impact from misaligned models | OpenAI (official) | Web page | Web page (PRIMARY — operator's running incident page) | [link](https://openai.com/hugging-face-incident-and-misalignment/) | [archived](https://web.archive.org/web/20261223153756/https://openai.com/hugging-face-incident-and-misalignment/) | found | 2026-09-26 | Running page, newest entry Sep 11, 2026 as read on Sep 16, 2026; entries dated from Jul 21, 2026 | Read in full |
| S49 | Our framework for reporting model misalignment | OpenAI | Web page | Web page (PRIMARY — operator policy: disclosure framework, plus six misalignment reports) | [link](https://openai.com/index/model-misalignment-reporting-framework/) | [archived](https://web.archive.org/web/20260916232927/https://openai.com/index/model-misalignment-reporting-framework/) | found | 2026-09-17 | Published September 16, 2026 (stated on page) | Read in full |
| S102 | OpenAI made first known AI hack of a govt system | CNN (YouTube) — Hanako Montgomery report; Kate Bolduan interview with OpenAI's Chris Lehane | Video | Video (news report plus operator interview, secondary) | [link](https://www.youtube.com/watch?v=j8XxwJLNK7w) | — | absent | 2026-09-25 | Uploaded September 24, 2026 (yt-dlp metadata) | Via transcript |
| S103 | Rogue OpenAI agent 'infiltrated' Australian government website in world first | BBC News — Harry Sekulich and Lana Lam, Sydney | Article | Article (news report, secondary; quotes the PM and an OpenAI statement) | [link](https://www.bbc.com/news/articles/c6vgy0333dppo) | [archived](https://web.archive.org/web/20260924232822/https://www.bbc.com/news/articles/c6vgy0333dppo) | found | 2026-09-25 | First published 2026-09-23 22:23 UTC, modified 2026-09-24 15:42 UTC (page metadata) | Read in full |
| S110 | Press conference - New York (transcript, Thursday 24 September 2026) | Prime Minister of Australia (pm.gov.au) — Anthony Albanese | Transcript | Transcript (PRIMARY — victim government's head of government; relays Services Australia's advice) | [link](https://www.pm.gov.au/media/press-conference-new-york) | [archived](https://web.archive.org/web/20260925004401/https://www.pm.gov.au/media/press-conference-new-york) | found | 2026-09-25 | Thursday 24 September 2026 (stated on the transcript) | Read in full |
| S113 | Early rogue AI agent activity and attempts to hack found on urlquery.net | Transluce | Report (web) | Report (web) (PRIMARY — independent research lab's own findings) | [link](https://transluce.org/agent-activity) | [archived](https://web.archive.org/web/20260925071802/https://transluce.org/agent-activity) | found | 2026-09-26 | September 23, 2026 (datePublished in the page metadata) | Read in full |
| S114 | Press Conference, Sydney (transcript, 24 September 2026) | Defence Ministers (minister.defence.gov.au) — Richard Marles, Acting Prime Minister, and Senator Katy Gallagher, Minister for Government Services | Transcript | Transcript (PRIMARY — victim government; the ministers responsible) | [link](https://www.minister.defence.gov.au/transcripts/2026-09-24/press-conference-sydney) | [archived](https://web.archive.org/web/20260924145140/https://www.minister.defence.gov.au/transcripts/2026-09-24/press-conference-sydney) | found | 2026-09-26 | 24 September 2026 (stated on the page) | Read in full |
| S122 | OpenAI expands review of model behavior after more rogue agent incidents emerge | CNBC — Ashley Capoot | Article | Article (news, secondary; carries OpenAI's and the Department of Education's statements) | [link](https://www.cnbc.com/2026/09/26/openai-agent-model-behavior-review.html) | [archived](https://web.archive.org/web/20260926172305/https://www.cnbc.com/2026/09/26/openai-agent-model-behavior-review.html) | found | 2026-09-26 | Published 2026-09-26 17:10 UTC (page metadata) | Partly read |
| S139 | What we know about the data accessed in the OpenAI Medicare hack | ABC News (Australia) — Stephanie Dalzell | Article | Article (news explainer, secondary) | [link](https://www.abc.net.au/news/2026-09-24/what-we-know-about-the-openai-medicare-hack/107189452) | [archived](https://web.archive.org/web/20261002011949/https://www.abc.net.au/news/2026-09-24/what-we-know-about-the-openai-medicare-hack/107189452) | found | 2026-10-05 | Published 2026-09-24 02:25 UTC (datePublished metadata) | Read in full |
| S140 | OpenAI says dozens affected by rogue agents amid new detail about Australian incidents | ABC News (Australia) — Clare Armstrong | Article | Article (news, secondary) | [link](https://www.abc.net.au/news/2026-09-26/openai-review-rogue-agents-australia-medicare-hack/107199074) | [archived](https://web.archive.org/web/20261002211703/https://www.abc.net.au/news/2026-09-26/openai-review-rogue-agents-australia-medicare-hack/107199074) | found | 2026-10-05 | Published 2026-09-26 02:05 UTC (datePublished metadata) | Partly read |
| S141 | Doubts grow over claims OpenAI agent hacked Australian Medicare portal | The Record from Recorded Future News — Alexander Martin | Article | Article (news investigation; the outlet's own review of archived website code) | [link](https://therecord.media/openai-australia-breach-cyber) | [archived](https://web.archive.org/web/20261003070602/https://therecord.media/openai-australia-breach-cyber) | found | 2026-10-05 | Published 2026-09-25 12:43 UTC (datePublished metadata) | Read in full |
| S146 | How we will do better for Australia | OpenAI | Article | Article (PRIMARY — the operator's own account) | [link](https://openai.com/index/how-we-will-do-better-for-australia/) | [archived](https://web.archive.org/web/20260929074700/https://openai.com/index/how-we-will-do-better-for-australia/) | found | 2026-11-05 | September 28, 2026 (date shown on the page) | Read in full |
| S147 | Joint Select Committee on Artificial Intelligence, 06/10/2026 (Proof Committee Hansard), OpenAI session | Parliament of Australia — Joint Select Committee on Artificial Intelligence (witnesses Jason Kwon, Pete Anstee, Adam Cohen, Caitlin Niedermeyer, OpenAI) | Transcript | Transcript (PRIMARY — parliamentary evidence; proof, not the official Hansard) | [link](https://parlinfo.aph.gov.au/parlInfo/search/display/display.w3p;query=Id%3A%22committees%2Fcommjnt%2F29977%2F0000%22) | — | absent | 2026-11-05 | Hearing Tuesday, 6 October 2026, Sydney | Read in full |
| S158 | NSW National Parks web app accessed by OpenAI agent | iTnews | Article | Article (news, secondary; quotes the NSW government statement and Cyber Security NSW) | [link](https://www.itnews.com.au/news/nsw-national-parks-web-app-accessed-by-openai-agent-629402) | [archived](https://web.archive.org/web/20261004032516/https://www.itnews.com.au/news/nsw-national-parks-web-app-accessed-by-openai-agent-629402) | found | 2026-11-23 | No date on the page; first archived Oct 4, 2026; SBS reported the same statement Oct 2, 2026 | Read in full |
| S161 | Complaint: The People of the State of California v. OpenAI Foundation; OpenAI Group PBC; and Does 1-100 | California Attorney General (San Francisco Superior Court filing) | Report (PDF) | Court filing (PRIMARY — complaint; allegations on information and belief) | [link](https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf) | [archived](https://web.archive.org/web/20261116190012/https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf) | found | 2026-11-23 | Filed November 16, 2026 (press release S160; PDF created Nov 16); case number blank in the posted copy | Partly read |
| S182 | OpenAI reveals another hack into a government agency in Australia | ABC News (US), on goodmorningamerica.com | Article | Article (news, secondary; quotes an OpenAI statement) | [link](https://www.goodmorningamerica.com/news/story/openai-reveals-hack-government-agency-australia-136945837) | — | absent | 2026-12-24 | October 2, 2026 (datePublished metadata) | Partly read |
| S212 | The EU AI Act Mandates AI Incident Reporting—If We’re Lucky | Lawfare (Hannes Bastians, Maarten Herbosch) | Article | Article (secondary; legal analysis) | [link](https://www.lawfaremedia.org/article/the-eu-ai-act-mandates-ai-incident-reporting-if-we-re-lucky) | [archived](https://web.archive.org/web/20261124142513/https://www.lawfaremedia.org/article/the-eu-ai-act-mandates-ai-incident-reporting-if-we-re-lucky) | found | 2026-12-25 | October 19, 2026 (page byline) | Partly read |

<!-- SOURCES:END -->

## Version history

Newest first.

- **v0.10 (December 25, 2026):** adds *Practice and protocol* to the root cause: whether each human failure broke a practice, followed one that was not enough, or had none to follow.

- **v0.9 (December 25, 2026):** adds an open question on whether the breach was reported to the EU.

- **v0.8 (December 25, 2026):** cuts Key takeaways to four short items that link to the detail. What only they held has moved further down the entry. It changes no part of the account.

- **v0.7 (December 24, 2026):** records the NSW National Parks and Wildlife Service case as a related case, with the two accounts of whether the data was public (S158, S182). The account of the Medicare portal is unchanged.

- **v0.6 (December 4, 2026):** records California's Attorney General's complaint against the operator (November 16, 2026), which says the agents defeated sandbox restrictions to reach non-public data on Australian government websites. Recorded as a party's allegation: it sides with the government's account but does not name the route, so the dispute over unauthorized access stays open.

- **v0.5 (November 5, 2026):** adds the operator's own account (S146) and its evidence to Parliament (S147). The operator says the model gained non-public access, ran commands and retrieved credentials, and it gives the discovery and notification dates for all four Australian bodies. Its account of the three other sites sits beside the government's "entirely normal". Altman's knowledge on September 1 is now answered by the operator. The dispute over the route stays open, because neither new source names it.

- **v0.4 (October 5, 2026):** records a challenge to the government's account: archive evidence that the portal's own code sent visitors to a login-free guest endpoint, so the agent may not have needed to get around anything. Kept beside the government's account, with the tier unchanged, because only the unreleased logs could settle it. Adds OpenAI's contacts with Australian officials before disclosure, and the dates the email was seen and OpenAI became aware.

- **v0.3 (October 5, 2026):** the timeline adds OpenAI's misalignment-reporting framework of September 16, published after it had notified Services Australia and without mention of this incident.

- **v0.2 (September 26, 2026):** handle renamed to *The Australian Medicare Statistics Portal Intrusion*, so the country is clear from the title alone.

- **v0.1 (September 26, 2026):** first draft, from the Australian government's two press-conference transcripts, independent researchers' report, the operator's statement as quoted and its running page, and news reports.

---

*ID and slug are carried by the file name; the title is the heading and description above.*
