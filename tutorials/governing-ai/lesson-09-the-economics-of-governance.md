# Lesson 9: The Economics of AI and of Governance

*Boards fund what they can value. How to value an AI use case on a risk-adjusted basis, put a number on the governance that protects it, price the cost of delay, and present it all in language a CFO will accept.*

---

## Four pounds for every one

DBS has disclosed the economic value of its AI work since 2021 and reported about S$1 billion of it in 2025. What makes the number credible is not its size but its method: DBS compares the outcomes of customers offered AI-driven solutions with a control group that was not, and counts revenue uplift, cost savings and avoided risk-weighted losses.

This lesson builds the same discipline for a single use case, and then does something most business cases never do: it values the governance itself. In the worked example that runs through the lesson, governance costs £0.74 million in present value and avoids about £3.0 million of expected loss, roughly four pounds of protection for every pound spent, before counting the value of speed.

By the end of this lesson you will be able to identify the levers of AI value, build a risk-adjusted net present value, estimate expected losses with and without controls, quantify the value of governance and the cost of delay, and present all of it in language a CFO will accept.

---

## Five sources of AI value

| Lever | Banking example | Energy example | How to measure it |
| --- | --- | --- | --- |
| Revenue | Faster mortgage decisions, better-targeted offers | Optimised charging demand, trading performance | Incremental margin against a control group, not gross revenue |
| Cost | Case preparation, KYC reviews, software development | Engineering documentation, maintenance planning | Hours released × loaded cost × realisation rate |
| Loss reduction | Fraud and credit losses avoided | Unplanned downtime and incidents avoided | Baseline loss × reduction, against a control group |
| Capital | Lower operational risk losses over time | Smaller spare-parts inventories | Balance sheet change × cost of capital |
| Strategic options | Speed to market, reusable data assets | New energy-transition services | Qualitative unless material; real-options thinking where it is |

> **Did you know?** DBS's AI value rose by about a third in a year, from about S$750 million in 2024 to about S$1 billion in 2025, from more than 2,000 models and 430 use cases. The bank calls the figure approximate, and says it will get harder to isolate as AI becomes part of every workflow. That candour is part of why investors believe it.

---

## The core formulas, in words

The model needs only five ideas. **Gross benefit** is the run-rate benefit from revenue, cost and loss reduction, scaled by a ramp-up factor in the early years. The **risk-adjusted net present value (rNPV)** multiplies benefits by the probability of successful delivery, deducts run costs, governance costs and expected AI losses, and discounts at the hurdle rate. **Expected AI loss** is frequency times severity, summed across risk scenarios. The **value of governance** is the present value of the expected loss it avoids, net of what it costs. And the **cost of delay** is the net benefit forgone for each month a use case is not live.

<details>
<summary>For the curious: the formulas</summary>

B<sub>t</sub> = ρ<sub>t</sub> × (R + C + L), where ρ<sub>t</sub> is the ramp-up in year t, and R, C and L are run-rate revenue, cost and loss-reduction benefits.

rNPV = −I<sub>0</sub> + Σ<sub>t=1..T</sub> (p × B<sub>t</sub> − O<sub>t</sub> − G<sub>t</sub> − EL<sub>t</sub>) ÷ (1 + k)<sup>t</sup>, where I<sub>0</sub> is the initial investment, p the probability of successful delivery, O<sub>t</sub> run costs, G<sub>t</sub> governance costs, EL<sub>t</sub> expected AI losses and k the hurdle rate.

EL<sub>t</sub> = ρ<sub>t</sub> × Σ<sub>i</sub> λ<sub>i</sub> × S<sub>i</sub>, the sum across scenarios i of annual frequency λ times severity S.

V<sub>gov</sub> = Σ<sub>t</sub> (EL<sub>t</sub><sup>without</sup> − EL<sub>t</sub><sup>with</sup> − G<sub>t</sub>) ÷ (1 + k)<sup>t</sup> − G<sub>0</sub>, where G<sub>0</sub> is the one-off governance cost.

Cost of delay = annual net benefit at run rate ÷ 12 × months of delay.

</details>

---

## Worked example: an agent for fraud-case preparation

The example is fictional. Northbridge Bank deploys an agent at autonomy level A1 that prepares fraud investigation cases for human specialists, who make every decision. The field kit workbook reproduces every figure with working formulas.

| Input | Value |
| --- | --- |
| Cases investigated a year | 400,000 |
| Specialist time saved per case | 12 minutes |
| Loaded cost per specialist hour | £45 |
| Share of released capacity actually realised | 70% |
| Fraud losses in scope a year, and the reduction | £40 million, 2% |
| Ramp-up | 40% in year 1, 80% in year 2, 100% from year 3 |
| Probability of successful delivery | 85% |
| Build and launch, including £0.2 million of one-off governance | £2.0 million |
| Run cost; governance and assurance, a year | £0.6 million; £0.15 million |
| Discount rate and horizon | 12%, five years |

At run rate, the productivity benefit is 400,000 cases × 0.2 hours × £45 × 70% = **£2.52 million**, and the fraud reduction is 2% of £40 million = **£0.80 million**, a gross benefit of **£3.32 million** a year.

Expected losses come from a scenario workshop with the risk function, and the controls that make the difference are the ones taught in Lessons 5 and 6.

| Scenario | Without controls | With controls | Controls that make the difference |
| --- | --- | --- | --- |
| Wrong outcome harms a customer | 0.5 a year × £1.2m = £0.60m | 0.1 × £0.8m = £0.08m | Validation, human approval of every decision, outcome monitoring |
| Data leaks through the agent | 0.1 × £4.0m = £0.40m | 0.02 × £4.0m = £0.08m | Gateway data-loss prevention, least privilege, red-teaming |
| Agent acts outside its mandate | 0.2 × £1.0m = £0.20m | 0.02 × £0.5m = £0.01m | Enforced limits, agent identity, tested kill switch |

<svg viewBox="0 0 680 272" width="100%" role="img" aria-label="Expected AI loss a year at run rate for the fictional Northbridge fraud-case agent, without and with governance controls, in pounds million. Wrong outcome harms a customer: 0.60 without, 0.08 with; Data leaks through the agent: 0.40 without, 0.08 with; Agent acts outside its mandate: 0.20 without, 0.01 with. In total, 1.20 million without controls and 0.17 million with them." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Controls cut expected loss from £1.20m to £0.17m a year</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Expected AI loss at run rate, frequency × severity, £ million a year; fictional worked example</text>
<line x1="250" y1="56" x2="250" y2="224" stroke="currentColor" stroke-width="1" stroke-opacity="0.45"/>
<text x="250" y="240" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">0.00</text>
<line x1="325" y1="56" x2="325" y2="224" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="325" y="240" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">0.25</text>
<line x1="400" y1="56" x2="400" y2="224" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="400" y="240" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">0.50</text>
<line x1="475" y1="56" x2="475" y2="224" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="475" y="240" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">0.75</text>
<line x1="550" y1="56" x2="550" y2="224" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="550" y="240" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">1.00</text>
<line x1="625" y1="56" x2="625" y2="224" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="625" y="240" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">1.25</text>
<text x="238" y="78" font-size="11.5" fill="currentColor" text-anchor="end">Wrong outcome harms a customer</text>
<path d="M250,62 L427,62 Q430,62 430,65 L430,73 Q430,76 427,76 L250,76 Z" class="vf2" fill="#eb6834"><title>Wrong outcome harms a customer, without controls: £0.60m</title></path>
<path d="M250,78 L271,78 Q274,78 274,81 L274,89 Q274,92 271,92 L250,92 Z" class="vf1" fill="#2a78d6"><title>Wrong outcome harms a customer, with controls: £0.08m</title></path>
<text x="436" y="73" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">0.60</text>
<text x="280" y="89" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">0.08</text>
<text x="238" y="120" font-size="11.5" fill="currentColor" text-anchor="end">Data leaks through the agent</text>
<path d="M250,104 L367,104 Q370,104 370,107 L370,115 Q370,118 367,118 L250,118 Z" class="vf2" fill="#eb6834"><title>Data leaks through the agent, without controls: £0.40m</title></path>
<path d="M250,120 L271,120 Q274,120 274,123 L274,131 Q274,134 271,134 L250,134 Z" class="vf1" fill="#2a78d6"><title>Data leaks through the agent, with controls: £0.08m</title></path>
<text x="376" y="115" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">0.40</text>
<text x="280" y="131" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">0.08</text>
<text x="238" y="162" font-size="11.5" fill="currentColor" text-anchor="end">Agent acts outside its mandate</text>
<path d="M250,146 L307,146 Q310,146 310,149 L310,157 Q310,160 307,160 L250,160 Z" class="vf2" fill="#eb6834"><title>Agent acts outside its mandate, without controls: £0.20m</title></path>
<path d="M250,162 L250,162 Q253,162 253,165 L253,173 Q253,176 250,176 L250,176 Z" class="vf1" fill="#2a78d6"><title>Agent acts outside its mandate, with controls: £0.01m</title></path>
<text x="316" y="157" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">0.20</text>
<text x="259" y="173" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">0.01</text>
<text x="238" y="214" font-size="11.5" fill="currentColor" text-anchor="end" font-weight="600">Total expected loss</text>
<path d="M250,198 L607,198 Q610,198 610,201 L610,209 Q610,212 607,212 L250,212 Z" class="vf2" fill="#eb6834"><title>Total expected loss, without controls: £1.20m</title></path>
<path d="M250,214 L298,214 Q301,214 301,217 L301,225 Q301,228 298,228 L250,228 Z" class="vf1" fill="#2a78d6"><title>Total expected loss, with controls: £0.17m</title></path>
<text x="616" y="209" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">1.20</text>
<text x="307" y="225" font-size="10.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">0.17</text>
<rect x="250" y="253.2" width="11" height="11" rx="2" class="vf2" fill="#eb6834"/>
<text x="266" y="262" font-size="11" fill="currentColor" opacity="0.85">without controls</text>
<rect x="370.8" y="253.2" width="11" height="11" rx="2" class="vf1" fill="#2a78d6"/>
<text x="386.8" y="262" font-size="11" fill="currentColor" opacity="0.85">with controls</text>
</svg>

<svg viewBox="0 0 680 340" width="100%" role="img" aria-label="Waterfall from the present value of gross benefits to the risk-adjusted net present value for the fictional Northbridge fraud-case agent, at 12 percent over five years, in pounds million: Gross benefits 9.66; Delivery risk -1.45; Build and launch -2.00; Run costs -2.16; Governance and assurance -0.54; Residual AI losses -0.49; Risk-adjusted NPV 3.01. Build and launch includes 0.2 million of one-off governance." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">The fraud-case agent returns a risk-adjusted NPV of £3.0m over five years</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Present values at 12% over five years, £ million; fictional worked example; may not sum because of rounding</text>
<line x1="30" y1="270" x2="660" y2="270" stroke="currentColor" stroke-width="1" stroke-opacity="0.45"/>
<rect x="36" y="75" width="70" height="195" rx="2" class="vf3" fill="#1baf7a" fill-opacity="0.85"><title>Gross benefits: +9.66</title></rect>
<text x="71" y="68" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600" style="font-variant-numeric:tabular-nums">9.66</text>
<line x1="106" y1="75" x2="126" y2="75" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<text x="71" y="288" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">Gross benefits</text>
<rect x="126" y="75" width="70" height="29.3" rx="2" class="vf8" fill="#e34948" fill-opacity="0.7"><title>Delivery risk: -1.45</title></rect>
<text x="161" y="68" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600" style="font-variant-numeric:tabular-nums">−1.45</text>
<line x1="196" y1="104.2" x2="216" y2="104.2" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<text x="161" y="288" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">Delivery risk</text>
<rect x="216" y="104.2" width="70" height="40.4" rx="2" class="vf8" fill="#e34948" fill-opacity="0.7"><title>Build and launch: -2.00</title></rect>
<text x="251" y="97.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600" style="font-variant-numeric:tabular-nums">−2.00</text>
<line x1="286" y1="144.6" x2="306" y2="144.6" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<text x="251" y="288" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">Build and</text>
<text x="251" y="302" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">launch</text>
<rect x="306" y="144.6" width="70" height="43.7" rx="2" class="vf8" fill="#e34948" fill-opacity="0.7"><title>Run costs: -2.16</title></rect>
<text x="341" y="137.6" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600" style="font-variant-numeric:tabular-nums">−2.16</text>
<line x1="376" y1="188.3" x2="396" y2="188.3" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<text x="341" y="288" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">Run costs</text>
<rect x="396" y="188.3" width="70" height="10.9" rx="2" class="vf1" fill="#2a78d6" fill-opacity="0.7"><title>Governance and assurance: -0.54</title></rect>
<text x="431" y="181.3" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600" style="font-variant-numeric:tabular-nums">−0.54</text>
<line x1="466" y1="199.2" x2="486" y2="199.2" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<text x="431" y="288" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">Governance</text>
<text x="431" y="302" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">and assurance</text>
<rect x="486" y="199.2" width="70" height="10" rx="2" class="vf8" fill="#e34948" fill-opacity="0.7"><title>Residual AI losses: -0.49</title></rect>
<text x="521" y="192.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600" style="font-variant-numeric:tabular-nums">−0.49</text>
<line x1="556" y1="209.2" x2="576" y2="209.2" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
<text x="521" y="288" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">Residual AI</text>
<text x="521" y="302" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">losses</text>
<rect x="576" y="209.2" width="70" height="60.8" rx="2" class="vf3" fill="#1baf7a" fill-opacity="0.85"><title>Risk-adjusted NPV: +3.01</title></rect>
<text x="611" y="202.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600" style="font-variant-numeric:tabular-nums">3.01</text>
<text x="611" y="288" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">Risk-adjusted</text>
<text x="611" y="302" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.85">NPV</text>
</svg>

The bridge shows how the present value of gross benefits, £9.66 million, becomes a risk-adjusted NPV of £3.01 million after delivery risk, build, run costs, governance and residual losses.

| Measure | Result |
| --- | --- |
| Risk-adjusted NPV with governance | £3.01 million |
| Return on investment, present value terms | 58% |
| Undiscounted payback | About 2.2 years |
| NPV of the same deployment without governance controls | £0.76 million |
| Present value of governance costs | £0.74 million |
| Present value of expected loss avoided by governance | £3.00 million |
| Net value of governance | £2.26 million: about £4 of avoided loss per £1 spent |
| Cost of delay at run rate | About £0.16 million a month |

<svg viewBox="0 0 680 300" width="100%" role="img" aria-label="Cumulative undiscounted net cash flow for the fictional fraud-case agent over five years, with and without governance, in pounds million. With governance: year 0 -2.00, year 1 -1.69, year 2 -0.32, year 3 1.58, year 4 3.49, year 5 5.39; payback after about 2.2 years. Without governance controls: year 0 -1.80, year 1 -1.75, year 2 -1.05, year 3 -0.03, year 4 0.99, year 5 2.01; payback after about 3.0 years. Governance costs more at the start and still pays back sooner, because it avoids more expected loss than it costs." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Governance costs more on day one and still pays back sooner</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Cumulative net cash flow, undiscounted, £ million; fictional fraud-case agent with and without controls</text>
<line x1="70" y1="240.7" x2="620" y2="240.7" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="62" y="244.7" font-size="11" fill="currentColor" text-anchor="end" opacity="0.72" style="font-variant-numeric:tabular-nums">-2</text>
<line x1="70" y1="195.5" x2="620" y2="195.5" stroke="currentColor" stroke-width="1" stroke-opacity="0.45"/>
<text x="62" y="199.5" font-size="11" fill="currentColor" text-anchor="end" opacity="0.72" style="font-variant-numeric:tabular-nums">0</text>
<line x1="70" y1="150.4" x2="620" y2="150.4" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="62" y="154.3" font-size="11" fill="currentColor" text-anchor="end" opacity="0.72" style="font-variant-numeric:tabular-nums">2</text>
<line x1="70" y1="105.2" x2="620" y2="105.2" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="62" y="109.1" font-size="11" fill="currentColor" text-anchor="end" opacity="0.72" style="font-variant-numeric:tabular-nums">4</text>
<line x1="70" y1="60" x2="620" y2="60" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="62" y="64" font-size="11" fill="currentColor" text-anchor="end" opacity="0.72" style="font-variant-numeric:tabular-nums">6</text>
<text x="70" y="270" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">year 0</text>
<text x="180" y="270" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">year 1</text>
<text x="290" y="270" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">year 2</text>
<text x="400" y="270" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">year 3</text>
<text x="510" y="270" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">year 4</text>
<text x="620" y="270" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65">year 5</text>
<polyline points="70,236.2 180,235.1 290,219.3 400,196.2 510,173.2 620,150.1" class="vs2" stroke="#eb6834" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-dasharray="6 4"/>
<polyline points="70,240.7 180,233.7 290,202.7 400,159.7 510,116.8 620,73.8" class="vs1" stroke="#2a78d6" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round" fill="none"/>
<circle cx="70" cy="240.7" r="4.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>With governance, year 0: -2.00</title></circle>
<circle cx="180" cy="233.7" r="4.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>With governance, year 1: -1.69</title></circle>
<circle cx="290" cy="202.7" r="4.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>With governance, year 2: -0.32</title></circle>
<circle cx="400" cy="159.7" r="4.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>With governance, year 3: 1.58</title></circle>
<circle cx="510" cy="116.8" r="4.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>With governance, year 4: 3.49</title></circle>
<circle cx="620" cy="73.8" r="4.5" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"><title>With governance, year 5: 5.39</title></circle>
<circle cx="70" cy="236.2" r="4" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Without governance, year 0: -1.80</title></circle>
<circle cx="180" cy="235.1" r="4" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Without governance, year 1: -1.75</title></circle>
<circle cx="290" cy="219.3" r="4" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Without governance, year 2: -1.05</title></circle>
<circle cx="400" cy="196.2" r="4" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Without governance, year 3: -0.03</title></circle>
<circle cx="510" cy="173.2" r="4" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Without governance, year 4: 0.99</title></circle>
<circle cx="620" cy="150.1" r="4" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"><title>Without governance, year 5: 2.01</title></circle>
<line x1="308.4" y1="189.5" x2="308.4" y2="201.5" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="300.4" y="186.5" font-size="11" fill="currentColor" text-anchor="end" font-weight="600">payback 2.2 years</text>
<line x1="403.4" y1="189.5" x2="403.4" y2="201.5" class="vs2" stroke="#eb6834" stroke-width="2"/>
<text x="403.4" y="221.5" font-size="11" fill="currentColor" text-anchor="middle" font-weight="600">payback 3.0 years</text>
<text x="616" y="63.8" font-size="11.5" fill="currentColor" text-anchor="end" font-weight="600">with governance</text>
<text x="616" y="138.1" font-size="11.5" fill="currentColor" text-anchor="end" font-weight="600">without governance controls</text>
</svg>

One result surprises most finance teams. Governance adds £0.2 million of cost on day one, yet the governed deployment pays back after about 2.2 years against about 3.0 without controls, because it avoids more expected loss each year than it costs.

---

## Three arguments that win the CFO

1. **Protection.** Every pound of governance avoids about four pounds of expected loss. That ratio, calculated with Finance and Risk, is more persuasive than any principle.
2. **Speed.** Each month the paved road saves is worth about £0.16 million here. If governance shortens approval by three months, that is about £0.48 million, more than three years of governance running costs.
3. **Permission to scale.** The decisive argument is often the simplest.

**Pause and predict.** The arithmetic says this deployment is worth £0.76 million without governance controls. Is that the right number to put in front of the board?

<details>
<summary>Show the answer</summary>

**No: the honest number is zero.** A regulated bank cannot responsibly deploy an agent like this without validation, monitoring and accountable oversight, so the system should not go live at all. The whole £3.01 million depends on governance existing.

</details>

<svg viewBox="0 0 680 208" width="100%" role="img" aria-label="Three ways to value the same deployment. With governance, its risk-adjusted NPV is 3.01 million pounds. Without governance controls, the arithmetic gives 0.76 million because expected losses are higher. But a regulated bank should not deploy this agent at all without validation, monitoring and accountable oversight, so the honest value without governance is zero." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Without governance, the honest NPV is not £0.76m; it is zero</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Risk-adjusted NPV of the same fraud-case agent, £ million</text>
<text x="248" y="77" font-size="11.5" fill="currentColor" text-anchor="end" font-weight="600">With governance</text>
<path d="M260,60 L593.7,60 Q596.7,60 596.7,63 L596.7,81 Q596.7,84 593.7,84 L260,84 Z" class="vf1" fill="#2a78d6"/>
<text x="604.7" y="77" font-size="11.5" fill="currentColor" font-weight="600">£3.01m</text>
<text x="248" y="121" font-size="11.5" fill="currentColor" text-anchor="end">Without governance controls</text>
<path d="M260,104 L341.6,104 Q344.6,104 344.6,107 L344.6,125 Q344.6,128 341.6,128 L260,128 Z" class="vf2" fill="#eb6834"/>
<text x="352.6" y="121" font-size="11.5" fill="currentColor" font-weight="600">£0.76m  (arithmetic only)</text>
<text x="248" y="165" font-size="11.5" fill="currentColor" text-anchor="end">Without governance, in a regulated bank</text>
<line x1="260" y1="148" x2="260" y2="172" class="vs8" stroke="#e34948" stroke-width="3"/>
<text x="268" y="165" font-size="11.5" fill="currentColor" font-weight="600">£0.00m  (it should not go live)</text>
</svg>

---

## How to run the calculator

1. Enter volumes and unit values, citing the source of each number.
2. Set the ramp-up profile and the probability of successful delivery.
3. Enter costs, keeping governance and assurance on their own lines so their value can be shown.
4. Run a scenario workshop with the risk function to estimate frequency and severity with and without controls, using internal loss data and external incidents.
5. Read the outputs, then move each key driver up and down by 20% and report the ones that change the decision.
6. Ask Finance to validate the benefits before the case reaches the Council, and track actual benefits quarterly against it: that feeds the value-realised measure on the board page.

The [field kit workbook](tutorials/governing-ai/downloads/governing-ai-field-kit.xlsx) holds the calculator and the expected-loss workshop, with this example filled in.

> **Tip.** Run the scenario workshop with the people who will own the losses, not just the people who will build the system. Estimating a frequency and a severity together forces the operational risk team, the product owner and the validator to agree what "bad" looks like, which is worth more than the number itself.

---

## Common errors

- **Counting hours as cash.** Time saved is not money saved unless capacity is released or redeployed; the realisation rate exists for this reason.
- **Ignoring run costs that scale with use.** Token and licence costs grow with adoption. In McKinsey's 2026 survey, about one in five organisations said AI operating costs were constraining their AI use.
- **Ignoring ramp-up and delivery risk**, which makes every case look better than reality.
- **Double counting** the same benefit across overlapping use cases.
- **No control group**, so market movements are credited to AI.
- **Treating governance as overhead** rather than part of the cost of the use case, which hides its value and makes it the first thing cut.

> **Try this prompt.** Let an assistant play the toughest finance partner you know before the real one sees the case.
>
> ```prompt
> Act as a sceptical CFO's finance business partner reviewing an AI business case.
> Inputs: [volumes, unit values, realisation rate, ramp-up, delivery probability, build, run and governance costs, discount rate].
> Expected-loss scenarios, without and with controls: [list frequency and severity for each].
> 1. Recompute the run-rate benefit, the risk-adjusted NPV and the payback, showing your working.
> 2. Find any double counting, hours counted as cash, missing run costs or missing control group.
> 3. Tell me which two inputs, moved by 20%, would change the decision.
> 4. State the kill criteria you would want me to commit to.
> ```

> **Professor's note.** The most persuasive number is rarely the biggest. It is the one Finance has validated. A £3 million case signed off by the CFO's team will beat a £30 million case that nobody believes, and it will make the next case easier to approve.

> **Coach's corner.** Learn to present in the CFO's vocabulary: net present value, payback, sensitivity, and what you would stop if the numbers fail to arrive. Volunteering the kill criteria for your own programme is the fastest way to earn a finance director's trust.

> **Adviser's lens.** Value cases are where advisers most often overclaim. Build the case with the client's Finance team, use their discount rate and loss data, show the governance costs explicitly, and let them own the numbers. Credibility compounds; a single inflated case can end a relationship.

---

## Check yourself

**1. Write the risk-adjusted NPV formula and explain each term.**

<details>
<summary>Show the answer</summary>

rNPV equals **minus the initial investment, plus the sum over years of (delivery probability × gross benefit, minus run costs, governance costs and expected AI losses), each discounted at the hurdle rate.**

</details>

**2. Why does the calculator apply a realisation rate to productivity savings?**

<details>
<summary>Show the answer</summary>

**Time saved is not cash** unless capacity is released or redeployed; the realisation rate converts hours into value that can actually be captured.

</details>

**3. In the worked example, how is the ratio of avoided loss to governance cost calculated, and what is it?**

<details>
<summary>Show the answer</summary>

The present value of expected loss avoided, **£3.00 million**, divided by the present value of governance costs, **£0.74 million**: about **four to one**.

</details>

**4. What is the monthly cost of delay at run rate, and how would you use it in a debate about approval speed?**

<details>
<summary>Show the answer</summary>

About **£0.16 million a month**: the run-rate annual net benefit of £1.90 million divided by twelve. Use it to **price slow approvals** and to justify investment in the fast lane.

</details>

**5. Name three common errors in AI business cases and the correction for each.**

<details>
<summary>Show the answer</summary>

**Counting hours as cash** (apply a realisation rate); **ignoring run costs that scale with use** (model cost per transaction); **no control group** (use A/B tests or matched controls).

</details>

---

## What to carry into Lesson 10

- **Value AI on a risk-adjusted basis**: delivery probability, ramp-up and expected losses belong in the model.
- **Expected loss is frequency × severity**, estimated with and without controls in a workshop with the risk owners.
- **Value the governance itself**: here, about £4 of avoided loss for every £1 spent.
- **Price delay**: each month of approval time has a cost the CFO understands.
- **Without governance, the honest value of a regulated use case is zero.**

Lesson 10 turns from numbers to people: literacy, culture and the behaviours that decide whether controls are followed or worked around.

---

## Go deeper

**Read**

- **Douglas Hubbard, *How to Measure Anything* (2007).** How to estimate frequencies and severities you think cannot be measured, with calibrated ranges instead of false precision.
- **Ajay Agrawal, Joshua Gans and Avi Goldfarb, *Power and Prediction* (2022).** Why the largest AI value comes from redesigning systems, not from point savings.

**Links**

- [DBS: CEO reflections, annual report 2025](https://www.dbs.com/annualreports/2025/ceo-reflections.html)
- [Forrester: DBS Bank's billion-dollar AI dream, realised](https://www.forrester.com/blogs/dbs-banks-billion-dollar-ai-dream-realized)
- [McKinsey: The state of AI in 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)
- [Field kit workbook: the value calculator and expected-loss workshop](tutorials/governing-ai/downloads/governing-ai-field-kit.xlsx)
