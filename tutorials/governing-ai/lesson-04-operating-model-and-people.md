# Lesson 4: Operating Model and People

*Who decides, who does, who challenges and who assures: the federated model, the board's role, the accountable executive, decision rights with RAPID, and the people you must bring with you.*

---

## Governance fails at the hand-offs

When AI governance goes wrong inside a large firm, it is rarely because a committee was missing. It is because nobody knew who could say yes, who could say no, or who could switch a system off, and the questions bounced between Technology, Risk and the business until the use case died of old age or launched without an answer.

The operating model settles those questions in advance. In a large regulated enterprise the design that works is federated: one accountable executive and a central Responsible AI office set the rules and run the platform, the business units own their use cases and risks, the second line challenges, internal audit assures, and the board oversees through committees it already has.

By the end of this lesson you will be able to choose an operating model archetype, design the structures from board to delivery team, apply the Three Lines Model to AI, allocate decision rights with RAPID, and plan which stakeholders to engage and why.

---

## Three archetypes, and why federated usually wins

<svg viewBox="0 0 680 330" width="100%" role="img" aria-label="Three operating model archetypes for AI. Centralised: one central team builds, approves and runs all AI, which gives consistency but becomes a bottleneck and breeds shadow AI. Federated, highlighted: a hub sets standards and runs the platform while business spokes deliver and own their risks, giving speed with consistency, but it drifts if the hub lacks authority. Decentralised: each business governs its own AI, which is fast but inconsistent, with no enterprise view of risk." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Federated usually wins: the hub sets the rules, the businesses own the risk</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Three operating model archetypes for AI governance</text>
<rect x="20" y="58" width="206" height="262" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="123" y="82" font-size="12.5" fill="currentColor" text-anchor="middle" font-weight="600">Centralised</text>
<line x1="123" y1="146" x2="54" y2="159" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<line x1="123" y1="146" x2="123" y2="171" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<line x1="123" y1="146" x2="192" y2="159" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<circle cx="123" cy="130" r="18" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"/>
<circle cx="54" cy="168" r="8" class="vs1 vsurf" stroke="#2a78d6" stroke-width="2" fill="#ffffff"/>
<circle cx="123" cy="180" r="8" class="vs1 vsurf" stroke="#2a78d6" stroke-width="2" fill="#ffffff"/>
<circle cx="192" cy="168" r="8" class="vs1 vsurf" stroke="#2a78d6" stroke-width="2" fill="#ffffff"/>
<text x="34" y="218" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">Strength</text>
<text x="34" y="233" font-size="11" fill="currentColor" opacity="0.85">Consistency and control</text>
<text x="34" y="266" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">Failure mode</text>
<text x="34" y="281" font-size="11" fill="currentColor" opacity="0.85">A bottleneck; the business</text>
<text x="34" y="295" font-size="11" fill="currentColor" opacity="0.85">routes around it</text>
<rect x="237" y="58" width="206" height="262" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.06"/>
<rect x="237" y="58" width="206" height="262" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="340" y="82" font-size="12.5" fill="currentColor" text-anchor="middle" font-weight="600">Federated (hub and spoke)</text>
<line x1="340" y1="142" x2="271" y2="157" stroke="currentColor" stroke-width="1.4" stroke-opacity="0.55"/>
<line x1="340" y1="142" x2="340" y2="169" stroke="currentColor" stroke-width="1.4" stroke-opacity="0.55"/>
<line x1="340" y1="142" x2="409" y2="157" stroke="currentColor" stroke-width="1.4" stroke-opacity="0.55"/>
<circle cx="340" cy="130" r="13" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"/>
<circle cx="271" cy="168" r="11" class="vf3 vring" fill="#1baf7a" stroke="#ffffff" stroke-width="2"/>
<circle cx="340" cy="180" r="11" class="vf3 vring" fill="#1baf7a" stroke="#ffffff" stroke-width="2"/>
<circle cx="409" cy="168" r="11" class="vf3 vring" fill="#1baf7a" stroke="#ffffff" stroke-width="2"/>
<text x="251" y="218" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">Strength</text>
<text x="251" y="233" font-size="11" fill="currentColor" opacity="0.85">Speed with consistency;</text>
<text x="251" y="247" font-size="11" fill="currentColor" opacity="0.85">ownership stays in the business</text>
<text x="251" y="266" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">Failure mode</text>
<text x="251" y="281" font-size="11" fill="currentColor" opacity="0.85">Drift if the hub lacks authority</text>
<text x="251" y="295" font-size="11" fill="currentColor" opacity="0.85">or the spokes lack skill</text>
<rect x="454" y="58" width="206" height="262" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="557" y="82" font-size="12.5" fill="currentColor" text-anchor="middle" font-weight="600">Decentralised</text>
<circle cx="488" cy="150" r="12" class="vf3 vring" fill="#1baf7a" stroke="#ffffff" stroke-width="2"/>
<circle cx="557" cy="162" r="12" class="vf3 vring" fill="#1baf7a" stroke="#ffffff" stroke-width="2"/>
<circle cx="626" cy="150" r="12" class="vf3 vring" fill="#1baf7a" stroke="#ffffff" stroke-width="2"/>
<line x1="474" y1="128" x2="640" y2="128" stroke="currentColor" stroke-width="1" stroke-opacity="0.2" stroke-dasharray="3 4"/>
<text x="468" y="218" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">Strength</text>
<text x="468" y="233" font-size="11" fill="currentColor" opacity="0.85">Speed and local fit</text>
<text x="468" y="266" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">Failure mode</text>
<text x="468" y="281" font-size="11" fill="currentColor" opacity="0.85">Inconsistent standards,</text>
<text x="468" y="295" font-size="11" fill="currentColor" opacity="0.85">duplicated spend, no enterprise</text>
<text x="468" y="309" font-size="11" fill="currentColor" opacity="0.85">view</text>
</svg>

Federation works because it matches how accountability already runs in a large firm: the business that earns the revenue owns the risk. The hub's job is to make the safe path the easy path, through standards, tooling, training and pre-approved patterns, so that the spokes have no reason to go around it.

---

## The board

The board's role is to approve the charter and risk appetite, oversee performance against them, and satisfy itself that assurance is adequate. It should not approve individual use cases, except the rare ones the charter reserves for it.

Board ownership is still uneven. The FCA's October 2026 paper held up as good practice boards that treat AI as strategic and set its risk appetite, and criticised firms where senior managers had handed AI entirely to technical teams. Most firms should place AI oversight in the Board Risk Committee, give the Audit Committee an annual internal audit opinion on AI, and hold at least one full-board strategy session on AI each year. In an energy major, safety-related AI should also be visible to the committee that oversees safety. Lesson 15 holds a question bank for directors.

---

## The accountable executive

The market has moved decisively towards a named executive for AI. Lloyds appointed its first Chief Data and AI Officer, who joined from DBS in June 2026 and reports to the Group Chief Operating Officer, with a remit that includes responsible, secure AI use and strong governance. HSBC appointed its first Chief AI Officer from 1 April 2026 and, at the same time, widened its Chief Technology Officer's remit to build a central AI platform.

The two designs illustrate a real choice. Combining data and AI under one executive, as Lloyds has done, keeps the substrate and the models together and simplifies accountability. Pairing a Chief AI Officer with a strengthened CTO, as HSBC has done, separates adoption from platform engineering, which can move faster but needs very clear interfaces. Either works if the decision rights are explicit.

Whatever the title, the mandate should cover AI strategy and value, the governance framework, the AI platform (jointly with the CTO if need be), data if the role includes it, talent and literacy, and being the single senior counterpart for regulators on AI. Two design points matter most.

- **Promoter and challenger must be separate.** The accountable executive promotes AI and runs the framework in the first line; the CRO's function challenges in the second. An executive placed in the second line marks their own homework.
- **Name the accountability in the regulatory regime.** There is no dedicated AI senior management function, and the Treasury Committee has asked for clarity. Do not wait: record AI accountabilities in the Statements of Responsibilities and the Management Responsibilities Map, typically split between the executive accountable for AI and the CRO, who under SS1/23 commonly holds the model risk framework.

> **Framework: the Three Lines Model.** The Institute of Internal Auditors' 2020 model separates three roles under the governing body. The **first line** delivers and owns risk: here, the business units and the accountable executive's office. The **second line** gives independent expertise and challenge: the CRO's risk and compliance teams. The **third line**, internal audit, gives independent assurance to the board. The 2020 update dropped "defence" from the old name to stress that the lines collaborate; it kept the independence.

---

## The structures

<svg viewBox="0 0 680 500" width="100%" role="img" aria-label="Federated AI operating model. The board, through its risk and audit committees, approves the charter and risk appetite. The executive committee, with the CEO as arbiter, sets strategy and settles disputed decision rights. The AI Governance Council, chaired by the accountable executive and highlighted, approves policy and Tier 1 use cases monthly. The hub, the Responsible AI Office and the AI platform, sets standards and runs the paved road. Each business unit has an AI lead, a risk champion and use case owners. The second line, under the CRO, challenges at every level; the third line, internal audit, reports to the Audit Committee." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">One accountable executive, federated delivery, independent challenge</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Federated AI operating model; solid arrows give direction, dashed lines show challenge and assurance</text>
<rect x="20" y="52" width="452" height="62" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.07"/>
<rect x="20" y="52" width="452" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="32" y="74.6" font-size="12.5" fill="currentColor" font-weight="600">Board, through its Risk and Audit Committees</text>
<text x="32" y="93.4" font-size="11.5" fill="currentColor" opacity="0.78">Approves the charter and risk appetite; oversees performance and</text>
<text x="32" y="109.3" font-size="11.5" fill="currentColor" opacity="0.78">assurance</text>
<rect x="20" y="136" width="452" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="32" y="158.6" font-size="12.5" fill="currentColor" font-weight="600">Executive committee, with the CEO as arbiter</text>
<text x="32" y="177.4" font-size="11.5" fill="currentColor" opacity="0.78">Sets AI strategy and investment; settles disputed decision rights</text>
<rect x="20" y="220" width="452" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.1"/>
<rect x="20" y="220" width="452" height="62" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="32" y="242.6" font-size="12.5" fill="currentColor" font-weight="600">AI Governance Council, chaired by the CDAO</text>
<text x="32" y="261.4" font-size="11.5" fill="currentColor" opacity="0.78">Policy, Tier 1 approvals, portfolio and escalations; meets monthly</text>
<rect x="20" y="304" width="452" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="32" y="326.6" font-size="12.5" fill="currentColor" font-weight="600">Hub: Responsible AI Office and AI platform</text>
<text x="32" y="345.4" font-size="11.5" fill="currentColor" opacity="0.78">Standards, inventory, tooling, training and paved roads to production</text>
<line x1="246" y1="116" x2="246" y2="133" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="246,133 243.6,127.5 248.4,127.5" fill="currentColor" fill-opacity="0.55"/>
<line x1="246" y1="200" x2="246" y2="217" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="246,217 243.6,211.5 248.4,211.5" fill="currentColor" fill-opacity="0.55"/>
<line x1="246" y1="284" x2="246" y2="301" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="246,301 243.6,295.5 248.4,295.5" fill="currentColor" fill-opacity="0.55"/>
<rect x="20" y="388" width="142.7" height="84" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.07"/>
<rect x="20" y="388" width="142.7" height="84" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="32" y="410" font-size="12.5" fill="currentColor" font-weight="600">Business unit</text>
<text x="32" y="430" font-size="11" fill="currentColor" opacity="0.8">AI lead</text>
<text x="32" y="445" font-size="11" fill="currentColor" opacity="0.8">Risk champion</text>
<text x="32" y="460" font-size="11" fill="currentColor" opacity="0.8">Use case owners</text>
<line x1="91.3" y1="368" x2="91.3" y2="385" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="91.3,385 88.9,379.5 93.8,379.5" fill="currentColor" fill-opacity="0.5"/>
<rect x="174.7" y="388" width="142.7" height="84" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.07"/>
<rect x="174.7" y="388" width="142.7" height="84" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="186.7" y="410" font-size="12.5" fill="currentColor" font-weight="600">Business unit</text>
<text x="186.7" y="430" font-size="11" fill="currentColor" opacity="0.8">AI lead</text>
<text x="186.7" y="445" font-size="11" fill="currentColor" opacity="0.8">Risk champion</text>
<text x="186.7" y="460" font-size="11" fill="currentColor" opacity="0.8">Use case owners</text>
<line x1="246" y1="368" x2="246" y2="385" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="246,385 243.6,379.5 248.4,379.5" fill="currentColor" fill-opacity="0.5"/>
<rect x="329.3" y="388" width="142.7" height="84" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.07"/>
<rect x="329.3" y="388" width="142.7" height="84" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="341.3" y="410" font-size="12.5" fill="currentColor" font-weight="600">Business unit</text>
<text x="341.3" y="430" font-size="11" fill="currentColor" opacity="0.8">AI lead</text>
<text x="341.3" y="445" font-size="11" fill="currentColor" opacity="0.8">Risk champion</text>
<text x="341.3" y="460" font-size="11" fill="currentColor" opacity="0.8">Use case owners</text>
<line x1="400.7" y1="368" x2="400.7" y2="385" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="400.7,385 398.2,379.5 403.1,379.5" fill="currentColor" fill-opacity="0.5"/>
<rect x="494" y="52" width="166" height="146" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.06"/>
<rect x="494" y="52" width="166" height="146" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="506" y="74.6" font-size="12.5" fill="currentColor" font-weight="600">Third line (audit)</text>
<text x="506" y="93.4" font-size="11.5" fill="currentColor" opacity="0.78">Independent assurance;</text>
<text x="506" y="109.3" font-size="11.5" fill="currentColor" opacity="0.78">reports to the Audit</text>
<text x="506" y="125.1" font-size="11.5" fill="currentColor" opacity="0.78">Committee</text>
<line x1="492" y1="78" x2="476" y2="78" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.55" stroke-dasharray="4 4"/>
<line x1="486" y1="78" x2="476" y2="78" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.55"/>
<polygon points="476,78 481.5,75.6 481.5,80.4" fill="currentColor" fill-opacity="0.55"/>
<rect x="494" y="220" width="166" height="252" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.06"/>
<rect x="494" y="220" width="166" height="252" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="506" y="242.6" font-size="12.5" fill="currentColor" font-weight="600">Second line (CRO)</text>
<text x="506" y="261.4" font-size="11.5" fill="currentColor" opacity="0.78">Independent challenge:</text>
<text x="506" y="277.3" font-size="11.5" fill="currentColor" opacity="0.78">AI risk oversight,</text>
<text x="506" y="293.1" font-size="11.5" fill="currentColor" opacity="0.78">model validation,</text>
<text x="506" y="309" font-size="11.5" fill="currentColor" opacity="0.78">compliance testing</text>
<line x1="474" y1="251" x2="492" y2="251" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" stroke-dasharray="4 4"/>
<line x1="474" y1="335" x2="492" y2="335" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" stroke-dasharray="4 4"/>
<line x1="474" y1="430" x2="492" y2="430" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" stroke-dasharray="4 4"/>
</svg>

Read the diagram from the top. The board sets appetite and oversees; the executive committee sets strategy and settles disputes; and the AI Governance Council, chaired by the accountable executive, is the engine room. It meets monthly, approves policy and the highest-risk use cases, manages the portfolio and handles escalations. Its members should include the CRO, CISO, CIO or CTO, General Counsel, Chief Compliance Officer, Data Protection Officer, CHRO, Chief Procurement Officer and the heads of the largest businesses.

The hub combines the Responsible AI Office, which owns standards, the inventory, training and assurance readiness, with the platform team, which builds the paved roads. Each business unit appoints an AI lead and a risk champion and names an owner for every use case. The second line challenges at every level, and the third line reports independently to the Audit Committee.

Most firms already have the furniture: in the 2026 Bank of England and FCA survey, 94% of participating firms reported firm-wide AI policies, principles or standards, and 84% had a centralised AI or model risk governance forum. The differentiator is not whether these structures exist but whether they make timely, well-evidenced decisions.

---

## Decision rights with RAPID

Bain's RAPID tool assigns five roles for each important decision: **R**ecommend, **A**gree (a veto that must be resolved, not overruled), **P**erform, **I**nput and **D**ecide. Only one party decides. The table covers the decisions that cause the most friction.

| Decision | Recommend | Agree (veto) | Input | Decide |
| --- | --- | --- | --- | --- |
| AI strategy and investment envelope | CDAO | CFO | Business heads, CTO, CRO | CEO and executive committee; board approves |
| AI risk appetite | CRO | None | CDAO, business heads | Board |
| AI policy and standards | Responsible AI Office | CRO, General Counsel | CISO, DPO, CHRO | AI Governance Council |
| Tier 1 go-live | Use case owner | CRO (validation), DPO | CISO, CHRO, Compliance | AI Governance Council |
| Tier 2 go-live | Use case owner | Responsible AI Office | Second-line risk partner | Business unit AI committee |
| Tier 3 and 4 go-live | Product owner | None, if on a pre-approved pattern | Platform team | Product owner, through the fast lane |
| Third-party AI purchase | Business sponsor | CISO, Chief Procurement Officer | CDAO, DPO | Budget holder |
| Suspend a live system | Anyone who sees harm | None | Incident team | System owner, CDAO or CRO, any of whom may act alone |

The last row matters most. As on a Toyota production line, anyone should be able to pull the cord, and any of three named executives should be able to stop a system without convening a meeting.

> **Did you know?** RAPID comes from a 2006 Harvard Business Review article by Bain's Paul Rogers and Marcia Blenko, "Who Has the D?". Their finding was that most organisations do not lack information or talent; they lack clarity about who holds the D, so decisions stall or get remade.

<details>
<summary>Open the RACI for six lifecycle decisions</summary>

R does the work, A is the single accountable owner, C is consulted and I is informed. The [field kit workbook](tutorials/governing-ai/downloads/governing-ai-field-kit.xlsx) holds the full RACI, sixteen activities across twelve roles, as an editable tab.

| Activity | Board | Council | CDAO office | Use case owner | CRO | CISO | DPO | Procurement |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Approve charter and risk appetite | A | C | R | I | R | I | I | I |
| Independent validation (Tier 1 and 2) |  | I | I | C | A/R | C |  |  |
| Approve a Tier 1 go-live | I | A | R | R | C | C | C |  |
| Suspend a live system |  | I | R | A/R | R | C |  |  |
| Approve a third-party AI purchase |  | I | C | A | C | C | C | R |
| Set agent permissions and limits |  | I | C | A | C | R |  |  |

</details>

**Pause and predict.** A live AI system is visibly harming customers at 11pm on a Friday. Whose permission is needed to switch it off?

<details>
<summary>Show the answer</summary>

**Nobody's.** Anyone who sees harm raises it, and the system owner, the accountable executive or the CRO can each suspend it alone. If your answer involved convening a meeting, your decision rights need work.

</details>

> **Try this prompt.** Untangle a decision that keeps bouncing between committees.
>
> ```prompt
> Act as an organisation design adviser. In our firm, this decision keeps stalling: [describe it, for example "whether a vendor's new AI feature may be switched on"].
> The people involved are: [list roles].
> 1. Propose a RAPID allocation: Recommend, Agree, Perform, Input, Decide. Exactly one role decides.
> 2. Explain each Agree (veto) and how a disagreement is resolved, with a time limit.
> 3. Name the two hand-offs most likely to fail, and how we would notice.
> ```

---

## The people you must engage

| Stakeholder | What they need from AI governance | What you need from them |
| --- | --- | --- |
| Chair and non-executives | Clear appetite, concise reporting | Charter approval, challenge, sponsorship |
| CEO | Value, speed, reputation | Arbitration of decision rights |
| CFO | Credible value tracking | Benefits validation, a funding model |
| CRO | Risk inside appetite | Independent challenge, validation capacity |
| CIO or CTO | A coherent, secure platform | Paved roads and the AI gateway |
| CISO | AI-specific security | Threat models, agent identity |
| General Counsel and Compliance | Controlled legal exposure | The obligations register, contract clauses |
| Data Protection Officer | Lawful processing | Impact assessments, automated-decision safeguards |
| CHRO | Fair treatment, workforce planning | Literacy, role redesign, consultation |
| Chief Procurement Officer | Enforceable vendor terms | AI clauses in every AI purchase |
| Business unit heads | Speed and results | Ownership of use cases and risks |
| Process safety and HSE (energy) | Safety integrity | Safety-case integration, management of change |
| Chief Sustainability Officer (energy) | AI's footprint | Footprint metrics, transition use cases |
| Chief Audit Executive | An auditable system | An AI audit plan and opinion |
| Employee representatives | Fair, transparent workplace AI | Consultation, required before high-risk AI at work |
| Regulators | Early sight, honest dialogue | Sandbox access and feedback |

Lesson 13 turns this table into an influencing plan.

---

## Talent and new roles

AI governance creates roles most firms lacked three years ago: AI risk managers, validators for generative models, red teamers, AI product owners, AI assurance auditors, agent operations engineers and literacy leads. Lloyds is recruiting nearly 300 AI specialists, responsible AI specialists among them, and HSBC has advertised for an AI Governance Delivery Lead to bridge delivery teams and the control functions.

> **Tip.** Fund a governance navigator before you fund another committee. One person who knows the approval process end to end, and walks each delivery team through it, saves every team from learning it alone. It is one of the cheapest accelerators available.

> **Professor's note.** Watch the interfaces, not the boxes. Operating models rarely fail inside a box; they fail at the hand-offs between the hub and the spokes, between the first and second lines, and between procurement and the council when a vendor quietly adds AI to a product you already own.

> **Coach's corner.** The accountable executive's role fails in two ways: as an evangelist with no authority, or as a compliance officer with no budget. In your first month, negotiate three things: direct access to the executive committee, a say over the AI platform budget, and a named accountability in the responsibilities map. Without them you will be blamed for outcomes you cannot influence.

> **Adviser's lens.** An approval journey map is a powerful diagnostic. Trace the last five AI approvals: who touched each one, how long it waited at each step, and where it stalled. Clients rarely know, and the map usually makes the case for a federated model with lanes better than any benchmark.

---

## Check yourself

**1. Why is a federated model usually right for a large enterprise, and how does it fail?**

<details>
<summary>Show the answer</summary>

It matches **accountability, which stays with the business**, with **consistency, which the hub provides**. It fails through **drift** when the hub lacks authority or the spokes lack capability.

</details>

**2. Where should board oversight of AI sit?**

<details>
<summary>Show the answer</summary>

In the **Board Risk Committee**, with an **annual internal audit opinion** to the Audit Committee and at least one **full-board strategy session** a year; in an energy major, safety-related AI is also visible to the safety committee.

</details>

**3. For a Tier 1 use case, who should recommend, who should agree, and who should decide?**

<details>
<summary>Show the answer</summary>

The **use case owner** recommends; the **CRO** (through validation) and the **DPO** agree; the **AI Governance Council** decides.

</details>

**4. Compare the 2026 leadership designs at Lloyds and HSBC. What trade-off does each make?**

<details>
<summary>Show the answer</summary>

**Lloyds** combined data and AI under one executive reporting to the COO, which **simplifies accountability**. **HSBC** paired a Chief AI Officer with a widened CTO remit, which **can move faster but needs clear interfaces**.

</details>

**5. Name four stakeholders who are specific to, or especially important in, an energy major.**

<details>
<summary>Show the answer</summary>

**Process safety and HSE leaders**, the **Chief Sustainability Officer**, **trading compliance** (for REMIT II), and **asset and operational technology owners**.

</details>

---

## What to carry into Lesson 5

- **Federated wins**: the hub sets the rules and runs the platform; the businesses own their use cases and risks.
- **Promoter and challenger stay separate**: the accountable executive runs the framework, the CRO challenges it.
- **One party decides** each important decision; anyone can raise harm, and three named executives can stop a system alone.
- **Record AI accountability** in the SM&CR documents now, without waiting for a dedicated function.
- **Watch the interfaces**, where operating models actually fail.

Lesson 5 turns the operating model into a lifecycle: the stages and gates every AI system passes through, and how its risk tier sets how heavy each gate is.

---

## Go deeper

**Read**

- **Paul Rogers and Marcia Blenko, "Who Has the D?", *Harvard Business Review* (2006).** The origin of RAPID, and still the best short read on decision rights.
- **The Institute of Internal Auditors, *The IIA's Three Lines Model* (2020).** Six principles in a few pages.

**Links**

- [The IIA: the Three Lines Model](https://www.theiia.org/en/content/position-papers/2020/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense/)
- [FStech: Lloyds appoints its first Chief Data and AI Officer](https://fstech.co.uk/fst/Lloyds_Appoints_Sameer_Gupta_As_Chief_Data_And_AI_Officer.php)
- [HSBC: David Rice announced as Chief AI Officer](https://www.hsbc.com/news-and-views/news/media-releases/2026/david-rice-announced-as-chief-ai-officer)
- [Banking Dive: HSBC widens its CTO's remit to build a central AI platform](https://www.bankingdive.com/news/hsbc-david-rice-ai-chief-cto-mario-shamtani-expanded-role-elhedery/815655/)
