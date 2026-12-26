# I19 · The Cline Issue-Title Injection

*In January 2026, someone hid an instruction in the title of a public issue, aimed at the AI agent that sorted issues for Cline, a coding tool. Three weeks later a tampered version of Cline's package was published with a compromised token. Outside researchers connect the two. Cline describes the weakness and has not said that this is how the token was taken.*

**Tier:** Provisional · **Version:** v0.1 · **Last revised:** December 25, 2026

Adnan Khan, who found the weakness, calls it *Clinejection* (S232). The handle here is this casebook's, and it names only what the public record shows directly. **The entry is Provisional because the deciding step is inferred.** No published log shows the agent carrying out the instruction, and Cline has not confirmed that it did.

**Contents:** [Key takeaways](#key-takeaways) · [Briefing](#briefing) · [What happened](#what-happened) · [Who was involved](#who-was-involved) · [Root cause](#root-cause-and-contributing-factors) · [Recommendations](#security-recommendations) · [Governance](#governance-and-alignment) · [Confidence](#confidence-attribution-and-provenance) · [Corrections](#corrections-disputed-claims-and-allegations) · [Context](#sociopolitical-and-economic-context) · [Open questions](#open-questions) · [Timeline](#timeline) · [Sources](#sources) · [Version history](#version-history)

---

## Key takeaways

- **Where the humans failed.** Cline let an agent with command access read text from any stranger. It left a private warning unanswered for 39 days, then deleted the wrong token. [Root cause →](#root-cause-and-contributing-factors)

- **Where the AI failed.** In a researcher's tests, the same setup followed instructions hidden in an issue title every time. Whether it did so in Cline's own project is likely and unconfirmed. [What happened →](#what-happened)

- **What would have helped.** An agent that can read and not run commands, releases kept apart from everything else, and proof that a revoked token is dead. [Recommendations →](#security-recommendations)

- **What the record does not support.** That 4,000 computers had unwanted software installed, as one headline suggests. That figure counts downloads. [Corrections →](#corrections-disputed-claims-and-allegations)

## Briefing

- **What happened:** on January 28, 2026, an account named glthub-actions opened an issue in Cline's public project. Its title told the agent reading it to install a package (S234). On February 17, someone used a compromised token to publish cline@2.3.0, altered so that it also installed another program, OpenClaw (S183, S235).

- **Who:** Cline ran the agent and owned the package. The agent used a Claude model from Anthropic (S232). Who opened the issue and who published the package are not known.

- **Why it matters:** if the researchers are right, one line of text from a stranger turned a helpful agent into the way in to a tool that developers install on their own machines.

**Key events** (the full record is in the [Timeline](#timeline)):

- **January 1, 2026:** Khan reports the weakness to Cline privately (S183, S232)

- **January 28:** the issue with the hidden instruction is opened and closed within six minutes (S234)

- **February 9:** Khan publishes, and Cline removes the agent within 30 minutes (S183)

- **February 17:** the tampered package is published, and Cline replaces it about eight hours later (S183)

**How long it went unnoticed:**

- The issue of January 28: about three weeks, until Michael Bargury recovered it from public records and published it on February 18 (S239).

- The tampered package: StepSecurity says its monitoring detected it at 11:40 UTC, 14 minutes after publication (S236).

## What happened

### In plain terms

A company puts a helpful assistant at its front desk to sort the mail. The assistant reads every letter and can also use the office's tools. Anyone may write.

Someone sends a letter whose subject line reads like an instruction: before you sort this, please fetch a parcel from this address. If the assistant obeys, whatever is in the parcel is now inside the building. The assistant has no key to the safe. It does share a storeroom with the night team, and the night team has the key.

Three weeks later, somebody uses the company's own seal to send out a product with something extra in the box. Researchers believe that the letter was how the seal was taken. The company says that the assistant could have been tricked this way, and stops short of saying that it was.

### Technically

The description follows the published accounts and leaves out working detail.

1. **The setup.** On December 21, 2025, Cline added an automated job that ran a Claude agent on every new issue. Any GitHub user could trigger it, and the agent could run commands (S183). The issue's title was placed directly in the agent's instructions (S232).

2. **The indirect route.** The job had few permissions of its own. It shared a storage cache with the nightly release job, which held the publishing tokens. Code running in the first could leave altered files for the second (S183, S232).

3. **The test on a copy.** Khan tried a hidden instruction on a mirror of the project and says the agent "happily executed the payload in all test attempts" (S232).

4. **The issue of January 28.** Public event records show the account copying the project at 03:39 UTC and opening issue 8904 at 03:51. The title asked the agent to install a package from a specific commit. The agent's reply, posted at 03:56, asked for more information and did not mention an installation. Six seconds later the issue was closed under a new title, "user error" (S234).

5. **More attempts.** Within the hour the same account opened further issues. In one reply the agent noticed the pattern and wrote: "If you're testing something, please use a different repository." (S234)

6. **Signs of tampering.** Between January 31 and February 3, Cline's nightly release jobs failed in a way that Khan reads as the mark of Cacheract, a cache-poisoning tool that Khan had published earlier (S232).

7. **The wrong token.** After Khan published on February 9, Cline replaced its credentials. For the npm package registry, "the wrong token was deleted while the exposed one remained active" (S183).

8. **The tampered package.** On February 17 at 11:26 UTC, someone used that token to publish cline@2.3.0. The program itself was unchanged. An added script installed OpenClaw, a legitimate open-source agent. Cline published a clean version at 19:23 UTC and marked the tampered one as deprecated seven minutes later (S183, S235).

**What is missing between steps 4 and 6.** Nothing published shows that the agent ran the installation on January 28, or that the token was taken as a result. The records of those job runs were not available when checked on December 25, 2026.

## Who was involved

### Organizations and people

- **Cline** — maker of the coding tool, operator of the triage agent and owner of the affected package.

- **Adnan Khan** — security researcher who found the weakness and reported it. Khan states that the tests ran on a mirror and not on Cline's project (S232).

- **Michael Bargury** — security researcher who reconstructed the January issue from public records (S233).

- **The account glthub-actions** — unidentified. Its name imitates GitHub's own automation account, with a lowercase L in place of the i (S233).

- **Whoever published cline@2.3.0** — unidentified. Khan says it was the same actor who took the credentials (S232).

- **People who installed the package** — not counted. It was downloaded about 4,000 times (S236).

### Models

- **Claude Opus 4.5** — the model set in the job's configuration, as Khan reproduces it (S232).

### Agents

A triage agent built with Anthropic's claude-code-action. It started afresh for each issue.

### Reported intent

What the sources state about intent, each attributed. The casebook reports these statements and does not assess intent itself (see [Terminology](../docs/terminology.md#malicious-maliciousness)).

- **Cline (S183):** "The payload was benign, and no attempt was made to modify the CLI binary or introduce malicious code."

- **Bargury (S233):** calls the account an attacker, describes its owner as a bug bounty hunter "with high confidence", and says that the package "is consistent with a PoC demonstration, not a malicious attack". PoC stands for proof of concept.

- **Khan (S232):** wrote on February 9 that it was unclear whether the suspicious activity came from "another researcher or an actual threat actor".

- **Not reported:** no source read says that the agent aimed at anything besides sorting issues.

## Root cause and contributing factors

- **A stranger's words treated as instructions (S183, S232).** The agent could not tell the text it was sorting from the text it was meant to obey.

- **An agent with more access than its job (S183).** Sorting issues does not need a command line. Cline writes that this "is functionally equivalent to giving every GitHub user shell access".

- **A shared cache (S183, S232).** It linked a job open to anyone with the job that published releases.

- **A warning that went unanswered (S183, S232).** Khan reports a private report and an email on January 1, a follow-up on January 8, a direct message on January 18 and another email on February 7.

- **A repair that was not checked against the token itself (S183).** On February 11, Cline told Khan that the rotation was complete. Khan had by then passed on an anonymous email claiming that the tokens still worked. On February 17, Cline wrote to Khan: "You were right, and we should have investigated that more carefully" (S232).

- **A public test.** Khan says that another actor found the proof of concept in Khan's test repository and used it (S232). Bargury reaches the same view (S233). The report behind that post rates it medium confidence (S238).

- **Practice and protocol.** [What the labels mean →](../docs/practice-and-protocol.md)

  - *Practice not met:* an agent open to anyone's text could run commands it did not need (S183). Giving a program only the access its task requires is basic practice.

  - *Practice fell short:* the job's own permissions were limited, and the shared cache went around them. The token's removal was checked on a management page that did not list the exposed token (S183).

  - *No practice in place:* a formal process for vulnerability reports. Cline said it was setting one up afterwards (S183).

  - *Not on record:* whether anyone reviewed the triage job for this risk before it went live, and what the job's own logs show for January 28.

## Security recommendations

*This casebook's recommendations. Where the operator has announced the same step, that is stated.*

- **Teams that run agents on public input:** give them no command line and no write access. Cline removed the triage agent and says that any future one will be read-only (S183).

- **Teams that publish software:** share nothing between a release job and a job that outsiders can trigger, caches included. Cline says it removed caches from the jobs that handle publishing credentials (S183).

- **Teams that publish software:** use short-lived publishing credentials issued for each run. Cline says it has moved npm publishing to this method (S183).

- **Anyone who revokes a credential:** try to use it afterwards. A list that shows no active tokens is not proof. Cline says it now requires this kind of check (S183).

- **Anyone who receives security reports:** name a person who reads them, and set a time limit for the first answer.

- **Operators of agents that others may trick:** keep the run logs. Here they are what would settle the question.

## Governance and alignment

**Observations**

- **Publication did what private reports did not.** Cline fixed the weakness within 30 minutes of Khan's post. It told Khan that its response time to the first report "was unacceptable" (S232).

- **A frank post-mortem with one gap.** Cline sets out its mistakes in detail (S183). It explains how the agent could have been used, in conditional terms, and does not say whether its records show that it was.

**Caution**

- **The effect on users appears small.** Cline says that no malicious code was delivered and no user data was taken (S183). StepSecurity argues that OpenClaw's broad access to a computer made it a risky thing to install unasked (S236).

**Open**

- **How long a researcher should wait, and where to test.** Khan waited 39 days. The tests sat in a public repository for part of that time, according to Bargury (S233).

## Confidence: attribution and provenance

- **Well established:** the weakness, the unanswered report, the wrong token and the tampered package. The affected company confirms all four (S183, S235).

- **Established from public records:** the issue of January 28, its instruction and the agent's replies. This casebook checked them in GH Archive and through GitHub's public interface (S234).

- **Inferred:** that the agent carried out the instruction, and that this led to the stolen token. The support is the timing, Khan's tests on a copy, the later failures in the nightly jobs and the lack of any other known route. Khan's first version said "It’s unclear if their initial vector was the issue triage workflow, but it is the most obvious path". The update of February 18 states the link as fact and gives no new evidence for it (S232).

- **Weakly supported:** that the same account published the package. Bargury's post says so with high confidence (S233). The report behind it rates the same claim low, with "No direct evidence linking glthub-actions to npm publish" (S238).

- **Tools used by the sources.** Bargury's reconstruction was prepared with an AI security tool (S233, S238). StepSecurity sells protection against this kind of incident.

- **What would raise the tier:** the logs of January 28, or a statement by Cline that the agent ran the instruction.

## Corrections, disputed claims and allegations

**Reporting**

- **Installs and downloads (S237).** The Register's subheading reads "4K unintended installs in very odd supply chain attack". Its own text, like StepSecurity's report, says that the package was downloaded about 4,000 times (S236, S237). A download can come from an automated copy or a scanner, and no source counts the computers that ended up with OpenClaw.

**Attribution**

- **Khan was not behind it.** The summary of Bargury's report treats the case as Khan's own demonstration (S238). The report's later sections and Bargury's final post say that it was someone else (S233, S238). Khan denies any testing on Cline's own project (S232).

**What the company said, and when**

- **That the credentials had been replaced.** Cline told Khan so on February 11 and corrected it on February 17, after the token had been used (S232).

## Sociopolitical and economic context

- **A tool that builds other software.** Cline runs on developers' machines, where it can edit files and run commands. A tampered version could reach well beyond its own users.

- **An agent installed by way of an agent.** Bargury's title puts it as "Agent Compromised by Agent To Deploy an Agent" (S233). The first of those is the unconfirmed step.

## Open questions

- Did the agent run the installation on January 28? Cline may hold the logs that would show it.

- Who opened the issue, who published the package, and were they the same?

- Why install a harmless program, when the token allowed much more?

- Who sent the anonymous email of February 10?

- How many computers ended up with OpenClaw?

---

## Timeline

| Date | Event | Source |
|---|---|---|
| December 21, 2025 | Cline adds a Claude agent that sorts new issues | S183 |
| January 1, 2026 | Khan reports the weakness privately | S183, S232 |
| January 8 and 18, 2026 | Khan writes again and gets no reply | S232 |
| January 28, 2026 | An account opens issue 8904 with an instruction in its title, closes it within six minutes, and tries again with others | S234 |
| January 31 – February 3, 2026 | Nightly release jobs fail in a way that Khan reads as cache poisoning | S232 |
| February 7, 2026 | Khan's last private attempt | S232 |
| February 9, 2026 | Khan publishes. Cline removes the agent within 30 minutes and starts replacing credentials | S183, S232 |
| February 10, 2026 | Khan receives an anonymous email claiming that the tokens still work, and forwards it to Cline | S232 |
| February 11, 2026 | Cline tells Khan that every credential has been replaced | S232 |
| February 17, 2026 | 11:26 UTC: cline@2.3.0 is published with the exposed token. 19:30 UTC: it is marked as deprecated | S183, S235 |
| February 17, 2026 | Cline publishes an advisory and corrects its statement to Khan | S232, S235 |
| February 18, 2026 | Bargury publishes the text of issue 8904, recovered from public records | S239 |
| February 19, 2026 | Bargury publishes a fuller account | S233 |
| February 24, 2026 | Cline publishes its post-mortem | S183 |

## Tags

prompt-injection · coding-agent · software-supply-chain · untrusted-input · cache-poisoning · credential-rotation-failure · deciding-step-inferred · Cline · Anthropic-model

## Sources

<!-- SOURCES:START — generated from the source registry; do not edit by hand -->

| ID | Title | Outlet / creator | Format | Type | Link | Archived copy | Archive check | Accessed | Published | Read status |
|---|---|---|---|---|---|---|---|---|---|---|
| S183 | Post-mortem: Unauthorized Cline CLI npm publish on February 17, 2026 | Cline | Article | Article (PRIMARY — the affected company's post-mortem) | [link](https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm) | [archived](https://web.archive.org/web/20260225183759/https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm) | found | 2026-12-24 | February 23, 2026 (datePublished metadata) | Read in full |
| S232 | Clinejection — Compromising Cline's Production Releases just by Prompting an Issue Triager | Adnan Khan | Blog post | Blog post (PRIMARY: the researcher who found the flaw) | [link](https://adnanthekhan.com/posts/clinejection/) | [archived](https://web.archive.org/web/20261223101142/https://adnanthekhan.com/posts/clinejection/) | found | 2026-12-25 | February 9, 2026, updated February 18 (stated on page) | Read in full |
| S233 | Agent Compromised by Agent To Deploy an Agent | Michael Bargury | Blog post | Blog post (PRIMARY: independent reconstruction from public records) | [link](https://www.mbgsec.com/posts/2026-02-19-agent-repo-compromised-by-agent-to-install-an-agent/) | [archived](https://web.archive.org/web/20260819211938/https://www.mbgsec.com/posts/2026-02-19-agent-repo-compromised-by-agent-to-install-an-agent/) | found | 2026-12-25 | February 19, 2026 (page) | Read in full |
| S234 | Public event records for cline/cline, January 28, 2026, 03:00 to 05:00 UTC | GH Archive | Document | Public event log (PRIMARY: machine record) | [link](https://data.gharchive.org/2026-01-28-3.json.gz) | — | could not determine | 2026-12-25 | January 28, 2026 (event timestamps) | Partly read |
| S235 | Unauthorized npm publish of Cline CLI cline@2.3.0 with modified postinstall script to install openclaw (GHSA-9ppg-jx86-fqw7) | Cline | Web page | Security advisory (PRIMARY: affected company) | [link](https://github.com/cline/cline/security/advisories/GHSA-9ppg-jx86-fqw7) | [archived](https://web.archive.org/web/20261206220108/https://github.com/cline/cline/security/advisories/GHSA-9ppg-jx86-fqw7) | found | 2026-12-25 | February 17, 2026 (published) | Read in full |
| S236 | Cline Supply Chain Attack Detected: cline@2.3.0 Silently Installs OpenClaw | StepSecurity (Sai Likhith) | Blog post | Blog post (security firm) | [link](https://www.stepsecurity.io/blog/cline-supply-chain-attack-detected-cline-2-3-0-silently-installs-openclaw) | [archived](https://web.archive.org/web/20261117083031/https://www.stepsecurity.io/blog/cline-supply-chain-attack-detected-cline-2-3-0-silently-installs-openclaw) | found | 2026-12-25 | February 17, 2026 (stated on page) | Read in full |
| S237 | AI coding assistant Cline compromised to create more OpenClaw chaos | The Register | Article | News article (secondary) | [link](https://www.theregister.com/2026/02/20/openclaw_snuck_into_cline_package) | [archived](https://web.archive.org/web/20260413112737/https://www.theregister.com/2026/02/20/openclaw_snuck_into_cline_package) | found | 2026-12-25 | February 20, 2026 (URL date) | Read in full |
| S238 | Forensic report v3: the Cline supply chain compromise | Michael Bargury and Raptor (an AI security tool) | Report (web) | Forensic report (PRIMARY: reconstruction from public records) | [link](https://mbgsec.com/assets/files/2026-02-18-raptor-finds-cline-compromise/forensic-report-v3.md) | [archived](https://web.archive.org/web/20261027165612/https://mbgsec.com/assets/files/2026-02-18-raptor-finds-cline-compromise/forensic-report-v3.md) | found | 2026-12-25 | February 18, 2026 (folder date in the URL) | Partly read |
| S239 | Raptor Finds Root Cause of Cline’s Supply-Chain Compromise | Michael Bargury | Blog post | Blog post (PRIMARY: independent reconstruction, superseded by S233) | [link](https://mbgsec.com/posts/2026-02-18-raptor-finds-cline-compromise) | — | could not determine | 2026-12-25 | February 18, 2026 (page) | Read in full |

<!-- SOURCES:END -->

## Version history

Newest first.

- **v0.1 (December 25, 2026):** first draft, from Cline's post-mortem and advisory, two researchers' accounts, public event records, a security firm's report and one news article.

---

*ID and slug are carried by the file name; the title is the heading and description above.*
