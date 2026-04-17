# Checklist & Evaluation Guidelines

## Before You Submit

-   Prompt does not reference the PR and was not created with an LLM
-   Used the pre-PR tarball (not the PR branch) as your starting point
-   Submission includes at least 3 meaningful turns with real code
    changes
-   First turn matches the approved Prompt Preparation submission
-   Each follow-up prompt identifies a specific issue and requests a
    concrete change
-   Ratings are supported by actual diffs, not assumptions
-   Ratings, pros/cons, and justifications are internally consistent
-   The final preferred output is production-ready
-   Prompt does not over-prescribe implementation details
-   Dev environment was set up before running CLI
-   SxS scores reflect relative performance between models
-   Justification language matches rating magnitude
-   Strengths explain why actions matter
-   Key-axis field completed if required
-   (V3) Evaluation writeup covers all 9 required questions
-   (V3) Diffs and model traces reviewed before submission

## Prompt Preparation

-   Prompt does NOT reference PR, branch, or its content
-   Prompt is NOT created or refined by any LLM
-   No role-based prompting
-   Directly tied to repository and PR scope
-   Specific: file names, functions, expected behavior
-   Not vague
-   Not overly detailed
-   No unrelated features
-   Complexity: 6--8 hours
-   Fits within a single PR
-   Consistent scope
-   Correct category selected

## CLI Setup & Execution

-   Using pre-PR tarball
-   Ran git init
-   Created initial commit
-   CLI binary configured
-   CLAUDE.md exists or created
-   Dependencies installed
-   Environment set up
-   Baseline tests pass
-   Used correct interface
-   Attached both tmux sessions
-   No git commit between turns
-   Restarted correctly between turns
-   At least 3 meaningful turns
-   Follow-ups are specific and relevant
-   Final output is production-ready

## Review

-   Reviewed diffs for both trajectories
-   Only relevant changes made
-   All required behavior implemented
-   Tests executed and passed
-   Reviewed model traces
-   Verified actual test execution
-   Checked root cause analysis
-   Confirmed safe actions
-   Scope maintained
-   Accurate reporting of changes

## Evaluation

-   Multi-axis rating used
-   Rating selected correctly
-   Key-axis completed if required
-   Ratings reflect relative performance
-   Extreme ratings justified with evidence
-   No false ties
-   Justifications reference concrete evidence
-   Consistency across ratings and reasoning
-   Language matches rating level
-   Strengths explain impact

## Common Guidelines

-   Avoid vague statements
-   Provide concrete details
-   Do not click copy button on platform
-   Maintain consistent evaluation criteria
-   Justifications must explain ratings clearly

## Writing Rules

-   Do not use LLM-generated text
-   Avoid special characters
-   Avoid em dash and en dash
-   Avoid excessive formatting patterns
-   Avoid exclamations
-   Keep writing direct and natural
-   Avoid repetitive AI-like structure
