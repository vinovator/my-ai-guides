# Lesson 8: Measuring What Matters

*About a dozen measures on one page for the board, balanced across value, trust, control and capability, each with a threshold tied to the risk appetite, plus the measure that wins the political argument: how fast governance itself runs.*

---

## Within a year, the firm will chase whatever the board sees

Measurement is not a reporting exercise. It is a decision about what the organisation will pay attention to. Put the number of AI use cases on the board page and the firm will produce use cases. Put value realised, monitoring coverage and governance velocity there instead, and within a year the whole firm will be organised around improving those.

The board should see about a dozen measures on one page, balanced across value, trust, control and capability, each with a threshold tied to the risk appetite and a named owner. Behind that page sits a fuller catalogue for the AI Governance Council, and live operational dashboards for the teams who run each system.

By the end of this lesson you will be able to design a three-level measurement architecture, distinguish performance, risk and control indicators, choose a balanced set of board measures, derive thresholds from risk appetite, measure the speed of governance itself, and avoid the traps that undermine credibility.

---

## Three kinds of indicator, three altitudes

- **Key performance indicators (KPIs)** tell you whether you are achieving your objectives: value realised, adoption, the speed of the governance process.
- **Key risk indicators (KRIs)** tell you whether risk is rising towards the limits of your appetite: incidents, drift, complaints, overdue reviews.
- **Key control indicators (KCIs)** tell you whether controls are operating: inventory coverage, validation completed on time, monitoring in place.

Good sets mix **leading** indicators, which warn before harm occurs, with **lagging** indicators, which confirm what happened. A dashboard made only of lagging indicators tells the board about problems it can no longer prevent.

<svg viewBox="0 0 680 266" width="100%" role="img" aria-label="Three audiences, three altitudes of measurement. The board or Board Risk Committee sees about twelve measures quarterly, on one page with a written verdict, decisions required and the regulatory horizon. The AI Governance Council sees about forty measures monthly, by business unit and tier, on a dashboard with drill-down. Operational teams watch each system continuously, with live alerts on performance, drift, groundedness, override rates and cost." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">One page for the board, forty measures for the council, live alerts for the teams</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Three audiences, three altitudes: the same data, aggregated differently</text>
<rect x="20" y="54" width="640" height="60" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.08"/>
<rect x="20" y="54" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="20" y="62" width="5" height="44" rx="2" class="vf7" fill="#4a3aa7"/>
<rect x="585.1" y="76" width="60.9" height="16" rx="3" class="vf7" fill="#4a3aa7" fill-opacity="0.35"/>
<text x="38" y="74" font-size="12.5" fill="currentColor" font-weight="600">Board or Board Risk Committee</text>
<text x="38" y="90" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">About 12 measures · quarterly</text>
<text x="38" y="105" font-size="11" fill="currentColor" opacity="0.75">One page with a written verdict, decisions required and the regulatory horizon</text>
<rect x="20" y="122" width="640" height="60" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="20" y="122" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="20" y="130" width="5" height="44" rx="2" class="vf1" fill="#2a78d6"/>
<rect x="552.6" y="144" width="93.4" height="16" rx="3" class="vf1" fill="#2a78d6" fill-opacity="0.35"/>
<text x="38" y="142" font-size="12.5" fill="currentColor" font-weight="600">AI Governance Council</text>
<text x="38" y="158" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">About 40 measures · monthly</text>
<text x="38" y="173" font-size="11" fill="currentColor" opacity="0.75">By business unit and tier; exceptions and their age; drill-down</text>
<rect x="20" y="190" width="640" height="60" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.08"/>
<rect x="20" y="190" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="20" y="198" width="5" height="44" rx="2" class="vf3" fill="#1baf7a"/>
<rect x="516" y="212" width="130" height="16" rx="3" class="vf3" fill="#1baf7a" fill-opacity="0.35"/>
<text x="38" y="210" font-size="12.5" fill="currentColor" font-weight="600">Operational teams</text>
<text x="38" y="226" font-size="11" fill="currentColor" font-weight="600" opacity="0.8">Per system · continuous</text>
<text x="38" y="241" font-size="11" fill="currentColor" opacity="0.75">Performance, drift, groundedness, override rates, cost; live alerts</text>
</svg>

> **Framework: the balanced scorecard.** Robert Kaplan and David Norton's balanced scorecard, first published in *Harvard Business Review* in 1992, stops a board looking at money alone or risk alone. Adapted for AI governance, its four perspectives become **value** (is AI paying back?), **trust** (are customers and colleagues well served?), **control** (are our controls working?) and **capability** (are we building the skills and maturity to do more safely?). Check the board page against all four.

---

## The board dozen

The thresholds are illustrative and must be calibrated to each firm's appetite. The field kit workbook holds the full catalogue, with formulas, owners, data sources and frequencies.

| # | Measure | Type | Definition | Illustrative threshold |
| --- | --- | --- | --- | --- |
| 1 | Inventory coverage | Control | Discovered AI systems registered with an owner and a tier | Green at 98% or more; red below 95% |
| 2 | Validated before go-live | Control | Tier 1 and 2 systems independently validated before deployment | 100%; any exception is red |
| 3 | Overdue reviews | Risk | Tier 1 and 2 systems past their revalidation date | Green at zero; red above three |
| 4 | Monitoring coverage | Control | Tier 1 and 2 systems with live monitoring of performance, drift and outcomes against thresholds | Green at 95% or more |
| 5 | AI incidents | Risk | Incidents by severity, with time to detect and resolve | Any severity 1 incident is red |
| 6 | Customer outcomes | Risk | Complaints per 10,000 AI-assisted interactions, upheld complaints, outcome tests | Agreed per use case |
| 7 | Third-party AI standards | Control | Material vendor AI with required contract terms and validation evidence | Green at 95% or more |
| 8 | Agent limits | Risk | Agents at A2 and above with enforced limits and a kill switch tested in 90 days | 100% |
| 9 | Value realised | Performance | Benefits validated by Finance against business cases | Green at 90% of plan or more |
| 10 | Governance velocity | Performance | Median days from intake to go-live by tier; share of gates within service level | Agreed per tier |
| 11 | AI literacy | Capability | Role-appropriate training completed, board and senior managers included | Green at 95% or more |
| 12 | Regulatory readiness | Performance | EU high-risk requirements met for in-scope systems; overdue findings | On track for 2 December 2027 |

Energy companies should add a measure for safety-related AI with completed safety-case integration, and may add AI's own energy use per thousand transactions to their sustainability reporting.

Measure 4 deserves emphasis. The 2026 survey found pre-deployment controls at more than 90% of participating firms but ongoing monitoring at only around half. A board that sees monitoring coverage every quarter will close that gap; a board that does not will discover it in an incident report.

<details>
<summary>Open twelve more measures for the AI Governance Council</summary>

| Measure | Type | Green | Red |
| --- | --- | --- | --- |
| Unregistered AI found by discovery each month | Risk | Falling | Rising |
| Submissions passing a gate first time | Performance | 80% or more | Below 60% |
| Drift or performance alerts open beyond the agreed time | Risk | Zero | More than five |
| Human override rate, by system | Risk | Inside the expected band | Near zero, or above the band |
| Hallucination rate on the golden test set, per release | Risk | Below the use-case threshold | Above it |
| Prompt-injection and jailbreak attempts blocked in red-team suites | Control | 99% or more | Below 95% |
| Data-loss events caught at the AI gateway | Risk | Falling | Rising |
| Tier 1 and 2 systems depending on a single model provider | Risk | Below the agreed limit | Above it |
| Run cost per AI transaction | Performance | At or below plan | More than 20% over plan |
| AI concerns raised by colleagues, closed on time | Performance | 90% or more | Below 75% |
| Safety-related AI reflected in safety cases (energy) | Control | 100% | Below 100% |
| Energy used per 1,000 AI transactions (energy) | Performance | Falling | Rising |

</details>

---

## From risk appetite to threshold

Every risk threshold should be traceable to a statement in the risk appetite. The cascade has four steps.

<svg viewBox="0 0 680 214" width="100%" role="img" aria-label="From risk appetite to threshold in four steps. The appetite statement: zero tolerance for Tier 1 AI systems operating without valid independent validation. The tolerance: no Tier 1 system may run more than 30 days past its revalidation date. The indicator: the count of Tier 1 systems more than 30 days overdue, green at zero and red at one or more. The escalation: a red reading goes to the CRO and the Council chair within two working days, and the system is restricted or suspended until revalidated." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Every threshold should trace to a line in the risk appetite</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">The four-step cascade, with one worked example</text>
<rect x="20" y="54" width="151" height="140" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.08"/>
<rect x="20" y="54" width="151" height="140" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="32" y="76.2" font-size="12" fill="currentColor" font-weight="600">1. Appetite</text>
<text x="32" y="91.2" font-size="12" fill="currentColor" font-weight="600">statement</text>
<text x="32" y="109.8" font-size="11.5" fill="currentColor" opacity="0.78">Zero tolerance for</text>
<text x="32" y="124.8" font-size="11.5" fill="currentColor" opacity="0.78">Tier 1 AI running</text>
<text x="32" y="139.8" font-size="11.5" fill="currentColor" opacity="0.78">without valid</text>
<text x="32" y="154.8" font-size="11.5" fill="currentColor" opacity="0.78">independent</text>
<text x="32" y="169.8" font-size="11.5" fill="currentColor" opacity="0.78">validation</text>
<line x1="172" y1="124" x2="182" y2="124" stroke="currentColor" stroke-width="1.4" stroke-opacity="0.6"/>
<polygon points="182,124 177.4,126 177.4,122" fill="currentColor" fill-opacity="0.6"/>
<rect x="183" y="54" width="151" height="140" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="183" y="54" width="151" height="140" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="76.2" font-size="12" fill="currentColor" font-weight="600">2. Tolerance</text>
<text x="195" y="94.8" font-size="11.5" fill="currentColor" opacity="0.78">No Tier 1 system</text>
<text x="195" y="109.8" font-size="11.5" fill="currentColor" opacity="0.78">more than 30 days</text>
<text x="195" y="124.8" font-size="11.5" fill="currentColor" opacity="0.78">past its revalidation</text>
<text x="195" y="139.8" font-size="11.5" fill="currentColor" opacity="0.78">date</text>
<line x1="335" y1="124" x2="345" y2="124" stroke="currentColor" stroke-width="1.4" stroke-opacity="0.6"/>
<polygon points="345,124 340.4,126 340.4,122" fill="currentColor" fill-opacity="0.6"/>
<rect x="346" y="54" width="151" height="140" rx="8" class="vf4" fill="#eda100" fill-opacity="0.08"/>
<rect x="346" y="54" width="151" height="140" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="358" y="76.2" font-size="12" fill="currentColor" font-weight="600">3. Indicator and</text>
<text x="358" y="91.2" font-size="12" fill="currentColor" font-weight="600">threshold</text>
<text x="358" y="109.8" font-size="11.5" fill="currentColor" opacity="0.78">Count of Tier 1</text>
<text x="358" y="124.8" font-size="11.5" fill="currentColor" opacity="0.78">systems over 30</text>
<text x="358" y="139.8" font-size="11.5" fill="currentColor" opacity="0.78">days overdue: green</text>
<text x="358" y="154.8" font-size="11.5" fill="currentColor" opacity="0.78">at 0, red at 1+</text>
<line x1="498" y1="124" x2="508" y2="124" stroke="currentColor" stroke-width="1.4" stroke-opacity="0.6"/>
<polygon points="508,124 503.4,126 503.4,122" fill="currentColor" fill-opacity="0.6"/>
<rect x="509" y="54" width="151" height="140" rx="8" class="vf8" fill="#e34948" fill-opacity="0.08"/>
<rect x="509" y="54" width="151" height="140" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="521" y="76.2" font-size="12" fill="currentColor" font-weight="600">4. Escalation</text>
<text x="521" y="94.8" font-size="11.5" fill="currentColor" opacity="0.78">Red goes to the CRO</text>
<text x="521" y="109.8" font-size="11.5" fill="currentColor" opacity="0.78">and Council chair in</text>
<text x="521" y="124.8" font-size="11.5" fill="currentColor" opacity="0.78">two working days;</text>
<text x="521" y="139.8" font-size="11.5" fill="currentColor" opacity="0.78">restrict or suspend</text>
</svg>

> **Tip.** The FCA's October 2026 paper singled out a firm that had translated its AI risk appetite into red, amber and green performance thresholds, each with a predefined response for when performance deteriorated. Write the response into the threshold before you need it; deciding what amber means in the middle of an incident is too late.

> **Try this prompt.** Turn an appetite statement into indicators the board can read.
>
> ```prompt
> Act as a chief risk officer's metrics lead.
> Our AI risk appetite statement is: [paste one statement].
> 1. Propose a measurable tolerance for it.
> 2. Define one leading and one lagging indicator, with an exact formula, data source, owner and frequency.
> 3. Set green, amber and red thresholds, and the predefined action at each.
> 4. Name one way the indicator could be gamed, and a counterweight measure that would expose it.
> ```

---

## Governance velocity: measure your own speed

Measure how long your own process takes, by tier and by gate, and separate time spent waiting in queues from time spent doing work. Lean practitioners routinely find that most of a process's elapsed time is waiting, and that is usually true of governance too.

<svg viewBox="0 0 680 250" width="100%" role="img" aria-label="Illustrative chart of governance velocity: median days from intake to go-live by tier, split into time spent working and time spent waiting in queues. Tier 1 takes 60 days, of which 12 are work and 48 waiting, against a 30-day service level. Tier 2 takes 30 days, 6 work and 24 waiting, against 15. Tier 3 takes 10 days, 1.5 work and 8.5 waiting, against 5. Most elapsed time is waiting, so fixing queues beats working faster." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Most of the time a use case spends in governance is spent waiting</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Illustrative. Median days from intake to go-live, split into working and waiting, with service levels</text>
<line x1="110" y1="58" x2="110" y2="196" stroke="currentColor" stroke-width="1" stroke-opacity="0.45"/>
<text x="110" y="212" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">0</text>
<line x1="234.2" y1="58" x2="234.2" y2="196" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="234.2" y="212" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">15</text>
<line x1="358.4" y1="58" x2="358.4" y2="196" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="358.4" y="212" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">30</text>
<line x1="482.7" y1="58" x2="482.7" y2="196" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="482.7" y="212" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">45</text>
<line x1="606.9" y1="58" x2="606.9" y2="196" stroke="currentColor" stroke-width="1" stroke-opacity="0.12"/>
<text x="606.9" y="212" font-size="10.5" fill="currentColor" text-anchor="middle" opacity="0.65" style="font-variant-numeric:tabular-nums">60 days</text>
<text x="96" y="83" font-size="12" fill="currentColor" text-anchor="end" font-weight="600">Tier 1</text>
<path d="M110,66 L209.4,66 Q209.4,66 209.4,66 L209.4,90 Q209.4,90 209.4,90 L110,90 Z" class="vf1" fill="#2a78d6"/>
<path d="M209.4,66 L603.9,66 Q606.9,66 606.9,69 L606.9,87 Q606.9,90 603.9,90 L209.4,90 Z" class="vf4" fill="#eda100"/>
<line x1="358.4" y1="61" x2="358.4" y2="95" stroke="currentColor" stroke-width="2" stroke-opacity="0.85" stroke-linecap="round"/>
<text x="362.4" y="59" font-size="10" fill="currentColor" opacity="0.75">SLA 30</text>
<text x="612.9" y="83" font-size="11" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">60 days</text>
<text x="96" y="127" font-size="12" fill="currentColor" text-anchor="end" font-weight="600">Tier 2</text>
<path d="M110,110 L159.7,110 Q159.7,110 159.7,110 L159.7,134 Q159.7,134 159.7,134 L110,134 Z" class="vf1" fill="#2a78d6"/>
<path d="M159.7,110 L355.4,110 Q358.4,110 358.4,113 L358.4,131 Q358.4,134 355.4,134 L159.7,134 Z" class="vf4" fill="#eda100"/>
<line x1="234.2" y1="105" x2="234.2" y2="139" stroke="currentColor" stroke-width="2" stroke-opacity="0.85" stroke-linecap="round"/>
<text x="238.2" y="103" font-size="10" fill="currentColor" opacity="0.75">SLA 15</text>
<text x="364.4" y="127" font-size="11" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">30 days</text>
<text x="96" y="171" font-size="12" fill="currentColor" text-anchor="end" font-weight="600">Tier 3</text>
<path d="M110,154 L122.4,154 Q122.4,154 122.4,154 L122.4,178 Q122.4,178 122.4,178 L110,178 Z" class="vf1" fill="#2a78d6"/>
<path d="M122.4,154 L189.8,154 Q192.8,154 192.8,157 L192.8,175 Q192.8,178 189.8,178 L122.4,178 Z" class="vf4" fill="#eda100"/>
<line x1="151.4" y1="149" x2="151.4" y2="183" stroke="currentColor" stroke-width="2" stroke-opacity="0.85" stroke-linecap="round"/>
<text x="155.4" y="147" font-size="10" fill="currentColor" opacity="0.75">SLA 5</text>
<text x="198.8" y="171" font-size="11" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">10 days</text>
<rect x="110" y="231.2" width="11" height="11" rx="2" class="vf1" fill="#2a78d6"/>
<text x="126" y="240" font-size="11" fill="currentColor" opacity="0.85">working</text>
<rect x="188.2" y="231.2" width="11" height="11" rx="2" class="vf4" fill="#eda100"/>
<text x="204.2" y="240" font-size="11" fill="currentColor" opacity="0.85">waiting in a queue</text>
</svg>

Publish your service levels, report your performance against them, and track how often submissions pass a gate first time.

**Pause and predict.** Of the twelve board measures, which one matters most in the political argument about whether governance is bureaucracy?

<details>
<summary>Show the answer</summary>

**Governance velocity.** If the time to approve falls while incidents stay flat or fall, you have shown with data that governance accelerates the business, and the argument that it is bureaucracy loses its force.

</details>

---

## Measurement traps

- **Goodhart's law.** Inventory coverage can be flattered by narrowing the definition of AI, and training completion can become box-ticking. Pair each measure with a counterweight: coverage with the rate at which discovery finds unregistered systems, completion with assessed proficiency.
- **Vanity metrics.** The number of models or use cases says nothing about value or risk. Report value realised and risk against appetite instead.
- **Inconsistent definitions.** "Material", "incident" and "AI system" must be defined once, in the charter or policy, and used everywhere, or the board will compare numbers that do not mean the same thing.

> **Did you know?** Goodhart's law is named after Charles Goodhart, an economist advising the Bank of England, who observed in 1975 that a monetary statistic tends to stop behaving once policy starts targeting it. The popular phrasing, "when a measure becomes a target, it ceases to be a good measure", came later, from the anthropologist Marilyn Strathern.

---

## The board page

<svg viewBox="0 0 680 470" width="100%" role="img" aria-label="Illustrative one-page board dashboard for the fictional Northbridge Bank at month 9 of its programme. A written verdict at the top says AI is creating value inside appetite with two exceptions: third-party AI standards are red at 78 percent and monitoring coverage is amber at 82 percent. Four headline measures follow, then the board dozen with a status for each: Inventory coverage 97%, amber; Validated before go-live 100%, green; Overdue reviews 2, amber; Monitoring coverage 82%, amber; AI incidents 0 sev 1, green; Customer outcomes in range, green; Third-party AI standards 78%, red; Agent limits 100%, green; Value realised 93%, green; Governance velocity 88%, amber; AI literacy 96%, green; Regulatory readiness on plan, green. Two decisions are requested, and EU high-risk readiness is on plan for 2 December 2027." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">The board page: a verdict, four headlines, twelve measures, two decisions</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Illustrative dashboard for fictional Northbridge Bank, Board Risk Committee, month 9</text>
<rect x="20" y="50" width="640" height="50" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.08"/>
<rect x="20" y="50" width="640" height="50" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="34" y="70" font-size="11" fill="currentColor" font-weight="700" opacity="0.8">Verdict</text>
<text x="34" y="89" font-size="11.5" fill="currentColor">AI is creating value inside appetite, with two exceptions: third-party AI standards and monitoring coverage.</text>
<rect x="20" y="110" width="151" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="32" y="128" font-size="11" fill="currentColor" opacity="0.8">Value realised</text>
<text x="32" y="157" font-size="19" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">93% of plan</text>
<circle cx="156" cy="122" r="6" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<rect x="183" y="110" width="151" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="128" font-size="11" fill="currentColor" opacity="0.8">Governance velocity</text>
<text x="195" y="157" font-size="19" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">88% in SLA</text>
<circle cx="319" cy="122" r="6" class="vf4 vring" fill="#eda100" stroke="#ffffff" stroke-width="2"><title>Amber</title></circle>
<rect x="346" y="110" width="151" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="358" y="128" font-size="11" fill="currentColor" opacity="0.8">Monitoring coverage</text>
<text x="358" y="157" font-size="19" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">82%</text>
<circle cx="482" cy="122" r="6" class="vf4 vring" fill="#eda100" stroke="#ffffff" stroke-width="2"><title>Amber</title></circle>
<rect x="509" y="110" width="151" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="521" y="128" font-size="11" fill="currentColor" opacity="0.8">Severity 1 incidents</text>
<text x="521" y="157" font-size="19" fill="currentColor" font-weight="700" style="font-variant-numeric:tabular-nums">0</text>
<circle cx="645" cy="122" r="6" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="20" y="196" font-size="12" fill="currentColor" font-weight="600">The board dozen</text>
<rect x="20" y="206" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="34" cy="220" r="5" class="vf4 vring" fill="#eda100" stroke="#ffffff" stroke-width="2"><title>Amber</title></circle>
<text x="46" y="224" font-size="11" fill="currentColor">Inventory coverage</text>
<text x="220" y="224" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">97%</text>
<rect x="236" y="206" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="250" cy="220" r="5" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="262" y="224" font-size="11" fill="currentColor">Validated before go-live</text>
<text x="436" y="224" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">100%</text>
<rect x="452" y="206" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="466" cy="220" r="5" class="vf4 vring" fill="#eda100" stroke="#ffffff" stroke-width="2"><title>Amber</title></circle>
<text x="478" y="224" font-size="11" fill="currentColor">Overdue reviews</text>
<text x="652" y="224" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">2</text>
<rect x="20" y="240" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="34" cy="254" r="5" class="vf4 vring" fill="#eda100" stroke="#ffffff" stroke-width="2"><title>Amber</title></circle>
<text x="46" y="258" font-size="11" fill="currentColor">Monitoring coverage</text>
<text x="220" y="258" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">82%</text>
<rect x="236" y="240" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="250" cy="254" r="5" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="262" y="258" font-size="11" fill="currentColor">AI incidents</text>
<text x="436" y="258" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">0 sev 1</text>
<rect x="452" y="240" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="466" cy="254" r="5" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="478" y="258" font-size="11" fill="currentColor">Customer outcomes</text>
<text x="652" y="258" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">in range</text>
<rect x="20" y="274" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="34" cy="288" r="5" class="vf8 vring" fill="#e34948" stroke="#ffffff" stroke-width="2"><title>Red</title></circle>
<text x="46" y="292" font-size="11" fill="currentColor">Third-party AI standards</text>
<text x="220" y="292" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">78%</text>
<rect x="236" y="274" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="250" cy="288" r="5" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="262" y="292" font-size="11" fill="currentColor">Agent limits</text>
<text x="436" y="292" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">100%</text>
<rect x="452" y="274" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="466" cy="288" r="5" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="478" y="292" font-size="11" fill="currentColor">Value realised</text>
<text x="652" y="292" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">93%</text>
<rect x="20" y="308" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="34" cy="322" r="5" class="vf4 vring" fill="#eda100" stroke="#ffffff" stroke-width="2"><title>Amber</title></circle>
<text x="46" y="326" font-size="11" fill="currentColor">Governance velocity</text>
<text x="220" y="326" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">88%</text>
<rect x="236" y="308" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="250" cy="322" r="5" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="262" y="326" font-size="11" fill="currentColor">AI literacy</text>
<text x="436" y="326" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">96%</text>
<rect x="452" y="308" width="208" height="28" rx="6" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<circle cx="466" cy="322" r="5" class="vf6 vring" fill="#008300" stroke="#ffffff" stroke-width="2"><title>Green</title></circle>
<text x="478" y="326" font-size="11" fill="currentColor">Regulatory readiness</text>
<text x="652" y="326" font-size="11" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">on plan</text>
<rect x="20" y="348" width="418" height="108" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.06"/>
<rect x="20" y="348" width="418" height="108" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="34" y="368" font-size="12" fill="currentColor" font-weight="600">Decisions required</text>
<text x="34" y="388" font-size="11" fill="currentColor" opacity="0.88">1. Approve a pilot of the goodwill refund agent at A3 with a £250</text>
<text x="34" y="402" font-size="11" fill="currentColor" opacity="0.88">limit enforced in the payment system.</text>
<text x="34" y="422" font-size="11" fill="currentColor" opacity="0.88">2. Fund agent registry and identity controls in Phase 2.</text>
<rect x="448" y="348" width="212" height="108" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.06"/>
<rect x="448" y="348" width="212" height="108" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="462" y="368" font-size="12" fill="currentColor" font-weight="600">Regulatory horizon</text>
<text x="462" y="388" font-size="11" fill="currentColor" opacity="0.88">EU high-risk readiness: on plan</text>
<text x="462" y="402" font-size="11" fill="currentColor" opacity="0.88">for 2 Dec 2027</text>
<text x="462" y="422" font-size="11" fill="currentColor" opacity="0.88">FCA guidance expected; Ofgem</text>
<text x="462" y="436" font-size="11" fill="currentColor" opacity="0.88">consultation open</text>
<rect x="20" y="457.6" width="11" height="11" rx="2" class="vf6" fill="#008300"/>
<text x="36" y="466" font-size="10.5" fill="currentColor" opacity="0.85">Green</text>
<rect x="79.7" y="457.6" width="11" height="11" rx="2" class="vf4" fill="#eda100"/>
<text x="95.7" y="466" font-size="10.5" fill="currentColor" opacity="0.85">Amber</text>
<rect x="142.7" y="457.6" width="11" height="11" rx="2" class="vf8" fill="#e34948"/>
<text x="158.7" y="466" font-size="10.5" fill="currentColor" opacity="0.85">Red</text>
</svg>

The layout follows a simple logic: a written verdict at the top, four headline measures beneath it, then the board dozen against their thresholds, the decisions required, and the regulatory horizon.

> **Professor's note.** Measurement is a design choice about what the organisation pays attention to. Choose the dozen board measures carefully, because within a year the whole firm will be organised around improving them.

> **Coach's corner.** Present the dashboard as a conversation, not a report. Open with three things the board needs to know and one decision you need from them, then turn to the page. Never let the board spend its scarce time on measures that are green and stable.

> **Adviser's lens.** Offer to build a first board dashboard from existing data within eight weeks, even if half the measures show "data not yet available". The gaps are themselves the roadmap, and a client who has seen its own blind spots on one page rarely declines to fix them.

---

## Check yourself

**1. Distinguish KPIs, KRIs and KCIs, giving an AI example of each.**

<details>
<summary>Show the answer</summary>

**KPI:** governance velocity or value realised. **KRI:** overdue reviews or incidents. **KCI:** inventory or monitoring coverage.

</details>

**2. Which board measure addresses the post-deployment monitoring gap, and how would you define it precisely?**

<details>
<summary>Show the answer</summary>

**Monitoring coverage:** the share of Tier 1 and 2 live systems with monitoring of performance, drift and outcomes against agreed thresholds, each with an owner and a pre-agreed action.

</details>

**3. Show how one risk appetite statement cascades into a KRI threshold and an escalation route.**

<details>
<summary>Show the answer</summary>

**Appetite statement, then tolerance, then indicator with thresholds, then escalation**, as in the worked example: zero tolerance for unvalidated Tier 1 AI; no system over 30 days overdue; a count with red at one; escalation to the CRO within two working days.

</details>

**4. What is governance velocity, and why does it matter politically?**

<details>
<summary>Show the answer</summary>

**The time from intake to go-live by tier, and the share of gates meeting their service level.** It proves with data that governance accelerates the business.

</details>

**5. Give one example of Goodhart's law in AI governance and a counterweight measure that guards against it.**

<details>
<summary>Show the answer</summary>

**Inventory coverage flattered by narrowing the definition of AI**, countered by tracking how many unregistered systems discovery finds each month.

</details>

---

## What to carry into Lesson 9

- **Three altitudes**: a dozen measures for the board, about forty for the council, live alerts for the teams.
- **Mix KPIs, KRIs and KCIs, leading and lagging**, and balance value, trust, control and capability.
- **Every threshold traces to the appetite**, with its escalation written in advance.
- **Measure your own speed**: governance velocity wins the argument about bureaucracy.
- **Guard against Goodhart** with a counterweight for every measure.

Lesson 9 puts a price on all of this: the value of an AI use case, the value of the governance that protects it, and the cost of delay.

---

## Go deeper

**Read**

- **Robert Kaplan and David Norton, *The Balanced Scorecard* (1996).** The book behind the 1992 article, still the clearest case for balanced measurement.
- **Jerry Muller, *The Tyranny of Metrics* (2018).** A short, sharp guide to how measurement goes wrong.

**Links**

- [CMS: the FCA's AI good practice and areas for improvement](https://cms.law/en/gbr/legal-updates/fca-review-of-ai-in-financial-services-good-practice-and-areas-for-improvement)
- [FCA: AI in financial services, good practice and areas for improvement](https://www.fca.org.uk/publications/good-poor-practice/ai-financial-services)
- [Bank of England and FCA: Artificial intelligence in UK financial services, 2026](https://www.bankofengland.co.uk/report/2026/artificial-intelligence-in-uk-financial-services-2026)
