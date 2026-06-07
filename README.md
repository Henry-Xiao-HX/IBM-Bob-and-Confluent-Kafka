# IBM Bob + Confluent Kafka Demo Environment

Technical setup repository for IBM Bob integration with Confluent Cloud using OAuth authentication.

## Purpose

This repository enables **tech sellers** to quickly configure demo environments showcasing IBM Bob's capabilities with Confluent Kafka. It provides configuration templates, OAuth-eligible tool documentation, and two complete demo storylines.

## Authentication

**OAuth Authentication** is used for all Confluent Cloud operations. The MCP Confluent server connects using OAuth-eligible tools only—REST-based categories (Connect, Tableflow, Flink, Metrics, Catalog & Tags) requiring `type: direct` are not supported in this configuration.

### OAuth-Eligible Tools

| Category | Tools | Notes |
|----------|-------|-------|
| **Kafka (native)** | `list-topics`, `create-topics`, `delete-topics`, `produce-message`, `consume-messages` | Pass `cluster_id` + `environment_id` as arguments. Schema Registry serialization works for AVRO and JSON; PROTOBUF is broken (issue #127). |
| **Kafka REST** | `get-topic-config`, `alter-topic-config` | Pass `clusterId` + `environmentId` as arguments. |
| **Schema Registry** | `list-schemas`, `delete-schema` | Pass `environment_id`; SR cluster/endpoint auto-resolved. |
| **Organizations & Clusters** | `list-organizations`, `list-environments`, `read-environment`, `list-clusters` | — |
| **Billing** | `list-billing-costs` | — |

## Prerequisites
- Confluent Cloud account with OAuth credentials. 
- **IBM Account** required to reserve environment: [Confluent Level 3 TechZone](https://techzone.ibm.com/collection/confluent-level3/environments)

## Configuration

### Step 1: Set up Confluent OAuth Configuration

1. Copy and rename the OAuth configuration template:
   ```bash
   cp oauth_config.yaml config.yaml
   ```
   
   **Purpose:** `config.yaml` defines the Confluent Cloud OAuth connection settings for the MCP server. OAuth authentication eliminates the need for API key provisioning—authentication happens via browser sign-in using PKCE flow.

2. (Optional) Customize server settings in `config.yaml` if needed (transport, logging, HTTP endpoints)

### Step 2: Set up Bob MCP Configuration

1. Copy and rename the MCP server configuration:
   ```bash
   cp .bob/example_mcp.json .bob/mcp.json
   ```

2. Update the config file path in `.bob/mcp.json`:
   ```json
   "args": [
     "-y",
     "@confluentinc/mcp-confluent",
     "--config",
     "/absolute/path/to/your/config.yaml"
   ]
   ```
   
   **Purpose:** `mcp.json` tells IBM Bob how to launch the Confluent MCP server and which tools to auto-approve. This file configures the MCP server command, arguments, and pre-approved tool list for seamless demo execution.

## Demo Storylines

### Story 1: Platform Operator Topic Tuning
**Persona:** Platform operator / Kafka administrator  
**Goal:** Inspect Confluent estate, review topic configuration, and safely update retention settings

**Tools Used:**
- `list-environments`, `list-clusters`, `list-topics`
- `get-topic-config`, `alter-topic-config`

**Value:** Demonstrates cross-tool reasoning, safe operational changes, and clear mapping from user intent to Kafka administration.

[Full demo script →](demo-story-operator-topic-tuning.md)

### Story 2: Data Governance Schema Tracing
**Persona:** Data steward / analytics engineer  
**Goal:** Trace relationships between Kafka topics and Schema Registry subjects, understand event schema evolution

**Tools Used:**
- `list-environments`, `list-clusters`, `list-topics`
- `list-schemas`

**Value:** Shows schema awareness, topic-to-schema mapping, and governance-friendly explanations for downstream consumers and AI applications.

[Full demo script →](demo-story-data-governance-schema-tracing.md)

## Repository Structure

```
.
├── config.yaml                                    # Your Confluent credentials (gitignored)
├── oauth_config.yaml                              # Configuration template
├── demo-story-operator-topic-tuning.md           # Demo 1: Operator workflow
├── demo-story-data-governance-schema-tracing.md  # Demo 2: Governance workflow
└── .bob/                                          # Bob MCP configuration
```

## Quick Start

1. Reserve Confluent environment from TechZone
2. Clone this repository
3. Generate and configure `config.yaml` with your credentials
4. Launch MCP Confluent server:
   ```bash
   npx -y @confluentinc/mcp-confluent --config config.yaml
   ```
5. Follow demo storyline prompts in IBM Bob

## Security Notes

- Never commit `config.yaml` or `.env` files containing credentials
- Use environment variable interpolation for sensitive values
- OAuth API keys should have least-privilege scopes
- Review `.gitignore` before committing changes

## Troubleshooting

### Node.js Version Incompatibility

If you encounter errors related to Node.js version compatibility when connecting the MCP server:

1. Clear the npx cache:
   ```bash
   rm -rf ~/.npm/_npx/*
   ```
   
   Or for a specific package hash:
   ```bash
   rm -rf ~/.npm/_npx/<package-hash>
   ```

2. Reconnect the MCP server in IBM Bob (restart the Bob session or reload the MCP configuration)

3. If issues persist, verify you're using a compatible Node.js version (LTS recommended)

## Support

For issues with:
- **Confluent MCP Server:** [GitHub Issues](https://github.com/confluentinc/mcp-confluent)
- **TechZone Reservations:** [IBM TechZone Support](https://techzone.ibm.com/help)
- **IBM Bob:** Contact your IBM technical team

## Known Limitations

- REST-only tool categories (Connect, Flink, Tableflow, Metrics, Catalog & Tags) require `type: direct` and are not OAuth-eligible