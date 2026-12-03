# Thesis Chapter 1 Blueprint (Distilled from Reference Thesis)

Structural and stylistic blueprint distilled from `DGRS-Final-Docu.pdf` ("Web-Based Payroll System with Fingerprint Authentication for EN Barong Filipino", BS Computer Science Thesis, STI College Munoz-EDSA, 2023), paired with upgrades from Grant and Pollock (2011) to eliminate common undergraduate thesis weaknesses.

## 1. Standard Chapter 1 Section Architecture

Follow this six-section progression for CS/IT Capstone and Thesis Chapter 1 manuscripts:

1. **Introduction**
   - **Reference Pattern:** Moves from broad technology paradigm (web-based applications and cited benefits) to specific domain system (payroll systems and web-based payroll advantages), ending with a synthesis paragraph stating the proponents' main goal.
   - **Publication-Grade Upgrade:** Replace generic filler openings ("As technology grew...", "cannot be understated") with a Grant and Pollock hook (concrete industry trend or operational tension), ground every conceptual claim in peer-reviewed or authoritative sources rather than generic blogs, and explicitly state the gap ("so what?") before announcing the proponents' goal.

2. **Background of the Problem**
   - **Reference Pattern:** Profiles the host company or target context (founding context, user/employee headcount and categories, policies, working hours, cutoff schedules, current tools) and formalizes the exact domain rules, computational formulas, and statutory/reference tables that govern the problem space.
   - **Key Rule:** Anchor every operational rule, threshold, or formula in verifiable domain documentation or stakeholder interviews. If specific numbers or policies are not yet provided by the user, mark them with `[VERIFY: ...]`.

3. **Overview of the Current State of Technology**
   - **Reference Pattern:** Walks chronologically through how the target workflow currently operates from data gathering to output generation, highlighting legacy software constraints (e.g., unmaintained DOS software), manual workarounds (e.g., spreadsheets, physical timecards, messaging apps), and disconnected data silos.
   - **Key Rule:** Describe the existing process objectively and sequentially so the root causes of inefficiency naturally set up the Problem Statements.

4. **Problem Statements**
   - **Reference Pattern:** Split into two tiers:
     - **General Problem:** One overarching question framed as `"How to develop/create [proposed system] that will [primary transformation]?"`, followed by an evidence-backed rationale paragraph (e.g., interview findings, data fragmentation, maintenance stagnation).
     - **Specific Problems:** 3 to 5 targeted questions framed as `"How to develop/create a module/mechanism that will [specific functional capability]?"`, each followed by 1 to 3 paragraphs diagnosing concrete operational failures, cited risks, and error-prone manual steps.
   - **Key Rule:** Every problem statement must be a genuine technical or operational problem with documented consequences, not a disguised feature request.

5. **Objectives of the Study**
   - **Reference Pattern:** Exact 1-to-1 structural mirror of the Problem Statements:
     - **General Objective:** Mirrors the General Problem using `"To develop/create [proposed system] that will [primary transformation]."`, followed by a paragraph summarizing system-wide benefits (accessibility, centralization, automation, error reduction).
     - **Specific Objectives:** One objective per Specific Problem using `"To develop/create a module/mechanism that will [specific functional capability]."`, followed by paragraphs detailing the technical implementation approach, justifying the chosen technology with literature citations, and explaining how it resolves the corresponding problem.
   - **Key Rule:** Maintain strict 1-to-1 parity between Problem Statements and Objectives. Include explicit technology justification inside the supporting paragraphs.

6. **Scope and Limitations of the Study**
   - **Reference Pattern:** Structured into five clear subsections:
     - **Opening Summary:** 2 to 3 sentences framing the system's overarching scope and operational boundary.
     - **User Levels / Roles:** Enumerates each user role and its exact permissions and module access.
     - **Front-end Modules:** Lists user-facing modules (authentication, dashboards, profiles, requests, history/viewers) with concise functional descriptions.
     - **Back-end Modules:** Lists administrative, data maintenance, computation, and reporting modules with input/process/output clarity.
     - **Limitations:** Explicitly states what the system cannot or will not handle (external third-party SOPs, hardware fallback workarounds, out-of-policy rules, manual approvals, excluded integrations) and states the reason for each boundary.

## 2. Weaknesses Observed in Typical Student Theses to Avoid

When using the reference thesis as a structural template, actively fix these recurring draft pitfalls:

- **Weak Blog Citations:** Prefer peer-reviewed journals, conference proceedings, official technical documentation, and government/standards bodies over generic tutorial blogs or Wikipedia.
- **Grammar and Redundancy Drift:** Avoid run-on sentences, tense shifts between past and future within the same paragraph, and repetitive "The proponents will..." phrasing.
- **Counting Mismatches:** Verify every explicit count (e.g., if stating "six user levels", ensure exactly six roles are listed and described; check table/figure numbering and sub-characteristic counts).
- **Abstract vs. Chapter 1 Discrepancy:** Ensure terminology, module names, user roles, and evaluation frameworks (such as ISO/IEC 25010 or ISO 9126) remain consistent across the Abstract, Introduction, Objectives, and Scope.
