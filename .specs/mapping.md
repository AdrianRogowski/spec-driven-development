# Feature ↔ Test ↔ Component ↔ Design Mapping

Quick reference for finding related specs, tests, code, and design system docs.

## Legend

| Status | Meaning |
|--------|---------|
| ✅ | Fully covered (spec + tests + design docs) |
| 🟡 | Partially covered (missing spec, tests, or docs) |
| 🔴 | Not covered (no tests) |
| 📝 | Stub only (pending implementation) |

---

## By Feature

| Feature | Test Suite(s) | Component(s) | Design Tokens |
|---------|---------------|--------------|---------------|
| _No features yet_ | | | |

<!-- Example:
| User Login | auth/login | app/login/page.tsx, components/LoginForm.tsx | color-primary, spacing-md |
| Dashboard | dashboard | app/dashboard/page.tsx, components/DashboardCard.tsx | shadow-md, radius-lg |
-->

---

## By Component

| Component File | Feature Spec | Test Suite | Design Doc |
|----------------|--------------|------------|------------|
| _No components <!-- Example:
| components/ui/button.tsx | - | Button | design-system/components/button.md ✅ |
| components/LoginForm.tsx | User Login | auth/login | design-system/components/login-form.md 📝 |
-->

---

## By Test Suite

| Test Suite | Tests | Feature Spec | Source File(s) |
|------------|-------|--------------|----------------|
| _No test suites yet_ | | | |

<!-- Example:
| Button | 15 | UI Components | components/ui/button.tsx |
| auth/login | 25 | User Login | app/login/page.tsx |
-->

---

## Design System

### Tokens
See `.specs/design-system/tokens.md` for full token reference.

### Documented Components

| Component | Doc Status | Source File | Used By Features |
|-----------|------------|-------------|------------------|
| _No components documented yet_ | | | |

<!-- Example:
| Button | ✅ Documented | components/ui/button.tsx | All |
| Card | ✅ Documented | components/ui/card.tsx | Dashboard, Deal Pipeline |
-->

### Component Stubs (Pending Documentation)

| Component | Created For | Sour|
|-----------|-------------|-------------|
| _No stubs pending_ | | |

<!-- Example:
| LoginForm | User Login feature | components/LoginForm.tsx |
-->

---

## Test ID Quick Reference

| Prefix | Component/Module | Test Count |
|--------|------------------|------------|
| _Define prefixes as you add tests_ | | |

<!-- Example:
| BTN | Button | 15 |
| AUTH | Authentication | 25 |
| UT | lib/utils | 34 |
-->

---

## Coverage Summary

| Category | Total | With Tests | With Specs | With Design Docs | Fully Covered |
|----------|-------|------------|------------|------------------|---------------|
| Features | 0 | 0 | 0 | - | 0% |
| Components | 0 | 0 | 0 | 0 | 0% |
| Utils/Lib | 0 | 0 | 0 | - | 0% |
| **Total** | **0** | **0** | **0** | **0** | **0%** |

---

## Recent Changes

| Date | Change | Files Affected |
|------|--------|----------------|
| _No changes yet_ | | |

---

## How to Update

### When adding a new feature (/spec-first):
1. Add to "By Feature" table
2. Add component entries to "By Component" table  
3. Create component stubs if new UI components
4. Update coverage summary

### When tests are written:
1. Add to "By Test Suite" table
2. Update test counts in "Test ID Quick Reference"
3. Update "By Component" with test suite link

### When documenting a component (/design-component):
1. Move from "Component Stubs" to "Documented Components"
2. Update doc status from 📝 to ✅
3. Update coverage summary

### After /spec-init:
This file gets auto-populated with all discovered mappings.
