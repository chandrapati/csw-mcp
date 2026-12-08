# Current capabilities

[![Live test](https://img.shields.io/badge/live%20test-7%20Dec%202026-059669)](.)
[![SaaS tenant](https://img.shields.io/badge/tenant-Secure%20Workload%20SaaS-00bceb)](.)

Latest run: **7 Dec 2026** on `https://acme.tetrationcloud.com`. All 27 tools returned without raising. Sign-in succeeded against a 67-agent tenant.

`find_workloads_by_package` reads `GET /openapi/v1/workload/{uuid}/packages` and was first confirmed on 22 Oct 2026. Inventory search dimensions on this tenant do not include a package field, so the UI label `Package Info` is not an OpenAPI search dimension here.

On the 7 Dec run, `get_workload_cves` and `get_workload_packages` returned HTTP 500 from the cluster for the ISE-managed sensor the script picked. The server surfaced that as a structured error rather than raising. Both tools return data on sensors that report package and CVE inventory, which is how `find_workloads_by_package` found matches across 36 of the 67 agents on the same run.

| | Feature | What you get | Try this |
|---|---|---|---|
| ✅ | `list_scopes` | The full scope tree | “Show me the scope tree.” |
| ✅ | `list_sensors` | Every reporting agent: hostname, platform, addresses | “List the agents on this cluster.” |
| ✅ | `list_workspaces` | Application workspaces used for policy | “What workspaces are defined?” |
| ✅ | `search_inventory` | Inventory matches by IP or another field | “Find the workload for this IP.” |
| ✅ | `get_workload` | One workload record for an address that exists | “Show me the workload at this IP.” |
| ✅ | `list_forensic_profiles` | Configured forensic profiles, including built-in profiles | “Which forensic profiles are on this cluster?” |
| ✅ | `summarize_cluster_posture` | Agent count, scope count, and how many agents are enforcing | “How many agents are enforcing?” |
| ✅ | `get_workspace_policies` | Absolute and default policies for one workspace | “Show the policies in this workspace.” |
| ✅ | `search_flows` | Recent flow records for a scope | “Show recent flows in the root scope.” |
| ✅ | `get_conversations` | ADM conversations for one workspace | “Show the conversations for this workspace.” |
| ✅ | `top_risky_flows` | Risky ports that have recent flow activity | “Which risky ports have recent traffic?” |
| ✅ | `list_forensic_rules` | Forensic detection rules, including MITRE ids in the name | “Which forensic rules are configured?” |
| ✅ | `list_forensic_intents` | Which profile is bound to which agent group | “Which forensic profile applies where?” |
| ✅ | `summarize_flows` | Policy verdicts, busiest ports, and process names in a sample | “Summarize recent flows.” |
| ✅ | `long_lived_processes` | Processes that keep appearing across daily samples | “Which processes stay up across days?” |
| ✅ | `audit_risky_policy_ports` | ALLOW policies that open a risky port | “Which policies allow RDP or SMB?” |
| ✅ | `csw://cluster/info` | Confirmation the server is configured and the tenant answers | “Is csw-mcp connected?” |
| ✅ | `list_inventory_filters` | Inventory filters | “List the inventory filters.” |
| ✅ | `list_connectors` | Connectors for the root scope. The call must send `root_scope_id`. | “Which connectors are configured?” |
| ✅ | `list_orchestrators` | Orchestrator name, type, and status. Cloud keys, tokens, secrets, and certificates are dropped before the result is returned. | “Which orchestrators are on this cluster?” |
| ✅ | `secure_connector_status` | `{active: true/false}` for the root scope. The token route is not called. | “Is the Secure Connector up?” |
| ✅ | `list_agent_config_profiles` | Agent configuration profiles | “Which agent config profiles exist?” |
| ✅ | `list_roles` | Role catalog. The user directory is not exposed. | “Which roles are defined?” |
| ✅ | `find_workloads_by_package` | Workloads whose package list has an exact name, with an optional version substring. A match is inventory, not exploitability, and the tool does not create policy. The package-search example comes from Tim Roth’s video [Discover and Segment PHP servers with Cisco Secure Workload](https://youtu.be/OSnb8eNuJHE). | “Which workloads report package php version 8.1.29?” |

A feature is added here after a live call returns HTTP 200 and a result you can put on screen. Update the date when the next run confirms the list.
