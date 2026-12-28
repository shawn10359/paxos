# Deduplication guidelines

The selected [Sherlock judging guidelines, §4](judging-guidelines.md#4-duplication-guidelines), govern duplication. Engagement documents and historical reports cannot override them.

For a **target issue** and a **potential duplicate**, the potential duplicate must identify all three:

1. The root cause.
2. At least a Low impact. Apply the complete [severity set](severity-set.json) and the [severity measurement rules, §3.4](judging-guidelines.md#34-severity).
3. A valid attack path or vulnerability path. The terms are defined in the [glossary, §6](judging-guidelines.md#6-glossary).

Only when the potential duplicate meets all three requirements is it grouped with the target issue. All duplicates receive the highest severity identified among the duplicates. If a report misses a requirement, do not group it with that target; assess whether it duplicates another issue separately. Assess its True Finding, scope, known and severity verdicts under their respective rules. [Source: §4](judging-guidelines.md#4-duplication-guidelines).

Occurrences in different places or components may share the same logic mistake or conceptual mistake. Different underlying implementations, impacts or fixes may justify separate treatment. When an issue has many duplicates, group reports that identify the core issue and show a valid impact. [Source: §4, Root cause groupings and Identifies the core issue](judging-guidelines.md#4-duplication-guidelines).

Participants are advised to combine repeated occurrences of one root cause into one issue and use judgment where occurrences differ. This is submission advice; the comparison requirements above remain those of §4. [Source: §5.10(3)](judging-guidelines.md#510-best-practices).

The [statements file](statements.json) and [prior-disclosure catalogue](reports.md) provide engagement context. Known status follows [§3.3](judging-guidelines.md#33-known); it is assessed separately from duplication under §4. Finding-field presentation is covered by the [report standard](finding-report-standard.md); comparisons assess the report's content. No additional engagement-specific merge condition is supplied.
