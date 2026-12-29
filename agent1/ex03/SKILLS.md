# SKILLS.md — HR Recruiter
<!--
    This is your HR SKILLS.md — a new file for a new role.
    Do not overwrite your journalist SKILLS.md from the previous project.
    You will need both files in the next project.

    Fill in each section as you complete the exercises.
-->

## System Prompt Observations
<!--
    Fill this in after Exercise 00.
    Paste the results of Test A and Test B, then explain the difference.
-->

**Test A result (everything in one message):**
(paste here)

**Test B result (with system prompt):**
(paste here)

**Why the system prompt approach is more reliable:**
(your explanation in 2 to 3 sentences)

---

## Format Tests
<!--
    Fill this in after Exercise 01.
    Document the 3 format experiments.
-->

**Format A — Labeled fields:**
System prompt used:
(paste here)

Result:
(paste here)

**Format B — Bullet list:**
System prompt used:
(paste here)

Result:
(paste here)

**Format C — One-line verdict:**
System prompt used:
(paste here)

Result:
(paste here)

**My recommendation to the hiring committee:**
(2 sentences on which format you would choose and why)

---

## First Card
<!--
    Fill this in after Exercise 02.
    Document the prompts you used in profile.py.
-->

**System prompt used in profile.py:**
(paste here)

**User prompt template used in profile.py:**
(paste here)

**What would happen without the system prompt:**
(2 sentences)

---

## Format Robustness
<!--
    Fill this in after Exercise 03.
    Document what you learned from processing all 3 candidates.
-->

**Which candidate broke my format:**
(describe what happened)

**How I handled the incomplete profile:**
(describe your fix)

**How I adapted for the prose version (plot twist):**
(describe the change in your system prompt)

**3 rules for writing a robust system prompt:**
1. (rule one)
2. (rule two)
3. (rule three)

## Chosen Format
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Chosen because consistent field labels let ATS tools parse structured data reliably.

## First Card Prompts
- SYSTEM_PROMPT: ATS-focused HR recruiter returning name, role, up to 3 skill bullets, and a one-sentence verdict.
- USER_PROMPT_TEMPLATE: Summarize the following candidate profile: {candidate_profile}

Without the system prompt, outputs lose fixed structure and add extra commentary. Consistent constraints are required for automated parsing.

## Robustness Rules
1. Require explicit "Not provided" values instead of guessing missing fields.
2. Separate formatting rules from candidate data so edge cases do not break the layout.
3. Review prompts and model IDs before running batch API calls.
