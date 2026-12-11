# Enterprise security assessment toolbelt

Research only — 11 December 2026. No implementation, deployment or scanning. Intended for authorised read-only enterprise assessment. Preserve upstream and prefer supported extensions.

## Prowler source review
SDK 5.56.0, Apache-2.0, Python 3.10–3.13. Repository guide claims 1,100+ checks and 85+ frameworks. Static sample review only, no runtime evaluation.

- [SDK guide](../prowler/AGENTS.md): provider, service collector, singleton client, check and JSON metadata separation.
- [Provider abstraction](../prowler/providers/common/provider.py): global provider state; test isolation before concurrent tenant assessment.
- [AWS provider](../prowler/providers/aws/aws_provider.py): credential/session, scope, region and organisation configuration.
- [S3 collector](../prowler/providers/aws/services/s3/s3_service.py): enumerates resources and gathers attributes in threaded calls; some exceptions logged without a resource being added. [Public access check](../prowler/providers/aws/services/s3/s3_bucket_public_access/s3_bucket_public_access.py) can omit per-bucket findings when block configuration is absent; account-level pass is a separate path. Absence of findings is not proof of coverage; verify semantics across providers.
- [Check engine](../prowler/lib/check/check.py): dynamic imports, selection and legacy custom folder loading. Prefer external packages to copying code into installed SDK.
- [Registry extension specification](../skills/prowler-registry-artifact/SKILL.md): entry points `prowler.checks.{provider}`, `prowler.providers`, `prowler.compliance`, `prowler.compliance.universal`. Built-in IDs win collisions. External wheels can extend checks and providers without modifying upstream.
- [MCP server](../mcp_server/prowler_mcp_server/server.py): FastMCP; separate app, hub and docs namespaces; stateless HTTP; error masking on parent and child servers. Verify credentials, actual permission enforcement and data handling separately. MCP is an interface, not proof of autonomous investigative capability.

## Reference catalogue
| Reference | Research purpose |
|---|---|
| [Prowler upstream](https://github.com/prowler-cloud/prowler) | Deterministic assessment |
| [Cartography](https://github.com/cartography-cncf/cartography) | Infrastructure and trust relationship graph |
| [BloodHound](https://github.com/SpecterOps/BloodHound) | Effective identity privileges; examine OpenGraph separately |
| [Open Security Benchmark](https://arxiv.org/abs/2607.27288) | Autonomous enterprise defence research; verify paper and artefacts |
| [Denali](https://github.com/transilienceai/denali) | Candidate AI inventory; maturity and licence unverified |
| [Buttercup](https://trailofbits.com/buttercup/) | Cyber reasoning systems, software-focused |
| [NIST OSCAL](https://csrc.nist.gov/Projects/open-security-controls-assessment-language) | Evidence and assessment representation |
| FungAI | Exact project identity unresolved; do not substitute Fungi without confirmation |

References are pointers, not archived copies or independently audited dependencies.

## Future research questions
1. How are collection scope, permission denial, partial discovery, missing resources and unknown states represented?
2. Can observations, provenance and coverage be retained independently of findings?
3. Which graph connectors and agentic components already exist, and which are commercial?
4. What is the minimum read-only permission set and data residency impact?
5. Can deterministic evidence collection support iterative, bounded investigation and explicit uncertainty?
6. How can assessment results be linked to business impact and control coverage?
7. Evaluate only in an isolated synthetic estate before client use; keep credentials, client evidence and findings out of this public fork.

No new framework, infrastructure, agent or product is proposed for implementation at this stage.
