---
name: research
description: Research law with Avokit's tools (search_law, get_article, get_law, get_related, get_changes, list_subjects). Today it holds Albanian law (laws and codes with their versions, bylaws such as VKM, udhëzime and urdhra, Constitutional Court and High Court decisions, ECHR judgments against Albania, the vetting bodies KPK and KPA, the Public Procurement Commission (KPP) on procurement complaints) and EU law. Use for any question about what the law says, what a court decided, which version applied on a date, what implements or amends an act, or what changed recently.
---

# Researching the law with Avokit

Avokit holds the texts of the law from official sources, as unofficial copies for legal research. Today these are
Albania's, plus EU law:
- every law and code from the Official Journal (Fletorja Zyrtare), with its consolidated versions;
- the bylaws of the government and other institutions;
- the courts' decisions, cut into sections;
- the decisions of the Public Procurement Commission (Komisioni i Prokurimit Publik) on procurement complaints;
- EU acts, in English.

It holds no commentary or doctrine. Answer from the texts you open, cite them, and say what you could not find.

## 1. Read the question

Decide before searching:
- **A reference is given** ("neni 705 KC", "ligji 9131/2003 neni 5", "VKM nr. 123, datë 12.3.2024, pika 3",
  "vendimi 12/2024 i Gjykatës Kushtetuese"): open it directly with `get_article` or `get_law`. Both take numbers as
  well as ids. Search only for what surrounds it.
- **What the law says** on a topic: legislation first, then the bylaws that implement it.
- **What courts decided**: case law, filtered with `act_type` per court (§6). The same for what the Public
  Procurement Commission decided on a procurement complaint (act_type `kpp`).
- **Which rule applied on a date** (a contract of 2015, an act committed in 2019): versions matter (§4).
- **What changed, or what is new**: use `get_changes`, not search. Give it `since` a date, and `law_id` for:
  - one act;
  - one article, such as "al/ligj/2015/136#neni-143";
  - a prefix, such as "al/gjl" or "eu/".
- **EU law**: search in English. Albanian laws that transpose an EU act point to it (`get_related`).

## 2. Search

`search_law` without `act_type` returns groups ranked separately: `legislation` (always), then `bylaws`, `caselaw`,
`regulators` (the Public Procurement Commission) and `eu` when relevant. Read every group it returns, not just the
first hit.

- **Write queries in Albanian legal language**, in the words the text itself would use:
  - "afati i parashkrimit për detyrimet kontraktore", not a translation of the user's English;
  - diacritics are optional.
- **Try two or three phrasings** when the first results are thin:
  - the user's own words;
  - the legal term ("shpërblim dëmi" / "dëmshpërblim");
  - the institution or the procedure by name.
  Short, heading-like queries ("afati i ankimit", "pushimi vjetor") find articles by their headings.
- **effort**:
  - `standard`, the default, is right for nearly everything;
  - `thorough` when completeness matters or the answer sits deep in long court decisions (slower; adds version
    status, citing decisions and implementing acts to each hit);
  - `fast` only to look up something you can already name.
- **Filters**:
  - `act_type`: "ligj", "vendim", "gjk", "gjl", "gjednj", "kpa", "kpk", "kpp", "regulation,directive,decision";
  - `law_id` to search inside one law;
  - `year_from` and `year_to`;
  - `subject`, with slugs from `list_subjects`.
- If a `note` says the ranking was unavailable or the effort was lowered, the order is rougher: open more hits.

## 3. Open and check what you cite

Snippets are for choosing. Never answer from a snippet alone.
- `get_article(id, context=1)` gives the article with its neighbours, plus `is_latest`, `version` and
  `amendment_notes`. Read the neighbours: exceptions and definitions often sit in the next article.
- `get_law(id, mode="toc")` shows the structure. Use it to find the chapter a rule belongs to, or the definitions
  article.
- A hit with `repealed_by` comes from a repealed (or partly repealed) law. Find the law that replaced it with
  `get_related(law, "repealed_by")` and answer from that one. Mention the old law only as history.
- Before relying on a contested provision, check `get_related(law, "invalidated_by")`: the Constitutional Court may
  have struck it down.

## 4. Versions and dates

Search covers the latest consolidated versions. For an earlier date:
1. Find the versions: `get_law(id, mode="meta")`, or search with `all_versions=true`.
2. Open the one in force then: `get_law(id, version=...)`, or `get_article` with that version in the id.

Consolidation dates (`@cons-2026-08-10`) are **publication dates of the consolidated text, not entry-into-force
dates**. When the exact date of a change matters:
1. Find the amending law with `get_related(law, "amended_by")`.
2. Read its own provision on entry into force.

## 5. Related acts

`get_related(law_id, relation)` connects the texts:
- `implemented_by` / `based_on`: the bylaws issued under a law. Fees, procedures, forms and deadlines often live
  there, not in the law.
- `amended_by` / `amends`, `repealed_by` / `repeals`, `corrected_by` / `corrects`.
- `cited_by` / `cites`: the court decisions that cite a law or another decision.
- `invalidated_by`: the Constitutional Court striking a provision down.
- `transposes` / `references`: the EU acts behind a law.

## 6. Court decisions and other decisions

### Sections

Decisions are cut into sections:

| Section | What it holds |
|---|---|
| `#sec-header` | the parties and the OBJEKTI |
| `#sec-paraprak` | the preliminary assessment: competence, standing, deadlines (KPP only) |
| `#sec-rrethanat` | the facts |
| `#sec-pretendimet` | the parties' arguments |
| `#sec-vleresimi` or `#sec-arsyetimi` | the court's reasoning |
| `#sec-dispozitivi` | the ruling |
| `#sec-mendim` | dissents |
| `#sec-kuadri` | domestic law (ECHR judgments only) |

### Reading them

- **The title names what was asked (Objekti), not what was decided.** Read `outcome` or `#sec-dispozitivi` before
  saying who won. "Rrëzimin e kërkesës" means the request failed. For the Public Procurement Commission, `outcome`
  is its ruling, often with what the contracting authority must do next:
  - "Të pranojë ankesën": complaint upheld; "Të pranojë pjesërisht ankesën": partly upheld;
  - "Të mos pranojë ankesën" (also "Të mospranojë"): rejected; "Të mos marrë në shqyrtim": not examined;
  - "Të lejojë autoritetin kontraktor për vijimin ...": the procurement may go on;
  - "Të mbyllë çështjen" or "Të përfundojë / Të pushojë procedimin administrativ": the case closed without a
    ruling on the merits, for example a withdrawn complaint.
- Quote the court's reasoning (`vleresimi` / `arsyetimi`) as the court's view, not the parties' arguments.

### Courts and ids

- **Constitutional Court**: `al/gjk/<year>/<n>` (act_type `gjk`). Binding.
- **ECHR judgments against Albania**, in Albanian translation: `al/gjednj/<year>/<application>` (act_type `gjednj`).
  For example, al/gjednj/2026/10024-17 is application no. 10024/17. Binding.
- **High Court**: `al/gjl/<year>/<college>-<n>` (act_type `gjl`). The college is `ca` (administrative), `cv`
  (civil) or `cr` (criminal). For example, al/gjl/2024/ca-157 is vendimi nr. 00-2024-157 i Kolegjit Administrativ.
  - Decisions with `practice="unifying"` unify or change case law and carry the most weight.
  - `al/gjl/<year>/<college>-ndm-<case number>` with `practice="interim"` refers a question to the United Colleges.
    It is not a decision on the merits.
  - Other High Court decisions are persuasive.
- **Vetting** of judges and prosecutors:
  - The Independent Qualification Commission decided first: `al/kpk/<year>/<n>` (act_type `kpk`, 2017-2024).
    KPK decisions are long: the asset findings are in `#sec-pasuria`, the background check in `#sec-figura`,
    professional skills in `#sec-profesional`, the hearing in `#sec-pretendimet` and the conclusion in
    `#sec-konkluzioni`.
  - The Special Appeal Chamber heard the appeals: `al/kpa/<year>/<series>-<n>` (act_type `kpa`). Series:
    - `jr`: reassessment, the vetting appeals;
    - `rishikim`: reviews;
    - `jd`: disciplinary appeals;
    - `jd-moskalim`: decisions not to take a disciplinary case to a plenary session.
  - For a vetted judge or prosecutor, find the KPK decision. Then find the appeal with
    `get_related(kpk_id, "cited_by")`. Report the final outcome: the appeal's, if there was one.
- **Public Procurement Commission** (Komisioni i Prokurimit Publik, KPP), on complaints in public procurement:
  `al/kpp/<year>/<n>`, or `al/kpp/<year>/prot-<n>` by the complaint's protocol number when the decision has no
  number (act_type `kpp`, group and family `regulators`).
  - It is an administrative body, not a court. Under ligji 162/2020 (neni 121) its decisions are appealed to the
    Gjykata Administrative e Apelit; older ones went to the court the law then in force named (ligji 9643/2006,
    neni 64/3). For a given decision, check the appeal article of the law it applied.
  - A decision on joined complaints is held once. A search hit lists the other records of it in `same_decision`,
    `get_law` in `other_ids`; opened by another of its ids, the answer names that id in `moved_from`. Cite the id
    the answer gives.
  - Personal data is masked on a best-effort basis. Answers that name a KPP decision carry a `privacy_notice`; pass
    it on when you quote one.
  - Search by the procurement issue in Albanian (the tender, the ground of complaint), or with act_type `kpp`. Do
    not add a `subject` filter: KPP decisions have no subjects, so it hides them all. A query with only the letters
    "KPP" may find the Criminal Procedure Code instead: write "Komisioni i Prokurimit Publik" in full.
- **Decisions of the Council of Ministers and other institutions**: `al/vendim/<year>/<n>` (act_type `vendim`), in
  points: `#hyrje` is the legal basis, `#pika-3` a point, `#shtojca-1` an annex.
  - Other institutions number their decisions the same way, so read `institution`.
  - "VKM nr. 123, datë 12.3.2024" finds the Council's own decision.
  - `get_law` lists other institutions' decisions with the same number in `same_number`.

## 7. Common abbreviations

Search and open by number. These are the codes lawyers abbreviate:

| Abbreviation | Act | Number |
|---|---|---|
| | Kushtetuta | 8417/1998 |
| KC | Kodi Civil | 7850/1994 |
| KPC | Kodi i Procedurës Civile | 8116/1996 |
| KP | Kodi Penal | 7895/1995 |
| KPP | Kodi i Procedurës Penale (but see below) | 7905/1995 |
| | Kodi i Procedurave Administrative | 44/2015 |
| | Kodi i Punës | 7961/1995 |
| | Kodi i Familjes | 9062/2003 |

VKM means vendim i Këshillit të Ministrave (act_type `vendim`).

"KPA" is ambiguous. It can mean:
- the Code of Administrative Procedure;
- the Special Appeal Chamber (Kolegji i Posaçëm i Apelimit), in vetting matters.

"KPP" is ambiguous too. It can mean:
- the Code of Criminal Procedure (ligji nr. 7905/1995): an article ("neni 415 KPP"), a criminal case;
- the Public Procurement Commission (Komisioni i Prokurimit Publik): a decision on a complaint ("vendimi i KPP-së
  nr. 326/2022"), a tender, a contracting authority, an economic operator.

Decide from context. When it is unclear, try both: the Code by number, the Commission with act_type `kpp`.

## 8. Answer

- Answer in the user's language. Quote the decisive sentence of the text in its own language.
- Cite every rule by article and law, both in words and by id: "neni 705 i Kodit Civil (ligji nr. 7850/1994),
  al/ligj/1994/7850@cons-2026-08-10#neni-705". Name the version you read.
- Keep three things apart: what the law says, what bylaws add, and how courts applied it.
- Say plainly what you did not find or could not confirm, and what you searched for. For example: a missing bylaw,
  an unclear date of entry into force, or no case law.
- Do not fill gaps from memory: Avokit's texts are newer than your training.
- Cite acts published in an official journal with the journal's number and year, and court and Commission decisions
  with the body that gave them and the decision's number and date. For an `al/kpp/<year>/prot-<n>` decision, which
  has no number, give the complaint's protocol number.
- Avokit's texts are unofficial copies for legal research, not advice. Tell the user to check important points in
  the official source and with a lawyer.
- Court and Commission decisions other than the Constitutional Court's are in the paid plans. When a result's
  `plan` says something was left out, tell the user rather than answering without it.
- Never use Avokit to look up a private person. The Terms of Use forbid it.
