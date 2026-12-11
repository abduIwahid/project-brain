# Restaurant Diet Expert — working name for the AIC372 Neuro-Symbolic Project

A semester project for Knowledge Representation and Reasoning (AIC372), COMSATS University Islamabad, Attock Campus, Fall 2026. Team of 3; the working name is the leading candidate direction, NOT a locked domain.

## What the brief asks for
A **neuro-symbolic knowledge-based intelligent system in Python**: a trained/fine-tuned deep-learning model whose predictions become symbolic facts, reasoned over by a hand-built knowledge base (**20–25 rules**) + inference engine (forward/backward chaining, unification) with reasoning traces — implementing a **2026 research paper** from an impact-factor IEEE/Elsevier/Springer journal.

**Marks:** 100 (paper 10 · DL 15 · KR/KB 20 · rules+inference 20 · integration 15 · queries+explainability 10 · testing/demo 10).

## Two briefs — resolved
Two different official briefs arrived on **2026-11-24**: morning = SWI-Prolog expert system; afternoon = neuro-symbolic Python system. **RESOLVED 24 Nov 19:33 PKT — the owner confirmed the AFTERNOON neuro-symbolic brief is authoritative; the morning Prolog brief is superseded.** Both briefs came from the course instructor. A clarification email draft to the instructor was declined by the owner the same evening — stays unsent, do not re-offer or send.

## Status (2026-11-26)
- Brain complete; **no code yet**. Phase 0: paper shortlist — DONE; Friday pack prepared.
- **Hard gate:** paper + domain must be approved by the course instructor before any implementation (brief §7).
- **Paper shortlist DELIVERED 24 Nov evening:** #1 **Rice Disease Diagnosis** (Information Processing in Agriculture, Elsevier, IF 8.9; public PaddyDoctor dataset, 16,000+ photos; small ResNet-34 fine-tune) — **recommended**; runner-up Crop Nutrient Deficiency (Computers and Electronics in Agriculture, IF 10.3; claimed-public dataset download link NOT found); third Education KBANN (private dataset). NO clean 2026 neuro-symbolic paper found for restaurant or healthcare. Paper + domain choice is the owner's, then the instructor's approval gate.
- **Friday 27 Nov 2026, 08:30 — the instructor asked the team to bring the 3 papers in soft form; he selects one for implementation.** Pack prepared 25 Nov: (1) Rice Disease — FULL 15-page publisher PDF, **#1 pick, zero open questions**; (2) Crop Nutrient — ABSTRACT ONLY in hand (open access CC BY; automated downloads blocked) — the owner must download the PDF himself via DOI before Friday; its EarlyNSD dataset link is still unlocated; (3) Education KBANN — full text via the authors' arXiv preprint (53 pp). A one-page comparison (recommendation: Rice 1st; Crop co-equal #1 only if EarlyNSD downloads; Education fallback) sits with the pack. Outcome of the Friday selection is not yet recorded here.
- **RICE REPO LIVE 25 Nov: github.com/abduIwahid/rice-disease-neuro-symbolic (PUBLIC, main, MIT)** — README, LICENSE, .gitignore, docs/proposal.md, paper/ (ONLY the Rice Disease PDF), brain/ (38 files), datasets/README.md + download script (PaddyDoctor: 13 classes, 16,225 images; raw images NOT in git by design). The owner ordered it as a personal project kept even if the instructor does not select rice on Friday. **Scope rule (stated twice, firmly): ONLY rice-project material in this repo** — the other two shortlist papers are DIFFERENT projects and must not be in it, not even as references. **CAVEAT awaiting the owner's go:** the removed files still exist in git HISTORY; a fresh re-push to scrub history was offered — awaiting his answer.
- **Rice proposal draft** prepared (team line, no registration numbers, marked Draft). Paper headline result: 95.13% accuracy (weighted F1 95.14%), median latency 4.6 ms, de-duplicated PaddyDoctor test split. Gaps vs the brief (the team's own build, declared as ONE extension): no inference engine (symbolic layer is a post-hoc RDF/OWL validator — Aligned/Conflict/NA, no chaining/unification), no treatment knowledge, no stated rule count, no query interface; "explanations" are audit rationales, not reasoning traces. Viva caveat: PaddyDoctor has disease labels only — symptom cues are derived (Grad-CAM + colour/texture detectors; one cue scored 0.00 F1 in the paper's own audit).
- Domain: Restaurant Menu and Diet Recommendation was confirmed by the owner 24 Nov 11:16 under the morning brief, but under the neuro-symbolic brief it survives only re-imagined (dish-image DL → diet reasoning) and only with a matching 2026 paper + approval. **DROPPED 25 Nov: no viable 2026 neuro-symbolic paper exists for restaurant** (closest, NutriRec, is LLM-based with no KB/rules component — fails the brief's core condition). Out unless the instructor himself approves a restaurant paper. Candidates in the brain: A restaurant/diet (re-imagined) · B healthcare (the owner's ML strength) · C agriculture (plant disease — now the shortlist leader) · D education (student performance → advising).
- Open: due date + submission format (absent from the afternoon brief — ask at the approval meeting), team-division sign-off.

## Lessons worth keeping
- **When two official briefs conflict, the later one governs only once the owner confirms it** — and the superseded brief stays on file, labelled, not deleted.
- **A repo scoped to one project stays scoped to one project** — references to sibling candidates don't belong in it, even as "related work".
- **Paper-first gating:** no implementation before the paper + domain are approved; the shortlist is ranked by dataset availability first (public dataset beats a higher impact factor with an unfindable dataset).

## Update — paper selection still pending (1–3 Dec 2026)
- **TUE 1 DEC CLASS — OUTCOME STILL UNREPORTED; POST-CLASS FOLLOW-UP ASK DELIVERED 3 DEC ~07:47:** the instructor's paper selection in the Tue 1 Dec class was never reported back. Muse asked one line on 3 Dec: Rice Disease / Crop Nutrient / Education KBANN / no decision yet, plus whether the Assignment 2 question (0.0/40) got an answer. **Answer still pending at end of 3 Dec** — the 5th unanswered follow-up (27, 29, 30 Nov, 1 Dec, 3 Dec). The neuro-symbolic build stays blocked until the pick is known; build starts the day he reports it. Crop Nutrient full PDF: now confirmed open access (CC BY) — a phone tap on 'View PDF' is enough, no paywall.

## Update — 8–9 Dec 2026: built complete, live

The diet direction was revived and the class project **built complete on
8 Dec**: ResNet-18 over 25 Food-101 dishes (**77% test / 72.4% val**), a
597-fact knowledge base, 25 rules with a forward/backward inference engine
that shows its trace, CLI + Streamlit UI, **55/55 tests**. Public repo:
`diet-recommendation-neuro-symbolic` (99 files). Reference paper: NutriRec
(Deng & Tu, IEEE Access 2026, DOI 10.1109/ACCESS.2026.3660702) — the KB layer
is the declared extension. Report 15 pages, 13-slide deck. Standing rule from
this round: project reports = consistent font sizes, visuals/graphs, concise
main points — not every detail at length.

**Live 9 Dec at diet-check.streamlit.app** (Streamlit Cloud — GitHub Pages
can't run Python). The 44.8 MB checkpoint is hosted on Hugging Face and
downloaded on first run, after Git Data API blob uploads kept returning 422 —
**large model files belong on a model hub, not in git.** Frontend rebuilt
multipage, then de-boxed: no white frosted boxes over the background, content
flows on the background itself (now a standing design rule — see
`../01-design-system/anti-ai-slop-checklist.md`).

Honest limitations, kept on record: BMI/age/dislikes are collected but not yet
consumed by the rules; some answers lack proof traces; the backbone is frozen
(head-only training); Food-101 came via the HF mirror `ethz/food101` because
the official tarball 404s. Instructor demo 11 Dec — outcome pending, approval
not assumed.
