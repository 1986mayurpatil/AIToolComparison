# AI Coding Tools v3 - Validation Report

## Scope and Method
This audit reviewed the attached PDF at claim-group/cell level using official vendor documentation, official pricing pages, official trust/security/legal pages, and official regulator/cloud-provider sources for Australian regulatory context. Unsupported original claims are marked as Not Verified or Contradicted, and unverified corrected cells use the required label: UNVERIFIED – OFFICIAL SOURCE NOT FOUND.

## Overall Quality Score: 41/100

| Category | Score | Rationale |
| --- | --- | --- |
| Accuracy | 42/100 | Numerous product names, dates, deployment statements, certifications, and pricing assumptions needed correction. |
| Evidence Coverage | 35/100 | Many cells cite home pages, blogs, community pages, or no source; several claims cannot be tied to official documentation. |
| Vendor Neutrality | 46/100 | Star ratings and leading-option labels use uneven criteria and favor selected vendors without a transparent scoring method. |
| Citation Quality | 32/100 | References are often incomplete, non-direct, non-official, or insufficiently specific. |
| Comparison Quality | 38/100 | Vendors are not compared under consistent tiers, deployment assumptions, model choices, or pricing units. |
| Completeness | 50/100 | The matrix is broad, but missing caveats about previews, enterprise-only features, regional availability, and contract dependencies. |


## Executive Findings
### Critical Issues
- The original summary star ratings and “Leading Option” recommendations are unsupported by a reproducible scoring methodology.
- Several vendor routing, pricing, compliance, and deployment claims are contradicted or materially overstated by official sources.
- Security certification claims are not consistently scoped to the exact product, plan, trust-center report, or deployment.

### Medium Issues
- Pricing uses incompatible units across vendors without normalizing seats, usage credits, API tokens, ACUs, included pools, and custom contracts.
- Data-sovereignty claims conflate no-training, ZDR/no-retention, residency at rest, inference region, VPC deployment, and air-gap/on-prem.
- Automation/autonomy claims omit approvals, sandboxing, device-management enforcement, and plan/surface dependencies.

### Minor Issues
- Several citations are vague homepages or blogs rather than direct docs/pricing/trust/legal pages.
- Some product names and dates appear stale or unverified.
- Marketing language appears in cells that should be neutral audit findings.


## Source Verification Table

| Statement / Claim Group | Validation Status | Official Source | Notes |
| --- | --- | --- | --- |
| Summary star ratings and weighted leaders | Not Verified | No official source validates star ratings, weighted scoring, or leading-option conclusions. | Replace with criteria-by-criteria evidence summary; do not rank without a documented methodology. |
| GitHub Copilot Business $19 and Enterprise $39 with AI credits | Verified | [G1](https://docs.github.com/en/enterprise-cloud@latest/copilot/tutorials/roll-out-at-scale/assign-licenses/choose-enterprise-plan); [G2](https://docs.github.com/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises) | Business includes 1,900 AI credits/user/month; Enterprise includes 3,900; existing customers have promotional amounts June-Sept 2026. |
| Cursor Pro $20, Team $40/user/mo, Enterprise custom | Partially Verified | [C1](https://cursor.com/pricing); [C2](https://cursor.com/docs/models-and-pricing) | Pro $20 verified; Teams Standard $40 verified; Teams Premium is $120/user/mo; Enterprise custom. Original omits Pro+ and Ultra. |
| Windsurf Pro $20, Max $200, Teams $40/user/mo, Enterprise custom | Partially Verified | [W1](https://windsurf.com/pricing); [W2](https://docs.windsurf.com/windsurf/accounts/usage) | Pro and Max verified. Teams pricing is $80/month plus $40/month per full user, not simply $40/user/month. |
| Claude Enterprise seat fee plus usage at API rates; Max $100-$200; Code included in subscriptions | Verified | [A1](https://www.anthropic.com/pricing); [A2](https://www.anthropic.com/claude-code) | Official Anthropic pricing states Enterprise is $20/seat plus usage at API rates; Pro/Max include Claude Code. |
| Codex included in ChatGPT Business/Enterprise with pay-as-you-go usage; no standalone Codex subscription | Partially Verified | [O1](https://openai.com/business/chatgpt-pricing/); [O2](https://developers.openai.com/codex/pricing) | Business Codex is pay-as-you-go with no fixed seat; Codex also appears in Plus/Pro/Business/Edu/Enterprise contexts. Avoid the blanket “no standalone Codex sub” wording. |
| GitHub Copilot uses only Azure/Microsoft and no third-party model routing | Contradicted by Official Sources | [G3](https://docs.github.com/en/copilot/reference/ai-models/model-hosting) | GitHub docs list models hosted by OpenAI, Amazon Web Services, Anthropic, Google Cloud, xAI and Azure depending on feature/model. |
| GitHub Business/Enterprise customer data is not used for training | Verified | [G3](https://docs.github.com/en/copilot/reference/ai-models/model-hosting) | Provider agreements described by GitHub also address model-provider training restrictions and ZDR for generally available features. |
| GitHub Free/Pro opt-out from Apr 24 2026 | Verified | [G3](https://docs.github.com/en/copilot/reference/ai-models/model-hosting) | GitHub docs state Free/Pro/Pro+/Max data may be used from Apr 24 2026 unless opted out. |
| Cursor Privacy Mode prevents training by Cursor/model providers | Verified | [C1](https://cursor.com/pricing) | Pricing page explicitly states code data is not used for training when Privacy Mode is enabled. |
| Cursor ZDR enforced with all model backends | Not Verified | [C1](https://cursor.com/pricing); [C2](https://cursor.com/docs/models-and-pricing) | Official pages reviewed support Privacy Mode and model-provider hosting locations, not a universal ZDR guarantee for all backends. |
| Windsurf/Devin Enterprise data saved in controlled VPC and never used for training | Verified | [W3](https://windsurf.com/enterprise) | Official enterprise page supports VPC deployment and no training for Devin Enterprise. |
| Windsurf ZDR default | Partially Verified | [W10](https://windsurf.com/dpa); [W3](https://windsurf.com/enterprise) | DPA page says many cases offer Zero Day Retention; not a blanket default for all Windsurf plans. |
| Anthropic commercial/API/Enterprise data is not used for training by default | Verified | [A8](https://www.anthropic.com/product/enterprise); [A12](https://www-cdn.anthropic.com/6b68a6508f0210c5fe08f0199caa05c4ee6fb4dc/Anthropic-on-Bedrock-Commercial-Terms-of-Service_Dec_2023.pdf) | Anthropic Enterprise and commercial terms support no training by default; consumer Pro/Max have separate controls/retention. |
| OpenAI Business/Enterprise/API data not used for training by default | Verified | [O6](https://openai.com/business-data/); [O7](https://openai.com/enterprise-privacy/) | Official OpenAI pages support no training on business/API data by default. |
| GitHub Copilot on-premises/air-gap unsupported | Partially Verified | [G4](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/github-copilot-with-data-residency) | Cloud-hosted Copilot is the normal service, but GitHub now documents custom LLM API keys and data residency controls; avoid broad no-air-gap claims without plan-specific evidence. |
| Windsurf on-prem/air-gap/private controlled environments | Partially Verified | [W3](https://windsurf.com/enterprise); [W9](https://windsurf.com/enterprise/government) | VPC and government/on-prem language is supported for enterprise/government contexts. Public docs do not substantiate all commercial Windsurf plans or full air-gap details. |
| Claude via AWS Bedrock keeps data in AWS/VPC and can use Australian regions | Partially Verified | [A12](https://www-cdn.anthropic.com/6b68a6508f0210c5fe08f0199caa05c4ee6fb4dc/Anthropic-on-Bedrock-Commercial-Terms-of-Service_Dec_2023.pdf); [R5](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html) | Bedrock supports regional and geographic routing. “VPC keeps data in AWS” requires customer architecture and selected endpoint. |
| OpenAI Enterprise ZDR available by request/approval | Verified | [O8](https://developers.openai.com/api/docs/guides/your-data) | Official data controls require eligibility, abuse-monitoring controls, and ZDR amendment for non-US residency. |
| GitHub public code filter/duplication detection | Verified | [G6](https://docs.github.com/copilot/using-github-copilot/finding-public-code-that-matches-github-copilot-suggestions) | Public code matching can block or annotate matching suggestions depending on settings/product support. |
| No native public-code/copyleft filter for Cursor/Windsurf/Claude/OpenAI Codex | Partially Verified | Official sources reviewed did not publish an equivalent public-code filter; absence claims are difficult to prove conclusively. | Use “No equivalent public-code matching feature found in reviewed official docs.” |
| Microsoft Copilot Copyright Commitment | Verified | [G11](https://www.microsoft.com/en-us/licensing/products-licensing/microsoft-copilot-copyright-commitment) | Applies under Microsoft terms and eligibility/exclusion conditions; do not label strongest without legal comparison. |
| Anthropic enterprise indemnity | Verified | [A12](https://www-cdn.anthropic.com/6b68a6508f0210c5fe08f0199caa05c4ee6fb4dc/Anthropic-on-Bedrock-Commercial-Terms-of-Service_Dec_2023.pdf) | Commercial terms include IP indemnity provisions with exclusions. |
| OpenAI Copyright Shield for Enterprise/API output | Partially Verified | [O10](https://openai.com/policies/service-terms/); [O11](https://openai.com/policies/services-agreement/) | Terms support output indemnity for Enterprise customers under conditions; “Copyright Shield” branding should be tied to terms, not treated as universal. |
| GitHub Copilot SOC 2/ISO 27001/FedRAMP High/PCI/CSA STAR claims | Partially Verified | [G10](https://copilot.github.trust.page/) | Trust center supports some certifications; search result indicated FedRAMP In-Process Moderate, contradicting FedRAMP High claim. Reports require current trust portal review. |
| Cursor SOC 2 and ISO 27001 status | Partially Verified | [C4](https://trust.cursor.com/resources) | Trust center exists; specific public certificate status may require portal access. Do not state “ISO not published” unless rechecked in the portal. |
| Windsurf/Cognition SOC 2 Type 2 | Verified | [W3](https://windsurf.com/enterprise); [W8](https://trust.cognition.ai/) | Enterprise page and Cognition Trust Center support SOC 2 Type 2. |
| Windsurf ISO 27001, FedRAMP, DoD, ITAR, HIPAA, PCI, CSA STAR | Partially Verified | [W8](https://trust.cognition.ai/); [W9](https://windsurf.com/enterprise/government) | Government page supports FedRAMP High/DoD/ITAR for government offering; ISO/HIPAA/PCI/CSA were not verified in reviewed public official sources. |
| Anthropic SOC 2 Type I/II, ISO 27001, ISO 42001, HIPAA-ready, FedRAMP High for Government | Verified | [A9](https://support.claude.com/en/articles/10015870-what-certifications-has-anthropic-obtained); [A10](https://support.claude.com/en/articles/13756069-public-sector-faqs); [A11](https://trust.anthropic.com/) | FedRAMP High applies to Claude for Government or authorized CSP deployments, not generic Enterprise. |
| OpenAI SOC 2 Type 2, ISO 27001/27017/27018/27701, PCI components | Verified | [O9](https://trust.openai.com/) | OpenAI Trust Portal supports these; ISO 42001/CSA STAR was not verified publicly in reviewed sources. |
| OpenAI ISO 42001 and CSA STAR listed | Not Verified | [O9](https://trust.openai.com/) | Official trust result did not publicly substantiate ISO 42001 or CSA STAR; retain only if customer can access current trust documents. |
| SSO/SAML/SCIM across vendors | Partially Verified | [G8](https://docs.github.com/en/copilot/get-started/features); [C1](https://cursor.com/pricing); [C3](https://cursor.com/docs/account/teams/sso); [W1](https://windsurf.com/pricing); [A1](https://www.anthropic.com/pricing); [O1](https://openai.com/business/chatgpt-pricing/) | Enterprise/business tier assumptions differ; each claim must be scoped to exact plan. |
| Audit logs across vendors | Partially Verified | [C1](https://cursor.com/pricing); [W3](https://windsurf.com/enterprise); [A1](https://www.anthropic.com/pricing); [O1](https://openai.com/business/chatgpt-pricing/) | Supported for Cursor Enterprise, Devin Enterprise, Anthropic Enterprise, OpenAI Enterprise; GitHub details require specific Copilot/GitHub Enterprise audit docs. |
| Sensitive file blocking across vendors | Partially Verified | [G5](https://docs.github.com/en/copilot/concepts/context/content-exclusion); [W6](https://docs.windsurf.com/windsurf/cascade/cascade); [W7](https://docs.windsurf.com/windsurf/cascade/memories); [O3](https://developers.openai.com/codex/cli) | GitHub content exclusion and Windsurf ignore/rules are documented; Cursor/Claude/OpenAI claims need plan/surface-specific citations. |
| Australian Privacy Act, APPs, APRA CPS 234/CPS 230 descriptions | Partially Verified | [R1](https://handbook.apra.gov.au/standard/cps-234); [R2](https://handbook.apra.gov.au/standard/cps-230); [R3](https://www.oaic.gov.au/privacy/australian-privacy-principles) | Regulator descriptions are verified; vendor compliance conclusions remain customer assessments, not direct product certifications. |
| CPS 230 must comply by 1 Jul 2026 | Contradicted by Official Sources | [R2](https://handbook.apra.gov.au/standard/cps-230) | CPS 230 commenced 1 Jul 2025; pre-existing service-provider contracts transition until renewal or 1 Jul 2026. |
| Copilot CLI GA Feb 2026 with copilot -p --allow-all-tools | Not Verified | [G7](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent); [G8](https://docs.github.com/en/copilot/get-started/features) | Official docs validate Copilot CLI and agents generally, but the exact GA date and command syntax were not verified. |
| Cursor background agents, cloud agents, automations, Bugbot | Partially Verified | [C1](https://cursor.com/pricing); [C5](https://docs.cursor.com/background-agent); [C6](https://docs.cursor.com/agent/overview) | Pricing/docs support cloud agents and Bugbot; detailed costs, dates, and triggers need direct docs/changelog evidence. |
| Windsurf Cascade worktrees up to 20 per workspace | Verified | [W4](https://docs.windsurf.com/windsurf/cascade/worktrees) | Official worktrees documentation supports parallel Cascade tasks and the 20-worktree limit. |
| Claude Code non-interactive mode, GitHub Action, hooks, worktrees | Verified | [A4](https://docs.anthropic.com/en/docs/claude-code/common-workflows); [A5](https://docs.anthropic.com/en/docs/claude-code/github-actions); [A6](https://docs.anthropic.com/en/docs/claude-code/hooks-guide) | Official docs support these features. |
| OpenAI Codex CLI/IDE/cloud, parallel tasks, approvals/sandbox | Verified | [O3](https://developers.openai.com/codex/cli); [O4](https://developers.openai.com/codex/ide); [O5](https://developers.openai.com/codex/cloud) | Official docs support Codex surfaces and approval/sandbox controls; exact model claims require current model pricing docs. |
| Performance claims: “industry-leading”, “state-of-the-art”, “most capable”, “5-40x faster” | Not Verified | No official vendor-neutral benchmark in the document directly supports these claims. | Remove or cite a precise official benchmark; official marketing claims should be labelled as vendor claim, not audit fact. |
| Context window claims: 200K, 272K, 1M, 150K lines | Partially Verified | [C2](https://cursor.com/docs/models-and-pricing) | Cursor model pricing verifies some max-mode context values for selected models. Other vendor cells require exact model docs; “200K = 150K lines” is unsupported. |
| AI code review claims across vendors | Partially Verified | [G8](https://docs.github.com/en/copilot/get-started/features); [C1](https://cursor.com/pricing); [W3](https://windsurf.com/enterprise); [A5](https://docs.anthropic.com/en/docs/claude-code/github-actions); [O5](https://developers.openai.com/codex/cloud) | Capabilities exist in some form but differ by surface and plan; “most native” is subjective. |
| Spec-driven framework popularity and leading options | Not Verified | [F1](https://github.com/bmad-code-org/BMAD-METHOD); [F2](https://github.com/github/spec-kit); [F3](https://kiro.dev/); [F4](https://github.com/eyaltoledano/claude-task-master); [F5](https://buildermethods.com/) | Official project sources can verify existence/features, not popularity or “leading” status. |
| Reference list includes community, analyst, legal-blog, and vague homepage citations | Partially Verified | Original references include non-official or weak citations; corrected source register uses official URLs only. | Replace with official product/docs/trust/legal/regulator URLs. |


## Unsupported Claims

| Original statement pattern | Why unsupported | Required evidence | Suggested evidence-based rewrite |
| --- | --- | --- | --- |
| Industry-leading; Strong; state-of-the-art; most capable; best/deepest/native/strongest | Marketing/superlative language without neutral benchmark or auditable scoring. | Independent benchmark methodology or official quantitative product limits. | Use descriptive, sourced capabilities: “supports X in Y plan/surface,” or remove. |
| Leading option labels in every row | The matrix does not define scoring thresholds or weights at row level. | Transparent scoring rubric and current evidence for each criterion. | Replace “Leading Option” with “Evidence-based observation” and avoid single winners unless criteria are identical. |
| FSI-specific reasoning superiority claims | No official product source validates financial-services reasoning performance. | Official audited benchmark for FSI/legacy-code tasks. | State that FSI suitability depends on governance, context, deployment, and customer testing. |
| 200K approx 150K lines | Line-count conversion depends on language, formatting, tokenization, and model tokenizer. | Tokenizer-specific calculation or measured examples. | Use “context windows are model-dependent; validate with selected model documentation.” |
| Private and controlled environments as a broad Windsurf advantage | Official evidence is scoped to Devin Enterprise/VPC and government pages. | Public contract/deployment documentation for each plan and region. | Scope to “Devin Enterprise offers VPC deployment; government/on-prem claims apply to government offering where contracted.” |
| All equal / all tools support full autonomy | Capabilities and risk controls vary materially by surface, plan, and policy. | Same test cases and control configuration across vendors. | Use “each reviewed vendor offers some agentic workflow; autonomy level varies by product surface and configuration.” |
| No native filter for competitors | Absence claims require exhaustive product documentation review. | Official statement that no such feature exists or a current control catalog. | Use “No equivalent public-code matching feature found in reviewed official docs.” |


## Vendor Neutrality Audit

| Section | Vendor Bias Risk | Reason | Recommended Correction |
| --- | --- | --- | --- |
| Summary - All Pillars | High | Star ratings and leading options overweight subjective labels and under-explain evidence. | Remove stars or add transparent scoring rubric; include caveats and equal source depth. |
| Technical Capabilities | Medium | Positive performance terms are unevenly applied; GitHub and Claude are called leaders without comparable tests. | Compare only documented capabilities and availability status. |
| Pricing | Medium | Lowest/flexible conclusions ignore different included usage pools and billing units. | Compare exact plan/tier, included credits, overage unit, and contract assumptions. |
| Data Sovereignty | High | Windsurf and Claude advantages rely on deployment assumptions not consistently applied to OpenAI/GitHub data-residency options. | Separate data-at-rest, inference region, VPC, government, and air-gap categories. |
| IP Protection | Low-Medium | Copilot public-code filter is uniquely documented, but “strongest” indemnity is a legal conclusion. | State documented controls and terms; avoid legal strength ranking. |
| Security Certifications | Medium | Some certifications are overstated or attached to the wrong product/scope. | Use exact product scope and trust-center status; mark portal-gated items as not publicly verified. |
| AU Governance | Medium | Vendor controls are mixed with customer regulatory obligations. | Use APRA/OAIC language and state customer assessment is required. |
| Automation/Agentic Sections | Medium | “Full autonomy” claims omit sandbox, approval, cloud/local, and plan caveats. | Compare surfaces and control modes explicitly. |
| Spec-Driven Frameworks | High | Popularity and first-class support are asserted from open-source/community materials. | Verify only existence and documented integration; remove popularity ranking. |


## Comparison Framework Validation

| Area | Validation | Finding |
| --- | --- | --- |
| Feature comparison | Partially valid | Feature names often exist, but availability by product surface, plan, preview/GA status, and exact feature name is inconsistent. |
| Pricing comparison | Weak | Current official pricing uses different units: seats, credits, ACUs, API/token usage, included pools, and custom enterprise contracts. |
| Security comparison | Partially valid | SOC/ISO/HIPAA/FedRAMP claims need exact product scope and trust-center status. Several original cells overstated or lacked official public support. |
| Performance comparison | Invalid as written | No official vendor-neutral benchmark methodology is supplied; remove “leading/state-of-the-art” claims. |
| Data sovereignty comparison | Partially valid | Must separate no-training, retention, data residency at rest, inference region, VPC/private deployment, and air-gap/on-prem. |


## Data Accuracy Review

| Item | Current Document Value | Official Value | Correction Needed |
| --- | --- | --- | --- |
| GitHub Copilot model routing | Azure/Microsoft only; no third-party routing | GitHub documents OpenAI, Anthropic, AWS, Google Cloud, xAI and Azure-hosted models depending on feature/model. | Yes |
| GitHub Copilot FedRAMP | FedRAMP High via GitHub Enterprise | Reviewed official trust result indicated FedRAMP In-Process Moderate for Copilot; exact current status requires trust portal review. | Yes |
| Cursor Teams pricing | $40/user/mo | Teams Standard $40/user/mo; Teams Premium $120/user/mo. | Yes |
| Windsurf Teams pricing | $40/user/mo | Teams listed as $80/month plus $40/month per full user. | Yes |
| Windsurf Enterprise billing | Credits/quota wording | Current docs describe newer enterprise plans billed in Agent Compute Units (ACUs); legacy credits may apply only to legacy customers. | Yes |
| Claude Enterprise | Seat-based + API usage; Max $100-200 | $20/seat plus usage at API rates; Max starts at $100 and $200 variants; Team $20/$25 seat/month standard, $100/$125 premium. | Minor correction |
| OpenAI Business pricing | $30/user/mo Business | ChatGPT Business ChatGPT & Codex is $20/user/month annual or $25 monthly; Business Codex is pay-as-you-go/no fixed seat. | Yes |
| APRA CPS 230 date | Must comply by 1 Jul 2026 | CPS 230 commenced 1 Jul 2025; transition for pre-existing service-provider contracts to renewal or 1 Jul 2026. | Yes |
| OpenAI ISO 42001 / CSA STAR | Certified/listed | Not publicly verified from official trust result reviewed; SOC 2 Type 2 and ISO 27001/27017/27018/27701 verified. | Yes |
| Context windows | Single fixed context per tool | Context is model/surface/plan dependent; Cursor docs list per-model maximums and Max Mode behavior. | Yes |
| Performance benchmarks | State-of-the-art, industry-leading | No official comparable benchmark substantiates cross-vendor ranking. | Yes |


## Citation Audit
- Replace vague citations such as `github.blog`, `cursor.com`, `windsurf.com`, `anthropic.com`, `openai.com`, and community/forum/blog sources with direct official documentation, pricing, legal, trust, or regulator URLs.
- Treat vendor blogs as secondary context only unless they are official release notes and no stronger product documentation exists.
- Remove third-party analyst/legal-blog references from the evidence base for factual validation.
- Where trust-center artifacts are portal-gated, mark certification status as portal-gated/not publicly verified unless the certificate/report is directly accessible.


## Logical Consistency Review
- The document mixes product surfaces (IDE extension, desktop app, cloud agent, API, enterprise SaaS, government offering) as though they are interchangeable. Corrected wording scopes claims to product/surface/plan.
- The “all tools support full autonomy” conclusion conflicts with differences in approval modes, sandbox defaults, cloud/local execution, and enterprise policy controls.
- AU compliance sections incorrectly imply vendor feature availability can satisfy APRA/OAIC obligations; corrected wording states customer assessment is required.
- Performance conclusions are unsupported because no comparable benchmark or evaluation harness is supplied.


## Executive Summary Validation

| Recommendation | Supporting evidence | Missing evidence | Confidence Level |
| --- | --- | --- | --- |
| Use GitHub Copilot as default where GitHub-native governance, public-code matching, and Microsoft indemnity are primary requirements. | [G5](https://docs.github.com/en/copilot/concepts/context/content-exclusion); [G6](https://docs.github.com/copilot/using-github-copilot/finding-public-code-that-matches-github-copilot-suggestions); [G9](https://docs.github.com/en/copilot/concepts/billing/budgets-for-usage-based-billing); [G11](https://www.microsoft.com/en-us/licensing/products-licensing/microsoft-copilot-copyright-commitment) | Validate current Copilot trust-center FedRAMP/compliance scope and desired model routing/data-residency policies. | Medium |
| Use Cursor when teams prioritize VS Code-fork developer UX, cloud agents, Bugbot, and broad frontier-model access. | [C1](https://cursor.com/pricing); [C2](https://cursor.com/docs/models-and-pricing); [C3](https://cursor.com/docs/account/teams/sso) | Confirm enterprise privacy/ZDR terms, audit-log detail, and allowed model-provider routing in contract. | Medium |
| Use Windsurf/Devin Enterprise when VPC deployment and parallel autonomous agent operation are key requirements. | [W3](https://windsurf.com/enterprise); [W4](https://docs.windsurf.com/windsurf/cascade/worktrees); [W8](https://trust.cognition.ai/) | Confirm exact Windsurf vs Devin product scope, ACU pricing, on-prem/government applicability, and current certifications. | Medium |
| Use Claude Code where terminal/IDE/CI automation, hooks, worktrees, and Anthropic commercial controls fit the workflow. | [A1](https://www.anthropic.com/pricing); [A3](https://docs.anthropic.com/en/docs/claude-code/overview); [A4](https://docs.anthropic.com/en/docs/claude-code/common-workflows); [A5](https://docs.anthropic.com/en/docs/claude-code/github-actions); [A6](https://docs.anthropic.com/en/docs/claude-code/hooks-guide); [A7](https://docs.anthropic.com/en/docs/claude-code/legal-and-compliance) | Confirm enterprise retention/ZDR settings and whether use is Claude direct, API, Bedrock, or Vertex. | High |
| Use OpenAI Codex where CLI/IDE/cloud coding workflows, ChatGPT enterprise controls, and data residency options align with governance requirements. | [O1](https://openai.com/business/chatgpt-pricing/); [O2](https://developers.openai.com/codex/pricing); [O3](https://developers.openai.com/codex/cli); [O4](https://developers.openai.com/codex/ide); [O5](https://developers.openai.com/codex/cloud); [O6](https://openai.com/business-data/); [O8](https://developers.openai.com/api/docs/guides/your-data) | Confirm Codex credit model, cloud feature availability by plan, and current trust-portal compliance scope. | High |


## Final Review Checklist

| Requirement | Audit Result |
| --- | --- |
| Every factual claim has been validated. | Partially complete: claims are validated at claim-group/cell level; unverified claim groups are explicitly marked. |
| Every comparison uses official source data. | Corrected comparisons use official source data; unsupported original comparisons are removed or marked. |
| No unsupported recommendations remain. | Corrected recommendations include evidence, missing evidence, and confidence. |
| No vendor preference exists without evidence. | Star ratings and “leading option” labels are removed/replaced. |
| Pricing and feature information are current. | Pricing/features were checked against official pages available during this audit; contract-custom values remain marked as such. |
| DOCX and HTML outputs match the original structure. | Outputs preserve the Summary and Sections A-N structure, with corrected standardized tables. |
| All conclusions are evidence-driven. | Conclusions now cite official sources or are marked UNVERIFIED. |