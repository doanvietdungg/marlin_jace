Context Setting

Repo Definition
Please outline your understanding of the repo's functionality

Elasticsearch is a distributed search and analytics engine built on Lucene. It handles full-text search, structured queries, and ML semantic search via the inference plugin in x-pack.
PR Definition
Please outline your understanding of this PR and its impact on the repo

This task adds semantic_text support to the Custom Service in the inference plugin, so custom inference endpoints can target semantic_text fields directly.
It also updates chunking-related tests and adjusts the default batch size.
Scope should stay tight to this feature and its test coverage, without unrelated changes.
Previous section
Next section

Task Approach

Edge Cases
Are there any edge cases that the model needs to consider?

- Embedding dimension mismatch
If Custom Service  trả về vector dimension khác với semantic_text mapping expects, indexing should fail with clear error, not silently pass.

- Chunk boundary + empty chunk
For very long text, check boundary case (exact limit, limit+1). Also make sure empty chunk or whitespace-only chunk not sent to inference.

- Service timeout / down. If Custom Service  is slow or down, indexing should fail gracefully and not corrupt semantic_text field data.

- Batch size = 1. When batch size is set to 1, chunking and inference still need work correct, full, and stable order.

- Invalid response (no vectors), if user config service but response has no vectors / malformed vectors, system should fail early with clear message, instead of indexing bad data.
Acceptance Criteria
What are the acceptance criteria you are looking for to determine if the model has created production ready code? What new elements will you need to test for?

Acceptance criteria (draft)
- Custom service maps correctly to semantic_text field, and does not break existing inference endpoints.
- Chunking should work for empty text, short text, long text, and boundary-sized text.
- The default batch size change should be justified and should not cause an obvious regression in indexing performance.
Error handling:
- if dimensions mismatch, return a clear error.
 - if Custom Service  is down or too slow, fail gracefully and do not corrupt indexed field data.
 - validate inference response before indexing; missing vectors or bad format should be rejected.

Tests:
- Add chunking tests for empty input, exact chunk size, and oversized input.
- Add one end-to-end integration test for semantic_text + Custom Service .
- Add batch size edge tests (size=1 and very large size).
existing inference tests should still pass, no new regressions.

Overall:
No breaking changes for current Custom Service users.
Behavior should stay consistent on single-node and multi-node clusters.
Testing Setup
Have you been able to set up the repo, install all dependencies, and run the existing test cases? You MUST have successfully set everything up before submitting and progressing to the customer platform.



Yes

No
Setup Notes (optional)
Please detail any notes from the setup involved in getting this repo working. How did you overcome any difficulties installing dependencies or getting tests to run. Think about anything that might help a reviewer follow in your steps to get the repo set up quickly.

Input field text
Previous section
Next section

Prompt Definition

Initial Prompt
Use the space below to draft the first prompt you will provide to the PR Writer 2 model

Add support for the semantic_text field type to the Custom Service in Elasticsearch's inference plugin. The Custom Service currently handles inference requests but cannot be mapped to a semantic_text field. Update the relevant settings and service classes in x-pack/plugin/inference to allow this. Adjust the default batch size to something reasonable for external Custom Service . Add chunking support so long inputs are split before being sent to the endpoint, with unit tests covering normal and edge case inputs like empty strings and boundary-length text. Existing functionality should not break.
