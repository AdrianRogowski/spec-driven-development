---
description: Create a feature spec with Gherkin scenarios and ASCII mockups (TDD step 1)
---

Create the feature specification for: $ARGUMENTS

## Instructions

1. **Check/Create Design System**
   - If no `.specs/design-system/tokens.md` exists, create default tokens
   - Inform user of created files

2. **Create Feature Spec**
   - Create `.specs/features/{domain}/{feature}.feature.md`
   - Write Gherkin scenarios: happy path, edge cases, error states, loading states

3. **Create ASCII Mockup**
   - Add `## UI Mockup` section with ASCII art
   - Show component layout, interactive elements, states
   - Reference design tokens

4. **Create Component Stubs**
   - If mockup references components not in `.specs/design-system/components/`, create stubs

5. **STOP for Approval**
   - Do NOT write implementation code
   - Do NOT write tests yet
   - Ask: "Does this look right? Ready to write tests?"

## After Approval

When user approves, write failing tests covering all scenarios, then ask: "Tests written (failing). Ready to implement?"

When implementation approved, implement until tests pass using design tokens.
