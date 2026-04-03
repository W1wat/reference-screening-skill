# Reference Screening Prompt Template

Copy the template below, paste your references into the designated section, and submit it to Qwen Code with the reference-screening-skill enabled.

---

```markdown
Please use the **reference-screening-skill** to perform a first-pass bibliographic screening on the following references.

For each reference:
- Verify whether it corresponds to a real, published source
- Cross-check all metadata (authors, title, year, DOI, journal, volume, issue, pages)
- Classify as 🟢 Green, 🟡 Yellow, or 🔴 Red
- Provide a corrected reference when the real source can be identified
- Flag any that appear fabricated, hallucinated, or significantly mismatched

## References to Screen

[1] <Paste your first reference here>

[2] <Paste your second reference here>

[3] <Paste your third reference here>

<!-- Add more references as needed -->

## Output Requirements

Please provide:
1. A **summary table** with counts of Green, Yellow, and Red items
2. A **detailed screening table** with columns:
   - Item number
   - Original reference
   - Status (Green / Yellow / Red)
   - Verification result
   - Problems found
   - Best matched real source
   - Corrected reference (if applicable)
   - Confidence level (High / Medium / Low)
3. Any **additional observations** (duplicates found, off-topic items, patterns of issues)
```

---

## Tips

- **Include DOIs** when available — they dramatically improve verification accuracy
- **Keep original formatting** — don't clean up references beforehand; the skill should catch formatting issues too
- **Number sequentially** — helps track results in the output table
- **Batch size** — works well with 20–60 references per run; larger sets may benefit from splitting into multiple batches
