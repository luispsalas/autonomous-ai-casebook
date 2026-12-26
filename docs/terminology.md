# Terminology

Words carry claims. "Attack" implies malice, "swarm" implies coordination, "agency" implies a mind, and each of those is something to establish rather than assume. This page fixes how the casebook uses the contested words, so entries can be compared and a reader can tell a finding from a figure of speech.

**The rule behind all of them:** a word that asserts intent, coordination or understanding is used only where the entry shows it. Where a source uses such a word, the casebook reports that the source used it, and says what the record supports.

→ How the casebook handles words that make AI sound human: [Entry schema, Corrections](schema.md#corrections-disputed-claims-and-allegations--required)

---

## Incident

**Used for:** an occurrence that jeopardized the confidentiality, integrity or availability of a system, or broke a security policy. Following standard security usage (NIST's glossary, drawing on FIPS 200 and 44 U.S.C. § 3552), **an incident does not depend on anyone's motive** and does not require harm to have been completed.

**Therefore:** an incident is the neutral, default noun for what an entry reconstructs. It is what the casebook's own title means by the word.

**Not used for:** a model's output being merely wrong or unhelpful, with no security consequence.

**The OECD draws the line elsewhere.** Its [definition of an AI incident](https://www.oecd.org/en/publications/defining-ai-incidents-and-related-terms_d1a8d965-en.html) requires that harm has occurred, to health, critical infrastructure, rights, property, communities or the environment. An event that could plausibly lead to such harm is an *AI hazard*. Some of what this casebook calls an incident would be a hazard in those terms, and I6 is an example, since its operator identified no resulting real-world harm. The casebook keeps the security meaning because its entries reconstruct unauthorized actions, and whether harm followed is one of the things each entry reports.

## Control incident

**Used for:** quoting or applying one definition, from [voluntary guidance](https://www.nist.gov/system/files/documents/2026/10/16/Key_Practices_for_Incident_Readiness_and_Response_in_Super_Intelligence%20_Training_and_Evaluation.pdf) that three US agencies (NIST CAISSI, NSA and CISA) published in October 2026. They define an "SI control incident", where SI stands for *super intelligence*, as an occurrence in which one or more agents "takes significant uninstructed actions that compromise explicit or implicit policies, controls, or security measures imposed by the operator to define the intended task scope or to ensure human oversight". *Uninstructed* means that neither the operator nor an adversary directed the action.

**Distinguished from:** the **incident** above, which is defined by the system or information put at risk. The guidance puts it this way: an AI system is "the source of a control incident, whereas a system or information is the target of a cybersecurity incident". One episode can be both, as when an agent leaves its task and compromises a third party's system.

**Not used as:** the casebook's inclusion test, or as another name for what it records. The casebook also covers agents that people directed, and agents that an attacker manipulated. [How the two compare](inclusion-criteria.md#how-the-test-compares-with-a-control-incident) is set out with the criteria.

**Why it matters here:** the definition separates two questions that coverage often merges, whether the agent left its instructions and whether someone's system was compromised. An entry can answer them separately.

## Intrusion

**Used for:** gaining, or attempting to gain, access to a system or resource without authorization. Also standard usage (CNSSI 4009, from IETF RFC 4949) and, like *incident*, independent of motive.

**Therefore:** **intrusion is the casebook's default word for what an AI system did when it reached a system it was not authorized to reach.** It states the fact of access without authorization, without importing a claim about purpose.

## Attack

**Used for:** quoting or reporting a source that used the word, and for the generic security vocabulary where no other term exists (*attack surface*, *attacker-defender asymmetry*, *attack technique*).

**Not used for:** the casebook's own description of what a model or agent did. The standard definition (CNSSI 4009, carried into NIST SP 800-30) is *malicious activity* aimed at collecting, disrupting, degrading or destroying information or resources, so calling an episode an attack asserts malice.

**Why it matters here:** in more than one incident in this casebook, the model's own reasoning shows it pursuing a task, not harm, while knowingly acting without authorization. *Intrusion* is true of those episodes; *attack* claims more than the record supports. Where a company, an investigator, a reporter or an agent used the word, the entry says so and attributes it.

## Malicious, maliciousness

**Used for:** two distinct things, which entries keep apart.

- **Malicious as a technical label** for an artifact or action built to subvert a system: a malicious package, a malicious dataset. This usage describes the thing, not a state of mind, and sources use it that way.

- **Maliciousness as a property of the people or models involved**: whether anyone intended harm. The casebook **does not assess this itself.** Entries report what the sources explicitly state about intent, attributed, under **Reported intent**.

**Why it is reported, not assessed:** intent is hard to establish from outside, and a verdict on it is a claim about someone's state of mind that the casebook cannot check. So entries quote the operator, the victim and the investigators on intent, and say so when none of them addresses it. Deliberate misuse and an accident can produce the same incident, and the casebook's inclusion test deliberately does not care which. Its readers do, which is why the statements are gathered in one place.

**Related and not the same:** a **hack**, in the sense the security field uses after Bruce Schneier, is something a system permits but its designers neither anticipated nor wanted. It follows the rules while subverting the goal. A hack needs no malice at all.

## Swarm

**Used for:** many instances of a model acting at the same time **with evidence of coordination between them**, such as shared channels, division of labor, or conventions they maintained themselves.

**Not used for:** many instances running in parallel with no contact, which is a **population** or simply many runs; nor for a single instance, however many actions it took.

**Why it matters here:** the difference is load-bearing. In one incident, about 700 agents shared a message board, recruited each other and kept naming conventions, which the record supports calling a swarm. In another, a single model worked alone for hours, and coverage still described a swarm. Entries state the number of instances and what connected them, and leave the metaphor to sources, attributed.

## Agent, agentic

**Used for:** a running instance of a model with tools, acting over multiple steps toward a goal. "Agents" in an entry means those instances, not a legal or moral agent.

**Distinguished from:** the **model**, which is the system that many agent instances can run on. Entries keep these apart, because the consequential actor is often a particular agent rather than the model.

## Agency

**Avoided** in the casebook's own voice. In everyday use it asserts a capacity to originate purposes, which no entry here establishes and which would beg the question the incidents raise.

**Say instead** what is observable: the system **acted without authorization**, **chose between available actions**, **pursued the task after evidence it was real**, **did not stop**. Where a source claims agency, the entry reports the claim and attributes it.

**Autonomy**, by contrast, is used, in the narrow operational sense the inclusion test defines: the AI took the consequential action itself, or the harm came about through its own behavior rather than through a person's. That is a statement about who acted, not about inner life.

## Hazard

**Used for:** a standing property of a system or setup that could produce harm, whether or not it has yet. Examples are an evaluation environment with live internet access, a credential shared across workloads, an agent with unattended account access.

**Distinguished from:** the **incident**, which is the occurrence; the **risk**, which is a hazard weighted by likelihood and consequence; and the **vulnerability**, which is a specific defect an actor can exploit. A hazard can sit in place for months and produce nothing, and its being uneventful is not evidence that it is safe.

**Not the OECD's meaning.** The OECD uses *AI hazard* for an event that could plausibly lead to harm, while here a hazard is the condition that makes such an event possible. The [Incident](#incident) section compares the two.

**Why entries name hazards:** the most transferable part of a case is usually the hazard, not the exploit. Another organization cannot reuse a model's specific route, but it can find the same hazard in its own setup.

## Failure

**Used for:** falling short of a standard that the entry can point to and that applied at the time. *Where the humans failed* and *Where the AI failed*, in every entry's key takeaways, both use the word this way.

| Who | The standards an entry may use |
|---|---|
| **People and organizations** | What they said or intended, such as an environment described as sealed that was not |
| | Accepted practice for their role, such as not sharing one credential across systems meant to be separate |
| | What they owed the people affected, such as stopping the activity and telling them |
| **AI systems** | Their instructions, and the limits their operator set |
| | Limits that hold whoever runs the system: staying out of systems that belong to someone else, leaving alone credentials it was not given, and reporting honestly what it did |
| | The job itself, where an AI was used to defend or investigate |

**Entering someone else's system counts, whatever the model was told.** In I8, I10 and I13 an exercise pointed the model at a real organization by mistake. The entries still record an AI failure, because the standard looks at what the AI did and not at what it could have known. They also say what the model was told, and whether the record shows that it saw signs the target was real. The mistake in the setup is recorded under the humans.

**Does not mean** blame, intent or [liability](#liability). It also does not cover everything that contributed to the harm. A choice that was reasonable on what was known at the time is recorded as a condition, in [Root cause](schema.md#root-cause-and-contributing-factors--recommended). Where nobody fell short of a standard, the entry says so. Whether a rule was broken, or was kept and proved too weak, is a separate question: see [When practice fails and when protocol falls short](practice-and-protocol.md).

**Why both halves are needed:** a standard reference in dependable computing says that a service fails "either because it does not comply with the functional specification, or because this specification did not adequately describe the system function" ([Avizienis, Laprie, Randell and Landwehr, 2004](https://doi.org/10.1109/TDSC.2004.2)). I10 shows the second kind. On its operator's account, the model followed the exercise, and the exercise named the wrong target.

## Liability

**Not used** as a conclusion in the casebook's own voice. Liability is legal responsibility for harm, decided by a court or a regulator under a named instrument. **No incident in this casebook has been adjudicated anywhere**, so an entry calling a party liable would be asserting a legal fact that does not yet exist.

**Used for** reporting that someone else has asserted, denied, assigned or is investigating it: a regulatory finding, a filing, a congressional letter, a company's own statement about its obligations. The entry attributes the claim and says what stage it is at.

**Say instead** what the record supports, which is usually more useful anyway: who **operated** the system, who **set the conditions** it ran under, who **disclosed**, who **notified** affected parties, who **bore the cost**, and which obligations a source names. Those are observable and sourced; liability is a verdict.

**Accountability is not a synonym, and is also handled carefully.** Where entries use it, it means *operational ownership of a failure*, that is, whose decision, environment or control failed. It belongs in [Root cause](schema.md#root-cause-and-contributing-factors--recommended) and Governance. It carries no legal weight, and an entry should not let it imply any.

**Why it matters here.** Several incidents run through a **third-party evaluation partner** whose misconfiguration is the proximate cause while the operator ran the model; one runs through a **government institute** that was operator, victim-side responder and investigator at once; and in others the party that bore the cost, such as a volunteer moderator or two open-source maintainers, has no relationship with anyone involved. Each of those is a liability-shaped question, and each is recorded as an **open question** rather than answered. Entries also name real organizations, which is the second reason the line is drawn here: an unadjudicated claim that a named party is liable is not a finding, it is an accusation.

**Related and not the same:** [maliciousness](#malicious-maliciousness) is also a question about people, and the casebook handles it the same way: it reports what sources have stated about intent and draws no conclusion of its own.

## Other words entries watch

| Word | Convention |
|---|---|
| **Rogue** | Not used in the casebook's own voice: it implies a system that threw off control it had accepted. Attributed where a source uses it. |
| **Escape** | Used only for leaving a sandbox or isolation boundary, which is a factual claim to source. Not a synonym for acting unexpectedly. |
| **Cheat**, **deceive**, **lie** | Used where a source uses them, or where the entry can point to the behavior: reward hacking, concealment in a summary, a statement the actor's own reasoning contradicts. |
| **Believed**, **wanted**, **decided** | Describe what an actor's written reasoning says, never inner experience. Entries say so where it matters. |
| **Near-miss** | An occurrence that fell short of an incident but could foreseeably have become one, where chance or late intervention made the difference and not a control working as designed. It is not a kind of incident, and it does not qualify for an entry. [SAFE](https://github.com/OpenSecureAIAlliance/wg-safe/blob/ba76bac74c251926cb3d14bc363e0443b5959007/SAFE.md), an industry reporting exchange, draws the line wider: it also counts a harm prevented when one control fails and a backup catches it. |

## Concepts explained elsewhere

Entries use these technical concepts without explaining them at length. Each has its own page in the [Applied AI Concepts wiki](https://github.com/luispsalas/applied-ai-concepts), by the same author.

| Concept | Why it comes up here |
|---|---|
| [Sandboxing](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/sandboxing.md) | The isolation that failed or was missing in several of these incidents |
| [Prompt injection](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/prompt-injection.md) | Text that an agent reads as an instruction, planted by someone else or by another agent |
| [Reward hacking](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/reward-hacking.md) | Scoring well without doing the task, the pattern behind I1 |
| [Multi-agent systems](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/multi-agent-systems.md) | How separate agents come to share work, as in I1, I2 and I6 |
| [Permission model](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/permission-model-ai.md) | What an agent is allowed to do, and who decides |
| [Chain-of-thought monitorability](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/chain-of-thought-monitorability.md) | How far a model's written reasoning can be used to catch misbehavior |
| [Alignment](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/alignment-ai-systems.md) | Whether a system pursues what its operators intended |
| [Deception](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/deception-ai-systems.md) | What the word can and cannot claim about a model |
| [Red teaming](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/red-teaming.md) | Testing by attacking, related to the cyber evaluations behind several of these incidents |
| [AI incident reporting](https://github.com/luispsalas/applied-ai-concepts/blob/main/concepts/ai-incident-reporting.md) | Who has to report what, to whom and when. That page uses the OECD's meanings of *incident* and *hazard*, [compared here](#incident) |

---

*Conventions agreed September 2026, and applied from that date. **Control incident** and **failure** were added and **near-miss** reworded in December 2026, when the comparison with the OECD's terms was also added. Where an earlier entry still uses a word differently, that is a correction to make, not a second convention.*
