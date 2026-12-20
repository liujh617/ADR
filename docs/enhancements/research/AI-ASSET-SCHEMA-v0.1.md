# AI Asset Schema v0.1
Status: proposed research specification; not an upstream ADR contract.

## Scope
Asset-centric discovery, inventory, audit, assessment and control. Start with endpoint Agent, MCP client/server, tool, skill and model endpoint. Preserve upstream ADR schemas; use an adapter rather than changing upstream contracts. No production implementation in this phase.

## Entity model
An asset is a persistent logical or physical entity with independent governance value. A session, request, tool call or observation is an event, not an asset. Credentials are references only, never secret values.
Types: agent, ai_application, mcp_client, mcp_server, tool, skill, model, model_endpoint, gateway, workflow, identity, credential_ref, data_source, configuration, host.
Separate logical product/package, installation, configured service and running instance using typed identity scope and relationships. A configured remote endpoint is not proof of a running server.

## Core records
| Record | Required fields |
|---|---|
| Asset | asset_id, tenant_id, type, identity_scope, identity_key, display_name, first_seen, last_seen, lifecycle_state, schema_version |
| Evidence | evidence_id, tenant_id, source_type, collector_id, observed_at, subject_ref, claim, confidence_band, provenance, redaction_state |
| Relationship | relationship_id, tenant_id, source_asset_id, target_asset_id, type, first_seen, last_seen, evidence_ids, confidence_band |
| Event | event_id, tenant_id, observed_at, event_type, source_id, actor_asset_id (nullable), target_asset_id (nullable), session_ref (nullable), evidence_ids, outcome |
| Risk | risk_id, tenant_id, asset_id, rule_id, severity, status, evidence_ids, first_seen, last_seen |
| Policy | policy_id, tenant_id, version, selector, action, priority, enabled |
| Coverage | collector_id, scope, observed_at, status, reason |

Optional attributes are typed per asset kind. Unknown values remain unknown. UTC timestamps; schema version on serialized records. Events can exist without resolved asset identity and be linked later without rewriting raw evidence.

## Identity and lifecycle
Use opaque stable asset IDs with tenant-scoped typed identity keys. Normalize only according to the relevant identity scheme; never merge by display name alone. Preserve aliases and merge history. Local installations require host/user scope; runtime process identity requires host, PID and start time. Remote MCP endpoint identity requires normalized endpoint and relevant tenant/auth scope; strip secrets from URLs and retain meaningful non-secret routing distinctions. Package identity and deployment identity are distinct. Tool identity is scoped to server and tool name/version where available.
Lifecycle: declared, observed, active, inactive, retired, unknown. Record configuration presence, runtime presence and actual invocation separately as evidence-backed facts. Missing observations are not proof of removal; use coverage and explicit expiry rules.
Confidence: confirmed, supported, suspected, unknown; evidence provenance and independence matter. No arbitrary additive scores in v0.1.

## Relationships
uses, installed_on, instance_of, configured_by, connects_to, exposes, invokes, authenticates_with, accesses, owned_by, depends_on. Direction and allowed endpoint types must be validated. Distinguish declared relationships from observed relationships. Time-bound runtime edges; never infer data access solely from tool availability.

## MCP example
A local OpenCode installation declares a remote MCP endpoint. Record agent installation, MCP client and configured endpoint, with configured_by/connects_to declaration evidence. A successful observed MCP initialize can support protocol identity and active connection; tools/list establishes advertised tools; tools/call records attempted invocation, and response records outcome. Neither declaration nor advertised capability proves successful execution or data access.

## Security and governance
Read-only discovery by default. No discovered binary execution, credential capture or raw prompt collection by default. Bounded scanning, redaction, tenant isolation, least privilege and retention controls. Preserve unknown and partial coverage. Policy decisions (allow/audit/deny/approval) are separate from enforcement outcomes; deny only where a verified enforcement point exists. No claims of universal MCP visibility under TLS or stdio.

## Storage and validation
Prototype SQLite with assets, evidence, relationships, events, risks, policies, coverage and evidence-link tables; foreign keys, tenant-scoped uniqueness, indexed timestamps and identity keys. No graph database required. JSON export and schema validation. Reuse ADR Discovery and Sensor via mapping adapters after checking actual contracts.
Acceptance fixtures: same-name unrelated agents remain distinct; two clients share a verified remote endpoint without merging their installations; two auth scopes remain distinct; configured-only MCP does not become active; tool listing is not invocation; failed calls do not become successful access; unknown actor event is retained; secrets redacted; incomplete scan does not retire assets; duplicate evidence is idempotent.
Metrics: per-type precision/recall on labeled fixtures, merge/split errors, attribution coverage, scan latency and adapter effort. No targets or measured results yet.

## Phase 1 deliverables
Review this specification, map existing ADR records, create synthetic fixtures and machine-readable JSON Schema, then implement minimal SQLite inventory and query prototype after owner approval. Windows compatibility work remains documented and is limited to required collectors. No upstream PR or production code changes in this task.
