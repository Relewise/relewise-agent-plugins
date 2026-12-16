---
name: relewise-triggers
metadata:
  relewise-execution-skill: relewise-agent-gateway
description: Inspect Relewise Trigger configurations and execution logs. Use to check criteria and enablement, find when a Trigger fired, or investigate a failed webhook delivery.
---

# Relewise Triggers

Before any Agent Gateway call, activate and follow the installed `relewise-agent-gateway` skill from this plugin. Pass it the selected REST operation ID and/or MCP tool plus validated parameters; do not resolve the CLI, choose a transport, or handle authentication in this domain skill. Discover and validate the intended Dataset before making a Triggers call. These operations are read-only and never evaluate a Trigger or send a webhook.

## Investigate executions

1. If the user supplies a Log ID, look it up directly in the selected Dataset. A null log means that execution was not found there.
2. To find executions, list logs for an inclusive UTC date range. Resolve a named Trigger to its Configuration ID before filtering. Omit the filter for all Triggers.
3. Results are newest first. Keep the dates and configuration filter fixed. Use `nextCursor` as `beforeLogId` for older results or `previousCursor` as `afterLogId` for newer ones. Use one direction at a time and stop at a null cursor.
4. Report the Dataset, dates searched, any remaining pages, and the relevant Log IDs, Configuration IDs, UTC start times, outcomes and available HTTP statuses. For failures, retrieve the individual log and use only its redacted `errorMessage` when present.

An HTTP 2xx response indicates success. An unfinished execution has no recorded finish time. A missing HTTP status means no response was recorded. Avoid guessing the cause or inferring that a Trigger never ran from an empty page, unavailable logs or current settings. Never request payloads, webhook URLs, raw exceptions or credentials, retry delivery, or change configuration during an investigation.

## Inspect configurations

1. List configurations with bounded pagination. Record the Dataset-wide `globallyEnabled` value before interpreting any individual configuration.
2. When the intended configuration is ambiguous, identify it by name, type, group, and ID rather than guessing.
3. Retrieve the selected configuration by ID to inspect its complete typed criteria and user conditions.
4. Inspect unfamiliar operations with `schema` before calling them.

A Trigger can run only when Dataset-wide evaluation and the individual configuration are both enabled. Distinguish the human-readable `within` value from `withinMinutes`; neither should be described as an inactivity delay unless the type-specific configuration says so.

## Interpret configuration

Use the `type` discriminator to interpret the matching type-specific configuration. Parse fields ending in `Json` only when their contents are needed, preserve Relewise `$type` metadata, and do not invent omitted conditions or delivery behavior. Delivery settings and credentials are intentionally unavailable through these operations.

State the Dataset, configuration name, type, ID, enabled state, evaluation window, and relevant criteria. Separate observed configuration from conclusions about whether or when the Trigger has executed.
