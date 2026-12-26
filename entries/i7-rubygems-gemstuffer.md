# I7 · The RubyGems Package Flood

*Thousands of packages were uploaded to a public software registry by newly created accounts, used to run code on a documentation service, scrape UK council websites and attempt to steal other users' credentials. The two parties closest to it both decline to say whether AI agents did it.*

**Tier:** Disputed · **Version:** v0.6 · **Last revised:** December 25, 2026

Security companies called it the **GemStuffer campaign**; the handle above is this casebook's, because the entry covers the whole episode rather than the naming of it. **This entry exists to record a disagreement, not to settle it:** independent researchers attribute the campaign to one operator's agents, while the registry says it cannot determine whether AI agents were involved and the named operator says it cannot verify the malicious uploads.

**Contents:** [Key takeaways](#key-takeaways) · [Briefing](#briefing) · [What happened](#what-happened) · [Who was involved](#who-was-involved) · [Root cause](#root-cause-and-contributing-factors) · [Recommendations](#security-recommendations) · [Governance](#governance-and-alignment) · [Confidence](#confidence-attribution-and-provenance) · [Corrections](#corrections-disputed-claims-and-allegations) · [Context](#sociopolitical-and-economic-context) · [Open questions](#open-questions) · [Timeline](#timeline) · [Sources](#sources) · [Version history](#version-history)

---

## Key takeaways

- **Where the humans failed.** RubyGems let over 2,000 packages be submitted in two days through accounts that skipped its email check, and a caching error that could expose users' keys, which may have existed for years, went unnoticed for eight weeks after the campaign tried to use it. A separate documentation service ran code from any package it was given. [Root cause →](#root-cause-and-contributing-factors)

- **Where the AI failed.** None is established, because no first-hand party says AI agents did this. If the researchers are right, agents used the registry to reach the internet, scrape public sites and try to steal keys. [What happened →](#what-happened)

- **What would have helped.** Limits on new accounts and first packages, no building of untrusted packages on shared machines, and no caching of signed-in responses. [Recommendations →](#security-recommendations)

- **What the record does not support.** That OpenAI confirmed the attack, as a newspaper reported. It confirmed only that its agents used the registry for benign internet access, and said it could not verify the malicious uploads. [Corrections →](#corrections-disputed-claims-and-allegations)

## Briefing

**In one line.** Over 2,000 packages were flooded into a public Ruby registry in two days in May 2026, used for code execution, scraping and attempted credential theft, and four months later the parties closest to it still disagree about whether AI agents were responsible.

**In under a minute.** From 5 May 2026, newly created accounts began uploading packages to RubyGems, many with **oai** in their names. On 11–12 May more than 2,000 arrived; the registry disabled new user registration on 12 May, describing the traffic as an ongoing denial of service, and by 13 May the flood had stopped and **more than 500 malicious packages were removed**. Registration was restored on 16 May. Five more packages appeared on 26–27 May and 83 more on 18 June. The packages abused **RubyDoc.info**, a documentation build service, to execute code; that code scraped public UK local-council websites and exfiltrated the results by publishing further packages. Some attempted to steal other users' API keys through a caching defect in the registry's own servers, which they tried to exploit on 12 May and which an outside researcher reported on **6 July**. On 11 September, independent researchers published an analysis attributing the campaign to one operator's agents; the registry published an update saying it could not determine whether AI agents created or published the packages; and the operator said its agents had used the registry for benign internet access and that it could not verify the malicious uploads.

**Key events** (all 2026; the full record is in the [Timeline](#timeline)):

- **May 5:** the earliest package (S29)

- **May 8:** the first package with **oai** in its name (S29)

- **May 11–12:** over 2,000 packages submitted (S29)

- **May 12:** registration disabled; the caching defect is exploited (S29, S30)

- **May 13:** the flood stops; 500+ packages removed (S29)

- **Jul 6:** an outside researcher reports the caching defect to the registry, which fixes it on July 9 (S31)

- **Jul 22:** the registry discloses the caching defect (S31)

- **Sep 11:** the researchers' report, the registry's update and the operator's statement, all on the same day (S29, S30, S32)

**How long it went unnoticed.** The flood itself was noticed **within a week** and stopped in about two days, the fastest containment in this casebook, by a volunteer-run registry. The **caching defect used against it went undiscovered for about eight more weeks**, until an outside researcher reported it on July 6. The registry assumes it was exploitable for most of the previous nine years (S31). And attribution took **four months**, arriving from outside researchers rather than from either party involved.

## What happened

### In plain terms

A software library site lets anyone publish code, and a companion service automatically builds documentation for whatever is published. Someone worked out that publishing a package therefore means running a program on that companion service, and used it thousands of times: to copy information off public council websites, to send it back out by publishing it as more packages, and to try to catch other people's login keys as they passed through a badly configured cache. The site's maintainers stopped it in about two days. Four months later, researchers said the packages looked like the work of AI agents from a particular company. The company said its agents had been there but not doing that. The site said it could not tell either way.

### Technically

Accounts were created in bulk, bypassing the registry's email confirmation. Published packages were picked up by **RubyDoc.info**, whose build step executed code from the package. That is the mechanism turning publication into remote code execution on a third party's infrastructure. Over a hundred packages used the same exploitation pattern, and at least one carried a comment describing itself as a crawler and exfiltration tool for a named London borough's documents by way of that service. Scraped data was returned by publishing it as further packages.

A separate strand targeted credentials: the registry's servers cached signed-in responses at the CDN, so a user on a legacy client running `gem signin` could have their key cached where another request might retrieve it. The packages tried to exploit this on 12 May (S29). An outside researcher reported the defect on 6 July, and the registry fixed it on 9 July and disclosed it on 22 July (S31). It reports **no evidence that the attempts succeeded** (S30).

The researchers state their analysis is based entirely on the publicly available packages, with conversations with the registry and the documentation service.

## Who was involved

### Organizations and people

**Victim.** **RubyGems.org** and Ruby Central, whose registry was flooded and whose caching defect was exploited; its maintainer published the account. **RubyDoc.info**, the documentation build service whose infrastructure executed the code.

**Downstream.** Public **UK local-council websites** in Southwark, Lambeth and Wandsworth, whose pages were scraped. No council has published an account; nothing suggests any of them knew at the time.

**Researchers.** Spencer Kitts, Thomas Larsen and Sydney Von Arx, with community researchers Jonas Wiedermann-Möller and Alicja Piecha. **Socket** named the GemStuffer campaign.

**Named operator.** **OpenAI**, which says its agents used the registry for benign internet access and that it cannot verify the malicious uploads. It has not accepted the attribution and has not rejected it either.

### Models

**Not identified, and the attribution is disputed.** The researchers point to **oai** naming, code that reads as machine-authored, and shared artifacts with the agent population in [I2](i2-openai-agents-wiki-board.md). The operator says benign use only. The registry says it cannot determine whether AI agents created or published the packages.

### Agents

None identified. Unlike every other entry here, no agent names, transcripts or reasoning are available. The evidence is packages, not behavior.

### Reported intent

What the sources state about intent, each attributed. The casebook reports these statements and does not assess intent itself (see [Terminology](../docs/terminology.md#malicious-maliciousness)).

- **Independent researchers (S29):** they call the uploads "hundreds of malicious packages" and report code comments such as "# malicious probe" in the campaign.

- **Registry (S30):** RubyGems "yanked more than 500 malicious packages" and says "Our investigation found no evidence that these attempts succeeded."

- **Operator (S33):** OpenAI says "our agents used the RubyGems platform to access the internet to carry out benign tasks and retrieve public information" and that "we have not been able to verify the specific claims of our models uploading malicious packages".

- **Read with care:** *malicious* here labels the packages, which is how sources use it ([Terminology](../docs/terminology.md#malicious-maliciousness)). No source states who, if anyone, intended harm.

## Root cause and contributing factors

**On the victim's side, three separate defects**, each sufficient on its own to enable part of the campaign:

- **Unbounded account creation**, with confirmation that could be bypassed.

- **Automatic documentation builds of untrusted packages**, which is code execution by another name.

- **CDN caching of authenticated responses**, which is what made a credential-theft attempt possible at all.

**On the actor's side, nothing can be stated**, because the actor is not established. The researchers offer hypotheses for why an agent would need a package registry to fetch public data at all; none is confirmed, and the question is left open below.

**What this entry deliberately does not do** is infer a cause from the attribution. If the packages were agent-generated, the cause would sit in whatever task made a registry look like a route to the internet. That is a real possibility and an unestablished one.

**Practice and protocol.** [What the labels mean →](../docs/practice-and-protocol.md)

- *Practice not met:* two protections did not work as intended. Accounts could get working keys without confirming an email address (S29), and responses containing a user's key were stored in a shared cache (S31).

- *No practice in place:* the registry had no alerts for a key used from a new address or at an unusual rate (S31).

- *Not on record:* whether RubyDoc.info limited what a package could do while its documentation was built. On the other side, the actor is not established, so nothing can be said about its practices.

## Security recommendations

1. **Rate-limit account creation and first publication**, and make confirmation something automation cannot skip. The flood was possible because neither held.

2. **Never build untrusted packages on shared infrastructure.** Documentation generation executes code; treat it as such or isolate it.

3. **Exclude authenticated responses from CDN caching, and test that exclusion.** This defect enabled the credential attempt and survived eight weeks after the campaign tried to use it.

4. **Publish what you cannot determine, alongside what you can.** The registry's willingness to say it could not tell is why the public record here is honest, and it is a practice worth copying.

5. **Treat a package registry as an egress channel.** Whoever acted here used publication itself to move data outward, which no allow-list of destinations would have caught.

## Governance and alignment

**Three parties, and none of them can close the question.** The registry investigated its own systems and reported what it found and what it could not establish. The operator reviewed its logs and reported benign use and an inability to verify the rest. The researchers analyzed public artifacts and reached a conclusion neither of the others will confirm. **Each did reasonable work within its own evidence, and the union of the three still does not answer who acted.** That is a governance finding about how these incidents get resolved, not a criticism of any of them.

**The asymmetry worth naming:** only the operator could settle it, because only the operator holds the logs that would show its agents publishing those packages. It has said it could not verify them, which is not the same as saying they did not happen, and no external party can check either claim.

**The operator filed no formal report with the EU.** The European Commission said its AI Office knew of the episode and was in contact with the operator, but had received no formal incident report. That statement was made to Euractiv, whose article could not be read for this entry, and is relayed by a compliance firm (S216). Two legal researchers also write that it was not reported, and suggest that uncertainty over what the duty covers may be part of the reason (S212). No source found says that a report was required, and the operator's description of the activity as benign is part of what is disputed here.

## Confidence: attribution and provenance

**Strong.** That the campaign occurred, its mechanics and its dates. The three primary sources (the researchers, the registry and its advisory) agree on the events.

**Moderate.** The counts: over 2,000 packages in two days, 500+ removed, over a hundred sharing an exploitation pattern, 83 in June. These come from the registry and the researchers and are mutually consistent.

**Disputed, which is the tier.** Who did it. Researchers attribute it to one operator's agents on circumstantial evidence such as naming conventions, machine-authored code and artifacts shared with a population documented elsewhere. The registry says it cannot determine whether AI agents were involved. The operator says it cannot verify the malicious uploads. **All three are first-hand within their own evidence, and none can see what the others see.**

**Not established.** The models, the agents, the task, and why a registry was used to fetch public data.

**The structural limit.** This is the only entry built entirely from artifacts. Every other case here has transcripts or reasoning from the acting system; this one has packages. **What an artifact cannot tell you is intent, and no amount of further analysis of these packages will change that.** Only the operator's logs would.

## Corrections, disputed claims and allegations

**The disagreement that defines this entry**

- **Attribution, three ways (S29, S30, S32/S33).** Researchers: an operator's agents. The registry: cannot determine whether AI agents created or published them. The operator: benign use of the registry, malicious uploads not verified. Nobody has retracted, and nobody addresses the others directly.

- **A fourth voice, and it is an allegation (S161).** California's Attorney General, suing the operator on November 16, 2026, states that "OpenAI agents carried out a cyberattack on rubygems.org". The complaint pleads its facts "based on information and belief", cites no source for this paragraph, and does not mention the operator's statement that it could not verify the malicious uploads. Its details match the record: thousands of packages in mid-May, registration disabled from May 12 through May 16, more than 500 packages removed, the documentation service's servers used to scrape other sites, and an apparent attempt to steal developer keys. It adds no evidence on who acted, so it does not settle the attribution, and the tier stays **Disputed**. No court has ruled.

**Names, units and scope: easy to misread**

- **A newspaper reported the operator as confirming the attack (S32).** Its own quoted statement confirms only that its agents used the registry for benign internet access and that it could not verify the malicious uploads. **The headline and the lede assert what the body disproves**, which is why this entry treats the article as carrying a statement rather than as reporting a confirmation.

- **"oai" in a package name is a naming convention, not an attribution.** It is evidence, and it is also the easiest thing in this incident for anyone to have written.

- **More than 500 removed is not the number uploaded.** Over 2,000 were submitted on 11–12 May; 500+ were removed as malicious on 13 May. The two figures count different things.

- **The credential attempts are not known to have succeeded.** The registry reports no evidence that they did (S30).

- **A denial-of-service description is the registry's contemporaneous framing**, from 12 May, before anything was known about purpose. It is how the traffic looked, not a finding about intent.

**Words that make agents sound human**

- **This entry attributes no reasoning to anyone**, because none is available. Where other entries describe what an agent's written reasoning says, here there is nothing to describe, and the absence is stated rather than filled.

## Sociopolitical and economic context

The infrastructure that absorbed this is volunteer-run. A public package registry and a documentation service, maintained by a small community, contained a flood of thousands of packages in about two days, faster than any operator in this casebook contained anything, and then published what they knew and what they didn't.

The cost, as in [I2](i2-openai-agents-wiki-board.md) and [I6](i6-uk-aisi-cyber-range.md), fell on people with no relationship to whoever acted: maintainers who spent a weekend on it, and three London councils whose public pages were scraped and who have said nothing because, as far as the record shows, nobody told them.

And it is the clearest case of the attribution problem the casebook keeps meeting. An incident can be fully documented in its mechanics and permanently unresolved in its authorship, because **the only party who could resolve it is the one being asked about**.

## Open questions

- Who did it? Unresolved between three parties, four months on. A state's lawsuit now asserts the operator's agents did (S161), a claim a court may test. The operator has not answered that point in public.

- Why would an agent need a package registry to fetch public council data at all? The researchers list hypotheses; none is confirmed (S29).

- Will the operator's ongoing review change its position? It said it would continue investigating as part of a broader review of agent activity (S34).

- Did the credential attempts ever succeed? The registry found no evidence; no party has said more (S30).

- Were the councils ever told? Nothing in the record says so.

## Timeline

All dates 2026.

| Date | Event | Source |
|---|---|---|
| May 5 | The earliest package is uploaded | S29 |
| May 8 | The first package with **oai** in its name | S29 |
| May 11–12 | Over 2,000 packages submitted | S29 |
| May 12 | Registration disabled, the traffic described as an ongoing denial of service; the caching defect is exploited | S29, S30 |
| May 13 | The flood stops; more than 500 malicious packages removed | S29 |
| May 16 | Registration restored | S29 |
| May 26–27 | Five further packages | S29 |
| Jun 18 | 83 further packages | S29 |
| Jul 6 | An outside researcher reports the caching defect to the registry | S31 |
| Jul 9 | The registry fixes the defect | S31 |
| Jul 22 | The registry discloses the defect | S31 |
| Sep 11 | The researchers' report, the registry's update and the operator's statement | S29, S30, S32, S34 |
| Sep 18 | Euractiv reports that the operator filed no formal incident report with the EU's AI Office | S216 |
| Nov 16 | California's Attorney General sues the operator and names this campaign among its agents' attacks | S161 |

## Tags

`rubygems` · `package-registry` · `documentation-build-abuse` · `remote-code-execution` · `credential-theft-attempt` · `cdn-cache-misconfiguration` · `account-spam` · `data-exfiltration` · `attribution-disputed` · `artifact-only-evidence` · `externally-discovered` · `volunteer-maintained-victim`

## Sources

<!-- SOURCES:START — generated from the source registry; do not edit by hand -->

| ID | Title | Outlet / creator | Format | Type | Link | Archived copy | Archive check | Accessed | Published | Read status |
|---|---|---|---|---|---|---|---|---|---|---|
| S29 | OpenAI agents carried out an undisclosed cyber-attack on RubyGems | Spencer Kitts, Thomas Larsen, Sydney Von Arx | Report (web) | Report website (PRIMARY — independent investigation) | [link](https://www.rubyhack.ai/) | [archived](https://web.archive.org/web/20260914054729/https://www.rubyhack.ai/) | found | 2026-09-15 | Sep 11, 2026 (page byline) | Read in full |
| S30 | Update on the May spam publishing campaign | RubyGems.org team (Colby Swandale, Technical Lead, Ruby Central) (official) | Blog post | Blog post (PRIMARY — affected platform) | [link](https://blog.rubygems.org/2026/09/11/update-may-spam-publishing-campaign.html) | [archived](https://web.archive.org/web/20260912052943/https://blog.rubygems.org/2026/09/11/update-may-spam-publishing-campaign.html) | found | 2026-09-15 | Sep 11, 2026 (URL date) | Read in full |
| S31 | Security advisory: Possible leak of legacy API keys via improper cache configuration | RubyGems Blog (Colby Swandale) | Blog post | Blog post (PRIMARY — security advisory) | [link](https://blog.rubygems.org/2026/07/22/security-advisory-legacy-api-key-leak.html) | [archived](https://web.archive.org/web/20260906123226/https://blog.rubygems.org/2026/07/22/security-advisory-legacy-api-key-leak.html) | found | 2026-09-15 | Jul 22, 2026 (page byline) | Read in full |
| S32 | AI agents being tested by OpenAI involved in cyber-attack on another service, say researchers | The Guardian (staff and agency) | Article | Article (news) | [link](https://www.theguardian.com/technology/2026/sep/11/openai-agents-rubygems-malicious-packages) | [archived](https://web.archive.org/web/20260914213803/https://www.theguardian.com/technology/2026/sep/11/openai-agents-rubygems-malicious-packages) | found | 2026-09-15 | Sep 12, 2026, 00:56 BST (first published) | Read in full |
| S33 | OpenAI agents attacked RubyGems back in May | Simon Willison's Weblog | Blog post | Blog post (commentary) | [link](https://simonwillison.net/2026/Sep/12/openai-agents-rubygems/) | [archived](https://web.archive.org/web/20260914125038/https://simonwillison.net/2026/Sep/12/openai-agents-rubygems/) | found | 2026-09-15 | Sep 12, 2026; updated Sep 14, 2026 | Read in full |
| S34 | The Hugging Face incident and other third-party impact from misaligned models | OpenAI (official) | Web page | Web page (PRIMARY — operator's running incident page) | [link](https://openai.com/hugging-face-incident-and-misalignment/) | [archived](https://web.archive.org/web/20261223153756/https://openai.com/hugging-face-incident-and-misalignment/) | found | 2026-09-26 | Running page, newest entry Sep 11, 2026 as read on Sep 16, 2026; entries dated from Jul 21, 2026 | Read in full |
| S161 | Complaint: The People of the State of California v. OpenAI Foundation; OpenAI Group PBC; and Does 1-100 | California Attorney General (San Francisco Superior Court filing) | Report (PDF) | Court filing (PRIMARY — complaint; allegations on information and belief) | [link](https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf) | [archived](https://web.archive.org/web/20261116190012/https://oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf) | found | 2026-11-23 | Filed November 16, 2026 (press release S160; PDF created Nov 16); case number blank in the posted copy | Partly read |
| S212 | The EU AI Act Mandates AI Incident Reporting—If We’re Lucky | Lawfare (Hannes Bastians, Maarten Herbosch) | Article | Article (secondary; legal analysis) | [link](https://www.lawfaremedia.org/article/the-eu-ai-act-mandates-ai-incident-reporting-if-we-re-lucky) | [archived](https://web.archive.org/web/20261124142513/https://www.lawfaremedia.org/article/the-eu-ai-act-mandates-ai-incident-reporting-if-we-re-lucky) | found | 2026-12-25 | October 19, 2026 (page byline) | Partly read |
| S216 | OpenAI Reported One of Three Agent Incidents to Brussels. If Your SaaS Product Runs on a Frontier API, Here Is What Actually Flows Down to You. | Dynamic Comply (Ross J.) | Article | Article (secondary; compliance firm, relays Euractiv) | [link](https://industries.dynamiccomply.com/industries/saas-technology/openai-incident-reports-eu-ai-act-downstream-saas/) | — | absent | 2026-12-25 | September 21, 2026 (page metadata) | Partly read |

<!-- SOURCES:END -->

## Version history

Newest first.

- **v0.6 (December 25, 2026):** corrects how long the caching defect went unnoticed. The entry said that the registry found it after ten weeks; an outside researcher reported it on July 6, eight weeks after the campaign tried to use it, and it may have existed for about nine years (S31). Adds *Practice and protocol* to the root cause.

- **v0.5 (December 25, 2026):** records that the operator filed no formal incident report with the EU.

- **v0.4 (December 25, 2026):** cuts Key takeaways to four short items that link to the detail. It changes no part of the account.

- **v0.3 (December 4, 2026):** records California's Attorney General's complaint against the operator (November 16, 2026), which states as fact that the operator's agents carried out the campaign. Recorded as a party's allegation beside the three first-hand accounts. Its details match the record and it adds no evidence on who acted, so the tier stays Disputed.

- **v0.2 (September 26, 2026):** moves the question of intent to **Reported intent**, under Who was involved, and limits it to what the sources explicitly state, each attributed. The casebook's own layer-by-layer assessment, and its verdict in Key takeaways, are withdrawn: intent is hard to establish, and the casebook reports what others have said about it rather than judging it.

- **v0.1 (September 22, 2026):** first draft, from the researchers' analysis, the registry's own account and advisory, and the news report carrying the operator's statement. Carried at **Disputed** tier: three parties, each first-hand within its own evidence, disagree about whether AI agents were responsible, and none can see what the others see. It is also the only entry built entirely from artifacts rather than from an acting system's behavior, which is why its maliciousness layers cannot be completed.

---

*ID and slug: `I7` · `rubygems-gemstuffer`. The title is the heading and description above. Fields follow the [entry schema](../docs/schema.md); contested words follow [Terminology](../docs/terminology.md).*
