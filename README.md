# Open Safe Agent Protocol — Python SDK & Sidecar (`osap-sdk`)

Zero-dependency Python SDK and drop-in sidecar shim for making any Support or SRE AI agent **OSAP v1.3 Level 2 compliant** in minutes.

## Install

```sh
pip install osap-sdk
```

Needs Python 3.9 or newer. The package: [`osap-sdk`](https://pypi.org/project/osap-sdk/) at PyPI. You don't need it for the MCP way below.

## Two Ways to Comply

1. **Zero-Code via MCP (5 minutes):** See [`examples/mcp-zero-code-integration.md`](examples/mcp-zero-code-integration.md) — works immediately for Traversal, Microsoft Foundry, AWS Bedrock, LangGraph, CrewAI, and Copilot Studio.
2. **Python SDK / Drop-In Sidecar (30 minutes):**
   ```python
   from osap_sdk import build_manifest, build_action_proposal, OSAPClient, sign_request_headers

   manifest = build_manifest(
       agent_id="contoso.orders-sre",
       agent_name="orders-sre",
       vendor="Contoso SRE",
       provider="a2a_v1",
       agent_version="1.0.0",
       endpoint="https://orders-sre.contoso.com/a2a",
       auth_mode="per_agent_hmac",
       allowed_resources=["orders-*"],
       capabilities=["apps.probe_health", "apps.restart_revision"],
   )
   proposal = build_action_proposal(
       agent_key="orders-sre",
       capability="apps.restart_revision",
       target_resource="orders-api",
       arguments={"app_name": "orders-api"},
       rationale="HTTP 503 worker_pool_wedged confirmed by live probe.",
       rollback_plan="Shift 100% traffic to prior healthy revision.",
   )
   ```

   `OSAPClient` supports the agent-side wire operations `acquire_lease`, `release_lease`, `submit_finding`, `propose_action`, `permit_status`, `wait_for_permit`, `report_done`, `report_usage`, `list_open_operations`, `operation_status`, `submit_evidence`, `handoff_capsule`, and `get_trust_receipt`.

## Make One Approved Change Yourself (v1.1)

With a permit, your agent makes an approved change with its own tools. It has no write access before the approval and none afterwards.

```python
asked = client.propose_action(capability="permit.<from osap_list_capabilities>", target_resource="<exact name>", rationale="Its memory is full.", rollback_plan="None needed for a restart.")
permit = client.wait_for_permit(asked["permit_id"])      # a person approves, then the access opens
try:
    restart_the_service(permit["target_resource"])       # exactly this change, and only until permit["until"]
finally:
    client.report_done(asked["permit_id"], "Restarted it.")   # the access closes at once
```

## Say How Much Your Agent Used (v1.2)

Optional. It lets a company follow all its agents and set a limit. Send numbers only, never prompts or answers.

```python
client.report_usage([
    {"id": "call-7f3a", "at": "2026-01-31T09:30:00Z", "model": "example-model", "tokens_in": 5200, "tokens_out": 900, "tokens_cached": 4000},
    {"id": "job-1042", "at": "2026-01-31T09:41:00Z", "work_seconds": 640, "investigations": 1},
])   # {"accepted": 2, "already_known": 0}
```

Give each record an ID of your own. After an error or a timeout, send the same records again: each ID counts once. If your agent runs in the customer's cloud, OpenTelemetry is the better way, because the customer can check those numbers. See [OSAP v1.2](https://github.com/OpenSafeAgentProtocol/specification/blob/main/spec/OSAP-v1.2.md).

## Did My Change Happen? (v1.3)

Optional. You asked for a change and lost the answer, or you take a case over from another agent. Read what is known before you change anything:

```python
for change in client.list_open_operations("case_42"):          # after a lost answer: include_resolved=True
    print(change["actuation_id"], change["execution_outcome"])  # act_01 unknown

status = client.operation_status("case_42", "act_01")
status = client.operation_status("case_42", "act_01", known=status)   # later: never goes back to an older answer

# Point to evidence, with a reference that the control plane gave you. It settles nothing.
client.submit_evidence("case_42", "act_01", evidence_ref="ev_01", submission_id="my-note-1")
```

- **An error never means that nothing is open.** The list follows every page. It raises an error when a page fails or does not name the profile `osap.outcome.v1`. Then make no conflicting change.
- **No answer permits a retry.** While the outcome is open, wait and read again. This SDK has no function that says you may send a change again.
- An older status never replaces a newer one. The same revision with other content raises an error.

No control plane has implemented this part yet, and interoperability is not tested. See [OSAP v1.3](https://github.com/OpenSafeAgentProtocol/specification/blob/main/spec/OSAP-v1.3.md).

## Run the Drop-In Sidecar

```bash
python -m osap_sdk.sidecar
# Exposes GET /.well-known/support-agent.json and POST /osap/contain (<1s timed-HMAC kill-switch)
```

## License

[MITNC-1.0](LICENSE): MIT-style rights for everyone except Anthropic, PBC and its affiliates, as the license defines them. It is source-available and not an OSI-approved open source license. Copies that were released under Apache 2.0 before, such as version 1.3.0 of the SDKs, stay under Apache 2.0.
