# DDL Concordance Analyzer

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Made with HTML/CSS/JS](https://img.shields.io/badge/Made%20with-HTML%2FCSS%2FJS-orange)](https://developer.mozilla.org/en-US/docs/Web)
[![Runs in browser](https://img.shields.io/badge/Runs-100%25%20in%20browser-brightgreen)](#-privacy--security)
[![AI-assisted](https://img.shields.io/badge/AI-Gemini%20%7C%20OpenAI%20%7C%20Claude-8A2BE2)](#-section-04-ai-interpretation)
[![Version](https://img.shields.io/badge/Version-2026--09--16-informational)](#-access-the-tool)

**From concordance lines to noticing — with a little help from generative AI.**

DDL Concordance Analyzer is a free, open-source, browser-based tool for **Data-Driven Learning (DDL)**. Paste or load search results from common corpus tools, explore KWIC lines with color highlighting, filter and sort them, extract **N-grams (clusters)**, and then ask a generative AI (**Gemini, OpenAI, or Claude**) to interpret the patterns in Japanese or English. The whole tool is a **single HTML file**: nothing to install, no server, no account.

---

## 🌐 Access the Tool

| | Link |
|---|---|
| **Run directly (GitHub Pages)** | <https://ishitatu.github.io/DDL-Concordance-Analyzer/> |
| **Project website (Google Sites: documentation + teaching materials)** | <https://sites.google.com/view/ishitatu-ddl-genai/> |
| **Published code (current version)** | <https://github.com/ishitatu/DDL-Concordance-Analyzer/blob/main/ddl_concordance_analyzer_20261218.html> |

**Offline use**: download `ddl_concordance_analyzer_YYYYMMDD.html` from this repository (open the file on GitHub → **Download raw file**) and open it in any modern browser (double-click). Concordance and N-gram analysis work fully offline; only AI interpretation needs an internet connection.

> The file name carries the build date (e.g. `20261218`). A newer date means the tool has been updated. Only the latest build is kept in the repository. `index.html` is an identical copy of the latest build, used for GitHub Pages.

---

## 🚀 Quick Start (5 minutes)

1. **Open** the HTML file (online link above, or the downloaded file).
2. **Section 01**: run a search in your favorite corpus tool (BNCLab, CRA, LEAD, LSD, Corpus Mate, SKELL, or Sketch Engine), then paste the results or load the exported file. Enter the **Node Word(s)** and click **Analyze**.
3. **Section 02**: read the KWIC lines. Color the words at L1, R1, or any other position, filter by context, and sort to make patterns visible.
4. **Section 03**: set **N** and click to extract N-grams. Click any N-gram to jump to the concordance lines that contain it.
5. **Section 04**: choose a provider, paste your API key, pick a language and prompt type, and click **Analyze** to get an AI interpretation. Ask follow-up questions as needed.
6. **Export** concordance lines, N-gram lists (CSV), or the AI conversation (TXT).

---

## ✨ Key Features at a Glance

| Area | What you get |
|---|---|
| **Input sources** | BNCLab (TSV), Corpus of Research Articles (CRA), LEAD (CSV), Life Science Dictionary (LSD), Corpus Mate, SKELL, Sketch Engine (TXT) — with **auto-detection** |
| **KWIC display** | Left / Node / Right columns, resizable; wildcard node words (`analy*`); alternatives (`play (a\|an) * role`); multi-word nodes |
| **Color highlighting** | Red / blue / green at any position L5–R5, single positions or ranges |
| **Filtering** | Context search (Exact / Partial / Within *n* words); BNCLab speaker filters (Corpus / Gender / Age / Region / Social Class); row selection and deletion |
| **Sorting** | By any position (L5–R5) in the Left, Node, or Right column, A→Z or Z→A, with word frequencies at the sorted position |
| **N-gram / cluster analysis** | N ≥ 2; Left / Right / Both; include node; node position (Any / First / Last); minimum frequency; stop-word removal; Exact / Partial / Exclude filters |
| **Pattern ↔ example** | Click an N-gram to filter the concordance to matching lines; jump back with one click |
| **AI interpretation** | Gemini / OpenAI / Claude; Japanese or English; Simple or Detailed prompt (editable); follow-up questions; TXT download |
| **Export** | Concordance lines, N-gram CSV, AI conversation TXT |

---

## 🧭 Design Principles

- **Bring your own corpus tool.** Rather than hosting a corpus, the analyzer works on the output of the corpus tools students already use in class. This keeps the tool small and the workflow familiar.
- **From lines to patterns and back.** Every N-gram links back to its concordance lines, so learners can move between abstraction (patterns) and evidence (examples) in one click.
- **Noticing first, AI second.** The AI interpretation is designed as a *follow-up* to the learner's own observation: color highlighting, sorting, and N-gram extraction come first, and the AI prompt is built from the lines the learner has already narrowed down.
- **Local-only processing.** Concordance data never leaves the browser except when the learner explicitly sends it to an AI provider with their own key.

---

## 📥 Section 01: Input

Paste search results as text, or load a file with one of the three buttons. The source is detected automatically (**Auto**), but you can select it manually.

| Source | How to input | Notes |
|---|---|---|
| **BNCLab (BNC)** | 📂 BNCLab TSV | Speaker metadata enables the BNCLab filters in Section 02 |
| **Corpus of Research Articles (CRA)** | Paste | |
| **LEAD** | 📂 LEAD CSV | |
| **Life Science Dictionary (LSD)** | Paste | Medical / life-science English |
| **Corpus Mate** | Paste | |
| **SKELL** | Paste | |
| **Sketch Engine** | Paste or 📂 Sketch Engine TXT | Concordance and collocation views |

- **Node Word(s)**: the search word(s). `*` is a wildcard (e.g., `analy*` matches *analyze*, *analysis*, *analytical*). Multi-word nodes are supported.
- **Alternatives**: write `(a|an)` to accept either word in that slot, e.g. `play (a|an) * role` matches both *play a central role* and *play an important role*. The checkbox **(a|an) = either word** is on by default; turn it off to search for `(`, `)` and `|` as ordinary characters.
- **Hyphen between words**: with the checkbox **Hyphen between words = space** (on by default), the words of a multi-word node may also be joined by a hyphen, so `single cell` matches *single-cell* and `* cell` matches *T-cell*. This follows LSD, which counts such lines as hits; turn it off to accept spaces only.
- **LSD line check**: if some numbered LSD lines contain the node only inside a longer word, the analyzer keeps them and lists their numbers under the stats bar; numbered lines without the node are listed as left out, so the line count can be checked against LSD.
- **Clear** resets all sections.

---

## 🔍 Section 02: Concordance Display

- **Stats bar**: number of lines, filtered lines, node word, and detected source
- **Color highlighting**: three independent color groups (red / blue / green). For each, pick one position or a range from L5 to R5 (including the node) — e.g., red at L1 and blue at R1–R2
- **Context Search**: keep only lines whose left, right, or both contexts contain a given word — **Exact** (whole word), **Partial** (any substring), or **Within** *n* words of the node
- **Sort**: choose a column (Left / Node / Right), a position (L1, R1, …), and an order (A→Z / Z→A). The frequencies of the words at that position are shown above the table
- **Row selection**: check rows and **Delete Selected**; **Select All** / **Deselect All** available
- **BNCLab Filters** (BNCLab data only): multi-select Corpus / Gender / Age / Region / Social Class; combine groups to narrow results; hover over a row for speaker details. These filters also apply to N-gram analysis
- **Show More** expands long tables; column borders can be dragged to resize
- **Export** saves the displayed lines to a file

---

## 📈 Section 03: N-gram / Cluster Analysis

- **N** (2 or more), **Context** (Both / Left / Right), **Include Node**, **Node Pos** (Any / First / Last), **Min Freq**
- With *Include Node*: Left N-grams end at the node, Right N-grams start at it, Both uses either or both sides. Frequencies count concordance lines
- **Sort** by frequency or A–Z; **Filter N-grams** with Exact / Partial / Exclude; optional **Stop Words** removal
- **Click an N-gram** to display only the concordance lines that contain it. The N-gram list and its frequencies stay unchanged while you browse, and **Back to N-grams** returns you to the list
- **Export CSV**

---

## 🤖 Section 04: AI Interpretation

The displayed concordance lines (after filtering and sorting) are inserted into a prompt and sent to the selected provider.

| Setting | Options |
|---|---|
| **Provider** | Gemini / OpenAI / Claude |
| **API Key** | Your own key (never stored) |
| **Language** | 日本語 / English |
| **Prompt Type** | **Simple** (short summary of patterns) / **Detailed** (EAP/ESP-oriented analysis of collocation, grammar, and function) |

- The generated prompt is shown in an editable box, so teachers can adapt it for their class
- **Add Question** lets you ask follow-ups in the same conversation
- **📥 Download TXT**: the whole conversation or a single response

> **About API keys**
> The key stays in the browser for the current session and is sent directly to the provider's API over HTTPS. It is never sent to, or stored on, any server belonging to this tool (there is no server), and it is cleared when you reload the page. API usage may incur charges according to the provider's pricing.

---

## 🎓 Intended Uses

- DDL activities in university English courses (EAP / ESP, including medical and life-science English)
- Presenting corpus search results in class to promote **noticing** of collocations, grammatical patterns, and formulaic sequences
- Observing N-grams including a target word
- Practicing corpus pattern interpretation with generative AI as a discussion partner
- Comparing learner observations with AI interpretations as a critical-thinking exercise

---

## 💾 Export

- **Concordance lines** (displayed, filtered set)
- **N-gram lists** as CSV
- **AI conversation** as TXT (all turns or a single response)

---

## 🔒 Privacy & Security

- ✅ Concordance and N-gram analysis run **entirely in your browser**; no data is uploaded anywhere
- ✅ The only outgoing requests are Google Fonts (for display) and, **only when you click Analyze in Section 04**, the AI provider you selected
- ✅ No account, no cookies, no tracking, nothing written to local storage
- ✅ Use your own API key; the tool does not include or require any shared key

---

## 🛠️ Technical Notes

- Any modern browser with ES6+ support (Chrome, Edge, Firefox, Safari); JavaScript must be enabled
- Vanilla JavaScript, HTML, and CSS — no external libraries
- File size: approximately 120 KB; loads instantly
- Because the tool is a single self-contained file, it can be archived together with a lesson's materials to guarantee that the exact version used remains available
---

## 📌 How to Cite

**Software:**

```
Ishii, T. (2026). DDL Concordance Analyzer [Computer software].
https://github.com/ishitatu/DDL-Concordance-Analyzer
```

When reporting results, please also state the build date shown in the file name (e.g. `ddl_concordance_analyzer_20261218`), the corpus tool used as the data source, and, for AI interpretations, the provider and model name displayed by the tool.

---

## 🤝 Contributing & Feedback

Bug reports, feature requests, and pull requests are welcome via [GitHub Issues](https://github.com/ishitatu/DDL-Concordance-Analyzer/issues). When reporting a bug, please include the build date, your browser, the input source (e.g., BNCLab, Sketch Engine), and, if possible, a small sample that reproduces the problem.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Tatsuya Ishii**, Faculty of Humanities and Social Sciences, Kochi University

## 🙏 Acknowledgments

- The developers and maintainers of BNCLab, CRA, LEAD, Life Science Dictionary, Corpus Mate, SKELL, and Sketch Engine, whose search interfaces this tool builds on
- Students in the medical English courses whose classroom use shaped the tool's design

---

**Happy noticing! 📖✨**
