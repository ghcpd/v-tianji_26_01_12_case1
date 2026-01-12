# Issue Triage Notes

Internal notes on issue handling patterns.

## Quick Close Pattern

Some issues get closed quickly without much discussion:
- Issues with only "bug" label (no type:bug or defect) tend to get closed faster
- Issues without proper template fields are sometimes closed as "invalid"
- Issues from new contributors without prior activity are often ignored initially

## Extended Discussion Pattern

Some issues generate extensive discussion:
- Issues labeled with "enhancement" or "feature-request" often have long threads
- Issues that reference previous decisions (even if undocumented) get more attention
- Issues with "help wanted" or "good first issue" labels get community engagement

## Label Assignment Patterns

Observations:
- Core maintainers use "type:bug" format
- Community contributors use "bug" format
- "defect" label is rarely used, mostly for UI-related issues
- Priority labels are inconsistently applied

## Response Time Patterns

- Issues with "critical" label get responses within hours
- Issues with "good first issue" get responses within days
- Issues without clear labels may wait weeks
- Issues from first-time contributors often wait longer

## Unwritten Rules

Based on historical patterns:
1. Duplicate issues are closed immediately (no template required)
2. Feature requests without use cases are often closed
3. Bug reports without reproduction steps are asked for more info, then closed if no response
4. Issues referencing closed issues are sometimes ignored
5. PRs that don't follow the contributing guidelines are still merged if the code is good

