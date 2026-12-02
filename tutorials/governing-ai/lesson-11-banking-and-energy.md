# Lesson 11: Sector Overlays: Banking and Energy

*The governance spine is the same in a bank and an energy major, but the hotspots differ. Govern AI where it touches customers, credit and markets in one, and physical safety, critical infrastructure and trading in the other, by extending the discipline each already runs.*

---

## Same spine, different hotspots

A bank's worst AI day is customer harm or discrimination at scale, a financial crime failure or a market abuse. An energy major's worst AI day is a loss of containment, an injury or a supply disruption. The charter, the operating model, the lifecycle and the board page from earlier lessons work for both. What changes is where to look hardest, which rules apply, and which existing discipline to graft AI onto.

By the end of this lesson you will be able to identify the high-risk AI uses and regulatory hotspots in each sector, explain how to graft AI governance onto each sector's existing disciplines, and read the public signals from Lloyds, HSBC, Shell and BP.

---

## The two sectors side by side

| Dimension | Banking (Lloyds, HSBC) | Energy (Shell, BP) |
| --- | --- | --- |
| Highest-value AI | Fraud and financial crime, credit, customer service and agents, operations, software engineering | Predictive maintenance, production optimisation, subsurface interpretation, trading, engineering knowledge, retail and EV charging |
| Worst plausible failure | Customer harm or discrimination at scale, financial crime failures, market abuse, prudential loss | Loss of containment, injury, environmental harm, supply disruption, market manipulation |
| Main UK regimes | Consumer Duty, SM&CR, PRA SS1/23, operational resilience and Critical Third Parties, UK GDPR | Ofgem guidance and licence conditions, process-safety law, network and information security rules, UK GDPR |
| Main EU regimes | AI Act (credit scoring, insurance pricing, HR), DORA, GDPR, MiFID II algorithmic trading | AI Act (critical-infrastructure safety components, HR), REMIT II, NIS2, Machinery Regulation |
| Existing muscle to extend | Model risk management, three lines, conduct outcome testing, senior manager accountability | Process safety management, management of change, bow-tie and HAZOP analysis, safety integrity levels, stop-work authority |

<svg viewBox="0 0 680 300" width="100%" role="img" aria-label="Graft AI governance onto the discipline each sector already runs. A bank extends model risk management under SS1/23, its inventory, tiering, validation and senior manager accountability, to generative AI and agents, vendor models, outcome monitoring under the Consumer Duty, and AI in the model risk appetite. An energy major extends process safety, its bow-ties, HAZOP, management of change and stop-work authority, to AI in bow-ties and HAZOP, model updates through management of change, digital-twin testing and stop-the-AI authority." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Extend the muscle you already have</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Each sector grafts AI governance onto a discipline it already runs</text>
<text x="20" y="70" font-size="13" fill="currentColor" font-weight="600">Bank</text>
<rect x="34" y="80" width="282" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="34" y="80" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="48" y="96" font-size="11.5" fill="currentColor">+ Generative AI and agents</text>
<rect x="34" y="110" width="282" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="34" y="110" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="48" y="126" font-size="11.5" fill="currentColor">+ Vendor and third-party models</text>
<rect x="34" y="140" width="282" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="34" y="140" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="48" y="156" font-size="11.5" fill="currentColor">+ Outcome monitoring for the Consumer Duty</text>
<rect x="34" y="170" width="282" height="24" rx="12" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="34" y="170" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="48" y="186" font-size="11.5" fill="currentColor">+ AI inside the model risk appetite</text>
<rect x="20" y="204" width="310" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.1"/>
<rect x="20" y="204" width="310" height="62" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="32" y="226.6" font-size="12.5" fill="currentColor" font-weight="600">Model risk management (SS1/23)</text>
<text x="32" y="245" font-size="11" fill="currentColor" opacity="0.78">Inventory, tiering, independent validation, an</text>
<text x="32" y="260.2" font-size="11" fill="currentColor" opacity="0.78">accountable senior manager</text>
<text x="20" y="288" font-size="11.5" fill="currentColor" font-weight="600" opacity="0.85" font-style="italic">&quot;This is model risk management, extended.&quot;</text>
<text x="350" y="70" font-size="13" fill="currentColor" font-weight="600">Energy major</text>
<rect x="364" y="80" width="282" height="24" rx="12" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="364" y="80" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="378" y="96" font-size="11.5" fill="currentColor">+ AI in bow-ties and HAZOP studies</text>
<rect x="364" y="110" width="282" height="24" rx="12" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="364" y="110" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="378" y="126" font-size="11.5" fill="currentColor">+ Every model update through MoC</text>
<rect x="364" y="140" width="282" height="24" rx="12" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="364" y="140" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="378" y="156" font-size="11.5" fill="currentColor">+ Digital-twin testing before go-live</text>
<rect x="364" y="170" width="282" height="24" rx="12" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="364" y="170" width="282" height="24" rx="12" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="378" y="186" font-size="11.5" fill="currentColor">+ Stop-the-AI authority for every operator</text>
<rect x="350" y="204" width="310" height="62" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.1"/>
<rect x="350" y="204" width="310" height="62" rx="8" fill="none" class="vs2" stroke="#eb6834" stroke-width="2"/>
<text x="362" y="226.6" font-size="12.5" fill="currentColor" font-weight="600">Process safety management</text>
<text x="362" y="245" font-size="11" fill="currentColor" opacity="0.78">Bow-ties, HAZOP, management of change, safety</text>
<text x="362" y="260.2" font-size="11" fill="currentColor" opacity="0.78">integrity levels, stop-work authority</text>
<text x="350" y="288" font-size="11.5" fill="currentColor" font-weight="600" opacity="0.85" font-style="italic">&quot;This is process safety for algorithms.&quot;</text>
</svg>

---

## Banking

**Public signals.** Both UK banks in this course appointed their first enterprise AI executives in 2026. HSBC publishes principles for the ethical use of data and AI and describes a lifecycle with defined tollgates overseen by its AI governing bodies. Lloyds reported about £50 million of value from generative AI in 2025, expects more than £100 million in 2026, and has launched an AI-powered financial assistant inside its app.

The hotspots, and the control that matters most for each:

1. **Credit decisioning.** High-risk under the EU AI Act, with a fundamental rights impact assessment for EU deployers; in the UK it engages the Consumer Duty, the automated-decision safeguards in UK GDPR and validation under SS1/23. Key controls: fairness testing that covers proxies for protected characteristics, clear reasons for adverse decisions, challenger models, and human review of borderline declines.
2. **Fraud and financial crime.** Outside the EU's credit-scoring category but inside model risk management and operational resilience. Outcome monitoring must track both fraud caught and customers wrongly stopped, especially vulnerable ones. Deepfake-enabled fraud, such as the Arup case, argues for stronger verification of high-value payment instructions inside the bank itself.
3. **Customer-facing generative AI and agents.** The Consumer Duty's outcomes on understanding and support apply directly. Controls: grounding in approved content, disclosure of AI use, an easy route to a human, recognition of vulnerability, and analysis of complaints. Air Canada is the reminder that the firm owns every answer.
4. **Trading and markets.** Algorithmic trading already carries pre-trade limits, testing, kill switches and real-time monitoring. Knight Capital's loss of more than $460 million in about 45 minutes in 2012, caused by a faulty software deployment, remains the classic lesson in change control.
5. **Human resources.** Recruitment, promotion and performance monitoring are high-risk under the EU AI Act and engage employee consultation rights.
6. **Internal productivity and coding.** The risks are data leakage, intellectual property and insecure code; the controls are approved tools, the AI gateway and a secure development lifecycle.

**Pause and predict.** A bank's fraud-detection model decides which card payments to block. Is it high-risk under the EU AI Act?

<details>
<summary>Show the answer</summary>

**No.** The Act's creditworthiness category expressly excludes fraud detection. But the model is still a model under SS1/23, still part of operational resilience, and still able to harm customers, above all vulnerable ones whose legitimate payments are blocked. "Not high-risk" is a legal classification, not a risk assessment.

</details>

**Grafting onto model risk management.** Extend the SS1/23 inventory and tiering to every AI system, including generative AI and vendor models; extend validation methods to generative and agentic AI; include AI explicitly in the model risk appetite; and record senior manager accountability for AI alongside the existing accountability for model risk. For a global group such as HSBC, the framework must also satisfy supervisors in Asia and elsewhere, which strengthens the case for one unified control framework mapped to many regimes.

---

## Energy

**Public signals.** Shell has reported more than 100 AI applications deployed across its operations, joined the Responsible AI Institute, and has described a dedicated AI governance structure modelled on its information management governance. BP signed a five-year agreement with Palantir in 2024 to add generative AI on top of a digital twin of its oil and gas production that integrates data from more than two million sensors.

The hotspots:

1. **AI in operations and process safety.** Predictive maintenance, anomaly detection, setpoint optimisation and autonomous inspection. The hotspot is any AI that can change a setpoint or influence a safety-related decision; AI used as a safety component in the supply of gas, electricity or heating is high-risk under the EU AI Act. Key controls: independence of safety instrumented systems, management of change for every model update, digital-twin testing, and operator stop authority.
2. **Subsurface and seismic interpretation.** These models inform capital decisions worth billions. Treat them like any material model: uncertainty quantification, independent technical review, documented assumptions.
3. **Trading.** REMIT II requires participants that trade algorithmically in wholesale energy markets to notify their regulator and ACER and keep effective systems and risk controls. AI-driven strategies need the same pre-trade limits, testing and kill switches as any algorithm.
4. **Retail, EV charging and customers.** Ofgem's ethical AI guidance applies, alongside licence conditions on treating customers fairly and protecting vulnerable customers.
5. **Critical infrastructure and cyber security.** AI-enabled attacks and AI dependencies in operational technology fall under network and information security rules, and NIST is developing an AI RMF profile for critical infrastructure.
6. **Sustainability.** AI has its own energy footprint and is also a tool for the transition. Report both.

**Grafting onto process safety.** The bow-tie is the energy industry's native language for risk, and it accommodates AI naturally.

<svg viewBox="0 0 680 362" width="100%" role="img" aria-label="Illustrative bow-tie for a process plant, with loss of containment as the top event. On the left, three threats: an AI that recommends an unsafe setpoint, a model that drifts after a process change, and equipment degradation; preventive barriers are human approval of AI changes, drift checks with management-of-change review, and AI anomaly detection, which is itself AI. On the right, mitigating barriers are an independent safety system, gas detection and alarms, and emergency response, leading to harm to people, environmental release, or asset damage and lost production. The independent safety system must stay free of dependence on AI." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">In a bow-tie, AI can be a threat and a barrier at the same time</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Illustrative bow-tie for a process plant; AI threats in orange, the AI barrier outlined in blue</text>
<text x="79" y="72" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="0.8">Threats</text>
<text x="211" y="72" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="0.8">Preventive barriers</text>
<text x="336" y="72" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="0.8">Top event</text>
<text x="465" y="72" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="0.8">Mitigating barriers</text>
<text x="602" y="72" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="0.8">Consequences</text>
<rect x="20" y="84" width="118" height="54" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.12"/>
<rect x="20" y="84" width="118" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="79" y="97.6" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">AI recommends</text>
<text x="79" y="112.8" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">an unsafe</text>
<text x="79" y="127.9" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">setpoint</text>
<rect x="150" y="84" width="122" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="211" y="105.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Human approval of</text>
<text x="211" y="120.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">AI changes</text>
<line x1="138" y1="111" x2="150" y2="111" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<line x1="272" y1="111" x2="302" y2="177" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<rect x="404" y="84" width="122" height="54" rx="8" class="vf6" fill="#008300" fill-opacity="0.1"/>
<rect x="404" y="84" width="122" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="465" y="97.6" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Independent</text>
<text x="465" y="112.8" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">safety system,</text>
<text x="465" y="127.9" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">kept free of AI</text>
<rect x="544" y="84" width="116" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="602" y="112.8" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Harm to people</text>
<line x1="382" y1="177" x2="404" y2="111" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<line x1="526" y1="111" x2="544" y2="111" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<rect x="20" y="164" width="118" height="54" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.12"/>
<rect x="20" y="164" width="118" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="79" y="185.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Model drifts after</text>
<text x="79" y="200.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">a process change</text>
<rect x="150" y="164" width="122" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="211" y="185.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Drift checks and</text>
<text x="211" y="200.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">MoC review</text>
<line x1="138" y1="191" x2="150" y2="191" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<line x1="272" y1="191" x2="302" y2="191" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<rect x="404" y="164" width="122" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="465" y="185.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Gas detection and</text>
<text x="465" y="200.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">alarms</text>
<rect x="544" y="164" width="116" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="602" y="185.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Environmental</text>
<text x="602" y="200.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">release</text>
<line x1="382" y1="191" x2="404" y2="191" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<line x1="526" y1="191" x2="544" y2="191" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<rect x="20" y="244" width="118" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="79" y="265.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Equipment</text>
<text x="79" y="280.4" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">degradation</text>
<rect x="150" y="244" width="122" height="54" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.12"/>
<rect x="150" y="244" width="122" height="54" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="211" y="265.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">AI anomaly</text>
<text x="211" y="280.4" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">detection</text>
<line x1="138" y1="271" x2="150" y2="271" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<line x1="272" y1="271" x2="302" y2="205" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<rect x="404" y="244" width="122" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="465" y="265.2" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Emergency</text>
<text x="465" y="280.4" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">response</text>
<rect x="544" y="244" width="116" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="602" y="257.6" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">Asset damage</text>
<text x="602" y="272.8" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">and lost</text>
<text x="602" y="287.9" font-size="11" fill="currentColor" text-anchor="middle" opacity="1">production</text>
<line x1="382" y1="205" x2="404" y2="271" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<line x1="526" y1="271" x2="544" y2="271" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.4"/>
<ellipse cx="342" cy="191" rx="44" ry="34" class="vf8 vs8" fill="#e34948" fill-opacity="0.12" stroke="#e34948" stroke-width="1.6"/>
<text x="342" y="189" font-size="12" fill="currentColor" text-anchor="middle" font-weight="700">Loss of</text>
<text x="342" y="204" font-size="12" fill="currentColor" text-anchor="middle" font-weight="700">containment</text>
<text x="20" y="330" font-size="11" fill="currentColor" opacity="0.8">Treat AI barriers like any barrier: performance standards, testing and assurance. Run AI through HAZOP, and</text>
<text x="20" y="344.9" font-size="11" fill="currentColor" opacity="0.8">model changes through management of change.</text>
</svg>

> **Framework: the bow-tie.** A bow-tie puts one **top event**, the moment control is lost, at the knot. On the left sit the **threats** that could cause it and the **preventive barriers** between them; on the right sit the **consequences** and the **mitigating barriers** that limit them. Its value for AI is the one point engineers grasp immediately: AI can appear on both sides of the knot. It is a threat when it recommends an unsafe setpoint or drifts after the process changes, and a barrier when it detects anomalies earlier than people can.

Treat AI barriers with the same barrier management as any other: performance standards, testing and assurance. Keep the mitigating barriers, above all the independent safety instrumented system, free of dependence on AI.

> **Try this prompt.** Prepare an "AI in the bow-tie" workshop for one asset.
>
> ```prompt
> Act as a process safety engineer preparing a bow-tie workshop.
> Asset: [unit or system]. Top event: [for example loss of containment].
> AI systems in use or planned: [list, with what each can influence].
> 1. Identify where each AI system could act as a threat, and where as a preventive or mitigating barrier.
> 2. For each AI barrier, propose a performance standard, a test and an assurance activity.
> 3. Flag any mitigating barrier that depends on AI and should not.
> 4. List the management-of-change triggers a model update should set off.
> ```

> **Professor's note.** The most persuasive sentence in an energy boardroom is often "this is process safety for algorithms". In a bank it is "this is model risk management, extended". Speak each sector's native language and governance stops sounding like an import.

> **Coach's corner.** If you move between sectors, as many executives and advisers do, learn the vocabulary before you need it. A banker who talks about barriers and management of change, or an engineer who talks about model tiering and SM&CR, signals respect for the audience and earns a hearing.

> **Adviser's lens.** Sector depth is the adviser's strongest differentiator. Bring each sector's existing discipline to the first meeting: an AI-extended model risk framework for a bank, an AI-in-the-bow-tie workshop for an energy major. Clients buy from people who already speak their language.

---

## Check yourself

**1. For a retail bank, name three AI hotspots and the most important control for each.**

<details>
<summary>Show the answer</summary>

**Credit decisioning** (fairness testing including proxies, plus explanations); **customer-facing generative AI** (grounding and a route to a human); **trading** (kill switches and change control).

</details>

**2. Why are fraud detection models outside the EU's credit-scoring category, and why must they still be governed carefully?**

<details>
<summary>Show the answer</summary>

The Act **expressly excludes fraud detection** from its creditworthiness category. But fraud models still affect customers through blocked payments, **remain models under model risk management**, and can harm vulnerable customers through false positives.

</details>

**3. What does REMIT II require of energy traders using algorithms?**

<details>
<summary>Show the answer</summary>

**Notification of algorithmic trading to the regulator and ACER**, and **effective systems and risk controls**.

</details>

**4. In the bow-tie, explain how AI can be both a threat and a barrier, and which barrier must stay independent of AI.**

<details>
<summary>Show the answer</summary>

It is a **threat** when it recommends an unsafe setpoint or drifts after a process change, and a **barrier** when it detects anomalies early. **The independent safety instrumented system** must stay free of dependence on AI.

</details>

**5. Which existing discipline would you extend first in a bank, and which in an energy major?**

<details>
<summary>Show the answer</summary>

In a bank, **model risk management under SS1/23**; in an energy major, **process safety management**, with bow-ties and management of change.

</details>

---

## What to carry into Lesson 12

- **Same spine, different hotspots**: customers, credit and markets in banks; safety, infrastructure and trading in energy.
- **"Not high-risk" is a legal label, not a risk assessment**, as fraud models show.
- **Banks extend model risk management**; **energy majors extend process safety**.
- **AI can be a threat and a barrier in the same bow-tie**, and the independent safety system stays free of AI.
- **Speak the sector's language**, and governance stops sounding like an import.

Lesson 12 turns all of this into a plan: four phases over 36 months, each ending at a gate the board can verify.

---

## Go deeper

**Read**

- **CCPS and the Energy Institute, *Bow Ties in Risk Management* (2018).** The standard practitioner's guide to building and maintaining bow-ties.
- **The SEC's 2013 order on Knight Capital.** A short, sobering account of what missing change controls cost in 45 minutes.

**Links**

- [SEC: Knight Capital charged over the 2012 trading incident](https://www.sec.gov/news/press-release/2013-222)
- [Ofgem: ethical AI use in the energy sector](https://www.ofgem.gov.uk/guidance/ethical-ai-use-energy-sector)
- [Offshore Technology: BP extends its partnership with Palantir](https://www.offshore-technology.com/news/bp-extends-partnership-with-palantir/)
- [Yahoo Finance: Lloyds to launch an AI-powered financial assistant](https://finance.yahoo.com/news/lloyds-banking-launch-ai-powered-120219222.html)
