# Lesson 5: The Lifecycle Control Framework

*Governance becomes real in the lifecycle: one set of stages and gates for every AI system, an inventory that finds everything, tiering that sets the rigour, and the monitoring, incident and vendor controls most firms still lack.*

---

## Checked at the door, then forgotten

In 2026 most UK financial firms checked their AI carefully before it went live. Human approval, pre-deployment review and vendor due diligence were each reported by more than 90% of the firms in the Bank of England and FCA survey. Then most of them stopped watching. Ongoing monitoring, data leakage testing and periodic review were each reported by only around half.

That pattern, rigour at the door and silence afterwards, is the most important weakness in current practice, and the lifecycle exists to fix it. Every AI system passes through the same stages and gates, and its risk tier decides how demanding each gate is. Seven practices carry most of the weight: a complete inventory, consistent tiering, integrated impact assessment, independent validation, gated approval, monitoring of real-world outcomes and rehearsed incident response, with bought AI held to the same standard as AI built in-house.

By the end of this lesson you will be able to run a stage-gate lifecycle, tier AI risk consistently, specify proportionate validation, close the gap between pre- and post-deployment controls, manage AI incidents and govern third-party AI.

---

## The stage-gate lifecycle

<svg viewBox="0 0 680 304" width="100%" role="img" aria-label="The AI lifecycle in eight stages with four gates. Intake, where the system is registered and tiered, passes gate G0 to design and impact assessment, then gate G1 to build and test, then gate G2 to independent validation, then gate G3 to a staged deployment. Live systems are monitored for drift and outcomes, reviewed and revalidated, and finally retired with records archived. A material change or drift sends a system back to design for reassessment." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Every AI system passes the same gates; its tier sets how heavy each one is</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Lifecycle stages with gates G0 to G3; a material change or drift sends a system back to design</text>
<rect x="20" y="74" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="86" y="95" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Intake</text>
<text x="86" y="114" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">register and tier</text>
<rect x="190" y="74" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="256" y="95" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Design</text>
<text x="256" y="114" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">assess impact</text>
<rect x="360" y="74" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="426" y="95" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Build and test</text>
<text x="426" y="114" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">document, evaluate</text>
<rect x="528" y="74" width="132" height="56" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="528" y="74" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="594" y="95" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Validate</text>
<text x="594" y="114" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">independent check</text>
<rect x="20" y="214" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="86" y="235" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Retire</text>
<text x="86" y="254" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">archive and delete</text>
<rect x="190" y="214" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="256" y="235" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Review</text>
<text x="256" y="254" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">revalidate or exit</text>
<rect x="360" y="214" width="132" height="56" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.08"/>
<rect x="360" y="214" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="426" y="235" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Monitor</text>
<text x="426" y="254" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">drift and outcomes</text>
<rect x="528" y="214" width="132" height="56" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="594" y="235" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Deploy</text>
<text x="594" y="254" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">staged rollout</text>
<line x1="152" y1="102" x2="162" y2="102" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<line x1="180" y1="102" x2="187" y2="102" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="187,102 181.5,104.4 181.5,99.6" fill="currentColor" fill-opacity="0.5"/>
<polygon points="171,93 180,102 171,111 162,102" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.25" stroke="#2a78d6" stroke-width="1.6"><title>Gate G0</title></polygon>
<text x="171" y="86" font-size="12" fill="currentColor" text-anchor="middle" font-weight="700">G0</text>
<line x1="322" y1="102" x2="332" y2="102" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<line x1="350" y1="102" x2="357" y2="102" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="357,102 351.5,104.4 351.5,99.6" fill="currentColor" fill-opacity="0.5"/>
<polygon points="341,93 350,102 341,111 332,102" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.25" stroke="#2a78d6" stroke-width="1.6"><title>Gate G1</title></polygon>
<text x="341" y="86" font-size="12" fill="currentColor" text-anchor="middle" font-weight="700">G1</text>
<line x1="492" y1="102" x2="501" y2="102" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<line x1="519" y1="102" x2="525" y2="102" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="525,102 519.5,104.4 519.5,99.6" fill="currentColor" fill-opacity="0.5"/>
<polygon points="510,93 519,102 510,111 501,102" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.25" stroke="#2a78d6" stroke-width="1.6"><title>Gate G2</title></polygon>
<text x="510" y="86" font-size="12" fill="currentColor" text-anchor="middle" font-weight="700">G2</text>
<line x1="594" y1="130" x2="594" y2="160" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="594,161 603,170 594,179 585,170" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.25" stroke="#2a78d6" stroke-width="1.6"><title>Gate G3</title></polygon>
<text x="610" y="174" font-size="12" fill="currentColor" font-weight="700">G3</text>
<line x1="594" y1="180" x2="594" y2="211" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="594,211 591.6,205.5 596.4,205.5" fill="currentColor" fill-opacity="0.5"/>
<line x1="526" y1="242" x2="495" y2="242" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="495,242 500.5,239.6 500.5,244.4" fill="currentColor" fill-opacity="0.5"/>
<line x1="358" y1="242" x2="325" y2="242" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="325,242 330.5,239.6 330.5,244.4" fill="currentColor" fill-opacity="0.5"/>
<line x1="188" y1="242" x2="155" y2="242" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="155,242 160.5,239.6 160.5,244.4" fill="currentColor" fill-opacity="0.5"/>
<line x1="256" y1="212" x2="256" y2="134" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.6" stroke-dasharray="4 4"/>
<polygon points="256,134 258.4,139.5 253.6,139.5" fill="currentColor" fill-opacity="0.6"/>
<text x="246" y="150" font-size="11" fill="currentColor" text-anchor="end" opacity="0.75">material change</text>
<text x="246" y="165" font-size="11" fill="currentColor" text-anchor="end" opacity="0.75">or drift: reassess</text>
<text x="426" y="296" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.7">Post-implementation review at about 90 days</text>
</svg>

> **Framework: Stage-Gate.** Robert Cooper's Stage-Gate model, from new-product development, separates **stages**, where work happens, from **gates**, where decisions happen. Each gate asks one question, demands evidence proportionate to the stakes, and ends in go, kill, hold or recycle. Its lesson for AI governance: never let a gate turn into a stage. A gate that keeps doing the work instead of deciding becomes the queue everybody hates.

| Gate | The question it answers | Tier 1 evidence | Tier 3 evidence |
| --- | --- | --- | --- |
| G0: Register | Is the system in the inventory with a named owner and a preliminary tier? | Full registration and tiering rationale | Registration |
| G1: Approve to build | Is there a business case, an impact assessment, lawful and suitable data, and an oversight design? | Business case, integrated impact assessment, data approval, oversight design, Council decision | A pre-approved pattern, a short assessment, product owner approval |
| G2: Ready to validate | Is the system documented, and has it passed its own tests? | System card, evaluation and fairness results, red-team findings | Automated test suite passed |
| G3: Approve to deploy | Has independent validation passed, and has the owner accepted the residual risk? | Validation report, residual-risk acceptance, rollout plan, tested kill switch, Council decision | Platform checks passed, product owner sign-off |
| Review at about 90 days | Are real-world outcomes as expected? | Formal review to the Council | Dashboard check by the product owner |

---

## Inventory: you cannot govern what you cannot see

The inventory, or AI system register, is the foundation of everything else. It should record every AI system, including models embedded in purchased software, generative AI tools, agents and end-user tools that touch sensitive data. Banks within SS1/23 already keep a model inventory; extend it rather than building a second one.

Self-declaration will never find everything, so combine five discovery routes: the intake process; procurement triggers on any contract that mentions AI or machine learning; network and SaaS discovery through security tools; scanning code repositories for calls to model APIs; and expense and card data that reveal personal subscriptions. Third-party AI made up 39% of reported systems and 53% of high-materiality systems in the 2026 survey, so vendor discovery is not optional.

> **Tip.** For each system, the register needs an ID, name, owner, risk tier, lifecycle stage, business unit, autonomy level, build or buy, vendor, EU AI Act category, personal data, customer-facing and safety-related flags, whether monitoring is live, the last and next validation dates, and a one-line purpose. The field kit workbook in Lesson 15 has the template with eight worked rows.

---

## Risk tiering in two steps

Tier in two steps. First, **classify** the system against external rules: its category under the EU AI Act, whether it is a model within SS1/23, whether it makes solely automated significant decisions under data protection law, and whether it affects consumer outcomes or process safety. Second, **score** its inherent risk on six dimensions, each from 1 to 5: severity of impact; autonomy; scale and reach; opacity and complexity; sensitivity of the data; and novelty. Weight the scores (the field kit uses 30%, 20%, 15%, 15%, 10% and 10%) and cut at 3.8 for Tier 1, 3.0 for Tier 2 and 2.0 for Tier 3.

**Override rules** keep the method honest: any system that is high-risk under the EU AI Act, safety-related, or able to move money without human approval is Tier 1 whatever its score. Consistency matters as much as method; the PRA has observed wide variation in tiering across the industry, which leads to inconsistent risk management.

**Pause and predict.** A goodwill refund agent scores 3.45 on the six dimensions, squarely in the Tier 2 band. What tier is it?

<details>
<summary>Show the answer</summary>

**Tier 1.** It can move money without human approval, so the override applies whatever its score. A CV screening tool with the same 3.45 is also Tier 1, because recruitment is high-risk under the EU AI Act.

</details>

<svg viewBox="0 0 680 380" width="100%" role="img" aria-label="Dot plot of ten AI systems scored on six weighted dimensions, against tier cut-offs of 3.8 for Tier 1, 3.0 for Tier 2 and 2.0 for Tier 3. Scores and final tiers: Credit decisioning 4.15, Tier 1; Setpoint optimisation (energy) 3.85, Tier 1; Customer service assistant 3.70, Tier 2; Fraud-case agent (A1) 3.45, Tier 2; Goodwill refund agent (A3) 3.45, Tier 1; CV screening support 3.45, Tier 1; Maintenance advisory (energy) 2.50, Tier 3; Staff knowledge assistant 2.35, Tier 3; Coding assistant 2.30, Tier 3; Meeting notes 1.65, Tier 4. Two systems score in the Tier 2 band but become Tier 1 by override: the goodwill refund agent because it moves money without approval, and CV screening because it is high-risk under the EU AI Act." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Score for proportion, override for the rules</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Ten illustrative systems: weighted score from 1 to 5, the tier cut-offs, and the final tier</text>
<text x="266.9" y="62" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Tier 4</text>
<rect x="301.7" y="68" width="69.7" height="266" class="vf2" fill="#eb6834" fill-opacity="0.05"/>
<text x="336.6" y="62" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Tier 3</text>
<rect x="371.4" y="68" width="55.8" height="266" class="vf2" fill="#eb6834" fill-opacity="0.1"/>
<text x="399.3" y="62" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Tier 2</text>
<rect x="427.2" y="68" width="48.8" height="266" class="vf2" fill="#eb6834" fill-opacity="0.17"/>
<text x="451.6" y="62" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Tier 1</text>
<line x1="427.2" y1="68" x2="427.2" y2="334" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<line x1="371.4" y1="68" x2="371.4" y2="334" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<line x1="301.7" y1="68" x2="301.7" y2="334" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<text x="496" y="62" font-size="11.5" fill="currentColor" font-weight="600">Final tier</text>
<text x="220" y="88" font-size="11.5" fill="currentColor" text-anchor="end">Credit decisioning</text>
<line x1="232" y1="84" x2="476" y2="84" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="451.6" cy="84" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Credit decisioning: 4.15</title></circle>
<text x="461.6" y="88" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">4.15</text>
<text x="496" y="88" font-size="11.5" fill="currentColor" font-weight="600">Tier 1</text>
<text x="220" y="114" font-size="11.5" fill="currentColor" text-anchor="end">Setpoint optimisation (energy)</text>
<line x1="232" y1="110" x2="476" y2="110" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="430.7" cy="110" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Setpoint optimisation (energy): 3.85</title></circle>
<text x="440.7" y="114" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">3.85</text>
<text x="496" y="114" font-size="11.5" fill="currentColor" font-weight="600">Tier 1</text>
<text x="220" y="140" font-size="11.5" fill="currentColor" text-anchor="end">Customer service assistant</text>
<line x1="232" y1="136" x2="476" y2="136" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="420.2" cy="136" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Customer service assistant: 3.70</title></circle>
<text x="430.2" y="140" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">3.70</text>
<text x="496" y="140" font-size="11.5" fill="currentColor">Tier 2</text>
<text x="220" y="166" font-size="11.5" fill="currentColor" text-anchor="end">Fraud-case agent (A1)</text>
<line x1="232" y1="162" x2="476" y2="162" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="402.8" cy="162" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Fraud-case agent (A1): 3.45</title></circle>
<text x="412.8" y="166" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">3.45</text>
<text x="496" y="166" font-size="11.5" fill="currentColor">Tier 2</text>
<text x="220" y="192" font-size="11.5" fill="currentColor" text-anchor="end">Goodwill refund agent (A3)</text>
<line x1="232" y1="188" x2="476" y2="188" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="402.8" cy="188" r="5.5" class="vf8 vring" fill="#e34948" stroke="#ffffff" stroke-width="2"><title>Goodwill refund agent (A3): 3.45</title></circle>
<text x="412.8" y="192" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">3.45</text>
<text x="496" y="192" font-size="11.5" fill="currentColor" font-weight="600">Tier 1</text>
<text x="542" y="192" font-size="10.5" fill="currentColor" opacity="0.75">override: moves money</text>
<text x="220" y="218" font-size="11.5" fill="currentColor" text-anchor="end">CV screening support</text>
<line x1="232" y1="214" x2="476" y2="214" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="402.8" cy="214" r="5.5" class="vf8 vring" fill="#e34948" stroke="#ffffff" stroke-width="2"><title>CV screening support: 3.45</title></circle>
<text x="412.8" y="218" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">3.45</text>
<text x="496" y="218" font-size="11.5" fill="currentColor" font-weight="600">Tier 1</text>
<text x="542" y="218" font-size="10.5" fill="currentColor" opacity="0.75">override: EU high-risk</text>
<text x="220" y="244" font-size="11.5" fill="currentColor" text-anchor="end">Maintenance advisory (energy)</text>
<line x1="232" y1="240" x2="476" y2="240" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="336.6" cy="240" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Maintenance advisory (energy): 2.50</title></circle>
<text x="346.6" y="244" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">2.50</text>
<text x="496" y="244" font-size="11.5" fill="currentColor">Tier 3</text>
<text x="220" y="270" font-size="11.5" fill="currentColor" text-anchor="end">Staff knowledge assistant</text>
<line x1="232" y1="266" x2="476" y2="266" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="326.1" cy="266" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Staff knowledge assistant: 2.35</title></circle>
<text x="336.1" y="270" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">2.35</text>
<text x="496" y="270" font-size="11.5" fill="currentColor">Tier 3</text>
<text x="220" y="296" font-size="11.5" fill="currentColor" text-anchor="end">Coding assistant</text>
<line x1="232" y1="292" x2="476" y2="292" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="322.6" cy="292" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Coding assistant: 2.30</title></circle>
<text x="332.6" y="296" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">2.30</text>
<text x="496" y="296" font-size="11.5" fill="currentColor">Tier 3</text>
<text x="220" y="322" font-size="11.5" fill="currentColor" text-anchor="end">Meeting notes</text>
<line x1="232" y1="318" x2="476" y2="318" stroke="currentColor" stroke-width="1" stroke-opacity="0.08"/>
<circle cx="277.3" cy="318" r="5.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>Meeting notes: 1.65</title></circle>
<text x="287.3" y="322" font-size="10.5" fill="currentColor" opacity="0.7" style="font-variant-numeric:tabular-nums">1.65</text>
<text x="496" y="322" font-size="11.5" fill="currentColor">Tier 4</text>
<text x="232" y="358" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.6">1</text>
<text x="301.7" y="358" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.6">2</text>
<text x="371.4" y="358" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.6">3</text>
<text x="441.1" y="358" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.6">4</text>
<text x="354" y="374" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.7">weighted score: impact 30%, autonomy 20%, scale 15%, opacity 15%, data 10%, novelty 10%</text>
</svg>

| Tier | Typical examples | Minimum controls |
| --- | --- | --- |
| 1. Critical | Credit decisioning, agents that move money, AI in safety-related operations, trading algorithms | Full independent validation, integrated impact assessment, Council approval, staged rollout, continuous monitoring, annual revalidation, red-teaming for generative AI |
| 2. High | Customer-facing generative AI with human review, fraud detection, support for HR screening | Proportionate validation, business unit committee approval, quarterly monitoring review |
| 3. Moderate | Internal decision support, staff assistants on the approved platform | Pre-approved pattern, automated tests, product owner approval, platform monitoring |
| 4. Low | Personal productivity tools on approved platforms | Acceptable use policy and registration |

> **Try this prompt.** Pressure-test a tiering call before it goes to committee.
>
> ```prompt
> Act as a second-line AI risk reviewer. Tier this system with a two-step method.
> System: [purpose, users, decisions it influences, autonomy, data used, scale, build or buy].
> Step 1: say whether it is high-risk under the EU AI Act, a model under PRA SS1/23, a solely automated significant decision under UK GDPR, or safety-related.
> Step 2: score impact, autonomy, scale, opacity, data sensitivity and novelty from 1 to 5, with one line of reasoning each.
> Apply weights of 30, 20, 15, 15, 10 and 10 percent, cut-offs of 3.8, 3.0 and 2.0, and the override rules.
> Then argue the case for one tier higher, and tell me what evidence would settle it.
> ```

---

## One assessment, many outputs

Apply the map-once principle to assessments. A single integrated assessment, structured on ISO/IEC 42005, can produce the data protection impact assessment, the fundamental rights impact assessment required of EU deployers of credit-scoring and insurance-pricing systems, an equality analysis and, for energy companies, the AI input to the safety case. Four separate processes with four templates guarantee duplication and inconsistency. Reassess whenever the system's use, data or legal context changes materially.

---

## Design and build controls

- **Data.** Establish provenance, lawful basis, quality, lineage and representativeness before training or retrieval begins. Most AI failures start as data failures.
- **Fairness.** Define the protected characteristics and their likely proxies, choose metrics and thresholds before testing, and record the trade-offs.
- **Explainability.** Match the method to the audience: a customer needs reasons in plain language, a validator needs model mechanics, a regulator needs both.
- **Human oversight.** Decide where the human stands, and give them the competence, time and authority to disagree with the system, or the oversight is theatre.
- **Security.** Threat-model every Tier 1 and Tier 2 system using MITRE ATLAS and the OWASP lists alongside classic methods.
- **Documentation.** Keep a system card for every system above Tier 4: purpose, data, design choices, limitations, test results, oversight design and owner.

<svg viewBox="0 0 680 250" width="100%" role="img" aria-label="Three designs for human oversight. Human in the loop: the AI recommends and a person approves every decision, used for credit declines or regulated advice. Human on the loop: the AI acts and a person supervises with the power to intervene, used for fraud blocking or customer service. Human over the loop: a person sets limits and reviews samples while the AI acts within them, used for low-risk, high-volume tasks. Oversight is only real if the human has the competence, time and authority to disagree." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">In, on or over the loop: decide where the human stands</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Three oversight designs; each needs a human with the competence, time and authority to disagree</text>
<rect x="20" y="50" width="206" height="188" rx="8" class="vf5" fill="#e87ba4" fill-opacity="0.06"/>
<rect x="20" y="50" width="206" height="188" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="34" y="72" font-size="13" fill="currentColor" font-weight="600">In the loop</text>
<text x="34" y="89" font-size="11" fill="currentColor" opacity="0.75">Approves every decision</text>
<rect x="34" y="104" width="178" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.12"/>
<rect x="34" y="104" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="123" y="120" font-size="11.5" fill="currentColor" text-anchor="middle">AI recommends</text>
<line x1="123" y1="129" x2="123" y2="137" stroke="currentColor" stroke-width="1.1" stroke-opacity="0.5"/>
<polygon points="123,137 121,132.4 125,132.4" fill="currentColor" fill-opacity="0.5"/>
<rect x="34" y="138" width="178" height="24" rx="12" class="vf5" fill="#e87ba4" fill-opacity="0.12"/>
<rect x="34" y="138" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="123" y="154" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Human approves</text>
<line x1="123" y1="163" x2="123" y2="171" stroke="currentColor" stroke-width="1.1" stroke-opacity="0.5"/>
<polygon points="123,171 121,166.4 125,166.4" fill="currentColor" fill-opacity="0.5"/>
<rect x="34" y="172" width="178" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.12"/>
<rect x="34" y="172" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="123" y="188" font-size="11.5" fill="currentColor" text-anchor="middle">Action</text>
<text x="34" y="228" font-size="11" fill="currentColor" opacity="0.75" font-style="italic">Credit declines, regulated advice</text>
<rect x="237" y="50" width="206" height="188" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="251" y="72" font-size="13" fill="currentColor" font-weight="600">On the loop</text>
<text x="251" y="89" font-size="11" fill="currentColor" opacity="0.75">Supervises; can intervene</text>
<rect x="251" y="104" width="178" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.12"/>
<rect x="251" y="104" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="340" y="120" font-size="11.5" fill="currentColor" text-anchor="middle">AI acts</text>
<line x1="340" y1="129" x2="340" y2="137" stroke="currentColor" stroke-width="1.1" stroke-opacity="0.5"/>
<polygon points="340,137 338,132.4 342,132.4" fill="currentColor" fill-opacity="0.5"/>
<rect x="251" y="138" width="178" height="24" rx="12" class="vf5" fill="#e87ba4" fill-opacity="0.12"/>
<rect x="251" y="138" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="340" y="154" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Human watches</text>
<line x1="340" y1="163" x2="340" y2="171" stroke="currentColor" stroke-width="1.1" stroke-opacity="0.5"/>
<polygon points="340,171 338,166.4 342,166.4" fill="currentColor" fill-opacity="0.5"/>
<rect x="251" y="172" width="178" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.12"/>
<rect x="251" y="172" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="340" y="188" font-size="11.5" fill="currentColor" text-anchor="middle">Can intervene</text>
<text x="251" y="228" font-size="11" fill="currentColor" opacity="0.75" font-style="italic">Fraud blocks, customer service</text>
<rect x="454" y="50" width="206" height="188" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="468" y="72" font-size="13" fill="currentColor" font-weight="600">Over the loop</text>
<text x="468" y="89" font-size="11" fill="currentColor" opacity="0.75">Sets limits; reviews samples</text>
<rect x="468" y="104" width="178" height="24" rx="12" class="vf5" fill="#e87ba4" fill-opacity="0.12"/>
<rect x="468" y="104" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="557" y="120" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Human sets limits</text>
<line x1="557" y1="129" x2="557" y2="137" stroke="currentColor" stroke-width="1.1" stroke-opacity="0.5"/>
<polygon points="557,137 555,132.4 559,132.4" fill="currentColor" fill-opacity="0.5"/>
<rect x="468" y="138" width="178" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.12"/>
<rect x="468" y="138" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="557" y="154" font-size="11.5" fill="currentColor" text-anchor="middle">AI acts within</text>
<line x1="557" y1="163" x2="557" y2="171" stroke="currentColor" stroke-width="1.1" stroke-opacity="0.5"/>
<polygon points="557,171 555,166.4 559,166.4" fill="currentColor" fill-opacity="0.5"/>
<rect x="468" y="172" width="178" height="24" rx="12" class="vf5" fill="#e87ba4" fill-opacity="0.12"/>
<rect x="468" y="172" width="178" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="557" y="188" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Samples reviewed</text>
<text x="468" y="228" font-size="11" fill="currentColor" opacity="0.75" font-style="italic">High-volume, low-risk tasks</text>
</svg>

---

## Independent validation, then a staged deployment

Independent validation is the heart of model risk management and the strongest single control for Tier 1 systems: conceptual soundness, data, performance, outcomes analysis and benchmarking, carried out by people who did not build the system. AI stretches the classic toolkit, because cross-validation and back-testing are often less effective, and models that recalibrate themselves can drift beyond their approved appetite. For generative AI, validation adds evaluation against a curated "golden" test set, measurement of groundedness and hallucination, jailbreak and prompt-injection testing, and structured red-teaming. For agents, it adds task-completion accuracy, policy compliance and correct use of tools across varied scenarios.

Deploy in stages: **shadow mode**, where the system runs beside the existing process without acting; a limited pilot; then scale. Test the kill switch before go-live, not after the first incident, and meet the transparency duties that have applied in the EU since 2 August 2026.

---

## Monitoring: close the post-deployment gap

<svg viewBox="0 0 680 262" width="100%" role="img" aria-label="Bar chart from the 2026 Bank of England and FCA survey, showing ranges because the report gives ranges. Controls before deployment, human approval, pre-deployment review and vendor due diligence, were each reported by more than 90 percent of participating firms. Controls after deployment, ongoing monitoring, data leakage testing and periodic review, were each reported by only around half. Firms check AI at the door and then stop watching it." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Firms check AI at the door, then stop watching it</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Share of participating firms using each control, 2026. The report gives ranges, shown as ranges</text>
<line x1="230" y1="56" x2="230" y2="222" stroke="currentColor" stroke-width="1" stroke-opacity="0.45"/>
<text x="230" y="238" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">0%</text>
<line x1="332.5" y1="56" x2="332.5" y2="222" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="332.5" y="238" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">25%</text>
<line x1="435" y1="56" x2="435" y2="222" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="435" y="238" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">50%</text>
<line x1="537.5" y1="56" x2="537.5" y2="222" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="537.5" y="238" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">75%</text>
<line x1="640" y1="56" x2="640" y2="222" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="640" y="238" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">100%</text>
<text x="218" y="77" font-size="11.5" fill="currentColor" text-anchor="end">Human approval</text>
<path d="M230,64 L596,64 Q599,64 599,67 L599,78 Q599,81 596,81 L230,81 Z" class="vf1" fill="#2a78d6"/>
<rect x="599" y="64" width="41" height="17" class="vf1" fill="#2a78d6" fill-opacity="0.3"/>
<text x="218" y="103" font-size="11.5" fill="currentColor" text-anchor="end">Pre-deployment review</text>
<path d="M230,90 L596,90 Q599,90 599,93 L599,104 Q599,107 596,107 L230,107 Z" class="vf1" fill="#2a78d6"/>
<rect x="599" y="90" width="41" height="17" class="vf1" fill="#2a78d6" fill-opacity="0.3"/>
<text x="218" y="129" font-size="11.5" fill="currentColor" text-anchor="end">Vendor due diligence</text>
<path d="M230,116 L596,116 Q599,116 599,119 L599,130 Q599,133 596,133 L230,133 Z" class="vf1" fill="#2a78d6"/>
<rect x="599" y="116" width="41" height="17" class="vf1" fill="#2a78d6" fill-opacity="0.3"/>
<text x="218" y="167" font-size="11.5" fill="currentColor" text-anchor="end">Ongoing monitoring</text>
<path d="M230,154 L411.5,154 Q414.5,154 414.5,157 L414.5,168 Q414.5,171 411.5,171 L230,171 Z" class="vf2" fill="#eb6834"/>
<rect x="414.5" y="154" width="41" height="17" class="vf2" fill="#eb6834" fill-opacity="0.3"/>
<text x="218" y="193" font-size="11.5" fill="currentColor" text-anchor="end">Data leakage testing</text>
<path d="M230,180 L411.5,180 Q414.5,180 414.5,183 L414.5,194 Q414.5,197 411.5,197 L230,197 Z" class="vf2" fill="#eb6834"/>
<rect x="414.5" y="180" width="41" height="17" class="vf2" fill="#eb6834" fill-opacity="0.3"/>
<text x="218" y="219" font-size="11.5" fill="currentColor" text-anchor="end">Periodic review</text>
<path d="M230,206 L411.5,206 Q414.5,206 414.5,209 L414.5,220 Q414.5,223 411.5,223 L230,223 Z" class="vf2" fill="#eb6834"/>
<rect x="414.5" y="206" width="41" height="17" class="vf2" fill="#eb6834" fill-opacity="0.3"/>
<text x="640" y="58" font-size="11" fill="currentColor" text-anchor="end" font-weight="600">more than 90%</text>
<text x="467.6" y="167" font-size="11" fill="currentColor" font-weight="600">around half</text>
<text x="20" y="254" font-size="10.5" fill="currentColor" opacity="0.6">Source: Bank of England and FCA, AI in UK financial services 2026 (participating firms). Lighter segments show the range.</text>
</svg>

Monitor four things for every Tier 1 and Tier 2 system: technical performance and drift; fairness over time; real-world outcomes for customers or operations; and human behaviour, such as override rates. The FCA's October 2026 paper warned that some firms watch only technical performance rather than evidencing good outcomes, and that monitoring is weak where review gaps are long or escalation triggers vague. Every monitored metric needs a **threshold, an owner and a pre-agreed action**.

---

## Incident management

Define what an AI incident is, grade it by severity, and make sure anyone can raise one. Write playbooks for the scenarios you most fear and rehearse them with the executive team: a deepfake of the CFO requesting payment, an agent acting outside its mandate, a model drifting into unfair outcomes, and a vendor changing a model without notice.

<svg viewBox="0 0 680 306" width="100%" role="img" aria-label="One AI incident can start several reporting clocks at once, shown as a ranked chart on a logarithmic time axis. Under DORA, an initial notice within 4 hours of classifying a major incident and no later than 24 hours after discovery, an intermediate report within 72 hours and a final report within a month. Under data protection law, a personal data breach within 72 hours. Under the EU AI Act, providers of high-risk systems report within 2 days for widespread infringement or critical infrastructure, 10 days where a person dies, and 15 days otherwise." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">One incident can start several reporting clocks at once</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Reporting deadlines, on a log scale from one hour to a month</text>
<line x1="318" y1="62" x2="318" y2="254" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="318" y="268" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">1h</text>
<line x1="385.5" y1="62" x2="385.5" y2="254" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="385.5" y="268" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">4h</text>
<line x1="472.8" y1="62" x2="472.8" y2="254" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="472.8" y="268" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">1 day</text>
<line x1="526.3" y1="62" x2="526.3" y2="254" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="526.3" y="268" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">3 days</text>
<line x1="584.9" y1="62" x2="584.9" y2="254" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="584.9" y="268" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">10 days</text>
<line x1="638.4" y1="62" x2="638.4" y2="254" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="638.4" y="268" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">30 days</text>
<text x="306" y="74" font-size="11.5" fill="currentColor" text-anchor="end">DORA initial notice, from classification</text>
<line x1="318" y1="70" x2="385.5" y2="70" class="vs7" stroke="#4a3aa7" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="385.5" cy="70" r="5" class="vf7 vring" fill="#4a3aa7" stroke="#ffffff" stroke-width="2"><title>DORA initial notice, from classification: 4 hours</title></circle>
<text x="394.5" y="74" font-size="10.5" fill="currentColor" font-weight="600">4 hours</text>
<text x="306" y="98" font-size="11.5" fill="currentColor" text-anchor="end">DORA initial notice, latest, from discovery</text>
<line x1="318" y1="94" x2="472.8" y2="94" class="vs7" stroke="#4a3aa7" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="472.8" cy="94" r="5" class="vf7 vring" fill="#4a3aa7" stroke="#ffffff" stroke-width="2"><title>DORA initial notice, latest, from discovery: 24 hours</title></circle>
<text x="481.8" y="98" font-size="10.5" fill="currentColor" font-weight="600">24 hours</text>
<text x="306" y="122" font-size="11.5" fill="currentColor" text-anchor="end">AI Act: widespread or critical infrastructure</text>
<line x1="318" y1="118" x2="506.5" y2="118" class="vs2" stroke="#eb6834" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="506.5" cy="118" r="5" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>AI Act: widespread or critical infrastructure: 2 days</title></circle>
<text x="515.5" y="122" font-size="10.5" fill="currentColor" font-weight="600">2 days</text>
<text x="306" y="146" font-size="11.5" fill="currentColor" text-anchor="end">Personal data breach (GDPR)</text>
<line x1="318" y1="142" x2="526.3" y2="142" class="vs5" stroke="#e87ba4" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="526.3" cy="142" r="5" class="vf5 vring" fill="#e87ba4" stroke="#ffffff" stroke-width="2"><title>Personal data breach (GDPR): 72 hours</title></circle>
<text x="535.3" y="146" font-size="10.5" fill="currentColor" font-weight="600">72 hours</text>
<text x="306" y="170" font-size="11.5" fill="currentColor" text-anchor="end">DORA intermediate report</text>
<line x1="318" y1="166" x2="526.3" y2="166" class="vs7" stroke="#4a3aa7" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="526.3" cy="166" r="5" class="vf7 vring" fill="#4a3aa7" stroke="#ffffff" stroke-width="2"><title>DORA intermediate report: 72 hours</title></circle>
<text x="535.3" y="170" font-size="10.5" fill="currentColor" font-weight="600">72 hours</text>
<text x="306" y="194" font-size="11.5" fill="currentColor" text-anchor="end">AI Act: where a person has died</text>
<line x1="318" y1="190" x2="584.9" y2="190" class="vs2" stroke="#eb6834" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="584.9" cy="190" r="5" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>AI Act: where a person has died: 10 days</title></circle>
<text x="593.9" y="194" font-size="10.5" fill="currentColor" font-weight="600">10 days</text>
<text x="306" y="218" font-size="11.5" fill="currentColor" text-anchor="end">AI Act: other serious incidents</text>
<line x1="318" y1="214" x2="604.6" y2="214" class="vs2" stroke="#eb6834" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="604.6" cy="214" r="5" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>AI Act: other serious incidents: 15 days</title></circle>
<text x="595.6" y="207" font-size="10.5" fill="currentColor" text-anchor="end" font-weight="600">15 days</text>
<text x="306" y="242" font-size="11.5" fill="currentColor" text-anchor="end">DORA final report</text>
<line x1="318" y1="238" x2="638.4" y2="238" class="vs7" stroke="#4a3aa7" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="638.4" cy="238" r="5" class="vf7 vring" fill="#4a3aa7" stroke="#ffffff" stroke-width="2"><title>DORA final report: 1 month</title></circle>
<text x="629.4" y="231" font-size="10.5" fill="currentColor" text-anchor="end" font-weight="600">1 month</text>
<rect x="20" y="289.2" width="11" height="11" rx="2" class="vf7" fill="#4a3aa7"/>
<text x="36" y="298" font-size="11" fill="currentColor" opacity="0.85">DORA, EU financial entities</text>
<rect x="197.3" y="289.2" width="11" height="11" rx="2" class="vf2" fill="#eb6834"/>
<text x="213.3" y="298" font-size="11" fill="currentColor" opacity="0.85">EU AI Act, providers of high-risk AI</text>
<rect x="425.1" y="289.2" width="11" height="11" rx="2" class="vf5" fill="#e87ba4"/>
<text x="441.1" y="298" font-size="11" fill="currentColor" opacity="0.85">Data protection</text>
</svg>

Map these clocks in advance, so that the incident team is not reading regulation at two in the morning.

> **Watch out.** The Arup deepfake worked because a video call looked and sounded right. Any control that relies on recognising a face or a voice is now weak. High-value payment instructions need verification through a separate, pre-agreed channel, whoever appears to be asking.

---

## Third-party AI

Third-party AI is where today's governance is weakest. In the 2026 survey, 81% of firms relied on vendor assurance and contracts to understand their high-materiality third-party systems, and their top governance challenges were applying model risk principles to vendor models (54%) and overseeing third-party systems (49%). Concentration is high: the top three cloud providers accounted for 79% of reported relationships and the top three model providers for 54%.

Require, in every material AI contract: limits on the vendor's use of your data, including for training; **advance notice of material model changes**; information and audit rights sufficient for validation; performance commitments and incident notification; intellectual property indemnities; transparency about sub-processors and data location; and a tested exit plan. Prefer architectures that can switch between model providers. And remember that a deployer that rebrands or substantially modifies a system can become its provider.

**Retire deliberately.** Notify users, check downstream dependencies, archive documentation and logs for the retention period, delete data according to policy, and close the inventory record. Unretired models are a classic source of unexpected behaviour years later.

> **Professor's note.** The lifecycle is a product, and the delivery teams are its customers. If it is slow, opaque or inconsistent, they will route around it, and shadow AI is the result. Design it with them, publish how it works, and improve it every quarter.

> **Coach's corner.** Publish a service level for each gate, for example five working days for Tier 3, fifteen for Tier 2 and thirty for Tier 1, then measure it and report it beside your risk metrics. The figures are illustrative; the discipline is not. Nothing builds credibility faster than a governance function that meets its own deadlines.

> **Adviser's lens.** "Inventory and tiering in 60 days" is a concrete, valuable offer: discover all AI, including AI inside vendor products; tier the top 50 systems; and deliver a prioritised gap list. It creates the baseline every later phase depends on, and usually surfaces enough surprises to justify the next phase.

---

## Check yourself

**1. Name the four gates and the question each one answers.**

<details>
<summary>Show the answer</summary>

**G0 register:** is it inventoried with an owner and a tier? **G1 approve to build:** is there a business case, impact assessment, lawful data and an oversight design? **G2 ready to validate:** is it documented and tested? **G3 approve to deploy:** has independent validation passed, and has the owner accepted the residual risk?

</details>

**2. Why tier in two steps, and which override rules apply?**

<details>
<summary>Show the answer</summary>

**External classification catches legal obligations; scoring gives proportionality.** Anything high-risk under the EU AI Act, safety-related, or able to move money without human approval is **Tier 1** whatever its score.

</details>

**3. What did the 2026 survey reveal about pre- and post-deployment controls, and how would you respond?**

<details>
<summary>Show the answer</summary>

Pre-deployment controls were above **90%**, but ongoing monitoring and periodic review were **around half**. Respond with a monitoring standard, thresholds with owners and actions, automation, and a board metric on monitoring coverage.

</details>

**4. List five clauses you would require in a contract for a material third-party AI system.**

<details>
<summary>Show the answer</summary>

Any five of: **limits on data use, including training; advance notice of model changes; information and audit rights; performance and incident commitments; IP indemnities; sub-processor and location transparency; a tested exit plan.**

</details>

**5. Which reporting obligations could a single serious AI incident trigger in an EU bank?**

<details>
<summary>Show the answer</summary>

**EU AI Act serious-incident reporting** where the bank is a provider of a high-risk system; **DORA major-incident reporting**; **personal data breach notification** within 72 hours; and notification to UK or EU supervisors.

</details>

---

## What to carry into Lesson 6

- **One lifecycle, four gates**, with the tier setting how heavy each gate is.
- **Find everything**: five discovery routes, because half of your material AI is bought.
- **Tier in two steps**, and let the override rules beat the score.
- **Close the post-deployment gap**: every monitored metric has a threshold, an owner and an action.
- **Map the reporting clocks** before the incident, and hold vendors to the same standard as your own teams.

Lesson 6 takes the lifecycle into new territory: generative AI, where the typical failure is a wrong sentence, and agents, where it is a wrong action.

---

## Go deeper

**Read**

- **Robert Cooper, *Winning at New Products* (first published 1986).** The source of Stage-Gate, and of the discipline of killing projects at gates.
- **PRA SS1/23.** Five principles; read principle 1 on inventory and tiering, and principle 4 on independent validation.

**Links**

- [Bank of England and FCA: Artificial intelligence in UK financial services, 2026](https://www.bankofengland.co.uk/report/2026/artificial-intelligence-in-uk-financial-services-2026)
- [PRA: SS1/23, model risk management principles for banks](https://www.bankofengland.co.uk/prudential-regulation/publication/2023/may/model-risk-management-principles-for-banks-ss)
- [ISO/IEC 42005:2025, AI system impact assessment](https://www.iso.org/standard/42005)
- [KPMG: beyond compliance, on model risk tiering](https://kpmg.com/xx/en/our-insights/regulatory-insights/beyond-compliance.html)
- [MITRE ATLAS: adversarial threats to AI systems](https://atlas.mitre.org/)
