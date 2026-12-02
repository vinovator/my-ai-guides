# Lesson 7: The Technology Stack for Governance

*At enterprise scale, governance that depends on people remembering things will fail. Build the controls into a shared platform, write policies as checks, and let the pipeline produce the evidence.*

---

## The shared folder problem

Ask a delivery team to show you the evidence for one Tier 1 approval: the impact assessment, the validation report, the red-team findings, the sign-off. In many firms the answer is a shared folder, a chain of emails and a spreadsheet that was last updated by someone who has since moved teams. The controls may well have been performed. Nobody can prove it quickly, and nobody can prove it at all for the three hundred systems that are not Tier 1.

The goal of the technology stack is to make the compliant path the easiest path: a shared AI platform on which registration, logging, evaluation, guardrails and monitoring are built in, so that delivery teams inherit controls rather than rebuilding them for every use case, and evidence is produced as a side effect of doing the work.

By the end of this lesson you will be able to name the components of an AI governance technology stack, explain paved roads and governance as code, and apply five tests before buying governance technology.

---

## Paved roads and control inheritance

<svg viewBox="0 0 680 416" width="100%" role="img" aria-label="The paved road. Delivery teams build on a shared AI platform instead of wiring up models themselves. The platform carries the controls every use case inherits: the AI gateway for logging, redaction, a model allowlist and cost control; runtime guardrails; an evaluation harness; the registry and approval workflow; observability; agent identity; data governance; and content provenance. Beneath it sit vendor, internal and open models on pinned versions. Governance then reviews only what is new about each use case." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Build the controls once, into the road everyone drives on</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Reference architecture for an AI platform; teams inherit its controls instead of rebuilding them</text>
<rect x="20" y="60" width="206" height="40" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.08"/>
<rect x="20" y="60" width="206" height="40" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="123" y="82.7" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Credit model team</text>
<line x1="123" y1="102" x2="123" y2="122" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="123,122 120.6,116.5 125.4,116.5" fill="currentColor" fill-opacity="0.55"/>
<rect x="237" y="60" width="206" height="40" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.08"/>
<rect x="237" y="60" width="206" height="40" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="340" y="82.7" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Service assistant team</text>
<line x1="340" y1="102" x2="340" y2="122" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="340,122 337.6,116.5 342.4,116.5" fill="currentColor" fill-opacity="0.55"/>
<rect x="454" y="60" width="206" height="40" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.08"/>
<rect x="454" y="60" width="206" height="40" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="557" y="82.7" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Maintenance agent team</text>
<line x1="557" y1="102" x2="557" y2="122" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="557,122 554.6,116.5 559.4,116.5" fill="currentColor" fill-opacity="0.55"/>
<rect x="20" y="126" width="640" height="196" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.05"/>
<rect x="20" y="126" width="640" height="196" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="36" y="150" font-size="13.5" fill="currentColor" font-weight="600">The paved road: the AI platform</text>
<text x="644" y="150" font-size="11" fill="currentColor" text-anchor="end" opacity="0.75" font-style="italic">controls inherited, not rebuilt</text>
<rect x="36" y="164" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="36" y="164" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="45" y="182.8" font-size="11.5" fill="currentColor" font-weight="600">AI gateway</text>
<text x="45" y="200.3" font-size="10.5" fill="currentColor" opacity="0.78">logs, redacts, allowlists,</text>
<text x="45" y="213.3" font-size="10.5" fill="currentColor" opacity="0.78">meters cost</text>
<rect x="192" y="164" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="192" y="164" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="201" y="182.8" font-size="11.5" fill="currentColor" font-weight="600">Runtime guardrails</text>
<text x="201" y="200.3" font-size="10.5" fill="currentColor" opacity="0.78">filters content, blocks</text>
<text x="201" y="213.3" font-size="10.5" fill="currentColor" opacity="0.78">injection</text>
<rect x="348" y="164" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="348" y="164" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="357" y="182.8" font-size="11.5" fill="currentColor" font-weight="600">Evaluation harness</text>
<text x="357" y="200.3" font-size="10.5" fill="currentColor" opacity="0.78">golden sets, red-team</text>
<text x="357" y="213.3" font-size="10.5" fill="currentColor" opacity="0.78">suites</text>
<rect x="504" y="164" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="504" y="164" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="513" y="182.8" font-size="11.5" fill="currentColor" font-weight="600">Registry</text>
<text x="513" y="200.3" font-size="10.5" fill="currentColor" opacity="0.78">inventory, tiers and</text>
<text x="513" y="213.3" font-size="10.5" fill="currentColor" opacity="0.78">approvals</text>
<rect x="36" y="236" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="36" y="236" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="45" y="254.8" font-size="11.5" fill="currentColor" font-weight="600">Observability</text>
<text x="45" y="272.3" font-size="10.5" fill="currentColor" opacity="0.78">traces prompts, tools,</text>
<text x="45" y="285.3" font-size="10.5" fill="currentColor" opacity="0.78">outcomes</text>
<rect x="192" y="236" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="192" y="236" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="201" y="254.8" font-size="11.5" fill="currentColor" font-weight="600">Agent identity</text>
<text x="201" y="272.3" font-size="10.5" fill="currentColor" opacity="0.78">scoped, short-lived</text>
<text x="201" y="285.3" font-size="10.5" fill="currentColor" opacity="0.78">credentials</text>
<rect x="348" y="236" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="348" y="236" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="357" y="254.8" font-size="11.5" fill="currentColor" font-weight="600">Data governance</text>
<text x="357" y="272.3" font-size="10.5" fill="currentColor" opacity="0.78">lineage, quality, access</text>
<rect x="504" y="236" width="148" height="62" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="504" y="236" width="148" height="62" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="513" y="254.8" font-size="11.5" fill="currentColor" font-weight="600">Content provenance</text>
<text x="513" y="272.3" font-size="10.5" fill="currentColor" opacity="0.78">marks synthetic content</text>
<line x1="123" y1="324" x2="123" y2="344" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="123,344 120.6,338.5 125.4,338.5" fill="currentColor" fill-opacity="0.55"/>
<rect x="20" y="348" width="206" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="123" y="368.1" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Vendor models</text>
<text x="123" y="386.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.78">allowlisted, versions pinned</text>
<line x1="340" y1="324" x2="340" y2="344" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="340,344 337.6,338.5 342.4,338.5" fill="currentColor" fill-opacity="0.55"/>
<rect x="237" y="348" width="206" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="340" y="368.1" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Internal models</text>
<text x="340" y="386.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.78">validated, registered</text>
<line x1="557" y1="324" x2="557" y2="344" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.55"/>
<polygon points="557,344 554.6,338.5 559.4,338.5" fill="currentColor" fill-opacity="0.55"/>
<rect x="454" y="348" width="206" height="54" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="557" y="368.1" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Open models</text>
<text x="557" y="386.3" font-size="11" fill="currentColor" text-anchor="middle" opacity="0.78">scanned, pinned, sandboxed</text>
</svg>

> **Framework: the paved road.** Platform engineering teams call it a "paved road" or a "golden path": a supported route to production that is faster than any alternative and safe by default. Netflix and Spotify made the idea famous for software delivery. Its governance insight is that you do not mandate the road; you make it so much better than the dirt track that teams choose it, and then everything built on it inherits its controls.

When a team builds on the paved road, it inherits the platform's controls for identity, logging, data-loss prevention, the model allowlist, the evaluation harness and monitoring. Governance then reviews what is genuinely new about the use case instead of re-checking the plumbing every time. That is how a fast lane becomes possible.

This is why leading firms are building central AI platforms. Lloyds has described a central platform supporting machine learning, generative AI and agentic AI, and HSBC widened its CTO's remit in 2026 to build a central AI platform giving colleagues access to a range of models. A platform is a governance asset as much as an engineering one.

---

## The components

The vendor names below are examples of each category, not endorsements; most large firms combine their cloud provider's native services with a few specialist tools.

| Component | Governance outcome | Examples |
| --- | --- | --- |
| AI inventory and governance workflow | One source of truth for the board and regulators | ServiceNow, IBM watsonx.governance, OneTrust, Credo AI, Collibra |
| Data governance | Provable data provenance and lawful use | Microsoft Purview, Databricks Unity Catalog, Google Dataplex |
| MLOps and model registry | Nothing reaches production without passing its gate | MLflow, Vertex AI, Azure Machine Learning, SageMaker |
| Evaluation and testing | Repeatable, comparable evidence of quality | PyRIT, garak, promptfoo, Fairlearn, SHAP |
| AI gateway | Logging, data-loss prevention, model allowlist, rate limits and cost control | Cloud-native gateways and API management platforms |
| Runtime guardrails | Harmful outputs and attacks blocked in real time | Azure AI Content Safety, Amazon Bedrock Guardrails, NVIDIA NeMo Guardrails |
| Observability | Incidents detected, explained and reconstructed | OpenTelemetry-based tracing and AI observability tools |
| Agent identity | Least privilege that is enforced, not requested | Enterprise identity and privileged access platforms |
| AI security posture | Visibility of AI you did not approve | Cloud security and secure web gateway tools |
| Content provenance | Marking duties met; deepfakes detected | C2PA content credentials, watermarking |
| Cost and footprint | Value and sustainability made visible | FinOps tooling and cloud carbon reporting |

> **Watch out.** A gateway only governs the calls that go through it. Developers with personal API keys, or vendor tools that call models directly, bypass it silently. Scan code repositories for model API calls and expense data for AI subscriptions, and make the gateway the only route that works on the corporate network.

---

## Governance as code

Governance as code means writing policies as machine-checkable rules that run inside the delivery pipeline. A policy engine checks them on every change, and each passed check produces evidence in the registry.

<svg viewBox="0 0 680 296" width="100%" role="img" aria-label="Governance as code in a delivery pipeline. A change moves from commit to build, to automated tests and evaluation, to policy checks, to deployment. The policy engine checks machine-readable rules, for example that no Tier 1 model deploys without an approved validation record and that no agent identity gets write access to payments without a transaction limit. Every passed check writes evidence to the registry automatically, so an audit becomes a query." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">Write the policy as a check, and the evidence writes itself</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">Governance as code: machine-checkable rules that run inside the delivery pipeline</text>
<polygon points="20,56 134,56 146,80 134,104 20,104" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="83" y="84.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Commit</text>
<polygon points="144,56 258,56 270,80 258,104 144,104 156,80" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="211" y="84.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Build</text>
<polygon points="268,56 382,56 394,80 382,104 268,104 280,80" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="335" y="84.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Test and evaluate</text>
<polygon points="392,56 506,56 518,80 506,104 392,104 404,80" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.2" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="459" y="84.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Policy checks</text>
<polygon points="516,56 630,56 642,80 630,104 516,104 528,80" class="vf1 vs1" fill="#2a78d6" fill-opacity="0.08" stroke="#2a78d6" stroke-width="1.3" stroke-linejoin="round"/>
<text x="583" y="84.2" font-size="12" fill="currentColor" text-anchor="middle" font-weight="600">Deploy</text>
<line x1="455" y1="108" x2="455" y2="128" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.6"/>
<polygon points="455,128 452.6,122.5 457.4,122.5" fill="currentColor" fill-opacity="0.6"/>
<rect x="150" y="132" width="510" height="74" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.06"/>
<rect x="150" y="132" width="510" height="74" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="164" y="152" font-size="12" fill="currentColor" font-weight="600">Rules the policy engine checks on every change</text>
<text x="164" y="172" font-size="11.5" fill="currentColor" opacity="0.88">· No Tier 1 model deploys unless its validation record is approved</text>
<text x="164" y="190" font-size="11.5" fill="currentColor" opacity="0.88">· No agent identity gets write access to payments without a transaction limit</text>
<line x1="405" y1="208" x2="405" y2="228" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.6"/>
<polygon points="405,228 402.6,222.5 407.4,222.5" fill="currentColor" fill-opacity="0.6"/>
<rect x="150" y="232" width="250" height="52" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.1"/>
<rect x="150" y="232" width="250" height="52" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="162" y="254.6" font-size="12.5" fill="currentColor" font-weight="600">Registry</text>
<text x="162" y="273" font-size="11" fill="currentColor" opacity="0.78">evidence written by every passed check</text>
<line x1="402" y1="258" x2="428" y2="258" stroke="currentColor" stroke-width="1.3" stroke-opacity="0.6"/>
<polygon points="428,258 422.5,260.4 422.5,255.6" fill="currentColor" fill-opacity="0.6"/>
<rect x="432" y="232" width="228" height="52" rx="8" class="vf3" fill="#1baf7a" fill-opacity="0.1"/>
<rect x="432" y="232" width="228" height="52" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="444" y="254.6" font-size="12.5" fill="currentColor" font-weight="600">An audit becomes a query</text>
<text x="444" y="273" font-size="11" fill="currentColor" opacity="0.78">not an archaeological dig</text>
<text x="20" y="150" font-size="11" fill="currentColor" opacity="0.75">A failed</text>
<text x="20" y="165" font-size="11" fill="currentColor" opacity="0.75">check stops</text>
<text x="20" y="180" font-size="11" fill="currentColor" opacity="0.75">the deploy</text>
</svg>

The consequence for assurance is profound. When evidence is generated by the pipeline itself, an audit becomes a query rather than an archaeological dig, and continuous controls monitoring can replace much of the periodic survey work that consumes second-line capacity.

> **Try this prompt.** Turn a paragraph of policy into checks a pipeline can run.
>
> ```prompt
> Act as a platform engineer who writes policy as code.
> Here is one paragraph of our AI standard: [paste it].
> 1. Rewrite it as three to six machine-checkable rules, each with the data the check needs and where that data would come from (registry, pipeline, identity system).
> 2. For each rule, say what evidence a passed check should write to the registry.
> 3. List any part of the paragraph that cannot be checked automatically, and suggest the human control that covers it.
> Write the rules in plain English pseudo-code, not a specific product's syntax.
> ```

---

## The governance knowledge graph

Mature firms connect their records into one graph: systems, models, data sets, owners, vendors, obligations, controls, incidents and the business processes each system supports. The value appears when something changes.

<svg viewBox="0 0 680 330" width="100%" role="img" aria-label="A governance knowledge graph answering one question. A vendor announces an update to a model. The graph shows that three systems depend on it, two of them customer-facing: the customer service assistant and the complaints summariser. It links each to its obligations, such as the Consumer Duty and EU AI Act transparency, and to the owner who must act, while the internal KYC research tool needs only a routine check." fill="none" xmlns="http://www.w3.org/2000/svg">
<text x="20" y="28" font-size="14" fill="currentColor" font-weight="600">When something changes, the graph tells you who must act</text>
<text x="20" y="45.5" font-size="11.5" fill="currentColor" opacity="0.72">A vendor model update, traced through a governance knowledge graph</text>
<rect x="20" y="136" width="150" height="64" rx="8" class="vf2" fill="#eb6834" fill-opacity="0.1"/>
<rect x="20" y="136" width="150" height="64" rx="8" fill="none" class="vs2" stroke="#eb6834" stroke-width="2"/>
<text x="32" y="158.6" font-size="12.5" fill="currentColor" font-weight="600">Vendor model</text>
<text x="32" y="177" font-size="11" fill="currentColor" opacity="0.78">update announced for</text>
<text x="32" y="192.2" font-size="11" fill="currentColor" opacity="0.78">1 March</text>
<rect x="226" y="56" width="184" height="66" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="226" y="56" width="184" height="66" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="238" y="78.2" font-size="12" fill="currentColor" font-weight="600">Customer service</text>
<text x="238" y="93.2" font-size="12" fill="currentColor" font-weight="600">assistant</text>
<text x="238" y="111.3" font-size="11" fill="currentColor" opacity="0.78">customer-facing, Tier 2</text>
<rect x="446" y="56" width="214" height="66" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.08"/>
<rect x="446" y="56" width="214" height="66" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="458" y="77.8" font-size="11.5" fill="currentColor" font-weight="600">Consumer Duty; AI Act</text>
<text x="458" y="92.2" font-size="11.5" fill="currentColor" font-weight="600">transparency</text>
<text x="458" y="110.1" font-size="11" fill="currentColor" opacity="0.78">Owner: Head of Digital Service</text>
<polyline points="170,168 200,168 200,89" class="vs2" stroke="#eb6834" stroke-width="1.4" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.75"/>
<line x1="200" y1="89" x2="222" y2="89" class="vs2" stroke="#eb6834" stroke-width="1.4" stroke-opacity="0.75"/>
<polygon points="222,89 216.5,91.4 216.5,86.6" class="vf2" fill="#eb6834" fill-opacity="0.75"/>
<line x1="412" y1="89" x2="442" y2="89" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
<polygon points="442,89 436.5,91.4 436.5,86.6" fill="currentColor" fill-opacity="0.6"/>
<rect x="226" y="148" width="184" height="66" rx="8" class="vf1" fill="#2a78d6" fill-opacity="0.08"/>
<rect x="226" y="148" width="184" height="66" rx="8" fill="none" class="vs1" stroke="#2a78d6" stroke-width="2"/>
<text x="238" y="170.2" font-size="12" fill="currentColor" font-weight="600">Complaints summariser</text>
<text x="238" y="188.3" font-size="11" fill="currentColor" opacity="0.78">customer-facing, Tier 2</text>
<rect x="446" y="148" width="214" height="66" rx="8" class="vf7" fill="#4a3aa7" fill-opacity="0.08"/>
<rect x="446" y="148" width="214" height="66" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="458" y="169.8" font-size="11.5" fill="currentColor" font-weight="600">Consumer Duty; complaints</text>
<text x="458" y="184.2" font-size="11.5" fill="currentColor" font-weight="600">rules</text>
<text x="458" y="202.1" font-size="11" fill="currentColor" opacity="0.78">Owner: Head of Complaints</text>
<polyline points="170,168 200,168 200,181" class="vs2" stroke="#eb6834" stroke-width="1.4" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.75"/>
<line x1="200" y1="181" x2="222" y2="181" class="vs2" stroke="#eb6834" stroke-width="1.4" stroke-opacity="0.75"/>
<polygon points="222,181 216.5,183.4 216.5,178.6" class="vf2" fill="#eb6834" fill-opacity="0.75"/>
<line x1="412" y1="181" x2="442" y2="181" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
<polygon points="442,181 436.5,183.4 436.5,178.6" fill="currentColor" fill-opacity="0.6"/>
<rect x="226" y="240" width="184" height="66" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="238" y="262.2" font-size="12" fill="currentColor" font-weight="600">KYC research tool</text>
<text x="238" y="280.4" font-size="11" fill="currentColor" opacity="0.78">internal, Tier 3</text>
<rect x="446" y="240" width="214" height="66" rx="8" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.35" fill="none"/>
<text x="458" y="261.8" font-size="11.5" fill="currentColor" font-weight="600">Routine re-evaluation only</text>
<text x="458" y="279.7" font-size="11" fill="currentColor" opacity="0.78">Owner: platform team</text>
<polyline points="170,168 200,168 200,273" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round" stroke-linecap="round" fill="none" stroke-opacity="0.35"/>
<line x1="200" y1="273" x2="222" y2="273" stroke="currentColor" stroke-width="1.4" stroke-opacity="0.35"/>
<polygon points="222,273 216.5,275.4 216.5,270.6" fill="currentColor" fill-opacity="0.35"/>
<line x1="412" y1="273" x2="442" y2="273" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.3"/>
<polygon points="442,273 436.5,275.4 436.5,270.6" fill="currentColor" fill-opacity="0.3"/>
<text x="20" y="236" font-size="11.5" fill="currentColor" font-weight="600">Answer in minutes:</text>
<text x="20" y="252" font-size="11" fill="currentColor" opacity="0.8">two customer-facing systems</text>
<text x="20" y="266.9" font-size="11" fill="currentColor" opacity="0.8">must re-run their evaluations</text>
<text x="20" y="281.7" font-size="11" fill="currentColor" opacity="0.8">before the update is accepted.</text>
</svg>

When a vendor announces a model update, or a new regulation arrives, the graph answers in minutes which customer-facing systems depend on that model, which obligations apply to them, and who must act. Without it, the same question becomes a week of emails.

**Pause and predict.** Your main model provider announces a material update next Monday. In most firms without a connected inventory, how long does it take to list every customer-facing system that depends on that model?

<details>
<summary>Show the answer</summary>

**Days to weeks**, and the list is usually incomplete, because the dependency sits in vendor products and team-level integrations nobody registered. With a connected inventory the answer is a query. That gap is why advance notice of model changes is worth writing into every AI contract.

</details>

---

## Energy-specific considerations

Energy companies run AI across the boundary between information technology and operational technology, where errors can have physical consequences. Three principles apply. Keep **safety instrumented systems independent of AI**, so a non-AI function can always bring a process to a safe state. Put model updates on operational assets through the same **management of change** as any other plant modification. And use **digital twins** to test AI recommendations before they touch real equipment. BP's long partnership with Palantir illustrates the pattern: a digital twin of its oil and gas production integrating data from more than two million sensors, with AI designed to give engineers transparency into its recommendations. ISO/IEC TR 5469 gives guidance on using AI inside or alongside functional safety systems.

---

## Buying governance technology: five tests

1. Does it cover AI embedded in vendor products and agents, not only the models you build?
2. Does it integrate with your MLOps, data catalogue and risk systems rather than duplicate them?
3. Can it map one control to several frameworks, such as the EU AI Act, ISO/IEC 42001, the NIST AI RMF and SS1/23?
4. Does it collect evidence automatically from pipelines, or depend on people filling in forms?
5. Will delivery teams find it faster than the alternative, and can it give the board a credible aggregate view?

> **Professor's note.** Tool-first programmes fail. A governance platform automates an operating model; it cannot invent one. Buy technology after you have designed the lifecycle in Lesson 5, and you will buy less of it.

> **Coach's corner.** Resist the vendor demonstration. Ask your own team to show you, for one real Tier 1 use case, how the evidence for each gate was produced and where it is stored. If the answer is a shared folder, your first technology investment is the registry and the evidence pipeline, not another model.

> **Adviser's lens.** Technology is where an adviser from a systems integrator can add disproportionate value: designing the reference architecture for the paved road, integrating the registry with MLOps and risk systems, and building the governance-as-code checks. Lead with the architecture and the operating model; the products follow.

---

## Check yourself

**1. What is a paved road, and why does it raise compliance rather than lower it?**

<details>
<summary>Show the answer</summary>

A **supported, pre-approved route to production with controls built in**. Because it is faster than the alternatives, teams choose it, and everything built on it **inherits its controls**.

</details>

**2. List four governance functions of an AI gateway.**

<details>
<summary>Show the answer</summary>

**Logging prompts and outputs, redacting personal data, enforcing a model allowlist, and controlling rate and cost.**

</details>

**3. Write two governance-as-code rules for your own organisation.**

<details>
<summary>Show the answer</summary>

For example: **no Tier 1 model deploys without an approved validation record**; **no agent identity receives write access to payments without a transaction limit**.

</details>

**4. Which five tests would you apply before buying an AI governance platform?**

<details>
<summary>Show the answer</summary>

**Coverage** of vendor AI and agents; **integration** with MLOps, data catalogue and risk tools; **mapping** to several frameworks; **automatic evidence**; and **usability** for teams with a credible view for the board.

</details>

**5. Why must safety instrumented systems remain independent of AI in an energy plant?**

<details>
<summary>Show the answer</summary>

So that **a non-AI function can always bring the process to a safe state**, avoiding a common-cause failure in which the AI and the safety system fail together.

</details>

---

## What to carry into Lesson 8

- **Make the compliant path the easiest path**: a paved road whose controls every team inherits.
- **The gateway is the choke point** for logging, redaction, allowlists and cost, but only for calls that go through it.
- **Governance as code** turns policies into checks and makes evidence a by-product, so an audit becomes a query.
- **A knowledge graph** turns "who is affected?" from a week of emails into minutes.
- **Design the lifecycle before you buy the tools.**

Lesson 8 asks how you know any of this is working: the measures, thresholds and board dashboard.

---

## Go deeper

**Read**

- **Gene Kim and others, *The DevOps Handbook* (2016).** Why controls built into the pipeline beat controls bolted on afterwards.
- **ISO/IEC TR 5469:2024.** The reference for AI inside, or alongside, functional safety systems.

**Links**

- [C2PA: content credentials for synthetic media](https://c2pa.org/)
- [OpenTelemetry: semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Offshore Technology: BP extends its partnership with Palantir](https://www.offshore-technology.com/news/bp-extends-partnership-with-palantir/)
- [Banking Dive: HSBC's central AI platform under its CTO](https://www.bankingdive.com/news/hsbc-david-rice-ai-chief-cto-mario-shamtani-expanded-role-elhedery/815655/)
