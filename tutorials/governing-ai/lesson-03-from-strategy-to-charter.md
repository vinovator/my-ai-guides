# Lesson 3: From Business Strategy to AI Charter

*Governance follows strategy: the golden thread from objectives to controls, a portfolio that sets how much governance each use case deserves, risk appetite a board can approve, and the anatomy of a charter that bites.*

---

## A charter nobody can argue with is a charter nobody will use

Many firms have an AI policy. Fewer have an AI charter: a short, board-approved document that says why the firm uses AI, what it will and will not do, how much risk it will accept, who decides, and how the board will know it is working. Fewer still have a charter that traces line by line to the business strategy, so that every AI rule can be justified by a business objective.

That trace is the difference between governance that people respect and governance they route around. When a delivery team asks "why do we have to do this?", the answer should never be "because the policy says so". It should be "because this protects or enables an objective the board has set".

By the end of this lesson you will be able to build the golden thread from strategy to controls, use a value and risk portfolio to set governance intensity, write AI risk appetite statements a board can approve, and lay out the anatomy of a complete AI charter.

---

## The golden thread

The golden thread is the chain of reasoning that connects the board's strategy to a control on a developer's screen. It runs through seven links, and each link must cite the one above it.

<svg viewBox="0 0 680 300" width="100%" role="img" aria-label="The golden thread: seven links from business strategy to AI ambition, AI charter, policy and standards, controls, KPIs and KRIs, and board reporting, each citing the one above. A worked example from the fictional Northbridge Bank runs underneath: cutting the cost-to-income ratio leads to an AI ambition, a paved-road commitment, a fast-lane standard, automated platform tests, a governance velocity measure and a quarterly board page. The test: pick any control and ask which objective it serves." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Every control should trace back to a business objective</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">The golden thread, with one worked example from fictional Northbridge Bank underneath</text>
<polygon points="20,66 100,66 112,95 100,124 20,124" class="vf7 vs7" fill="#4a3aa7" fill-opacity="0.16" stroke="#4a3aa7" stroke-width="1.3" stroke-linejoin="round"/>
<text x="62" y="92" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Business</text>
<text x="62" y="106" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">strategy</text>
<text x="66" y="148" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">Cut</text>
<text x="66" y="161" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">cost-to-income</text>
<text x="66" y="174" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">from 52% to</text>
<text x="66" y="187" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">45%</text>
<polygon points="110,66 190,66 202,95 190,124 110,124 122,95" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="158" y="92" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">AI</text>
<text x="158" y="106" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">ambition</text>
<text x="156" y="148" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">£300m a year</text>
<text x="156" y="161" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">of AI value by</text>
<text x="156" y="174" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">2029</text>
<polygon points="200,66 280,66 292,95 280,124 200,124 212,95" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="248" y="99" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">AI charter</text>
<text x="246" y="148" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">A paved road:</text>
<text x="246" y="161" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">Tier 3</text>
<text x="246" y="174" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">approved in 5</text>
<text x="246" y="187" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">days</text>
<polygon points="290,66 370,66 382,95 370,124 290,124 302,95" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="338" y="92" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Policy and</text>
<text x="338" y="106" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">standards</text>
<text x="336" y="148" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">A fast-lane</text>
<text x="336" y="161" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">standard for</text>
<text x="336" y="174" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">approved</text>
<text x="336" y="187" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">patterns</text>
<polygon points="380,66 460,66 472,95 460,124 380,124 392,95" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.16" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="428" y="99" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Controls</text>
<text x="426" y="148" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">Automated</text>
<text x="426" y="161" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">tests on the</text>
<text x="426" y="174" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">AI platform</text>
<polygon points="470,66 550,66 562,95 550,124 470,124 482,95" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="518" y="92" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">KPIs and</text>
<text x="518" y="106" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">KRIs</text>
<text x="516" y="148" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">Governance</text>
<text x="516" y="161" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">velocity; value</text>
<text x="516" y="174" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">realised</text>
<polygon points="560,66 640,66 652,95 640,124 560,124 572,95" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="608" y="92" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Board</text>
<text x="608" y="106" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">reporting</text>
<text x="606" y="148" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">Board dozen,</text>
<text x="606" y="161" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.78">every quarter</text>
<polyline points="426,206 426,224 62,224" class="vs7" stroke="#4a3aa7" stroke-width="1.4" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.7" stroke-dasharray="5 4"/>
<line x1="62" y1="224" x2="62" y2="208" class="vs7" stroke="#4a3aa7" stroke-width="1.4" stroke-opacity="0.7" stroke-dasharray="5 4"/>
<polygon points="62,208 64.9,214.4 59.1,214.4" class="vf7" fill="#4a3aa7" fill-opacity="0.7"/>
<text x="20" y="248" font-size="11.5" fill="currentColor" font-weight="600">The test: pick any control and ask which business objective it protects or enables.</text>
<text x="20" y="265" font-size="11" fill="currentColor" opacity="0.75">If nobody can answer, the control is bureaucracy, or the strategy was never translated into AI terms.</text>
</svg>

The test is simple and revealing: pick any control at random and ask which business objective it protects or enables. If nobody can answer, either the control is bureaucracy or the strategy has never been translated into AI terms.

Large firms are increasingly explicit about the strategic role of AI, which makes the thread easier to draw. HSBC's chief executive has linked AI to the bank's target of a return on tangible equity of 17% or better in each year from 2026 to 2028. Lloyds has published an expectation of more than £100 million of value from generative and agentic AI in 2026. Once a strategy states numbers like these, the AI charter can state how the firm will pursue them safely.

---

## Where to play: the value and risk portfolio

<svg viewBox="0 0 680 470" width="100%" role="img" aria-label="The AI value and risk portfolio, a two-by-two grid of business value against inherent risk. High value and low risk: accelerate on the paved road, for example staff knowledge assistants and coding assistants. High value and high risk: engineer for trust with the full lifecycle, for example credit decisioning and agents that initiate payments. Low value and low risk: self-serve under an acceptable use policy. Low value and high risk: stop or redesign, for example emotion recognition at work." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Governance intensity follows value and risk, not the technology</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">The AI value and risk portfolio, with illustrative use cases from banking and energy</text>
<rect x="82" y="70" width="284" height="172" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="98" y="96" font-size="14" fill="currentColor" font-weight="600">Accelerate</text>
<text x="98" y="116" font-size="11.5" fill="currentColor" opacity="0.75">Paved road and pre-approved patterns;</text>
<text x="98" y="131.5" font-size="11.5" fill="currentColor" opacity="0.75">light, fast review</text>
<text x="98" y="159.1" font-size="12" fill="currentColor">· Staff knowledge assistants</text>
<text x="98" y="178.1" font-size="12" fill="currentColor">· Software coding assistants</text>
<text x="98" y="197.1" font-size="12" fill="currentColor">· Maintenance advisory tools</text>
<rect x="376" y="70" width="284" height="172" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="376" y="70" width="284" height="172" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="392" y="96" font-size="14" fill="currentColor" font-weight="600">Engineer for trust</text>
<text x="392" y="116" font-size="11.5" fill="currentColor" opacity="0.75">Full lifecycle controls, independent</text>
<text x="392" y="131.5" font-size="11.5" fill="currentColor" opacity="0.75">validation, staged rollout, oversight</text>
<text x="392" y="159.1" font-size="12" fill="currentColor">· Credit decisioning for individuals</text>
<text x="392" y="178.1" font-size="12" fill="currentColor">· Agents that initiate payments</text>
<text x="392" y="197.1" font-size="12" fill="currentColor">· AI in safety-related operations</text>
<rect x="82" y="252" width="284" height="172" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="98" y="278" font-size="14" fill="currentColor" font-weight="600">Self-serve</text>
<text x="98" y="298" font-size="11.5" fill="currentColor" opacity="0.75">Acceptable use policy and approved tools;</text>
<text x="98" y="313.5" font-size="11.5" fill="currentColor" opacity="0.75">no individual review</text>
<text x="98" y="341.1" font-size="12" fill="currentColor">· Personal productivity tools</text>
<text x="98" y="360.1" font-size="12" fill="currentColor">· Drafting and summarising</text>
<text x="98" y="379.1" font-size="12" fill="currentColor">· Meeting notes and translation</text>
<rect x="376" y="252" width="284" height="172" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="376" y="252" width="284" height="172" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="392" y="278" font-size="14" fill="currentColor" font-weight="600">Stop or redesign</text>
<text x="392" y="298" font-size="11.5" fill="currentColor" opacity="0.75">Reduce the risk or do not proceed; some</text>
<text x="392" y="313.5" font-size="11.5" fill="currentColor" opacity="0.75">uses are prohibited</text>
<text x="392" y="341.1" font-size="12" fill="currentColor">· Emotion recognition at work</text>
<text x="392" y="360.1" font-size="12" fill="currentColor">· Opaque automated CV screening</text>
<text x="392" y="379.1" font-size="12" fill="currentColor">· Unreviewed regulated advice</text>
<line x1="68" y1="434" x2="68" y2="62" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.5"/>
<polygon points="68,62 70.9,68.4 65.1,68.4" fill="currentColor" fill-opacity="0.5"/>
<line x1="68" y1="434" x2="666" y2="434" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.5"/>
<polygon points="666,434 659.6,436.9 659.6,431.1" fill="currentColor" fill-opacity="0.5"/>
<text x="60" y="82" font-size="11" fill="currentColor" text-anchor="end" opacity="0.7">high</text>
<text x="60" y="428" font-size="11" fill="currentColor" text-anchor="end" opacity="0.7">low</text>
<text x="82" y="452" font-size="11" fill="currentColor" opacity="0.7">low</text>
<text x="660" y="452" font-size="11" fill="currentColor" text-anchor="end" opacity="0.7">high</text>
<text x="34" y="247" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" transform="rotate(-90 34 247)">Business value</text>
<text x="371" y="456" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Inherent risk: impact, autonomy, scale and opacity</text>
</svg>

The portfolio sorts every use case by business value and inherent risk, and the quadrant sets the governance intensity. The axes are value and risk, not technology: a large language model can sit in any quadrant, depending on what it is allowed to do and to whom. Inherent risk is judged before controls, using four drivers: the impact on people and the firm if the system errs, its degree of autonomy, its scale of use, and how opaque it is.

The practical consequence is a governance model with **lanes**. Most of your volume sits on the left and should move through a fast lane with pre-approved patterns. Most of your value, and almost all of your serious risk, sits in the top right, where the full lifecycle of controls in Lesson 5 applies. Some uses belong in the bottom right and should be refused or redesigned; under the EU AI Act, emotion recognition in the workplace is prohibited except for medical or safety reasons.

> **Tip.** Run your top twenty use cases through the portfolio in a single workshop with the business, the CRO's team and the platform team. Placing them together exposes inconsistent judgements in an afternoon, and the left-hand quadrants usually reveal that most of your queue should never have been in the queue at all.

---

## Risk appetite for AI

Risk appetite is the amount and type of risk the board is willing to accept in pursuit of its objectives. For AI it should be written as qualitative statements that a non-specialist can understand, then cascaded into quantitative tolerances that can be monitored. The FCA's October 2026 paper singled out, as good practice, boards that treat AI as strategic and actively set the firm's AI risk appetite. For banks within the scope of SS1/23, model risk must already be recognised in the risk appetite.

| Appetite | Illustrative statement |
| --- | --- |
| Zero tolerance | We will not use prohibited AI practices, and we will not operate any AI system that makes or materially influences decisions about customers without a named accountable owner. |
| Zero tolerance | No AI agent will hold authority to move money or change safety-related settings without hard limits and human approval above a defined threshold. |
| Low | Customer-facing generative AI will not give regulated advice without human review until it meets its validation thresholds in production. |
| Low | AI will not act inside a safety-critical control loop unless an independent, non-AI safety function can override it. |
| Moderate | We will use generative AI for internal productivity on approved platforms with data-loss controls and logging. |
| Higher, to encourage | We actively want experimentation in controlled sandboxes using synthetic or non-sensitive data. |

Each statement then cascades into tolerances with owners and thresholds: the maximum number of Tier 1 systems allowed to run with overdue validation, the maximum hallucination rate for a customer assistant on its test set, or the maximum value an agent may commit without human approval. The figures are set per firm and per use case; Lesson 8 shows how they reach the board dashboard.

> **Watch out.** An appetite statement that cannot be measured cannot be breached, so it will never be enforced. For every statement, ask: what number would tell us we have crossed it, who watches that number, and what happens on the day we do?

> **Try this prompt.** Use an AI assistant to draft a first set of statements for the board to argue with. Use an approved tool and describe your firm in general terms only.
>
> ```prompt
> Act as a chief risk officer drafting AI risk appetite for a [UK retail bank / integrated energy company].
> Our strategic objectives are: [list three].
> 1. Write six AI risk appetite statements graded zero, low, moderate and higher (to encourage).
>    Each must be readable aloud by a non-specialist director.
> 2. For each, propose one quantitative tolerance, its owner and the action when it is breached.
> 3. Flag any statement that would block a strategic objective, and suggest how to reword it.
> ```

---

## Anatomy of the AI charter

A good charter fits on six to ten pages. Its length is a feature: the board must be able to read, debate and own it.

<svg viewBox="0 0 680 372" width="100%" role="img" aria-label="Anatomy of an AI charter in twelve sections, each with its owner: purpose and ambition, scope, principles, risk appetite, prohibited and restricted uses, accountability and decision rights, lifecycle requirements, third-party AI, people, transparency, monitoring and assurance, and review. Sections four, five and six, risk appetite, red lines and decision rights, are highlighted as the ones where the politics live." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Twelve sections on six to ten pages; three carry the politics</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Anatomy of an AI charter, with the owner of each section</text>
<rect x="20" y="56" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="40" cy="87" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="40" y="90.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">1</text>
<text x="60" y="78" font-size="12" fill="currentColor" font-weight="600">Purpose and ambition</text>
<text x="60" y="106" font-size="10.5" fill="currentColor" opacity="0.72">CEO; board approves</text>
<rect x="237" y="56" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="257" cy="87" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="257" y="90.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">2</text>
<text x="277" y="78" font-size="12" fill="currentColor" font-weight="600">Scope</text>
<text x="277" y="106" font-size="10.5" fill="currentColor" opacity="0.72">CDAO</text>
<rect x="454" y="56" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="474" cy="87" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="474" y="90.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">3</text>
<text x="494" y="78" font-size="12" fill="currentColor" font-weight="600">Principles</text>
<text x="494" y="106" font-size="10.5" fill="currentColor" opacity="0.72">Board</text>
<rect x="20" y="128" width="206" height="62" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="20" y="128" width="206" height="62" rx="8" fill="none" class="vs2" stroke="#eb6834" stroke-width="2"/>
<circle cx="40" cy="159" r="11" class="vf2 vs2" fill="#eb6834" fill-opacity="0.18" stroke="#eb6834" stroke-width="1.6"/>
<text x="40" y="162.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">4</text>
<text x="60" y="150" font-size="12" fill="currentColor" font-weight="600">Risk appetite</text>
<text x="60" y="178" font-size="10.5" fill="currentColor" opacity="0.72">Board, on the CRO's advice</text>
<rect x="237" y="128" width="206" height="62" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="237" y="128" width="206" height="62" rx="8" fill="none" class="vs2" stroke="#eb6834" stroke-width="2"/>
<circle cx="257" cy="159" r="11" class="vf2 vs2" fill="#eb6834" fill-opacity="0.18" stroke="#eb6834" stroke-width="1.6"/>
<text x="257" y="162.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">5</text>
<text x="277" y="143" font-size="12" fill="currentColor" font-weight="600">Prohibited and restricted</text>
<text x="277" y="157" font-size="12" fill="currentColor" font-weight="600">uses</text>
<text x="277" y="178" font-size="10.5" fill="currentColor" opacity="0.72">Board</text>
<rect x="454" y="128" width="206" height="62" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="454" y="128" width="206" height="62" rx="8" fill="none" class="vs2" stroke="#eb6834" stroke-width="2"/>
<circle cx="474" cy="159" r="11" class="vf2 vs2" fill="#eb6834" fill-opacity="0.18" stroke="#eb6834" stroke-width="1.6"/>
<text x="474" y="162.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">6</text>
<text x="494" y="143" font-size="12" fill="currentColor" font-weight="600">Accountability and</text>
<text x="494" y="157" font-size="12" fill="currentColor" font-weight="600">decision rights</text>
<text x="494" y="178" font-size="10.5" fill="currentColor" opacity="0.72">CEO</text>
<rect x="20" y="200" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="40" cy="231" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="40" y="234.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">7</text>
<text x="60" y="222" font-size="12" fill="currentColor" font-weight="600">Lifecycle requirements</text>
<text x="60" y="250" font-size="10.5" fill="currentColor" opacity="0.72">CDAO with the CRO</text>
<rect x="237" y="200" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="257" cy="231" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="257" y="234.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">8</text>
<text x="277" y="222" font-size="12" fill="currentColor" font-weight="600">Third-party AI</text>
<text x="277" y="250" font-size="10.5" fill="currentColor" opacity="0.72">Procurement with the CDAO</text>
<rect x="454" y="200" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="474" cy="231" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="474" y="234.8" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">9</text>
<text x="494" y="222" font-size="12" fill="currentColor" font-weight="600">People</text>
<text x="494" y="250" font-size="10.5" fill="currentColor" opacity="0.72">CHRO</text>
<rect x="20" y="272" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="40" cy="303" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="40" y="306.9" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">10</text>
<text x="60" y="294" font-size="12" fill="currentColor" font-weight="600">Transparency</text>
<text x="60" y="322" font-size="10.5" fill="currentColor" opacity="0.72">General Counsel with the CDAO</text>
<rect x="237" y="272" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="257" cy="303" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="257" y="306.9" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">11</text>
<text x="277" y="294" font-size="12" fill="currentColor" font-weight="600">Monitoring and assurance</text>
<text x="277" y="322" font-size="10.5" fill="currentColor" opacity="0.72">CDAO, CRO, audit</text>
<rect x="454" y="272" width="206" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="474" cy="303" r="11" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="474" y="306.9" font-size="11" fill="currentColor" text-anchor="middle" font-weight="700">12</text>
<text x="494" y="294" font-size="12" fill="currentColor" font-weight="600">Review</text>
<text x="494" y="322" font-size="10.5" fill="currentColor" opacity="0.72">Board</text>
<rect x="20" y="346" width="10" height="10" rx="2" class="vf2" fill="#eb6834"/>
<text x="36" y="355" font-size="11.5" fill="currentColor" opacity="0.85">Where the politics live: settle appetite, red lines and decision rights first.</text>
</svg>

| Section | What it says |
| --- | --- |
| 1. Purpose and ambition | Why the firm uses AI, tied to named strategic objectives |
| 2. Scope | What counts as AI: machine learning, generative AI, agents, AI inside purchased software, end-user tools |
| 3. Principles | Five to seven commitments, each with a test and an owner |
| 4. Risk appetite | Statements, and the tolerances that cascade from them |
| 5. Prohibited and restricted uses | Red lines, and uses that need board-level approval |
| 6. Accountability and decision rights | The accountable executive, the governance forums, and who decides what |
| 7. Lifecycle requirements | How risk tiers map to mandatory controls |
| 8. Third-party AI | Due diligence, contract terms, monitoring and exit for vendors |
| 9. People | AI literacy, workforce transition, consultation with employee representatives |
| 10. Transparency | What customers, employees and regulators are told about AI use |
| 11. Monitoring and assurance | The dashboard, reporting cadence and internal audit cycle |
| 12. Review | An annual review, plus triggers such as a major incident or a new regulation |

A fill-in template, ready to copy, is in [Lesson 15](?slug=governing-ai&lesson=lesson-15-the-field-kit).

**Pause and predict.** Which of the twelve sections is usually hardest to agree, and why should it be settled first?

<details>
<summary>Show the answer</summary>

**Section 6, accountability and decision rights.** It allocates power among executives, so it is where the real negotiation happens. Settle it before circulating the principles: once people have agreed the easy part, they treat the hard part as a detail.

</details>

---

## Principles that bite

Principles are cheap to write and easy to ignore. Make each one bite by attaching four things to it: a plain-English **commitment**, a **test** that shows whether it is being met, an accountable **owner**, and the **controls** that deliver it. An "explainable" principle might commit that anyone affected by an AI-assisted decision can obtain a meaningful explanation, tested by the share of Tier 1 decisions for which an explanation can be produced within the agreed time, owned by the head of customer outcomes, and delivered by named explainability controls.

Brevity helps. HSBC publishes seven principles for the ethical use of data and AI, including starting with a clearly defined purpose, addressing unfair bias and being responsible for AI.

> **Framework: PURE.** DBS has asked every use of data and AI to pass four words for years: **Purposeful** (there is a clear, legitimate reason), **Unsurprising** (customers would not be shocked by it), **Respectful** (it respects privacy and dignity) and **Explainable** (the outcome can be explained). Four words fit in a reviewer's head, which is why they get used. If your principles cannot be recited from memory, they will not be applied under deadline pressure.

> **Professor's note.** Principles are where agreement is easy and nothing changes. Decision rights are where the politics live and everything changes. If you have limited board time, spend it on sections 4, 5 and 6 of the charter: appetite, red lines and who decides.

> **Coach's corner.** The charter is a negotiation as much as a governance document. You will need the CEO to arbitrate between the claims of the CIO, the CDAO, the CRO and the business heads, and to record the outcome in section 6. Get the decision rights signed before you circulate the principles.

> **Adviser's lens.** A "charter sprint" is one of the most effective entry offers in this field: six weeks and four workshops covering strategic alignment, risk appetite, decision rights and prohibited uses, ending in a board-ready charter. It is modest in cost, highly visible to the board, and leaves you as the natural partner for implementation.

Lesson 12 turns two fictional business charters, one for a bank and one for an energy major, into AI charters and 36-month roadmaps.

---

## Check yourself

**1. What is the golden thread, and how would you test whether a firm has one?**

<details>
<summary>Show the answer</summary>

The chain from **strategy to AI ambition, charter, policy, controls, indicators and board reporting**, each link citing the one above. Test it by picking any control and asking which business objective it protects or enables.

</details>

**2. Place three AI use cases from your own organisation on the value and risk portfolio, and state the governance intensity each deserves.**

<details>
<summary>Show the answer</summary>

Place each by **value** and by **inherent risk** (impact, autonomy, scale, opacity), then apply the quadrant's intensity: accelerate on the paved road, engineer for trust with the full lifecycle, self-serve under acceptable use, or stop and redesign.

</details>

**3. Write one zero-tolerance and one moderate-appetite AI risk statement, and one quantitative tolerance for each.**

<details>
<summary>Show the answer</summary>

For example: **zero tolerance** for customer-affecting AI without a named owner, with a tolerance of zero such systems in the inventory; **moderate appetite** for internal generative AI on approved platforms, with a tolerance on data-loss events per quarter.

</details>

**4. Which section of the charter is usually hardest to agree, and why should it be settled first?**

<details>
<summary>Show the answer</summary>

**Accountability and decision rights**, because they allocate power among executives. Settle them first: once the easy principles are agreed, people treat the hard part as a detail.

</details>

---

## What to carry into Lesson 4

- **The golden thread** links strategy to every control; a control nobody can trace is bureaucracy.
- **Governance intensity follows value and risk**, not technology, and it runs in **lanes**.
- **Risk appetite** is written in plain words and cascaded into measurable tolerances.
- **The charter fits on six to ten pages**, and its hardest sections are appetite, red lines and decision rights.
- **Principles bite** only with a test, an owner and controls attached.

Lesson 4 builds the organisation that runs the charter: the operating model, the decision rights and the people you must bring with you.

---

## Go deeper

**Read**

- **Roger Martin and A.G. Lafley, *Playing to Win* (2013).** A clear method for "where to play" and "how to win", the questions an AI charter must answer.
- **The HSBC and DBS principles below,** side by side. Notice how much shorter the one people remember is.

**Links**

- [HSBC: principles for the ethical use of data and AI](https://hsbc.com/-/files/hsbc/our-approach/risk-and-responsibility/pdfs/220308-hsbc-principles-for-the-ethical-use-of-data-and-ai.pdf)
- [DBS: powering the next phase of growth with AI, and its PURE framework](https://www.dbs.com/artificial-intelligence-machine-learning/artificial-intelligence/singapore-finTech-festival-2025-powering-dbs-next-phase-of-growth-with-ai.html)
- [CMS: summary of the FCA's AI good practice and areas for improvement](https://cms.law/en/gbr/legal-updates/fca-review-of-ai-in-financial-services-good-practice-and-areas-for-improvement)
- [HSBC: annual results 2025 and its return targets](https://www.hsbc.com/investors/results-and-announcements/all-reporting/annual-results-2025-quick-read)
