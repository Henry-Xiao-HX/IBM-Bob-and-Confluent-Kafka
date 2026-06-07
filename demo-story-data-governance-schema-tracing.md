# Demo Story 2: Data Steward Traces Governed Event Schemas with IBM Bob

## Persona
Data steward / analytics engineer responsible for understanding how governed Kafka topics and schemas support downstream analytics and AI use cases.

## Goal
Show how IBM Bob helps a governance-oriented persona trace the relationship between Kafka topics and Schema Registry subjects, then explain the difference between raw and enriched event streams using only OAuth-eligible tools.

## OAuth-Eligible Tools Used
- `list-environments`
- `list-clusters`
- `list-topics`
- `list-schemas`

## Why this story works
This story highlights a different persona from platform operations. Instead of changing infrastructure, the user is trying to understand data contracts, lineage, and semantic differences between streams. It shows Bob as a governance and discovery assistant.

## Environment Context for the Demo
- Environment: `<YOUR_ENVIRONMENT_ID>` (e.g., `env-xxxxx`)
- Cluster: `<YOUR_CLUSTER_ID>` (e.g., `lkc-xxxxx`)
- Relevant topics:
  - `reviews`
  - `reviews_with_sentiment`
  - `bookings`
  - `denormalized_hotel_bookings`

## Demo Narrative
The data steward wants to understand which schemas back the hotel demo topics and how the event model evolves from raw operational events into enriched analytical streams.

A strong example is comparing `reviews` with `reviews_with_sentiment`:
- `reviews` contains the original customer review event
- `reviews_with_sentiment` contains the original review plus enrichment fields such as sentiment labels and scores

This makes the story easy to explain to both technical and business audiences.

## Demo Prompt Sequence
Use these prompts live during the demo.

1. **Discover the environment**
   - “List my Confluent environments.”

2. **Find the Kafka cluster**
   - "Show me the Kafka clusters in environment `<YOUR_ENVIRONMENT_ID>`."

3. **Inspect the topic landscape**
   - "List the Kafka topics in cluster `<YOUR_CLUSTER_ID>` for environment `<YOUR_ENVIRONMENT_ID>`."
   - “Which topics look like raw events versus enriched or downstream analytical topics?”

4. **Inspect registered schemas**
   - "List the latest schemas registered in environment `<YOUR_ENVIRONMENT_ID>`."
   - “Match the schema subjects to these topics: `reviews`, `reviews_with_sentiment`, `bookings`, and `denormalized_hotel_bookings`.”

5. **Explain schema evolution and enrichment**
   - “Explain the difference between the schema for `reviews-value` and `reviews_with_sentiment-value`.”
   - “Which additional fields indicate that sentiment enrichment has already happened?”
   - “Explain this in plain English for a data governance audience.”

6. **Summarize business meaning**
   - “Summarize how raw review events become enriched review analytics.”
   - “Explain why schema visibility matters for downstream consumers and AI applications.”

## Expected Tool Flow
1. `list-environments`
2. `list-clusters`
3. `list-topics`
4. `list-schemas`

## Expected Outcome
- Bob identifies the environment and cluster.
- Bob lists the relevant Kafka topics.
- Bob lists Schema Registry subjects.
- Bob correlates topics to schema subjects.
- Bob explains the semantic difference between raw and enriched streams.

## Demo Value
This story shows:
- schema awareness
- topic-to-schema mapping
- governance-friendly explanations
- a second persona distinct from platform operations

## Presenter Notes
- Emphasize that this is an OAuth-only workflow.
- Keep the explanation focused on governed data products and downstream trust.
- Use `reviews` and `reviews_with_sentiment` as the clearest before/after example.
- Mention that PROTOBUF should be avoided for this release because it is noted as broken in the OAuth-eligible tool guidance.

## Optional Closing Line
“IBM Bob helps data stewards move from ‘what topics exist?’ to ‘what do these streams mean, what contracts govern them, and how are they evolving?’ in a single guided workflow.”