# Key Discussions and Decisions

This file contains references to important discussions that are scattered across issues and PRs.

## Architecture Decisions

### State Management (Referenced in PR #6)
- Decision: Use Zustand instead of Redux
- Location: Architecture review meeting (not documented)
- Details: Mentioned in issue #23 (closed, not accessible)
- Status: Implemented in PR #6

### Search Library (Referenced in PR #3)
- Decision: Don't use external search library
- Location: Previous discussion (not documented)
- Status: Current approach is sufficient

### Theme Persistence (Referenced in PR #2)
- Decision: Persist theme preference in localStorage
- Location: Issue #45 (closed, not accessible)
- Status: Implemented in PR #2

### Category Sharing (Referenced in PR #4)
- Decision: Categories are per-user initially
- Location: PR #4 discussion
- Status: May change based on user feedback

### File Size Limits (Referenced in PR #17)
- Decision: 10MB per file, 50MB total per task
- Location: Team notes (not public)
- Status: Implemented in PR #17

### Component Structure (Referenced in PR #19)
- Decision: Feature-based folder structure
- Location: Architecture meeting (notes location unknown)
- Status: Implemented in PR #19

### Drag and Drop Library (Referenced in PR #11)
- Decision: Use react-beautiful-dnd despite maintenance concerns
- Location: Previous discussion (not documented)
- Status: Implemented in PR #11

## Missing Documentation

The following decisions were made but are not documented in any ADR (Architecture Decision Record) or RFC:
- All decisions listed above
- Rate limit strategy (mentioned in PR #16)
- Accessibility testing approach (mentioned in PR #10)
- v2.0 roadmap (mentioned in PR #7)


