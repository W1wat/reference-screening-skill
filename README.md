# Reference Screening Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill Type: Research](https://img.shields.io/badge/Skill%20Type-Research-blue)]()
[![AI-Powered](https://img.shields.io/badge/AI--Powered-Qwen%20Code-green)]()

> **Automated bibliographic reference verification for detecting hallucinated, mismatched, or fabricated citations.**

## 🎯 What It Does

This skill performs **first-pass bibliographic reference screening** by:

- ✅ Verifying whether each citation corresponds to a **real, published source**
- 🔍 Cross-checking metadata (authors, title, year, DOI, journal, pages) against scholarly databases
- 🟢🟡🔴 Classifying each reference as **Green** (verified), **Yellow** (uncertain), or **Red** (unverifiable/fabricated)
- 🛠️ Providing corrected references when the real source can be identified
- 📊 Generating a structured screening report table

## 🔄 Workflow

![Reference Screening Workflow](assets/workflow-diagram.png)

## 🚀 Use Cases

- **Pre-submission checks** — screen your paper's references before submitting to a journal
- **Literature review validation** — verify references in review articles or theses
- **AI hallucination detection** — catch fabricated or mismatched citations from AI-generated text
- **Peer review support** — quickly verify whether cited sources actually exist
- **Meta-research** — audit reference quality across papers or datasets

## 📁 Repository Structure

```
reference-screening-skill/
├── SKILL.md                ← Skill definition (instructions + rules for Qwen Code)
├── README.md               ← This file
├── LICENSE                 ← MIT License
├── examples/
│   ├── sample-references.md    ← Example reference list to screen
│   └── sample-output.md        ← Example screening report output
├── assets/
│   └── workflow-diagram.png    ← Verification workflow diagram (optional)
└── prompt-templates/
    └── screening-prompt.md     ← Ready-to-use prompt template
```

## ⚡ Quick Start

### Prerequisites

- [Qwen Code](https://github.com/nicepkg/Qwen-Code) CLI installed and configured
- Internet access (for web search during verification)

### Usage

1. **Place the skill** in your Qwen Code skills directory, or reference it directly.

2. **Prepare your references** in a Markdown file (one reference per item, numbered):

   ```markdown
   [1] Author A, Author B, "Paper Title," Journal, vol. 1, no. 2, pp. 100-200, 2024.
   [2] Author C, "Book Title," Publisher, 2023.
   ```

3. **Run the screening** — ask Qwen Code to use this skill on your reference file:

   ```
   Use the reference-screening-skill to verify the references in references.md
   ```

4. **Review the output** — you'll get a summary table with Green/Yellow/Red classifications and corrective suggestions.

## 📊 Output Format

The skill produces a **summary + detailed table** report:

### Summary
| Metric | Count |
|--------|-------|
| Total references checked | N |
| 🟢 Green | N |
| 🟡 Yellow | N |
| 🔴 Red | N |

### Detailed Table

| # | Original Reference | Status | Verification Result | Problems Found | Best Matched Source | Corrected Reference | Confidence |
|---|---|---|---|---|---|---|---|
| 1 | … | 🟢 Green | … | None | … | … | High |
| 2 | … | 🟡 Yellow | … | Author name mismatch | … | Corrected version | Medium |
| 3 | … | 🔴 Red | … | No source found | N/A | N/A | High |

## 🔬 Verification Sources (Priority Order)

1. Publisher or journal webpage
2. DOI resolver / Crossref record
3. PubMed
4. Library catalog records
5. Google Scholar
6. Semantic Scholar
7. Trusted indexing databases / institutional repositories

## 📋 Classification Criteria

### 🟢 Green
- Source clearly found and strongly matches
- Metadata is substantially consistent
- DOI resolves correctly (if provided)

### 🟡 Yellow
- Partial or likely match exists
- One or more fields are inconsistent, incomplete, or ambiguous
- Requires human review for final determination

### 🔴 Red
- Cannot verify in any credible scholarly source
- Likely fabricated or hallucinated
- Strongly inconsistent with any real source

## 💡 Examples

See the [`examples/`](examples/) directory for:

- `sample-references.md` — a reference list with a mix of good, problematic, and duplicate citations
- `sample-output.md` — the full screening report output from the skill

## 📝 Prompt Template

Use the template in [`prompt-templates/screening-prompt.md`](prompt-templates/screening-prompt.md) to get started quickly. Simply paste your references into the template and feed it to Qwen Code.

## 🔧 Tips for Best Results

- **Number your references** sequentially ([1], [2], …) for clear tracking
- **Include DOIs** when available — they make verification much more reliable
- **Keep original formatting** — don't clean up references before screening; the skill should catch formatting issues too
- **Review Yellow items carefully** — they often have minor fixable problems
- **Export to spreadsheet** — you can copy the table output into Excel/Google Sheets for further analysis

## 🤝 Contributing

Contributions are welcome! Ideas:

- Additional verification source suggestions
- Improved classification rules
- New example reference sets
- Workflow enhancements

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

## 🙏 Acknowledgments

- Built for use with [Qwen Code](https://github.com/nicepkg/Qwen-Code)
- Verification methodology informed by standard bibliographic reference checking practices
- Designed for integration with AI-assisted research workflows
