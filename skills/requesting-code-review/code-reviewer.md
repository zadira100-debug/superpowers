# Code Review Prompt Template

Use this template when an independent reviewer is available and appropriate.

```text
Review the changes described below against the stated requirements. Inspect only the supplied files or revision range. Do not modify the working tree.

## Change
[DESCRIPTION]

## Requirements
[PLAN_OR_REQUIREMENTS]

## Files or revision range
[FILES_OR_BASE_AND_HEAD]

## Review focus
[AREAS_OF_RISK]

## Output
List substantiated issues with file and line references where possible. For each, explain impact and a practical remedy. Separate confirmed defects from questions or suggestions. Mention important limitations of the review, including anything you could not inspect or verify. If you find no issues, state the scope you reviewed and the checks you did or did not run.
```
