# Step-by-Step Guide to Creating Olympus Challenge Questions

## Step 1: Repository Selection & Validation

**Action:** Identify a suitable repository

**Validation Checklist:**
- ✅ Public GitHub repository
- ✅ 500+ GitHub stars
- ✅ Last commit within the past 12 months
- ✅ Active test suite exists
- ✅ Production-level codebase (not a tutorial, demo, or toy project)
- ✅ Language: TypeScript, JavaScript, Python, Go, or Rust
- ✅ Permissive open-source license (verify against platform's official allowed list)
- ✅ Open repository (not archived or abandoned)

**Action:** Lock to an immutable commit

```bash
git clone <repository-url>
cd <repo-name>
git log -1 --format="%H"
# Output: a1b2c3d4e5f6... (use this 40-character SHA)
```

**CRITICAL:** Always use the full 40-character commit SHA. NEVER use a branch name (`main`) or tag (`v1.2.3`).

**Optional but Recommended:**
- GitHub Issue URL that describes the problem — adds legitimacy and real-world relevance, helps reviewers understand the problem context, and confirms the feature/fix is something the project actually wants

**Do Not:**
- Use inactive or abandoned repositories
- Use repos where a PR already solves the exact problem you plan to create
- Invent nonsensical or unmergeable features that don't fit the project
- Use repos with licenses NOT on the platform's allowed list

---

## Step 2: Repository Analysis & Feature Identification

**Action:** Clone the repository and analyze its codebase

```bash
git clone <repository-url> <repo-analysis>
cd <repo-analysis>
git checkout <commit-sha>
```

**Prompt for Copilot:**

```
Go through this codebase and understand its core functionality, architecture, and existing features. Then suggest a single, system-level new feature that would improve the existing functionality and that you are certain hasn't been implemented before.

SCOPE GUIDELINES — OLYMPUS LEVEL (harder than Mars):
- System-Level: Must touch multiple modules and files across the codebase
- Multi-File: Solution MUST modify at least 3 files
- Substantial: Solution MUST add at least 400 lines of code
- Complex: Must require at least 100 reasoning steps to solve
- Deep Integration: Should interact with multiple subsystems

REQUIREMENTS:
- Must extend existing functionality, not replace it
- Should feel like a natural addition users might request in a GitHub issue
- Must be implementable without breaking existing public APIs
- Must have clear, testable behavior with deterministic outputs
- Must solve a real problem developers encounter using the library
- Must align with the repo's design philosophy and existing patterns
- State-of-the-art AI agents should STRUGGLE to solve this challenge

SCOPE VALIDATION (prevents under-scoped challenges):
- Before finalizing the feature, write a rough implementation outline
- Count the estimated lines of code across all files
- If the estimate is under 500 LOC, the feature is too narrow — expand
  its scope by adding related sub-features (e.g., if adding a matcher,
  also require type-level support, exhaustive checking, and edge case
  handling modes)
- A feature that can be implemented in a single function or file is
  NEVER sufficient — bundle logically related capabilities together

AVOID:
- Single-file fixes or narrow, localized changes
- Trivial CRUD additions
- System-wide rewrites or architectural overhauls
- Multiple unrelated features bundled together
- Features requiring extensive new dependencies with runtime network access
- Contrived features without real-world use cases
- Features that are too easy for advanced AI agents
- Features whose core logic fits in <100 lines — these will ALWAYS
  fall below the 400 LOC minimum after review

COMPLEXITY VALIDATION:
- If fewer than 400 lines would change, it's not complex enough
- Must span at least 3 files across the codebase
- Should take significant reasoning and iteration to solve
- Top-tier AI models should rarely pass without struggle

DETERMINISTIC REQUIREMENT:
- Feature must be testable with deterministic outcomes
- No network dependencies at test runtime
- No wall clock timing
- No randomness or non-deterministic behavior

After identifying the feature, describe it as a focused GitHub issue that a senior engineer could implement. The issue should be realistic — something a real maintainer would consider merging.
```

---

## Step 3: Copilot Validation — Check for Existing Implementation

**Action:** Verify the feature doesn't already exist

**Prompt for Copilot:**

```
I want to work on this problem to contribute to <Repository URL>. Please search through:
1. The repository's codebase (all source files)
2. Open GitHub issues
3. Closed GitHub issues
4. Open pull requests
5. Merged pull requests
6. Closed/rejected pull requests

Check if this feature already exists, has been proposed, or has been solved by any PR (open, merged, or closed). Provide links as proof of your findings.

<paste the feature description from Step 2>
```

**If feature exists or PR solves it:** Return to Step 2 and identify a different feature
**If feature is unique:** Proceed to Step 4

---

## Step 4: Problem Description Creation & Refinement

**Action:** Create a precise, unambiguous problem description

**Critical Formatting Rules:**

1. **Length Constraints:**
   - Target: ≤200 words for optimal clarity
   - Warning: >200 words may indicate unnecessary verbosity
   - Maximum: 300 words absolute limit

2. **Content Requirements:**
   - Focus on WHAT (behavior), not HOW (implementation)
   - No prescriptive implementation details (e.g., "Use a HashMap on line 42...")
   - No exact API signatures, generic type parameters, or parameter names — describe behavior instead
   - No procedural steps, pseudocode, or excessive examples
   - Clear requirements and behavior definitions only
   - **Exception:** Include implementation details ONLY when the expected behavior is not self-evident or obvious — the goal is always clarity

3. **Behavioral Completeness Rule:**
   - Every behavior your tests check MUST be described (or clearly implied) in the problem description
   - If your tests verify selection semantics, error modes, edge case handling, or interaction behaviors, the description MUST specify those behaviors
   - **Litmus test:** For each test, ask "Could an agent who read ONLY the problem description know this behavior is expected?" If the answer is NO, either add the behavior to the description or remove the test
   - When a feature has multiple possible behaviors (e.g., "return false" vs "throw an error" on failure), the description MUST state which one is expected

4. **Avoid:**
   - Storytelling or verbose explanations
   - Restating obvious defaults or redundant information (e.g., "usable in .with() clauses" when all patterns already work that way)
   - Referencing tests directly (e.g., "The tests rely on...")
   - Mixing behavioral requirements with implementation approaches
   - Implementation teaching or tutorials
   - Descriptions that give away the solution architecture
   - Redundant statements that repeat what the title or intro already says (e.g., "Add a recursive export" when the title is "Implement P.recursive")
   - Prescribing exact function signatures, generic type parameters, or parameter names in lieu of behavioral descriptions

5. **Critical Validation Checks:**
   - No network dependencies
   - No wall clock timing
   - No randomness or non-deterministic behavior
   - Deterministic, testable outcomes only
   - Concrete success criteria specified
   - Text contains only valid ASCII characters — no smart quotes, em dashes, or other non-ASCII unicode that can cause encoding issues in patches and diffs

6. **Test Assumptions Section:**
   - Must capture interface constraints tests rely on
   - Status precedence rules (when applicable)
   - API surface details (parameters, types, minimal interface)
   - No mention of "tests assert" or "tests rely on"
   - Remove obvious conventions (file paths, export patterns)
   - Consolidate redundant information
   - **Do NOT prescribe exact function signatures with generics and parameter names** — instead describe the interface behaviorally (e.g., "accepts a factory function that receives a self-reference" NOT "P.recursive<input>(patternFn: (self: Pattern) => Pattern, options?: RecursiveOptions)")

**README Structure (Must Follow):**

```
Problem Details
0 words
Write this problem as if you're prompting an AI agent to complete a task.

Guidelines:

1. Problem Brief
   GitHub issue-style description: focus on what and why, not how.
   Include user-visible outcomes, primary goals, and must-have behaviors.

2. Agent Instructions
   Imperative "do this / ensure that / implement X that does Y" guidance
   & success criteria. Describe what to build and its logical purpose,
   not specific interfaces.

3. Test Assumptions (optional)
   Specifies exact naming and structural details for new public interfaces
   where a developer could reasonably choose different names/signatures.
   This aligns their implementation with test expectations.

Problem Brief + Agent Instructions: A competent developer (or AI) should
be able to deliver a merge-ready solution from this section alone.

Test Assumptions (optional): Keep minimal. Don't repeat behavioral
requirements already in previous sections. Leave empty if no new
public surfaces are introduced.

Don't include anywhere: Pseudocode, procedural steps, regex patterns,
shell commands, or references to test files/functions from your test patch.

Target: 200 words.
```

**Section Header Guidelines:**
- Use natural, human-readable headers throughout
- ✅ Good: "Problem Brief", "Constraints", "Behavior Details", "Interface Contract"
- ❌ Bad: "Agent Instructions", "Test Assumptions" (these sound machine-generated)
- Headers should read like something a senior engineer would write in a design doc or GitHub issue

**Problem Description Template:**

```markdown
# Problem Title (9 words max)
Clear, action-oriented title

## Problem Brief (90 words max)
Describe what should be built and the outcome it achieves in plain language.
Behavior-focused explanation without implementation details.
Text must contains only valid ASCII characters (no smart quotes, em dashes, or non-ASCII unicode)

## Agent Instructions (3 sentences)
Prompt the agent with high-level build plans and acceptance criteria.
This is the main section. A competent dev should be able to deliver
a merge-ready solution from this alone.
Specify what happens in ambiguous scenarios (failure modes, edge cases,
interaction with existing features).

## Test Assumptions (7 bullet points max)
List the exact file paths, class/function names, and signatures that
your tests expect for any new public interfaces. Only include error
message formats if truly necessary — prefer tests that validate
behavior over exact text.
Interface contracts without referencing tests:
- API surface details (behavioral, not prescriptive signatures)
- Parameter types and constraints
- Status handling rules
- Interface specifications
```

**Good Description Example (from official guide):**

```
Add a `--dry-run` flag to the `deploy` command that validates
the configuration and prints what would be deployed without
making any changes. The flag should work with all existing
deploy targets and respect the `--verbose` flag for additional
output.
```

This example works because it:
- Describes WHAT the behavior should be (validate + print), not HOW to code it
- Is concise and unambiguous
- Specifies integration constraints (all deploy targets, --verbose flag)
- Doesn't mention specific files, functions, or implementation details
- Reads like a real GitHub issue a maintainer would file

**Bad Description Examples:**

```
❌ GIVES AWAY THE SOLUTION (prescribes exact signature):
"Implement P.recursive<input>(patternFn: (self: Pattern<input>) =>
Pattern<input>, options?: { maxDepth?: number }). Add a recursive
export to the pattern module. It should be usable in .with() clauses."

Why it's bad:
- Prescribes exact generics, parameter names, and types
- "Add a recursive export" is redundant with the title
- "usable in .with() clauses" restates default behavior
- Agent can copy-paste the signature without understanding the problem

✅ CORRECT VERSION:
"Implement a pattern combinator for matching recursive data structures
(trees, linked lists). It should accept a factory that receives a
self-referencing placeholder and returns a pattern that matches values
of arbitrary recursive depth. When depth exceeds a configurable limit,
matching should return false (not throw). Selection captures should
behave consistently across recursive depth without key duplication."

❌ GIVES AWAY THE SOLUTION (prescribes implementation):
"In the file src/commands/deploy.ts, add an if-check for a new
--dry-run flag. If the flag is set, call validateConfig() and
then print the deployment plan using the existing formatPlan()
helper instead of calling executeDeploy()."

❌ TOO VAGUE:
"The deploy command should have better validation and users
should be able to preview what's going to happen."

❌ MISALIGNED WITH REPO:
"Add a PostgreSQL database layer to this CLI tool for
caching deployment configurations."

❌ AMBIGUOUS FAILURE MODE:
"Add a maxDepth option to prevent stack overflow."
(Does exceeding maxDepth return false or throw? Agent has to guess.)

✅ CORRECT VERSION:
"Add a maxDepth option (default 15) to prevent stack overflow.
When depth is exceeded, treat the node as non-matching (return false)."
```

**Quality Checklist:**
- ✅ Problem is extremely difficult (AI agents should struggle and rarely pass)
- ✅ Description is behavior-focused (WHAT, not HOW)
- ✅ All ambiguity removed — every branch/failure mode explicitly specified
- ✅ Every behavior tested is described (or clearly implied) in the problem
- ✅ No exact API signatures prescribed (behavioral descriptions instead)
- ✅ No redundant statements restating obvious defaults or the title
- ✅ No implementation details or prescriptive instructions (unless behavior is non-obvious)
- ✅ Valid UTF-8, humanized, not plagiarized
- ✅ Text contains only valid ASCII characters (no smart quotes, em dashes, or non-ASCII unicode)
- ✅ Reads like a GitHub issue, not a tutorial
- ✅ Problem is realistic and fits the repo's design philosophy
- ✅ Solution will require modifying 3+ files and adding 400+ lines
- ✅ Section headers are natural and human-readable

---

## Step 5: Difficulty Calibration & Validation

**Action:** Validate that your challenge hits the correct difficulty level before investing time in tests and solution

### 5.1 The Difficulty Balance

Olympus challenges must thread the needle between two failure modes:

```
┌──────────────────────────────────────────────────────────────┐
│                    DIFFICULTY SPECTRUM                         │
│                                                              │
│  ❌ TOO EASY ◄──────────── ✅ SWEET SPOT ──────────► ❌ TOO HARD│
│                                                              │
│  "Top-tier models pass         "Agents struggle but    "No agent can │
│   with a high success           at least one can        solve it     │
│   rate"                         solve it with           at all"      │
│                                 significant reasoning                │
│  REJECTED: Not                  and iteration"          BLOCKED:     │
│  challenging enough                                     Cannot submit│
│                                 ACCEPTED ✅              (solvability │
│                                                         gate fails)  │
└──────────────────────────────────────────────────────────────┘
```

### 5.2 Difficulty Requirements

**From the guide — non-negotiable:**

| Requirement | What It Means |
|---|---|
| "These challenges must be hard" | Not optional, not a suggestion — mandatory |
| "Push the limits of top-tier AI models and advanced agents" | The best AI systems available should be tested |
| "State-of-the-art systems should rarely pass them without significant reasoning and iteration" | Low pass rate expected |
| "Difficulty is non-negotiable" | Cannot trade difficulty for other quality attributes |
| "If top-tier models can pass your challenge with a high success rate, it is not challenging enough" | High pass rate = rejection |

### 5.3 How Difficulty Is Enforced

Difficulty is enforced through **four mechanisms**:

```
MECHANISM 1: SCOPE THRESHOLDS (quantitative — verified automatically)
┌────────────────────────────────────────────────┐
│ • Modify at least 3 files                       │
│ • Take at least 100 agent steps                 │
│ • Add at least 400 lines of code                │
│ (median across successful agent runs)           │
│                                                 │
│ Challenges below these thresholds are           │
│ automatically disqualified.                     │
└────────────────────────────────────────────────┘

MECHANISM 2: SOLVABILITY GATE (verified automatically)
┌────────────────────────────────────────────────┐
│ At least ONE AI agent must successfully solve   │
│ your challenge before you can submit.           │
│                                                 │
│ This CANNOT be bypassed. If zero agents solve   │
│ it, you cannot submit.                          │
│                                                 │
│ This prevents unsolvable or broken challenges.  │
└────────────────────────────────────────────────┘

MECHANISM 3: PLATFORM DIFFICULTY THRESHOLDS (shown during creation)
┌─────────���──────────────────────────────────────┐
│ The platform displays exact difficulty          │
│ thresholds during the challenge creation flow.  │
│                                                 │
│ These are the specific pass-rate numbers that   │
│ your challenge must meet. Monitor them closely. │
│                                                 │
│ NOTE: These thresholds are shown ONLY on the    │
│ platform UI — they are not published in the     │
│ written guide.                                  │
└────────────────────────────────────────────────┘

MECHANISM 4: REVIEWER JUDGMENT (human evaluation)
┌────────────────────────────────────────────────┐
│ Reviewers evaluate your challenge against the   │
│ 21-item checklist. If they determine the        │
│ challenge is too easy, it will be rejected      │
│ regardless of other quality scores.             │
└────────────────────────────────────────────────┘
```

### 5.4 What Makes a Challenge Hard

**Sources of genuine difficulty (USE THESE):**

| Difficulty Source | Example |
|---|---|
| **Cross-module reasoning** | Feature requires understanding how 4+ modules interact |
| **Subtle edge cases** | Unicode handling, concurrent access, boundary conditions |
| **Architectural decisions** | Must choose between multiple valid approaches with trade-offs |
| **Deep codebase understanding** | Requires reading and understanding 1000+ lines of existing code |
| **Non-obvious constraints** | Backward compatibility, API stability, performance requirements |
| **Integration complexity** | New feature must work correctly with 3+ existing subsystems |
| **Error handling depth** | Must handle cascading failures across module boundaries |
| **State management** | Complex state transitions with multiple valid/invalid paths |
| **Pattern matching** | Must follow existing patterns that aren't immediately obvious |
| **Hidden dependencies** | Changes in one area have non-obvious effects elsewhere |

**Sources of artificial difficulty (DO NOT USE):**

| Anti-Pattern | Why It's Wrong |
|---|---|
| ❌ Vague or ambiguous requirements | Makes it hard because it's unclear, not because it's complex |
| ❌ Missing information in the problem description | Difficulty from confusion, not engineering challenge |
| ❌ Deliberately misleading descriptions | Unfair, not genuinely difficult |
| ❌ Requiring obscure domain knowledge not in the repo | Tests knowledge, not coding ability |
| ❌ Making the scope unreasonably large | "Rewrite the entire auth system" is rejected |
| ❌ Non-deterministic success criteria | Impossible to verify, not genuinely hard |
| ❌ Testing behaviors not described in the problem | Agents fail because of missing info, not difficulty |

### 5.5 Difficulty Self-Assessment

Before proceeding to tests, answer these questions:

```
DIFFICULTY SELF-CHECK:

1. Could a strong AI agent solve this by making changes to
   only 1-2 files?
   YES → Not hard enough. Redesign to require 3+ file changes.
   NO  → ✅ Proceed.

2. Could an agent solve this by pattern-matching from a
   similar issue/PR in the same repo?
   YES → Not hard enough. Choose a more novel problem.
   NO  → ✅ Proceed.

3. Does solving this require understanding how multiple
   subsystems interact?
   YES → ✅ Good source of difficulty.
   NO  → Likely too narrow. Expand scope.

4. Are there subtle edge cases that a naive implementation
   would miss?
   YES → ✅ Good source of difficulty.
   NO  → Add edge case requirements to the problem.

5. Would a senior engineer need 30+ minutes of code reading
   before starting implementation?
   YES → ✅ Good source of difficulty.
   NO  → Problem may be too straightforward.

6. Is the solution deterministic and verifiable?
   YES → ✅ Proceed.
   NO  → STOP. Redesign for deterministic outcomes.

7. Can at least one approach solve this correctly?
   YES → ✅ Proceed (solvability gate will verify).
   NO  → STOP. Challenge is unsolvable.

8. Is the estimated solution LOC realistically above 400?
   Write a rough implementation outline and count lines.
   YES → ✅ Proceed.
   NO  → STOP. Expand feature scope with related sub-features
         before writing any tests. (See Step 2 scope validation.)
```

### 5.6 Monitoring Platform Thresholds

```
⚠️  CRITICAL: During the challenge creation flow on the platform,
    you will see EXACT difficulty thresholds — specific pass-rate
    numbers your challenge must meet.

    These thresholds are NOT published in the written guide.
    They are visible ONLY on the platform UI.

    ACTIONS:
    • Monitor these numbers as agents attempt your challenge
    • If pass rate is too HIGH → make the challenge harder
      (add edge cases, require deeper integration, expand scope)
    • If NO agents can solve it → simplify slightly or improve
      the problem description clarity (not the difficulty)
    • Aim for the sweet spot: agents struggle but at least one
      succeeds with significant effort
```

---

## Step 6: Test Infrastructure Creation

**Action:** Create deterministic test suite

### 6.1 Test File Structure

Create `test.patch` with 2+ files:
1. **test.sh** (executable): Base and new test modes
2. **New test file(s)**: Comprehensive test suite for the feature

**test.sh Template:**

```bash
#!/bin/bash
set -e

case "$1" in
  base)
    # Run existing tests — must pass at base commit
    # Exclude any flaky or known-broken tests
    # Must run ALL existing passing tests to catch regressions
    <test-runner> <existing-test-paths> \
        --exclude='test/problematic-file-1.test.ts' \
        --exclude='test/problematic-file-2.test.ts'
    ;;
  new)
    # Run only new feature tests
    # Must FAIL before solution applied
    # Must PASS after solution applied
    <test-runner> <new-test-paths>
    ;;
  *)
    echo "Usage: ./test.sh {base|new}"
    exit 1
    ;;
esac
```

**Key Requirements:**
- Mode 100755 (executable)
- Use deselection (`--exclude`), NOT inline skips (`it.skip`)
- Base mode: Run ALL existing passing tests, exclude only genuinely problematic files
- New mode: Run ONLY new feature tests
- Partial failure in new mode is acceptable IF the passing tests are backward-compatibility tests (overall exit code must still be non-zero)

### 6.2 Test Design Principles

**Must Have:**
- Comprehensive test cases covering all behavioral requirements
- Deterministic outcomes (no network, no timing, no randomness)
- Cover all behavioral requirements from the problem description
- Edge cases and error conditions
- Both success and failure paths
- Clear test descriptions

**Test Categories:**
1. Basic functionality (happy path)
2. Pattern matching variations
3. Edge cases (empty inputs, special characters, boundary conditions)
4. Error handling and failure modes
5. Integration with existing features
6. Backward compatibility verification

**Test-Description Alignment Rule (CRITICAL):**
```
┌──────────────────────────────────────────────────────────────┐
│  EVERY test must map to a behavior described in the problem. │
│                                                              │
│  For EACH test, ask:                                         │
│  "Is this behavior stated or clearly implied in the          │
│   problem description?"                                      │
│                                                              │
│  YES → ✅ Keep the test.                                     │
│  NO  → Either ADD the behavior to the description,           │
│         or REMOVE the test.                                  │
│                                                              │
│  Tests that check undescribed behavior are the #1 cause of   │
│  consistent agent failures and reviewer rejections.          │
│  If 50%+ of failing agents fail on the SAME tests, those     │
│  tests almost certainly check undescribed behavior.          │
└──────────────────────────────────────────────────────────────┘
```

**Test Non-Redundancy Rule:**
```
┌──────────────────────────────────────────────────────────────┐
│  Each test must verify a DISTINCT behavior or edge case.     │
│                                                              │
│  REDUNDANCY CHECKS:                                          │
│  • Do multiple tests verify the same logic at different      │
│    scales? (e.g., depth 1, depth 2, depth 5 all testing     │
│    "recursive matching works") → Consolidate into ONE        │
│    parametric test or pick a single representative case.     │
│  • Does test B's input already cover what test A checks?     │
│    (e.g., "null branch" test when "leaf node" test already   │
│    exercises null children) → Remove the duplicate.          │
│  • Can two tests be distinguished by the bug they'd catch?   │
│    If both would catch the same bug, one is redundant.       │
│                                                              │
│  GOAL: Maximum coverage with minimum test count.             │
│  Bloated or repetitive test suites are scored down.          │
└──────────────────────────────────────────────────────────────┘
```

**Strong Assertions Rule:**
```
┌──────────────────────────────────────────────────────────────┐
│  Every assertion must verify a SPECIFIC expected value.      │
│                                                              │
│  ❌ WEAK (will be flagged by reviewers):                     │
│     expect(typeof v).toBe('number')                          │
│     expect(result.length).toBeGreaterThan(0)                 │
│     expect(result).toBeTruthy()                              │
│                                                              │
│  ✅ STRONG:                                                  │
│     expect(v).toBe(42)                                       │
│     expect(result).toEqual([1, 2, 3])                        │
│     expect(result).toStrictEqual({ key: 'value' })           │
│                                                              │
│  A weak assertion passes for many wrong values.              │
│  A strong assertion passes ONLY for the correct value.       │
└──────────────────────────────────────────────────────────────┘
```

**Avoid:**
- Network requests or external dependencies
- Wall clock timing or delays
- Non-deterministic behavior (randomness, race conditions)
- Tests that depend on execution order
- Inspecting private helpers or internal state
- Testing behavior not specified in the problem description
- Bloated or repetitive test cases
- Using a different test framework than the repo uses
- Creating files in non-standard locations
- Weak assertions that accept many wrong values (e.g., `typeof x === 'number'`, `length > 0`)
- Multiple tests that exercise the same logic at different scales without testing distinct behavior

### 6.3 TDD Approach

**Prompt for Copilot:**

```
We are going with a TDD approach. Write tests that verify the feature
described in the problem description has been implemented correctly.

Do not write tests directly in Dockerfile or test.sh, instead, call
the tests from test.sh. When creating test files, follow the same
folder structure and paradigm as the original tests.

Do not write any comments or docstrings or print statements in any
of the generated or modified files.

Requirements:
- After writing these tests, the code in its current state should
  FAIL every single one of our tests running in new mode
- If any tests pass on the base commit, they should be removed or rewritten
- No tests that test original/current behavior should be in new mode —
  only tests that fail because the changes have not been applied yet
- Tests must only test the public API, and test internals only through
  the public API
- Cover ALL cases: happy path, edge cases, error handling
- Tests must be deterministic — no network, no timing, no randomness
- Follow the same testing patterns and framework as the codebase

CRITICAL ALIGNMENT RULES:
- EVERY test must correspond to a behavior described in the problem
  description. Do NOT write tests for behaviors not mentioned there.
- Each test must verify a DISTINCT behavior or edge case — no
  redundant tests that exercise the same logic at different scales
- Use STRONG assertions that verify specific expected values
  (e.g., expect(v).toBe(42)), NOT weak assertions like
  typeof checks or truthiness checks
- Before finalizing, review each test and ask: "Could an agent who
  read only the problem description predict this test exists?"
  If NO, either update the description or remove the test.

Here is the feature to test:
<paste problem description here>
```

### 6.4 Validation

```bash
# Apply test patch
git checkout <commit-sha>
git apply test.patch
chmod +x test.sh

# Run base tests (must pass)
./test.sh base

# Run new tests (must fail)
./test.sh new

# Run 5 times for determinism
for i in {1..5}; do
  echo "--- Run $i ---"
  ./test.sh new
  echo "Exit code: $?"
done
# Every run must produce the SAME result
```

**Expected:**
- `./test.sh base` → ALL PASS ✅
- `./test.sh new` → FAIL ❌ (overall non-zero exit code; partial pass is acceptable if passing tests are backward-compatibility checks)
- All runs produce identical results (deterministic)
- A test that passes 9 out of 10 times is NOT deterministic and WILL be caught during review

**Base tests must either pass, skip, or be deselected but must NEVER fail. New tests must fail without solution and pass with solution applied.**

---

## Step 7: Solution Implementation

**Action:** Implement the feature with clean, high-quality code

### 7.1 Implementation Guidelines

**Prompt for Copilot:**

```
Now let us write the most optimal and high-end code that would pass
the tests. You must ensure backwards compatibility, so all the tests
that pass in base mode must continue to pass. Do not break existing
code. You are allowed to modify it to implement the feature. Your
fix must pass all the tests we generated in the previous step. You
must not violate the core principles of the repository or go against
its guiding principles. You can modify the files directly.

Do not write any comments or docstrings or print statements in any
of the generated or modified files.

CRITICAL REQUIREMENTS:
- Solution must modify at least 3 files
- Solution must add at least 400 lines of code
- Solution must not break any existing tests
- Solution must follow existing code style and patterns exactly
- No AI slop (verbose, over-commented, auto-generated boilerplate)
- No speculative defensive code not required by the spec
- No unrelated changes (formatting, refactors)
- No new dependencies requiring internet at runtime
- Do not modify the Dockerfile
- Public APIs remain stable unless spec requires changes
- No dead code — every line, symbol, export, and variable must be
  used. If you add a symbol/constant/helper, it MUST be imported
  and used somewhere in the solution. Remove anything unused.
```

**Code Quality:**
- Follow repository's existing style and conventions exactly
- No comments or docstrings (clean code only)
- Proper formatting with correct newlines
- Type-safe implementation (where applicable)
- Extend existing APIs, don't replace them
- Write purposeful code — every line should have intent
- Code should look like a senior maintainer wrote it
- **No dead code** — every export, symbol, constant, and helper function must be used. An unused `export const foo = Symbol(...)` that is never imported anywhere is dead code and will be flagged.

**Critical Formatting Rules:**
- Closing braces must have newlines before next statement
- No joined lines (e.g., `} if (...)` is WRONG)
- Consistent indentation matching repository style
- Proper spacing around operators and keywords

**Example of CORRECT formatting:**

```typescript
if (condition) {
    // logic
}

if (anotherCondition) {
    // logic
}
```

**Example of INCORRECT formatting:**

```typescript
if (condition) {
    // logic
} if (anotherCondition) {
    // logic
}
```

**CRITICAL AMBIGUITY CHECKS:**
- Remove or do not add verbose section comments (e.g., `// ---- find the opening....`)
- Add documentation matching repository style (JSDoc, docstrings, etc.) only if the repo uses them
- Use descriptive variable names instead of single letters for readability
- Extract helper functions wherever possible
- Replace magic strings with constants
- Solution must not have any tests in it
- Solution must not include Dockerfile modifications

### 7.2 Scope Requirements

```
┌──────────────────────────────────────────────────────────────┐
│              MINIMUM SCOPE THRESHOLDS                         │
│                                                              │
│  Measured as MEDIAN across successful agent runs:            │
│                                                              │
│  • Modifies at least 3 FILES                                 │
│  • Requires at least 100 AGENT STEPS                         │
│  • Adds at least 400 LINES OF CODE                           │
│                                                              │
│  DOES NOT QUALIFY:                                            │
│  ✗ Single-file fixes                                         │
│  ✗ Trivial CRUD additions                                    │
│  ✗ Narrow, localized changes                                 │
│  ✗ Simple config changes                                     │
│                                                              │
│  ⚠️  400 LOC is a HARD MINIMUM — a blocking rejection.       │
│  If your solution is under 400 LOC, the challenge CANNOT     │
│  be accepted regardless of quality. Verify LOC count BEFORE  │
│  submitting. If under 400, expand feature scope (Step 2).    │
└──────────────────────────────────────────────────────────────┘
```

### 7.3 Solution Validation

```bash
# Apply solution on top of tests
git checkout <commit-sha>
git apply test.patch
git apply solution.patch

# Run new tests (must now pass)
./test.sh new

# Run base tests (must still pass — no regressions)
./test.sh base

# Verify scope
git diff --stat          # Check: 3+ files modified
git diff --shortstat     # Check: 400+ insertions

# Check formatting (no joined lines)
grep -n '} [a-z]' solution.patch  # Should return nothing

# Check for dead code
# Search for any new exports/symbols in the solution
# and verify each one is imported/used somewhere
grep -n 'export' solution.patch | while read line; do
  echo "Verify this export is used: $line"
done
```

**Expected:**
- `./test.sh new` → ALL PASS ✅
- `./test.sh base` → ALL PASS ✅ (no regressions)
- 3+ files modified
- 400+ lines added
- Clean application with no conflicts
- No dead code (every export/symbol is used)

---

## Step 8: Patch Generation

### 8.1 Generate Patches

**test.patch:**
```bash
git add test.sh test/path/to/new-feature.test.ts
git diff --cached > test.patch
```

**solution.patch:**
```bash
git add src/file1.ts src/file2.ts src/file3.ts ...
git diff --cached > solution.patch
```

**Verify patches:**
```bash
# Check formatting (no joined lines)
grep -n '} [a-z]' solution.patch  # Should return nothing

# Count lines
wc -l test.patch solution.patch

# Verify they don't conflict
git checkout <commit-sha>
git apply test.patch
git apply solution.patch
echo "No conflicts: $?"  # Must be 0
```

### 8.2 Patch Rules

**test.patch must contain:**
- ONLY test changes — zero implementation code
- test.sh file (mode 100755)
- New test file(s)
- No modifications to production/source code

**solution.patch must contain:**
- ONLY implementation changes — zero test code
- No Dockerfile modifications
- No new dependencies requiring internet at runtime
- Proper formatting throughout
- No dead code (unused symbols, exports, or helpers)

**Patches must NOT conflict with each other.**

---

## Step 9: Dockerfile Generation

**Action:** Generate a Dockerfile for the development environment

**Prompt for Copilot:**

```
I want you to go through the entire working directory to first get
context of the project, what it is about, and its structure. Then
write a Dockerfile that sets up the project to run locally as a
development environment.

Find ALL existing test suites. We will call base tests first.
Inspect the output of running the base tests and give me feedback.
Do not write any tests, just the Dockerfile.

Provide the complete Dockerfile:
- Create a Dockerfile that sets up the development environment
- Include all necessary dependencies, tools, and configurations
- Make sure it's self-contained and reproducible
- Pre-install any additional dependencies the solution will need
  (required because container runs with --network none)

Tests will be run like:
docker run --rm --network none image-name bash -c "bash test.sh base"
docker run --rm --network none image-name bash -c "bash test.sh new"

Dockerfile must NOT do anything to or about test.sh.
Dockerfile must NOT run tests or scripts during build.
```

**Dockerfile Requirements:**

The Dockerfile must create a development environment with all dependencies installed and ready to run tests, without hardcoded credentials or unsafe operations.

⚠ **Critical Requirements:**
- MUST use `public.ecr.aws/x8v8d7g8/mars-base:latest` as base image — NO EXCEPTIONS
- NO other base images (no Alpine, no custom images)
- NO hardcoded secrets or credentials
- NO malicious or unsafe operations
- Must work with `--network none` at runtime
- ALL dependencies installed at BUILD time
- Must work WITHOUT test.patch or solution.patch applied
- Repository cloned/copied at exact commit hash
- `/bin/bash` entrypoint via `CMD ["/bin/bash"]`

**Dockerfile Template:**

```dockerfile
FROM public.ecr.aws/x8v8d7g8/mars-base:latest
WORKDIR /app
COPY . .
RUN <package-manager-install>
CMD ["/bin/bash"]
```

**Language-Specific Examples:**

**Python:**
```dockerfile
FROM public.ecr.aws/x8v8d7g8/mars-base:latest
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["/bin/bash"]
```

**TypeScript/JavaScript (npm):**
```dockerfile
FROM public.ecr.aws/x8v8d7g8/mars-base:latest
WORKDIR /app
COPY . .
RUN npm install
CMD ["/bin/bash"]
```

**TypeScript/JavaScript (bun):**
```dockerfile
FROM public.ecr.aws/x8v8d7g8/mars-base:latest
WORKDIR /app
COPY . .
RUN bun install
CMD ["/bin/bash"]
```

**Go:**
```dockerfile
FROM public.ecr.aws/x8v8d7g8/mars-base:latest
WORKDIR /app
COPY . .
RUN go mod download
CMD ["/bin/bash"]
```

**Rust:**
```dockerfile
FROM public.ecr.aws/x8v8d7g8/mars-base:latest
WORKDIR /app
COPY . .
RUN cargo fetch
CMD ["/bin/bash"]
```

⚠️ **Don't install package managers** — the mars-base image includes pip, uv, poetry, pdm, pipx, rye, npm, pnpm, yarn, bun, Go, and common build tools. Installing packages is OK (`npm install`, `pip install`). Don't install package managers themselves via curl/apt.

⚠️ **Don't run tests or scripts** — Dockerfile is a development environment only. Tests run manually via `test.sh`.

⚠️ **Dockerfile must NOT do anything to or about test.sh** — The test.sh is applied separately via patch.

**The container runs with `--network none` during evaluation. Any dependency not baked into the image will not be available. Always build and run tests locally with network disabled.**

---

## Step 10: Workflow Validation

**Action:** Test the complete workflow end-to-end

### 10.1 Full Workflow Test

```bash
# ═══════════════════════════════════════════
# PHASE 1: CLEAN STATE
# ═══════════════════════════════════════════
git clone <repository-url> /tmp/olympus-validation
cd /tmp/olympus-validation
git checkout <commit-sha>

# ═══════════════════════════════════════════
# PHASE 2: BUILD DOCKER IMAGE
# ═══════════════════════════════════════════
docker build -t olympus-challenge .

# ═══════════════════════���═══════════════════
# PHASE 3: APPLY TEST PATCH & VALIDATE
# ═══════════════════════════════════════════
git apply test.patch
chmod +x test.sh

# Base tests must PASS
docker run --rm --network none olympus-challenge \
  bash -c "bash test.sh base"

# New tests must FAIL (no solution yet)
docker run --rm --network none olympus-challenge \
  bash -c "bash test.sh new"

# Determinism check (run 5 times)
for i in {1..5}; do
  echo "=== Run $i ==="
  docker run --rm --network none olympus-challenge \
    bash -c "bash test.sh new"
  echo "Exit: $?"
done

# ═══════════════════════════════════════════
# PHASE 4: APPLY SOLUTION & VALIDATE
# ═══════════════════════════════════════════
git apply solution.patch

# Rebuild with solution
docker build -t olympus-challenge-solved .

# New tests must now PASS
docker run --rm --network none olympus-challenge-solved \
  bash -c "bash test.sh new"

# Base tests must STILL PASS (no regressions)
docker run --rm --network none olympus-challenge-solved \
  bash -c "bash test.sh base"

# ═══════════════════════════════════════════
# PHASE 5: SCOPE VERIFICATION
# ═══════════════════════════════════════════
git diff --name-only   # Must show 3+ files
git diff --shortstat   # Must show 400+ insertions

# ═══════════════════════════════════════════
# PHASE 6: INSPECT DIFFS
# ═══════════════════════════════════════════
# Review all changes in your IDE's source control view
# or via git diff to verify:
# - No unrelated changes
# - No AI slop
# - Code follows repo patterns
# - No unnecessary defensive code
# - No dead code (unused exports, symbols, constants)
git diff               # Review full diff
git diff --stat        # Review changed files summary

# ═══════════════════════════════════════════
# PHASE 7: CONFLICT CHECK
# ═══════════════════════════════════════════
git checkout <commit-sha>
git apply test.patch
git apply solution.patch
echo "No conflicts: $?"  # Must be 0

# ═══════════════════════════════════════════
# PHASE 8: FORMATTING CHECK
# ═══════════════════════════════════════════
grep -n '} [a-z]' solution.patch  # Should return nothing

# ═══════════════════════════════════════════
# PHASE 9: TEST-DESCRIPTION ALIGNMENT AUDIT
# ═══════════════════════════════════════════
# For each test in your test file(s):
# 1. Read the test name and assertions
# 2. Find the corresponding behavior in the problem description
# 3. If no corresponding behavior exists: either add it to the
#    description or remove the test
# 4. Verify all assertions are STRONG (specific values, not type checks)
#
# This prevents the #1 reviewer rejection reason:
# "Tests check undescribed behavior"
```

---

## Step 11: Test Patch Creation — Format Reference

**CRITICAL TEST.PATCH CREATION RULES**

### Test Patch Format

**Part 1: Test Runner Script (test.sh)**

```diff
diff --git a/test.sh b/test.sh
new file mode 100755
index 0000000..e8a3c91
--- /dev/null
+++ b/test.sh
@@ -0,0 +1,18 @@
+#!/bin/bash
+set -e
+
+case "$1" in
+  base)
+    # Run existing tests - must pass at base commit
+    <test-runner> <existing-test-paths>
+    ;;
+  new)
+    # Run new feature tests - must fail before solution
+    <test-runner> <new-test-paths>
+    ;;
+  *)
+    echo "Usage: ./test.sh {base|new}"
+    exit 1
+    ;;
+esac
+
```

**Part 2: New Test Suite**

```diff
diff --git a/tests/new-feature.test.ts b/tests/new-feature.test.ts
new file mode 100644
index 0000000..c3f5e8d
--- /dev/null
+++ b/tests/new-feature.test.ts
@@ -0,0 +1,50 @@
+import { describe, it, expect } from '<test-framework>';
+import { FeatureUnderTest } from '../src/feature';
+
+describe('New Feature', () => {
+  it('should handle basic functionality', () => {
+    const result = FeatureUnderTest.execute(validInput);
+    expect(result).toEqual(expectedOutput);
+  });
+
+  it('should handle edge case with empty input', () => {
+    const result = FeatureUnderTest.execute('');
+    expect(result).toEqual(emptyExpectedOutput);
+  });
+
+  it('should throw error for invalid input', () => {
+    expect(() => FeatureUnderTest.execute(invalidInput))
+      .toThrow(ExpectedError);
+  });
+});
+
```

---

## Step 12: Final Validation & Submission

### 12.1 Pre-Submission Checklist

**PROBLEM.md / Problem Description:**
- [ ] Repository URL and commit SHA specified
- [ ] Problem description ≤150 words (≤200 max)
- [ ] Behavioral focus (WHAT, not HOW)
- [ ] No exact API signatures prescribed (behavioral descriptions instead)
- [ ] No redundant statements restating obvious defaults or the title
- [ ] All ambiguous behaviors explicitly resolved (failure modes, edge cases)
- [ ] Every behavior the tests check is described in the problem
- [ ] Test Assumptions section included (if new public surfaces)
- [ ] Section headers are natural and human-readable (not "Agent Instructions" / "Test Assumptions")
- [ ] No implementation details (unless behavior is non-obvious)
- [ ] Problem is realistic and fits repo's design philosophy
- [ ] Problem is HARD — AI agents should struggle
- [ ] No existing PR solves this problem (searched open AND closed)
- [ ] Not fundamentally flawed or unfixable without a full rewrite
- [ ] Text contains only valid ASCII characters (no smart quotes, em dashes, or non-ASCII unicode)
- [ ] The agent that solves it should return a message between 80 - 100 

**test.patch:**
- [ ] Contains: test.sh + new test file(s) ONLY
- [ ] test.sh is executable (mode 100755)
- [ ] Uses deselection approach (no inline skips)
- [ ] Comprehensive test coverage (happy path + edge cases + errors)
- [ ] All tests deterministic (no network, no timing, no randomness)
- [ ] Tests validate behavior via public APIs, not internals
- [ ] Tests follow repo's framework, naming, and folder conventions
- [ ] **Every test maps to a behavior described in the problem description**
- [ ] **No redundant tests** (each test verifies a distinct behavior/edge case)
- [ ] **All assertions are strong** (specific values, not type checks or truthiness)
- [ ] No comments, no docstrings, no print statements

**solution.patch:**
- [ ] Proper formatting (no joined lines)
- [ ] No comments or docstrings (clean code only)
- [ ] Extends existing APIs, doesn't break them
- [ ] Type-safe implementation
- [ ] Modifies 3+ files
- [ ] Adds 400+ lines of code
- [ ] No AI slop (verbose, over-commented boilerplate)
- [ ] No speculative defensive code
- [ ] No unrelated changes
- [ ] **No dead code** (every export, symbol, constant, and helper is used)
- [ ] No Dockerfile modifications
- [ ] No new runtime network dependencies

**Dockerfile:**
- [ ] Uses `public.ecr.aws/x8v8d7g8/mars-base:latest`
- [ ] Standard format (WORKDIR, COPY, install, CMD)
- [ ] No test execution in build
- [ ] All dependencies installed at build time
- [ ] Works with `--network none` at runtime
- [ ] Does not reference test.sh

**Diffs Inspected:**
- [ ] Reviewed all changes in IDE source control view or via `git diff`
- [ ] No unrelated edits, refactors, or formatting changes
- [ ] Code follows existing repo patterns and conventions
- [ ] No unnecessary defensive code or AI slop
- [ ] No dead code (unused exports, symbols, variables)

**Difficulty Validated:**
- [ ] Challenge is hard — AI agents should struggle and rarely pass
- [ ] Platform difficulty thresholds monitored during creation
- [ ] At least one agent solved the challenge (solvability gate passed)
- [ ] Scope thresholds met (3+ files, 100+ steps message, 400+ LOC median)
- [ ] Difficulty comes from genuine complexity, not ambiguity or vagueness

**Test-Description Alignment (prevents most common rejection):**
- [ ] Read each test name and assertion
- [ ] Confirmed each test corresponds to a described behavior
- [ ] Confirmed no test checks undescribed behavior
- [ ] Confirmed all assertions verify specific expected values
- [ ] Confirmed no redundant tests exist

**Scoring:**
- [ ] Reviewers grade 21 checklist items: Problem (1–7), Tests (8–15), Solution (16–21)
- [ ] Must score 5/7 or above to be accepted
- [ ] Higher quality = higher payout ($250–$350)

### 12.2 Solvability Gate

```
┌──────────────────────────────────────────────────────────────┐
│  CANNOT BE BYPASSED:                                          │
│                                                              │
│  At least ONE AI agent must successfully solve your           │
│  challenge before you can submit.                             │
│                                                              │
│  The platform shows difficulty thresholds during creation.    │
│  Monitor them closely.                                        │
│                                                              │
│  If top-tier models pass with a high success rate,            │
│  your challenge is NOT hard enough.                           │
└──────────────────────────────────────────────────────────────┘
```

### 12.3 Token Management

**How Tokens Work:**
- New contributors start with an initial token balance
- Finalized approvals earn bonus tokens (reward varies by tier)
- Tokens replenish hourly based on your contributor tier
- Your contributor tier is determined by your approval rate and number of finalized approvals
- Higher tier = faster replenishment + larger bonuses
- Running checks consumes tokens — be deliberate
- Editing after checks makes results **stale** — must rerun (costs more tokens)
- Fix ALL issues in ONE pass before rerunning

```
TOKEN STRATEGY:
❌ Edit → Check → Edit → Check → Edit → Check (drains tokens fast)
✅ Edit → Full local self-review → Fix everything → Check ONCE
```

### 12.4 Bypassing Failing Checks

- You CAN bypass failing checks by providing a written reason
- Only bypass if failure is genuinely unfair or incorrect
- **Solvability CANNOT be bypassed** — at least one agent must solve it
- Legitimate failures will be caught during review and sent back for revision
- Bypassed submissions are **visible to reviewers** — make sure your reasoning is sound

---

## Step 13: Quality Checklist (21 Items)

### Category A: Problem Description (Items 1–7)

| # | Item | ✅ Pass | ❌ Fail |
|---|------|---------|---------|
| 1 | Requirements complete and self-contained | Everything needed is in the description | Important context missing |
| 2 | No ambiguities, fully deterministic | One correct interpretation; failure modes specified | Vague, open to interpretation, or ambiguous edge cases |
| 3 | Concise and not prescriptive | Describes what, not how; no exact signatures | Prescribes implementation or gives away API signatures |
| 4 | Matches real-world repo scope | Realistic issue | Unrealistic scope |
| 5 | Aligns with repo design philosophy | Fits existing patterns | Contradicts conventions |
| 6 | No irrelevant context | Focused; no redundant/obvious statements | Unnecessary narrative or restating defaults |
| 7 | Clear writing and formatting | Structured sections with natural headers | Unstructured wall of text or machine-generated headers |

### Category B: Tests (Items 8–15)

| # | Item | ✅ Pass | ❌ Fail |
|---|------|---------|---------|
| 8 | New tests highlight missing behavior | Fail on base, pass after solution | Already pass without changes |
| 9 | Tests are deterministic | Stable across runs | Timing/randomness/ordering |
| 10 | Assertions verify correct output | Specific expected values | Weak conditions like `typeof v === 'number'` or `length > 0` |
| 11 | Tests validate behavior, not internals | Public APIs | Private helpers |
| 12 | Tests follow repo structure | Match conventions | Different framework |
| 13 | Cover behavior and edge cases | Success + failure paths | Only happy path |
| 14 | Test suite is concise | Focused, non-redundant; each test covers distinct behavior | Bloated, repetitive, or multiple tests for same logic at different scales |
| 15 | No unspecified behavior tested | Every test maps to problem spec | Tests check behavior not described in problem |

### Category C: Solution & Code (Items 16–21)

| # | Item | ✅ Pass | ❌ Fail |
|---|------|---------|---------|
| 16 | Solution meets all requirements | Every behavior implemented | Missing features |
| 17 | No regressions, follows patterns | Clean, idiomatic | Bugs or pattern violations |
| 18 | No unexplained defensive code | Only what spec requires | Speculative guards |
| 19 | No irrelevant changes | Task-related only; no dead code | Unrelated edits or unused exports/symbols |
| 20 | API contracts stable | Unchanged unless spec requires | Breaking changes |
| 21 | No AI slop | Purposeful code | Over-commented boilerplate |

---

## Key Lessons & Common Pitfalls

1. **Difficulty Is Non-Negotiable**: If top-tier AI agents pass your challenge easily, it will be rejected. Make it HARD. Difficulty must come from genuine complexity — not ambiguity, missing info, or vagueness.

2. **Scope Is Non-Negotiable**: 3+ files, 400+ LOC, 100+ agent steps. Single-file fixes don't qualify. **Verify LOC count before submitting** — 400 LOC is a hard minimum that causes automatic rejection if missed. If your solution is under 400 LOC, go back to Step 2 and expand the feature scope before writing tests.

3. **Deselection > Inline Skips**: Exclude problematic test files in test.sh, don't use `it.skip()`.

4. **Formatting Matters**: Closing braces must have proper newlines — affects code quality score.

5. **README Must Be Behavioral**: Focus on WHAT, not HOW. Remove all implementation details (unless behavior is non-obvious — then you CAN include implementation guidance for clarity). **Never prescribe exact function signatures, generic type parameters, or parameter names** — describe the interface behavior instead.

6. **Test Assumptions = API Surface Only**: Don't include framework conventions or existing interface contracts. Don't prescribe exact signatures — describe behavioral contracts.

7. **Deterministic Tests Only**: No network, no timing, no randomness, no execution order dependence.

8. **Clean Patches**: No comments, no docstrings, proper formatting throughout, no AI slop.

9. **Search PRs Thoroughly**: An existing PR solving your problem = instant rejection. Search open AND closed PRs with multiple keyword variations.

10. **Misaligned Features Get Rejected**: Your challenge must make sense within the repo. Challenges that feel bolted on or disconnected from the project's purpose get rejected — this is more common than you'd think.

11. **No Copy-Paste Challenges**: Each challenge must require genuinely distinct reasoning. "Add play button" then "add pause button" with the same structure = rejected.

12. **Self-Review Like a Reviewer**: Check every single one of the 21 checklist items yourself before submitting. Catching issues early saves revision cycles and lets you ship more challenges faster.

13. **Token Conservation**: Never run checks on every small tweak. Fix everything locally, check once. Editing after checks marks results as stale — costs more tokens to rerun.

14. **Partial Failure Is OK**: In `./test.sh new` mode (without solution), some backward-compatibility tests may pass — this is acceptable as long as the overall exit code is non-zero.

15. **Inspect Your Diffs**: Always review changes in your IDE's source control view or via `git diff`. Look for unrelated changes, AI slop, pattern violations, and unnecessary defensive code.

16. **Fundamentally Flawed = Rejected**: If your challenge is fundamentally broken or unfixable without a complete rewrite, it will be rejected outright. Self-review thoroughly to catch structural issues before submitting.

17. **Difficulty Sweet Spot**: Your challenge must be hard enough that top-tier AI agents struggle, but solvable enough that at least one agent can complete it. Monitor the platform's difficulty thresholds during creation to stay in the sweet spot.

18. **Tests Must Only Check Described Behavior**: If your tests verify behavior not mentioned in the problem description, agents will consistently fail — and reviewers will reject it. This is the #1 cause of challenge rejection. For every test, ask: "Is this behavior stated or clearly implied in the problem description?" If not, either add the behavior to the description or remove the test. When 50%+ of failing agents fail on the same tests, those tests almost certainly check undescribed behavior.

19. **No Redundant Tests**: Each test must verify a distinct behavior or edge case. Multiple tests that exercise the same logic at different scales (e.g., depth 1, depth 2, depth 5) should be consolidated into a single parametric test. Tests whose inputs are subsets of other tests' inputs are redundant. Ask: "Would these two tests catch different bugs?" If not, keep only one.

20. **Strong Assertions Only**: Every assertion must verify a specific expected value. `expect(v).toBe(42)` is strong. `expect(typeof v).toBe('number')` is weak — it passes for any number, not just the correct one. Reviewers flag weak assertions, and they indicate tests that don't actually verify correctness.

21. **No Dead Code in Solutions**: Every export, symbol, constant, and helper function in your solution must be imported and used. An unused `export const foo = Symbol('bar')` that nothing references is dead code. Reviewers flag it, and it signals low solution quality. After implementing, grep for every new export/symbol and verify it appears in an import statement elsewhere.

22. **Remove Redundant Statements from Descriptions**: Don't restate what the title already says (e.g., "Add a recursive export" when the title is "Implement P.recursive"). Don't restate default behavior of the framework (e.g., "usable in .with() clauses" when all patterns already work that way). Every sentence in the description should add new information.

23. **Resolve All Ambiguities Explicitly**: When a feature has multiple possible behaviors on failure/edge cases (e.g., "return false" vs "throw an error"), the description MUST state which one is expected. Agents cannot guess, and guessing wrong causes consistent failures that reviewers attribute to a bad description, not insufficient difficulty.

24. **Use Natural Section Headers**: Headers like "Agent Instructions" and "Test Assumptions" sound machine-generated and are flagged by reviewers. Use natural alternatives: "Constraints", "Behavior Details", "Interface Contract", "Edge Cases". The description should read like something a senior engineer wrote in a GitHub issue.

25. **Validate LOC Early — Before Writing Tests**: Before investing time in tests and solution, write a rough implementation outline and count estimated LOC. If the estimate is under 500 (giving buffer for the 400 minimum), expand the feature scope immediately. It's much cheaper to expand scope before writing tests than to rewrite everything after a reviewer rejects for insufficient LOC.

**Acceptable submissions** meet all hard requirements, demonstrate high quality across Problem, Tests, and Solution, and present a realistic, challenging, and clean challenge.

**Rejectable submissions** include: an existing PR already solves the problem, made-up or nonsensical features that don't fit the project, challenges that are fundamentally flawed or unfixable without a full rewrite, tests that check undescribed behavior, solutions under 400 LOC, or descriptions that prescribe exact API signatures.

This proven workflow ensures high-quality challenge submissions that pass review and maximize your payout ($250–$350).