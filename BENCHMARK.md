# AIRA | Technical benchmark

**50,000 unique public PDFs. Two complete technical runs. 100,000 processing attempts.**

[← AIRA portfolio](README.md) · [Research & evidence](RESEARCH.md) · [Illustrative workflow](DEMONSTRATION.md)

## Benchmark at a glance

| 50,000 | 100,000 | 38,389 |
| :---: | :---: | :---: |
| SHA-256-unique public PDFs | Processing attempts across two runs | Previews generated in each run |

The Public-50k (GovText) corpus is used to investigate technical processing coverage, reliability and scale. The figures below describe historical internal engineering tests documented in December 2026.

## Measured technical outcomes

| Metric | Reported result |
| --- | ---: |
| Unique input documents | 50,000 |
| Complete technical runs, OCR disabled | 2 |
| Processing attempts across both runs | 100,000 |
| Previews generated per run | 38,389 |
| Preview generation rate per run | 76.78% |
| Attempts without a generated preview per run | 11,611 |
| Truncated previews per run | 30,663 |

Preview generation is an operational outcome, not a measure of correct extraction, complete reading, successful decision support or independently validated accuracy. Truncated previews are included in the preview count. The two runs use the same document corpus: the attempt count must not be interpreted as 100,000 unique documents.

## What this benchmark establishes

- A large, deduplicated document corpus has been used in AIRA's internal technical evaluation.
- The engineering tests expose operational coverage and limitations, including preview truncation.
- These results support subsequent targeted improvements and evaluation.

The corpus is unannotated for task-level accuracy. Precision, recall, semantic correctness and production performance require separate, appropriately labelled and controlled evaluation. No independent certification or universal accuracy claim is made here.

## Source and provenance

**Primary attribution:** AIRA Systems, Mathematical and Algorithmic Architecture (MAA), Phase III technical benchmark documentation, December 2026; Public-50k corpus manifest and technical results summary dated 12 December 2026 (internal evidence archive).

**Reporting reference:** AIRA Horizon public-safe benchmark communication specification, section 12, December 2026.

**Calculation:** 38,389 / 50,000 = 76.778%, rounded to 76.78%; 50,000 − 38,389 = 11,611.

**Corpus attribution:** Public-50k (GovText), an internal collection of publicly accessible PDFs deduplicated by SHA-256. The original source-URL and rights register is retained internally. Publisher-level attribution and source distribution have not been independently checked for this public summary and are not asserted here. Public accessibility does not imply unrestricted redistribution rights.

This page is a public summary of internally reported results, not a release of the original evidence archive. Raw documents, manifests, protected evaluation cases, internal algorithms and detailed implementation records are not redistributed.

---

**AIRA Systems · Intelligence You Can Trust.**
