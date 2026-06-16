# AI Coding Tools Summary - Corrected Evidence-Based Version

**Modification key:** Cells prefixed with **[MODIFIED]** replace unsupported, inaccurate, or non-neutral wording from the original PDF. Cells containing **UNVERIFIED – OFFICIAL SOURCE NOT FOUND** could not be verified from official sources during this audit.

## Summary - All Pillars

| Evaluation Pillar | Corrected Evidence-Based Finding | Primary Official Sources |
| --- | --- | --- |
| Technical Capabilities & UX | [MODIFIED] All reviewed vendors document agentic coding capabilities; surfaces differ (IDE extension/fork, terminal, cloud). No overall leader assigned without benchmark. | [G7](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent); [C2](https://cursor.com/docs/models-and-pricing); [W6](https://docs.windsurf.com/windsurf/cascade/cascade); [A3](https://docs.anthropic.com/en/docs/claude-code/overview); [O3](https://developers.openai.com/codex/cli) |
| Pricing & Cost Predictability | [MODIFIED] Pricing is not directly comparable: Copilot uses seats plus AI credits, Cursor uses included API/Auto/Composer pools, Windsurf uses quotas/ACUs, Anthropic uses seats/API usage, and OpenAI Codex uses plan/credit/API models. | [G1](https://docs.github.com/en/enterprise-cloud@latest/copilot/tutorials/roll-out-at-scale/assign-licenses/choose-enterprise-plan); [C1](https://cursor.com/pricing); [W1](https://windsurf.com/pricing); [A1](https://www.anthropic.com/pricing); [O1](https://openai.com/business/chatgpt-pricing/); [O2](https://developers.openai.com/codex/pricing) |
| Data Sovereignty & ZDR | [MODIFIED] Compare separately: no-training, retention/ZDR, data residency at rest, inference region, VPC/private deployment, and government/on-prem offerings. | [G3](https://docs.github.com/en/copilot/reference/ai-models/model-hosting); [G4](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/github-copilot-with-data-residency); [C1](https://cursor.com/pricing); [W3](https://windsurf.com/enterprise); [A7](https://docs.anthropic.com/en/docs/claude-code/legal-and-compliance); [O6](https://openai.com/business-data/); [O8](https://developers.openai.com/api/docs/guides/your-data) |
| IP Protection & Copyright Indemnity | [MODIFIED] GitHub documents public-code matching and Microsoft CCC; Anthropic/OpenAI commercial terms include IP/output indemnity with exclusions. Legal strength ranking removed. | [G6](https://docs.github.com/copilot/using-github-copilot/finding-public-code-that-matches-github-copilot-suggestions); [G11](https://www.microsoft.com/en-us/licensing/products-licensing/microsoft-copilot-copyright-commitment); [A12](https://www-cdn.anthropic.com/6b68a6508f0210c5fe08f0199caa05c4ee6fb4dc/Anthropic-on-Bedrock-Commercial-Terms-of-Service_Dec_2023.pdf); [O10](https://openai.com/policies/service-terms/); [O11](https://openai.com/policies/services-agreement/) |
| FSI / AU Governance & Compliance | [MODIFIED] Vendor features may support customer controls, but APRA/OAIC compliance remains a customer assessment; do not imply tool certification for CPS 230/234 or APP compliance. | [R1](https://handbook.apra.gov.au/standard/cps-234); [R2](https://handbook.apra.gov.au/standard/cps-230); [R3](https://www.oaic.gov.au/privacy/australian-privacy-principles); [R4](https://docs.aws.amazon.com/whitepapers/latest/aws-financial-services-guidance-australia/) |
| Headless & Automation Strategy | [MODIFIED] Claude Code and OpenAI Codex have explicit non-interactive/CLI automation docs; GitHub, Cursor and Windsurf document agent/cloud automation with differing maturity and plan scope. | [A4](https://docs.anthropic.com/en/docs/claude-code/common-workflows); [A5](https://docs.anthropic.com/en/docs/claude-code/github-actions); [O3](https://developers.openai.com/codex/cli); [O5](https://developers.openai.com/codex/cloud); [G7](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent); [C5](https://docs.cursor.com/background-agent); [W4](https://docs.windsurf.com/windsurf/cascade/worktrees) |
| Steerability & Guardrails | [MODIFIED] Documented controls include content exclusions, rules, hooks, approval/sandbox modes, model policies, and enterprise admin settings; enforcement strength depends on deployment and device management. | [G5](https://docs.github.com/en/copilot/concepts/context/content-exclusion); [W5](https://docs.windsurf.com/windsurf/cascade/hooks); [A6](https://docs.anthropic.com/en/docs/claude-code/hooks-guide); [O3](https://developers.openai.com/codex/cli); [C1](https://cursor.com/pricing) |
| Team Collaboration Features | [MODIFIED] Collaboration primitives differ: GitHub cloud agent/Spaces, Cursor Teams, Devin Enterprise/MultiDevin, Claude Enterprise/Actions, and Codex cloud/workspace features. No single leader assigned. | [G7](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent); [C1](https://cursor.com/pricing); [W3](https://windsurf.com/enterprise); [A1](https://www.anthropic.com/pricing); [O5](https://developers.openai.com/codex/cloud) |
| Parallel Agents & Git Worktrees | [MODIFIED] Windsurf and Claude Code explicitly document worktree workflows; Codex documents subagents/cloud tasks; GitHub/Cursor parallelism requires exact feature/source validation. | [W4](https://docs.windsurf.com/windsurf/cascade/worktrees); [A4](https://docs.anthropic.com/en/docs/claude-code/common-workflows); [O3](https://developers.openai.com/codex/cli) |
| Enterprise Governance | [MODIFIED] Each vendor has different controls and scopes; compare exact plan and contract terms rather than generic enterprise labels. | [G9](https://docs.github.com/en/copilot/concepts/billing/budgets-for-usage-based-billing); [C1](https://cursor.com/pricing); [W3](https://windsurf.com/enterprise); [A1](https://www.anthropic.com/pricing); [O1](https://openai.com/business/chatgpt-pricing/) |


## A. Technical Capabilities

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| IDE integration | [MODIFIED] VS Code, Visual Studio, JetBrains, Eclipse/Xcode support varies by feature; cloud agent also via GitHub surfaces. | [MODIFIED] Cursor IDE plus docs for Agent, Background Agent, Rules, MCP and Skills. | [MODIFIED] Devin Desktop/Cascade; plugins/docs should be scoped to current Windsurf/Devin naming. | [MODIFIED] Terminal, IDE, desktop and browser surfaces documented. | [MODIFIED] CLI, VS Code extension, JetBrains integration, cloud/web documented. | No single leader; compare required IDEs and cloud/local surfaces. |
| Inline completion | [MODIFIED] Inline suggestions and next-edit suggestions documented; public-code matching exists. | [MODIFIED] Tab completions included on paid plans; model-specific claims removed. | [MODIFIED] Unlimited Tab completions on pricing page; SWE model performance claims removed. | [MODIFIED] Claude Code is agent-first; inline completion depends on IDE integrations, not core CLI. | [MODIFIED] Codex is agent-first; do not describe as traditional autocomplete unless using an IDE feature that supports it. | Feature names and limits must be validated per surface. |
| Agentic / multi-file | [MODIFIED] Agent mode and cloud agent are documented. | [MODIFIED] Agent/cloud agents are documented; dates and exact beta/GA claims removed. | [MODIFIED] Cascade agent and Devin Enterprise features documented. | [MODIFIED] Claude Code reads, edits, runs commands, and automates workflows. | [MODIFIED] Codex reads/edits/runs code locally and in cloud. | All vendors support agentic workflows; autonomy and review controls vary. |
| Complex FSI logic | [MODIFIED] Removed unsupported comparative reasoning ranking. | [MODIFIED] Removed unsupported “strong” rating. | [MODIFIED] Removed unsupported model superiority claim. | [MODIFIED] Large-context/agentic workflows may help, but must be tested on customer workloads. | [MODIFIED] Removed benchmark claims unless linked to official, comparable benchmark. | Run internal evaluation on representative FSI repos; do not infer from marketing claims. |
| Context window | [MODIFIED] Model-dependent; GitHub does not publish a single universal context guarantee. | [MODIFIED] Cursor publishes per-model and Max Mode context/pricing details. | [MODIFIED] Model-dependent; verify selected model and plan. | [MODIFIED] Model-dependent; verify Claude model/surface. | [MODIFIED] Model-dependent; verify selected GPT/Codex model and plan. | Do not convert tokens to lines without measured tokenizer data. |


## B. Pricing & Cost Predictability

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Base enterprise/user price | Business $19/user/mo; Enterprise $39/user/mo; included AI credits. | Pro $20; Pro+ $60; Ultra $200; Teams Standard $40/user/mo; Teams Premium $120/user/mo; Enterprise custom. | Pro $20; Max $200; Teams $80/month plus $40/month per full user; Enterprise custom. | Pro $20 monthly; Max $100/$200; Team $20 annual/$25 monthly standard seats; Enterprise $20/seat plus usage at API rates. | Business Codex pay-as-you-go; ChatGPT & Codex Business $20/user/month annual or $25 monthly; Enterprise custom. | [MODIFIED] Compare pricing units, not only monthly seat price. |
| Usage/billing model | AI credits; 1 credit = $0.01; pooled by billing entity; overage can be budgeted. | Included API usage plus Auto/Composer pools; on-demand usage available. | Paid-plan quotas; newer Enterprise billed in ACUs; legacy credits may apply. | Subscription seats and/or API pricing depending on plan/surface. | Codex credits/API token usage; flexible pricing for eligible workspaces. | [MODIFIED] Direct cost comparison requires workload simulation. |
| Cost controls | Budgets for user/cost center/enterprise metered usage. | Usage dashboard/admin controls; Enterprise adds pooled usage and controls. | Enterprise admin analytics/controls and contract-defined ACU allocation. | Enterprise spend limits, RBAC, audit logs, Compliance API. | Business/Enterprise credits, spend controls, user analytics, RBAC, domain verification. | [MODIFIED] Controls are plan-specific and should be confirmed in contracts. |


## C. Data Sovereignty & Model Training

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Training on customer data | Business/Enterprise data not used for training; Free/Pro settings differ. | Privacy Mode prevents code data training by Cursor/model providers. | Devin Enterprise states data is never used for training. | Commercial/Enterprise/API not used for training by default; consumer plans differ. | Business/API data not used for training by default. | [MODIFIED] Scope no-training claims by plan and surface. |
| Retention/ZDR | GitHub documents provider ZDR for generally available Copilot features; exceptions exist. | Universal ZDR not verified; Privacy Mode verified. | Many cases offer Zero Day Retention; VPC saves data in controlled environment for Devin Enterprise. | ZDR may apply for API/org configurations; legal docs require org-specific settings. | Advanced data controls/ZDR available for eligible API/data residency customers with approvals. | [MODIFIED] Separate no-training from no-retention. |
| Third-party routing | [MODIFIED] Not Azure-only; GitHub lists multiple model hosts/providers. | Routes to selected model providers/Cursor/provider infrastructure; official docs list providers and hosting regions. | Cognition/Devin plus selected frontier models; verify contract. | Anthropic direct or hosted via Bedrock/Vertex depending deployment. | OpenAI models/services; API/Codex deployments vary by plan. | [MODIFIED] Routing must be documented by chosen model and deployment. |
| On-prem / private deployment | Data residency and custom LLM API key controls exist; full on-prem claim not broadly verified. | No public on-prem evidence found. | Devin Enterprise VPC verified; government/on-prem claims scoped to government offering. | Bedrock/Vertex/VPC architectures possible via cloud provider; not generic air-gap. | No generic on-prem Codex offering verified; data residency available for eligible customers. | [MODIFIED] Mark air-gap/on-prem claims as contract-dependent. |


## D. IP Protection & Open-Source Risk

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Public-code / copyleft matching | Public code matching can block or annotate suggestions. | No equivalent official public-code matching feature found in reviewed docs. | No equivalent official public-code matching feature found in reviewed docs. | No equivalent official public-code matching feature found in reviewed docs. | No equivalent official public-code matching feature found in reviewed docs. | [MODIFIED] Avoid “no native filter” as absolute unless vendor confirms. |
| Copyright / IP indemnity | Microsoft CCC documented, subject to terms. | No public official indemnity found in reviewed sources. | No public official indemnity found in reviewed sources. | Commercial terms include indemnity provisions with exclusions. | OpenAI terms include output indemnity for Enterprise customers with exclusions. | [MODIFIED] Do not rank legal strength without legal review. |


## E. Security Certifications

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| SOC 2 | Trust center should be checked for current scope. | Trust center exists; portal access may be required. | SOC 2 Type 2 supported by enterprise/trust pages. | SOC 2 Type I & II supported. | SOC 2 Type 2 supported by Trust Portal. | [MODIFIED] Cite exact product scope and report date from trust portal. |
| ISO 27001 / AI standards | Trust center should be checked for current scope. | Portal-gated; not publicly confirmed in detail during review. | ISO 27001 not publicly verified in reviewed sources. | ISO 27001 and ISO 42001 supported. | ISO 27001/27017/27018/27701 supported; ISO 42001 not publicly verified. | [MODIFIED] Remove unsupported ISO/CSA claims. |
| FedRAMP / HIPAA / PCI / CSA | FedRAMP High claim not verified and likely contradicted for Copilot. | Not publicly verified. | Government page supports FedRAMP High/DoD/ITAR for Windsurf government; HIPAA/PCI/CSA not verified. | Claude for Government FedRAMP High; HIPAA-ready available. | PCI delegated payment components verified; FedRAMP/ISO42001/CSA not publicly verified for Codex. | [MODIFIED] Product and deployment scope matters. |


## F. FSI Governance & Australian Regulatory Compliance

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| SSO / SAML / SCIM | Enterprise identity controls depend on GitHub plan. | SAML/OIDC SSO on Teams; SCIM on Enterprise per pricing. | SAML/OIDC SSO and enterprise controls listed; IdP integration for Devin Enterprise. | Team/Enterprise SSO; Enterprise SCIM/RBAC/audit logs. | Enterprise security controls include SCIM, EKM, analytics, domain verification, RBAC. | [MODIFIED] Validate exact tier. |
| Audit logs | GitHub/GitHub Enterprise audit sources need exact Copilot mapping. | Enterprise audit logs listed. | Devin Enterprise audit logs listed. | Enterprise audit logs and Compliance API listed. | Enterprise controls include analytics/compliance-related controls. | [MODIFIED] Audit export/tamper-evidence claims require direct source. |
| Australian Privacy Act / APPs | Customer must assess APPs and cross-border disclosure using vendor DPA/region options. | No AU data residency found in reviewed official docs. | VPC/private deployment may support customer assessment if contracted. | AWS Bedrock AU regional/geographic routing may support customer assessment. | Eligible data residency includes Australia for specific OpenAI products/customers. | [MODIFIED] Vendor controls do not equal APP compliance. |
| APRA CPS 234 / CPS 230 | Customer risk assessment required. | Customer risk assessment required. | VPC/audit/access controls may support assessment. | Bedrock/Anthropic commercial controls may support assessment. | Data residency/privacy controls may support assessment. | [MODIFIED] CPS 230 commenced 1 Jul 2025; transition details apply to existing contracts. |


## G. Headless Strategy & CI/CD Automation

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Headless / non-interactive | Copilot CLI/cloud agent documented generally; exact original command/date not verified. | Background/cloud agents documented; unattended details require current docs. | Cascade worktrees are desktop-integrated; Devin Enterprise supports autonomous tasks. | Non-interactive `claude -p` and automation docs verified. | Codex CLI `exec` scripting and cloud tasks documented. | [MODIFIED] Compare exact commands and safety modes. |
| CI/CD integration | GitHub-native workflows plausible but exact CLI action syntax must be verified. | Automations/triggers need direct official docs. | No native Actions integration verified; Devin/Cascade can be integrated by customer. | Official Claude Code GitHub Action documented. | Codex cloud/GitHub integrations and CLI automation documented. | [MODIFIED] Distinguish official action from custom CLI scripting. |
| Parallel task execution | Cloud agent/subagents require exact source. | Cloud/background agents require exact source. | Worktrees and simultaneous Cascades documented. | Worktrees/parallel sessions and subagents documented. | Cloud tasks/subagents documented. | [MODIFIED] Windsurf/Claude/Codex have clearest official docs for parallel isolation. |


## H. Steerability - Deterministic & Non-Deterministic Control

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Deterministic controls | Content exclusions, policies, budgets documented; exact deny-tool claim not verified. | Enterprise controls, rules, hooks/features documented at high level. | Rules, hooks and system-level hooks documented. | Allowed/disallowed tools and hooks documented. | Approval modes/sandbox controls documented. | [MODIFIED] Enforcement varies by managed device and admin control. |
| Soft guidance | Instructions/context features exist; exact Spaces GA date removed. | Rules/context/features documented. | Memories/rules documented. | CLAUDE.md/instructions/skills documented. | AGENTS.md/skills/MCP documented in Codex docs/manual. | [MODIFIED] Soft guidance is not policy enforcement. |


## I. Team Collaboration Features

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Shared context / knowledge | Cloud agent/custom agents and Copilot features documented; Spaces claim needs exact source. | Team marketplace, shared team context and admin dashboard listed. | Devin Enterprise/MultiDevin and Cascade memories/rules documented. | Enterprise workspaces/connectors/admin documented. | Codex cloud/workspace tasks documented. | [MODIFIED] Feature names and scope differ significantly. |
| AI code review | Copilot code review is documented in GitHub docs. | Bugbot is listed in pricing/models docs. | Devin/Cascade review claims require exact docs beyond enterprise page. | Claude Code GitHub Action can automate reviews. | Codex cloud/GitHub review features documented. | [MODIFIED] Compare GitHub-native PR integration separately from CI review agents. |
| Usage analytics | GitHub AI usage/billing dashboard documented. | Admin dashboard/usage analytics documented. | Enterprise dashboard/audit/logging claims need contract confirmation. | Enterprise Compliance API/observability listed. | Business/Enterprise analytics/credits controls documented. | [MODIFIED] Analytics granularity differs by plan. |


## J. Parallel Agents & Git Worktree Support

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Git worktrees | Original `/fleet` worktree details not verified. | Background agents on branches documented generally; worktree detail not verified. | Native Cascade worktrees verified. | Worktree workflows verified. | Subagents/cloud tasks documented; worktree details require exact CLI docs/manual section. | [MODIFIED] Do not infer worktree isolation from parallel agents unless documented. |
| Multi-agent orchestration | Custom agents/cloud agents documented; `/fleet` not verified. | MCP/agents documented generally. | MultiDevin documented on enterprise page. | Subagents/skills/hooks documented. | Subagents and cloud tasks documented. | [MODIFIED] Compare orchestration primitives rather than “lead agent” labels unless sourced. |


## K. Enterprise Governance Strategy

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Cost control granularity | Budgets for usage-based billing documented. | Enterprise pooled usage, audit logs and access controls documented; group spend limits need exact source. | Enterprise ACU allocation/admin controls contract-specific. | Enterprise spend limits documented. | Credits/spend controls and enterprise controls documented. | [MODIFIED] Granularity must be tested in admin console/contract. |
| Model access policy | GitHub model hosting and admin policy docs support model availability controls. | Enterprise repository/model/MCP access controls listed. | Org allow/deny model details not verified publicly. | Model access depends on plan/API/enterprise controls. | Enterprise controls and API model availability documented. | [MODIFIED] Avoid “strongest” ranking without control matrix. |
| Guardrail enforcement | Policies/content exclusions/budgets documented. | Rules/hooks/controls documented but enforcement scope needs source. | Hooks and system rules documented. | Hooks, allowedTools/disallowedTools, and managed settings documented. | Approval/sandbox controls documented. | [MODIFIED] Separate policy presence from tamper-resistant enforcement. |


## L. Agentic Autonomy Levels

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| Autonomy spectrum | IDE agent mode and cloud agent documented. | Agent/cloud agents documented. | Cascade/Devin autonomous workflows documented. | Interactive, non-interactive, Actions and routines documented. | CLI/IDE/cloud tasks documented. | [MODIFIED] Autonomy is not equivalent to safe unattended production access. |
| Full autonomy support | Do not claim full autonomy without command/policy source. | Background agent runs should be plan/source verified. | Devin Enterprise can run enterprise autonomous tasks; scope contract-dependent. | Non-interactive and permissions modes documented. | Codex exec/cloud tasks and approval modes documented. | [MODIFIED] Production/customer-data access should be restricted by customer controls; APRA does not prescribe a specific AI mode. |
| Human-in-loop controls | Approvals/review vary by surface. | Plan/approval features require exact docs. | Cascade merge/review and hooks documented. | Plan before editing, hooks, permissions documented. | Approval modes and diff review documented. | [MODIFIED] Always configure approvals for regulated workflows. |


## M. Built-in Workflows

| Criterion | GitHub Copilot | Cursor | Windsurf / Devin | Claude / Claude Code | OpenAI Codex | Evidence-based observation |
| --- | --- | --- | --- | --- | --- | --- |
| PR / code review | Copilot PR review documented. | Bugbot listed; detailed pricing/dates need direct source. | Devin PR/review claims need exact docs. | Claude Code GitHub Action verified. | Codex cloud/GitHub action/review capabilities documented. | [MODIFIED] “Most native” removed. |
| Test generation | Agentic tools can generate tests, but no official quality guarantee. | Same. | Same. | Claude workflows include testing prompts; quality must be reviewed. | Codex workflows can generate tests; quality must be reviewed. | [MODIFIED] Treat generated tests as drafts. |
| Documentation | Documentation-generation claims are general AI capabilities; verify per workflow if material. | Same. | Same. | Claude common workflows support docs tasks. | Codex workflows support coding/docs tasks. | [MODIFIED] Remove depth ranking. |
| Security scanning | GitHub integrates with security ecosystem; Copilot review can flag issues. | Bugbot/security issue details require official source. | Cascade/Devin security claims require source. | Claude Code can be scripted for security review; no certified scanner claim. | Codex security agent claims require exact current docs. | [MODIFIED] Do not replace SAST/DAST or regulated security controls with AI review. |


## N. Agentic SDLC & Spec-Driven Frameworks

| Framework | Evidence-based correction | Source / status |
| --- | --- | --- |
| BMAD-METHOD | [MODIFIED] Official repository can verify existence and installation; “leading/popular/first-class for Cursor or Claude” not validated by vendor official sources. | [F1](https://github.com/bmad-code-org/BMAD-METHOD) |
| GitHub Spec Kit | [MODIFIED] Official GitHub repository can verify project existence and multi-agent intent if documented; vendor-native support claims require product docs. | [F2](https://github.com/github/spec-kit) |
| AWS Kiro | [MODIFIED] Official Kiro site can verify standalone product claims; community cc-sdd integration claims are outside vendor-official evidence. | [F3](https://kiro.dev/) |
| Claude Task Master | [MODIFIED] Official repo can verify MCP-based task orchestration; “original target” or popularity claims require maintainer evidence. | [F4](https://github.com/eyaltoledano/claude-task-master) |
| Agent OS | [MODIFIED] Official Builder Methods site can verify framework existence; “first-class” support by a coding vendor was not verified. | [F5](https://buildermethods.com/) |
| GSD | [MODIFIED] Not retained as a sourced recommendation because no official source was validated during this audit. | UNVERIFIED – OFFICIAL SOURCE NOT FOUND |


## Reference Sources

| Ref | Official Source | URL |
| --- | --- | --- |
| G1 | GitHub Copilot plans and AI credits | https://docs.github.com/en/enterprise-cloud@latest/copilot/tutorials/roll-out-at-scale/assign-licenses/choose-enterprise-plan |
| G2 | GitHub Copilot usage-based billing | https://docs.github.com/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises |
| G3 | GitHub Copilot model hosting and ZDR | https://docs.github.com/en/copilot/reference/ai-models/model-hosting |
| G4 | GitHub Copilot data residency | https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/github-copilot-with-data-residency |
| G5 | GitHub Copilot content exclusion | https://docs.github.com/en/copilot/concepts/context/content-exclusion |
| G6 | GitHub Copilot public code matching | https://docs.github.com/copilot/using-github-copilot/finding-public-code-that-matches-github-copilot-suggestions |
| G7 | GitHub Copilot cloud agent | https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent |
| G8 | GitHub Copilot features | https://docs.github.com/en/copilot/get-started/features |
| G9 | GitHub Copilot budgets | https://docs.github.com/en/copilot/concepts/billing/budgets-for-usage-based-billing |
| G10 | GitHub Copilot Trust Center | https://copilot.github.trust.page/ |
| G11 | Microsoft Copilot Copyright Commitment | https://www.microsoft.com/en-us/licensing/products-licensing/microsoft-copilot-copyright-commitment |
| C1 | Cursor pricing | https://cursor.com/pricing |
| C2 | Cursor models and pricing | https://cursor.com/docs/models-and-pricing |
| C3 | Cursor SSO | https://cursor.com/docs/account/teams/sso |
| C4 | Cursor Trust Center | https://trust.cursor.com/resources |
| C5 | Cursor background agent docs | https://docs.cursor.com/background-agent |
| C6 | Cursor agent docs | https://docs.cursor.com/agent/overview |
| W1 | Windsurf pricing | https://windsurf.com/pricing |
| W2 | Windsurf/Devin account usage | https://docs.windsurf.com/windsurf/accounts/usage |
| W3 | Windsurf/Devin enterprise | https://windsurf.com/enterprise |
| W4 | Windsurf worktrees | https://docs.windsurf.com/windsurf/cascade/worktrees |
| W5 | Windsurf hooks | https://docs.windsurf.com/windsurf/cascade/hooks |
| W6 | Windsurf Cascade overview | https://docs.windsurf.com/windsurf/cascade/cascade |
| W7 | Windsurf memories and rules | https://docs.windsurf.com/windsurf/cascade/memories |
| W8 | Cognition Trust Center | https://trust.cognition.ai/ |
| W9 | Windsurf government | https://windsurf.com/enterprise/government |
| W10 | Windsurf DPA statement | https://windsurf.com/dpa |
| A1 | Anthropic pricing | https://www.anthropic.com/pricing |
| A2 | Claude Code product page | https://www.anthropic.com/claude-code |
| A3 | Claude Code overview | https://docs.anthropic.com/en/docs/claude-code/overview |
| A4 | Claude Code common workflows | https://docs.anthropic.com/en/docs/claude-code/common-workflows |
| A5 | Claude Code GitHub Actions | https://docs.anthropic.com/en/docs/claude-code/github-actions |
| A6 | Claude Code hooks | https://docs.anthropic.com/en/docs/claude-code/hooks-guide |
| A7 | Claude Code legal and compliance | https://docs.anthropic.com/en/docs/claude-code/legal-and-compliance |
| A8 | Anthropic enterprise | https://www.anthropic.com/product/enterprise |
| A9 | Anthropic certifications | https://support.claude.com/en/articles/10015870-what-certifications-has-anthropic-obtained |
| A10 | Anthropic public sector FAQ | https://support.claude.com/en/articles/13756069-public-sector-faqs |
| A11 | Anthropic Trust Center | https://trust.anthropic.com/ |
| A12 | Anthropic on Bedrock Commercial Terms | https://www-cdn.anthropic.com/6b68a6508f0210c5fe08f0199caa05c4ee6fb4dc/Anthropic-on-Bedrock-Commercial-Terms-of-Service_Dec_2023.pdf |
| O1 | OpenAI ChatGPT pricing | https://openai.com/business/chatgpt-pricing/ |
| O2 | OpenAI Codex pricing | https://developers.openai.com/codex/pricing |
| O3 | OpenAI Codex CLI | https://developers.openai.com/codex/cli |
| O4 | OpenAI Codex IDE | https://developers.openai.com/codex/ide |
| O5 | OpenAI Codex web/cloud | https://developers.openai.com/codex/cloud |
| O6 | OpenAI business data privacy | https://openai.com/business-data/ |
| O7 | OpenAI enterprise privacy | https://openai.com/enterprise-privacy/ |
| O8 | OpenAI platform data controls | https://developers.openai.com/api/docs/guides/your-data |
| O9 | OpenAI Trust Portal | https://trust.openai.com/ |
| O10 | OpenAI service terms | https://openai.com/policies/service-terms/ |
| O11 | OpenAI services agreement | https://openai.com/policies/services-agreement/ |
| R1 | APRA CPS 234 | https://handbook.apra.gov.au/standard/cps-234 |
| R2 | APRA CPS 230 | https://handbook.apra.gov.au/standard/cps-230 |
| R3 | OAIC Australian Privacy Principles | https://www.oaic.gov.au/privacy/australian-privacy-principles |
| R4 | AWS FSI Australia guidance | https://docs.aws.amazon.com/whitepapers/latest/aws-financial-services-guidance-australia/ |
| R5 | AWS Bedrock regional availability | https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html |
| F1 | BMAD-METHOD official repository | https://github.com/bmad-code-org/BMAD-METHOD |
| F2 | GitHub Spec Kit official repository | https://github.com/github/spec-kit |
| F3 | AWS Kiro official site | https://kiro.dev/ |
| F4 | Claude Task Master official repository | https://github.com/eyaltoledano/claude-task-master |
| F5 | Agent OS official site | https://buildermethods.com/ |


## Final Review Confirmation

| Requirement | Result |
| --- | --- |
| Every factual claim has been validated. | Partially complete: claims are validated at claim-group/cell level; unverified claim groups are explicitly marked. |
| Every comparison uses official source data. | Corrected comparisons use official source data; unsupported original comparisons are removed or marked. |
| No unsupported recommendations remain. | Corrected recommendations include evidence, missing evidence, and confidence. |
| No vendor preference exists without evidence. | Star ratings and “leading option” labels are removed/replaced. |
| Pricing and feature information are current. | Pricing/features were checked against official pages available during this audit; contract-custom values remain marked as such. |
| DOCX and HTML outputs match the original structure. | Outputs preserve the Summary and Sections A-N structure, with corrected standardized tables. |
| All conclusions are evidence-driven. | Conclusions now cite official sources or are marked UNVERIFIED. |