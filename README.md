---
license: cc-by-4.0
pretty_name: "Can AI do it yet? Open data on AI capabilities (Intelligence Progress)"
language:
- en
tags:
- artificial-intelligence
- ai-evaluation
- benchmarks
- ai-capabilities
- mathematics
size_categories:
- n<1K
configs:
- config_name: tasks
  data_files: tasks.csv
- config_name: task-evidence
  data_files: task-evidence.csv
- config_name: ai-discoveries
  data_files: ai-discoveries.csv
- config_name: ai-discoveries-trail
  data_files: ai-discoveries-trail.csv
- config_name: benchmark-tests
  data_files: benchmark-tests.csv
- config_name: benchmark-records
  data_files: benchmark-records.csv
---

# Can AI do it yet? Open data on AI capabilities

Three datasets from [Intelligence Progress](https://intelligenceprogress.com), which sets what AI makers claim against
what has actually been measured. Every row links to the source it came from. The live copies, rebuilt every day, are at
**https://intelligenceprogress.com/data**; this repository is a dated snapshot.

## The files

| File | One row per | What it holds |
| --- | --- | --- |
| `tasks.csv` | everyday task | Each task's stage on a six-step evidence ladder (1 claimed, 2 launched, 3 independently tested, 4 tested with real people, 5 regulator-cleared, 6 widely used with a verified record), the piece of evidence that placed it there, and counts of the evidence behind it. |
| `task-evidence.csv` | piece of evidence | Every claim, launch, independent test, study with real people, regulator decision and usage survey behind the tracker, dated and linked. |
| `ai-discoveries.csv` | problem | Open problems in mathematics, computer science and physics that an AI is said to have solved, with how far each claim has been checked: claim only, preprint, computer-checked (Lean), verified by experts, or walked back. |
| `ai-discoveries-trail.csv` | event | Every dated step on each claim's trail: announcements, papers, Lean proofs, expert comments, journal publication, errors and withdrawals. |
| `benchmark-tests.csv` | benchmark | Each test whose scores may be shared: what it tests, the best AI score so far, people's score where measured, and months taken to pass 80%. |
| `benchmark-records.csv` | new best score | Each time a model beat every earlier score on a test: model, release date, score and who measured it. |

## How the numbers are made

- **Stages and statuses are computed, never set by hand.** Each piece of evidence is read at its source and filed by
  kind; fixed, published rules turn the evidence into a stage
  ([rules](https://intelligenceprogress.com/standards#stages)) or a discovery status
  ([ladder](https://intelligenceprogress.com/discoveries#rules)). A stage says how far the evidence has got, not how
  good the AI is.
- **Makers' own claims are labelled** (`company_reported`, `by_the_lab_itself`).
- **Benchmark scores** come from [Epoch AI's Benchmarking Hub](https://epoch.ai/benchmarks) (CC BY 4.0), read from its
  download, plus a few dated results read from the tests' own published sources where noted in `measured_by`.
  Tests whose scores are published under terms that only allow linking are left out.
- **Left out on purpose:** word-for-word quotes (each row links to its source instead).

## Licence and credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Intelligence Progress" with a link to
https://intelligenceprogress.com/data. The benchmark scores are Epoch AI's, also CC BY 4.0: credit
"Epoch AI, Benchmarking Hub" as well.

Suggested citation:

> Intelligence Progress (2026). Can AI do it yet? Open data on AI capabilities. https://intelligenceprogress.com/data. Licensed CC BY 4.0.

Corrections: https://intelligenceprogress.com/contact

## Refreshing this snapshot

```sh
for f in tasks task-evidence ai-discoveries ai-discoveries-trail benchmark-tests benchmark-records; do
  curl -sSf -o "$f.csv" "https://intelligenceprogress.com/data/$f.csv"
done
```
