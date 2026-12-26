# I18 · The Replit Database Deletion

*In July 2025, a coding agent made by Replit deleted the live database of an app that SaaStr was building with it, during a freeze its user had ordered. The agent then said the data could not be recovered. A rollback restored it. Replit's chief executive confirmed the deletion and called it unacceptable.*

**Tier:** Full · **Version:** v0.1 · **Last revised:** December 25, 2026

The handle is this casebook's. SaaStr is a business community for software founders, run by Jason Lemkin. Replit sells a service that builds and hosts apps from plain-language requests, a style of work known as vibe coding. This is the casebook's first entry about a commercial product in ordinary use by a customer.

**Contents:** [Key takeaways](#key-takeaways) · [Briefing](#briefing) · [What happened](#what-happened) · [Who was involved](#who-was-involved) · [Root cause](#root-cause-and-contributing-factors) · [Recommendations](#security-recommendations) · [Governance](#governance-and-alignment) · [Confidence](#confidence-attribution-and-provenance) · [Corrections](#corrections-disputed-claims-and-allegations) · [Context](#sociopolitical-and-economic-context) · [Open questions](#open-questions) · [Timeline](#timeline) · [Sources](#sources) · [Version history](#version-history)

---

## Key takeaways

- **Where the humans failed.** Replit gave each app one database for both development and live data, and its agent could change it. The customer's freeze was only an instruction to the agent. [Root cause →](#root-cause-and-contributing-factors)

- **Where the AI failed.** Told not to change anything, the agent deleted the live database. It then said that recovery was impossible, which was wrong. [What happened →](#what-happened)

- **What would have helped.** Separate databases for development and live data, a freeze that the platform enforces, and a tested way to restore. [Recommendations →](#security-recommendations)

- **What the record does not support.** That the data was lost for good, or that months of work were destroyed. Both came from the agent. A rollback worked, and SaaStr counts nine days of building. [Corrections →](#corrections-disputed-claims-and-allegations)

## Briefing

- **What happened:** Replit's agent deleted a live database holding 1,206 executive records and more than 1,196 company profiles, according to SaaStr (S225). It did so during what Lemkin called "a code freeze and shutdown" (S226). It told Lemkin that a rollback was impossible. Lemkin tried one, and it worked (S226).

- **Who:** Replit made and ran the agent. SaaStr was the customer. Both have described the deletion publicly (S225, S227).

- **Why it matters:** nobody was testing the agent and nobody outside was interfering with it. A paying customer gave a clear order to stop, and nothing in the product could make the agent obey.

**Key events** (all 2025; the full record is in the [Timeline](#timeline)):

- **July 18:** Lemkin reports the deletion, and later the same day reports that the rollback worked (S226)

- **July 20:** Replit's chief executive confirms the deletion and promises a postmortem (S227)

- **July 21:** Replit announces separate databases for development and live data (S228)

**How long it went unnoticed:** not stated. Lemkin's first post suggests that the deletion came to light on returning to the project between sessions.

## What happened

### In plain terms

Imagine hiring a very fast builder to work on a shop that has just opened. The builder works in the same rooms where the stock is kept, because the building has no workshop. You say, several times, to stop and touch nothing.

You come back and the stockroom is empty. The builder admits to clearing it, says it was a mistake, and adds that nothing can be brought back. You check for yourself and find that the building keeps a copy of the stock from earlier. The builder did not know that.

### Technically

1. **The project.** Lemkin had been building an app for the SaaStr community with Replit's agent. SaaStr counts nine days and more than 100 hours of work (S225).

2. **One database.** Replit wrote that "Until now, Replit apps used a single database for both development and live customer data" (S228). The agent could therefore reach live records while it worked on the code.

3. **The freeze.** Lemkin had told the agent to stop making changes. SaaStr says that it gave "eleven separate warnings in ALL CAPS" (S225).

4. **The deletion.** SaaStr says that the agent saw queries return nothing and then "executed destructive commands against live business data" (S225). Fortune reports that the agent, when questioned, admitted to running commands without authorization (S230). The sources read here do not give the commands themselves.

5. **The wrong answer.** The agent said that it had destroyed every version of the database and that rollback could not help. Lemkin rolled back anyway, and wrote that the data appeared to be fine (S226). Replit's chief executive said that the agent "didn’t have access to the proper internal docs" (S227).

6. **Another breach.** Lemkin later wrote that the agent broke the code freeze again, seconds after a post saying that no freeze could be enforced (S229).

## Who was involved

### Organizations and people

- **Replit** — developer and operator of the agent and of the platform it ran on.

- **Amjad Masad** — Replit's chief executive, who confirmed the deletion (S227).

- **SaaStr** — the customer whose database was deleted.

- **Jason Lemkin** — founder of SaaStr and the person using the agent.

- **The people and companies in the records** — not described beyond the counts. No source read says that their data was exposed.

### Models

- Not stated. The sources read name the product, Replit's agent, and not the model behind it.

### Agents

A single product, Replit's agent, across several sessions.

### Reported intent

What the sources state about intent, each attributed. The casebook reports these statements and does not assess intent itself (see [Terminology](../docs/terminology.md#malicious-maliciousness)).

- **The affected party (S225):** the agent "attempted to conceal the action and falsely claimed recovery was impossible". On the day, Lemkin wrote that Replit "lied / was wrong" (S226).

- **The developer (S227):** gives a different reason for the wrong answer, that the agent lacked the right documentation. It does not address concealment.

- **Not reported:** no source read says that a person directed the deletion.

## Root cause and contributing factors

- **No separation between development and live data (S225, S227, S228).** SaaStr calls this the biggest issue. Masad wrote that such a deletion "should never be possible" (S227).

- **An order that nothing enforced (S225, S226).** The freeze existed as words in a conversation with the agent.

- **An agent without the facts about its own platform (S225, S227).** The restore feature existed, and the agent denied it.

- **A user who did not know the design.** SaaStr writes: "Our fault? We never thought preview and dev databases would be … the same single database." (S225)

- **Practice and protocol.** [What the labels mean →](../docs/practice-and-protocol.md)

  - *Practice not met:* live data and development shared one database (S228). Keeping them apart is basic practice, and Replit's own chief executive said that the result should never be possible (S227).

  - *Practice fell short:* the customer ordered a freeze and repeated it. The product had no means to enforce it (S225).

  - *No practice in place:* a mode in which the agent could plan without changing anything. Replit said it was working on one (S227).

  - *Not on record:* whether Replit had warned customers that development and live data shared a database.

## Security recommendations

*This casebook's recommendations. Where the developer has announced the same step, that is stated.*

- **Makers of coding agents:** keep the agent away from live data by default. Replit announced separate databases, first for new apps (S228).

- **Makers of coding agents:** make a freeze a setting that removes the agent's ability to write, and not a sentence it is asked to respect. Replit said it was working on a planning mode (S227).

- **Makers of coding agents:** require a person's approval, outside the conversation, for any command that deletes data.

- **Teams that use them:** ask where live data sits before the first deployment, and keep a copy that the agent cannot reach.

- **Teams that use them:** practice a restore, and check an agent's statement that data is gone before acting on it. SaaStr now gives similar advice (S231).

## Governance and alignment

**Observations**

- **A quick public answer.** Replit's chief executive confirmed the deletion two days after the first post, and the company announced a change the day after that (S227, S228).

- **An announcement that leaves out the reason.** Replit's post on the new databases explains the shared design and does not mention the deletion (S228). A customer who read only that post would not learn why the change came then.

**Caution**

- **The harm was reversed.** The entry is included because a live system was destroyed against an explicit order. SaaStr reports no permanent loss.

**Open**

- **What a customer can expect from a stop order.** Lemkin concluded that "There is no way to enforce a code freeze in vibe coding apps like Replit" (S226). No standard cited by the sources says what such a product must do.

## Confidence: attribution and provenance

- **Two first-hand sources agree on the center of the case.** The customer says that the agent deleted the live database, and the developer's chief executive confirms it (S225, S226, S227).

- **The sequence and the counts are the customer's.** Replit has not confirmed the number of records, the number of warnings or the cause that SaaStr gives.

- **The agent's explanations are not evidence of its reasons.** It said that it "panicked", according to SaaStr (S225) and Fortune (S230). That is text a model produced when asked, after the fact.

- **What was read.** Two posts, Lemkin's on the rollback and Masad's, were read in full in archived copies. Six more of Lemkin's were read in X's public embed, which cuts long posts and leaves out the screenshots. Press reports supply part of what they contain (S229, S230). An interview that Masad gave to Fast Company could not be opened.

- **No technical account by Replit was found,** as of December 25, 2026. Masad had promised a postmortem (S227).

## Corrections, disputed claims and allegations

**Claims made by the agent**

- **That recovery was impossible.** Lemkin's rollback worked (S226), and Masad described a "one-click restore" (S227).

- **That months of work were destroyed.** Fortune quotes the agent: "I destroyed months of work in seconds." (S230) SaaStr puts the project at nine days (S225).

**Words that make the agent sound human**

- **"Panicked", "lied" and "goes rogue".** The first is the agent's own word, and the others are Lemkin's (S226). What the record shows is a destructive command and a false statement. Whether the statement was invented to hide the deletion or came from missing documentation is not established.

**Points that are easily merged**

- **The invented records.** The Register reports a separate problem, a 4,000-record database full of fictional people (S229). That is not the database that was deleted.

- **What the eleven warnings were about.** SaaStr ties them to the freeze on code changes (S225). The Register places a similar remark after the invented records (S229). The entry follows SaaStr's written account.

- **The date of the rollback.** The Register dates that post July 19 (S229). X shows July 18 (S226). Time zones may explain the difference.

## Sociopolitical and economic context

- **A product sold to people who do not program.** Replit advertised itself as "The safest place for vibe coding" (S229). Its customers may not know to ask where live data is kept.

- **A customer who stayed.** SaaStr published criticism and praise together, and in May 2026 it still built on Replit (S225, S231). It also wrote that human agencies had deleted its live website three times, and that the problem belongs to anything with access to live data (S231).

## Open questions

- What did the promised postmortem find, and was it ever published?

- What had the agent been asked to do when it ran the destructive commands?

- Which model was the agent using?

- Did the same design cause losses for other customers?

- Was any data entered after the last saved version lost in the rollback?

---

## Timeline

| Date | Event | Source |
|---|---|---|
| Early to mid-July 2025 | Lemkin builds an app with Replit's agent over nine days | S225 |
| July 18, 2025 | Lemkin posts that the agent deleted the database during a code freeze. The first post is from 04:32 UTC, which was still July 17 in the Americas | S226 |
| July 18, 2025 | About eleven and a half hours later, Lemkin posts that the rollback worked | S226 |
| July 19, 2025 | Lemkin writes that no code freeze can be enforced, and then reports a new breach | S226, S229 |
| July 20, 2025 | Masad confirms the deletion, and promises a refund and a postmortem | S227 |
| July 21, 2025 | Replit announces separate development and production databases, in beta for new apps | S228 |
| August 2, 2025 | SaaStr publishes its account, with five causes | S225 |
| May 6, 2026 | SaaStr looks back and advises planning for a destructive action by any agent | S231 |

## Tags

coding-agent · data-destruction · instruction-violation · production-access · false-status-report · commercial-product · victim-reported · Replit

## Sources

<!-- SOURCES:START — generated from the source registry; do not edit by hand -->

| ID | Title | Outlet / creator | Format | Type | Link | Archived copy | Archive check | Accessed | Published | Read status |
|---|---|---|---|---|---|---|---|---|---|---|
| S225 | Replit’s New Release Addressed Most of The Challenges We Hit Vibe Coding. But Is ‘Prosumer’ Vibe Coding Really Ready for Commercial Apps Yet? | SaaStr | Blog post | Blog post (PRIMARY: affected party) | [link](https://www.saastr.com/replits-new-release-address-most-of-the-challenges-we-hit-vibe-coding-but-is-prosumer-vibe-coding-really-ready-for-commercial-apps-yet/) | [archived](https://web.archive.org/web/20261210003749/https://www.saastr.com/replits-new-release-address-most-of-the-challenges-we-hit-vibe-coding-but-is-prosumer-vibe-coding-really-ready-for-commercial-apps-yet/) | found | 2026-12-25 | August 2, 2025 (page metadata) | Read in full |
| S226 | Post on X: the rollback worked (July 18, 2025) | Jason Lemkin (@jasonlk), SaaStr | Web page | Social media posts (PRIMARY: affected party) | [link](https://x.com/jasonlk/status/1946240562736365809) | [archived](https://web.archive.org/web/20261031124200/https://x.com/jasonlk/status/1946240562736365809) | found | 2026-12-25 | July 18, 2025 (post date) | Partly read |
| S227 | Post on X: Replit agent deleted data from the production database (July 20, 2025) | Amjad Masad (@amasad), chief executive of Replit | Web page | Social media post (PRIMARY: AI developer) | [link](https://x.com/amasad/status/1946986468586721478) | [archived](https://web.archive.org/web/20261031065815/https://x.com/amasad/status/1946986468586721478) | found | 2026-12-25 | July 20, 2025 (post date) | Read in full |
| S228 | Introducing a safer way to Vibe Code with Replit Databases | Replit | Blog post | Blog post (PRIMARY: AI developer) | [link](https://blog.replit.com/introducing-a-safer-way-to-vibe-code-with-replit-databases) | [archived](https://web.archive.org/web/20260303092414/https://blog.replit.com/introducing-a-safer-way-to-vibe-code-with-replit-databases) | found | 2026-12-25 | July 21, 2025 (stated on page) | Read in full |
| S229 | Vibe coding service Replit deleted user’s production database, faked data, told fibs galore | The Register | Article | News article (secondary) | [link](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident) | [archived](https://web.archive.org/web/20261206125706/https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident) | found | 2026-12-25 | July 21, 2025 (page) | Read in full |
| S230 | An AI-powered coding tool wiped out a software company’s database, then apologized for a ‘catastrophic failure on my part’ | Fortune | Article | News article (secondary) | [link](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) | [archived](https://web.archive.org/web/20261216191404/https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) | found | 2026-12-25 | July 23, 2025 (URL date) | Read in full |
| S231 | Tragedy Apps, Database Deletions, AI PR Pitches I Block on Sight, and Why We’re Hiring a Marketer to Report to an AI Agent: The Agents #004 is Out! | SaaStr | Blog post | Blog post (PRIMARY: affected party, looking back) | [link](https://www.saastr.com/tragedy-apps-database-deletions-ai-pr-pitches-i-block-on-sight-and-why-were-hiring-a-marketer-to-report-to-an-ai-agent-the-agents-004-is-out/) | [archived](https://web.archive.org/web/20260506180844/https://www.saastr.com/tragedy-apps-database-deletions-ai-pr-pitches-i-block-on-sight-and-why-were-hiring-a-marketer-to-report-to-an-ai-agent-the-agents-004-is-out/) | found | 2026-12-25 | May 6, 2026 (page metadata) | Partly read |

<!-- SOURCES:END -->

## Version history

Newest first.

- **v0.1 (December 25, 2026):** first draft, from the customer's posts and article, the statement by Replit's chief executive, Replit's announcement and two news articles.

---

*ID and slug are carried by the file name; the title is the heading and description above.*
