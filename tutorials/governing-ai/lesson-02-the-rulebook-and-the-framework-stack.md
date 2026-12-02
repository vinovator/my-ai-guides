# Lesson 2: The Rulebook and the Framework Stack

*Which laws, supervisory expectations and standards apply to a UK and EU bank or energy major at the end of 2026, what each framework is for, and how to combine them into one control system.*

---

## Five programmes, or one system?

Picture a large bank in 2026. Legal runs an EU AI Act programme, model risk is extending PRA SS1/23, conduct is testing Consumer Duty outcomes, technology risk is mapping DORA, and someone has proposed ISO/IEC 42001 certification. Each programme has its own templates and steering group, and the same delivery team answers the same questions five times.

That is the most expensive way to fail. The answer is a layered stack: ISO/IEC 42001 as the management backbone, the NIST AI Risk Management Framework as the working method, every obligation mapped into one unified control framework, and security and safety standards underneath.

By the end of this lesson you will know which obligations apply to a UK and EU bank or energy major as of November 2026, understand what each major framework is for, and be able to design a control framework that is mapped once and satisfies many rulebooks.

---

## The EU AI Act, as amended in 2026

The EU AI Act regulates AI by risk, not by technology. It bans a short list of practices outright, imposes heavy obligations on high-risk systems, requires transparency for chatbots and synthetic content, sets duties for providers of general-purpose AI models, and leaves minimal-risk AI largely alone. It reaches UK firms that place AI on the EU market or whose AI outputs are used in the EU, which covers HSBC, Shell and BP and many Lloyds activities.

<svg viewBox="0 0 680 404" width="100%" role="img" aria-label="The EU AI Act regulates by risk, in four tiers. A short list of practices is prohibited, such as social scoring and emotion recognition at work; high-risk systems, including recruitment, credit scoring, insurance pricing and safety components of critical infrastructure, carry the heaviest duties; chatbots and synthetic content carry transparency duties; minimal-risk AI is largely left alone. General-purpose AI models have their own duties. Fines reach 35 million euros or 7 percent of turnover." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">The EU AI Act regulates by risk, not by technology</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Four tiers of AI system, plus separate duties for general-purpose AI models</text>
<polygon points="182,58 224,124 140,124" class="vf8 vs8" fill="#e34948" fill-opacity="0.16" stroke="#e34948" stroke-width="1.4" stroke-linejoin="round"/>
<text x="182" y="110" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600">Prohibited</text>
<line x1="211" y1="91" x2="352" y2="91" stroke="currentColor" stroke-width="1" stroke-opacity="0.25" stroke-dasharray="2 3"/>
<text x="362" y="76" font-size="12" fill="currentColor" font-weight="600">Prohibited</text>
<text x="660" y="76" font-size="11" fill="currentColor" text-anchor="end" opacity="0.7">up to €35m or 7%</text>
<text x="362" y="93" font-size="11" fill="currentColor" opacity="0.82">Social scoring; emotion recognition at work or</text>
<text x="362" y="107" font-size="11" fill="currentColor" opacity="0.82">school, bar medical or safety uses; untargeted facial</text>
<text x="362" y="121" font-size="11" fill="currentColor" opacity="0.82">scraping</text>
<polygon points="140,130 224,130 266,196 98,196" class="vf2 vs2" fill="#eb6834" fill-opacity="0.16" stroke="#eb6834" stroke-width="1.4" stroke-linejoin="round"/>
<text x="182" y="168" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">High-risk</text>
<line x1="253" y1="163" x2="352" y2="163" stroke="currentColor" stroke-width="1" stroke-opacity="0.25" stroke-dasharray="2 3"/>
<text x="362" y="148" font-size="12" fill="currentColor" font-weight="600">High-risk</text>
<text x="660" y="148" font-size="11" fill="currentColor" text-anchor="end" opacity="0.7">up to €15m or 3%</text>
<text x="362" y="165" font-size="11" fill="currentColor" opacity="0.82">Recruitment and HR; credit scoring; life and health</text>
<text x="362" y="179" font-size="11" fill="currentColor" opacity="0.82">insurance pricing; safety components of critical</text>
<text x="362" y="193" font-size="11" fill="currentColor" opacity="0.82">infrastructure</text>
<polygon points="98,202 266,202 308,268 56,268" class="vf4 vs4" fill="#eda100" fill-opacity="0.16" stroke="#eda100" stroke-width="1.4" stroke-linejoin="round"/>
<text x="182" y="240" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Transparency</text>
<line x1="295" y1="235" x2="352" y2="235" stroke="currentColor" stroke-width="1" stroke-opacity="0.25" stroke-dasharray="2 3"/>
<text x="362" y="220" font-size="12" fill="currentColor" font-weight="600">Transparency</text>
<text x="660" y="220" font-size="11" fill="currentColor" text-anchor="end" opacity="0.7">up to €15m or 3%</text>
<text x="362" y="237" font-size="11" fill="currentColor" opacity="0.82">Chatbots must disclose that they are AI; deepfakes</text>
<text x="362" y="251" font-size="11" fill="currentColor" opacity="0.82">and synthetic content must be identifiable</text>
<polygon points="56,274 308,274 350,340 14,340" class="vf6 vs6" fill="#008300" fill-opacity="0.16" stroke="#008300" stroke-width="1.4" stroke-linejoin="round"/>
<text x="182" y="312" font-size="13" fill="currentColor" text-anchor="middle" font-weight="600">Minimal risk</text>
<line x1="337" y1="307" x2="352" y2="307" stroke="currentColor" stroke-width="1" stroke-opacity="0.25" stroke-dasharray="2 3"/>
<text x="362" y="292" font-size="12" fill="currentColor" font-weight="600">Minimal risk</text>
<text x="362" y="309" font-size="11" fill="currentColor" opacity="0.82">Most other AI, such as spam filters and productivity</text>
<text x="362" y="323" font-size="11" fill="currentColor" opacity="0.82">tools; voluntary codes only</text>
<rect x="20" y="356" width="640" height="36" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.08"/>
<rect x="20" y="356" width="640" height="36" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="34" y="378" font-size="11.5" fill="currentColor" opacity="0.85">Separately: providers of general-purpose AI models have their own duties, from 2 August 2025.</text>
</svg>

The Act distinguishes **providers**, who develop a system or place it on the market under their own name, from **deployers**, who use it. Most enterprises are deployers for most systems. Four Annex III high-risk areas matter most here:

- **Employment and HR:** recruitment, promotion, task allocation and performance monitoring. Every large employer.
- **Credit scoring of individuals**, excluding fraud detection. Central for retail banks.
- **Life and health insurance pricing**, relevant to bancassurance.
- **Safety components in critical infrastructure**, including gas, electricity and heating. Central for energy majors.

Deployers of high-risk systems must use them as the provider instructs, assign human oversight to people with the competence and authority to exercise it, monitor operation, keep logs, inform workers' representatives before using such systems at work, and tell affected people when a high-risk system is used to make decisions about them. Deployers of credit-scoring and insurance-pricing systems must also complete a **fundamental rights impact assessment** before first use.

> **Watch out.** A deployer becomes a provider when it puts its own name on a system or substantially modifies it, and providers carry far heavier duties. That matters for banks that fine-tune vendor models and for energy companies that build on platforms such as Palantir's. Record the provider-or-deployer call, with its reasoning, for every high-risk system.

The **Digital Omnibus on AI**, Regulation (EU) 2026/1744, was published on 24 July 2026 and took effect on 27 July. It changed the timetable and softened some duties, but it did not rewrite the substance of the high-risk regime.

**Pause and predict.** Before the Omnibus, the obligations for stand-alone high-risk systems were due to apply in August 2026. When do they apply now?

<details>
<summary>Show the answer</summary>

**2 December 2027**, about sixteen months later. AI embedded in products regulated under Annex I, such as machinery, moved from August 2027 to **2 August 2028**.

</details>

<svg viewBox="0 0 680 262" width="100%" role="img" aria-label="Timeline of the EU AI Act from 2024 to 2028. It entered into force on 1 August 2024. Prohibitions and the AI literacy duty applied from 2 February 2025, and general-purpose AI duties from 2 August 2025. The Digital Omnibus took effect on 27 July 2026, just before the transparency duties applied on 2 August 2026, and moved the high-risk dates: stand-alone Annex III systems from August 2026 to 2 December 2027, and AI embedded in regulated products from August 2027 to 2 August 2028." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">The Omnibus moved the high-risk deadlines; it did not remove them</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">EU AI Act milestones, 2024 to 2028; orange marks the high-risk obligations</text>
<line x1="36" y1="142" x2="650" y2="142" stroke="currentColor" stroke-width="1.5" stroke-opacity="0.45"/>
<line x1="57.9" y1="135" x2="57.9" y2="118" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
<text x="57.9" y="96" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="1">1 Aug 2024</text>
<text x="57.9" y="110" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">In force</text>
<circle cx="57.9" cy="142" r="6" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"/>
<line x1="129.2" y1="149" x2="129.2" y2="166" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
<text x="129.2" y="182" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="1">2 Feb 2025</text>
<text x="129.2" y="196" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">Prohibitions and</text>
<text x="129.2" y="210" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">AI literacy</text>
<circle cx="129.2" cy="142" r="6" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"/>
<line x1="200.4" y1="135" x2="200.4" y2="118" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
<text x="200.4" y="82" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="1">2 Aug 2025</text>
<text x="200.4" y="96" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">General-purpose</text>
<text x="200.4" y="110" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">AI duties</text>
<circle cx="200.4" cy="142" r="6" class="vf1 vring" fill="#2a78d6" stroke="#ffffff" stroke-width="2"/>
<line x1="331.1" y1="149" x2="331.1" y2="166" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
<text x="331.1" y="182" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="1">27 Jul and 2 Aug 2026</text>
<text x="331.1" y="196" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">Omnibus in force;</text>
<text x="331.1" y="210" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">transparency duties</text>
<circle cx="331.1" cy="142" r="6" class="vf7 vring" fill="#4a3aa7" stroke="#ffffff" stroke-width="2"/>
<line x1="390.5" y1="135" x2="390.5" y2="118" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
<text x="390.5" y="82" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="1">2 Dec 2026</text>
<text x="390.5" y="96" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">Two new prohibitions;</text>
<text x="390.5" y="110" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">marking of older systems</text>
<circle cx="390.5" cy="142" r="6" class="vf7 vring" fill="#4a3aa7" stroke="#ffffff" stroke-width="2"/>
<line x1="533.1" y1="149" x2="533.1" y2="166" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
<text x="533.1" y="182" font-size="11.5" fill="currentColor" text-anchor="middle" font-weight="600" opacity="1">2 Dec 2027</text>
<text x="533.1" y="196" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">High-risk: stand-alone</text>
<text x="533.1" y="210" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.8">Annex III (was Aug 2026)</text>
<circle cx="533.1" cy="142" r="6" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"/>
<line x1="628.1" y1="135" x2="628.1" y2="118" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
<text x="634.1" y="82" font-size="11.5" fill="currentColor" text-anchor="end" font-weight="600" opacity="1">2 Aug 2028</text>
<text x="634.1" y="96" font-size="11" fill="currentColor" text-anchor="end" opacity="0.8">High-risk: AI in Annex I</text>
<text x="634.1" y="110" font-size="11" fill="currentColor" text-anchor="end" opacity="0.8">products (was Aug 2027)</text>
<circle cx="628.1" cy="142" r="6" class="vf2 vring" fill="#eb6834" stroke="#ffffff" stroke-width="2"/>
<text x="20" y="252" font-size="10.5" fill="currentColor" opacity="0.6">Sources: Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744.</text>
</svg>

Two Omnibus changes deserve attention. The **AI literacy duty** in Article 4 now requires providers and deployers to *take measures to support* the AI literacy of staff and others operating AI on their behalf, rather than to guarantee a sufficient level for every individual; it remains a binding obligation of means. And the Omnibus widened the legal basis for processing special-category personal data to **detect and correct bias**, with safeguards, which helps fairness testing.

Penalties are significant: up to €35 million or 7% of worldwide annual turnover for prohibited practices, up to €15 million or 3% for most other breaches, and up to €7.5 million or 1% for supplying incorrect information to authorities.

> **Did you know?** The Omnibus also added two prohibitions, on AI that generates intimate images of real people without consent and on AI that generates child sexual abuse material. Both apply from 2 December 2026.

> **Professor's note.** Do not read the delay as a reprieve. The obligations are unchanged, harmonised standards and guidance are still arriving, and the co-legislators said plainly that implementation should already be under way. Firms that use 2026 and 2027 to build the system will reach December 2027 with evidence in hand; the rest will be buying consultants at peak prices.

---

## The UK: no AI Act, but plenty of rules

The UK has no standalone AI legislation. The government continues a principles-based, regulator-led approach built on five principles: safety, security and robustness; transparency and explainability; fairness; accountability and governance; and contestability and redress. The King's Speech of May 2026 brought no AI bill; it announced a Regulating for Growth Bill with cross-economy sandboxing powers instead. HM Treasury published a Financial Services AI Adoption Plan on 14 July 2026.

The absence of an AI Act is not an absence of obligations. A UK bank's AI is already regulated through at least five regimes.

- **The FCA's Consumer Duty and the Senior Managers and Certification Regime (SM&CR).** The FCA will not create a separate AI rulebook. Its paper of 19 October 2026 on AI good practice praised boards that treat AI as strategic and set AI risk appetite. Its weaknesses double as a checklist of what not to do: AI built before governance, second and third lines without AI expertise, generic training, poor audit trails, senior managers who delegate AI entirely to technical teams, and vendor assurances accepted untested.
- **PRA SS1/23, the model risk management principles**, effective since 17 May 2024. They apply directly to banks with internal model approval for regulatory capital, which includes Lloyds and HSBC, and the PRA expects all banks to manage model risk. They require a model inventory, risk tiering, independent validation and an accountable senior manager, and they bring AI and machine learning explicitly into scope.
- **Operational resilience and the Critical Third Parties regime.** HM Treasury designated entities in the Microsoft, Google, Amazon and Oracle groups as Critical Third Parties from 13 July 2026, with more designations expected. The firm still owns its own third-party risk.
- **UK GDPR as amended by the Data (Use and Access) Act 2025.** Its reforms commenced on 5 February 2026. Solely automated decisions with legal or similarly significant effects are now permitted subject to safeguards: information, the chance to make representations, human intervention and the right to contest. The EU GDPR has not changed in the same way, so UK and EU operations now diverge.
- **Parliamentary and supervisory pressure.** The Treasury Committee's report of 20 January 2026 called the regulators' approach "wait-and-see" and asked for practical FCA guidance by the end of 2026, AI stress testing and clarity on senior managers' accountability for AI harm. The FCA's Mills Review reported on 6 July 2026 with seven priority recommendations.

For a UK energy company, the equivalents are Ofgem's guidance on **ethical AI use in the energy sector** (May 2025), its AI technical sandbox and AI Reg Lab, and its November 2026 consultation on voluntary AI assurance guidance. These sit on top of licence conditions, process-safety law and network security rules.

> **Useful link.** [FCA: AI in financial services, good practice and areas for improvement](https://www.fca.org.uk/publications/good-poor-practice/ai-financial-services). It adds no new rules, which is why it matters: it shows what supervisors already expect.

---

## Cross-cutting EU regimes that touch AI

- **DORA**, the EU Digital Operational Resilience Act, has applied to EU financial entities since 17 January 2025. AI services are ICT services, so DORA's rules on ICT risk, incident reporting, testing and third-party registers apply to them.
- **REMIT II**, Regulation (EU) 2024/1106, added algorithmic trading requirements for wholesale energy markets from May 2024. Participants using trading algorithms must notify their national regulator and ACER and maintain effective systems and risk controls, modelled on MiFID II. This matters for the trading arms of Shell and BP.
- **NIS2** sets cyber-security obligations for energy operators, and the **Machinery Regulation** governs AI in machinery placed on the EU market. The Omnibus took AI in such products out of the AI Act's direct high-risk scope and left it to the product rules.

---

## The voluntary frameworks: what each is for

| Framework | Type | Use it for |
| --- | --- | --- |
| ISO/IEC 42001:2023 | Certifiable management system standard | The backbone: policy, roles, objectives, risk and impact assessment, Annex A controls, internal audit, management review, continual improvement |
| ISO/IEC 42005:2025 | Guidance | Structured impact assessments on individuals, groups and society |
| ISO/IEC 23894:2023 | Guidance | Extending ISO 31000 risk management to AI |
| ISO/IEC 38507:2022 | Guidance for governing bodies | What boards should do about AI |
| ISO/IEC TR 5469:2024 | Technical report | AI inside, or alongside, functional safety systems |
| NIST AI RMF 1.0 and its Generative AI Profile | Voluntary US framework | The working method: Govern, Map, Measure, Manage. Under revision |
| FSB sound practices | Supervisory good practice, October 2026 | Twelve non-binding practices for financial institutions, from board oversight to third-party AI |
| OWASP Top 10 for Agentic Applications, and for LLM Applications | Security risk lists | Threat modelling and testing for generative AI and agents |
| MITRE ATLAS | Security knowledge base | Adversarial tactics and techniques against AI systems |
| Singapore's framework for agentic AI | Government guidance, January 2026 | The first dedicated governance framework for deploying AI agents |
| Three Lines Model (IIA, 2020) | Assurance architecture | Separating who does, who challenges and who assures |

The FSB's twelve practices make a useful benchmark for a bank's board: strategic direction and oversight; governance and accountability; risk management and documentation; organisational adaptability; materiality and risk assessment; selection process; data governance; explainability and transparency; performance management; human oversight; cyber and ICT risk; and third-party AI risk.

> **Framework: Govern, Map, Measure, Manage.** The NIST AI RMF's four functions. **Govern** sets culture, policy and accountability, and runs through the rest. **Map** establishes context: what the system is for, who it affects, what could go wrong. **Measure** tests and tracks the risks. **Manage** treats them and responds when they materialise. ISO/IEC 42001 is the machine that runs governance; NIST is the method it applies to each system.

---

## Building the stack: map once, comply many

<svg viewBox="0 0 680 470" width="100%" role="img" aria-label="The AI governance framework stack in six layers. One: board oversight, using ISO/IEC 38507, the Three Lines Model and the FSB sound practices. Two: the obligations, such as the EU AI Act, UK GDPR, DORA, the Consumer Duty, SS1/23 and REMIT II. Three: the management system, ISO/IEC 42001. Four: the risk method, the NIST AI RMF with ISO/IEC 23894 and 42005. Five, highlighted: unified controls, one library mapped once to every obligation. Six: security and safety, such as OWASP, MITRE ATLAS and ISO/IEC TR 5469." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">One control framework, mapped once, serves every rulebook</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Six layers of the AI governance stack; the obligations in layer 2 map into the controls in layer 5</text>
<rect x="20" y="56" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="36" y="81" font-size="13" fill="currentColor" font-weight="600">1. Board oversight</text>
<text x="36" y="99" font-size="11.5" fill="currentColor" opacity="0.72">Who is accountable?</text>
<line x1="218" y1="68" x2="218" y2="104" stroke="currentColor" stroke-width="1" stroke-opacity="0.2"/>
<text x="232" y="82" font-size="11.5" fill="currentColor" opacity="0.88">ISO/IEC 38507 board guidance · Three Lines Model (IIA) · FSB</text>
<text x="232" y="97" font-size="11.5" fill="currentColor" opacity="0.88">sound practices for responsible AI adoption</text>
<rect x="20" y="125" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="36" y="150" font-size="13" fill="currentColor" font-weight="600">2. Obligations</text>
<text x="36" y="168" font-size="11.5" fill="currentColor" opacity="0.72">What must we comply with?</text>
<line x1="218" y1="137" x2="218" y2="173" stroke="currentColor" stroke-width="1" stroke-opacity="0.2"/>
<text x="232" y="143.5" font-size="11.5" fill="currentColor" opacity="0.88">EU AI Act (amended 2026) · UK GDPR and DUAA · DORA · FCA</text>
<text x="232" y="158.5" font-size="11.5" fill="currentColor" opacity="0.88">Consumer Duty · Senior Managers Regime · PRA SS1/23 ·</text>
<text x="232" y="173.5" font-size="11.5" fill="currentColor" opacity="0.88">REMIT II · Ofgem guidance</text>
<rect x="20" y="194" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="36" y="219" font-size="13" fill="currentColor" font-weight="600">3. Management system</text>
<text x="36" y="237" font-size="11.5" fill="currentColor" opacity="0.72">How do we run it?</text>
<line x1="218" y1="206" x2="218" y2="242" stroke="currentColor" stroke-width="1" stroke-opacity="0.2"/>
<text x="232" y="220" font-size="11.5" fill="currentColor" opacity="0.88">ISO/IEC 42001: policy, roles, objectives, risk and impact assessment,</text>
<text x="232" y="235" font-size="11.5" fill="currentColor" opacity="0.88">internal audit, management review, improvement</text>
<rect x="20" y="263" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="36" y="288" font-size="13" fill="currentColor" font-weight="600">4. Risk method</text>
<text x="36" y="306" font-size="11.5" fill="currentColor" opacity="0.72">How do we assess risk?</text>
<line x1="218" y1="275" x2="218" y2="311" stroke="currentColor" stroke-width="1" stroke-opacity="0.2"/>
<text x="232" y="281.5" font-size="11.5" fill="currentColor" opacity="0.88">NIST AI RMF: Govern, Map, Measure, Manage · Generative AI</text>
<text x="232" y="296.5" font-size="11.5" fill="currentColor" opacity="0.88">Profile · ISO/IEC 23894 risk management · ISO/IEC 42005 impact</text>
<text x="232" y="311.5" font-size="11.5" fill="currentColor" opacity="0.88">assessment</text>
<rect x="20" y="332" width="640" height="60" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.1"/>
<rect x="20" y="332" width="640" height="60" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="36" y="357" font-size="13" fill="currentColor" font-weight="600">5. Unified controls</text>
<text x="36" y="375" font-size="11.5" fill="currentColor" opacity="0.72">Map once, comply many</text>
<line x1="218" y1="344" x2="218" y2="380" stroke="currentColor" stroke-width="1" stroke-opacity="0.2"/>
<text x="232" y="358" font-size="11.5" fill="currentColor" opacity="0.88">One control library, each control tagged to every obligation it meets.</text>
<text x="232" y="373" font-size="11.5" fill="currentColor" opacity="0.88">Evidence collected once and reused for every regulator and auditor</text>
<rect x="20" y="401" width="640" height="60" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="36" y="426" font-size="13" fill="currentColor" font-weight="600">6. Security and safety</text>
<text x="36" y="444" font-size="11.5" fill="currentColor" opacity="0.72">How do we engineer it?</text>
<line x1="218" y1="413" x2="218" y2="449" stroke="currentColor" stroke-width="1" stroke-opacity="0.2"/>
<text x="232" y="427" font-size="11.5" fill="currentColor" opacity="0.88">OWASP Top 10 for LLM and Agentic Applications · MITRE ATLAS ·</text>
<text x="232" y="442" font-size="11.5" fill="currentColor" opacity="0.88">NIST Cyber AI Profile (draft) · ISO/IEC TR 5469 functional safety</text>
</svg>

Read the stack from the top. The board sets direction and holds one executive accountable. The obligations layer lists everything the firm must meet. ISO/IEC 42001 runs the system, the NIST method assesses risk, and the security and safety standards engineer the technical controls.

The layer that saves the most money is the fifth. Build **one library of controls**, typically 80 to 150 of them, and tag each control with every obligation it satisfies: the EU AI Act article, the SS1/23 principle, the ISO/IEC 42001 Annex A control, the NIST subcategory and the FSB practice.

<svg viewBox="0 0 680 330" width="100%" role="img" aria-label="Map once, comply many. A single control, documented human oversight design reviewed before deployment, satisfies six rulebooks at once: the EU AI Act human oversight articles, the UK GDPR safeguards for automated decisions, PRA SS1/23, an ISO/IEC 42001 Annex A control, the NIST AI RMF and FSB practice 10 on human oversight. Its evidence is collected once and reused for every regulator and auditor." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">One control, six rulebooks, one evidence pack</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Tag each control with every obligation it meets; build only the gaps when a new rule arrives</text>
<rect x="20" y="110" width="230" height="120" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.1"/>
<rect x="20" y="110" width="230" height="120" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="32" y="133.1" font-size="13" fill="currentColor" font-weight="600">Control HO-03</text>
<text x="32" y="152" font-size="11.5" fill="currentColor" opacity="0.78">Human oversight design</text>
<text x="32" y="167.9" font-size="11.5" fill="currentColor" opacity="0.78">documented and reviewed before</text>
<text x="32" y="183.8" font-size="11.5" fill="currentColor" opacity="0.78">deployment, with a tested override</text>
<rect x="420" y="52" width="240" height="34" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.07"/>
<rect x="420" y="52" width="240" height="34" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="432" y="67" font-size="11.5" fill="currentColor" font-weight="600">EU AI Act</text>
<text x="432" y="80" font-size="10.5" fill="currentColor" opacity="0.75">human oversight, Arts. 14 and 26</text>
<polyline points="250,170 335,170 335,69" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.45"/>
<line x1="335" y1="69" x2="416" y2="69" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<polygon points="416,69 410.5,71.4 410.5,66.6" fill="currentColor" fill-opacity="0.45"/>
<rect x="420" y="94" width="240" height="34" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.07"/>
<rect x="420" y="94" width="240" height="34" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="432" y="109" font-size="11.5" fill="currentColor" font-weight="600">UK GDPR, as amended</text>
<text x="432" y="122" font-size="10.5" fill="currentColor" opacity="0.75">safeguards for automated decisions</text>
<polyline points="250,170 335,170 335,111" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.45"/>
<line x1="335" y1="111" x2="416" y2="111" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<polygon points="416,111 410.5,113.4 410.5,108.6" fill="currentColor" fill-opacity="0.45"/>
<rect x="420" y="136" width="240" height="34" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.07"/>
<rect x="420" y="136" width="240" height="34" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="432" y="151" font-size="11.5" fill="currentColor" font-weight="600">PRA SS1/23</text>
<text x="432" y="164" font-size="10.5" fill="currentColor" opacity="0.75">model risk management principles</text>
<polyline points="250,170 335,170 335,153" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.45"/>
<line x1="335" y1="153" x2="416" y2="153" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<polygon points="416,153 410.5,155.4 410.5,150.6" fill="currentColor" fill-opacity="0.45"/>
<rect x="420" y="178" width="240" height="34" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.07"/>
<rect x="420" y="178" width="240" height="34" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="432" y="193" font-size="11.5" fill="currentColor" font-weight="600">ISO/IEC 42001</text>
<text x="432" y="206" font-size="10.5" fill="currentColor" opacity="0.75">an Annex A control</text>
<polyline points="250,170 335,170 335,195" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.45"/>
<line x1="335" y1="195" x2="416" y2="195" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<polygon points="416,195 410.5,197.4 410.5,192.6" fill="currentColor" fill-opacity="0.45"/>
<rect x="420" y="220" width="240" height="34" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.07"/>
<rect x="420" y="220" width="240" height="34" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="432" y="235" font-size="11.5" fill="currentColor" font-weight="600">NIST AI RMF</text>
<text x="432" y="248" font-size="10.5" fill="currentColor" opacity="0.75">Govern and Map functions</text>
<polyline points="250,170 335,170 335,237" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.45"/>
<line x1="335" y1="237" x2="416" y2="237" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<polygon points="416,237 410.5,239.4 410.5,234.6" fill="currentColor" fill-opacity="0.45"/>
<rect x="420" y="262" width="240" height="34" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.07"/>
<rect x="420" y="262" width="240" height="34" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="432" y="277" font-size="11.5" fill="currentColor" font-weight="600">FSB sound practices</text>
<text x="432" y="290" font-size="10.5" fill="currentColor" opacity="0.75">practice 10, human oversight</text>
<polyline points="250,170 335,170 335,279" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.45"/>
<line x1="335" y1="279" x2="416" y2="279" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.45"/>
<polygon points="416,279 410.5,281.4 410.5,276.6" fill="currentColor" fill-opacity="0.45"/>
<rect x="20" y="252" width="230" height="64" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.1"/>
<rect x="20" y="252" width="230" height="64" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="32" y="274.2" font-size="12" fill="currentColor" font-weight="600">Evidence, collected once</text>
<text x="32" y="292.4" font-size="11" fill="currentColor" opacity="0.78">Design document, review record,</text>
<text x="32" y="307.5" font-size="11" fill="currentColor" opacity="0.78">override test log</text>
<line x1="135" y1="230" x2="135" y2="250" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
<polygon points="135,250 132.6,244.5 137.4,244.5" fill="currentColor" fill-opacity="0.5"/>
</svg>

A single control such as "documented human oversight design, reviewed before deployment" can then serve six rulebooks, and its evidence is collected once and reused for every regulator and auditor. When a new obligation arrives, you map it to existing controls and build only the gap.

> **Tip.** Give every control a stable identifier, an owner and a test, and keep its obligation tags in your governance tool. When a supervisor asks "how do you meet Article 26?", the answer should be a filtered list of controls with their latest evidence, produced in minutes.

> **Professor's note.** Extend the strongest governance muscle you already have rather than inventing a new one. Banks already run model risk management, senior manager accountability and conduct-risk outcome testing. Energy companies already run process safety, management of change and bow-tie analysis, and their safety culture is the envy of most industries. Lesson 11 shows how to graft AI onto each.

> **Coach's corner.** Do not let the regulatory map become the programme. Ask your general counsel to maintain an obligations register and send you a monthly list of changes; your job is the control system that absorbs them. Executives who spend their time reading regulation become compliance officers with a bigger title.

> **Try this prompt.** Draft a first-pass control mapping, then check every reference yourself: assistants confidently invent article numbers, so treat the output as leads, never as legal advice.
>
> ```prompt
> I am building a unified AI control library for a [UK and EU bank / energy major].
> Control: [for example "Human oversight design documented and reviewed before deployment"].
> 1. List the obligations it may help satisfy across the EU AI Act, UK GDPR, PRA SS1/23, the FCA Consumer Duty, ISO/IEC 42001, the NIST AI RMF and the FSB sound practices.
> 2. For each, name the provision and rate your confidence: high, medium or low.
> 3. List the evidence that would prove the control operates.
> Mark anything uncertain as "verify". Do not invent article numbers.
> ```

> **Adviser's lens.** The regulatory horizon is the adviser's strongest door-opener and weakest differentiator, because every firm has a slide on the EU AI Act. Differentiate by showing a client how one control satisfies several obligations at once, and by offering to build the unified control framework from the controls they already operate.

---

## Check yourself

**1. When do the EU AI Act's high-risk obligations for stand-alone Annex III systems now apply, and how did the Omnibus change the AI literacy duty?**

<details>
<summary>Show the answer</summary>

From **2 December 2027** (and from 2 August 2028 for AI embedded in Annex I products). Article 4 now requires **measures that support** AI literacy rather than a guaranteed level for each individual, and it remains binding.

</details>

**2. Which Annex III categories matter most to a retail bank, and which to an energy major?**

<details>
<summary>Show the answer</summary>

A retail bank: **credit scoring of individuals**, **employment and HR**, and **life and health insurance pricing** where it has a bancassurance arm. An energy major: **safety components in critical infrastructure**, and **employment and HR**.

</details>

**3. Name three existing UK regimes that already govern a bank's use of AI, and one that governs an energy supplier's.**

<details>
<summary>Show the answer</summary>

For a bank, any three of: the **Consumer Duty and SM&CR**, **PRA SS1/23**, **operational resilience and the Critical Third Parties regime**, and **UK GDPR as amended**. For an energy supplier: **Ofgem's ethical AI guidance and licence conditions**, alongside process-safety law.

</details>

**4. Explain the different jobs that ISO/IEC 42001 and the NIST AI RMF do in the stack.**

<details>
<summary>Show the answer</summary>

**ISO/IEC 42001 is the management system** that runs, audits and improves governance across the firm. **The NIST AI RMF is the practical method** for assessing and treating the risk of each system within it.

</details>

**5. What does REMIT II require of an energy trader that uses algorithms?**

<details>
<summary>Show the answer</summary>

It must **notify its national regulator and ACER** that it trades algorithmically, and maintain **effective systems and risk controls**, modelled on MiFID II.

</details>

---

## What to carry into Lesson 3

- **The EU AI Act is risk-based**, and its high-risk duties now start on **2 December 2027**. The delay is not a reprieve.
- **Know whether you are a provider or a deployer** for every high-risk system; fine-tuning or rebranding can change the answer.
- **The UK has no AI Act but plenty of rules**: the Consumer Duty and SM&CR, SS1/23, Critical Third Parties, UK GDPR and, for energy, Ofgem.
- **Use frameworks for their jobs**: ISO/IEC 42001 runs the system, NIST assesses risk, OWASP and MITRE ATLAS secure it.
- **Map once, comply many**: one control library, tagged to every obligation, with evidence collected once.

Lesson 3 starts where governance should start: with the business strategy, and the AI charter that turns it into rules.

---

## Go deeper

**Read**

- **Financial Stability Board, *Sound Practices for Responsible Adoption of AI* (October 2026).** Twelve practices, short enough to read before a board meeting.
- **NIST AI 100-1, the AI Risk Management Framework (2023), with its Playbook.** The clearest free description of a working risk method.

**Links**

- [EUR-Lex: Regulation (EU) 2024/1689, the AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [White & Case: EU AI Omnibus enters into force, amending the AI Act](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act)
- [Future of Privacy Forum: the AI Act implementation timeline under the Omnibus](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus)
- [FCA: its approach to AI](https://www.fca.org.uk/firms/ai-approach)
- [PRA: SS1/23, model risk management principles for banks](https://www.bankofengland.co.uk/prudential-regulation/publication/2023/may/model-risk-management-principles-for-banks-ss)
- [GOV.UK: the first Critical Third Party designations](https://www.gov.uk/government/news/uk-financial-system-strengthened-with-new-safeguards-for-major-technology-providers)
- [Ofgem: ethical AI use in the energy sector](https://www.ofgem.gov.uk/guidance/ethical-ai-use-energy-sector)
- [FSB: sound practices for responsible adoption of AI](https://www.fsb.org/2026/10/sound-practices-for-responsible-adoption-of-artificial-intelligence-ai/)
- [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
