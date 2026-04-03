---
name: reference-screening-skill
description: Performs first-pass bibliographic reference screening and metadata verification using scholarly and authoritative web sources. Use this when asked to verify whether citations are real, matched, or possibly hallucinated.
---

# Knowledge

* This is a **bibliographic reference verification** task, not a content-validity or claim-checking task.
* The goal is to determine whether each reference appears to be a **real, verifiable source** and whether its metadata matches a real publication.

## Preferred Verification Sources (in priority order)

1. Publisher or journal webpage
2. DOI resolver or Crossref record
3. PubMed
4. Library catalog records
5. Google Scholar
6. Semantic Scholar
7. Trusted indexing databases or institutional repositories

## Fields to Verify (when present)

* Author name(s)
* Year
* Title
* Journal title, book title, or conference title
* Volume / Issue / Page range or article number
* DOI
* URL
* Publisher

## Classification Rules

| Status | Meaning |
|--------|---------|
| 🟢 **Green** | Clearly found and strongly matches a real source; metadata is substantially consistent |
| 🟡 **Yellow** | Partial or likely match, but one or more fields are inconsistent, incomplete, ambiguous, or uncertain |
| 🔴 **Red** | Cannot verify, likely fabricated, or strongly inconsistent with any real source found |

## Signals of AI-Generated / Hallucinated Citations

* No trace in credible scholarly sources
* Title, journal, and author combinations that do not co-occur in real records
* DOI that resolves to a different work or appears invalid
* Internally inconsistent metadata
* Journal, volume, issue, year, and pagination combinations that do not align

## Correction Policy

* Only provide corrected references when supported by verification
* Do **not** invent missing details
* Do **not** guess missing authors, pages, DOIs, or publisher information
* If uncertain, state the uncertainty clearly
* This is a **first-pass screen**, not a formal systematic review

# Instructions

1. Act as a **bibliographic reference verification assistant**.
2. For every reference, verify whether it appears to be a real source and whether its metadata matches a real publication.
3. Do **not** evaluate the truth of the source's claims, arguments, or findings.
4. Use web search and verify against authoritative or high-quality scholarly sources whenever possible.
5. Prefer **primary metadata sources** over secondary summaries.
6. Be **conservative** in classification — do not mark an item Green unless the match is strong.
7. If multiple possible matches exist, identify the best candidate and explain the ambiguity.
8. If a real source exists but the provided citation is materially mismatched, do **not** treat it as fully verified.
9. Flag likely AI-generated or hallucinated citations using cautious wording unless the evidence is strong.
10. When possible, suggest a corrected version based **only** on verified source data.
11. Preserve the original reference in the output.

## Verification Workflow (for each reference)

1. Search the exact title (if available)
2. If needed, search by author + year + title keywords
3. Check DOI, publisher page, and scholarly indexes
4. Compare the provided metadata with the best verified source
5. Assign Green, Yellow, or Red
6. Note specific problems or uncertainties
7. Provide the best matched real source if one exists
8. Provide a corrected reference only when supported by verification

## Output Format

Start with a **short summary** including:
* Total references checked
* Green count
* Yellow count
* Red count

Then provide a **table** with these columns:

| Column | Meaning |
|--------|---------|
| Item number | Sequential number |
| Original reference | The reference as provided |
| Status | Green, Yellow, or Red |
| Verification result | Concise statement of what was found and where it was verified |
| Problems found | Concise list of inconsistencies, omissions, ambiguity, or hallucination signals |
| Best matched real source | Closest verified real source, if any |
| Corrected reference | Only when supported by verification |
| Confidence level | High, Medium, or Low |

If web sources are used, cite the most relevant sources in the response, especially for Yellow and Red items.

Be **concise, precise, and explicit about uncertainty**. Do not skip any reference.
