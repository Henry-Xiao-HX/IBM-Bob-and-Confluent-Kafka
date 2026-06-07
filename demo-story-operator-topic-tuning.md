# Demo Story 1: Platform Operator Tunes a Kafka Topic with IBM Bob

## Persona
Platform operator / Kafka administrator responsible for keeping the Confluent environment healthy, cost-efficient, and aligned with retention requirements.

## Goal
Show how IBM Bob helps an operator inspect the Confluent estate, identify a relevant topic, review its configuration, and safely update topic settings using only OAuth-eligible tools.

## OAuth-Eligible Tools Used
- `list-environments`
- `list-clusters`
- `list-topics`
- `get-topic-config`
- `alter-topic-config`

## Why this story works
This story demonstrates a practical operator workflow with both read and write actions. It is easy to follow, grounded in real cluster resources, and shows Bob as an operational copilot rather than just a chatbot.

## Environment Context for the Demo
- Environment: `<YOUR_ENVIRONMENT_ID>` (e.g., `env-xxxxx`)
- Cluster: `<YOUR_CLUSTER_ID>` (e.g., `lkc-xxxxx`)
- Candidate topics: `clickstream`, `bookings`, `reviews`

## Demo Narrative
The operator wants to review a topic that may need longer retention for troubleshooting, replay, or audit purposes. IBM Bob discovers the environment and cluster, lists available topics, inspects the current topic configuration, and then updates retention settings on a selected topic.

A good candidate is `clickstream`, because operators can easily explain why clickstream data may need to be retained longer for debugging customer journey issues.

## Demo Prompt Sequence
Use these prompts live during the demo.

1. **Discover the environment**
   - “List my Confluent environments.”

2. **Find the Kafka cluster**
   - "Show me the Kafka clusters in environment `<YOUR_ENVIRONMENT_ID>`."

3. **Inspect available topics**
   - "List the Kafka topics in cluster `<YOUR_CLUSTER_ID>` for environment `<YOUR_ENVIRONMENT_ID>`."
   - “Which topic looks like a good candidate for longer retention if I want to troubleshoot customer behavior?”

4. **Review current topic configuration**
   - "Get the configuration for topic `clickstream` in cluster `<YOUR_CLUSTER_ID>` and environment `<YOUR_ENVIRONMENT_ID>`."
   - “Summarize the retention-related settings in plain English.”

5. **Make a controlled configuration change**
   - “Update topic `clickstream` to retain data for 7 days.”
   - “Use the Kafka REST topic config tool and show me exactly what changed.”

6. **Confirm the outcome**
   - “Summarize the before-and-after configuration for `clickstream`.”
   - “Explain why this change helps operations without changing producers or consumers.”
   - "I need to escalate this to update retention, help me draft my reasoning/logic"

## Expected Tool Flow
1. `list-environments`
2. `list-clusters`
3. `list-topics`
4. `get-topic-config`
5. `alter-topic-config`

## Expected Outcome
- Bob identifies the correct environment and cluster.
- Bob lists topics and helps choose a relevant one.
- Bob retrieves the current topic configuration.
- Bob updates a retention-related setting.
- Bob explains the operational impact in business-friendly language.

## Demo Value
This story shows:
- cross-tool reasoning
- safe operational changes
- clear mapping from user intent to Kafka administration
- a realistic platform engineering persona

## Presenter Notes
- Keep the explanation focused on operational efficiency and governance.
- Emphasize that only OAuth-eligible tools are used.
- Avoid non-OAuth categories such as Connect, Flink, Metrics, Catalog, and Tags.
- If you want a safer live demo, you can describe the intended config change first, then execute it after confirmation.

## Optional Closing Line
“IBM Bob is not just surfacing Kafka metadata — it is helping operators understand the environment, make targeted changes, and explain the impact in one workflow.”