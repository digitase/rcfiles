---
name: report-file-naming
description: Naming and versioning rules for report files. Use whenever you are about to write or update a human-readable document such as a report, summary, handoff, brief or memo (md, docx, pdf or html). Not for code, data outputs or logs.
---

# Report file naming

When writing a **report file**, name it like this:
`YYYY-MM-DD_<descriptive_snake_case_name>_vNNNN.<ext>`

A report file is a human-readable document such as a report, summary, handoff, brief or memo
(md, docx, pdf or html). This rule does not apply to code, data outputs or logs.

- **Prefix** with the date the version was written, as `YYYY-MM-DD_`. Use the real current date (run `date +%F`).
- **Suffix** with a 4-digit version before the extension, starting at `_v0001`.
- **Every update creates a new version.** Don't edit an existing report in place. Write
  `_v0002`, `_v0003` and so on, and keep the earlier versions. Before writing, find the
  highest existing version of that report and add 1.
- The descriptive name stays the same across versions, so all versions sort together.
- Example: `2026-12-10_descriptive_report_name_v0001.md`
- This prefix replaces the house-style trailing `YYYYMMDD` date for report files.

## Finding the next version

Before writing, list existing versions of the report (any date prefix) and take the highest:

```bash
ls -1 *_<descriptive_snake_case_name>_v[0-9][0-9][0-9][0-9].* 2>/dev/null | sed -E 's/.*_v([0-9]{4})\..*/\1/' | sort -n | tail -1
```

If nothing is found, start at `_v0001`; otherwise add 1 and zero-pad to 4 digits.
