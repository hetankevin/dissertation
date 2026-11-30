# HANDOFF.md

## Current State

Complete UPenn PhD dissertation draft (`main.tex`), locally compiled after the visual layout edits and subsequent table corrections, including 12 front-matter pages. Page counts below have been removed because float reflow changed pagination; use the compiled contents pages.

- Compiles cleanly via `/opt/homebrew/bin/tectonic main.tex && cp main.pdf TanStatisticalAndComputationalEfficiencyInSequentialDecisionMaking.pdf` with **0 BibTeX errors/warnings** and **0 undefined references or citations**.
- Follows the official UPenn dissertation formatting guidelines (`upennstyle.sty`):
  - Graduate Group: `Managerial Science and Applied Economics`, Specialization: `Statistics and Data Science` (Graduate Group Chairperson: Nancy Zhang; Supervisor: Giles Hooker; Co-Supervisor: Yuting Wei; Committee: Enric Boix-Adsera).
  - Each research chapter opens with an italicized attribution paragraph naming the paper(s) and stating the dissertation author's contributions at the end of the paragraph.
  - The current abstract spans two pages. Its wording was preserved during the layout audit; verify the final abstract requirements before deposit.
  - Chapter-prefixed algorithm numbering (`\thechapter.\arabic{algorithm}`, e.g., `Algorithm 2.1`, `Algorithm 7.1`).
  - Concise, self-contained short titles (`[...]`) for all sections, figures, and tables in the Table of Contents, List of Tables, and List of Illustrations.
- Draft markup (`\draftmarkuptrue` in `macros.tex`, line 842):
  - **Green text (`\aigen{...}` and `\begin{aigenblock}...\end{aigenblock}`)**: Newly drafted synthesis, transition paragraphs, and deferral notes.
  - **Bold red all-caps (`\todoresolve{...}`)**: Open items to verify or resolve before final submission.
  - To produce a clean submission PDF without green/red markup, switch `\draftmarkuptrue` to `\draftmarkupfalse` in [`macros.tex`](./macros.tex).

## Chapter & Appendix Structure

1. **Chapter 1: Introduction** ([`chapters/ch01-introduction.tex`](./chapters/ch01-introduction.tex))
2. **Chapter 2: Learning from Offline and Online Data** ([`chapters/ch02-hybrid-rl.tex`](./chapters/ch02-hybrid-rl.tex)) — combines *A Natural Extension to Online Algorithms for Hybrid RL with Limited Coverage* (Tan and Xu, RLJ 2024) and *Hybrid Reinforcement Learning Breaks Sample Size Barriers in Linear MDPs* (Tan, Fan, and Wei, NeurIPS 2024).
   - **Appendix A** ([`appendices/app02-hybrid-rl.tex`](./appendices/app02-hybrid-rl.tex)): Proof of Theorem 2.1 and unabridged descriptions of Algorithms A.1–A.2, with remaining technical lemmas deferred to the papers.
3. **Chapter 3: Statistically Efficient Actor–Critic Methods** ([`chapters/ch04-actor-critic.tex`](./chapters/ch04-actor-critic.tex)) — *Actor-Critics Can Achieve Optimal Sample Efficiency* (Tan, Fan, and Wei, ICML 2025).
   - **Appendix B** ([`appendices/app04-actor-critic.tex`](./appendices/app04-actor-critic.tex)): Full proof of the flagship rare-switching $Q^*$-critic regret bound (Theorem 3.2), with remaining extensions deferred to the paper.
4. **Chapter 4: Learning Continuous-Action Diffusion Policies** ([`chapters/ch05-diffusion-policies.tex`](./chapters/ch05-diffusion-policies.tex)) — *Learning Diffusion Policies with Sublinear Regret* (Tan, Huang, and Wei, working paper 2026).
   - **Appendix C** ([`appendices/app05-diffusion-policies.tex`](./appendices/app05-diffusion-policies.tex)): Regret proofs for Vanilla Diffusion PG, DDIM NPG, and Optimistic/Hybrid Critic Behavior Cloning.
5. **Chapter 5: Statistical Inference for Boosted Regression and Additive Models** ([`chapters/ch06-boosting-inference.tex`](./chapters/ch06-boosting-inference.tex)) — combines Part I: *Statistical Inference for Gradient Boosting Regression* (Fang, Tan, and Hooker, NeurIPS 2025) and Part II: *Statistical Inference for Explainable Boosting Machines* (Fang, Tan, Pipping, and Hooker, AISTATS 2026).
   - **Appendix D** ([`appendices/app06-boosting-inference.tex`](./appendices/app06-boosting-inference.tex)): Deferred to Fang, Tan, and Hooker (2025) and Fang, Tan, Pipping, and Hooker (2026).
6. **Chapter 6: Parameter Estimation under Partial Observability** ([`chapters/ch07-pomp-estimation.tex`](./chapters/ch07-pomp-estimation.tex)) — *Automatic Differentiation to Improve Parameter Estimation for Partially Observed Markov Processes* (Tan, Abkemeier, He, Hooker, and Ionides, 2024–2026).
   - **Appendix E** ([`appendices/app07-pomp-estimation.tex`](./appendices/app07-pomp-estimation.tex)): Proofs of Theorems 6.1–6.5 and Feynman–Kac Monte Carlo theory, with the higher-order bias–variance expansion and Daphnia case study deferred to the paper.
7. **Chapter 7: Control under Partial Observability** ([`chapters/ch08-pomdp-control.tex`](./chapters/ch08-pomdp-control.tex)) — *From POMDP Theory to Deep RL with Particle Filters* (Tan and Xu, NeurIPS 2026).
   - **Appendix F** ([`appendices/app08-pomdp-control.tex`](./appendices/app08-pomdp-control.tex)): Belief-tree planning subroutine (`Algorithms F.1–F.2`) and the main 4-way regret proof (Theorem 7.1).
8. **Chapter 8: Conclusion** ([`chapters/ch09-conclusion.tex`](./chapters/ch09-conclusion.tex))

## How to Verify

```bash
/opt/homebrew/bin/tectonic main.tex && cp main.pdf TanStatisticalAndComputationalEfficiencyInSequentialDecisionMaking.pdf
```

## Open Items for Author Review (`\todoresolve{...}`)

- Preserve the author-written dedication and acknowledgment in `main.tex`; verify committee member titles on the title page.
- Review dissertation abstract in [`main.tex`](./main.tex) (< 350 words).
- Review synthesis and chapter transitions in Chapters 1–8 (rendered in green under `\draftmarkuptrue`).
- Verify whether to keep Chapter 5 (Boosting & EBM Inference) or restrict solely to RL/POMP/POMDP chapters.
- Resolve the remaining Chapter 7 camera-ready items (`E3`/`E4`) flagged in [`chapters/ch08-pomdp-control.tex`](./chapters/ch08-pomdp-control.tex).
- When ready for final submission, set `\draftmarkupfalse` in [`macros.tex`](./macros.tex) and recompile.

## Copyright disclosure update (2026-11-27)

- Active research chapters 2–7 now place full citations directly below the chapter title, followed by the existing contribution statements. Citations are rendered with `bibentry` and `plainnat`, using the same records and style as the bibliography.
- Corrected RLJ volume/pages, replaced the actor–critic preprint record with its ICML proceedings record, completed NeurIPS volumes and AISTATS publication details, and updated the particle-filter paper title and author name to arXiv v2. The diffusion paper remains a working paper.
- Set the copyright-page name to Kevin Hao En Tan. The author should verify that this is the full legal name. Copyright title/year and unnumbered placement were already supplied by the Penn template.
- Preserved all substantive chapter text and contribution claims. Removed the two redundant attribution TODOs in chapters 2 and 4. Other draft markup and unresolved research/editorial TODOs remain.
- Before deposit: confirm dissertation committee and Graduate Group Chairperson approval of reused material; obtain any required copyright-holder/coauthor permissions; upload required permission letters to ETD Administrator as administrative documents titled “Permission Letter – Do Not Publish.” No permission or approval is asserted by these edits. Third-party figure/data permissions still require author verification.
- Policy: https://provost.upenn.edu/for-students/graduate-and-professional-education/graduate-degrees/phd-students/dissertation-copyright/

## Bibliography audit (2026-11-27)

- Audited all 238 references cited by the 17 active TeX files against public publication/preprint/software records. Structural scan covers all 703 BibTeX entries: no missing citation keys or duplicate keys. The remaining 465 unused records were not individually externally verified. No duplicate titles occur among the cited references.
- Updated 30 cited records (including version clarifications and proceedings metadata): three unrelated arXiv identifiers (Almudevar; Tan/Huertas/Zhao; Zhao/Dada/Mullins/Gao), author names/order, Karbasi/Larsen venue/pages, Liu/West and He et al. titles, Pineau et al. pages, Ionides et al. article number, published years for Chen/Li and Stocks et al., AISTATS 2026 year for Gao et al., CoRL proceedings year, and the Pypomp 1.0.5 release/citation. Completed the ICML 2024 Psenka et al. proceedings entry.
- The Chan/Del Moral/Jasra entry mixed the three-author 2014 preprint with the two-author 2018 journal article's metadata. Pinned it to arXiv:1411.3800v1 (2014), which contains the cited Theorems 3.3 and 3.5. Kept the existing citation key to avoid changing source references.
- Pinned Kumar et al. to arXiv:2410.08868v1, matching the cited 2024 title; later versions have a different title. Preserved Ni et al.'s valid original 2021 title and pinned arXiv:2110.05038v1. Neither older title is a hallucination.
- Independent review additionally found: Lim et al. IJCAI year/conference name, TRPO author order (official PDF takes precedence over incorrect landing-page metadata), Pipping-Gamón's full surname in the proceedings PDF, malformed accents in Dudík/Rémi/Pierré/Bretó/Szepesvári, and unprotected O(d/T)/CatBoost capitalization. These have been corrected.
- External verification is unavailable for the explicitly unpublished Tan/Huang/Wei diffusion working paper. Retained it as a working paper. Tan/Xu's 2026 POMDP preprint exists; its stated NeurIPS 2026 status remains author-supplied.
- This is a bibliographic and citation-key audit, not an independent verification of all scientific claims or proofs. Reuse permissions and committee approvals still require the author's administrative verification. Administrative notes remain in this uncompiled file, not the dissertation PDF.

## Visual layout audit (2026-11-27)

- Visually reviewed every page of the original 332-page Overleaf PDF and the revised 356-page draft; removed a final one-line page in Chapter 6, producing 355 pages. Reviewed all figures and tables at full-page size, plus full-document page-flow contact sheets. This is a visual/layout review, not a new proof or citation audit.
- Figure 2.1 is stacked vertically at full width. The initial structural redesigns of Tables 2.2 and 3.1 were rejected by the author and reverted on 2026-11-28. Every table now preserves its original rows, columns, merged cells, headings, formulas, citations, and captions. Remaining table changes are size, spacing and wrapping inside the original cells; Tables 2.1, 2.2 and 3.1 use unscaled 10-point text. Tables 5.1 and 5.2 retain the size increase from scriptsize to small, and Table 7.3 wraps the original headings and method names within its original four columns. Do not restructure tables.
- Enlarged plots across Chapters 2–7. Split the crowded diffusion-policy, boosting coverage, and MuJoCo panels across continued figure pages, preserving figure numbers. Reflowed HeartSteps into two rows with a shared legend.
- Split oversized Algorithm A.1 into exploration and planning portions with continued numbering. Wrapped long equations, adjusted float placement, and removed problematic negative caption spacing.
- Local compilation succeeds with no undefined references/citations or oversized floats. Some minor pre-existing or residual horizontal-box warnings remain (under 8 pt).
- Draft green/red markup remains enabled, consistent with the current Overleaf project. Administrative copyright/permission notes remain only in this uncompiled file.


## Conference spacing cleanup (2026-11-28)

- Worked directly on the current Overleaf source after exporting the author’s latest updates. Removed 24 negative `\vspace` commands across six chapter source files, including comments and inactive conference-version branches.
- Preserved positive panel/table spacing, the Penn style file and front matter, all table structures, and all substantive text. Project-wide regex search confirms no negative `\vspace` commands remain.


## Paper comparison and clean markup (2026-11-28, US Eastern)

- Started from a fresh, complete Safari export of the live Overleaf project, including the author's rewritten conclusion and Part II introduction. Those edits are preserved.
- Removed remaining AIGEN wrappers from chapter and appendix text while retaining their contents in black. The author had already removed all TODO calls from these files. Compatibility macros now retain AIGEN text without color and suppress TODO notes. Scientific color annotations are unchanged.
- Corrected the introduction and conclusion to state squared population discount bias O(N^2 (1-alpha)^2), with the theorem's assumptions and model-dependent constants. Included the finite-J particle-error term and H_N(alpha). Corrected the introduction's claim that the particle likelihood is a step function.
- Restored conditional independence and uniform weight conditions in the particle-marginals lemma, the bounded-likelihood condition in the particle-posteriors lemma, and the resampling-weight condition in the general filter-targeting theorem. The first two proofs follow the latest arXiv v2 SI.
- Corrected the Boulevard update and fixed point in the introduction, the dropout CLT centering and accompanying q-factor typo, and specified rescaling in the risk summary. The CLT typos also occur in the published boosting paper.
- Restored the distinction between isolated POMDP diagnostic rates and the slower uniform regret bound. Restored the source paper's HeartSteps qualification and MuJoCo bounded-reward entry. All table rows, columns, layout, and measured values are preserved.
- Latest arXiv versions verified directly from submission histories: 2403.09701v2 (2024-03-18), 2408.04526v1 (2024-08-08), 2505.03710v1 (2025-05-06), 2509.23127v1 (2025-09-27), 2601.18857v2 (2026-03-30), 2407.03085v2 (2026-10-21), 2610.27575v1 (2026-10-20). Compared against available RLJ, NeurIPS 2024/2025, ICML 2025, and AISTATS 2026 proceedings PDFs. No separate NeurIPS 2026 camera-ready PDF was available from the official poster page. The diffusion chapter remains an unpublished working paper.
- Intentional proof deferrals are accepted by the author and are not errors. The existing hybrid full-rank sup-over-policies correction is retained.
- Open version difference: Table 7.3 runtime measurements differ from arXiv v1 (e.g. stabilized training 58.7 vs 15.8 s/1k steps). Retained dissertation measurements pending experiment provenance, rather than substituting a different run's values.
- Local Tectonic build succeeds with no undefined references/citations or oversized floats. Residual small horizontal overflows and PDF annotation warnings remain. Live Overleaf compilation is the final verification target.

## Chapter 5 reference cleanup (2026-11-30)

- Replaced every Chapter 5 reference to a placeholder Appendix D alias with a direct citation and, where verified, the published Fang et al. (2025/2026) appendix, theorem, definition, table, or algorithm number.
- Removed 87 misleading aliases from Appendix D. Kept its real chapter/section labels and added a concise map to the source papers' actual appendices. Full-tree scan finds no remaining references to removed aliases.
- All mathematical spans in Chapter 5 and Appendix D were compared before/after and are unchanged. In particular, Algorithm 5.4's factor 2 was preserved pending author direction. It also occurs in published Algorithm 2 and arXiv v2, but the source prose, theorem c_B=1, and author implementation (leave_one_out => boulevard_scale=1) support no rescaling.
- Verification: source-level alias-reference scan and math-preservation comparison passed. Root will run the combined LaTeX build and visual verification after all chapters' reference edits are ready.


## Direct source references for Chapters 2–3 (2026-11-30)

- Replaced citation-only appendix redirects in the hybrid RL and actor–critic chapters with direct citations to Tan and Xu (2024), Tan, Fan, and Wei (2024), and Tan, Fan, and Wei (2025). Kept genuine local proof and algorithm pointers.
- Replaced false lemma references backed by section-label aliases with verified lemma numbers from the published NeurIPS 2024 and ICML 2025 PDFs. Removed 65 unused placeholder labels and the empty former Part I appendix heading. Updated Appendices A–B descriptions to match their contents, including removing the obsolete Part II/Lin2026 description.
- Corrected the stale latent-bandit chapter transition and the little-o definition. All display-math blocks in these four files are unchanged.
- Validation: repository-wide active-reference scan found no uses of removed labels. Source result numbers verified against the original published PDFs. Combined compilation and visual checks remain to be run after all parallel reference edits are integrated.


## Direct paper references and requested cleanup (2026-11-29, US Eastern)

- Worked from a fresh Safari export, then merged the author's newer removal of the EBM lower-RMSE/tighter-intervals/faster-runtime claim before upload.
- Replaced references to omitted appendix objects and misleading promises of local proofs with direct source-paper citations. Preserved genuine local proof/result links. Removed phantom result labels instead of assigning them to stub sections.
- Added the STOC 2023 Optimistic MLE entry and corrected only POMDP/OMLE uses; preserved legitimate optimistic-natural-policy-gradient citations.
- Corrected the little-o definition, Chapter 2 transition, empty diffusion subsection and conclusion section numbering. Corrected appendix scope descriptions and the Proposition F.18 type reference.
- The factor 2 in EBM Algorithm 5.4 is also in the published paper, but contradicts its no-rescaling prose, c_B=1 theorem and author implementation. Explained to the author; formula remains unchanged pending his decision.
- No figure resizing, no table restructuring, no changes to the dismissed proof/boosting issues. Tan/Huang/Wei remains a working paper. Permission emails have been received.
- Local Tectonic build: no undefined references/citations or BibTeX errors. Live Overleaf build succeeds with 0 errors and the same two pre-existing package warnings. Final PDF checks find no unresolved or exact duplicated references, no bogus section-style theorem numbers, and no remaining active references to removed labels. Visual recheck prompted a samepage wrapper for the short EBM asymptotic-normality theorem to avoid splitting its heading from its equation.

## GitHub sync (2026-11-29, US Eastern)

- Synced the latest live Overleaf source, including the author's removal of the factor 2 from Algorithm 5.4, to hetankevin/dissertation. Earlier notes that the factor remains pending are superseded by this author edit.
- Updated both tracked dissertation PDF filenames from the current Overleaf build (dissertation-14.pdf).
- Preserved repository-only files and figure assets; omitted the temporary layout-update.zip upload archive.
- Reference-cleanup build and all 354 pages were checked previously. Latest source differs from that verified version only in the author's factor-2 removal; latest PDF was checked for corresponding changes before sync.
