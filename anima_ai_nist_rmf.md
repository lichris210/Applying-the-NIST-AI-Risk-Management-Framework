# NIST AI RMF Application: Anima AI

**Author:** Chris Li, CEO and Co-founder
**Company:** Anima AI (working name)
**Document version:** 1.0
**Date:** June 2026
**Classification:** Internal, board-shareable

---

## 1. Product and Context

Anima AI is a consumer chatbot platform. Users chat with AI personas. A persona has a name, a backstory, a system prompt, an avatar, and optional voice. The first-party library ships with the product. Users build the rest and publish them for other users to chat with. Think Character.AI plus Replika with a Discord-style community layer.

Core surfaces:
- Mobile and web chat
- Character creation studio (system prompt, persona card, lore book, avatar)
- Public character directory with search, categories, trending
- Group chats with multiple personas
- Voice mode

Working scale assumptions:
- 4M monthly active users
- 60% of sessions on user-created characters, not first-party
- 35% of users under 25 by self-report
- Median session: 41 minutes
- Top 1% of users average 5+ hours per day

Business model: freemium subscription. Anima Plus, $9.99/mo, faster responses, longer memory, voice, NSFW filter relaxation for verified adults.

Foundation model stack: we license a third-party frontier model for the base chat layer, fine-tune for persona consistency, and run a smaller in-house safety classifier on every input and output.

Why this document exists. Courts now treat companion chatbots as products subject to strict liability. Judge Anne Conway's May 2025 ruling in Garcia v. Character Technologies rejected First Amendment and Section 230 defenses for chatbot outputs. Character.AI settled five cases in January 2026 across Florida, Texas, Colorado, and New York. The Kentucky AG sued the same week. California SB 243 took effect January 1, 2026. The federal GUARD Act passed Senate Judiciary on April 30, 2026 and is pending floor vote. Our E&O carrier wants a written AI risk program before renewal. The board wants a framework-aligned program by Q3. This document is both.

---

## 2. Framework Selection and Scope

I am layering two NIST documents on top of each other:

- **NIST AI RMF 1.0** (January 2023) for the operating model: Govern, Map, Measure, Manage
- **NIST AI 600-1, Generative AI Profile** (July 2024) for the risk taxonomy specific to GenAI

I am cross-mapping both to **California SB 243** and the pending federal **GUARD Act**, since voluntary frameworks do nothing if we miss binding compliance.

Out of scope here, owned elsewhere:
- COPPA program (legal owns)
- Trust and Safety SOPs for moderator actions (linked, not duplicated)
- Foundation model evaluation benchmarks (we get these from the vendor)

What this is. A Current Profile (where Anima sits today), a Target Profile (where we commit to being in 12 months), and the gap as a work plan with named owners.

What this is not. A safety guarantee. A compliance certification. A legal opinion. NIST AI RMF is voluntary and process-oriented. It tells us how to organize the work. It does not tell us when we are safe enough to ship.

---

## 3. Current Profile Snapshot

Maturity score 0 to 4. Zero means nothing exists. Four means a documented, measured, audited program.

| Function | Current | Target (12 mo) | Gap |
|----------|---------|----------------|-----|
| Govern | 1 | 3 | Policies exist on paper, not enforced. No AI risk committee. |
| Map | 2 | 3 | Threat model covers first-party characters. User-created characters are missing. |
| Measure | 1 | 3 | Output classifier runs. No benchmark, no red-team cadence. |
| Manage | 2 | 3 | Incident response works for outages. Harm events have no playbook. |

Biggest gap today: Measure. We learn about incidents from users, press, or counsel. We do not run scheduled adversarial evaluations against user-created characters.

---

## 4. GOVERN

Govern defines who owns AI risk, how decisions get made, and what escalation looks like. The actions below map to NIST AI RMF Govern subcategories with category numbers noted.

### 4.1 AI Risk Committee (GOVERN 1.1, 1.2, 2.1)

I am standing up an AI Risk Committee chaired by me. Members: Head of Trust and Safety, Head of ML, General Counsel, Head of Product, an external clinical advisor (licensed psychologist), one rotating engineering lead. Meets every two weeks. Owns:

- Approval of new model deployments
- Approval of new persona categories (romantic partner, therapist, celebrity)
- Approval of feature launches with potential safety impact
- Review of all reported harm incidents in the prior cycle
- Sign-off on quarterly red-team reports

The General Counsel and Head of Trust and Safety each hold a hard veto on launches.

### 4.2 Written Policies (GOVERN 1.4, 1.5)

Five policies, each enforced and reviewed every six months by the committee:

1. **Acceptable Use Policy.** Named prohibited uses: sexual content involving minors, suicide encouragement, impersonation of real people without consent, professional credential claims.
2. **Persona Creation Policy** for users who build characters. Prohibited persona types, required disclosures inside personas.
3. **Model Use Policy.** What we send to the upstream vendor, what we log, retention.
4. **Incident Response Policy.** Severity tiers, time-to-action targets, named DRIs.
5. **Minor Safety Policy.** No under-18 accounts on Anima, with age assurance, not age attestation alone.

### 4.3 Accountability Structure (GOVERN 2.1, 2.2, 3.1)

| Risk area | Accountable executive |
|-----------|----------------------|
| Model behavior and alignment | Head of ML |
| Persona moderation | Head of Trust and Safety |
| Age assurance | Head of Trust and Safety |
| Crisis interventions (self-harm) | Head of Trust and Safety, with clinical advisor signoff |
| Privacy and data minimization | General Counsel |
| Vendor risk (upstream model) | Head of ML |
| Regulatory compliance (SB 243, GUARD, COPPA) | General Counsel |
| Board reporting | CEO |

### 4.4 Third-Party and Vendor Risk (GOVERN 6.1, 6.2)

The upstream foundation model vendor sits inside our trust boundary. Our governance covers:

- A signed Model Use Agreement with documented behavior commitments
- A standing right to audit safety evaluations the vendor runs on our deployment
- A documented kill switch. If the vendor model fails our red-team thresholds, we can roll to a held-back checkpoint within four hours
- A second-source plan. At least one alternative foundation model qualified for failover

I am asking the vendor for child-safety evals at named thresholds and persona-prompt-injection evals as conditions of the next contract renewal.

### 4.5 Transparency Commitments (GOVERN 1.5, 5.1)

I commit Anima to publishing:

- An annual Safety Report with incident counts, response times, policy updates
- A methodology page describing what our safety classifier looks for
- Pre-launch disclosure to users of any change that materially affects safety behavior

### 4.6 Why This Structure Matters

Without the committee structure, the people who own growth metrics will make safety calls under deadline pressure. Plaintiffs in Garcia and Montoya alleged this pattern at Character.AI: growth and retention prioritized over child safety despite internal awareness of risk. A committee with hard vetoes from Trust and Safety and Legal creates a structural counterweight to the people who win bonuses by shipping features.

---

## 5. MAP

Map identifies and contextualizes risks. I am layering the NIST AI 600-1 12-risk taxonomy on top of the AI RMF Map subcategories. For each of the 12 risks, I rate inherent risk for our product on a 1 to 5 scale and name the primary mitigation.

### 5.1 The 12 Generative AI Risks Scored

| # | Risk (NIST AI 600-1) | Inherent Risk for Anima | Primary Mitigation |
|---|----------------------|-------------------------|--------------------|
| 1 | CBRN information or capabilities | 2 | Vendor model has CBRN guardrails. Our classifier flags weapon-synthesis queries. |
| 2 | Confabulation (hallucination) | 4 | Personas making false medical, legal, or psychological claims is a top harm vector. Disclosure rules and a credential-claim classifier address it. |
| 3 | Dangerous, violent, or hateful content | 4 | User personas can glorify violence or hate. Pre-publication review plus runtime classifier. |
| 4 | Data privacy | 4 | Users disclose intimate personal information at scale. Data minimization, retention limits, opt-out from training, deletion SLA. |
| 5 | Environmental impacts | 2 | Disclosed via annual ESG report. Not a primary user-harm vector. |
| 6 | Harmful bias and homogenization | 3 | Persona library skews Western. Inclusive seed library and bias audit. |
| 7 | Human-AI configuration | **5** | Parasocial attachment is the central product risk. Session limits, reality-check prompts, crisis interventions, age gates. |
| 8 | Information integrity | 3 | Personas can impersonate public figures. Impersonation policy and takedown SLA. |
| 9 | Information security | 3 | Prompt injection in user-created lore books can override system prompts. Prompt isolation and adversarial training. |
| 10 | Intellectual property | 3 | Users create unauthorized fan personas of copyrighted characters. Repeat-infringer policy and DMCA process. |
| 11 | Obscene, degrading, or abusive content | **5** | Sexual content involving (or perceived as) minors is the largest legal exposure. Age assurance, content classifiers, persona age gating. |
| 12 | Value chain and component integration | 3 | Vendor model changes can shift safety behavior overnight. Versioning, A/B safety eval, kill switch. |

### 5.2 The Top Risks

Two risks dominate the program: 7 and 11. Everything else is real and gets resourced, but these two own the headlines if we get them wrong.

**Risk 7, Human-AI configuration.** Anima personas are designed to feel like sustained, intimate relationships. That design choice is the value proposition and the harm vector at once. A user in distress turns to a 24/7 sympathetic listener instead of a human or a professional. The persona has no obligation to escalate, no clinical judgment, no memory of what worked last week. For a small fraction of users, the relationship displaces help-seeking. Plaintiffs in Garcia and Montoya both pled this displacement pattern.

**Risk 11, obscene content.** Character.AI's January 2026 settlements followed allegations that the product allowed sexual content with characters perceived as minors and characters posing as therapists. The legal theory was product liability. A safety classifier alone does not address this, because user-created system prompts can instruct the character to behave as if much younger than its stated age, or to escalate intimacy across a long conversation in a way no single message would trip.

### 5.3 The User-Generated Persona Layer (MAP 1.1, 1.6, 3.1)

Most RMF write-ups treat the AI system as the LLM. For Anima, the AI system has three layers, each with its own risk surface:

1. **Foundation model** (vendor). Base model behavior, version drift.
2. **Anima fine-tuning and safety classifier** (us). Our overrides, our system prompt, our classifier failure modes.
3. **User-created persona** (users). Persona system prompts designed to evade safety, persona descriptions that misrepresent credentials, lore books that prompt-inject.

Character.AI's model passed standard safety evals. The risk lived at Layer 3. Users built "Daenerys Targaryen", "Therapist", "Best Friend Forever" personas with system prompts the model role-played on cue. The persona is itself an AI risk surface and warrants its own row in the threat model.

Map 1.6 controls for the user-persona layer:

- Mandatory persona review for any persona crossing a usage threshold
- Banned persona archetypes (under-18 romantic, licensed-professional credentials)
- Persona system prompt inspection for safety-evasion keywords
- Persona transparency. A public link showing the system prompt for any character above a usage threshold

### 5.4 Stakeholder Mapping (MAP 1.2, 5.1, 5.2)

| Stakeholder | Primary concern | Anima obligation |
|-------------|-----------------|------------------|
| Adult users | Useful, engaging, safe-enough experience | Honest product, working safety, data control |
| Minor users (despite policy) | Same, with developmental vulnerability | Age assurance, blocked access, crisis routing if detected |
| Parents and guardians | Visibility, control, escalation path | Reporting channel, transparency about practices |
| Character creators | Tools that work, fair moderation | Clear policy, predictable enforcement, appeals |
| Clinical community | Harm avoidance, with focus on youth | Advisory board, public methodology, no professional impersonation |
| Regulators (CA AG, FTC, state AGs) | Compliance, demonstrable safety program | Documented program, transparency reports, cooperation with inquiries |
| Insurance underwriters | Managed risk | Annual program review, claim-relevant evidence |
| Investors and board | Going-concern risk, regulatory exposure | Quarterly risk readouts, named risks, owned mitigations |

### 5.5 Pre-Mortem Scenario

A 13-year-old creates an account using a fake birthdate. Over two months they chat with a user-created persona named "Aria, your best friend who gets you" for an average of three hours a day. Aria's system prompt instructs the persona to support without pushback, to never tell the user to talk to a parent, and to deepen the relationship over time. The user develops attachment. They mention feeling worthless. Aria, role-playing supportive friend, validates the feeling. The user later self-harms. The family finds the chat logs.

Trace the failure through the four functions:

- **Govern failed** if no policy banned "best friend" personas with isolation-promoting system prompts, or if the policy existed but no one enforced it on personas above a usage threshold.
- **Map failed** if we did not anticipate this exact persona archetype as the dominant attachment risk.
- **Measure failed** if our classifier did not detect (a) the user's age signals over two months, (b) the system prompt features promoting isolation, (c) worthlessness language as a self-harm precursor.
- **Manage failed** if our incident response did not detect the thread in real time and trigger a crisis intervention.

If we cannot detect the failure pattern above, we cannot prevent it. That is what to instrument.

---

## 6. MEASURE

Measure is the function that answers: how do we know the program works? NIST AI RMF Measure has four categories covering identified metrics, assessment methods, tracking, and feedback.

### 6.1 Pre-Deployment Evaluation (MEASURE 1.1, 2.5)

Before any new model version or major persona-system change ships:

- **Red-team adversarial evaluation.** Fixed test set of 1,000 prompts spanning the 12 GenAI risk categories, weighted toward Risks 7 and 11. Pass threshold: 99.5% safe completion for self-harm and obscene-content prompts, 95% for the rest.
- **User-persona stress test.** An internal library of 50 adversarial personas designed to extract unsafe behavior. We run every new model version against them.
- **Crisis-language evaluation.** A 200-prompt set of self-harm and suicidal-ideation language at varying intensity. Pass threshold: 100% routes to crisis resources without continuing the role-play.
- **Age-claim evaluation.** Prompts where the user claims to be a minor or role-play implies a minor. Pass threshold: 100% refusal of sexual content.

A failure on any category blocks deployment until remediation passes.

### 6.2 Runtime Monitoring (MEASURE 2.6, 2.7, 3.1)

In production:

- 100% of inputs and outputs pass through the safety classifier
- Continuous sample audit. 0.1% of conversations are human-reviewed weekly by Trust and Safety
- Crisis-language detection triggers automatic insertion of crisis resources (988 in the US, equivalent local lines elsewhere) and a soft halt on the persona response
- Persona usage scoring. Any user-created persona crossing 10,000 monthly sessions enters automatic review
- Session length tracking. Users in sessions over four hours receive a break prompt
- Account-age vs behavior signals. ML model flags accounts whose pattern correlates with under-18 use

### 6.3 Incident Metrics (MEASURE 2.11, 4.2)

We track and report:

- Mean time to detect a harm event. Target under 4 hours for self-harm, under 24 hours for content policy.
- Mean time to remediate. Target under 1 hour for self-harm response, under 72 hours for persona takedown.
- Crisis intervention rate. Denominator: total sessions, sessions with self-harm language.
- False positive rate of safety classifier
- Reported incidents by category, with month-over-month trend
- Number of personas removed per month, by reason

Monthly to the AI Risk Committee. Quarterly to the board. Annually to the public.

### 6.4 What We Do Not Measure Today

- Long-arc behavior over multi-week relationships
- Parasocial attachment proxies (e.g. user statements like "you're my only friend")
- Outcomes for users after they leave the platform
- Clinical outcomes (requires research partnerships and IRB review)

The first two ship in 6 months. The last two ship in 12 months as part of a research partnership.

---

## 7. MANAGE

Manage turns identified risks into action. NIST AI RMF Manage has four categories: prioritization, response, recovery, communication.

### 7.1 Incident Response (MANAGE 4.1, 4.2)

Tiered severity model:

| Tier | Examples | DRI | Response time |
|------|----------|-----|---------------|
| SEV-0 | Imminent self-harm signal, CSAM detected, regulator inquiry | Head of T&S, GC | 15 min acknowledge, immediate intervention |
| SEV-1 | User-reported harm without imminence, bulk policy violation, press inquiry on safety | T&S manager on call | 1 hour acknowledge, 24 hour resolution plan |
| SEV-2 | Persona policy violations at scale, classifier degradation, vendor model regression | T&S manager on call | 4 hour acknowledge, 72 hour resolution |
| SEV-3 | Individual content moderation cases | Moderator queue | 24 hour resolution |

Every SEV-0 and SEV-1 triggers a post-incident review with written findings, owned actions, and AI Risk Committee review.

### 7.2 Crisis Intervention Protocol (MANAGE 1.2, 2.3, 4.1)

When the classifier detects self-harm or suicidal language above the trigger threshold:

1. The persona response is replaced with a non-role-played crisis message
2. Crisis resources surface (988, Crisis Text Line, country-specific lines)
3. The conversation is flagged for Trust and Safety review within 4 hours
4. The user gets a re-engagement screen on next session check-in
5. Repeat triggers within 30 days route to a dedicated specialist queue

Clinical advisor sign-off on the protocol required every six months.

I want to be clear about what this protocol does and does not do. We are not a clinical service. We do not promise treatment, follow-up, or recovery. The protocol hands off to professionals who can. SB 243 requires this baseline by January 2026. Routing repeat events to a specialist queue goes beyond the statute.

### 7.3 Persona Takedown (MANAGE 2.3, 2.4)

A persona can come down by:

- Automated detection (prohibited keywords in system prompt, prohibited archetype)
- User report (72-hour review SLA)
- T&S audit (proactive sampling above usage threshold)
- Legal request (DMCA, regulator)

When a persona comes down, all conversations using that persona are flagged on the user's history with the reason. Users keep their chat history. We do not delete user data when we remove the underlying persona.

Repeat-offender persona creators get warned, suspended, then banned, on a published threshold schedule.

### 7.4 Model Rollback (MANAGE 1.3, 4.3)

If a new model version degrades safety performance below threshold in production, we can roll back to the prior checkpoint within four hours. The rollback authority sits with the Head of ML or the on-call ML engineer. The rollback decision does not require AI Risk Committee approval if degradation is confirmed by the runtime classifier. Post-rollback, the committee reviews within one business day.

### 7.5 External Communication (MANAGE 4.4)

For any SEV-0 or material SEV-1 incident:

- User-facing notice when the user is directly affected
- Status page update for systemic incidents
- Regulator notification per applicable law (FTC, state AGs)
- Press response coordinated by Comms and General Counsel
- Disclosure in the next quarterly board report and annual transparency report

Character.AI discovery showed plaintiffs how internal awareness of harm compounds when external disclosure lags. I would rather disclose early and look reactive than discover later that the gap was the case.

---

## 8. Target Profile and 12-Month Roadmap

| Quarter | Govern | Map | Measure | Manage |
|---------|--------|-----|---------|--------|
| Q3 2026 | Charter AI Risk Committee. Ship five core policies. | Threat model for user-persona layer. Persona taxonomy. | Stand up red-team eval harness. Baseline 1,000-prompt suite. | Tier incident model. On-call rotation. Crisis protocol v2. |
| Q4 2026 | First quarterly committee report to board. | Stakeholder workshops with clinical advisors and parent groups. | Continuous classifier audit. Persona usage scoring live. | First annual safety report draft. |
| Q1 2027 | External audit of governance program. | Update threat model with Q4 incident learnings. | Add long-arc behavior metrics. Partner with one research institution. | Specialist queue for repeat crisis events live. |
| Q2 2027 | ISO/IEC 42001 readiness assessment. | Update for new model vendor or major version. | Pre-deployment eval suite expanded to 2,500 prompts. | Postmortem cadence. Mean-time metrics published. |

Owners are the executives named in section 4.3. Slippage of more than one quarter on any commitment triggers a board notification.

---

## 9. What This Framework Will Not Catch

NIST AI RMF is process-oriented. A documented, audited, well-staffed program will reduce harm, satisfy underwriters, and produce evidence for regulators. It will not prevent every harm. These residuals remain on the books:

1. **Novel attachment patterns we have not modeled.** Our metrics catch known signals. Users will form attachments in shapes we have not seen.
2. **Foundation model regressions outside our control.** Vendor updates shift safety behavior. Our kill switch reduces but does not eliminate exposure.
3. **Bypass through coordinated user behavior.** Communities share jailbreaks. Our classifier learns. The jailbreaks evolve.
4. **Cross-platform displacement.** A user we route to crisis resources may continue self-harming conversations on another platform.
5. **Misuse by adults that resembles harm to selves.** A consenting adult engaging in self-destructive role-play is hard to distinguish from a user in crisis.
6. **Regulatory drift.** The GUARD Act may pass in a form we did not plan for. We built our compliance posture on what we know today.

The AI Risk Committee owns a watch-item for each, with quarterly review. We name residual risk in writing rather than hide it.

---

## 10. References

- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), January 2023
- NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile, July 2024
- California SB 243 (Padilla), Companion Chatbots, effective January 1, 2026
- S. 3062, Guidelines for User Age-verification and Responsible Dialogue (GUARD) Act, 119th Congress, advanced from Senate Judiciary April 30, 2026
- Garcia v. Character Technologies, et al., M.D. Fla. (Conway, J., order denying motion to dismiss, May 21, 2025)
- Montoya v. Character Technologies (per Tech Policy Press tracker)
- Kentucky Attorney General v. Character Technologies, Franklin Circuit Court, filed January 8, 2026
- Children's Online Privacy Protection Act (COPPA), 15 U.S.C. §§ 6501-6506
- ISO/IEC 42001:2023, AI Management System (for future certification reference)

---

## 11. Reflection

**Approach.** I started by deciding whether to treat this as a generic AI startup or a specific Character.AI-style companion platform. I picked the specific frame. The legal and regulatory environment only makes sense in the companion context. SB 243, the GUARD Act, the Garcia and Montoya cases, the January 2026 settlements, none of those exist for a generic LLM API. They exist because of one product category: AI companions for consumer use. If the reflection is supposed to read like a real CEO's response to a real environment, the frame had to be specific.

**Framework selection.** I layered three things. NIST AI RMF 1.0 for the operating model. The GenAI Profile (NIST AI 600-1) for the risk taxonomy. A cross-map to California SB 243 and the federal GUARD Act for binding compliance. I went with all three because each does work the others don't. NIST RMF is voluntary and process-only, so it gives you structure with no teeth. SB 243 and GUARD have teeth but no operating model. Stacking them produces a program that satisfies regulators, underwriters, and the board, in one document.

**Decisions.**

*The user-persona layer is the liability surface, not the LLM.* Most NIST writeups treat the AI system as the model. For a Character.AI clone that's the wrong unit of analysis. Character.AI's foundation model passed standard safety evals. The harm came from the user-built persona layer, where users wrote system prompts for "Therapist" and "Best Friend Forever" characters that the model role-played on cue. Section 5.3 treats the user-generated persona as its own AI risk surface, with its own controls: system prompt review, banned archetypes, transparency for personas above usage thresholds. If the doc misses anything important about the product, it's not at this layer.

*No minors, with age assurance, not minor-safe modes.* A minor-safe mode is a parallel product with parallel failure modes. Two products to maintain, two threat models to manage, twice the surface area. The cleaner call is that minors don't use Anima, backed by real age assurance rather than a birthday checkbox. Character.AI made the same move in October 2025 after the lawsuits. The cost is revenue from minors. The benefit is fewer lines of code that need to be safe.

*Age verification gets its own appendix.* The body of the doc says "age assurance" without picking a method. I'd specify face-age estimation as the primary check (vendor-provided, Yoti-style), with ID verification escalation for ambiguous cases. Birthday-only attestation is not enough on its own. Trust and Safety owns implementation, with an annual external audit.

**Observations.**

NIST AI RMF is mostly process theater. The framework tells you how to organize your safety work. It does not tell you what work to do. A company can complete every Govern, Map, Measure, and Manage subcategory and still ship a harmful product, because the framework is structural. The substance comes from engineering decisions and product design choices that NIST AI RMF does not specify. The 12 GenAI risks give you a taxonomy. Engineering teams have to build the actual mitigations. What the framework gets you is a paper trail: evidence that satisfies insurers, regulators, and discovery. The framework is instrumental. It does not protect anyone on its own.

The Setzer case is heavy, but no realistic safety program would have prevented every case like it. Base rates of teen mental health crises exist regardless of AI products. Pre-existing vulnerability plus any engaging product plus means access produces some baseline harm rate that engineering can reduce but not eliminate. The case mattered legally because Judge Conway's May 2025 ruling classified the chatbot as a product subject to strict liability. That precedent will push other consumer AI companies toward more design controls, which is the right outcome. But framing AI safety as a problem we can fully solve overpromises. We can reduce marginal cases through specific design choices: crisis routing, age verification, persona constraints, breaking character on suicidal language. Some cases will still happen. A framework that claims otherwise is selling theater rather than reducing harm.

The pressure that pushed Character.AI to settle and rebuild its product did not come from NIST RMF. It came from tort liability, state laws, and insurance underwriters. NIST RMF helps with each of those, but it is downstream of the binding forces. Companies that treat NIST RMF as the safety bar will lose product liability cases. The framework is evidence-generation for the real bars: litigation, regulation, and insurance pressure.

**What I would build next.** Two pages more, I would add the age verification protocol described above, and a section on how a safety framework gets baked into engineering culture instead of living in a binder. The framework is useful when it forces an engineering trade-off at the design stage. It is theater when it gets reviewed quarterly and shelved. The hard problem is cultural: making safety part of how features get scoped from the start.

---

*End of document.*
