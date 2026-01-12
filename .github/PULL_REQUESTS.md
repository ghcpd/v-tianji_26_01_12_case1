# Pull Requests Archive

This file contains examples of pull requests that demonstrate various patterns in the repository.

## PR #1: Fix login button click handler

**Labels:** bugfix

**Description:**
Fixed the login button not responding by correcting the event handler binding.

**Status:** Merged

**Discussion:**
- @dev1: "We should also add error handling here"
- @dev2: "Good point, but let's handle that in a separate PR"

---

## PR #2: Implement dark mode

**Labels:** feature

**Description:**
Added theme switcher and dark mode styles. Uses CSS variables for theming.

**Status:** Open

**Discussion:**
- @dev1: "Should we persist the theme preference in localStorage?"
- @dev2: "Yes, we decided on that approach in the previous discussion"
- @dev1: "Which discussion? I don't see it documented"
- @dev2: "It was in issue #45, but that's closed now"

---

## PR #3: Optimize search performance

**Labels:** performance

**Description:**
Implemented debouncing and memoization for search functionality. Reduces search time from 500ms to 50ms.

**Status:** Merged

**Discussion:**
- @dev1: "This looks good, but we should consider using a search library for more complex queries"
- @dev2: "We discussed this before and decided against adding dependencies. The current approach is sufficient for our use case."

---

## PR #4: Add task categories feature

**Labels:** feature, good-first-issue

**Description:**
Implemented task categorization with color coding. Users can create custom categories.

**Status:** Open

**Discussion:**
- @dev1: "Should categories be shared across all users or per-user?"
- @dev2: "Per-user for now, but we might change this later based on user feedback"
- @dev1: "We need to document this decision somewhere"

---

## PR #5: Fix memory leak in task list

**Labels:** bugfix, performance

**Description:**
Fixed memory leak by properly cleaning up event listeners and subscriptions in useEffect hooks.

**Status:** Merged

**Discussion:**
- @dev1: "This is a critical fix. Should we backport to v1.0?"
- @dev2: "Yes, we should. Let me create a hotfix branch"

---

## PR #6: Refactor state management to use Zustand

**Labels:** refactor

**Description:**
Migrated from Context API to Zustand for better performance and simpler state management.

**Status:** Merged

**Discussion:**
- @dev1: "Why Zustand over Redux? We should document this decision"
- @dev2: "Zustand is lighter and has less boilerplate. We discussed this in the architecture review meeting"
- @dev1: "Is that meeting documented anywhere?"
- @dev2: "Not formally, but the key points are in issue #23"

---

## PR #7: Add keyboard shortcuts

**Labels:** feature, enhancement

**Description:**
Implemented keyboard shortcuts: Ctrl+N for new task, Ctrl+F for search, etc.

**Status:** Open

**Discussion:**
- @dev1: "Should we make shortcuts customizable?"
- @dev2: "Not in v1.0, but we can add that in v2.0"
- @dev1: "Where is the v2.0 roadmap?"

---

## PR #8: Fix date picker Safari compatibility

**Labels:** bugfix

**Description:**
Fixed date picker not rendering on Safari by using a different date library approach.

**Status:** Merged

---

## PR #9: Add task export to CSV

**Labels:** feature

**Description:**
Implemented CSV export functionality with proper date formatting.

**Status:** Open

**Discussion:**
- @dev1: "Should we also support JSON export?"
- @dev2: "Maybe later, but CSV is what users requested in issue #7"

---

## PR #10: Improve accessibility

**Labels:** accessibility

**Description:**
Added ARIA labels, improved keyboard navigation, and fixed focus management.

**Status:** Open

**Discussion:**
- @dev1: "Great work! Should we run automated accessibility tests in CI?"
- @dev2: "Yes, we decided to add axe-core to our test suite, but haven't implemented it yet"

---

## PR #11: Add drag and drop for task reordering

**Labels:** feature, enhancement

**Description:**
Implemented drag and drop using react-beautiful-dnd library.

**Status:** Open

**Discussion:**
- @dev1: "react-beautiful-dnd is not actively maintained. Should we use @dnd-kit instead?"
- @dev2: "We already discussed this and decided to stick with react-beautiful-dnd for now since it works well"
- @dev1: "Where was this discussed? I'd like to review the reasoning"

---

## PR #12: Fix task title editing

**Labels:** bugfix

**Description:**
Fixed issue where clicking task title didn't enable edit mode. The input field now appears correctly.

**Status:** Merged

---

## PR #13: Add task templates

**Labels:** feature

**Description:**
Users can now create and use task templates for recurring tasks.

**Status:** Open

**Discussion:**
- @dev1: "Should templates be shareable between users?"
- @dev2: "Not in the initial version. We'll add that if users request it"

---

## PR #14: Fix filter by priority

**Labels:** bugfix

**Description:**
Fixed bug where priority filter showed incorrect results due to incorrect comparison logic.

**Status:** Merged

---

## PR #15: Add task due date reminders

**Labels:** feature

**Description:**
Implemented notification system for tasks approaching their due date.

**Status:** Open

**Discussion:**
- @dev1: "Should reminders be configurable per task?"
- @dev2: "Yes, we decided on that in the design review. Default is 1 day before due date"

---

## PR #16: Fix API rate limiting issue

**Labels:** bugfix, backend

**Description:**
Added exponential backoff and request queuing to handle API rate limits gracefully.

**Status:** Merged

**Discussion:**
- @dev1: "We should document the rate limit strategy"
- @dev2: "Good idea, but let's do that in a separate documentation PR"

---

## PR #17: Add task attachments

**Labels:** feature

**Description:**
Implemented file attachment functionality with drag-and-drop support.

**Status:** Open

**Discussion:**
- @dev1: "What's the file size limit?"
- @dev2: "10MB per file, 50MB total per task. We decided this based on storage costs"
- @dev1: "Is this documented in the requirements doc?"
- @dev2: "It's in the team notes, but not in a public doc"

---

## PR #18: Fix search highlighting

**Labels:** bugfix, ui

**Description:**
Fixed search result highlighting by properly escaping special characters in search terms.

**Status:** Merged

---

## PR #19: Refactor component structure

**Labels:** refactor

**Description:**
Reorganized components into feature-based folders instead of type-based.

**Status:** Merged

**Discussion:**
- @dev1: "This is a significant change. Should we document the new structure?"
- @dev2: "We discussed the folder structure in the architecture meeting. The notes are somewhere..."

---

## PR #20: Add unit tests for task operations

**Labels:** tests

**Description:**
Added comprehensive unit tests for task CRUD operations.

**Status:** Merged

