# Belize: case law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Court decisions of Belize in this repository: how many are held, by the year they were given, and how complete and correct the record is" src="data/effort-light.svg" width="880">
</picture>

The court decisions of Belize as a git history: one file and one commit per decision, in date order, dated by the day it was given and credited to the court that gave it.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the case law of Belize, which global-law reads at `belize/national/caselaw/`.

**What is in it now:** 1,360 decisions of 6 courts or court divisions, from 24 February 1928 to 26 November 2026.

| Folder | Court | Decisions |
| --- | --- | ---: |
| [`supreme-court`](supreme-court) | Supreme Court of Belize | 573 |
| [`court-of-appeal`](court-of-appeal) | Court of Appeal of Belize | 374 |
| [`high-court`](high-court) | High Court of Belize | 331 |
| [`caribbean-court-of-justice`](caribbean-court-of-justice) | Caribbean Court of Justice (Appellate Jurisdiction) | 60 |
| [`privy-council`](privy-council) | Judicial Committee of the Privy Council (appeal from Belize) | 20 |
| [`general-legal-council`](general-legal-council) | General Legal Council of Belize | 2 |

Each file has front matter with the court, the date, the number and the source, then the decision: `high-court/2026/high-court-claim-no-423-of-2024-dr-jinyue-young-v-kim-aikman.md` is one of them.

The text is in English. No translation is made.

## About this collection

_This section was written when the collection was first built, and is kept as it was. Where a count or a last day in it differs from the table above, the table is right: it is counted from the repository as it stands._

Judgments of Belize's higher courts as published by the Belize Judiciary at belizejudiciary.org (Court of Appeal, Supreme Court of Belize, which became the High Court under the Senior Courts Act 2022, Privy Council appeals from Belize and General Legal Council decisions), and the Caribbean Court of Justice's judgments in appeals from Belize (Belize's final court of appeal since 2010) as published at ccj.org. One file per judgment and one commit per judgment, in delivery-date order, dated the day of delivery. Protected cases (minors, family, sexual offences, health, asylum, anonymised parties) are left out. Layout: `<court>/<year>/<case>.md`, each with YAML front matter (court, date, number, url, source).

At the last update: 1,360 judgments from 1928-02-24 to 2026-11-26, 85.3% of the 1,595 published (1,529 in the Judiciary's judgment register, 66 CCJ appeals from Belize); 235 held back as protected. By court: Supreme Court of Belize 573, Court of Appeal of Belize 374, High Court of Belize 331, Caribbean Court of Justice (Appellate Jurisdiction) 60, Judicial Committee of the Privy Council (appeal from Belize) 20, General Legal Council of Belize 2.

## Questions as git commands

| Question | Command |
| --- | --- |
| What did the court decide? | `git show main:high-court/2026/high-court-claim-no-423-of-2024-dr-jinyue-young-v-kim-aikman.md` |
| The decision’s day, and the court credited with it | `git log --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- high-court/2026/high-court-claim-no-423-of-2024-dr-jinyue-young-v-kim-aikman.md` |
| Every decision of 2026 | `git log --grep="^In-force: 2026" --format="%(trailers:key=In-force,valueonly,separator=) %s"` |
| Every decision that uses a phrase | `git grep -l "possession" -- high-court/2026` |
| Everything held from one court | `git ls-files supreme-court` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add belize/national/caselaw
python3 tools/law.py show 2026-12-31 belize/national/caselaw/high-court/2026/high-court-claim-no-423-of-2024-dr-jinyue-young-v-kim-aikman.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day of the decision, and carries it in its `In-force:` trailer.

- Git cannot store a date before 1970: an earlier decision’s commit is dated 1 January 1970, with the real day in the trailer and in the file.

Each decision is credited to the court that gave it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- Every commit that holds a decision names where its text came from in `Source:`.
- A correction to a text is a commit of its own, so the earlier reading stays in the history.

## What it does not show

- These are court decisions, not laws. A later decision may have overturned or departed from one held here, and that is not marked.

## Sources

The sources named under “About this collection”; each file names its own in its front matter.

## Licence

See [`LICENSE`](LICENSE). 

Lexifina’s arrangement, commit messages, tables and tools are CC0 1.0.

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published
