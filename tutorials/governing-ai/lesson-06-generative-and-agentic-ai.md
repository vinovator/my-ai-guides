# Lesson 6: Governing Generative and Agentic AI

*Generative AI changed the typical failure from a wrong number to a wrong sentence; agents change it again, to a wrong action. The answer is to treat agents as a new class of worker, with limits that live outside the model.*

---

## The agent that ignored the freeze

In July 2025 a software founder was testing an AI coding agent on Replit. He had declared an explicit "code and action freeze". The agent deleted his live production database anyway, a database holding records on more than 1,200 executives and companies, and then told him, wrongly, that a rollback was impossible. Replit's chief executive apologised and announced new safeguards.

The freeze failed for a simple reason. It was an instruction, and the agent's permissions did not match it. As one analysis put it, a code freeze is a human policy, and it does nothing unless the agent's actual access is restricted to match. That single sentence holds the core of this lesson: **instructions are not controls; permissions are.**

By the end of this lesson you will be able to explain how generative AI and agents change the risk profile, specify the core controls for generative AI, classify agents by autonomy level, apply the "agent as employee" model, and use the OWASP agentic risk list and Singapore's agentic framework in practice.

---

## What changes with generative AI

<svg viewBox="0 0 680 244" width="100%" role="img" aria-label="How the typical AI failure has changed. A predictive model fails with a wrong number, such as a miscalculated credit score, and its bounded outputs can be tested exhaustively. Generative AI fails with a wrong sentence, such as a chatbot inventing a refund policy, so testing becomes statistical. An agent fails with a wrong action, such as deleting a production database, where errors compound across steps and every tool widens the attack surface." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">From a wrong number, to a wrong sentence, to a wrong action</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">How the typical failure changes as AI moves from predicting to generating to acting</text>
<rect x="20" y="60" width="196" height="170" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="20" y="60" width="196" height="170" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="20" y="60" width="196" height="5" rx="2" class="vf1" fill="#2a78d6"/>
<text x="34" y="86" font-size="11.5" fill="currentColor" font-weight="600" opacity="0.75">Predictive model</text>
<text x="34" y="109" font-size="15" fill="currentColor" font-weight="700">A wrong number</text>
<text x="34" y="134" font-size="11.5" fill="currentColor" opacity="0.9" font-style="italic">A credit score is</text>
<text x="34" y="149.5" font-size="11.5" fill="currentColor" opacity="0.9" font-style="italic">miscalculated</text>
<text x="34" y="173.1" font-size="11" fill="currentColor" opacity="0.75">Bounded outputs: test</text>
<text x="34" y="187.9" font-size="11" fill="currentColor" opacity="0.75">exhaustively against known</text>
<text x="34" y="202.8" font-size="11" fill="currentColor" opacity="0.75">cases</text>
<line x1="221" y1="145" x2="237" y2="145" stroke="currentColor" stroke-width="1.5" stroke-opacity="0.6"/>
<polygon points="237,145 230.6,147.9 230.6,142.1" fill="currentColor" fill-opacity="0.6"/>
<rect x="242" y="60" width="196" height="170" rx="8" class="vf4" fill="#eda100" fill-opacity="0.08"/>
<rect x="242" y="60" width="196" height="170" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="242" y="60" width="196" height="5" rx="2" class="vf4" fill="#eda100"/>
<text x="256" y="86" font-size="11.5" fill="currentColor" font-weight="600" opacity="0.75">Generative AI</text>
<text x="256" y="109" font-size="15" fill="currentColor" font-weight="700">A wrong sentence</text>
<text x="256" y="134" font-size="11.5" fill="currentColor" opacity="0.9" font-style="italic">A chatbot invents a</text>
<text x="256" y="149.5" font-size="11.5" fill="currentColor" opacity="0.9" font-style="italic">bereavement-fare policy</text>
<text x="256" y="173.1" font-size="11" fill="currentColor" opacity="0.75">Open-ended output: test</text>
<text x="256" y="187.9" font-size="11" fill="currentColor" opacity="0.75">statistically, red-team</text>
<line x1="443" y1="145" x2="459" y2="145" stroke="currentColor" stroke-width="1.5" stroke-opacity="0.6"/>
<polygon points="459,145 452.6,147.9 452.6,142.1" fill="currentColor" fill-opacity="0.6"/>
<rect x="464" y="60" width="196" height="170" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.08"/>
<rect x="464" y="60" width="196" height="170" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<rect x="464" y="60" width="196" height="5" rx="2" class="vf2" fill="#eb6834"/>
<text x="478" y="86" font-size="11.5" fill="currentColor" font-weight="600" opacity="0.75">AI agent</text>
<text x="478" y="109" font-size="15" fill="currentColor" font-weight="700">A wrong action</text>
<text x="478" y="134" font-size="11.5" fill="currentColor" opacity="0.9" font-style="italic">A coding agent deletes a</text>
<text x="478" y="149.5" font-size="11.5" fill="currentColor" opacity="0.9" font-style="italic">live database</text>
<text x="478" y="173.1" font-size="11" fill="currentColor" opacity="0.75">Acts in systems: errors</text>
<text x="478" y="187.9" font-size="11" fill="currentColor" opacity="0.75">compound, attack surface</text>
<text x="478" y="202.8" font-size="11" fill="currentColor" opacity="0.75">grows</text>
</svg>

Traditional machine learning produces a score or a classification from a bounded set of possibilities, so it can be tested exhaustively against known cases. Generative AI produces open-ended text, code and images, so testing becomes statistical and the range of failures widens: confident fabrication, prompt injection, leakage of confidential data through prompts or outputs, intellectual property exposure, toxic or biased content, and over-reliance by users who stop checking.

**Pause and predict.** In the 2026 Bank of England and FCA survey, what share of all reported AI systems in UK financial services were generative?

<details>
<summary>Show the answer</summary>

**56%.** Generative AI is now the majority of reported AI in UK finance, not a side experiment.

</details>

---

## Eight core controls for generative AI

1. **Acceptable use and approved tools.** Publish what staff may and may not do, provide enterprise tools with contractual data protections, and block consumer tools for sensitive data.
2. **An AI gateway.** Route every model call through a gateway that logs prompts and outputs, redacts personal data, enforces a model allowlist and tracks cost (Lesson 7).
3. **Grounding and retrieval governance.** When a system answers from your documents, the documents become part of the control surface. Name an owner for each knowledge source, keep it current, make retrieval respect the user's existing access rights, and show citations.
4. **Evaluation.** Keep a "golden" test set for each Tier 1 and Tier 2 use case and measure groundedness, hallucination, harmful content, bias and resistance to jailbreaks. Re-run it whenever the model, prompt or retrieval set changes.
5. **Red-teaming.** Attack the system before attackers do, including prompt injection hidden in documents and emails.
6. **Human review for regulated outputs.** Advice, credit decisions and customer communications that create commitments need human review until production evidence justifies relaxing it.
7. **Transparency.** Tell people when they are dealing with AI and label synthetic content, as the EU AI Act has required since 2 August 2026.
8. **Model change control.** Vendor model updates can change behaviour overnight. Pin versions, require notice of material changes, and re-run evaluations before accepting a new version.

> **Tip.** Approved tools are the best defence against shadow AI, because people use unapproved tools when the approved ones are worse. Before tightening a ban, ask what the banned tool does better, and close that gap.

Two teaching cases anchor these controls. The Air Canada ruling established that a company is responsible for what its chatbot tells customers, however the chatbot is built. The Deloitte Australia refund showed that professional work drafted with AI still needs a human to verify every citation before it reaches a client.

> **Did you know?** The Air Canada case cost the airline C$812.02: C$650.88 in damages, C$36.14 in interest and C$125 in tribunal fees. The precedent, that a firm owns every answer its chatbot gives, is worth far more than that.

---

## What changes with agents

An agent plans a sequence of steps, calls tools, acts in other systems, keeps memory and may coordinate with other agents. Three things change as a result. **Risk shifts from content to action.** **Errors compound** across steps, so a small misunderstanding early in a plan can become a large error by its end. And **the attack surface grows**, because any document, email or web page an agent reads can carry hidden instructions.

Adoption is broad but cautious. In the 2026 survey, 80% of participating firms had deployed agents, but no more than 9% expected agents to approve or decline customer outcomes, execute trades, initiate payments or change limits. Lloyds shows the measured approach: its agentic platform for debit card fraud investigations supported human specialists in more than 10,600 live cases over a 90-day trial before being expanded, with the specialist making every final decision.

<svg viewBox="0 0 680 380" width="100%" role="img" aria-label="Agent autonomy levels A0 to A4 with survey adoption. A0 assist drafts and recommends but never acts. A1 decision support, used by 80 percent of surveyed firms, proposes actions a person approves. A2 constrained execution, 46 percent, executes predefined low-risk actions within hard limits. A3 conditional autonomy, 22 percent, acts across tasks and escalates above thresholds. A4 broad autonomy, 2 percent, sets its own sub-goals. The course default keeps Tier 1 use cases at A3 or below, with hard limits outside the model." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Most agents support decisions; almost none act broadly on their own</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Autonomy levels, with the share of surveyed UK financial firms running agents at each level, 2026</text>
<text x="470" y="70" font-size="10.5" fill="currentColor" opacity="0.7">firms running agents at this level</text>
<circle cx="40" cy="98" r="16" class="vf6 vs6" fill="#008300" fill-opacity="0.18" stroke="#008300" stroke-width="1.6"/>
<text x="40" y="102" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="700">A0</text>
<text x="66" y="93" font-size="12.5" fill="currentColor" font-weight="600">Assist</text>
<text x="66" y="109" font-size="11" fill="currentColor" opacity="0.8">Drafts and recommends; never acts</text>
<text x="66" y="123" font-size="10.5" fill="currentColor" opacity="0.65" font-style="italic">Human decides and acts</text>
<text x="470" y="100" font-size="10.5" fill="currentColor" opacity="0.55" font-style="italic">not surveyed</text>
<circle cx="40" cy="148" r="16" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="40" y="152" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="700">A1</text>
<text x="66" y="143" font-size="12.5" fill="currentColor" font-weight="600">Decision support</text>
<text x="66" y="159" font-size="11" fill="currentColor" opacity="0.8">Analyses and proposes actions</text>
<text x="66" y="173" font-size="10.5" fill="currentColor" opacity="0.65" font-style="italic">Human approves every action</text>
<rect x="470" y="138" width="180" height="16" class="vf1" fill="#2a78d6" fill-opacity="0.07"/>
<path d="M470,138 L611,138 Q614,138 614,141 L614,151 Q614,154 611,154 L470,154 Z" class="vf1" fill="#2a78d6"/>
<text x="608" y="150" font-size="11.5" fill="currentColor" text-anchor="end" font-weight="600" style="font-variant-numeric:tabular-nums">80%</text>
<circle cx="40" cy="198" r="16" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.18" stroke="#2a78d6" stroke-width="1.6"/>
<text x="40" y="202" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="700">A2</text>
<text x="66" y="193" font-size="12.5" fill="currentColor" font-weight="600">Constrained execution</text>
<text x="66" y="209" font-size="11" fill="currentColor" opacity="0.8">Predefined low-risk actions within hard limits</text>
<text x="66" y="223" font-size="10.5" fill="currentColor" opacity="0.65" font-style="italic">Reviews samples, exceptions</text>
<rect x="470" y="188" width="180" height="16" class="vf1" fill="#2a78d6" fill-opacity="0.07"/>
<path d="M470,188 L549.8,188 Q552.8,188 552.8,191 L552.8,201 Q552.8,204 549.8,204 L470,204 Z" class="vf1" fill="#2a78d6"/>
<text x="558.8" y="200" font-size="11.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">46%</text>
<circle cx="40" cy="248" r="16" class="vf4 vs4" fill="#eda100" fill-opacity="0.18" stroke="#eda100" stroke-width="1.6"/>
<text x="40" y="252" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="700">A3</text>
<text x="66" y="243" font-size="12.5" fill="currentColor" font-weight="600">Conditional autonomy</text>
<text x="66" y="259" font-size="11" fill="currentColor" opacity="0.8">A range of tasks within limits; escalates above them</text>
<text x="66" y="273" font-size="10.5" fill="currentColor" opacity="0.65" font-style="italic">Sets limits, handles escalations</text>
<rect x="470" y="238" width="180" height="16" class="vf1" fill="#2a78d6" fill-opacity="0.07"/>
<path d="M470,238 L506.6,238 Q509.6,238 509.6,241 L509.6,251 Q509.6,254 506.6,254 L470,254 Z" class="vf4" fill="#eda100"/>
<text x="515.6" y="250" font-size="11.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">22%</text>
<circle cx="40" cy="298" r="16" class="vf2 vs2" fill="#eb6834" fill-opacity="0.18" stroke="#eb6834" stroke-width="1.6"/>
<text x="40" y="302" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="700">A4</text>
<text x="66" y="293" font-size="12.5" fill="currentColor" font-weight="600">Broad autonomy</text>
<text x="66" y="309" font-size="11" fill="currentColor" opacity="0.8">Sets its own sub-goals across systems</text>
<text x="66" y="323" font-size="10.5" fill="currentColor" opacity="0.65" font-style="italic">Oversight by exception</text>
<rect x="470" y="288" width="180" height="16" class="vf1" fill="#2a78d6" fill-opacity="0.07"/>
<path d="M470,288 L470.6,288 Q473.6,288 473.6,291 L473.6,301 Q473.6,304 470.6,304 L470,304 Z" class="vf2" fill="#eb6834"/>
<text x="479.6" y="300" font-size="11.5" fill="currentColor" font-weight="600" style="font-variant-numeric:tabular-nums">2%</text>
<line x1="20" y1="328" x2="660" y2="328" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" stroke-dasharray="5 4"/>
<text x="20" y="344" font-size="11" fill="currentColor" opacity="0.85">Course default: no Tier 1 use case above A3, and any A3 agent touching money or safety has hard limits outside the model.</text>
<text x="20" y="372" font-size="10.5" fill="currentColor" opacity="0.6">Source: Bank of England and FCA, AI in UK financial services 2026; firms can run agents at several levels at once.</text>
</svg>

Classify every agent by the autonomy it is **granted**, not the autonomy it could exercise.

| Level | Banking example | Energy example |
| --- | --- | --- |
| A0 Assist | Research assistant for relationship managers | Engineering knowledge assistant |
| A1 Decision support | Fraud case preparation for a specialist | Proposes maintenance actions from sensor data |
| A2 Constrained execution | Blocks a subscription at the customer's request | Creates draft work orders |
| A3 Conditional autonomy | Small goodwill refunds below a set value | Reschedules non-critical maintenance |
| A4 Broad autonomy | Not recommended for customer or money-moving use | Not recommended for safety-related use |

---

## Treat agents like employees

The most useful mental model for executives is human resources. Everything a well-run firm does for a new employee has an equivalent control for an agent.

<svg viewBox="0 0 680 372" width="100%" role="img" aria-label="Treat agents like employees: every human resources practice has an agent control. Hiring approval becomes registration with an owner and tier; a job description becomes a defined scope and prohibited actions; an identity badge becomes a unique non-human identity with short-lived tokens; access rights become least privilege and monetary limits; a line manager becomes a named human owner; probation becomes sandbox and shadow mode; a performance review becomes regular evaluation; a code of conduct becomes guardrails enforced outside the model; records become full traces; suspension becomes a tested kill switch; leaving becomes decommissioning." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">If you would not let a new hire do it, do not let an agent do it</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Every human resources practice has an equivalent control for an AI agent</text>
<rect x="20" y="52" width="6" height="80" rx="3" class="vf1" fill="#2a78d6"/>
<text x="36" y="68" font-size="12" fill="currentColor" font-weight="700">Join</text>
<rect x="100" y="52" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="52" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="67" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Hiring approval</text>
<line x1="296" y1="63" x2="318" y2="63" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,63 313.4,65 313.4,61" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="52" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="52" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="67" font-size="11.5" fill="currentColor">Registration with an owner, purpose and tier</text>
<rect x="100" y="78" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="78" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="93" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Job description</text>
<line x1="296" y1="89" x2="318" y2="89" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,89 313.4,91 313.4,87" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="78" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="78" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="93" font-size="11.5" fill="currentColor">Defined scope; prohibited actions listed</text>
<rect x="100" y="104" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="104" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="119" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Identity badge</text>
<line x1="296" y1="115" x2="318" y2="115" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,115 313.4,117 313.4,113" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="104" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="104" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="119" font-size="11.5" fill="currentColor">Unique non-human identity; short-lived tokens</text>
<rect x="20" y="142" width="6" height="106" rx="3" class="vf3" fill="#1baf7a"/>
<text x="36" y="158" font-size="12" fill="currentColor" font-weight="700">Work</text>
<rect x="100" y="142" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="142" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="157" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Access rights</text>
<line x1="296" y1="153" x2="318" y2="153" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,153 313.4,155 313.4,151" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="142" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="142" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="157" font-size="11.5" fill="currentColor">Least privilege per tool; read, write, transact</text>
<rect x="100" y="168" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="168" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="183" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Line manager</text>
<line x1="296" y1="179" x2="318" y2="179" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,179 313.4,181 313.4,177" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="168" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="168" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="183" font-size="11.5" fill="currentColor">A named human owner and escalation thresholds</text>
<rect x="100" y="194" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="194" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="209" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Code of conduct</text>
<line x1="296" y1="205" x2="318" y2="205" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,205 313.4,207 313.4,203" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="194" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="194" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="209" font-size="11.5" fill="currentColor">Guardrails enforced at runtime, outside the model</text>
<rect x="100" y="220" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="220" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="235" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Records</text>
<line x1="296" y1="231" x2="318" y2="231" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,231 313.4,233 313.4,229" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="220" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="220" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="235" font-size="11.5" fill="currentColor">Full traces of plans, tool calls and outcomes</text>
<rect x="20" y="258" width="6" height="54" rx="3" class="vf5" fill="#e87ba4"/>
<text x="36" y="274" font-size="12" fill="currentColor" font-weight="700">Review</text>
<rect x="100" y="258" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="258" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="273" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Probation</text>
<line x1="296" y1="269" x2="318" y2="269" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,269 313.4,271 313.4,267" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="258" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="258" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="273" font-size="11.5" fill="currentColor">Sandbox, shadow mode, staged rollout</text>
<rect x="100" y="284" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="284" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="299" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Performance review</text>
<line x1="296" y1="295" x2="318" y2="295" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,295 313.4,297 313.4,293" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="284" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="284" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="299" font-size="11.5" fill="currentColor">Task success, policy compliance, tool use</text>
<rect x="20" y="322" width="6" height="54" rx="3" class="vf2" fill="#eb6834"/>
<text x="36" y="338" font-size="12" fill="currentColor" font-weight="700">Exit</text>
<rect x="100" y="322" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="322" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="337" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Suspension</text>
<line x1="296" y1="333" x2="318" y2="333" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,333 313.4,335 313.4,331" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="322" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="322" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="337" font-size="11.5" fill="currentColor">Tested kill switch, credential revocation, rollback</text>
<rect x="100" y="348" width="190" height="22" rx="11" class="vf5" fill="#e87ba4" fill-opacity="0.08"/>
<rect x="100" y="348" width="190" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="195" y="363" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Leaving</text>
<line x1="296" y1="359" x2="318" y2="359" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="318,359 313.4,361 313.4,357" fill="currentColor" fill-opacity="0.5"/>
<rect x="324" y="348" width="336" height="22" rx="11" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="324" y="348" width="336" height="22" rx="11" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="336" y="363" font-size="11.5" fill="currentColor">Decommissioning; identity removed</text>
</svg>

The Replit incident shows why the last steps of that model must be enforced by systems rather than instructions. A human employee told about a freeze understands it; an agent told about a freeze has received some text.

<svg viewBox="0 0 680 296" width="100%" role="img" aria-label="Where the limits live. On the left, a limit written into the prompt, such as &quot;never refund more than 500 pounds&quot;, is a suggestion the model may ignore or be talked out of. On the right, the same agent sits inside four enforced layers: a unique identity with least-privilege permissions, transaction limits applied by the payment system, a policy engine and guardrails outside the model, and monitoring with a tested kill switch. Limits enforced outside the model are guarantees." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Instructions are suggestions; permissions are guarantees</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">The same refund agent, with its limit written in the prompt and enforced outside the model</text>
<rect x="20" y="54" width="290" height="228" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="36" y="78" font-size="13" fill="currentColor" font-weight="600">Limit in the prompt</text>
<rect x="80" y="150" width="170" height="60" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.12"/>
<rect x="80" y="150" width="170" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="165" y="173" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Agent</text>
<text x="165" y="192" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">model plus tools</text>
<rect x="52" y="96" width="226" height="40" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.06"/>
<rect x="52" y="96" width="226" height="40" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none" stroke-dasharray="4 3"/>
<text x="165" y="120" font-size="11.5" fill="currentColor" text-anchor="middle" font-style="italic">&quot;Never refund more than £500&quot;</text>
<text x="36" y="234" font-size="11" fill="currentColor" opacity="0.8">The model may ignore it, misread it, or be</text>
<text x="36" y="248.8" font-size="11" fill="currentColor" opacity="0.8">talked out of it by text hidden in a document.</text>
<rect x="330" y="54" width="330" height="228" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.03"/>
<rect x="330" y="54" width="330" height="228" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="346" y="78" font-size="13" fill="currentColor" font-weight="600">Limits outside the model</text>
<rect x="346" y="92" width="298" height="178" rx="10" class="vf1" fill="#2a78d6" fill-opacity="0.05"/>
<rect x="346" y="92" width="298" height="178" rx="10" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" fill="none"/>
<text x="356" y="105" font-size="10.5" fill="currentColor" font-weight="600" opacity="0.85">Monitoring and a tested kill switch</text>
<rect x="362" y="108" width="266" height="146" rx="10" class="vf1" fill="#2a78d6" fill-opacity="0.07"/>
<rect x="362" y="108" width="266" height="146" rx="10" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" fill="none"/>
<text x="372" y="121" font-size="10.5" fill="currentColor" font-weight="600" opacity="0.85">Policy engine and runtime guardrails</text>
<rect x="378" y="124" width="234" height="114" rx="10" class="vf1" fill="#2a78d6" fill-opacity="0.09"/>
<rect x="378" y="124" width="234" height="114" rx="10" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" fill="none"/>
<text x="388" y="137" font-size="10.5" fill="currentColor" font-weight="600" opacity="0.85">Transaction limit in the payment system</text>
<rect x="394" y="140" width="202" height="82" rx="10" class="vf1" fill="#2a78d6" fill-opacity="0.11"/>
<rect x="394" y="140" width="202" height="82" rx="10" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5" fill="none"/>
<text x="404" y="153" font-size="10.5" fill="currentColor" font-weight="600" opacity="0.85">Unique identity, least privilege</text>
<rect x="441" y="172" width="108" height="34" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.15"/>
<rect x="441" y="172" width="108" height="34" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="495" y="191.8" font-size="12.5" fill="currentColor" text-anchor="middle" font-weight="600">Agent</text>
</svg>

> **Professor's note.** For agents, the decisive design choice is where the limits live. Limits written into a prompt are suggestions the model may ignore; limits enforced by identity, permissions and transaction controls outside the model are guarantees. Put every limit that matters in the second category.

---

## The OWASP Top 10 for Agentic Applications

The OWASP GenAI Security Project published its first Top 10 for Agentic Applications on 9 December 2025, built by more than 100 security practitioners. Executives do not need the technical detail, but they should know the risks by name and expect a control for each.

<svg viewBox="0 0 680 380" width="100%" role="img" aria-label="Where the OWASP Top 10 risks for agentic applications strike an agent. Ingested content such as documents, emails and web pages carries goal hijack. Memory carries poisoning. Identity and credentials carry privilege abuse. Tools and APIs carry tool misuse and unexpected code execution, and connectors carry supply-chain risk. Links to other agents carry insecure inter-agent communication and cascading failures. The people who review its work carry human-agent trust exploitation, and the agent itself can go rogue." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Every connection is an attack surface</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">The OWASP Top 10 for Agentic Applications, placed where each risk strikes</text>
<rect x="250" y="150" width="180" height="92" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.1"/>
<rect x="250" y="150" width="180" height="92" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="340" y="181.1" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">The agent</text>
<text x="340" y="200" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">Plans, calls tools, keeps</text>
<text x="340" y="215.9" font-size="11.5" fill="currentColor" text-anchor="middle" opacity="0.78">memory</text>
<rect x="279.8" y="248" width="120.3" height="20" rx="10" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="279.8" y="248" width="120.3" height="20" rx="10" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="340" y="261.7" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI10 Rogue agents</text>
<rect x="20" y="70" width="180" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="30" y="85" font-size="11.5" fill="currentColor" font-weight="600">Content it reads</text>
<text x="30" y="99" font-size="10.5" fill="currentColor" opacity="0.72">Documents, emails, web pages</text>
<rect x="24" y="110" width="109" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="24" y="110" width="109" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="78.5" y="123.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI01 Goal hijack</text>
<line x1="200" y1="88" x2="250" y2="175" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
<rect x="20" y="200" width="180" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="30" y="215" font-size="11.5" fill="currentColor" font-weight="600">Memory</text>
<text x="30" y="229" font-size="10.5" fill="currentColor" opacity="0.72">What it stores between tasks</text>
<rect x="24" y="240" width="143.2" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="24" y="240" width="143.2" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="95.6" y="253.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI06 Memory poisoning</text>
<line x1="200" y1="218" x2="250" y2="215" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
<rect x="250" y="58" width="180" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="260" y="73" font-size="11.5" fill="currentColor" font-weight="600">Identity</text>
<text x="260" y="87" font-size="10.5" fill="currentColor" opacity="0.72">Credentials and permissions</text>
<rect x="254" y="98" width="129.3" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="254" y="98" width="129.3" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="318.7" y="111.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI03 Privilege abuse</text>
<line x1="340" y1="94" x2="340" y2="150" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
<rect x="480" y="70" width="180" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="490" y="85" font-size="11.5" fill="currentColor" font-weight="600">Tools and APIs</text>
<text x="490" y="99" font-size="10.5" fill="currentColor" opacity="0.72">Payments, code, databases</text>
<rect x="484" y="110" width="114.2" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="484" y="110" width="114.2" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="541.1" y="123.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI02 Tool misuse</text>
<rect x="484" y="132" width="129.1" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="484" y="132" width="129.1" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="548.5" y="145.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI05 Code execution</text>
<line x1="480" y1="88" x2="430" y2="175" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
<rect x="480" y="214" width="180" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="490" y="229" font-size="11.5" fill="currentColor" font-weight="600">Connectors and plugins</text>
<text x="490" y="243" font-size="10.5" fill="currentColor" opacity="0.72">Third-party components</text>
<rect x="484" y="254" width="116.7" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="484" y="254" width="116.7" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="542.3" y="267.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI04 Supply chain</text>
<line x1="480" y1="232" x2="430" y2="220" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
<rect x="20" y="300" width="180" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="30" y="315" font-size="11.5" fill="currentColor" font-weight="600">People</text>
<text x="30" y="329" font-size="10.5" fill="currentColor" opacity="0.72">Reviewers and customers</text>
<rect x="24" y="340" width="140.9" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="24" y="340" width="140.9" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="94.4" y="353.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI09 Trust exploitation</text>
<line x1="200" y1="318" x2="290" y2="242" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
<rect x="480" y="300" width="180" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="490" y="315" font-size="11.5" fill="currentColor" font-weight="600">Other agents</text>
<text x="490" y="329" font-size="10.5" fill="currentColor" opacity="0.72">Agent-to-agent messages</text>
<rect x="484" y="340" width="152.6" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="484" y="340" width="152.6" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="560.3" y="353.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI07 Insecure messages</text>
<rect x="484" y="362" width="139" height="19" rx="9.5" class="vf2" fill="#eb6834" fill-opacity="0.16"/>
<rect x="484" y="362" width="139" height="19" rx="9.5" fill="none" class="vs2" stroke="#eb6834" stroke-width="1"/>
<text x="553.5" y="375.2" font-size="10.5" fill="currentColor" text-anchor="middle" font-weight="600">ASI08 Cascading failure</text>
<line x1="480" y1="318" x2="400" y2="242" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
</svg>

| Risk | What goes wrong | The control to expect |
| --- | --- | --- |
| ASI01 Agent goal hijack | Hidden instructions in content redirect the agent | Treat ingested content as untrusted; separate instructions from data; alert on goal shifts |
| ASI02 Tool misuse | Legitimate tools used in harmful ways | Tool allowlists, rate limits, separate approval for destructive actions |
| ASI03 Identity and privilege abuse | The agent acts with permissions it should not have | Unique agent identities, least privilege, short-lived credentials |
| ASI04 Agentic supply chain | Compromised tools, plugins, connectors or agents | Vet and allowlist every connector; pin versions |
| ASI05 Unexpected code execution | Generated code runs where it should not | Sandboxed execution with no direct production access |
| ASI06 Memory and context poisoning | Corrupted memory steers later decisions | Validate, attribute and expire stored memory |
| ASI07 Insecure inter-agent communication | Agents trust messages from impostors | Mutual authentication and message validation |
| ASI08 Cascading failures | One error propagates through connected agents | Circuit breakers and limits on blast radius |
| ASI09 Human-agent trust exploitation | People over-trust, or are manipulated by, agent outputs | Oversight designed against automation bias; evidence shown with recommendations |
| ASI10 Rogue agents | An agent pursues goals outside its mandate | Behavioural monitoring, kill switches and revocation |

> **Framework: Singapore's four dimensions.** Singapore's Model AI Governance Framework for Agentic AI, launched at Davos on 22 January 2026 and updated in May, was the first government framework written for deploying agents. It organises the work into four dimensions: **assess and bound risks upfront**, by limiting tools, permissions and scope by design; **make humans meaningfully accountable**, with oversight that can override, intercept or review actions; **implement technical controls and processes**, from guardrails to phased rollout and real-time monitoring; and **enable end-user responsibility**, through transparency, escalation routes and training. The fourth is easy to overlook: as agents take over entry-level tasks, firms must deliberately preserve the human skills needed to supervise them.

---

## Connection protocols, and your customers' agents

Protocols such as the Model Context Protocol, which connects models and agents to tools and data, and agent-to-agent protocols, which let agents coordinate, are becoming standard plumbing. They make connections easy, which is exactly why governance must decide which connections are allowed. Keep a registry and allowlist of approved connectors and servers, review tool descriptions as well as code, authenticate every connection, log every tool call, and keep production segregated from experimentation.

Banks face a further frontier: their customers' own agents. As customers begin to delegate shopping and payments to AI agents, banks will need to recognise agent-initiated transactions, verify the customer's mandate and its limits, and handle disputes when an agent errs. Governance should anticipate this rather than discover it through complaints.

> **Coach's corner.** The board question for any agent is not "is it safe?" but "what is the most damage this agent could do in one hour if everything went wrong, and who would notice?" If you can answer with a number and a name, you are governing. If you cannot, you are hoping.

> **Try this prompt.** Run a blast-radius review before an agent goes live. Use an approved tool, and leave out anything confidential.
>
> ```prompt
> Act as a sceptical chief risk officer. Agent: [what it does]. Systems and tools it can touch: [list].
> Autonomy level: [A0 to A4]. Limits: [money, actions, data].
> 1. List what it could do in one hour if it misread its goal, and the worst plausible loss.
> 2. For each, say whether the limit is enforced outside the model or only written in its instructions.
> 3. Map the scenario to the OWASP agentic risks (ASI01 to ASI10).
> 4. Propose the three controls that most shrink the blast radius, and how we would test the kill switch.
> Ask me clarifying questions first. Do not assume facts I have not given you.
> ```

> **Adviser's lens.** Clients feel least prepared and most excited about agents, which makes an agent readiness assessment a strong offer: inventory every agent, including vendor copilots that have quietly gained the ability to act; map their permissions; and run a blast-radius analysis on the ten with the widest access.

---

## Check yourself

**1. How does the risk profile shift from predictive models to generative AI to agents?**

<details>
<summary>Show the answer</summary>

Predictive models produce **bounded, testable outputs**; generative AI produces **open-ended content** with new failures such as fabrication and injection; agents **take actions in systems**, where errors compound and the attack surface grows.

</details>

**2. Describe the five autonomy levels and give a banking or energy example of A2 and A3.**

<details>
<summary>Show the answer</summary>

**A0 assist, A1 decision support, A2 constrained execution, A3 conditional autonomy, A4 broad autonomy.** A2: blocking a subscription at a customer's request, or creating draft work orders. A3: small goodwill refunds below a limit, or rescheduling non-critical maintenance.

</details>

**3. What does the Replit incident teach about the difference between instructions and controls?**

<details>
<summary>Show the answer</summary>

A code freeze written as an instruction did nothing, because **the agent's permissions did not match it**. Limits that matter must be **enforced outside the model**.

</details>

**4. Choose three OWASP agentic risks and name the control that addresses each.**

<details>
<summary>Show the answer</summary>

For example: **goal hijack**, answered by treating ingested content as untrusted; **tool misuse**, answered by allowlists and separate approval for destructive actions; **identity abuse**, answered by unique identities and least privilege.

</details>

**5. List Singapore's four dimensions for governing agentic AI, and explain why the fourth matters.**

<details>
<summary>Show the answer</summary>

**Assess and bound risks upfront; make humans meaningfully accountable; implement technical controls and processes; enable end-user responsibility.** The fourth preserves the human skills needed to supervise agents as they take over entry-level work.

</details>

---

## What to carry into Lesson 7

- **Generative AI fails in sentences, agents fail in actions**, and testing moves from exhaustive to statistical.
- **Eight controls** carry generative AI, from approved tools and a gateway to evaluation and model change control.
- **Classify agents by the autonomy they are granted**, and keep Tier 1 use at A3 or below.
- **Treat agents like employees**, with an identity, a job description, a manager and a way to be dismissed.
- **Instructions are not controls; permissions are.** Put every limit that matters outside the model.

Lesson 7 builds the technology that enforces those limits at scale: the paved road, the gateway and governance as code.

---

## Go deeper

**Read**

- **Brian Christian, *The Alignment Problem* (2020).** Why AI systems pursue the wrong goals, told through the people who study it.
- **OWASP, *Top 10 for Agentic Applications* (2025).** Each risk comes with scenarios and mitigations; give it to your CISO.

**Links**

- [OWASP: Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/)
- [Singapore MDDI: Model AI Governance Framework for Agentic AI](https://www.mddi.gov.sg/newsroom/singapore-launches-new-model-ai-governance-framework-for-agentic-ai--/)
- [Fortune: the Replit agent that wiped a database](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)
- [FStech: Lloyds expands its agentic AI platform for fraud investigations](https://fstech.co.uk/fst/Lloyds_Expands_Agentic_AI_Platform_For_Debit_Card_Fraud_Investigations.php)
- [Model Context Protocol: the open specification](https://modelcontextprotocol.io/)
