# QTest Test Case Writing Guidelines

Guidelines for writing consistent, clear, and execution-ready test cases specifically for QTest and QTest MCP generation workflows.

---

## 🎯 CRITICAL RULES (Apply First)

### Rule 0: Requirement Analysis (Before Writing Any Test Case)

**MANDATORY FIRST STEP:** Before generating test cases, you must:

1. **List ALL functional requirements** from the user story
2. **Identify validation rules** (mandatory fields, formats, character limits, thresholds)
3. **Map each requirement** to positive, negative, and edge case scenarios
4. **Identify consolidation opportunities** where multiple variants yield the same outcome

---

### Rule 1: Coverage Requirements & Traceability

**⚠️ NON-NEGOTIABLE:** Every functional requirement listed in the story must map to at least one test case. Do not skip requirements.

For each functional requirement, generate test cases covering:

| Scenario Type | Definition                                                        | Required |
| ------------- | ----------------------------------------------------------------- | -------- |
| **Positive**  | Valid inputs / happy path                                         | ✅ YES   |
| **Negative**  | Invalid inputs, missing data, incorrect credentials, failures etc | ✅ YES   |
| **Edge Case** | Boundary values, thresholds, case-sensitivity, special chars etc  | ✅ YES   |

#### Testing Techniques to Apply

**✅ Equivalence Partitioning** — Partition input ranges into valid and invalid classes and cover each class at least once.

**✅ Boundary Value Analysis** — For numerical or length-based limits, include test cases for:

- **N−1** (just below threshold)
- **N** (at threshold)
- **N+1** (just above threshold)

> **Example:** Min password length = 8 → Test with 7, 8, and 9 characters

**✅ Threshold Rules** — For any rate or count limit, test:

- **Just-below** (no trigger)
- **At-limit** (trigger occurs)
- **Just-above** (behavior after trigger)

> **Example:** Lockout after 5 failed attempts:
>
> - 4th attempt (no lock)
> - 5th attempt (lock triggers)
> - 6th attempt (locked state confirmed)

**✅ Case-Sensitivity Rules** — When a requirement specifies case‑insensitive behavior:

- Include variants: UPPERCASE, lowercase, MixedCase
- All variants must confirm identical system behavior

---

### Rule 2: Consolidation of Equivalent Flows (CRITICAL)

**When multiple inputs/actions lead to the SAME expected outcome, do NOT create separate test cases.**

Instead, create **ONE consolidated test case** and list variants as **separate test steps**.

#### Pattern to Use:

```
Title: Verify that <expected outcome> in the following cases:

Test Steps:
1. <Variant A> — Expected: <same outcome>
2. <Variant B> — Expected: <same outcome>
3. <Variant C> — Expected: <same outcome>
```

#### Examples:

#### ❌ WRONG (Multiple Redundant Test Cases):

```
❌ TC1: Verify that an error message is displayed when wrong password is entered
❌ TC2: Verify that an error message is displayed when wrong email is entered
❌ TC3: Verify that an error message is displayed when email is empty
```

#### ✅ CORRECT (Consolidated with Steps):

```
✅ TC1: Verify that an appropriate error message is displayed in the following cases:

Test Steps:
1. Wrong password is entered — Expected: Error message displayed
2. Wrong email is entered — Expected: Error message displayed
3. Email field is left empty — Expected: Error message displayed
```

#### When to Consolidate:

| Scenario                                         | Action          |
| ------------------------------------------------ | --------------- |
| Same outcome, different invalid inputs           | ✅ Consolidate  |
| Same outcome, multiple UI elements/methods       | ✅ Consolidate  |
| Same outcome, different validation criteria      | ✅ Consolidate  |
| **Same error message, different trigger causes** | ✅ Consolidate  |
| **Boundary values testing same threshold**       | ✅ Consolidate  |
| Different outcomes                               | ❌ Separate TCs |
| **Positive validation vs Negative scenarios**    | ❌ Separate TCs |

#### Boundary Value Consolidation (N-1, N, N+1)

When testing boundary values that validate the SAME threshold behavior, consolidate into ONE test case:

**❌ WRONG (3 Separate TCs):**

```
❌ TC1: Verify that a token entered at 29 seconds is accepted
❌ TC2: Verify that a token entered at 30 seconds is handled according to policy
❌ TC3: Verify that a token entered at 31 seconds is rejected
```

**✅ CORRECT (1 Consolidated TC):**

```
✅ TC1: Verify that the 30-second token rotation policy is enforced correctly at the following boundary values:

Test Steps:
1. Enter token at 29 seconds (N-1) — Expected: Token is accepted
2. Enter token at 30 seconds (N) — Expected: Token rotation occurs
3. Enter token at 31 seconds (N+1) — Expected: Token is rejected as expired
```

---

### Rule 2.1: Separate Positive Validation from Error Scenarios

**Always create SEPARATE test cases for:**

1. **Positive validation** (valid input accepted)
2. **Consolidated negative/error scenarios** (invalid inputs rejected)

#### Pattern:

```
✅ TC1 (Positive): Verify that the "Token" field accepts exactly 6 digits

✅ TC2 (Negative - Consolidated): Verify that validation error is displayed in the "Token" field in the following cases:
   1. Fewer than 6 digits entered — Expected: Error displayed
   2. More than 6 digits entered — Expected: Error displayed
   3. Non-numeric characters entered — Expected: Error displayed
   4. Field left empty — Expected: Error displayed
```

#### ❌ DO NOT mix positive and negative in one consolidated TC:

```
❌ Verify that the token field behaves correctly:
   1. Valid 6-digit token — Expected: Accepted  ← Different outcome!
   2. Invalid token — Expected: Error           ← Different outcome!
```

---

## Field Population Rules

### Mandatory Field Values

1. **Description field must ALWAYS be an empty string `" "`**
   - Leave it EMPTY `" "` for all test cases
   - All behavior must be captured in the Title

2. **Test Steps Population:**
   - **Single-Action:** Follow the logic in Rule 7A to provide a concise validation point.
   - **Multi-Action/Consolidation:** Use detailed steps as per Rule 7B below

3. **Default Structure:**
   ```
   Title → Required (always starts with "Verify that")
   Preconditions → Only if needed
   Test Steps → Placeholder step OR detailed steps
   Description → Always empty string " "
   ```

---

## Core Writing Rules

### 3. Title & Naming Conventions

#### A. Always Start with "Verify that"

Ensures clarity on the action being validated.

- ✅ Verify that the "Save" button saves the dashboard when clicked
- ❌ Save button works

#### B. Keep Titles Clear, Concise, and Grammatically Correct

- Avoid vague or generic statements
- Always specify the exact UI element and action
- ✅ Verify that the "Save" button saves the dashboard when clicked
- ❌ Verify that the save button works

#### C. Place UI Element Names in Quotation Marks

- "Submit" button
- "Login" page
- "Configuration" modal
- "Email" field

#### D. Title Ending Punctuation

**Title ending depends on whether test steps are present:**

| Test Steps                              | Title Ending | Example                                                                     |
| --------------------------------------- | ------------ | --------------------------------------------------------------------------- |
| **No steps** (placeholder)              | Period (`.`) | Verify that the "Save" button saves the dashboard when clicked.             |
| **Has steps** (consolidated/multi-step) | Colon (`:`)  | Verify that the "Configuration" modal can be closed in the following cases: |

---

### 4. Include Preconditions When Needed

State what conditions must be true before running the test.

**INCLUDE preconditions when:**

- A specific system state must exist (e.g., user logged in, item already saved)
- The test requires data setup (e.g., "User has items in Wishlist")
- The condition differentiates this test from others (e.g., guest vs logged-in flows)

**OMIT preconditions when:**

- The condition is obvious from the test title or steps
- The test starts from a default/neutral state
- No special setup is required

**Correct:**

- Verify that the "Add to Cart" button is visible when a product is selected
  - **Precondition:** A product must be selected

**Incorrect (redundant precondition):**

- Verify that the "Heart" icon animation completes within 200ms
  - ❌ Precondition: User is viewing a product ← Obvious from steps

#### Precondition Writing Style

Preconditions must describe the required **system state** as actionable setup instructions. Do NOT quote UI text verbatim or restate the requirement.

**❌ WRONG (quoting UI text verbatim):**

- Precondition: The widget is displaying "There was an issue retrieving the data. Refresh or try again later."

**✅ CORRECT (actionable state description):**

- Precondition: Provided the error state was due to temporary failure

**❌ WRONG (restating the requirement):**

- Precondition: The user has entered invalid credentials 5 times and the error "Account locked" is displayed

**✅ CORRECT (concise state):**

- Precondition: The account is in a locked state after exceeding failed login attempts

---

### 5. Handling Multiple Outcomes in Test Cases

#### A. Unrelated Behaviors → Split into Separate Test Cases

Do not chain unrelated behaviors in a single test case.

**❌ Incorrect:**

- Verify that the user can log in and the dashboard loads and the profile icon is visible

**✅ Correct (split):**

- Verify that the user is redirected to the "Dashboard" after successful login
- Verify that the "Dashboard" loads after login
- Verify that the profile icon is visible after login

#### B. Single Action with Multiple Related Outcomes → Use Consolidated Steps

When **ONE action produces MULTIPLE related outcomes**, do NOT use "and" in the title. Instead, use a consolidated step format.

**❌ WRONG (using "and" to join outcomes):**

```
Verify that clicking the "Heart" icon saves the item and fills the icon with color
```

**✅ CORRECT (consolidated step format):**

```
Title: Verify the following behavior on clicking the "Heart" icon:

Test Steps:
1. Item is saved — Expected: Item appears in Wishlist
2. Heart icon visual state changes — Expected: Icon fills with color
```

#### Pattern:

```
Title: Verify the following behavior on <action>:

Test Steps:
1. <Outcome A> — Expected: <specific result>
2. <Outcome B> — Expected: <specific result>
```

#### Decision Table:

| Scenario                                      | Action                          |
| --------------------------------------------- | ------------------------------- |
| Single action → Multiple UI changes           | ✅ Use consolidated steps (5B)  |
| Single action → Data change + Visual feedback | ✅ Use consolidated steps (5B)  |
| Single action → Multiple options displayed    | ✅ Use consolidated steps (5B)  |
| Unrelated actions chained together            | ❌ Split into separate TCs (5A) |

**Example 2 (Multiple Options Displayed):**

**❌ WRONG:** `Verify that a guest user is prompted to log in or create an account`

**✅ CORRECT:**

```
Title: Verify the following prompts are displayed to a guest user when clicking the "Heart" icon:

Test Steps:
1. "Log In" option is displayed — Expected: Visible in the prompt
2. "Create Account" option is displayed — Expected: Visible in the prompt
```

---

### 6. For Conditional Flows, Use Clear "when/if… then…" Structure

Always state the condition and the expected result.

**Example:**

- Verify that when an invalid password is entered, an "Invalid credentials" error message is displayed

---

### 7. Step Complexity: Minimal vs. Detailed Steps

#### A. Single-Action Validation

For test cases where the **Title fully describes the validation**, generate exactly **ONE minimal placeholder step**:

```json
[{ "description": "-", "expected": "-" }]
```

**Use when:**

- Simple positive test (e.g., "Verify that the user is redirected to Dashboard after login")
- Single field validation without variants
- Basic UI element presence check

#### B. Detailed Multi-Step Validation

Generate **multiple detailed test steps** when:

1. **Multiple Interactions:** Sequence of distinct actions (e.g., fill form → submit → verify)
2. **Multiple Validation Options:** Testing several ways to achieve same result (per Rule 2)
3. **Explicit Test Data:** Specific input values required
4. **Conditional/State Flows:** State changes or environment-specific logic

#### C. Step Brevity Rule — Do NOT Repeat Title Context in Steps

When the **title already establishes the action, context, or location**, test steps must NOT repeat that information. Steps should contain ONLY the **variant being tested**, and expected results should contain ONLY the **concise outcome**.

**❌ WRONG (redundant — repeats title context in every step):**

```
Title: Verify that the following sections are displayed on the "Dashboard" when no non-default agent is activated:

Test Steps:
1. Check for the "Overview" section on the "Dashboard" — Expected: The "Overview" section is displayed on the "Dashboard"
2. Check for the "Agent KPIs" section on the "Dashboard" — Expected: The "Agent KPIs" section is displayed on the "Dashboard"
```

**✅ CORRECT (concise — title provides the frame, steps provide variants only):**

```
Title: Verify that the following sections are displayed on the "Dashboard" when no non-default agent is activated:

Test Steps:
1. "Overview" section — Expected: Displayed
2. "Agent KPIs" section — Expected: Displayed
```

**Rule:** If the title says _"the following X are Y on Z"_, then:

- **Step description** = only the specific X (the variant)
- **Expected result** = only Y (the outcome), not _"X is Y on Z"_
- **Steps must only list items matching the title's stated outcome.** Do NOT include items with a contradicting outcome (e.g., "Not displayed" steps inside a title that says "the following are displayed"). If you need to verify absence, create a separate TC with a title framed as "are **not** displayed."

**Example 1: Consolidation (Rule 2 - Multiple Options)**

```
Title: Verify that the "Configuration" modal can be closed in the following cases:

Test Steps:
1. "Cross" button is clicked — Expected: Modal closes
2. "Cancel" button is clicked — Expected: Modal closes
3. "Esc" key is pressed — Expected: Modal closes
```

**Example 2: Password Criteria (Multiple Validations)**

```
Title: Verify that a password with exactly 8 characters meeting all the following criteria is accepted:

Test Steps:
1. Contains 1 uppercase letter — Expected: Accepted
2. Contains 1 lowercase letter — Expected: Accepted
3. Contains 1 number — Expected: Accepted
4. Contains 1 special character — Expected: Accepted
```

**Example 3: Threshold Testing (Multiple Interactions)**

```
Title: Verify that the account is locked after 5 consecutive failed login attempts

Test Steps:
1. Enter incorrect credentials (Attempt 1) — Expected: Error displayed, account not locked
2. Enter incorrect credentials (Attempt 2) — Expected: Error displayed, account not locked
3. Enter incorrect credentials (Attempt 3) — Expected: Error displayed, account not locked
4. Enter incorrect credentials (Attempt 4) — Expected: Error displayed, account not locked
5. Enter incorrect credentials (Attempt 5) — Expected: Account locked message displayed
```

### 8. Every Test Case should Contain Subject, Action, and Expected Reaction, where applicable

Clearly write:

- **Subject** — the element/feature being tested
- **Action** — what the user does
- **Reaction** — what should happen

**Correct Example:**

- Verify that clicking the “Privacy Policy” link opens the Privacy Policy in a new tab.

**Incorrect:**

- Verify that clicking the "Login" button redirects the user. (_Expected reaction missing_)

---

## Anti-Patterns to Avoid

### ❌ DO NOT:

1. **Create duplicate test cases for the same outcome**
   - Wrong: Separate TCs for "empty email", "empty password", "both empty"
   - Right: One consolidated TC with test steps

2. **Skip requirements**
   - Every functional requirement needs coverage

3. **Ignore boundary values**
   - If min=8, test 7, 8, and 9

4. **Combine unrelated validations**
   - Each TC = one logical outcome

5. **Use vague language**
   - Wrong: "Verify login works"
   - Right: "Verify that the user is redirected to 'Dashboard' when valid credentials are entered"

6. **Forget to use quotation marks for UI elements**

7. **Separate boundary value tests that validate the same threshold**
   - Wrong: 3 TCs for N-1, N, N+1 separately
   - Right: 1 TC with 3 steps testing boundary values

8. **Mix positive and negative validations in one consolidated TC**
   - Wrong: One TC with "valid input accepted" AND "invalid input rejected"
   - Right: Separate TC for positive, consolidated TC for negatives

9. **Skip non-functional test cases**
   - Wrong: Only functional test cases generated
   - Right: Include security, performance, usability where applicable

10. **Vague Vague Consolidated Titles**

- Wrong: Verify the following functionality for recovery codes display:
- Right: Verify that recovery codes can be accessed via the following methods after MFA activation:

---

## Execution Checklist

Before submitting test cases, verify:

- ✅ All functional requirements from story are covered
- ✅ Each requirement has positive, negative, and edge cases
- ✅ Equivalent outcomes are consolidated into single TCs with steps
- ✅ Boundary values tested (N-1, N, N+1)
- ✅ Thresholds tested (just-below, at-limit, just-above)
- ✅ All titles start with "Verify that"
- ✅ UI elements are quoted
- ✅ Description field is empty string `" "`
- ✅ Test steps are either placeholder `"-"` OR detailed (not mix-and-match within same TC)
- ✅ Titles end with period (no steps) or colon (has steps)
- ✅ Positive validations are separate from negative/error consolidations
- ✅ Boundary value tests (N-1, N, N+1) consolidated into single TC with steps
- ✅ Non-functional test cases included (security, performance, usability)
- ✅ **Post-generation redundancy check passed** (see below)

### Post-Generation Redundancy Check

After generating all test cases, perform a **final redundancy sweep** before submitting:

1. **Cross-TC overlap:** If a TC's validation is already **implicitly covered** by the steps of another TC, remove the redundant one.
2. **Non-functional vs Functional overlap:** If a non-functional TC (e.g., usability: "bars are visually distinct") is already validated within a functional TC's steps (e.g., "widget displays metrics as horizontal bar chart"), drop the non-functional TC.

**Examples of redundancy to catch:**

| Redundant TC                             | Already Covered By                                                        | Action    |
| ---------------------------------------- | ------------------------------------------------------------------------- | --------- |
| "Bars are visually distinct and labeled" | "Widget displays metrics in horizontal bar chart" (steps verify each bar) | ❌ Remove |
| "Auto-refresh BVA at 4:59/5:00/5:01"     | "Widget refreshes via: auto-refresh after 5 min, on open, manual button"  | ❌ Remove |

---

## Non-Functional Test Case Requirements

In addition to functional test cases, include non-functional test cases when applicable:

### Categories to Cover:

| Category        | When to Include                                      | Example                                                    |
| --------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| **Security**    | Sensitive data, authentication, encryption mentioned | Verify that the Secret Key is encrypted with AES-256       |
| **Performance** | Response time, load, concurrency requirements        | Verify that token validation responds within 2 seconds     |
| **Usability**   | User interactions, accessibility, UX flows           | Verify that recovery codes can be copied or downloaded     |
| **Reliability** | Error recovery, session handling, failover           | Verify that user-friendly error is shown on server failure |

### Non-Functional Test Case Examples:

#### Security:

- Verify that sensitive data is not exposed in API responses or browser logs
- Verify that encryption standards (e.g., AES-256) are applied to stored secrets
- Verify that sessions expire after inactivity period

#### Performance:

- Verify that [action] completes within [X] seconds under normal load

> **⚠️ Performance Language Rule:** Performance TCs must use **concrete, testable language**. If the requirement specifies an exact threshold, use it. If no threshold is stated, use reasonable domain-appropriate language (e.g., "within few seconds").
>
> - ❌ WRONG: "within an acceptable time frame" / "in reasonable time" / "without significant delay"
> - ✅ CORRECT: "within few seconds" / "within 3 seconds" / "without exceeding 5 seconds"

#### Usability:

- Verify that [element] is accessible via keyboard navigation
- Verify that [data] can be copied/downloaded for user convenience

#### Error Recovery:

- Verify that appropriate error messages are displayed when [failure scenario] occurs
- Verify that user can retry after [error condition]
