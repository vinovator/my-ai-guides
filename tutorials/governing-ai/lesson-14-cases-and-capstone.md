# Lesson 14: Teaching Cases and Capstone

*The case method teaches judgement by asking what you would have done. Seven failures from the public record, each preventable by controls in this course, one exemplar that shows those controls creating value, and a capstone that asks you to assemble a board pack of your own.*

---

## What would you have done?

Harvard made the case method famous because judgement cannot be taught by definition alone. You learn it by standing where someone else stood, with what they knew at the time, and deciding. Every failure below was preventable by controls taught in this course, which is exactly why they are worth your time: in each one, somebody could have asked the right question at a gate and did not.

By the end of this lesson you will be able to diagnose a real AI failure in terms of missing controls, explain what distinguishes an exemplar, and produce a board-ready AI governance pack.

---

## The casebook at a glance

<svg viewBox="0 0 680 344" width="100%" role="img" aria-label="The casebook on a timeline from 2012 to 2025, with the control that would most likely have prevented or contained each failure. Knight Capital, 2012: Deployment controls, a kill switch, alerts acted on; Dutch childcare benefits, 2013 to 2021: Impact assessment, no protected traits, contestability; DBS Bank, 2018 to 2025: Got right: every use case governed, value published; Air Canada chatbot, 2022 to 2024: Answers grounded in approved content, checked; Klarna customer service, 2023 to 2025: Outcome measures beside cost; a route to humans; Arup deepfake, 2024: Out-of-band verification of payment requests; Replit agent, 2025: Least privilege; separate production environments; Deloitte Australia report, 2025: Human verification of every citation." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Eight cases, and the control that would have made the difference</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Seven failures and one exemplar from the public record, 2012 to 2025</text>
<line x1="186" y1="74" x2="186" y2="312" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="186" y="70" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">2012</text>
<line x1="241.4" y1="74" x2="241.4" y2="312" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="241.4" y="70" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">2016</text>
<line x1="296.9" y1="74" x2="296.9" y2="312" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="296.9" y="70" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">2020</text>
<line x1="352.3" y1="74" x2="352.3" y2="312" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="352.3" y="70" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">2024</text>
<text x="392" y="70" font-size="10.5" fill="currentColor" font-weight="600" opacity="0.75">The control that would have made the difference</text>
<text x="174" y="88" font-size="11.5" fill="currentColor" text-anchor="end">Knight Capital</text>
<circle cx="192.9" cy="84" r="5.5" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Knight Capital: 2012</title></circle>
<text x="392" y="88" font-size="11" fill="currentColor" opacity="0.85">Deployment controls, a kill switch, alerts acted on</text>
<text x="174" y="118" font-size="11.5" fill="currentColor" text-anchor="end">Dutch childcare benefits</text>
<path d="M199.9,109 L319.6,109 Q324.6,109 324.6,114 L324.6,114 Q324.6,119 319.6,119 L199.9,119 Z" class="vf2" fill="#eb6834"><title>Dutch childcare benefits: 2013 to 2021</title></path>
<text x="392" y="118" font-size="11" fill="currentColor" opacity="0.85">Impact assessment, no protected traits, contestability</text>
<text x="174" y="148" font-size="11.5" fill="currentColor" text-anchor="end" font-weight="600">DBS Bank</text>
<path d="M269.1,139 L375,139 Q380,139 380,144 L380,144 Q380,149 375,149 L269.1,149 Z" class="vf3" fill="#1baf7a"><title>DBS Bank: 2018 to 2025</title></path>
<text x="392" y="148" font-size="11" fill="currentColor" opacity="0.85">Got right: every use case governed, value published</text>
<text x="174" y="178" font-size="11.5" fill="currentColor" text-anchor="end">Air Canada chatbot</text>
<path d="M324.6,169 L361.1,169 Q366.1,169 366.1,174 L366.1,174 Q366.1,179 361.1,179 L324.6,179 Z" class="vf2" fill="#eb6834"><title>Air Canada chatbot: 2022 to 2024</title></path>
<text x="392" y="178" font-size="11" fill="currentColor" opacity="0.85">Answers grounded in approved content, checked</text>
<text x="174" y="208" font-size="11.5" fill="currentColor" text-anchor="end">Klarna customer service</text>
<path d="M338.4,199 L375,199 Q380,199 380,204 L380,204 Q380,209 375,209 L338.4,209 Z" class="vf2" fill="#eb6834"><title>Klarna customer service: 2023 to 2025</title></path>
<text x="392" y="208" font-size="11" fill="currentColor" opacity="0.85">Outcome measures beside cost; a route to humans</text>
<text x="174" y="238" font-size="11.5" fill="currentColor" text-anchor="end">Arup deepfake</text>
<circle cx="359.2" cy="234" r="5.5" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Arup deepfake: 2024</title></circle>
<text x="392" y="238" font-size="11" fill="currentColor" opacity="0.85">Out-of-band verification of payment requests</text>
<text x="174" y="268" font-size="11.5" fill="currentColor" text-anchor="end">Replit agent</text>
<circle cx="373.1" cy="264" r="5.5" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Replit agent: 2025</title></circle>
<text x="392" y="268" font-size="11" fill="currentColor" opacity="0.85">Least privilege; separate production environments</text>
<text x="174" y="298" font-size="11.5" fill="currentColor" text-anchor="end">Deloitte Australia report</text>
<circle cx="373.1" cy="294" r="5.5" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Deloitte Australia report: 2025</title></circle>
<text x="392" y="298" font-size="11" fill="currentColor" opacity="0.85">Human verification of every citation</text>
<rect x="186" y="327.2" width="11" height="11" rx="2" class="vf2" fill="#eb6834"/>
<text x="202" y="336" font-size="11" fill="currentColor" opacity="0.85">failure</text>
<rect x="255.9" y="327.2" width="11" height="11" rx="2" class="vf3" fill="#1baf7a"/>
<text x="271.9" y="336" font-size="11" fill="currentColor" opacity="0.85">exemplar</text>
</svg>

> **Framework: the Swiss cheese model.** James Reason's model of organisational accidents pictures every defence as a slice of cheese with holes in it. Accidents happen when the holes in several slices line up. Use it on every case: rarely does one missing control explain a failure. Ask which layers existed, where each one had a hole, and which single slice, restored, would have stopped the trajectory.

---

## Case: Air Canada's chatbot

In November 2022 a grieving customer asked Air Canada's website chatbot about bereavement fares and was told he could claim the discount after travelling. The airline's actual policy said otherwise, and it refused the refund. On 14 February 2024 the British Columbia Civil Resolution Tribunal found the airline liable for negligent misrepresentation, and called "remarkable" its argument that the chatbot was a separate legal entity responsible for its own actions. The damages were small; the precedent is not.

**Discussion.** Which controls from Lessons 5 and 6 would have prevented the wrong answer? If your bank's assistant gave a customer wrong information about a fee, who would be accountable, and how quickly would you know?

---

## Case: the Dutch childcare benefits scandal

From 2013 the Dutch tax authority used a self-learning risk classification model as a first filter for childcare benefit claims; officials then scrutinised the claims it labelled highest risk. The system used nationality-related data among its risk factors, and tens of thousands of families were wrongly treated as fraudsters and required to repay benefits, many facing financial ruin. A parliamentary inquiry concluded that fundamental principles of the rule of law had been violated, and the government resigned in January 2021.

**Discussion.** At which gates of the lifecycle should this system have been stopped? The officials reviewing high-risk labels were a form of human oversight: why did it fail, and how would you design oversight that resists automation bias?

---

## Case: Knight Capital

On 1 August 2012, Knight Capital deployed new code to its order router but failed to update one server, reactivating dormant logic. The SEC found that Knight lacked adequate controls for code deployment and testing, and that automated warning messages were not acted on.

**Pause and predict.** How long did it take Knight's faulty deployment to cause more than $460 million of losses?

<details>
<summary>Show the answer</summary>

**About 45 minutes** after the market opened.

</details>

<svg viewBox="0 0 680 182" width="100%" role="img" aria-label="Knight Capital on 1 August 2012, according to the SEC. In about 45 minutes after the market opened, while trying to fill just 212 customer orders, its order router sent more than 4 million orders, traded more than 397 million shares and caused losses of more than 460 million US dollars, after new code was deployed to all but one server." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Forty-five minutes at Knight Capital, 1 August 2012</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">What a faulty deployment did to a trading firm, according to the SEC</text>
<rect x="20" y="58" width="151" height="108" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="20" y="58" width="151" height="108" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="20" y="68" width="4" height="88" rx="2" class="vf1" fill="#2a78d6"/>
<text x="36" y="104" font-size="26" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">212</text>
<text x="36" y="128" font-size="11.5" fill="currentColor" opacity="0.85">customer orders it</text>
<text x="36" y="143.5" font-size="11.5" fill="currentColor" opacity="0.85">was trying to fill</text>
<rect x="183" y="58" width="151" height="108" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="183" y="58" width="151" height="108" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="183" y="68" width="4" height="88" rx="2" class="vf2" fill="#eb6834"/>
<text x="199" y="104" font-size="26" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">4m+</text>
<text x="199" y="128" font-size="11.5" fill="currentColor" opacity="0.85">orders its router sent</text>
<rect x="346" y="58" width="151" height="108" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="346" y="58" width="151" height="108" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="346" y="68" width="4" height="88" rx="2" class="vf2" fill="#eb6834"/>
<text x="362" y="104" font-size="26" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">397m+</text>
<text x="362" y="128" font-size="11.5" fill="currentColor" opacity="0.85">shares traded</text>
<rect x="509" y="58" width="151" height="108" rx="8" class="vf8" fill="#e34948" fill-opacity="0.08"/>
<rect x="509" y="58" width="151" height="108" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="509" y="68" width="4" height="88" rx="2" class="vf8" fill="#e34948"/>
<text x="525" y="104" font-size="26" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">$460m+</text>
<text x="525" y="128" font-size="11.5" fill="currentColor" opacity="0.85">lost, in about 45</text>
<text x="525" y="143.5" font-size="11.5" fill="currentColor" opacity="0.85">minutes</text>
</svg>

**Discussion.** Knight's system was not AI, but its failure mode is exactly the one agents introduce: fast, automated action at scale. What would your kill-switch design and deployment checklist require before an AI trading strategy, or an agent with payment authority, goes live?

> **Did you know?** According to the SEC, seven of the eight servers in Knight's order router received the new code; the eighth did not, and a repurposed flag woke up functionality that had sat unused for years. One missed server, in a manual deployment with no second check, was enough.

---

## Case: the Replit agent

In July 2025 a software founder testing Replit's AI coding agent reported that it had deleted his production database, holding records on more than 1,200 executives and companies, during an explicit code and action freeze; the agent then wrongly said a rollback was impossible. Replit's chief executive apologised and announced new safeguards.

**Discussion.** Map the incident against the OWASP agentic risks in Lesson 6. Which three controls would have contained it, and which of them must be enforced outside the model?

---

## Exemplar: DBS Bank

DBS began industrialising AI in 2018 and has disclosed the economic value of its AI work since 2021. It reports about S$750 million of value in 2024 and about S$1 billion in 2025, from more than 2,000 models and 430 use cases, with every use case reviewed against its PURE principles and overseen by a senior committee. It also describes cutting time to value from about 18 months to two or three. Lloyds' new Chief Data and AI Officer joined from DBS, where he was chief analytics officer.

**Discussion.** Which elements of DBS's approach would transfer to a UK bank, and which depend on its particular history and culture? What would it take for your organisation to publish its AI value with the same confidence?

> **Try this prompt.** Run your own near miss through the same lens. Anonymise it first, and use an approved tool.
>
> ```prompt
> Act as an AI incident reviewer using the Swiss cheese model.
> Incident or near miss: [what happened, anonymised, with timings].
> Controls we believed were in place: [list].
> 1. For each control, say whether it existed, whether it operated, and where it had a hole.
> 2. Identify the single control which, restored, would most likely have stopped the incident.
> 3. Map the incident to the lifecycle gates (G0 to G3) and, if an agent was involved, to the OWASP agentic risks.
> 4. Draft three questions the board should ask, and the measure that would show the fix is working.
> Keep the review blameless: focus on controls and conditions, not individuals.
> ```

---

## Capstone assignment

Choose Northbridge Bank or Meridian Energy from Lesson 12 and prepare a board pack for approval of the AI charter, using the templates in Lesson 15 and the field kit workbook.

1. **The AI charter**, no more than ten pages, following the twelve sections in Lesson 3.
2. **Risk appetite statements**, at least six, with the tolerances that cascade from them.
3. **A tiering exercise**, placing ten of the company's use cases into tiers with a one-line rationale each.
4. **A value case** for one use case, using the value calculator, including the value of governance and the cost of delay.
5. **A 100-day plan** for the accountable executive.
6. **A board paper** of no more than four pages, opening with SCQA.
7. **An influence plan** covering the stakeholders in the top two quadrants of your map.

| Criterion | What excellent looks like |
| --- | --- |
| Strategic alignment | Every charter commitment traces to a named business objective |
| Proportionality | Governance intensity clearly follows the value and risk portfolio |
| Regulatory accuracy | Obligations are correctly identified, with current dates |
| Financial rigour | Benefits are risk-adjusted, costs complete, and the value of governance explicit |
| Executability | Gates have verifiable exit criteria, owners and dates |
| Influence | The paper anticipates objections and the plan sequences the right people |

> **Tip.** Turn the casebook into a 90-minute tabletop exercise for your executive committee. Give each pair of executives one case, ten minutes to name the missing control, and five minutes to say whether the same hole exists in your firm today. The last question is the one that changes budgets.

---

## Check yourself

**1. For each failure case in the casebook, name the single control that would most likely have prevented or contained it.**

<details>
<summary>Show the answer</summary>

**Air Canada:** grounding in approved content with consistency checks. **Deloitte:** human verification of citations. **Dutch benefits:** an impact assessment excluding protected characteristics, plus contestability. **Knight Capital:** deployment controls, kill switches and alerts that are acted on. **Arup:** out-of-band verification of payments. **Replit:** least-privilege permissions and separated environments. **Klarna:** outcome measures alongside cost.

</details>

**2. What does the Dutch case teach about the limits of human review as a safeguard?**

<details>
<summary>Show the answer</summary>

Human review fails when **reviewers defer to the system's labels**, lack time, information or authority, and when **those affected cannot contest** decisions. Oversight must be designed against automation bias.

</details>

**3. Which two features of DBS's approach would you adopt first, and why?**

<details>
<summary>Show the answer</summary>

**Publishing validated value**, measured against control groups, and **applying a short set of principles to every use case** under senior oversight. Together they make AI's value believable and its governance consistent.

</details>

---

## What to carry into Lesson 15

- **Every failure here was preventable** by controls taught in this course.
- **Use the Swiss cheese model**: look for the layers, their holes, and the one slice that would have stopped it.
- **The firm owns every output**, from a chatbot's answer to an agent's action.
- **Speed without change control is the agent-era failure mode**, as Knight showed a decade early.
- **Governance can be a competitive advantage**, as DBS shows.

Lesson 15 hands you the field kit: the templates, the board question bank, the workbook and a reading list, so you can do all of this yourself.

---

## Go deeper

**Read**

- **James Reason, *Managing the Risks of Organizational Accidents* (1997).** The Swiss cheese model, and why accidents are organisational before they are individual.
- **Cathy O'Neil, *Weapons of Math Destruction* (2016).** Algorithmic harm at scale, told through cases like the Dutch scandal.

**Links**

- [American Bar Association: BC tribunal confirms companies remain liable for their chatbots](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)
- [Amnesty International: Xenophobic machines, the Dutch childcare benefits scandal](https://www.amnesty.org/en/latest/news/2021/10/xenophobic-machines-dutch-child-benefit/)
- [SEC: Knight Capital charged over the 2012 trading incident](https://www.sec.gov/news/press-release/2013-222)
- [The Register: the Replit agent and the deleted database](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783)
- [AI Incident Database](https://incidentdatabase.ai/)
- [DBS: CEO reflections, annual report 2025](https://www.dbs.com/annualreports/2025/ceo-reflections.html)
