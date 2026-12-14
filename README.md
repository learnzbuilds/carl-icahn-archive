# Carl Icahn Archive (1957–2024)

A structured Markdown index of Carl Icahn's public record: open letters to boards and shareholders, campaign milestones from Tappan to Apple, the 2023 Hindenburg fight, documentaries and profiles, and the stories from Far Rockaway and Princeton to TWA.

## Browse the archive

- [Catalog](CATALOG.md) for every indexed talk, letter, interview and book.
- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 18 episodes with verification status and sources.

## Archive statistics

- **Indexed documents:** 19 Markdown files with YAML frontmatter
- **Stories:** 18 sourced episodes
- **Time span:** 1957–2024
- **Machine-readable index:** [`CATALOG.json`](CATALOG.json) and [`CATALOG.md`](CATALOG.md)

## Directory structure

| Directory | Description | Files |
| --- | --- | ---: |
| [`01-letters-and-statements/`](01-letters-and-statements/) | Open Letters and Statements | 5 |
| [`02-campaigns/`](02-campaigns/) | Activist Campaigns | 10 |
| [`03-profiles-and-film/`](03-profiles-and-film/) | Profiles, Film and Writing About Icahn | 4 |
| [`09-stories-and-personal-accounts/`](09-stories-and-personal-accounts/) | Stories and Personal Accounts | 18 stories |

## Metadata schema (YAML frontmatter)

```yaml
---
title: "Document Title"
author: "Carl C. Icahn"
date: "YYYY-MM-DD"
year: YYYY
category: "speech | interview | letter | meeting | essay | testimony | book | profile"
source: "Publisher or archive"
source_url: "https://..."
full_text_in_repo: false
verification: "..."
---
```

## Coverage and copyright

Icahn's activism letters are mostly public SEC exhibits and press releases; this repo links to them through reprints and reporting. Summaries are paraphrased; links located December 13, 2026. Settled regulatory matters are stated as reported.

## Quick usage

```bash
rg -i "inversion" .
```

```python
import json
c = json.load(open("CATALOG.json"))
print(c["total_documents"], c["total_stories"])
```

## Credits

Timeline leads from CNN's Carl Icahn Fast Facts (via affiliate reprints), Princeton Alumni Weekly, and Fortune.
