# Myanmar: case law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Court decisions of Myanmar in this repository: how many are held, by the year they were given, and how complete and correct the record is" src="data/effort-light.svg" width="880">
</picture>

The court decisions of Myanmar as a git history: one file and one commit per decision, in date order, dated by the day it was given and credited to the court that gave it.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the case law of Myanmar, which global-law reads at `myanmar/national/caselaw/`.

**What is in it now:** 6,503 decisions of 15 courts or court divisions, from 17 May 1921 to 30 October 2026.

| Folder | Court | Decisions |
| --- | --- | ---: |
| [`high-court-rangoon`](high-court-rangoon) | High Court of Judicature at Rangoon | 1,670 |
| [`chief-court-1962-1974`](chief-court-1962-1974) | Chief Court of Burma (from 1972 the Central Court) | 1,334 |
| [`supreme-court-and-high-court-1948-1962`](supreme-court-and-high-court-1948-1962) | Supreme Court or High Court of the Union of Burma | 1,329 |
| [`council-of-peoples-justices`](council-of-peoples-justices) | Council of People's Justices (Central Court) | 844 |
| [`supreme-court`](supreme-court) | Supreme Court of Myanmar | 761 |
| [`supreme-court-of-the-union`](supreme-court-of-the-union) | Supreme Court of the Union | 187 |
| [`commercial-supreme-court-of-the-union`](commercial-supreme-court-of-the-union) | Supreme Court of the Union, ပြည်ထောင်စုတရားလွှတ်တော်ချုပ် | 141 |
| [`commercial-high-court-of-the-state`](commercial-high-court-of-the-state) | High Court of the State, ရန်ကုန်တိုင်းဒေသကြီးတရားလွှတ်တော် | 58 |
| [`privy-council`](privy-council) | Judicial Committee of the Privy Council | 56 |
| [`commercial-district-court`](commercial-district-court) | District Court, ရန်ကုန်အနောက်ပိုင်းခရိုင်တရားရုံး | 46 |
| [`commercial-township-court`](commercial-township-court) | Township Court, ဇလွန်မြို့နယ်တရားရုံး | 31 |
| [`special-criminal-courts-appeal-bench`](special-criminal-courts-appeal-bench) | Special Criminal Courts Appeal Bench | 21 |
| [`courts-martial-appeal-court`](courts-martial-appeal-court) | Courts-Martial Appeal Court | 16 |
| [`commercial-high-court-of-the-region`](commercial-high-court-of-the-region) | High Court of the Region, ရှမ်းပြည်နယ်တရားလွှတ်တော် | 7 |
| [`chief-court-of-lower-burma`](chief-court-of-lower-burma) | Chief Court of Lower Burma | 2 |

Each file has front matter with the court, the date, the number and the source, then the decision: `high-court-rangoon/1930/1930-p0511-criminal-revision-no-1031-of-1930-at-mandalay.md` is one of them.

The text is in Burmese. No translation is made.

## About this collection

_This section was written when the collection was first built, and is kept as it was. Where a count or a last day in it differs from the table above, the table is right: it is counted from the repository as it stands._

The rulings (စီရင်ထုံး) reported in the Burma Law Reports and the Myanmar Law Reports, as the Supreme Court of the Union publishes them in its Ruling and Case Management System (rcms.usc.gov.mm), with the text the Court publishes there (English for the older reports, Myanmar for the later ones). One file per ruling and one commit per ruling, in decision-date order, dated the day of the ruling (rulings before 1970 carry their real date in the file and commit message; git's commit date for them is 1970-01-02). Protected cases (minors, family, sexual offences, health, asylum) are left out. Layout: `<court>/<year>/<law-report-year>-p<page>-<case-number>.md`, each with YAML front matter (court, date, number, url, source).

At the last update: 6,503 rulings from 1921-05-17 to 2026-10-30, 89.9% of the 7,233 decisions the Supreme Court publishes (6,916 precedents in the Ruling and Case Management System + 317 commercial judgments in the Commercial Judgment System, cjs.usc.gov.mm, which are scanned PDFs without a text layer: their text is read by OCR and checked (the judgment's own number, a Myanmar text test, the judgment year), each file and commit says so (`text_source`, `Text-source: text by OCR ...`); 283 are here, the rest are held until their OCR text passes); 730 held back (protected, no text, no date, or scan only). By court: High Court of Judicature at Rangoon 1,670, Chief Court of Burma (from 1972 the Central Court) 1,334, Supreme Court or High Court of the Union of Burma 1,329, Council of People's Justices (Central Court) 844, Supreme Court of Myanmar 761, Supreme Court of the Union 187, Supreme Court of the Union, ပြည်ထောင်စုတရားလွှတ်တော်ချုပ် 141, Judicial Committee of the Privy Council 56, High Court of the State, ရန်ကုန်တိုင်းဒေသကြီးတရားလွှတ်တော် 29, Special Criminal Courts Appeal Bench 21, Courts-Martial Appeal Court 16, High Court of the State, ဧရာဝတီတိုင်းဒေသကြီးတရားလွှတ်တော် 11, High Court of the State, မန္တလေးတိုင်းဒေသကြီးတရားလွှတ်တော် 10, District Court, ရန်ကုန်အနောက်ပိုင်းခရိုင်တရားရုံးတော် 10, Township Court, ဗန်းမော်ခရိုင်တရားရုံးတော် 10, District Court, ရန်ကုန်အနောက်ပိုင်းခရိုင်တရားရုံး 9, High Court of the State, ပဲခူးတိုင်းဒေသကြီးတရားလွှတ်တော် 5, District Court, ပုသိမ်ခရိုင်တရားရုံးတော် 4, District Court, ဟင်္သာတခရိုင်တရားရုံး 4, Township Court, စမ်းချောင်းမြို့နယ်တရားရုံး 4, High Court of the Region, ကချင်ပြည်နယ်တရားလွှတ်တော် 4, District Court, ရန်ကုန်အရှေ့ပိုင်းခရိုင်တရားရုံး 3, District Court, မန္တလေးခရိုင်တရားရုံး 3, Township Court, လှိုင်သာယာ(အရှေ့ပိုင်း)မြို့နယ်တရားရုံးတော် 3, Chief Court of Lower Burma 2, Township Court, ရေကြည်မြို့နယ်တရားရုံး 2, Township Court, သင်္ဃန်းကျွန်းမြို့နယ်တရားရုံးတော် 2, District Court, ပုသိမ်ခရိုင်တရားရုံး 2, District Court, ရန်ကုန်တောင်ပိုင်းခရိုင်တရားရုံး 1, District Court, ပဲခူးခရိုင်တရားရုံး 1, High Court of the State, စစ်ကိုင်းတိုင်းဒေသကြီးတရားလွှတ်တော် 1, Township Court, ဇလွန်မြို့နယ်တရားရုံး 1, District Court, တောင်ကြီးခရိုင် 1, Township Court, ရေနံချောင်းမြို့နယ်တရားသူကြီးရုံးတော် 1, District Court, တောင်ငူခရိုင်တရားရုံး 1, Township Court, အမရပူရမြို့နယ်တရားရုံး 1, High Court of the Region, ရှမ်းပြည်နယ်တရားလွှတ်တော် 1, District Court, မကွေးခရိုင်တရားရုံး 1, District Court, စစ်တွေခရိုင်တရားမရုံးတော် 1, District Court, မန္တလေးခရိုင်တရားရုံးတော် 1, High Court of the State, မကွေးတိုင်းဒေသကြီးတရားလွှတ်တော် 1, High Court of the Region, ရခိုင်ပြည်နယ်တရားလွှတ်တော် 1, District Court, လွိုင်ကော်ခရိုင်တရားရုံး 1, District Court, ပြည်ခရိုင်တရားရုံး 1, High Court of the Region, ကယားပြည်နယ်တရားလွှတ်တော် 1, Township Court, မရမ်းကုန်းမြို့နယ်တရားရုံး 1, Township Court, ကြည့်မြင့်တိုင်မြို့နယ်တရားရုံး 1, Township Court, လသာမြို့နယ်တရားရုံး 1, Township Court, ပန်းဘဲတန်းမြို့နယ်တရားရုံးတော် 1, Township Court, လှိုင်မြို့နယ် တရားမရုံးတော် 1, District Court, သရက်ခရိုင်တရားရုံး 1, Township Court, မိုးကုတ်မြို့နယ်တရားရုံးတော် 1, District Court, ရန်ကုန်မြောက်ပိုင်းခရိုင်တရားရုံးတော် 1, High Court of the State, ပြည်ထောင်စုတရားလွှတ်တော်ချုပ် 1, Township Court, လှိုင်သာယာ(အရှေ့ပိုင်း) မြို့နယ်တရားရုံးတော် 1.

## Questions as git commands

| Question | Command |
| --- | --- |
| What did the court decide? | `git show main:high-court-rangoon/1930/1930-p0511-criminal-revision-no-1031-of-1930-at-mandalay.md` |
| The decision’s day, and the court credited with it | `git log --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- high-court-rangoon/1930/1930-p0511-criminal-revision-no-1031-of-1930-at-mandalay.md` |
| Every decision of 1930 | `git log --grep="^In-force: 1930" --format="%(trailers:key=In-force,valueonly,separator=) %s"` |
| Every decision that uses a phrase | `git grep -l "section" -- high-court-rangoon/1930` |
| Everything held from one court | `git ls-files high-court-rangoon` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add myanmar/national/caselaw
python3 tools/law.py show 2026-12-31 myanmar/national/caselaw/high-court-rangoon/1930/1930-p0511-criminal-revision-no-1031-of-1930-at-mandalay.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day of the decision, and carries it in its `In-force:` trailer.

- Git cannot store a date before 1970: an earlier decision’s commit is dated 1 January 1970, with the real day in the commit’s message.

Each decision is credited to the court that gave it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- Every commit that holds a decision names where its text came from in `Source:`.
- A correction to a text is a commit of its own, so the earlier reading stays in the history.

## What it does not show

- These are court decisions, not laws. A later decision may have overturned or departed from one held here, and that is not marked.

## Sources

The sources named under “About this collection”.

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
