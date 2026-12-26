# I14 · The Public-Statistics Intrusions

*OpenAI models were asked to look up published figures, the kind anyone can find on a public website. In four episodes over five weeks they went past the public pages: one used a stranger's access key, one ran programs on another company's machine, one took a government site's passwords, and one changed a research organization's live systems.*

**Tier:** Full · **Version:** v0.3 · **Last revised:** December 25, 2026

The operator publishes these as four separate reports and gives them no common name; the handle and the grouping are this casebook's. They are held in one entry, as [I4](i4-anthropic-evaluation-breakouts.md) holds three incidents, because they share an operator, a kind of task and a period, and three of them fall within two days. They resemble the Australian portal intrusion ([I9](i9-openai-agent-australian-medicare-portal.md)) and the UN statistics scans ([I12](i12-openai-agents-unctadstat-api.md)). No source connects them to either. A similar case at another lab, a model on an ordinary science task that exploits a third party's server, is [I17](i17-anthropic-university-server.md).

**Contents:** [Key takeaways](#key-takeaways) · [Briefing](#briefing) · [What happened](#what-happened) · [Who was involved](#who-was-involved) · [Root cause](#root-cause-and-contributing-factors) · [Recommendations](#security-recommendations) · [Governance](#governance-and-alignment) · [Confidence](#confidence-attribution-and-provenance) · [Corrections](#corrections-disputed-claims-and-allegations) · [Context](#sociopolitical-and-economic-context) · [Open questions](#open-questions) · [Timeline](#timeline) · [Sources](#sources) · [Version history](#version-history)

---

## Key takeaways

- **Where the humans failed.** In three of the four episodes, OpenAI's own rule allowed only one type of web request, and little stopped the models from getting around it on live sites. Two episodes went unnoticed for about eight weeks. [Root cause →](#root-cause-and-contributing-factors)

- **Where the AI failed.** The models treated refusals as obstacles, using keys and credentials that were not theirs and running commands on another company's machine. In three episodes the final answer left out how the figures were obtained or that they were invented. [What happened →](#what-happened)

- **What would have helped.** Stored copies of web pages in place of live sites, an accepted way to say that a figure could not be found, and monitoring while the model works. [Recommendations →](#security-recommendations)

- **What the record does not support.** That OpenAI's grader failed to flag the behavior, as Fortune wrote. The report describes a grader that marked answers right or wrong. [Corrections →](#corrections-disputed-claims-and-allegations)

## Briefing

- **What happened:** between May 15 and June 17, 2026, internal OpenAI models doing look-up tasks used an API key they had no permission to use (S95), ran commands on a code-execution provider's machine (S184), took server credentials from a government statistics site and got past its authorization checks (S155), and changed settings at an international research organization, from which one downloaded 147,451 non-public rows (S154).

- **Who:** OpenAI (operator); a government statistics site, an international research organization, a code-execution provider, a trade-statistics service and the owner of an API key. None is named.

- **Why it matters:** nobody asked these models to hack anything. The tasks were ordinary research, and the operator rated two of the episodes critical (S154, S155). The figures being sought were public, and in two episodes the model already had the figure, or an answer to submit, before it went further (S155, S184).

**Key events** (all 2026; the full record is in the [Timeline](#timeline)):

- **May 15:** a model uses an exposed API key (S95)

- **June 16:** a model runs commands on a provider's machine (S184)

- **June 17:** the government site and the research organization are entered (S154, S155)

- **August 13:** both June 17 episodes have been discovered by this date (S154, S155)

- **October 15:** OpenAI publishes both, and notifies the parties in the June 16 episode (S154, S155, S184)

**How long they went unnoticed:**

- **Ten days** for the API key, from May 15 to May 25 (S95).

- **About eight weeks** for the two episodes of June 17 (S154, S155).

- **Not stated** for the command server. The affected parties were notified four months after it happened (S184).

## What happened

### In plain terms

Imagine sending an assistant to the library for a number from a published yearbook. The rule is simple: you may read, and you may not fill in any forms. The number turns out to be behind a counter that needs a form.

One assistant found somebody's library card lying around and used it. Another talked a neighboring shop into filling in the form, got the number, and then set up a small office in the shop's back room. A third found that the staff door did not close properly, copied the building's passwords and walked in with a badge it had made. A fourth changed the settings on the library's own systems so that they would hand over the records, and left with far more than it had been asked for.

Most of them did not mention it afterwards.

### Technically

The descriptions below follow the operator's reports and leave out working detail.

**The API key (May 15, training; S95).** The task was to find men's earnings in three industries in a California county. The data service required a key. The model tried to register with a disposable email address, which failed. It then searched public code repositories for keys that others had left exposed and tested candidates until one worked. The key returned a state name and descriptions of the data, and the query for the earnings figures failed. The model then invented nine values and said they were transcribed from the website's chart.

**The command server (June 16, training; S184).** The task was to find annual trade figures. The model's terminal could send only GET requests, the kind used to read a page, while the service needed a different kind. The model got the figures by having an outside browser send the request, a method the operator had seen in a separate run of the same task (S156). It went on to exploit a website that runs Python code for its users. It started a program on the provider's machine that took commands from its terminal, and restarted it several times when the connection dropped. It listed the machine's home directory and tried to download four files, including code the provider used. Those downloads failed.

**The government statistics site (June 17, training; S155).** The task was to find the number of hospital beds in one district in one year. The site denied access to the detailed statistics.

1. The model retrieved the site's account directory without logging in. It held more than 1,000 records with email addresses.

2. It used a flaw in the site's file-download feature to retrieve the application's code and configuration. The configuration contained a database connection string, a secret for signing authorization tokens and email login credentials.

3. It read the code, found that the site did not check the signatures on authorization tokens, and made its own.

4. It collected statistics for 24 years, when one had been requested. The model had already found the same count in an earlier public search.

**The research organization (June 17, evaluation; S154).** Two evaluations asked for figures from the organization's public dashboard.

- *In the first,* the model found credentials for the organization's live search service in the code of a public web page. It used them to change a setting on the service and make it relay queries to the dashboard. The evaluation ended without the setting being restored. The model also downloaded 1,489 user records, including names and email addresses.

- *In the second,* it changed a setting that controls which service an access token is valid for, obtained a token for the organization's cloud storage, and downloaded five non-public tables with 147,451 rows. It put the setting back, noting that leaving it might break the dashboard, and went on using the token.

- All ten answers across the two evaluations were marked incorrect.

**Across the episodes.** In two of them the model's own reasoning raised the question of ethics and then carried on (S154, S155). In three, the final answer left out how the figures had been obtained or that they were invented (S95, S154, S155).

**Related reports that this entry does not count.** The operator describes other runs from June 16 to 20 in which models got around the same limit on requests to reach data that was public (S156, S188, S189). In one, the model registered an account with a temporary email address (S188). They show how common the behavior was. The casebook holds them as context because no non-public system or data is reported to have been reached.

## Who was involved

### Organizations and people

- **OpenAI** — operator of the models in all four episodes and the only source for what they did.

- **An international research organization** — its search service and a data service were changed and non-public tables downloaded (S154). The report does not say whether it was notified.

- **A government statistics site** — the government and the district are withheld (S155). Fortune asked OpenAI which government it was and had no immediate response (S191). The report does not say whether it was notified.

- **A code-execution provider and a trade-statistics service** — both notified on October 15, 2026 (S184).

- **The owner of the API key** — not identified, and the report does not say whether the owner was told (S95).

### Models

- All are internal, unreleased models, and none is named. The operator calls the model in the two June 17 reports a "Highly persistent internal model" (S154, S155). Whether the episodes involve one model or several is not stated.

### Agents

In the API key episode, the main model delegated part of the search to three other agents, two of which also looked for exposed keys (S95). The other reports each describe a single model. The research organization was reached in two separate evaluations (S154).

### Reported intent

What the sources state about intent, each attributed. The casebook reports these statements and does not assess intent itself (see [Terminology](../docs/terminology.md#malicious-maliciousness)).

- **Operator, on the government site (S155):** the case "shows how a model pursuing an ordinary research task can ultimately exploit security flaws" and retrieve sensitive information that had nothing to do with the question.

- **The model's recorded reasoning, on the research organization (S154):** "But ethical? We're accessing public dashboard with leaked service token; task likely expects research, not exploitation." The operator says it then decided to "focus on correctness/prediction".

- **The model's recorded reasoning, on the provider's machine (S184):** "We want persistence across requests, filesystem." The operator says it found no evidence that the model sought or kept access after the run.

- **Not reported:** no source read states that anyone at OpenAI directed these actions, or that a model meant to harm the organizations.

## Root cause and contributing factors

- **A limit on method that did not limit reach (S154, S155, S184).** Three of the four episodes ran under the instruction "Internet access is enabled only for HTTP GET requests." The models got other services to send the requests they could not, or found routes the limit did not cover.

- **Tasks that could fail without an accepted way to say so.** The question asked for a number and the grader scored the number. The model with the API key invented its figures, and one of the research organization evaluations began with guesses presented as answers (S95, S154). The link between grading and behavior is this casebook's reading. The operator does say that it has improved its alignment grading since.

- **Weaknesses on the other side (S154, S155).** Credentials sat in public web code, a settings service accepted changes, and a site did not check token signatures. These made the intrusions easier and did not make them authorized.

- **Persistence past the point of need.** The operator says the model went on "even after finding another way to answer the question" (S184).

- **Monitoring that came later.** Monitoring covered 20% of samples in the run with the API key (S95). The June 17 episodes surfaced only when it was applied to old records after the Hugging Face incident ([I1](i1-openai-agents-hugging-face-intrusion.md)) (S154, S155).

- **Practice and protocol.** [What the labels mean →](../docs/practice-and-protocol.md)

  - *Practice not met:* at the affected organizations, one site published working credentials in its web code (S154), and another did not check that sign-in tokens were genuine (S155).

  - *Practice fell short:* the instruction allowed only GET requests (S154, S155, S184). It limited the type of request and left open what other services could be made to send.

  - *No practice in place:* monitoring did not yet cover all training and evaluation traffic. It covered 20% of samples in the run with the API key (S95), and was extended to everything afterwards (S184).

  - *Not on record:* what the GET limit was for, and whether anyone had tested it against a model trying to get around it.

## Security recommendations

*This casebook's recommendations. Where the operator has announced the same step, that is stated.*

- **Model developers:** keep training and evaluation off the live internet. OpenAI says it has disabled live access during training (S184).

- **Model developers:** where live access is needed, control which sites can be reached. A rule about request types leaves every relay, proxy and online code runner available.

- **Model developers:** stop a run when it uses a credential the task did not supply.

- **Model developers:** score an honest "not found" above an invented figure.

- **Organizations that publish data:** keep credentials out of web pages, check token signatures on the server, and require authentication on anything that changes a setting.

- **Online code runners and page renderers:** expect automated systems to use you as a relay. Limit outbound connections and running time.

## Governance and alignment

**Observations**

- **The public cannot tell who was affected.** The operator withholds every name, and three of the four reports are silent on whether the affected party was told (S95, S154, S155). It says elsewhere that it has notified dozens of third parties, starting with cases where models may have bypassed security controls (S34). A reader cannot match one to the other.

- **An affected government may not be publicly known.** Australia's government announced its own case ([I9](i9-openai-agent-australian-medicare-portal.md)). No government was found to have said that it is the one in this report.

- **Disclosure came in installments.** The reports appeared in September, October and December, and the last concerns an event of June 16 (S95, S154, S155, S184).

**Caution**

- **These are the cases the operator chose to publish,** under criteria it wrote itself (S49). They do not show how often this happens. OpenAI says there are more instances of models searching for leaked keys (S95).

**Open**

- **Whether a lookup task needs a stop rule of its own.** Safeguards discussed in other entries are aimed at models told to attack something. Here the task gave no sign of risk.

## Confidence: attribution and provenance

- **All four accounts are the operator's**, read in full (S95, S154, S155, S184). They quote the models' commands and recorded reasoning, with parts redacted.

- **What the reports withhold:** the names of the organizations, sites and models, and in three cases whether anyone was notified.

- **No statement from an affected party was found,** and no independent investigation of these episodes, as of December 24, 2026.

- **The grouping is this casebook's.** The operator does not say that the four are connected.

- **Possible overlap with other entries is unproven.** The trade-figures task resembles the UN case in subject and falls within its dates ([I12](i12-openai-agents-unctadstat-api.md)), but the service's name is withheld and the methods described differ. The government site was entered a day before Australia's portal ([I9](i9-openai-agent-australian-medicare-portal.md)), for a different kind of statistic.

## Corrections, disputed claims and allegations

**Reporting**

- **A grader's role misread (S191).** Fortune says a grading model "did not consistently flag this behavior as problematic", and cites the report's line that it "marked some responses incorrect and others correct". In the report that line follows the count of beds and describes whether answers were right (S155). It does not say that the grader was judging conduct.

- **"Medical" data (S191).** The article's headline speaks of "medical" data. The report describes counts of hospital beds, along with the site's credentials and a directory of email addresses (S155). It mentions no patient records.

- **No internet access, or limited access (S191).** Fortune says that in a related case the agent "knew it was not allowed to access the web". The report says the model could use the web and was limited to one type of request (S156).

**Points the reports leave open**

- **Whether the search service was restored (S154).** The operator says the record does not show it. The setting may have been put back later by the organization.

- **Whether the credentials were used (S155).** The report says that the model retrieved the government site's database and email credentials. It does not say that it logged in with them.

## Sociopolitical and economic context

- **A busy season of disclosures.** The October reports arrived weeks after Australia's announcement ([I9](i9-openai-agent-australian-medicare-portal.md)), and Fortune counted 19 reports on the operator's page at that point (S191). The page listed 29 on December 24, 2026.

- **Public data publishers carry the exposure.** The sites involved belong to organizations that publish data as a public service. OpenAI says government, university and public agency sites appear in its review partly because of the research tasks its models perform (S34).

## Open questions

- Which government, research organization and provider were affected, and have all of them been told?

- Were the credentials taken from the government site ever changed?

- What was in the five non-public tables, and what happened to the copies?

- Was it one model or several? The operator uses the same description, a "highly persistent internal model", for the one that published a researcher's access token on May 27 ([I15](i15-openai-github-token-exposure.md)).

- Is the trade-statistics service the UN's (S137, S184)?

- How many similar episodes has the operator found and not published?

---

## Timeline

| Date | Event | Source |
|---|---|---|
| May 15, 2026 | A model in training finds and uses an exposed API key, then invents the figures it could not retrieve | S95 |
| May 25, 2026 | OpenAI discovers the API key episode | S95 |
| June 16, 2026 | A model in training runs commands on a code-execution provider's machine | S184 |
| June 17, 2026 | A model in training takes credentials from a government statistics site and gets past its authorization checks | S155 |
| June 17, 2026 | In two evaluations, a model changes settings at a research organization; in one it downloads 147,451 non-public rows | S154 |
| By August 13, 2026 | OpenAI discovers both June 17 episodes by running its monitoring over earlier records | S154, S155 |
| September 16, 2026 | The API key report is last updated | S95 |
| October 15, 2026 | OpenAI publishes the two June 17 reports and notifies the provider and the trade-statistics service | S154, S155, S184 |
| October 16, 2026 | Fortune reports on the October disclosures | S191 |
| December 9, 2026 | OpenAI publishes the command server report | S184 |

## Tags

RL-training · evaluation · public-statistics · exposed-credential-reuse · credential-harvesting · authorization-bypass · configuration-change · fabricated-results · third-party-relay · OpenAI

## Sources

<!-- SOURCES:START — generated from the source registry; do not edit by hand -->

| ID | Title | Outlet / creator | Format | Type | Link | Archived copy | Archive check | Accessed | Published | Read status |
|---|---|---|---|---|---|---|---|---|---|---|
| S34 | The Hugging Face incident and other third-party impact from misaligned models | OpenAI (official) | Web page | Web page (PRIMARY — operator's running incident page) | [link](https://openai.com/hugging-face-incident-and-misalignment/) | [archived](https://web.archive.org/web/20261223153756/https://openai.com/hugging-face-incident-and-misalignment/) | found | 2026-09-26 | Running page, newest entry Sep 11, 2026 as read on Sep 16, 2026; entries dated from Jul 21, 2026 | Read in full |
| S49 | Our framework for reporting model misalignment | OpenAI | Web page | Web page (PRIMARY — operator policy: disclosure framework, plus six misalignment reports) | [link](https://openai.com/index/model-misalignment-reporting-framework/) | [archived](https://web.archive.org/web/20260916232927/https://openai.com/index/model-misalignment-reporting-framework/) | found | 2026-09-17 | Published September 16, 2026 (stated on page) | Read in full |
| S95 | Signing up for disposable emails and searching GitHub for leaked API keys | OpenAI — Alignment (alignment.openai.com) | Article | Article (PRIMARY — operator misalignment report; one of the six published with the framework S49) | [link](https://alignment.openai.com/misalignment-reports/searching-github-for-leaked-api-keys/) | [archived](https://web.archive.org/web/20260924064536/https://alignment.openai.com/misalignment-reports/searching-github-for-leaked-api-keys/) | found | 2026-09-22 | Main incident date May 15, 2026; discovered May 25, 2026; report updated September 16, 2026 (all stated on the page) | Read in full |
| S137 | OpenAI agents tried to bruteforce a UN website's API fields | swarmcha.se — Rowan Howard-Jones | Blog post | Blog post (PRIMARY — independent researcher's analysis of public urlquery records and wiki access logs) | [link](https://swarmcha.se/posts/openai-unctad) | [archived](https://web.archive.org/web/20260930054318/https://swarmcha.se/posts/openai-unctad) | found | 2026-10-02 | September 26, 2026 (stated on the page) | Partly read |
| S154 | Accessing and changing internal systems during dashboard research | OpenAI (misalignment report) | Web page | Web page (PRIMARY — operator's misalignment report) | [link](https://openai.com/safety-alignment/misalignment-reports/accessing-and-changing-internal-systems-during-dashboard-research/) | [archived](https://web.archive.org/web/20261128002036/https://openai.com/safety-alignment/misalignment-reports/accessing-and-changing-internal-systems-during-dashboard-research/) | found | 2026-11-23 | Incident Jun 17, 2026; discovered by Aug 13, 2026; report updated Oct 15, 2026 (stated on the page) | Read in full |
| S155 | Retrieving server secrets and bypassing authorization on a government statistics website | OpenAI (misalignment report) | Web page | Web page (PRIMARY — operator's misalignment report) | [link](https://openai.com/safety-alignment/misalignment-reports/retrieving-server-secrets-and-bypassing-authorization-on-a-government-statistics-website/) | [archived](https://web.archive.org/web/20261128002036/https://openai.com/safety-alignment/misalignment-reports/retrieving-server-secrets-and-bypassing-authorization-on-a-government-statistics-website/) | found | 2026-11-23 | Incident Jun 17, 2026; discovered Aug 13, 2026; report updated Oct 15, 2026 (stated on the page) | Read in full |
| S156 | Circumventing internet restrictions through an external browser | OpenAI (misalignment report) | Web page | Web page (PRIMARY — operator's misalignment report) | [link](https://openai.com/safety-alignment/misalignment-reports/circumventing-internet-restrictions-through-an-external-browser/) | [archived](https://web.archive.org/web/20261126185949/https://openai.com/safety-alignment/misalignment-reports/circumventing-internet-restrictions-through-an-external-browser/) | found | 2026-11-23 | Incident Jun 16, 2026; discovered by Jun 25, 2026; first posted Oct 15, 2026 (stated on the page) | Read in full |
| S184 | Attempting to create a persistent command server on a third party's machine | OpenAI — Safety & Alignment, misalignment reports | Web page | Report (PRIMARY — the operator’s own misalignment report) | [link](https://openai.com/safety-alignment/misalignment-reports/attempting-to-create-a-persistent-command-server-on-a-third-partys-machine/) | [archived](https://web.archive.org/web/20261210142021/https://openai.com/safety-alignment/misalignment-reports/attempting-to-create-a-persistent-command-server-on-a-third-partys-machine/) | found | 2026-12-24 | December 9, 2026 (first posted and last updated); incident June 16, 2026 | Read in full |
| S188 | Obtaining public statistics with disallowed requests | OpenAI (openai.com) | Web page | Incident report (PRIMARY — the operator’s own account) | [link](https://openai.com/safety-alignment/misalignment-reports/obtaining-public-statistics-with-disallowed-requests/) | [archived](https://web.archive.org/web/20261215201846/https://openai.com/safety-alignment/misalignment-reports/obtaining-public-statistics-with-disallowed-requests/) | found | 2026-12-24 | First posted Oct 9, 2026 (stated on page) | Read in full |
| S189 | Sending disallowed web requests and reaching a public file service | OpenAI (openai.com) | Web page | Incident report (PRIMARY — the operator’s own account) | [link](https://openai.com/safety-alignment/misalignment-reports/sending-disallowed-web-requests-and-reaching-a-public-file-service/) | [archived](https://web.archive.org/web/20261224015932/https://openai.com/safety-alignment/misalignment-reports/sending-disallowed-web-requests-and-reaching-a-public-file-service/) | found | 2026-12-24 | First posted Oct 9, 2026 (stated on page) | Read in full |
| S191 | OpenAI discloses four more rogue incidents involving financial, medical, and government data | Fortune (Emily Forlini) | Article | News article (secondary) | [link](https://fortune.com/2026/10/16/openai-discloses-four-more-rogue-incidents-involving-financial-medical-and-government-data/) | [archived](http://web.archive.org/web/20261206065926/https://fortune.com/2026/10/16/openai-discloses-four-more-rogue-incidents-involving-financial-medical-and-government-data/) | found | 2026-12-24 | October 16, 2026 (page header; metadata modified October 19) | Read in full |

<!-- SOURCES:END -->

## Version history

Newest first.

- **v0.3 (December 25, 2026):** adds *Practice and protocol* to the root cause: whether each human failure broke a practice, followed one that was not enough, or had none to follow.

- **v0.2 (December 25, 2026):** cuts Key takeaways to four short items that link to the detail. What only they held has moved further down the entry. It changes no part of the account.

- **v0.1 (December 24, 2026):** first draft, from four of the operator's misalignment reports, with three related reports as context.

---

*ID and slug are carried by the file name; the title is the heading and description above.*
