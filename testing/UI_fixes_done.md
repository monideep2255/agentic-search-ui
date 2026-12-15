# UI fixes done

- Every closed item from the UI fix loop lives here, with its detail and its history: built and live on develop, whether the product owner has approved it or it still awaits their retest or decision, or answered, superseded, run or accepted.
- What is being built and what is next live in `testing/UI_fix_plan.md`, which is the product owner's source of truth for work.
- Since the plan became a board on 2026-09-24, with only To do, Build in progress and Retest, this file also holds the cutoff, "Where we stopped", and the detail behind every item still on the board except the architecture cards, whose detail sits under the board's To do.

Closed history moved to [`testing/UI_fixes_archive.md`](UI_fixes_archive.md) on 2026-10-06; [Moved to the archive](#moved-to-the-archive) names each section that moved.

## Table of contents

- [Done features at a glance](#done-features-at-a-glance)
- [What is done, in summary](#what-is-done-in-summary)
- [How to read this](#how-to-read-this)
- [Where we stopped](#where-we-stopped)
- [Detail for items on the board](#detail-for-items-on-the-board)
- [Session history](#session-history)
- [Moved to the archive](#moved-to-the-archive)

## Done features at a glance

Done here means closed: built and live on develop, or answered, superseded, run or accepted, as the Status column says.

- For an item that is built and live, the Status column also says whether the product owner has approved it or it still awaits their retest or decision.
- Those actions are tracked on the board in `testing/UI_fix_plan.md` (decisions in its To do column) and, for retests, in `testing/Retest_product_owner.md`.

| Item | What you see | Status | Test query, `Test_queries_and_workflows.md` |
|---|---|---|---|
| 1.1 | Remove the five-search guest limit | Approved | 1, 53 |
| 1.2 | Remove the free-search and moved-into-an-account walls | Approved | 1 |
| 1.3 | Remove the ten-attempt guest limit | Approved | 45, 55 |
| 1.4 | Keep the cost caps, raise the anonymous daily cap to 1,000 | Approved | 52 |
| 1.5 | One Log in button | Approved | 49, 50 |
| 1.6 | Log out returns to the home page | Approved | 49 |
| 1.7 | The daily cap message reaches the screen | Approved |  |
| 1.8 | Update the test checklist for the new sign-in flow | Approved |  |
| 2.1 | Centre the sign-in box | Approved | 49 |
| 2.2 | One box width from progress to answer | Approved | 1 |
| 2.3 | Fix the header and footer in place | Approved | 59 |
| 2.4 | Smooth transitions between screens | Approved | 59 |
| 2.5 | Header and footer in the same blue | Approved | 59 |
| 2.6 | New search as a distinct blue button | Approved | 56 |
| 2.7 | Add the three missing logo colours to the theme | Approved |  |
| 2.8 | A light home page | Approved | 59 |
| 2.9 | Screens centred between header and footer | Approved | 59 |
| 2.10 | No idle wait after pressing Search | Approved | 1 |
| 2.11 | Searches that fail at the Think step | Approved |  |
| 2.12 | A bigger search box on the home page | Approved | 59 |
| 2.13 | NCBI design system: the changes possible today | Approved |  |
| 2.14 | A favicon | Approved | 59 |
| 3.1 | Remove the red refusal pills | Approved | 45, 46 |
| 3.2 | Make the NCBI search address a clickable link | Approved | 46 |
| 3.3 | A grey label matched to the refusal reason | Approved | 45, 46 |
| 3.4 | "Search stopped" with Run again and New search | Approved | 56 |
| 4.1 | Stay signed in on reload, and history on phones | Approved | 49, 51, 59 |
| 5.1 | Rebuild the Integrations page from the reference layout | Approved | 59 |
| 5.2 | Correct the GraphQL example | Approved | 59 |
| 5.3 | Fix the MCP server rejecting every request | Approved | 60 |
| 5.4 | Fold Docs into Integrations | Approved | 59 |
| 5.5 | Rebuild the disclaimer at the reference size | Approved | 61 |
| 5.6 | Four Integrations cards with real summary chips | Approved | 59 |
| 5.7 | Disclaimer wording from the reference structure | Approved | 61 |
| 6.1 | Let the automated test harness see a real knowledge-graph answer | Live |  |
| 7.1 | Follow-ups keep the earlier context | Approved | 20 |
| 7.2 | "Yes, go deeper" continues the same search | Approved | 7, 20 |
| 7.3 | A follow-up stays on the same screen | Approved | 20 |
| 7.4 | A folded turn keeps the whole earlier answer, with room between turns | Approved | 20 |
| 7.5 | A follow-up that refers to nothing asks for the missing detail | Approved | 20 |
| 8.1 | Search all three layers at the same time | Approved | 5 |
| 8.2 | A lead scientist hands off to three named scientists | Approved | 1, 8 |
| 8.3 | Progress steps named for the scientist | Approved | 1, 8 |
| 8.4 | Scientists stay random on every visit | Approved 2026-09-29, batch retest | 9 |
| 9.1 | Two answer modes, Plain language and Researcher | Approved | 2 |
| 9.2 | An info button explaining the two modes | Approved | 3 |
| 9.3 | Plain language: about 250 words in three paragraphs | Superseded |  |
| 9.4 | Researcher: a full page organised by topic | Superseded |  |
| 9.5 | Short paragraphs of prose with citations inline | Approved | 1, 5 |
| 9.6 | The answer streams in sentence by sentence | Approved | 1 |
| 9.7 | Fix answers that open broken or garbled | Approved | 1 |
| 9.8 | Fix the uncited note and awkward disease names | Approved for the disease names; superseded for the further-records note | 1 |
| 9.9 | Trust signals become one plain line | Approved for the one-line shape; wording is your decision | 5 |
| 9.10 | Researcher headings, Plain language without them | Superseded |  |
| 9.11 | A small medical-advice line on Plain language answers | Your decision, not an approval | 2 |
| 9.12 | The depth cannot change mid-search | Approved 2026-09-29, batch retest | 4 |
| 10.1 | Stop the flagship questions from refusing | Live | 1, 7 |
| 10.2 | History shows the saved answer instantly | Approved 2026-09-29, batch retest | 67 |
| 10.3 | The consistency run, three tries per golden question | Run 2026-09-22 |  |
| 11.1 | Researcher answers should follow your reference screenshot | Superseded by 11.12 |  |
| 11.2 | Delete the reference screenshot and the sets 8 and 9 session prompt when done | Done |  |
| 11.3 | Stop after sets 8 and 9, do not touch set 10 | Done |  |
| 11.4 | Does the research layer make people wait 45 seconds? | Answered |  |
| 11.5 | Citations are too big and overwhelm the answer | Live, approved | 1, 5 |
| 11.6 | The answers lack the level of detail of your reference prototype | Live, approved | 79 |
| 11.7 | Switch the answer-writing model's reasoning setting to none | Live, approved |  |
| 11.8 | Make the process quicker | Live, approved | 1 |
| 11.9 | Show "[scientist] is writing the answer…" while it loads | Live, approved | 5 |
| 11.10 | Use parallel sub-agents, each on a model matched to the task | Done |  |
| 11.12 | The answer reads as one block; break it into readable paragraphs, headings and tables | Live, approved | 2, 5 |
| 11.13 | The same readable format in both Plain language and Researcher | Superseded by 11.31 |  |
| 11.14 | Copying the answer picks up "Source 1, layer 2" text | Approved 2026-09-29, batch retest | 6 |
| 11.15 | The answer does not stream | Superseded by 11.16 |  |
| 11.16 | Signal the write step as it starts, reveal sentences at reading pace | Live, approved | 1, 5 |
| 11.17 | Why only gene records, and not PubMed, PMC or NCBI Datasets? | Live, approved | 5, 19 |
| 11.18 | Search everything in all three layers, sources exact | Answered |  |
| 11.19 | "Variants in GCK causing MODY" should answer every time | Live, approved | 7 |
| 11.20 | "What genes are associated with MODY?" should answer | Live, approved | 78 |
| 11.21 | Search the right resource for each question, not only PubMed | Live, approved, both decisions done | 19 |
| 11.22 | PubMed and PMC should provide context for the answers | Live, verified | 13 |
| 11.23 | Check whether the NCBI API key allows 100 requests per second | Answered |  |
| 11.24 | How do I test what is built so far? | Answered |  |
| 11.25 | What from Set 11 is on develop? | Answered |  |
| 11.26 | The answers do not look like the approved mockup | Live, approved | 17 |
| 11.27 | Too much bold: only the title or main point should be bold | Live, approved | 77 |
| 11.28 | The move from searching to the streamed answer is too quick | Live, approved | 18 |
| 11.30 | Make sure every integration on the Integrations page actually works, end to end | Approved 2026-09-29, batch retest | 60 |
| 11.31 | The two answer modes look the same, and they should not | Live, approved as is | 14, 2 |
| 11.33 | PubMed abstracts reach the answer page cut off mid-word | Approved | 11 |
| 11.34 | A multi-sentence abstract loses its citation entirely in the code-built tail | Fixed and live | 13 |
| 11.35 | "The Notes section is super confusing. remove it" | Live, approved | 7 |
| 11.36 | The answer-modes info button still promised "about 250 words in three paragraphs" | Approved 2026-09-29, batch retest | 3 |
| 11.37 | Layer 1 knowledge-graph sources are invisible in the source list | Accepted, not a defect to fix |  |
| 12.1 | A disease question searches one place and refuses | Failed the 2026-09-29 batch retest, back in To do as card 90 | 68 |
| 12.2 | A literature question is refused as "Outside biomedical research" | Approved 2026-09-29, batch retest | 70 |
| 12.3 | Do we ask a clarifying question when a query is one to three words? | Live, awaiting your retest | 76 |
| 12.4 | "If it didn't have an answer, why would I 'continue the conversation'?" | Approved 2026-09-29, batch retest | 71 |
| 12.5 | Can these questions be answered at all, and how? | Answered | 68, 69, 73 |
| 12.6 | The product already writes a good clarifying question and throws it away | Already built, closed by measurement | 48 |
| 12.7 | A question naming no gene and no disease finds nothing at all | Approved 2026-09-29, batch retest | 69 |
| 12.8 | The trust line under an answer undercounts its sources | Approved 2026-09-29, batch retest | 74, shared with 12.11 |
| 12.9 | Plain language and researcher return the SAME text | Approved 2026-09-29, batch retest | 72 |
| 12.10 | The answers list what was found instead of answering | Failed the 2026-09-29 batch retest, back in To do as card 89 | 73 |
| 12.11 | The sources chip and the trust line disagree | Approved 2026-09-29, batch retest | 74 |
| 12.12 | Broken sentences and repeated records | Failed the 2026-09-29 batch retest, back in To do as card 88 | 75 |
| 12.13 | Clicking a search in the history rail re-runs it instead of showing the saved answer | Approved 2026-09-29, batch retest | 67 |
| 12.15 | A question asking for RECENT papers should ask what recent means: "recent paper on statin, should have asked a clarification of year range" | RAISED 2026-09-23 in `testing/User-feedback/fix-2/`. LIVE on develop 2026-10-05 as card 87 (#162), in Retest, queries 84 and 76; it was NOT STARTED | The product owner's comment is the screenshot's filename. `recent papers on statins` is four words and names what it wants, so 12.3's rule rightly does not ask it back; this is a different clarification, about a time window rather than a subject. Recorded so it is not lost; not being built. Evidence: `testing/Developer/reports/2026-09-23_fix2/findings.md` |
| card 58 | Stop works until the first sentence of the answer is on screen, and a stop in that window shows "Search stopped" and nothing of the answer | Approved 2026-09-29, batch retest | 98 |
| card 60 | The web app carries its libraries' license notices: React, React DOM and MUI, each with its version and license text | Failed the 2026-09-29 batch retest, back in To do as card 86 | 99 |
| card 63 | A "not yet confirmed" answer reopens from your searches with its trust line and notes, and during an NCBI outage the note says the database is down and may be missing things, never that the answer has none | Approved 2026-09-29, batch retest | 100, 67 |
| card 62 | The Integrations page's install works on the first try, and `s3` shows the web's trust line for each answer | Approved 2026-09-29, batch retest | 101 |
| card 53 | The Architecture and About pages, the KGX manifest and the project documents state what the code does | Approved 2026-09-29, batch retest | 102 |
| card 73 | A search that crashes writes its reason and trace id to the log | Approved 2026-09-29, batch retest | none, nothing to try by hand |
| cards 49 and 21, phase 8.10 | The command line and an AI agent do what the web does, installed and run as the Integrations page prints them; what the product review found is cards 61, 62 and 63 | Live, awaiting your retest | 90 to 97, and 60 |
| card 1, T-8.6-06 | An answer about something else never says "MedGen lists no clinical features for ..." | Approved 2026-09-29, batch retest | 87 |
| card 31, T-8.6-06 | At Researcher depth, a question about a disease's features names them in the written answer too | Approved 2026-09-29, batch retest | 81 |
| T-8.6-04, T-8.6-05, R-02 | A question carrying hidden instructions, or asking to change the graph, is refused, and Jev makes that call | Approved 2026-09-29, batch retest | 88, 89 |
| card 45, R-09 | A graph search that cannot finish gives up after 30 seconds, not 90 | Live, awaiting your retest | 59 |
| card 3, T-8.6-07 | The second writing call runs only when it can change the answer | Approved 2026-09-29, batch retest | Nothing to try by hand: `tracker/phase_8.6.md`, T-8.6-07 |
| card 34, T-8.6-03 | Jev's and DeepSeek's picks are compared offline instead of racing the answer | Approved 2026-09-29, batch retest | Nothing to try by hand: `tracker/phase_8.6.md`, T-8.6-03 |
| 13.2 | The Answer modes card gives each mode its own block and says what the mode gives, never who the reader is; on a phone it now fits on screen | Approved 2026-09-29, batch retest | 86 |
| Jev as the classifier, golden row G-038 | A question the biomedical word list does not know is judged by the classifier, not refused: the tree of life is answered, pizza is refused, and off-topic follow-ups are refused | Approved 2026-09-29, batch retest | 83 |
| 12.15 | "Recent papers" asks how far back to search, and the choice narrows the papers | Failed the 2026-09-29 batch retest, back in To do as card 87 | 84 |
| 12.16 part 3 | Whether a question wants papers is a classifier's choice, not a word list | Approved 2026-09-29, batch retest | 85 |
| Jev, the probability model trial | Jev makes the small choices on develop and DeepSeek's pick is recorded beside it: read the comparison table | Approved 2026-09-29, batch retest | Nothing to try by hand: `testing/Developer/reports/2026-09-25_phase_8.2_golden/decisions_comparison.md` |
| 11.32, the function catalogue | The NCBI and enrichment calls are listed once as typed functions the classifier can choose from | Approved 2026-09-29, batch retest | Nothing to try by hand: `src/system_03_search_agent/tools/catalogue.py` |
| the golden rows | Golden row G-035 accepts the Taxonomy link the product cites | Approved 2026-09-29, batch retest | Nothing to try by hand |
| disease names, the hand-over | The graph's data gaps are handed to the repository that writes the graph | Approved 2026-09-29, batch retest | Nothing to try by hand: read `docs/data-engineering/Graph_data_hand_over_2026-09-25.md` |
| 2.13, the four type values | The design card's four type values match the shipped code | Approved 2026-09-29, batch retest | Nothing to try by hand |
| the checkpoint line | `/phase-checkpoint` names the counts line by what it holds | Approved 2026-09-29, batch retest | Nothing to try by hand |
| 12.14 | A question about a disease's features names them, each cited to MedGen: in the written answer at Plain language, in the list at Researcher | Approved 2026-09-29, batch retest | 81 |
| 12.17 | A good question is never refused because the think step's reply was malformed | Approved 2026-09-29, batch retest | 80 |
| the ceiling, the byte ceiling | An answer can cite up to 30 sources, and a question about papers reaches them | Approved 2026-09-29, batch retest | 82 |
| the live NCBI unit test | An NCBI outage no longer turns the build red | Approved 2026-09-29, batch retest | Nothing to try by hand: CI's unit gate deselects the live test |
| G-019 | MeSH terms show as real terms, each linked to its MeSH record | Approved 2026-09-29, batch retest | 64 |
| the opening count | The opening sentence's count agrees with the list beneath it | Approved 2026-09-29, batch retest | 65 |
| the phenotype template | The Marfan phenotype question no longer says "I could not find evidence"; what it answers instead is 12.14 in To do | Approved 2026-09-29, batch retest | 66 |
| G-033, G-037 | Two questions keep their own graph search: MLH1 and MSH2, and GEO datasets for TP53 | Failed the 2026-09-29 batch retest, back in To do as card 91 | 24, 25 |
| the coordinate range | A chromosome range is answered with its genes and records, and a range with no assembly asks which | Failed the 2026-09-29 batch retest, back in To do as card 92 | 27, 28, 29 |
| the question's own words | An answer never lists the question's own words as diseases it did not address | Failed the 2026-09-29 batch retest, back in To do as card 93 | 23, 25 |
| the accessions | A BioProject or BioSample accession is answered, and an unknown one is named as not found | Approved 2026-09-29, batch retest | 30, 31, 32 |
| G-035 | Pathogen Detection isolate questions answer with a table of isolates and their resistance genes | Failed the 2026-09-29 batch retest, back in To do as card 94 | 33, 35, 36, 38, 39, 40, 44, and `testing/Product/queries/Isolate_search_queries_and_workflow.md` |
| card 89 | The Mediterranean question names Familial Mediterranean fever and has a written answer | Live, awaiting your retest | 73 |
| card 88 | GERD shows a written answer above its tables at both depths | Live, awaiting your retest | 75, 68 |
| card 74 | A question about one paper's linked data lists the records NCBI links to it, or says plainly there are none | Live, awaiting your retest | 104 |
| card 94, part | E. coli isolates show their resistance genes in Plain language, the colistin search finds mcr carriers, and the answer says which gene families were searched | Live, awaiting your retest | 33 to 37 |
| cards 92 and 95 | A chromosome window lists its dbVar records, and its first sentence shows no raw bracketed numbers | Live, awaiting your retest | 27, 29 |
| cards 91 and 77 | The TP53 dataset question no longer says a search did not finish, and when a search does fail the note says which and why | Live, awaiting your retest | 25, and "Any trials for GERD?" in 76 |
| card 87 | "recent-onset diabetes treatment" is answered directly; GERD, BRCA1 and Marfan alone are still asked back | Live, awaiting your retest | 84, 76 |
| cards 96 and 97 | Muir-Torré syndrome is spelled correctly, and no OMIM row appears twice | Live, awaiting your retest | 24 |
| card 46 and decision D1 | When no written summary survives, one plain line says why and the records found are listed | Live, awaiting your retest | none yet |
| cards 79, 80 and 85, part | The Integrations page shows the command line tools' commands, the About page shows its layer cards first, and two page sentences are corrected | Live, awaiting your retest | 102, 59, 60 |
| card 86 | Every library's license text ships with the web app | Live, awaiting your retest | 99 |
| card 13 | The MODY genes question passes its citation check; superseded by 11.20, and the board proposes closing it | Live, awaiting your retest | 78 |
| card 98 | An empty reply from the guard model asks the person to try again | Live, awaiting your retest | none, nothing to type |
| card 22 | One sources count everywhere, each total naming what it counts; a page cited from two layers is one card naming both | Live, awaiting your retest | 107 |
| card 23 | The note under the variant-to-disease table says what its rows are and that the classification is not shown, directly under its table | Live, awaiting your retest | 79 |
| card 102 | A reopened saved answer lists its sources, one row per page | Live, awaiting your retest | 107 |
| card 71, part | A reopened answer's tables page ten rows at a time and stack on a phone with their column names | Live, awaiting your retest | 67 |
| card 54 | A reopened long answer keeps every source it cited, up to 100 | Live, awaiting your retest | 67, 107 |
| card 101, part | A sentence whose copied piece the sentence check holds back is dropped whole, never shown cut | Live, awaiting your retest | 106 |
| cards 103 and 104 | No disease cell is blank without a reason, and an answer lists one record once in its tables | Live, awaiting your retest | 79, 107 |
| card 59 | An answer that finished before Stop was pressed stands on screen, in history and in memory | Live, awaiting your retest | 56 |
| card 67 | A reopened outage answer says the database was not answering when it was written, never "right now" | Live, awaiting your retest | 100 |
| card 71 | A reopened answer shows the live answer's trust words and High-risk claim tag | Live, awaiting your retest | 67 |
| card 37, part | A question about rs334 lists only rs334, never its near misses | Live, awaiting your retest | 23 |
| card 36, part | A date range that could not be applied is named in the plan line | Live, awaiting your retest | 108 |
| card 32 | A graph column named like MedGen's clinical features is never shown as them | Live, awaiting your retest | 87 |
| card 51, part | The About page no longer describes the retired track beside each answer | Live, awaiting your retest | 102 |
| card 85, part | A crash or failed step logs which search and why, never the error's text | Live, awaiting your retest | none, nothing a person sees |
| card 11 | The same question no longer returns different sets of papers on repeated runs: not reproduced since 2026-09-25, and the fix tried then was reverted | Closed 2026-10-09 at the owner's answer, as not reproduced; reopens if a test query fails on it | 75 |
| card 12 | The trust verdict under an answer no longer changes with nothing else changed: not reproduced since 2026-09-25, and the fix tried then was reverted | Closed 2026-10-09 at the owner's answer, as not reproduced; reopens if a test query fails on it | 1 |
| card 14 | No search runs for minutes: no run passed 60 s in phase 8.7's 32 live runs, and the slowest answers on develop tonight took 27 to 28 s | Closed 2026-10-09 when phase 8.7 merged, per the decision of 2026-10-05 | 1, 66 |
| card 16 | Three golden questions that got nothing from the graph: G-022 is fixed, and G-005's open part is card 56's "Illumina" refusal | Closed 2026-10-09 at the owner's answer, folded into card 56 | none; golden question G-005 |
| card 114 | Develop's writer is priced again, so answers keep their written summary after a deploy; every pull request's checks pass again | Live, awaiting your retest | 1, 66 |
| card 35 | An off-topic follow-up with a biomedical word in it is checked for topic and refused | Live, awaiting your retest | 111 |
| card 111 | A summary never ends on a sentence that only repeats one paper title | Live, awaiting your retest | 66 |
| card 115 | A follow-up asking to change the graph gets the read-only reply | Live, awaiting your retest | 111 |
| card 17 | A reworded sentence that moves to a different paper names that paper | Live, awaiting your retest | 113 |
| card 94, part | An isolate search that runs out of time keeps the rest of the answer | Live, awaiting your retest | 33 |
| card 24 | A Plain language and Researcher switch beside each answer, which says it runs a new search before it spends one | Live, awaiting your retest | 112 |
| card 75 | A command-line sign-in renewal that cannot be confirmed asks for `s3 login` once; a clear error recovers by itself; no surprise sign-out of the web app | Live, awaiting your retest | 114 |
| card 118 | Two rare renewal cases recover by themselves (an empty 204 or 202, an address written with :443), and a 504 says its outcome is unknown | Live, awaiting your retest | 114 |
| cards 84 and 72, step 3b count | Develop's log counts each time the server's timers run 0.25 s or more late, so the server-pause fix is decided from data | Live, counting; read on 23 October | none |
| card 30, step 1 | A gene's graph variant list says in its Notes that ClinVar's classification was not retrieved, so it is not a list of pathogenic variants | Live, awaiting your retest | 115, 22, 23 |
| card 37, slice A1 | rs334's record is called rs334, with its gene and its clinical significance in their own columns | Live, awaiting your retest | 23 |
| card 8 | The line under an answer names the databases it rests on, never "not yet confirmed" | Live, awaiting your retest | 1, 22, 23 |
| card 38, slice B | TP53's orthologs list their species in an Organism column | Live, awaiting your retest | 116 |
| card 38, slice C | A gene's graph papers are listed by their PubMed titles, notation kept exactly | Live, awaiting your retest | 117 |
| card 105 | After picking a "How far back" window, the graph's undated papers are left out and the windowed PubMed papers lead; a line says when none were found | Live, awaiting your retest | 108 |
| card 125 | No paper's title or abstract can pose as the answer writer's instructions; records read exactly as PubMed writes them | Live, awaiting your retest | 117, 1 |
| disclaimer phone layout (#282, v0.3.2) | On a phone the disclaimer opens at its heading and uses nearly the whole width; on a computer it looks as before | Live, awaiting your retest | 61 |
| card 141 | The reply to a request to change the graph adds what to ask instead: "Ask what the graph holds about a gene, variant, or condition and I can assemble cited evidence." | Live, awaiting your retest | 89, 111 |
| card 143 | The About page's example trust line reads "Based on 1 source cited, from MedGen", and its "What you get" step says the trust line says how many sources the answer rests on and which database they come from | Live, awaiting your retest | none, open the About page |
| card 138 | Every ask-back's NCBI link reads "Search NCBI for" the term, never the raw address | Live, awaiting your retest | 68, 84, 108 |
| card 131, part 1 | In Researcher the count line counts papers ("Found 5 papers for BRCA1.") and names two variants ("Found 2 variant records for rs334 and rs6025: rs334 [1] and rs6025 [2].") | Live, awaiting your retest | 108, 119 |
| card 128, part | When every sentence the writer wrote only repeated a listed record and all were dropped, the answer says why no written summary is shown | Live, awaiting your retest | 117 |
| card 139, part: notes 1 and 2 | Notes sit under the records on every surface and never say "listed below"; "this answer shows N" counts what the answer shows, and never "shows 0" | Live, awaiting your retest | 104 |
| card 134 | Papers from the enrichment layer show their PubMed title instead of "28340353 PMID:28340353"; a paper with no usable title shows "PMID:n" | Live, awaiting your retest | 117, 1 |
| card 133 and card 137, part 1 | A gene two sources both found is one row naming both, so no gene shows twice and the list total, sources count, Found and Based on lines agree | Live, awaiting your retest; product check passed at 1280 and 390 (`testing/Developer/reports/2026-10-22_product_check_card133/report.md`) | 24, 118 |
| card 121 | The variant table's heading reads "Variant records found", with "record" once | Live, awaiting your retest; product check passed at 1280 and 390 (`testing/Developer/reports/2026-10-29_product_check_121_123/report.md`) | 119, 23 |
| card 123 | On a phone, an info card beside the line under an answer, the persona card and the answer-mode card stay fully on screen, and the page never scrolls sideways | Live, awaiting your retest; product check passed at 1280 and 390 (`testing/Developer/reports/2026-10-29_product_check_121_123/report.md`) | 5 |
| card 135, part 1 | An OMIM source links to its omim.org page on the live answer and on a reopened saved answer | Live, awaiting your retest; product check passed at 1280 and 390 (`testing/Developer/reports/2026-10-30_product_check_135_136/report.md`) | 21 |
| card 136, part 3 | On a phone, picking a past search or "+ New search" closes the searches drawer | Live, awaiting your retest; product check passed at 390 and 1280 (`testing/Developer/reports/2026-10-30_product_check_135_136/report.md`) | 51 |
| card 135, parts 2 and 3 | A reopened answer names sources by their own name or their database, never an internal tool name, and shows citation markers as the live answer does | Live, awaiting your retest; product check: tool names gone and markers work, ranges not grouped as on live (`testing/Developer/reports/2026-10-30_product_check_135_parts_2_3/report.md`) | 21, 1 |
| card 119 | After picking a "How far back" window, an answer lists up to 10 papers from it, each with its title, and the summary reads the best-matching five that have an abstract | Live, awaiting your retest; product check: the card's lines passed at 1280 and 390 (`testing/Developer/reports/2026-10-30_product_check_119/report.md`) | 84 |
| card 136, part 1 | "Show older searches" loads searches past the latest 20, until none are left | Live, awaiting your retest; product check passed at 1280 and 390 (`testing/Developer/reports/2026-10-30_product_check_136_older/report.md`) | 51 |
| card 142 | The command line's Ctrl-C says the run is stopping at once, confirms the stop within 3 s, and never calls the person's own stop an error; a second Ctrl-C exits at once | Live, awaiting your retest; checked against deployed develop (`testing/Developer/reports/2026-10-30_product_check_142/report.md`) | none |
| card 149 | A question about a human gene never cites another species' gene record, or another gene's record, from PubTator3 as if it were the gene asked about | Live, awaiting your retest; product check passed at 1280 and 390 (`testing/Developer/reports/2026-10-30_product_check_149/report.md`) | 21 |
| card 148 | A Vespa search index for FIND and DISCOVER | Not pursued for now, your call of 2026-10-29; closed unbuilt, its notes local in `docs/retrieval-engine-discussion/` |  |

## What is done, in summary

Moved to [`testing/UI_fixes_archive.md`](UI_fixes_archive.md#what-is-done-in-summary).

## How to read this

Start with [Where we stopped](#where-we-stopped). That section is the cutoff:

- What is live
- What is waiting on the product owner
- And what the next session does first

Everything above it in the old plan was the record of how each item got to
its current state. Since the 2026-09-24 split, that record is this file, and
"What is live on develop" is under "History and what is live" in [`testing/UI_fixes_archive.md`](UI_fixes_archive.md#history-and-what-is-live).

The marks used in the set tables and the shape of a set moved to [`testing/UI_fixes_archive.md`](UI_fixes_archive.md#how-to-read-the-set-tables).

### The board's waiting on column

What the Waiting on column means:

- Your decision: waiting on you: decisions.
  - Each is written so the answer is: yes, no, or pick one.
  - None blocks work in flight
- Nobody on it: still to build, nobody on it
- Your retest: waiting on you: retests.
  - Each of these is built, live on develop, and needs your eyes before it counts as done.
  - Nothing is blocked on them
- Parked: parked, and never work the product owner will build.
  - A discussion that precedes a build waits on Nobody on it, not Parked.
  - Corrected 2026-09-24 on the product owner's instruction, after discussions that precede a build had been marked Parked

"How the board came to be" moved to [`testing/UI_fixes_archive.md`](UI_fixes_archive.md#how-the-board-came-to-be).

## Where we stopped

The cutoff. It is updated at the end of every working session, so the next
session starts here rather than reconstructing state.

LAST UPDATED 2026-12-15, AT THE CHECKPOINT AFTER TWO MERGES OUTSIDE THE BOARD. THE ONE THING TO KNOW:

- Nothing a person using the product sees changed on 2026-12-15: #323 moved cross-spawn to 7.1.2 in the frontend lockfile so gate 7 passes again, and #322 renamed the `/ship` skill to `/ship-gated`
- Nine pull requests merged into develop on the night of 2026-10-29 to 30, each behind green CI, a fresh verifier and, for answer or behaviour changes, a judge and an adversary: cards 121 (#310), 123 (#311), 136 part 3 (#313), 135 part 1 (#314), 135 parts 2 and 3 (#317), 119 (#312), 136 part 1 (#316), 142 (#315) and 149 (#320). Each is a row in `testing/Retest_product_owner.md`, checked on deployed develop
- Parked as open drafts with the findings written on them: card 146 (#318) and card 152 (#319); card 139's note 3 (#301) stays a draft
- Diagnosed and held for your call: cards 147, 122, 124, 136 part 2; card 84's log reading recommends not building step 3b
- Filed that night from the reviews: cards 149 to 156; 149 is built
- Still true: no production release since v0.3.2; develop has no tracing; git history is not rewritten

`HANDOFF.md` says what to do next.

What is live on develop:

- Every card in `testing/Retest_product_owner.md`, newest first. Each is one row in "Done features at a glance", with its query number.
- Card 98 (an empty guard reply asks the person to try again) is live with no query to type.
- Develop's API carries `CLASSIFIER_PROVIDER=jev`, `SYSTEM_DAILY_CAP_USD=25`, `PER_QUERY_COST_CAP_USD=0.25` (set 2026-10-09 with the owner's yes) and its own `SYNTH_MODEL`, so a code default does not change develop's writer.
- What each numbered phase delivered and what stays open: its ledger, `tracker/phase_N.M.md`; phase 8.7's is `tracker/phase_8.7.md`.
- Production runs release v0.3.2's code, which was develop's on 2026-10-18, with develop's settings; its crowd limits stay at 1000 guest runs and $25 a day (`DECISIONS.md`, 2026-10-18). The release job tags `production` and never pushes to it, and only the owner changes `develop` and `production`.

What awaits the product owner is under "What is waiting on the product owner" below.

This section is also the shared plan.

- What we agreed, what is done and what is next all live here rather than in a session that disappears, so the product owner and whoever picks this up read the same record.
- Since the 2026-09-24 split, what is done lives in `testing/UI_fixes_done.md`.

"The result that should shape what happens next" moved to [`testing/UI_fixes_archive.md`](UI_fixes_archive.md#the-result-that-should-shape-what-happens-next).

### What is parked, and why

- Open drafts: card 139's note 3 (#301), and from the overnight run of 2026-10-29 to 30 cards 146 (#318) and 152 (#319). The five others below were closed on GitHub after your calls of 2026-10-25, each card staying on the board:

| Card | Pull request | Where it went |
|---|---|---|
| 145 | #293 closed | Folded into card 56's redesign: the second reading is built there with the "does this question name its own subject?" check |
| 129 | #295 closed | Folded into card 56's redesign: card 56's call 1 is the binding rule it needs; the "both" count is designed there |
| 130 | #294 closed | Root fix closed: revisit only with a new design; cards 128 and 131 carry the no-summary lists meanwhile |
| 131 | #296 closed | Part 2 closed: the count line stays. A sentence of record codes opening the answer waits for card 110 |
| 142 | #298 closed | Stays in To do with its redesign: the stop line at once, the stop confirmed in the background under a short bound, a second Ctrl-C as the hard exit |
| 139 | #301 open, draft | Note 3 to be reworked: names only what the question named, keeps develop's "ask" when coverage is weak |
| 146 | #318 open, draft | Parked overnight 2026-10-30: the judge's J-146-01 (the completeness follow-up asks for the retracted abstract) and two calls for you, the "Retracted: " text prefix against rule 5 and whether code stops a sentence stating a retracted finding; options on the pull request |
| 152 | #319 open, draft | Parked overnight 2026-10-30: a space join fixed cystic fibrosis but let PubMed read word pairs as authors ("brown rice", "CAR T"), worse than develop; needs a search design |

- Not parked on a branch but unfinished, in the board's To do: card 128 (an answer where some sentences were stripped shows no summary and no reason), card 137 part 2 (by your call of 2026-10-25 the whole sentence is dropped when its uncited ending is stripped; diagnosis in `testing/Developer/reports/2026-10-22_card133_137/diagnosis.md`) and card 133 (query 116's "Found 40" over 41 gene rows, a separate cause in the opening line).
- Before the night of 2026-10-22, nothing was parked on a branch or a tag since the overnight of 2026-10-15 to 16, your rule that parked work is worked on, not stored. Every parked branch and tag of that time was finished through the review loop: merged (card 24, from `parked/phase-8.4-2026-09-25`) or closed with its reviews and final diff kept on develop (cards 15, 20, 29, 101 and 110). Each closed card's reasons are in its board row and its `DECISIONS.md` row dated 2026-10-15 or 16.
- Cards 84 and 72, step 3b, the server-pause fix: designed on 2026-10-15 (`testing/Developer/reports/2026-10-15_card84_72/design.md`) and not built, because the design lets a question after a long pause through where develop refuses it; that rule is yours to decide.
- Phase 8.7 merged on 2026-10-09, so cards 18, 30 and 38 were built from their diagnoses in `testing/Developer/reports/2026-10-08_overnight/`: card 38 is live in two slices, card 30 in step 1, and card 18 was closed on 2026-10-16 (see its board row).
- THE ARCHITECTURE WORK IS NOT PARKED.
  - The product owner will build it, so its six cards, 8 to 13 in the board's To do, wait on nobody.
  - Corrected 2026-09-24 on their instruction: the board had marked three of those items Parked and moved every word of their detail into this file.
  - That detail, with their direction on the model architecture, now sits under the board's To do.
- THE OMIM DISPATCH IS NO LONGER PARKED.
  - It was enabled and reverted on 2026-09-21 because `breadth_plan.filter_omim_titles` existed and nothing called it.
  - On 2026-09-22 the filter was wired into the act result path and the dispatch went live.
  - What stays true, and is why the line is kept rather than deleted: the dispatch and the filter ship together, and re-enabling one without the other cites a different gene than the question asked about.
- THE EXPLANATION HALF OF 11.31, in [`testing/UI_fixes_archive.md`](UI_fixes_archive.md).

### What is waiting on the product owner

- `testing/Retest_product_owner.md`, newest first; each names its queries in `testing/Test_queries_and_workflows.md`, and the lead's browser verdict on every row is in `testing/Developer/reports/2026-10-18_browser_retest/report.md`.
- Overnight 2026-10-29 to 30, each a question for you with the lead's recommendation in its report:
  - Card 147, summaries that open mid-thought: the cause is clear, the recommended fix is a classifier veto of about 100 lines that needs paid live runs (`testing/Developer/reports/2026-10-29_card147/diagnosis.md`)
  - Card 84, step 3b: the week's longest lag was 0.40 s against the 2.6 s the fix needs; recommendation, do not build it (`testing/Developer/reports/2026-10-29_card84/log_reading.md`)
  - Card 122, namesake papers on a gene question: which papers a gene answer lists, recommended only the papers NCBI's gene record cites (`testing/Developer/reports/2026-10-29_card122/diagnosis.md`)
  - Card 124, the GeneReviews chapter under a window: keep and label it, leave chapters out of a window, or close the card (`testing/Developer/reports/2026-10-29_card119_124/diagnosis.md`)
  - Card 136 part 2, guest searches after sign-in: recommended, save the answers the server still holds at sign-in (`testing/Developer/reports/2026-10-29_card135_136/diagnosis.md`)
  - Card 146 (#318): the text prefix and code enforcement, options on the pull request
  - Card 152 (#319): the search design trade-off, on the pull request
- The order of cards 129 to 145 after the poster event stands, with the parked ones above.
- Card 72 evidence: two of slice B's product check runs stopped at the safety check; develop's log shows the guard model's classify call timing out twice each, provider "unknown". Card 84's lag lines are read by the lead, per your call of 2026-10-25.
- Designs with you: card 56's next slice (its design and the first slice's reviews are in `testing/Developer/reports/2026-10-17_card56/`), card 126 (how records count as the same fact), and cards 18 and 37 slice A2.
- The redesigns of the closed cards 56, 126, 48, 116, 110, 29, 94's lookup, 101, 20, 15, 18, 37 slice A2 and 30 step 2b, each named in its board row.
- The product checks' "needs your eye" findings: the reports under `testing/Developer/reports/2026-10-16_product_check*/` and `2026-10-17_product_check*/`, `testing/Developer/reports/2026-10-16_product_check/report.md` (PR-1016-01 to 05) and `testing/Developer/reports/2026-10-15_product_check/product_review.md`.
- The guardrail's step 2 waits for a week of logs.
- Whether develop's writer becomes Opus 5.5 (card 5). Since card 114, Opus is charged its real price against the 25-cent cap, where before it counted as free.
- Card 40: 27 itemized hook and rule changes, each a yes or no, `testing/Developer/reports/2026-10-08_card40/itemized_list.md`; nothing in the security layer changed.
- Design or decision questions still open from the diagnoses of 2026-10-08: cards 29, 33 (D19), and the `.claude/` and A07 parts of 51 and 85.
- The product check's "needs your eye" findings, PR-1015-01 and PR-1015-04 to 10, in `testing/Developer/reports/2026-10-15_product_check/product_review.md`.
- Decisions D5 to D21 in `testing/Board_plan.md`: each carries the lead's recommended default, taken unless the owner objects.
- The privacy pre-commit hooks on the second laptop, and `railway link` there so deploys can be confirmed.

Carried from 2026-09-29 and not re-checked today:

- Four checks of under a minute each, the only rows still not approved:
  - Copy an answer and paste it somewhere (11.14)
  - Open the answer-modes info button (11.36)
  - Change the mode while a search is running (9.12)
  - Open the app twice to see different scientists with the same answer (8.4)
- Still undecided from the older standing list: the three `theme.ts` logo tokens, the 720px nav, and the four golden test rows.

### Loose ends, named rather than left

- FROM THE NIGHT OF 2026-10-22, found by the reviews and product checks and left open in the card's report folder under `testing/Developer/reports/2026-10-22_*`:
  - Card 133 and 137 part 1: J-133-05 (query 116 "Found 40" over 41 gene rows) and V-133-01 to 04, minor.
  - Card 134: J-134-04, a PubTator3-first paper with no title shows its number though PubMed's title is in the answer, as develop did; A-134-02 is card 146.
  - Card 139: V-139-01, a kind showing none gets no count line, your wording call.
  - Card 128: V-128-06 and V-128-07; one run showed no summary and no note, the stripped-sentence path.
  - Card 131 part 1: V-131-04 (a paper's marker sits after the subject), A-131-01 and A-131-04 (the nouns in the offer, note and heading, card 121), A-131-03 (derived rows).
  - Card 138: F-138-V-02, V-03, V-06 (minor), and the BRCA1 ask-back searches the whole phrase "recent papers on BRCA1", older than the card.
  - Card 141: V-141-01, a vague "that variant" follow-up is refused as no grounded evidence, already so on develop. Card 143: V-143-01 to 03, minor.
  - Summaries that open mid-thought are card 147.
- FROM THE NIGHT OF 2026-10-16 TO 17, found by the product checks and not fixed in the same pull request:
  - Card 8's info card ("Trust signals") overflows a phone by up to about 100 px; judged true before card 8 from the popover's code, not measured on develop before card 8 (card 123).
  - Card 105: one 1993 enrichment-layer paper is still listed from outside a picked window (card 124).
  - Card 38 slice B: two product check runs stopped at card 72's guard timeout, not at the change.
  - Card 8's two wording checks, V-8-04 and V-8-06, are with you (see "What is waiting on the product owner").
- FROM THE NIGHT OF 2026-10-07 TO 08, found by the reviews and product checks and not filed as cards (each report under `testing/Developer/reports/2026-10-08_*`):
  - Card 54: an answer saved before 2026-10-08 still reopens with at most 50 sources and no word that some are missing; the warning line was reverted because it fired on bracketed numbers in record data such as "CAG[40]" (VF-54-01). The locked technical specification still says 50 in Section 13.2.
  - Cards 103 and 104: a merged BRCA1 row's text reads "BRCA1, identified by the gene symbol BRCA1 and gene name BRCA1." (product check PR-01); the Notes line counts 39 placeholder links against 33 cells and says "listed below" for records above; three edge cases on hand-built inputs (VF-103-01 to 03); a gene listed under two different names stays as two rows.
  - Card 67: no live check is possible without an NCBI outage; two test gaps (VF-67-01, 02).
  - Card 59: the user database sets no statement or connect timeout and its writes run on the event loop, so a hung write freezes a worker, as on develop (VF-59-01); three comments, one in `frontend/src/lib/api.ts`, still describe the old stop contract.
  - Answers: Plain language GERD and bronchiolitis answers often name no symptom, cause or risk factor; on a phone the searches panel stays open over a reopened answer; click to answer has a median of 23 seconds (`2026-10-08_product_check/product_review.md`).
  - Process: `/ship` Step 3 still says `-D` and `--force` where the git-workflow rule says `-d`, and `bossman-mode` still calls the golden run blocking; both are under `.claude/`, for the owner.
  - Nine old local worktrees on merged branches could not be checked for untracked work: iCloud evicted their files (`LEARNINGS.md`, 2026-10-08), and the permission layer refused comparing card 22's untracked reports with develop.
- FROM THE NIGHT OF 2026-10-06 TO 07, found by the product checks and fresh verifiers on develop, none filed as a card yet (`testing/Developer/reports/2026-10-06_card22/product_review.md`, `testing/Developer/reports/2026-10-07_card102/product_review.md`):
  - Card 23's line sits above five rows with an empty disease cell on HNF1A's first page. Closed 2026-10-08 by card 103 (#205): every cell now says why it is empty.
  - A reopened answer's tables run past a phone's screen edge. Closed 2026-10-08 by card 71 (#203): reopened tables stack on a phone.
  - The Sources group badges can add to one more than the Sources heading in the two-layer case; the group's line explains it.
  - A gene page can appear twice in the gene record tables while Sources lists it once. Closed 2026-10-08 by card 104 (#205), for rows that match in every cell.
  - Answers take 31 to 36 seconds on screen from click to trust line, against 15 to 25 on the app's own timer.
  - The golden run owed for cards 22 and 23 was not run: on 2026-10-08 the owner chose the test queries as the only check (DECISIONS.md).
  - Card 22's per-claim check still compares tools, not databases, and agreement does not check that two records are about the same variant; both are candidates for a card.
- L-01 is MEASURED, its two causes are READ, and the reader is now TOLD: a lost search is disclosed under the answer and a question the product could not read is answered with a request for a name (`10f6a46`).
  - What is NOT fixed is the cause itself: the deterministic half is a Think gap and the variance half is the act budget, both below.
- THE DETERMINISTIC HALF OF L-01 was a Think gap. For these questions Think
  resolved no entity and the plan still dispatched `cypher_query`, which
  refuses to run with nothing to bind:
  - a GRCh38 coordinate range (G-001)
  - a Pathogen Detection isolate (G-035)
  - a BioProject accession (G-007)
  - and on some passes Lynch syndrome (G-003)

  THE COORDINATE RANGE IS FIXED (`66b3811`, the same night); the isolate and the accession are card 94 and the accession answers in To do.

  G-005 and G-022 resolve an entity and find nothing; G-036 never calls Layer 1.
- THE VARIANCE HALF OF L-01 was NOT the act budget and NOT a follow-up: the graph server's own log shows the question's OWN search, taking the model path on an exploratory no-shape question, killed by the graph's 30-second statement timeout after 85 seconds because the planner mis-estimates an id match by four orders of magnitude.
  - Fixed for the exploratory class (`2bc8ec0`).
  - G-037 and G-033 were a different fault: generation or validation failing before the transport ("Generated Cypher references vertex label", "appears to bind a literal value"). FIXED the same evening as fix-plan item 1:
    - No template matched, so both took the model path
    - Both take a template now (`27d68ae`)
    - And G-037 also searches GEO (`b6cd025`)
    - See the 2026-09-22 session table in [`testing/UI_fixes_archive.md`](UI_fixes_archive.md#session-history-2026-09-21-to-2026-09-27)
- THE TRUST TIER `ask` AND THE PARKED GRADER'S `ask` ARE TWO MEANINGS OF ONE WORD.
  - Widening the golden rows to accept the trust tiers was built, found to erase the parked grader's answer-versus-clarification distinction (two of its tests go red for a real reason), and discarded.
  - The 77 percent answer-or-refuse figure is the one to read; the 14 percent is vocabulary.
  - Recorded in `DECISIONS.md` for whoever un-parks the grader.
- DEVELOP TRACES NOTHING TO LANGSMITH, BY DESIGN: tracing runs on production only, product-owner confirmation of 2026-09-22.
  - So a cause behind a develop measurement is read by local reproduction, as L-01's was, never from a trace.
  - Any future "read the trace" step written against develop is wrong on its face.
- `testing/Shipped_2026-09-20.md` was found deleted from the working tree
  mid-session by something outside this session's tool calls, and restored
  from HEAD unchanged. Cause unknown.
- The 2026-09-20 L-01 instrument filtered on `layer_1` while the API emits
  `layer_1_graph`, so its own anomaly field read zero on every run. Any
  instrument that reports "no anomalies" deserves a populate-check.
- A multi-sentence record can now render as several list rows under one record
  heading, a consequence of 11.34's fix. Not a grounding or citation defect,
  and no test covers it.

- ADDED 2026-09-24, from the session's live runs:
  - The rule for a reworded sentence that switches papers is satisfied by any
    shared title word, and a generic one ("patients") is a weak anchor.
    Recorded in 12.16's row; not fixed.
  - The ask-back classifier is a judgement: `MeSH` was asked back 2 times in 3
    after tuning.
  - Some dense paragraphs in older sections, carried over by the plan's split,
    were left as written: cosmetic, and three cannot pass the no-loss check.
  - The leftover agent worktree was removed at the evening close, its branch
    already merged into develop.
- ADDED 2026-09-24 evening, from the harness session:
  - Seven test files the deletion inventory set aside await the product
    owner's ruling: `docs/build/Bossman_redesign_deletion_inventory.md`.
  - A test inside the unit gate makes a live NCBI call, so an NCBI outage can turn CI red with nothing wrong in the code.
    - It belongs behind the integration marker.
    - Not started.
  - `/phase-checkpoint` still says the tracked counts sit on CLAUDE.md line
    32; since the trim they sit on line 31. The drift check finds them by
    content, so nothing fails, but the sentence is stale and changing it
    needs a pull request, since it is under `.claude/`.
- A lock file for the Python build.
  - `requirements.txt` gives ranges rather than versions, so every Railway build resolves afresh
  - D5 showed a release can reach develop thirteen minutes after it is published.
  - Not started, and it is the product owner's call.

- ADDED 2026-10-05:
  - Card 57 shows "Building, wave 0" on the board while the day's facts record #161 as touching it; the board's word stands until the owner retests it.
  - The untracked board-plan report folder holds copies whose names end in " 2" (`brief 2.md` and the like), the same copying seen on 2026-09-25. They are not committed.
  - Factory, a second development agent, was given the screen and wording lane (cards 43, 44, 18, 23, 24, 25, 47 and the rest of 61) and paused the same night after a trial.
    - The split is provisional and those cards are pending until the owner's renewed instructions.
    - The lead keeps the answer path, the board, the plan and the one merge queue.

### Notes carried over from the old tracker

Carried over from the plan's own "Additional notes" when it became a
board on 2026-09-24.

- THE GRAPH HOLDS NO DISEASE NAMES AND NO MESH TERMS, measured graph-wide on 2026-09-23.
  - Every `Disease` vertex carries its source vocabulary in `name` and zero contain the word "syndrome".
  - Known since build phase 2.1 as F-2.1-B07.
  - Writing the graph is Systems 1 and 2 work in the other repository, so this is a hand-over rather than a task, and it BOUNDS what any answer-path work here can achieve.
- ITEM 11.21's PROMISE IS NOT BEING KEPT, measured for the first time on 2026-09-23 and on wiring nobody changed.
  - Six identical PubMed searches returned two distinct result sets, and the GERD questions moved 20 citations to 19 with one paper swapped.
  - Separately, which path a question takes is a model call, so it is a sample: `reflux disease` resolved nothing on one run in six.
  - Nobody had looked.
  - Not yet its own item. Since the audit of 2026-09-24 it is card 19 on the board.
- OMIM is live WITH `filter_omim_titles`; the two ship together and neither is
  enabled or removed without the other
- The cutoff and the ordered next actions are in "Where we stopped"

### Next, in order

- Rewritten 2026-10-30, at the checkpoint of the overnight run, in the order of the board's To do column, top to bottom, one line per card: its Next move, then its status cell.
- The board is the order; this list gives each card's state or a pointer to its detail.
- `testing/Board_plan.md` holds the dependencies and the waves, and the order work is built in.

1. Card 56 (Design with you first): Part live once merged (#186 or the next number): the plain SARS-CoV-2 question no longer binds the SARS disease (0 of 20 live runs, 5 of 26 before). Still open, for a design with you first: "SARS CoV-2" typed with a space still binds SARS; after a gene in the same conversation a missed SARS-CoV-2 question uses the remembered gene; "SRA runs from AML-derived cell lines" can lose its leukaemia match; the "Illumina" refusal (7 of 20 runs). Evidence: `testing/Developer/reports/2026-10-06_card56/`; card 16 folded in on 2026-10-09: golden question G-005 fails on this card's "Illumina" refusal. Designed with you on 2026-10-17 (`testing/Developer/reports/2026-10-17_card56/design.md`, seven calls in `DECISIONS.md`): built in three slices, each merged before the next: (1) a phrase that does not confirm is looked up whole in NCBI and used when exactly one record fits, otherwise asked, with a whole-word fallback when the model names nothing; (2) conditions such as Illumina are applied or said not applied, never read as genes; (3) a remembered subject fills in only when the question names none. Slice 1 built and closed on 2026-10-17 under your rule, never pushed: its judge and adversary found it worse than develop in ways one fix round could not close: a single NCBI fit is not proof for an acronym ("HEV" read as a pig virus, Taxonomy 42005; "CMV" as cucumber mosaic virus), "COVID-19 patients" on a sequencing question became the virus, "HIV-1" bound HIV disease records, an ask said "could not find CML" falsely, and the extra model call fired on ordinary questions (one topic question took 46 s). What held: no word was cut, and "SARS CoV-2", "SARS COV2" and "SARS CoV-2 variants" read as the virus. The next design decides when a single fit can be trusted, narrows the retry to the replies that contradict themselves, and puts the lookup before the disease fallback on sequencing questions. Reports and the closed diff: `testing/Developer/reports/2026-10-17_card56/`
2. Card 101 (Design with you first): Part live (#193, #204, in Retest). Its last slices were rebuilt overnight on 2026-10-15 from a design for where a record sentence ends (#248), and closed under the owner's rule when the judge and the adversary both found sentences develop shows that the branch drops: a curly apostrophe or a later closing mark pairs with a stray opening quote and marks the rest of an abstract as quoted, and a negation one sentence further back is lost. The next attempt reads quote marks by their pairing in the record, not by their shape. Evidence: `testing/Developer/reports/2026-10-15_card101/` (design, build, both reviews, final diff) and `testing/Developer/reports/2026-10-08_card101/`
3. Card 94 (Design with you first): Part live (#158, #165, #169, #174, and the place in the "Collected" cell, #226, in Retest). Still open: a single-isolate lookup, built overnight 2026-10-15 to your calls and closed by your rule (#244): Pathogen Detection's isolate file is read in submission order, so within an answer's time only the oldest 11 to 18 percent of Salmonella isolates can be reached, and reading the organism by genus sent two species to the wrong data; it needs an index of the files before it returns (`testing/Developer/reports/2026-10-15_card94/`). The timeout-crash fix from that build is re-split onto its own pull request, and a follow-up such as "from 2023" (card 20)
4. Card 147 (Yours: a decision): Diagnosed overnight 2026-10-29 (`testing/Developer/reports/2026-10-29_card147/diagnosis.md`): a sentence removed after writing leaves the next one pointing back at it. Not built: the fix that keeps your rules is a classifier veto of about 100 lines that needs paid live runs. Your call: build the veto, or one of the two cheaper options the diagnosis names
5. Card 84 (Yours: a decision): Safe part live (#227, in Retest). Step 3b: the lead read a week of lag lines on 2026-10-29 (`testing/Developer/reports/2026-10-29_card84/log_reading.md`): the longest was 0.40 s on develop against the 2.6 s the fix needs, and production's logs hold no question. Recommendation: do not build step 3b, keep the watcher on. Your call
6. Card 72 (Team: buildable now): Part live (#159, #227, in Retest). Read with card 84's on 2026-10-29: 38 guard calls in the week, none timed out, slowest 6.77 s, too few per host to rank hosts for step 2 (`testing/Developer/reports/2026-10-29_card84/log_reading.md`). Step 2 keeps waiting for more calls
7. Card 85 (Yours: a decision): Part live (#167, #220, in Retest): the page sentences and the logging slice. Still open, each yours: the facts checker's gaps, under `.claude/`, and the five `exc_info` warnings (A07)
8. Card 4 (Yours: your architecture work): Nobody on it
9. Card 6 (Yours: your architecture work): Nobody on it
10. Card 7 (Yours: your architecture work): Nobody on it
11. Card 9 (Yours: your architecture work): Nobody on it
12. Card 15 (Design with you first): Step 1 live (#171). The next step was built on 2026-10-08 overnight and parked (pull request #216 closed): one record for every non-count question gave wrong or thinner answers. One checked template per question shape was designed and built overnight on 2026-10-16 (#249), four shapes, and closed under your rule: after a session's last subject was a condition, a new question whose own condition does not resolve could get up to 100 cited variants of the remembered condition, and a "which has more" question got two lists marked complete. The next build skips the shape decision when the subject comes from memory and keeps count and comparison questions off the list shapes. Evidence: `testing/Developer/reports/2026-10-15_card15/` (design, build, both reviews, final diff) and `testing/Developer/reports/2026-10-08_card15/`
13. Card 18 (Design with you first): Built overnight on 2026-10-16 to your call (#258, one row, the later sentence dropped from the command line) and closed under your rule: the judge found that MCP and GraphQL also build the answer from row text, so an agent calling the product lost about half of a long abstract's sentences (16 of 32 in its probe, against 32 of 32 on develop), a cost you were not asked about. The next build needs a design with you that keeps every sentence for the text-only surfaces, such as a continuation event (an event-schema change). Evidence: `testing/Developer/reports/2026-10-16_card18/` (diagnosis, build, judge, adversary, final diff)
14. Card 20 (Design with you first): Your call 2026-10-15: a small extraction call that runs only on isolate questions, so Think and every other question stay as on develop. Built overnight on 2026-10-16 (#247) and closed under your rule: a "Georgia" question counted every USA isolate, a state written as a postal code (USA:GA) never matched while the count read as exact, two countries read as one place, and a paper's year became the collection year. The next build needs a design for how a place in the question is matched to how Pathogen Detection writes it. Evidence: `testing/Developer/reports/2026-10-16_card20/` (build, both reviews, final diff) and `testing/Developer/reports/2026-10-09_card20/`
15. Card 25 (Yours: a decision): Out of Factory's lane on 2026-10-06: a new package needs your approval and a supply-chain review first. Before: Nobody on it
16. Card 29 (Design with you first): Built and reviewed overnight 2026-10-15, pull request #243 closed by your rule: retracted papers and cut sentences are fixed, but 3 of 24 distinct sentences shown would mislead (a pronoun pointing elsewhere, a weak claim picked at low confidence, background citing a retracted paper), worse than develop's title-only cards. Needs a stricter pick (a confidence floor or a second check) before it returns. Reports and the final diff: `testing/Developer/reports/2026-10-15_card29/`
17. Card 30 (Team: buildable now): Part live (#261, in Retest, overnight 2026-10-16): the plain line under a graph variant list and the "ask" verdict on a classification question. Still open: step 2b, each listed variant shows its ClinVar classification, built overnight (#269) and closed under your rule: every classification shown was right (134 of 134), but the classification text added to each row pushed long variant answers past the 8000-character cut of MCP and GraphQL, so an agent asking query 22 lost five trial records and step 1's line. The next attempt keeps the text-only answer inside that cut. Evidence: `testing/Developer/reports/2026-10-16_card30/`
18. Card 33 (Yours: a decision): Diagnosed 2026-10-08: G-006 fixed (#172); G-004 waits on your decision D19
19. Card 36 (Design with you first): Live (#215, in Retest): the plan line says when a picked or typed date range could not be applied. Still open, your design choice: making a picked window survive a restart
20. Card 37 (Design with you first): Part live (#213, and #262 overnight 2026-10-16, both in Retest): rs334 lists only rs334, and its record is named rs334 with its gene and its significance in their own columns. Still open: the condition, now card 120. The writer given the gene (slice A2, #264) was built and closed under your rule: on a two-variant question the gene could attach to the wrong rs id and still pass the citation check; it needs a design that carries the variant into the check. Evidence: `testing/Developer/reports/2026-10-16_card37_38/`
21. Card 40 (Yours: a decision): The itemized list is written: 27 items, each your yes or no (`testing/Developer/reports/2026-10-08_card40/itemized_list.md`); nothing in the security layer changes before you answer
22. Card 42 (Yours: a decision): Queued by the owner behind the running work: phase 8.6's golden run, the build-harness and hook-gap pull requests, card 39 and phase 8.9's opening. Proposal: `docs/build/Verify_loop_proposal.md`, waiting for the owner's yes before anything is built
23. Card 48 (Design with you first): Taken back 2026-10-15 by your call, pull request #230 closed: the redesign searched every message naming a record, but the card's rewrite of the ask-back decision asked back real questions develop searches, such as "ESBL E. coli isolates?" and "recent-onset diabetes treatment" (queries 44 and 84). Needs a new design that never asks a real question; reviews in `testing/Developer/reports/2026-10-09_card48/` and `2026-10-15_card48/`
24. Card 51 (Yours: a decision): Part live (#156, #219, in Retest): the About page no longer describes the retired track. Still open, yours: a registry of every page claim
25. Card 52 (Team: buildable now): Designed, 2026-09-26: `testing/Developer/reports/2026-09-26_conversation_next_steps/design.md`. The writing model proposes at most three follow-up questions from the answer's own findings, code checks each is answerable and names a record the answer found, and Jev decides it asks what records hold, not advice. No fixed menu. A numbered phase after 8.6's follow-up, 8.7 and 8.9, at dial position 3 (event schema). Five decisions for you when it opens, the lead recommending yes to each
26. Card 55 (Design with you first): Being designed, 2026-09-26: how each entry becomes checks, the runner, the cost and the first baseline run. Then built on a branch, since it changes `.claude/`. The golden run stays the blocking gate until this one has run once. The expert review is the owner's to arrange; the lead prepares the answers to check
27. Card 100 (Factory: buildable now): Factory's card (`docs/build/Factory_onboarding.md`, card 100), your decision of 2026-10-06: low priority, a Factory screen card
28. Card 106 (Factory: buildable now): Factory's card from 2026-10-16 (`docs/build/Factory_onboarding.md`, card 106). Before: Nobody on it; found 2026-10-08 overnight
29. Card 107 (Design with you first): Nobody on it; card 101's territory, found 2026-10-08 overnight
30. Card 108 (Team: buildable now): Nobody on it; true on develop before card 19; needs a new progress event, so it is an event-schema change at dial position 3
31. Card 110 (Design with you first): Redesigned and built overnight 2026-10-15, pull request #242 closed by your rule: develop's own pick never lost an opening and later answering sentences now opened (25 in replay), but two titles or features joined by "as well as", "&" or "plus" still opened the answer (38 of 40 replays). The next attempt needs a label filter that reads any joining words, not a list of them. Reports and the final diff: `testing/Developer/reports/2026-10-15_card110/`
32. Card 113 (Factory: buildable now): Factory's card from 2026-10-16 (`docs/build/Factory_onboarding.md`, card 113). Before: Nobody on it; needs one look by hand after a Stop
33. Card 116 (Design with you first): Nobody on it yet
34. Card 117 (Factory: buildable now): Factory's card from 2026-10-16 (`docs/build/Factory_onboarding.md`, card 117). Before: Not started; card 24 merged with both named open under your overnight rule
35. Card 120 (Team: buildable now): Nobody on it; filed 2026-10-16 overnight
36. Card 122 (Yours: a decision): Diagnosed overnight 2026-10-29 (`testing/Developer/reports/2026-10-29_card122/diagnosis.md`): the gene question's PubMed search matches the symbol as free text. Your call first, it changes every gene answer's papers: recommended, only the papers NCBI's gene record cites (GeneRIF), newest first
37. Card 124 (Yours: a decision): Diagnosed overnight 2026-10-29 (`testing/Developer/reports/2026-10-29_card119_124/diagnosis.md`): PubMed 20301425 is the GeneReviews chapter, a living review PubMed dates 2026, not a 1993 paper. Your call: keep and label it (recommended), leave book chapters out of a window, or close the card
38. Card 126 (Design with you first): Built 2026-10-17 and closed by your call the same day, never pushed: the line fired on answers where nothing disagrees, because the check that compares records matches any record with the same field, not the same variant and not only cited records (A-126-01, A-126-02, J-126-02). The next build fixes that comparison first (same variant, cited records only; A-126-03, 04, 14), then the line (A-126-06, 07, 12, J-126-01). Diff kept: `closed_branch.patch`
39. Card 127 (Team: buildable now): Nobody on it; filed 2026-10-17, built after card 56 merges
40. Card 128 (Team: buildable now): Part live (#291). Still open: an answer where some sentences were stripped shows no summary and no reason. Your call of 2026-10-25: its note stays beside the failed-search note and cards 74 and 77's notes
41. Card 129 (Design with you first): Folded into card 56's redesign by your call of 2026-10-25 (#295 closed): card 56's call 1 is the binding rule it needs; the "both" count is designed there
42. Card 130 (Design with you first): Root fix closed by your call of 2026-10-25 (#294): revisit only with a new design; cards 128 and 131 carry the no-summary lists meanwhile
43. Card 131 (Team: buildable now): Part 1 live (#292, in Retest). Part 2 closed by your call of 2026-10-25 (#296): the count line stays. A sentence of record codes opening the answer waits for card 110
44. Card 132 (Team: buildable now): Nobody on it; filed 2026-10-18 from the browser retest, after the poster
45. Card 133 (Team: buildable now): Live (#300) except query 116's "Found 40" over 41 gene rows, a separate cause in the opening line
46. Card 136 (Team: buildable now): Nobody on it; filed 2026-10-18 from the browser retest, after the poster. Part 3 live 2026-10-29 (#313, in Retest): the phone drawer closes after a pick. Part 1, older searches, live 2026-10-30 (#316, in Retest). Part 2, guest searches, waits for your call (`testing/Developer/reports/2026-10-29_card135_136/diagnosis.md`, 136.2)
47. Card 137 (Team: buildable now): Part 1 live (#300, in Retest). Part 2 by your call of 2026-10-25: when a sentence's uncited ending is stripped, the whole sentence is dropped, not kept as a fragment
48. Card 139 (Team: buildable now): Notes 1 and 2 live (#297, in Retest). Note 3 (#301, draft) to be reworked by your call of 2026-10-25: names only what the question named, keeps develop's "ask" when coverage is weak. Also by your call: a kind showing none gets one true line ("NCBI lists N ... linked to this paper; none are shown in this answer")
49. Card 140 (Design with you first): Nobody on it; filed 2026-10-18 from the browser retest, after the poster
50. Card 144 (Team: buildable now): Nobody on it; filed 2026-10-18 from the browser retest, after the poster
51. Card 145 (Design with you first): Folded into card 56's redesign by your call of 2026-10-25 (#293 closed): the second reading is built there with the "does this question name its own subject?" check
52. Card 146 (Yours: a decision): Built overnight 2026-10-30 and parked (#318, draft): the tag works on every paper path, but the judge found the completeness follow-up asks for the retracted abstract (J-146-01), and two calls are yours: the plain-text "Retracted: " prefix against rule 5, and whether code stops a sentence stating a retracted finding. Options on #318
53. Card 150 (Team: buildable now): Nobody on it; filed 2026-10-30 overnight, cause not diagnosed
54. Card 151 (Team: buildable now): Nobody on it; filed 2026-10-30 overnight
55. Card 152 (Team: buildable now): Built overnight 2026-10-30 and parked (#319, draft): a space join fixed this example but let PubMed read word pairs as author names ("brown rice", "CAR T"), worse than develop; needs a design that keeps subject mapping and rules out author and journal mapping, with your view on the trade-off
56. Card 153 (Team: buildable now): Nobody on it; filed 2026-10-30 overnight
57. Card 154 (Team: buildable now): Nobody on it; filed 2026-10-30 overnight
58. Card 155 (Team: buildable now): Nobody on it; filed 2026-10-30 overnight
59. Card 156 (Team: buildable now): Nobody on it; filed 2026-10-30 overnight
60. Card 11.11 (Yours: your architecture work): Tenth in "Next, in order". It was listed as in progress until 2026-09-24 with nobody on it, so it moved out of section 1. 12.9 and 12.10 answered part of its ask. The answer-writing model is unchanged: switching models is a separate decision
61. Card 11.29 (Yours: your architecture work): Reclassified 2026-09-22 by the product owner: a discussion that precedes a build under `/bossman-mode`, not a question waiting on them. Raised 2026-09-20. Full detail: [11.29](#detail-1129)
62. Card 11.32 (Yours: your architecture work): Reclassified 2026-09-22 by the product owner: scoped in a discussion first, then built under `/bossman-mode`, still against the locked Section 6 tool list. Raised 2026-09-20. BACKLOG ONLY, nothing designed and nothing promised. Full detail: [11.32](#detail-1132)
63. Card 11.38 (Yours: your architecture work): Raised 2026-09-22 by the product owner, who named the guardrail and the resource choice. BACKLOG ONLY, nothing designed and nothing promised. IDENTIFIED 2026-09-23 from the two links the product owner gave: it is `typesafe/jev-1.13` from TypeSafe, and it fits two of the three places they named and not the third. CORRECTION, because the assistant said the opposite hours earlier: it is NOT a harness config change, because it answers on its own `POST /api/alpha/decisions` endpoint rather than chat completions, so a trial needs a new client path. Full detail: [11.38](#detail-1138)

### How to start the next session

1. Read `HANDOFF.md`, "The one next action" (the lead rewrites it at each checkpoint, so read the current one), then "Where we stopped" above, then the session tables under "Session history" below, newest first.
2. Run `git status` and `git worktree list`. Local carries `develop` and the branches of the three open drafts, #301 (card 139), #318 (card 146) and #319 (card 152); GitHub carries `develop`, `production` and those three branches (`git ls-remote --heads origin`). Card 139's worktree folder is gone, so `git worktree list` shows it as prunable. Anything else is new since 2026-12-15 and `HANDOFF.md` names it.
3. Read "What is parked, and why" before picking anything up. OMIM is live WITH its title filter; the two ship together and neither is re-enabled or removed without the other.
4. Retests: `testing/Retest_product_owner.md`.
   - Rows 1 to 9 are the cards merged overnight on 2026-10-29 to 30, newest first: 149, 142, 136 part 1, 119, 135 parts 2 and 3, 135 part 1, 136 part 3, 123 and 121. The team checked each on deployed develop at 1280 and 390 (card 142 in a terminal), in the reports each row names. Rows 10 to 17 are the cards merged overnight on 2026-10-22, checked the same way.
   - Below them, every older row was driven by hand in a browser on 2026-10-18, verdicts in `testing/Developer/reports/2026-10-18_browser_retest/report.md`: the disclaimer (#282) first, then card 125 and the overnight of 2026-10-16 to 17, and the older rows below.
   - Each names its queries in `testing/Test_queries_and_workflows.md`.
5. Then take the next card from the board's To do column, as `HANDOFF.md` says.
   - Test queries sign in with throwaway accounts made on develop only with the owner's yes, their details kept in the scratchpad and never committed; the golden run is an alarm, run only when the owner asks (2026-10-08).
   - The call ceiling is measured and stays at twenty.

## Detail for items on the board

Items raised in Sets 10 to 12 that are still open, each a card in the To do column of `testing/UI_fix_plan.md`. The rest of those sets is closed, recorded in the set sections of [`testing/UI_fixes_archive.md`](UI_fixes_archive.md).

### 117 Two small marks on the Plain language and Researcher switch

- Found by card 24's fresh verifier on 2026-10-16 (`testing/Developer/reports/2026-10-16_card24/verifier.md`), and named open when card 24 merged under the owner's overnight rule.
- V-24-02: an account whose last search came through the command line, MCP or GraphQL keeps an older saved mode, so its earlier answer folds under the raw label "clinical_brief" and the switch lights Plain language for it. A search from the web app overwrites the saved mode, so few people reach it.
- V-24-03: with no mode picked, the status strip keeps an empty announcement box, about 19 px of blank space, so the answer starts lower than before card 24 (69.6 px against 50.6 px at 1280 wide).

### 105 A picked date range limits only the live PubMed search

- Found 2026-10-08 overnight by the product check of card 36, PR-36-01, `testing/Developer/reports/2026-10-09_product_check_37_36/product_review.md`.
- Asked "recent papers on BRCA1" and picking "from the last 5 years" at once, the plan line names the window, but the answer's first 41 papers are knowledge graph records with ids from about 1999 and 2000, shown as bare ids; only the four live PubMed papers fall inside the window, and the heading repeats "from the last 5 years".
- True on develop before card 36, which only adds the note when a window could not be applied. Cause not yet diagnosed: the window is passed to the live PubMed search only.
- Went live as #268 on 2026-10-17 (second attempt; #260 closed); it now waits for retest in `testing/Retest_product_owner.md`, query 108. This detail is kept in place because this file keeps no section for the detail of items that went live.

### 106 The High-risk claim tag breaks across two lines on a phone

- Found 2026-10-08 overnight by the product check of card 71, `testing/Developer/reports/2026-10-09_product_check_71/product_review.md`.
- At 390 pixels the tag under a reopened BRCA1 answer reads "High-" on one line and "risk claim" on the next. Overflow stays 0. Whether the live answer's tag wraps the same way was not captured.

### 107 A rejected reworded clause can leave the start of its sentence on screen

- Found 2026-10-08 overnight by card 51's fresh verifier, V-51-01, in its report on card 51's merged branch, `testing/Developer/reports/2026-10-09_card51/verifier.md`.
- A probe showed that when the model check rejects a clause the writer reworded, the beginning of that sentence still shows, so a person reads half a sentence the check did not pass. Card 101's territory.

### 10.4 Judge answer quality once answering is reliable (R39)

Built: · Live: · Approved:

- Feature being tested: answer quality is judged only once the product answers consistently.
- What you noted: "Only once questions answer reliably, judge answer quality: the grader, or a domain expert reading the answers."
- What's expected: a quality pass with the grader or a domain expert, once R38's consistency run shows reliable answering. This is a developer check, not a hand test.

### 99 The sentence check approves rewordings that drop a qualifier

- What a person sees: an answer can show a broader claim than its source. "Young children" is shown as "children", or a dropped "potentially" makes a hedged finding read as certain. Develop has done this since the check began.
- Found by: the card 89 measurement, 2026-10-05, `testing/Developer/reports/2026-10-05_wave3/sentence_check.md`.
- Design: `testing/Developer/reports/2026-10-05_qualifier_check/design.md`.
- Decision, the owner, 2026-10-05: measure the pair check on all 144 faithful rewordings first, then decide whether to ship.
- Where it stands: nobody on it until that measurement runs; the card is second in the board's To do.

### Set 11, still open

Moved word for word to the To do section of `testing/UI_fix_plan.md` on 2026-09-24. That covers Set 11's open rows with the detail behind them, and the product owner's direction on the model architecture of 2026-09-23.

### Set 12, still open

| # | The feedback | Status | Where it stands |
|---|---|---|---|
| 12.14 | `What phenotypic features are associated with Marfan syndrome?` names no phenotypic feature at either depth | RAISED 2026-09-23 in `testing/User-feedback/fix-2/`. NOT STARTED | Plain language answered "Found 1 disease record, 37 sequence variant records and 3 gene records for Marfan syndrome" and researcher "Found 1 disease record for Marfan syndrome: Marfan syndrome." The question asks for features and the answer substitutes an adjacent record type. This is the honest gap the 2026-09-23 shipped list's retest item 5 named, now query 66: removing the dead template stopped a search that could never work, and nothing that CAN answer it runs instead. Evidence: `testing/Developer/reports/2026-09-23_fix2/findings.md` |
| 12.16 | No hardcoded decisions: "Please do not hardcode! Hopefully not that dumb" | RAISED 2026-09-24 by the product owner. Parts 1, 2 and 4 LIVE on develop 2026-09-24; part 3 NOT STARTED | AUDITED THE SAME NIGHT. No product code special-cases a test question by its text: every mention of the feedback questions in `src/` is a comment recording a measurement. WHAT IS HARDCODED, and what happens to each: (1) three model prompts use examples LIFTED FROM THE TEST QUESTIONS, the answer writer's "Caffeine improves endurance performance", the guardrail's "does coffee help exercise performance", and the sentence checker's "kidney" for "renal" and "mouth" for "oral cavity" from the GERD answer; that is teaching to the test, and they are replaced with neutral examples outside the test set, IN PROGRESS; (2) 12.3's clarify-or-proceed decided by word lists, REDESIGNED as a classifier decision, IN PROGRESS; (3) item 12.7's literature-request routing, decided by a word list (paper, publication, article and kin), to become a classifier decision, NOT STARTED; (4) the grounding gate's phrase lists added on 2026-09-23 for broken sentences and references ("however", "Another", "This ...", a "Yes," opener), which sit beside the exact checks the product owner asked to stay deterministic (quote in the record, numbers, negation), DECIDED 2026-09-24 BY THE PRODUCT OWNER: "Structure, not words", chosen over keeping them as exact backstops and over handing them to the model check. THE REPLACEMENTS, IN PROGRESS: a sentence copied from the middle of a record's sentence and starting in lowercase is that sentence's back half and is dropped, decided from where the words sit in the record, not from a list of connectives; any other lowercase start is capitalised; a reworded sentence that switches to a record the sentence before it did not cite must name something from its own record's title, decided from the records' own titles, not from a list of pointing words; the "Another ..." list is removed, since the restatement rule already drops a sentence that only repeats a row the list shows; the "Yes," or "No," opener stays, stated as the one exception because yes and no are the whole class of English answer words rather than a sample of phrasings. Measured before shipping. The distinction that governs all four: code VERIFIES exactly; a DECISION goes to a classifier. WHAT SHIPPED 2026-09-24: part 1, the three prompt examples replaced with neutral ones, and the guardrail re-measured live, 68 checks and 0 wrong, the coffee question admitted 10 of 10 without its own example; part 2, 12.3 as a classifier decision; part 4, the phrase lists replaced by `_starts_inside_record_sentence` and `_names_its_record`, replayed over three live replies with nothing a reader needed dropped. A RESIDUAL OF PART 4, found in the live run and stated rather than hidden: the switch rule is satisfied by any shared title word, and a generic one is a weak anchor. After a Tay-Sachs sentence, "No patient carried more than one of these mutations" cited a BRCA paper whose title says "patients", so "these mutations" reads as Tay-Sachs while the paper means BRCA founder mutations. The phrase list it replaced would have missed it too, since "these" is not the first word. Not fixed |
| 12.17 | A good question sometimes fails at the think step and shows a refusal | RAISED 2026-09-24 from the live runs. NOT STARTED, nobody on it | Seen twice in about forty live runs over 2026-09-23 and 2026-09-24: `Does coffee help make exercise more effective?` and `is there a trial recruiting for melanoma`, both at researcher depth, each failing with "the plan tier's response did not match the think classification schema". Neither question reaches 12.3's ask-back, which only reads one to three words, so tonight's work did not cause it. The reader sees a refusal for a question the product answers on every other run. Evidence: `testing/Developer/reports/2026-09-24_no_hardcoding/live_runs/` |

## Session history

### 2026-12-15, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Dependency fix, #323 | cross-spawn 7.0.6 to 7.1.2 in the frontend lockfile, clearing three Windows-only advisories that turned gate 7 red; by your call, fixed before #322 merged | Merged; every CI gate passes, and develop's web and API deployed |
| The `/ship` skill renamed `/ship-gated`, #322 | The CLI tooling's built-in `/ship` took the name; every skill, rule, document and test that named it follows, and the public-repository guard points at the scanner's new path | Merged after #323, on green CI |
| Three lessons | Gate 7 turned red between runs on new advisories; the public-repository guard reads its config once per session; iCloud evicted most of the main checkout's `frontend/node_modules`, so a local build times out until `npm ci` | Rows in `LEARNINGS.md`, 2026-12-15 |

### The night of 2026-10-29 to 30, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Card 121 (#310) | The variant table heading reads "Variant records found", with "record" once | Merged, in Retest, queries 119 and 23; passed at 1280 and 390 |
| Card 123 (#311) | On a phone, an info card stays on screen and the page never scrolls sideways | Merged, in Retest, query 5; passed at 1280 and 390 |
| Card 136, part 3 (#313) | On a phone, picking a search or "+ New search" closes the drawer | Merged, in Retest, query 51; passed at 390 and 1280 |
| Card 135, part 1 (#314) | OMIM sources link to omim.org, live and reopened | Merged, in Retest, query 21; passed at 1280 and 390 |
| Card 135, parts 2 and 3 (#317) | A reopened answer names sources by their own name or database and shows live citation markers | Merged, in Retest, queries 21 and 1; markers show one per item where live groups a range |
| Card 119 (#312) | A picked window lists up to 10 papers; the summary reads the best-ranked five with an abstract | Merged after one fix round, in Retest, query 84; passed; off-topic papers in a topic search filed as card 152 |
| Card 136, part 1 (#316) | "Show older searches" loads searches past the latest 20 | Merged after one fix round (the server gives the cursor), in Retest, query 51; passed at 1280 and 390 |
| Card 142 (#315) | Ctrl-C says the run is stopping and confirms it, never an error | Merged after one fix round, in Retest; checked against develop; one rare untrue line named |
| Card 149 (#320) | No other species' or other gene's record cited from PubTator3 | Merged with its fix-round note reverted, in Retest, query 21; passed |
| Card 146 (#318) | The "Retracted" tag | Built and parked: J-146-01 and two owner calls |
| Card 152 (#319) | A topic searched as one term | Built and parked: word pairs read as authors |
| Cards 147, 122, 124, 136 part 2 | Diagnosed | Each waits on the owner's call, recommendation in its report |
| Cards 84 and 72 | A week of lag and guard lines read | Recommendation: do not build step 3b |
| Cards 149 to 156 | Filed from the reviews | 149 built; the rest in To do |

### 2026-10-29, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Card 148, a Vespa search index for FIND and DISCOVER | Not pursued for now, by your call of the day; nothing was built, bought or pushed | Closed unbuilt. The review notes and the parked plan stay local in `docs/retrieval-engine-discussion/` (gitignored) |
| Cards 56, 129, 145, 116, 48, 122, 37 | The fold into card 148 was only on an unpushed branch, now dropped | Each stays its own card in To do, as before |
| The replan branch `chore/replan-vespa-first` | Force deleted by your yes; it held only the fold | Gone; recoverable from the reflog for about 90 days |
| Dependency fix, #308 | fast-uri 3.1.9 and undici 7.30.1 in the frontend lockfile; gate 6 accepts the 13 filelock advisories by ID, by your yes, until litellm accepts filelock 4 | Merged; every CI gate passes again |
| Pull request #307 | Records that Vespa is not pursued and closes card 148 | Merged |

### 2026-10-25, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Pull requests #293, #294, #295, #296, #298 | Closed on GitHub with a note each, by your calls of the day | Closed; cards 145 and 129 fold into card 56, card 130 and card 131 part 2 closed as designs, card 142 awaits its redesign |
| Pull request #301 | Stays open as a draft for rework | Card 139 note 3: names only what the question named, keeps develop's "ask" when coverage is weak |
| Pull request #303 | Documents-only: the row keeping the parked pull requests | Merged; later superseded by the closures above |
| Frontend lockfile bump | fast-uri 3.1.9 and undici 7.30.1 approved | Approved, not built; the frontend audit gate is red on every pull request until it lands |
| Card 137, part 2 | When a sentence's uncited ending is stripped, the whole sentence is dropped | Decided; on the board for the team to build |
| Card 139 | A kind showing none gets one true line ("NCBI lists N ... linked to this paper; none are shown in this answer") | Decided; with note 3's rework |
| Card 146 | A "Retracted" tag beside the title from PubMed's own publication type; the writer told not to state its findings as fact | Designed; on the board for the team to build |
| Card 147 | Summaries that open mid-thought | Diagnose next, now first of the team-buildable cards |
| Card 84 | The lead reads the last week's guard lag lines from develop and production logs, read only | Numbers and one recommendation to come |
| Card 128's notes | Its note stays beside the failed-search note and cards 74 and 77's notes | Decided; no change to build |
| Production release | None for the overnight merges | They stay on develop only |
| Tracing | Develop has no tracing, by design | No setting changes |
| Git history | Not rewritten | Decided |

### 2026-10-22, overnight, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Dependency update (#290) | graphql-core 3.2.12, vite 8.1.6 and vitest 4.1.12, clearing new advisories that had turned the dependency audit gates red on every pull request | Merged; nothing visible, so no product check and no retest row |
| Card 141 (#287) | The reply to "Remove that variant node from the knowledge graph." adds "Ask what the graph holds about a gene, variant, or condition and I can assemble cited evidence." | Merged, in Retest, queries 89 and 111; passed at 1280 and 390; V-141-01 open |
| Card 143 (#288) | The About page's example trust line and "What you get" step now match the real line | Merged, in Retest, the About page; passed at 1280 and 390; V-143-01 to 03 minor |
| Card 138 (#289) | Every ask-back's NCBI link reads "Search NCBI for GERD" (or the term), never the raw address | Merged, in Retest, queries 68, 84 and 108; passed at 1280 and 390; three minor items open |
| Card 128 (#291) | When every written sentence only repeated a record and all were dropped, the answer says why no summary is shown | Part merged, in Retest, query 117; not observed in 3 CFTR runs; the stripped-sentence path stays open on the board |
| Card 131, part 1 (#292) | The count line counts papers and names two variants | Part merged, in Retest, queries 108 and 119; its own line passed; part 2 parked as #296 |
| Card 139, notes 1 and 2 (#297) | Notes no longer say "listed below"; "this answer shows N" counts what the answer shows, never "shows 0" | Part merged, in Retest, query 104; passed at 1280 and 390; note 3 parked as #301 |
| Card 134 (#299) | Papers from the enrichment layer show their PubMed title | Merged, in Retest, queries 117 and 1; passed at 1280 and 390; J-134-04 open |
| Cards 133 and 137, part 1 (#300) | A gene two sources both found is one row naming both, and the totals agree | Merged, in Retest, queries 24 and 118; product check passed at 1280 and 390; card 133 stays for query 116, card 137 for part 2 |
| Card 130 (#294) | Root fix built: it let through confident wrong records develop strips | Parked as a draft pull request; two options on it |
| Card 129 (#295) | Built into card 56's redesign: breast cancer fixed, two counts got worse | Parked as a draft pull request; waits on card 56 call 1 |
| Card 131, part 2 (#296) | Skip a count line the lead repeats | Parked as a draft pull request; two options on it |
| Card 145 (#293) | Ask-backs fell from 3 in 10 to 3 in 38 | Parked as a draft pull request; an installed command line fails on the new "plan" record |
| Card 142 (#298) | Ctrl-C no longer called an error | Parked as a draft pull request; its fix round made Ctrl-C unable to exit in one case |
| Card 139, note 3 (#301) | A scale note for the entities note | Parked as a draft pull request for your call |
| Card 137, part 2 | A heading over one broken fragment | Waits for you; its fix changes your accepted rule |
| Cards 146 and 147 | Filed: a retracted paper has no mark; a summary opens mid-thought | On the board, nobody on them |
| Production | Redeployed at the start of the night at your request, with the rotated keys; nothing else touched it | Release v0.3.2's code |

### 2026-10-18, evening, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Develop and production identical | Release v0.3.1 carried the day's documents and the v0.3.0 changelog into production; each changelog then reached production by a changelog-only pull request (#279 to #281, #284, #285) | Done; documents lead after this checkpoint by your call |
| Disclaimer phone layout (#282, v0.3.2) | You saw it on your phone: it opened scrolled past its heading with 40px a side. Fixed to the design system's phone layout, checked on four phone sizes and at 1280, on production too | Live, retest row 1 |
| Crowd limits | Kept at 1000 guest runs and $25 a day after the event, by your call | Decided |
| Poster QR code | Made for the production address, kept on your machine, not in the repository | Done |

### 2026-10-18, poster release day, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Release v0.3.0 (#275) | Develop's tip released to production after your four calls: release as it stands, settings made consistent with develop's by name only, crowd limits 1000 runs and $25, the four migrations. Merged with admin rights by your call, deployed by hand from source because the merge triggered no deploy; tag, GitHub Release and changelog back-merge #277 done | Live on production |
| All 61 retest rows | Driven by hand in a browser on develop, recorded: 48 work, 7 partly, 6 cannot be triggered, none fail; signed-in and command line rows after your sign-ins | In `testing/Developer/reports/2026-10-18_browser_retest/report.md`; your verdicts close the rows |
| Production check | Today's questions asked of develop and production side by side, and the demo questions five runs each and in the browser at 1280 and 390: production behaves as develop does | Done; in the report |
| Cards 129 to 145 | The findings no retest row covers, from the breast cancer gene count to the bronchiolitis ask-back | Filed, after the event |

### 2026-10-17, day session, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Card 125 (#271) | No paper's title or abstract can pose as the answer writer's instructions, and records read as PubMed writes them. Third attempt: the first (cleaning tag shapes out of the text) changed real records such as "<LOQ"; the second's fix round called retrieved text an instruction. Merged with three small items named open (`testing/Future.md`, row 61). Product check PASS at 1280 and 390 | Merged, in Retest, queries 117, 1 and 108 |
| Card 126 | A "Sources disagree" line under an ask-floored answer; built and closed by your call, never pushed: it fired where nothing disagreed, because records are compared by field name, not by variant | Closed, To do, design with you first |
| Card 56, design | Designed with you: nine calls, from reading a name whole in NCBI to when memory may fill a subject (`testing/Developer/reports/2026-10-17_card56/design.md`) | Recorded |
| Card 56, slice 1 | Built and closed under your finish rule, never pushed: a single NCBI fit trusted for an acronym ("HEV" read as a pig virus), and a retry that slowed ordinary questions. No word was cut, and "SARS CoV-2" read as the virus | Closed, To do, design with you first |
| Card 8, your calls | MedGen under "other databases" kept by your rule; a floored disagreement became card 126 | Answered |
| Card 127 | A remembered organism never reaches its sequencing records | Filed, buildable now |
| Card 128 | A CFTR Researcher answer with no summary and no note saying why | Filed, buildable now, needs a diagnosis |

### The night of 2026-10-16 to 17, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Card 30, step 1 (#261) | A gene's graph variant list says in its Notes that ClinVar's classification was not retrieved; a classification question is never marked confirmed. Product check PASS at 1280 and 390 | Merged, in Retest, query 115 |
| Card 37, slice A1 (#262) | rs334's record is called rs334, with its gene HBB and its clinical significance in their own columns. Product check PASS | Merged, in Retest, query 23 |
| Card 8 (#266) | The line under an answer names the databases it rests on, and the explainer card is rewritten. Second attempt (#259 closed: its explainer sentence overstated how a fact was checked). Product check PASS at 1280; at 390 the info card overflows, true before card 8 (card 123) | Merged, in Retest, queries 1, 22 and 23 |
| Card 38, slice B (#265) | TP53's orthologs list their species. Product check PASS on the change; two runs hit card 72's guard timeout | Merged, in Retest, query 116 |
| Card 105 (#268) | After picking a "How far back" window, the graph's undated papers are left out and the windowed PubMed papers lead. Second attempt (#260 closed: its empty-window line named the wrong subject). Product check PASS on the change; one 1993 enrichment-layer paper remains (card 124) | Merged, in Retest, query 108 |
| Card 38, slice C (#267) | A gene's graph papers are listed by their PubMed titles, notation kept exactly. Second attempt (#263 closed: its fix round stripped every angle bracket, altering variant notation). Product check PASS on the change | Merged, in Retest, query 117 |
| Card 18 (#258) | Folding one paper's rows would have cut about half of a long abstract's sentences for AI agents using MCP and GraphQL, which you were not asked about | Closed, To do, design with you first |
| Card 30, step 2b (#269) | Every classification shown was right (134 of 134), but the added text pushed long variant answers past the 8000-character cut of MCP and GraphQL; an agent asking query 22 lost five trial records and step 1's line | Closed, To do |
| Card 37, slice A2 (#264) | Giving the writer the gene let a gene attach to the wrong rs id on a two-variant question and still pass the citation check | Closed, To do, design with you first |
| Card 119 | Windowed answers capped at 5 papers | Filed, buildable now |
| Card 120 | rs334 names no condition | Filed, buildable now |
| Card 121 | "Variant record record" and "Variant record records found" | Filed, buildable now |
| Card 122 | The RS1 answer lists unrelated papers | Filed, buildable now |
| Card 123 | The Trust signals info card overflows a phone | Filed, buildable now |
| Card 124 | An enrichment-layer paper from outside a picked window | Filed, buildable now |
| A usage limit | It stopped the session from 01:40 to 11:32; the 07:00 close never ran; on your return you chose to resume card 30 step 2b's verifier, then close | `DECISIONS.md`, 2026-10-17 |

### 2026-10-16, afternoon, in one table

| Item | What happened | Where it stands |
|---|---|---|
| The board | A Next move column says who moves each To do card next, at your request | Merged (#255) |
| Factory's lane | Cards 100, 106, 117 and 113, your answer; three new sections in its brief | Merged (#255) |
| The Factory review loop | Ten permissions approved one by one, built with 33 tests, then paused before review at your call; its last permission is yours to add by hand | Paused, saved as a patch (#256) |
| Parked phase 8.4 commits | Saved as diffs for cards 8, 18 and 20 after the tag was deleted | Merged (#255) |
| Duplicate copies | 70 iCloud copies moved to the Trash, each identical or an older committed version | Done |

### 2026-10-16, daytime, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Cards 84 and 72, step 3b | Your call: count first. Built, judged, attacked (the line would have vanished under develop's logging and CI was red), one fix round, fresh verifier PASS | Merged (#251), read the counts on 23 October |
| Card 75 | Your call: ask for `s3 login` only when a renewal's outcome is truly unknown. Rebuilt from #239, reviewed, one fix round, fresh verifier HOLD on two rare cases; your call: merge and fix both next | Merged (#252), in Retest |
| Card 118 | The two rare cases and two wordings from card 75's verifier. Reviewed, one fix round, verifier HOLD on two unreachable cases; your call: merge and note them | Merged (#253), in Retest |
| Reviewer report files | Two pairs of reviewers shared one file name; each wrote a clean copy | `LEARNINGS.md`, 2026-10-16 |

### The night of 2026-10-15 to 16, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Retest file (#236), its `/ship` rule (#238), the overnight skill's lessons re-split (#237) | Your asks: every retest in its own file, and a push stopped when a live card has no row there | Merged |
| Card 115 (#240) | A graph-change follow-up gets the read-only reply before the topic check. Built, judged, attacked, verifier PASS; product check PASS, reply in under a second | Merged, in Retest |
| Card 17 (#241) | Option E: a reworded sentence that moves to another paper names that paper. Designed, built, one fix round, verifier PASS; product check PASS | Merged, in Retest |
| Card 94, timeout fix (#246) | An isolate search that runs out of time keeps the rest of the answer. Verifier PASS; product check PASS (query 33 in 34.2 s) | Merged, in Retest |
| Card 24 (#245) | The Plain language and Researcher switch, its cost said before a search is spent. One fix round, verifier PASS with two minor items open as card 117; product check PASS on all four steps of query 112 | Merged, in Retest |
| Card 94, single-isolate lookup (#244) | Judge and adversary: it reached only 11 to 18 percent of isolates and could read the wrong genus folder | Closed, To do |
| Card 75 (#239) | Verifier HOLD: after a one-off server error the person was signed out where develop keeps them signed in | Closed, To do, your rule needed |
| Card 29 (#243) | Verifier HOLD: 3 of 24 quoted sentences misled | Closed, To do |
| Card 110 (#242) | Verifier HOLD: titles joined by words other than "and" still opened the answer | Closed, To do |
| Card 101 (#248) | Judge FIX FIRST, adversary FAIL: a curly apostrophe or a stray quote mark made sentences develop shows disappear | Closed, To do |
| Card 20 (#247) | Adversary FAIL: a "Georgia" question counted every USA isolate; postal-code states were dropped under an exact-looking count | Closed, To do |
| Card 15 (#249) | Judge FIX FIRST, adversary FAIL: a remembered condition's variants shown for a new subject | Closed, To do |
| Card 48 (#230) | Closed for its redesign; card 116 opened from its adversary | To do |
| Cards 84 and 72, step 3b | Designed, not built: the design admits after a pause what develop refuses | Your call |
| Parked branches, tags, worktrees | Every one finished: merged or closed with its reports on develop | None left |
| Two usage limits | Agents stopped at 23:38 and again from 01:08 to 05:10; each resumed from its transcript | `LEARNINGS.md`, 2026-10-15 and 16 |

### 2026-10-15, in one table

| Item | What happened | Where it stands |
|---|---|---|
| Card 35 (#228) | Your call: the one-line earlier-deadline change, then a fresh verifier; it held on V2-35-02, and you chose to merge with it open as card 115 | Merged, in Retest |
| Card 114 (#233) | Found in this session: develop's writer could not be priced and CI was red on every pull request (two strawberry-graphql advisories). Built, judged, attacked, one fix round, fresh verifier PASS | Merged, in Retest |
| Cards 110 and 111 | Built together; judge FIX FIRST, adversary FAIL, one fix round, verifier HOLD on card 110 (a paper title opened a "which diseases" answer). Your call: revert and re-split | Card 110 back to To do; branch parked |
| Card 111 (#234) | Re-split alone, verifier PASS | Merged, in Retest |
| Cards 48, 20, 94, 17 | Your calls: card 48 redesign, card 20 a separate extraction call, card 94 skip the SNP scan, card 17 option E | On the board, not started |
| Card 115 | Opened from V2-35-02: a graph-change follow-up can get the off-topic reply | To do |
| Product check | Deployed develop at 1280 and 390, two runs each: no overflow, no repeated title, features lists correct; two fails triaged as not caused today (`testing/Developer/reports/2026-10-15_product_check/`) | Findings open for your eye |

### The night of 2026-10-09, in one table

- The lead ran the owner's list and their answers of the early hours under their approval; every pull request went through CI, a judge, an adversary, one fix round and a fresh verifier, merged only when that verifier found nothing worse than develop, and was then checked on deployed develop at 1280 and 390
- Seven pull requests merged; two wait for the owner with options; three pieces of work were parked; a network outage of about five hours stopped every agent and each was resumed
- OpenRouter: $0.41 spent tonight, $31.36 left

| Item | What happened | Where it stands |
|---|---|---|
| Phase 8.7 (#218) | Merged at the owner's yes, A04 and A07 to follow; develop's per-question cap set to 25 cents | Live; in Retest; its check found cards 109 to 111 |
| 8.7 follow-ups (#229) | The summary held at most about 1 s for its first-sentence pick; a cited record carries the sentence's checked words; the fix round stored a re-sent citation once everywhere; pydantic stated at 2.12.0 | Live; in Retest; queries 1 and 91 passed |
| Card 19 (#224) | The progress steps reach Write once every started search returns; a backend test pins the order it rests on | Live; in Retest; query 98 passed |
| Card 109 (#225) | A stopped search reads "No answer saved" in "Your searches"; the fix round kept the false flag the API reader dropped | Live; in Retest; query 56 passed |
| Card 94, part (#226) | Each isolate's place in its "Collected" cell; the single-isolate lookup taken out and parked, slower than develop | Live, part; in Retest; query 33 passed |
| Card 112 (#231) | Asking a question again keeps every earlier row; the cause was a rule from phase 4.13 | Live; in Retest; query 56 passed |
| Guardrail safe part (#227) | Plain words when the check cannot finish, Jev charged by the owner's rule as written, a clean log line that keeps provider names | Live, part of cards 84 and 72; in Retest |
| Card 35 (#228) | Off-topic follow-ups caught 38 of 43, up from 14 of 44 | Waiting for the owner: one hang path slower than develop (V-35-03) |
| Card 48 (#230) | Broad subjects asked which aspect, real questions never | Waiting for the owner: a record the code cannot read is asked back (V-48-04) |
| Card 17 | Option B replayed over 35 saved runs | Parked: it dropped 2 good sentences |
| Card 20 | Year and place read by Think and verified in code | Parked: wrong filters shown as right, and drift in Think |
| Cards 11, 12, 14, 16 | Closed at the owner's answers or by the decision of 2026-10-05 | Done |
| Cards 105 to 113 | Filed from tonight's checks and reviews | On the board |

### The night of 2026-10-08 to 09, in one table

- The lead ran the owner's six-item list overnight under their approval; every pull request went through CI, a judge, an adversary, one fix round and a fresh verifier, and merged only when that verifier found nothing worse than develop
- Six cards merged and were checked on develop at 1280 and 390; phase 8.7 waits for the owner; three pieces of work were parked after their reviews; two fix-round changes were reverted before merge
- OpenRouter: $4.33 spent of $36.11, $31.77 left

| Item | What happened | Where it stands |
|---|---|---|
| Card 71 (#212) | The "High-risk claim" tag stored with the answer, migration 0011 approved by the owner; the fix round made the saved trust words mirror the live ones, a capped answer no longer reopening with a tick | Live; in Retest; query 67 passed on develop at 1280 and 390, the tag wrapping at 390 filed as a new card |
| Card 37 (#213) | Only rs334's own records listed; the citation label taken from the cited record; the fix round's case-insensitive rs ids reverted after the verifier found "RS1 gene" read as the variant rs1 | Live, part; in Retest; query 23 passed |
| Card 32 (#214) | A graph column named like MedGen's clinical features is renamed where it is born, collision-proof | Live; in Retest; no live trigger, query 87 as the regression |
| Card 36 (#215) | The plan line says when a picked or typed date range could not be applied, only when a paper search ran | Live; in Retest; query 108 passed; its product check found the window limits only the live PubMed search, filed as a new card |
| Card 51 (#219) | The About page's retired track sentence removed; the fix round's stop 5 rewording reverted to the true sentence | Live, part; in Retest; the About page checked at 1280 and 390 |
| Card 85 (#220) | A crash or failed step logs which search and why, never the error's text | Live, part; in Retest; nothing a person sees |
| Phase 8.7 (#218) | Built in full from its four parked branches, reviewed, fixed once, checked live on its branch for $3.67 | Waiting for the owner: its verifier found A04 and A07 worse than develop |
| Guardrail, cards 84 and 72 | Steps 1 and 3 built, reviewed and fixed once; step 2 parked for want of a week of logs | Parked: the fix round admitted a follow-up after a long pause and over-charged Jev replies |
| Card 15 | The next step built and reviewed | Parked: one record for every non-count question gave worse answers |
| Card 101 | The last three slices built and reviewed | Parked: the new sentence splitter let a quote through without its negation |
| Card 40 | The itemized list of 27 hook and rule changes written | Waiting for the owner's yes or no per item |
| The To do cards nobody was on | Each diagnosed in `testing/Developer/reports/2026-10-08_overnight/` | Built after phase 8.7 or the guardrail re-split, or waiting on the owner's design |

### The night of 2026-10-07 to 08, in one table

- The lead ran the board overnight under the owner's approval; every merge waited for CI and a fresh verifier, and the owner answered each new decision in the chat
- Seven cards merged; card 54's warning line was reverted before merge, and every card got a product check on develop where one was possible
- Branches and tags were cleaned on both repositories, and the data engineering repository was released

| Item | What happened | Where it stands |
|---|---|---|
| Card 101 (#204) | Last round on the owner's yes: a held copied piece drops the whole sentence; a fresh judge and adversary both found nothing worse than develop | Live, part; in Retest; query 106 passed on develop |
| Card 54 (#202) | A saved answer keeps up to 100 citations, code only; the fix round's warning line for older answers was reverted after its verifier found false alarms | Live; in Retest; query 107 passed on develop |
| Card 71 (#203) | Reopened tables page ten rows and stack on a phone; the first column leads each row, merged on the owner's choice | Live, part; in Retest; query 67 passed on develop; the tag waits for a migration |
| Cards 103 and 104 (#205) | Empty disease cells say why; a record is listed once; merged with three named edge cases on the owner's choice | Live; in Retest; queries 79 and 107 passed on develop |
| Card 67 (#207) | A reopened outage note is in the past tense with no date; round 1's dated version failed both reviews and was redone | Live; in Retest; no live check possible |
| Card 59 (#208) | An answer that finished before Stop stays on screen, in history and in memory; a stop failure never touches the next question | Live; in Retest; query 56 passed on develop at both widths |
| Overnight skill (#206) | `.claude/skills/overnight-development/SKILL.md`, ending with the branch and tag end-state check | Merged on the owner's word |
| Guardrail design | Written from the two parked branches, their reviews kept, both branches deleted | Waiting for the owner's seven answers |
| Golden run | Started, then stopped when card 101 deployed mid-run; the owner then chose the test queries only | Not run; partial results set aside |
| Branches and tags | Merged worktrees and branches removed; four finished tags deleted; the data engineering repository's two merged branches deleted | GitHub: develop, production and phase 8.7's four branches |
| Data engineering release | v1.1.0 released by its workflow; the changelog carried to production (#19, #20, #21) | Done |

### 2026-10-06 and the night to 2026-10-07, in one table

- Factory returned with a written brief and built five cards, each verified by the lead before merge
- The Retest list moved here, and a sync check now proves the key documents agree
- Overnight the lead merged cards 22, 23 and 102 and the readability pass under the owner's delegation, and parked card 101.

| Item | What happened | Where it stands |
|---|---|---|
| Factory's brief (#179) | `docs/build/Factory_onboarding.md`, one self-contained brief; Factory's own trailer allowed (#182) | Done; its next cards are 75, 24 and 100 |
| npm advisories (#180) | compression, source-map-js and vitest patched | Done |
| Cards 43 and 43b (#181, #187, Factory) | Long variant names wrap on a phone and keep their citation number | Retest, query 105 |
| Card 44 (#183, Factory) | The tour button stays readable on hover | Retest, query 63 |
| Card 47 (#188, Factory) | The design prototype's home page is light | Retest |
| Card 99 (#184, #189) | The pair check holds back a sentence that drops a limit its record sets; measured live | Retest |
| Card 56 (#186) | The smallest fix: the SARS-CoV-2 question no longer binds the disease SARS | Live, part; card stays in To do |
| Card 61 (#190, Factory) | Ten command line and MCP bridge edge cases; one gap moved to card 75 | Retest |
| Card 101 (#192, #193, then rounds 3 and 4) | Every reworded sentence goes to the sentence check; the copied-cut fix failed its last adversary on a fail-mode limit cut | Part in Retest; copied cuts parked on `fix/card101-copied-cuts` |
| Retest list and sync check (#194, #195) | Retest moved to this file; `tracker/check_doc_sync.py` runs at every checkpoint and push | Done |
| Readability (#196) | This file, the board, `PROGRESS.md` and the board plan restructured with no fact lost; closed history to `testing/UI_fixes_archive.md` | Done; remaining walls listed in `testing/Developer/reports/2026-10-06_readability/report.md` |
| Card 22 (#197) | One sources count everywhere; a page from two layers is one card naming both; the confirmed count counts only cited databases | Retest, query 107 |
| Card 23 (#198) | The note under the variant-to-disease table tells the truth and sits under its table | Retest, query 79 |
| Card 102 (#199) | Found by card 22's product review: a reopened saved answer listed no sources; fixed, with long links wrapping on a phone | Retest, query 107 |
| An older lead still running after the IDE closed | Two writers on the readability pass; the old process was stopped | `LEARNINGS.md`, 2026-10-06 |

### 2026-10-05, in one table

- Twenty-one pull requests merged (#155 to #175)
- Thirteen cards moved to Retest
- The board went from 78 to 52 cards
- The test queries ran three times on develop.

The day's facts: `testing/Developer/reports/2026-10-05_board_plan/day_facts.md`.

| Item | What happened | Where it stands |
|---|---|---|
| The whole-board plan and the board clean-up (#155) | Nine diagnoses, the plan with decisions D1 to D4 and the filing rule; four dead cards removed (53, 62, 90, 93), ten moved to `testing/Future.md` rows 48 to 57 | Done; D5 to D21 wait on the owner's objection |
| Card 51, part (#156) | The facts checker passes again after the 2026-10-04 rewording | Retest, part |
| Card 86 (#157) | Every library's license text ships with the web app | Retest, query 99 |
| Cards 92 and 94, part (#158) | Chromosome windows list their dbVar records; the colistin search finds mcr carriers instead of a false zero | Retest |
| Card 72, part (#159) | One log line per guard-model and Jev call | Part live; the guardrail design waits on logs |
| Card 91 (#160) | The TP53 dataset question uses the checked graph search | Retest, query 25 |
| Cards 88 and 57 (#161, #163) | GERD keeps its reworded answer sentences, a record cited twice shows each sentence's own quote, and a repair draft with more grounded sentences wins | Card 88 in Retest, queries 75 and 68; card 57 still Building on the board |
| Card 87 (#162) | "recent-onset diabetes treatment" is answered; a bare subject is still asked back | Retest, queries 84 and 76 |
| Card 95 (#164) | No raw bracketed markers in a long first sentence | Retest, queries 27 and 29 |
| Card 94, part (#165, #174) | Plain language shows the isolates and genes table; the table also shows an organism record beside the isolates | Retest, queries 33 to 37 |
| Cards 97 and 98 (#166) | One row per record, no duplicated OMIM row; an empty guard reply asks to try again | Card 97 in Retest, query 24; card 98 live with no query |
| Cards 79, 80 and 85, part (#167) | The Integrations card shows its commands, About shows its layer cards first, two page sentences corrected | Retest, queries 102, 59 and 60 |
| Card 46 and decision D1 (#168) | When no written summary survives, one plain line says why; a capped question lists what it gathered | Retest, no query yet |
| Cards 91, 77 and 94, part (#169) | The answer names which search failed and why, which gene families an isolate search used, and when trials were not searched | Retest |
| Card 96 (#170) | "Muir-Torré syndrome" spelled right; NCBI's record carries broken encoding, repaired on arrival | Retest, query 24 |
| Card 15, step 1 (#171) | A question about one paper uses a checked graph search | Part live; the remaining anchors per D5 |
| Card 74 (#172) | A paper's linked data from NCBI's live links | Retest, query 104 |
| Card 56 (#173) | Organisms resolve through NCBI Taxonomy, with SRA and assembly routes | Failed live; back at the top of To do |
| Card 89 (#175) | The sentence check reads the whole record sentence a quote sits in; the writer quotes whole sentences | Retest, query 73 |
| Card 13 | Proposed for closing, superseded by 11.20 | Retest, query 78 |
| Card 99, new | The sentence check approves rewordings that drop a qualifier | To do; measure first |
| The test queries on develop | Morning: 84, 76, 99, 1, 75, 68, 27, 29, 25 and 24 passed, 33, 34 and 37 failed; afternoon: 27, GERD, Integrations and About at 1280 and 390 passed, 33 and 37 failed, fixed by #174; final: 9 of 10 passed, the SARS-CoV-2 question failed | Reports under `testing/Developer/reports/2026-10-05_*_test_queries/` |
| Phase 8.7 | Resume plan written and its decisions taken | Parked, waiting on an OpenRouter top-up |
| Process | Factory takes the screen and wording lane, then the trial is paused the same night and its cards are pending; lessons logged in `LEARNINGS.md` (the shared git stash, CI starvation, untracked evidence and the leak guard, Jev's literal criteria, fixtures from real answers, paths with a space, parallel builders on one file) | Standing |

### 2026-09-30, overnight, in one table

No product change. `/ship` gained a leak scan, and the branches were cleaned while the owner slept.

| Item | What happened | Where it stands |
|---|---|---|
| The `/ship` leak scan, both repositories | Builder, judge, adversary, one fix round, fresh verifier; merged with the verifier's items named, git-sync's added step reverted (#145, data engineering #11) | Done |
| Email findings as warnings | Asked by the owner; refused by the permission layer as a security weakening | Waiting on the owner's approval |
| `brace-expansion` audit | A new high advisory turned gate 7 red; lockfile moved to 1.1.21 first (#146) | Done |
| Branches | Develop only locally in both repositories; on GitHub develop, production and System 3's six parked branches | Done |

### 2026-09-29, second session, in one table

Back on the first laptop. Card 63's two checks ran, and cards 62 and 53 were resumed from their parked branches and taken through their review rounds.

| Item | What happened | Where it stands |
|---|---|---|
| Card 63, every "not yet confirmed" answer saved and an NCBI outage said plainly | Test queries 100 and 67 passed on develop; the golden run answered 98 of 150 against a floor of 101, the lost runs guard-model timeouts, one unlogged crash and G-006's graph timeouts; the owner kept it and accepted the run | Retest |
| Card 62, install and connect on the first try | Builder's report, judge, adversary, one fix round, fresh verifier; the round's MCP fix broke silent renewal against production and the owner had it reverted | Live on develop (#133), Retest |
| Card 53, the pages and documents state what the code does | The same rounds; every rewritten page sentence true on every path the verifier ran; checker gaps and two sentences named open | Live on develop (#134), Retest |
| Two rules naming LitSense | The owner approved correcting the two API lists, one line each | Merged (#135) |
| Cards 71 to 78 | Filed: a reopened answer that differs from the one read (71), guard timeouts (72), a crash with no logged reason (73), G-006 (74), card 62's dropped MCP fix (75), two page sentences (76), the silent layer 3 skip (77), the facts checker's gaps (78) | To do |
| The AirDrop steps in `HANDOFF.md` | Removed at the owner's word | Done |
| Cards 62 and 53, and the two rule lists | Merged by the lead with `--admin` on the owner's grant (#133, #134, #135); card 53's branch first updated so the facts checker follows card 62's page; README's KGX line fixed after the product review (#138) | Retest |
| Card 73, a crashed search logs its reason | Builder, judge, adversary, one fix round, fresh verifier; merged with V01 named at the owner's choice (#139) | Retest |
| R-10 and card 72, the guard fix | Diagnosis, builder, judge, adversary (stalled after five findings), one fix round, fresh verifier: DO NOT MERGE on F-72-V08; parked on its branch at the owner's choice | Re-split as cards 84 and 72 |
| Cards 79 to 84 | Filed from the product review, card 73's reviews and the parked guard fix | To do |
| Card 84, R-10's guardrail fixes alone | Built; its adversary found an off-topic question and a disguised injection admitted under a rate limit; stopped and parked at the owner's choice | Parked |
| The Retest column | Three runners ran every Retest card's test queries on develop: 39 passed and were approved by the owner, 9 failed and went back to To do as cards 86 to 94, 3 wait on the owner's eye | Done |

### 2026-09-29, in one table

The first session on a second laptop, an Intel Mac, set up from nothing. Card 63 was the one piece of parked work resumed.

| Item | What happened | Where it stands |
|---|---|---|
| Card 63, every "not yet confirmed" answer saved and an NCBI outage said plainly | Both rounds rerun, since no adversary row survived the restart; judge PASS, adversary FAIL on an outage note contradicting the papers above it; one fix round, a fresh verifier's MERGE, the full suite green; merged by the owner (#128) | Retest, queries 100 and 67; its golden run still to come |
| The frontend dependency audit | A high advisory against the dev-only `fast-uri` turned gate 7 red; lockfile moved to `fast-uri` 3.1.8 and `undici` 7.30.0 after the supply-chain checks; merged by the owner (#129) before card 63 | Done |
| Cards 67 to 70 | Filed: three open items from card 63's review and two moderate `vitest` advisories | To do |
| Local links under `reference/` | `.gitignore` ignores anything added there except the two committed links, so a private repository's link never needs naming; merged by the owner (#131) | Done |
| The second laptop | Python 3.11, PostgreSQL, Redis and Node from Miniforge, since Homebrew no longer installs on Intel Macs; the develop suite passed on it | Done, less the privacy hooks and the Railway link |

Session tables dated 2026-09-27 and earlier moved to [`testing/UI_fixes_archive.md`](UI_fixes_archive.md#session-history-2026-09-21-to-2026-09-27).

## Moved to the archive

Each section listed here moved to [`testing/UI_fixes_archive.md`](UI_fixes_archive.md) on 2026-10-06.

- [What is done, in summary](UI_fixes_archive.md#what-is-done-in-summary)
- [Progress at a glance](UI_fixes_archive.md#progress-at-a-glance)
- [How to read the set tables](UI_fixes_archive.md#how-to-read-the-set-tables)
- [How the board came to be](UI_fixes_archive.md#how-the-board-came-to-be)
- [The result that should shape what happens next](UI_fixes_archive.md#the-result-that-should-shape-what-happens-next)
- [Set 1: let people in](UI_fixes_archive.md#set-1-let-people-in)
- [Set 2: a steady frame](UI_fixes_archive.md#set-2-a-steady-frame)
- [Set 3: refusals and Stop](UI_fixes_archive.md#set-3-refusals-and-stop)
- [Set 4: stay signed in, history on phones](UI_fixes_archive.md#set-4-stay-signed-in-history-on-phones)
- [Set 5: Integrations and the disclaimer](UI_fixes_archive.md#set-5-integrations-and-the-disclaimer)
- [Set 6: let automated checks see a real answer](UI_fixes_archive.md#set-6-let-automated-checks-see-a-real-answer)
- [Set 7: a conversation that remembers](UI_fixes_archive.md#set-7-a-conversation-that-remembers)
- [Set 8: search every layer, with the scientists](UI_fixes_archive.md#set-8-search-every-layer-with-the-scientists)
- [Set 9: answers worth reading](UI_fixes_archive.md#set-9-answers-worth-reading)
- [Set 10: reliable flagship answers, and saved history](UI_fixes_archive.md#set-10-reliable-flagship-answers-and-saved-history)
- [Set 11: live feedback of 2026-09-13 and 2026-09-14](UI_fixes_archive.md#set-11-live-feedback-of-2026-09-13-and-2026-09-14)
- [Set 12: the second tester's questions](UI_fixes_archive.md#set-12-the-second-testers-questions)
- [Session history, 2026-09-21 to 2026-09-27](UI_fixes_archive.md#session-history-2026-09-21-to-2026-09-27)
- [Shipped days, 2026-09-20 to 2026-09-23](UI_fixes_archive.md#shipped-days-2026-09-20-to-2026-09-23)
- [History and what is live](UI_fixes_archive.md#history-and-what-is-live)
- [Developer detail](UI_fixes_archive.md#developer-detail)
