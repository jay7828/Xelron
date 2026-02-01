# Part 3: Prompt Preparation

## Selected PR
aio-libs/aiokafka – PR #1006

---

## 3.1.1 Repository Context (≈230 words)

The aiokafka repository provides an asynchronous Python client for Apache Kafka, designed to integrate seamlessly with Python's asyncio event loop. It enables applications to produce and consume Kafka messages without blocking threads, making it suitable for high-concurrency services such as stream processors, event-driven APIs, and background workers.

The primary users are backend engineers and data engineers building Python systems that interact with Kafka clusters. The repository abstracts Kafka's binary protocol into Pythonic async constructs while still exposing low-level controls for offsets, partitions, and consumer groups.

The problem domain is distributed messaging and stream processing, where fault tolerance, correctness, and predictable failure behavior are critical. Kafka consumer group coordination is particularly sensitive to partial failures, network instability, and timing issues. aiokafka aims to provide safe defaults while allowing advanced customization through callbacks and configuration.

---

## 3.1.2 Pull Request Description (≈220 words)

PR #1006 modifies how aiokafka handles errors during consumer group rebalancing. Previously, if an exception occurred inside a user-defined rebalance callback, the consumer could remain in an inconsistent internal state. In some cases, partitions would be partially assigned, but the consumer would stop polling without fully shutting down or rejoining the group.

The PR introduces stricter exception handling during rebalance events. When an error occurs, the consumer now explicitly fails the rebalance, resets internal group state, and allows the next poll cycle to trigger a clean rejoin. This changes the behavior from silent failure to explicit error propagation.

The previous behavior favored continuity but made debugging difficult. The new behavior prioritizes correctness and transparency, ensuring that errors are visible and recovery paths are well-defined.

---

## 3.1.3 Acceptance Criteria

✓ When a rebalance callback raises an exception, the consumer should exit the rebalance cleanly  
✓ The consumer should not continue polling with partially assigned partitions  
✓ Internal group state should be reset after a rebalance failure  
✓ Subsequent poll cycles should allow a clean rejoin  
✓ Errors should be propagated to the caller for observability  

---

## 3.1.4 Edge Cases

- Exception raised during partition revocation vs assignment  
- Network interruption during rebalance  
- Rebalance failure while consumer is shutting down  

---

## 3.1.5 Initial Prompt (≈400 words)

You are working on the aiokafka repository, an asyncio-based Kafka client for Python. Your task is to implement improvements to consumer group rebalance error handling, as described in PR #1006.

Currently, if an exception occurs during a rebalance callback (either partition assignment or revocation), the consumer may enter an inconsistent state. This can result in partial partition ownership and stalled consumption without explicit failure signals.

Your goal is to ensure that any exception during rebalance handling results in a clean failure and reset of internal consumer group state.

Implementation requirements:
- Wrap rebalance callback execution in explicit exception handling
- If an exception occurs, abort the rebalance process
- Reset internal flags related to group membership and assignment
- Ensure the consumer does not continue polling with invalid state
- Allow subsequent poll cycles to trigger a clean rejoin

Acceptance criteria:
- All rebalance-related exceptions must be surfaced to the caller
- No partial partition assignment should persist after failure
- Consumer state must be consistent after rebalance failure
- Existing successful rebalance behavior must remain unchanged

Edge cases to consider include failures during revocation, network instability during rebalance, and concurrent shutdown scenarios.

Testing requirements:
- Add or update unit tests covering rebalance failure scenarios
- Ensure existing tests continue to pass
- Validate behavior under simulated rebalance exceptions

Follow existing coding style and asyncio best practices used throughout the repository.
