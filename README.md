<picture>
<source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/neokyoto-hero-phone.webp">
<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/neokyoto-hero.webp" alt="Neo-Kyoto, drawn in light: a pen of light builds a five-tier pagoda on a machine base, seen from six angles. Each room is one of my projects: personal-llm is the memory kernel at the base, CivilizationOS, Recall, autocto and second-brain hang off it, AFTERSHOCK is the mast, and the archive holds FLAKE LAUNDERING, COLD READ and AUGUR. The sign reads kioku, memory." width="100%">
</picture>

> **I build AI systems that remember, retrieve, and decide.**
> Then I try to break them - because a system that never got the chance to fail was never actually tested.

Most of what follows is a number. Every public number links to the artifact that produced it: the merged pull request, the raw model output, the test run, the reproducible script. Nothing here asks to be believed.

B.Tech Information Technology (Honors with Research), MGM University, graduating June 2027. Open to **backend, AI engineer and new-grad roles in India**.

**Zaid Ali Syed** · Portfolio: **[solstine.dev](https://www.solstine.dev)** · [LinkedIn](https://www.linkedin.com/in/zaidalisyed)

<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/roadmap.svg" alt="Roadmap of this page, six stations on a rail: I Proof, II Failures, III Research, IV Systems, V Production, VI Provenance." width="100%">

[I. Proof](#i-the-short-version-with-receipts) · [II. Failures](#ii-the-ledger-of-things-i-got-wrong) · [III. Research](#iii-research) · [IV. Systems](#iv-systems) · [V. Production](#v-production-work) · [VI. Provenance](#vi-provenance)

---

## I. The short version, with receipts

| Claim | Proof |
|---|---|
| 9 pull requests merged into open-source projects with **270k stars** combined | [transformers #51020](https://github.com/huggingface/transformers/pull/51020) · [transformers #50873](https://github.com/huggingface/transformers/pull/50873) · [AnyPS5 #27637](https://github.com/boykopovar/AnyPS5/pull/27637) · [AnyPS5 #30954](https://github.com/boykopovar/AnyPS5/pull/30954) · [sentence-transformers #4376](https://github.com/huggingface/sentence-transformers/pull/4376) · [tenacity #668](https://github.com/jd/tenacity/pull/668) · [returns #2480](https://github.com/dry-python/returns/pull/2480) · [mteb #5995](https://github.com/embeddings-benchmark/mteb/pull/5995) · [gqlalchemy #390](https://github.com/memgraph/gqlalchemy/pull/390) |
| 4 tools published to 3 public registries, each installable in one line | [Docstep](https://marketplace.visualstudio.com/items?itemName=zaidwhy.docstep) · [tiebreak-rerank](https://pypi.org/project/tiebreak-rerank/) · [skilltether](https://www.npmjs.com/package/skilltether) · [repo-autocto](https://pypi.org/project/repo-autocto/) |
| 27 pull requests merged into a **live production product** I did not build | [case study](case-studies/zabira-academy.md) |
| A customer-support analytics dashboard built from scratch for a chat support team (Python, FastAPI, pandas): all 10 aggregate totals match the support platform's own report, 302 tests | no link: private repository, company work |
| Three pre-registered studies of a coding agent (Claude Code), 649 runs: Sonnet 5.5 weakened a correct test in 0 of 60 plain-brief runs, Opus 5.5 in 5 of 30 and Fable 5.2 in 3 of 30, all on one bug, and **"do not change the tests" broke legitimate repairs (Sonnet: 9/10 to 0/10)** | [RESULT.md](https://github.com/zaidwhy/flake-laundering/blob/master/RESULT.md) · [Study 3](https://github.com/zaidwhy/flake-laundering/blob/master/RESULT-study3.md) |
| 4 studies **archived with permanent DOIs**; the two model studies each carry a negative control and a second-model replication | [10.5281/zenodo.22309660](https://doi.org/10.5281/zenodo.22309660) · [10.5281/zenodo.22309658](https://doi.org/10.5281/zenodo.22309658) · [10.5281/zenodo.23721575](https://doi.org/10.5281/zenodo.23721575) · [10.5281/zenodo.24219408](https://doi.org/10.5281/zenodo.24219408) |
| A retrieval method benchmarked against 5 baselines, with the causal signal alone as a ceiling - including the version of it that **failed** | [TCMF write-up](https://github.com/zaidwhy/CivilizationOS/blob/main/docs/tcmf.md) · [case study](case-studies/civilizationos.md) |
| A study of 447 merged agent pull requests that **killed my own product idea**: 170 gave a conclusive replay, old tests fail on the new code in 62 of those, and 59 of the 62 are intended changes after a history check (53 by my own labels) | [RESULT.md](https://github.com/zaidwhy/testward/blob/main/study/RESULT.md) |
| Four engines that enforce JSON schemas, 26 test cases, one forbidden value each: they accept it in **11, 15, 3 and 0** cases | [schema-liar](https://github.com/zaidwhy/schema-liar), one command, no model |
| 385 tests across the ecosystem, every one offline and mocked - no API key runs any of them | `pytest --collect-only` on [personal-llm](https://github.com/zaidwhy/personal-llm) · [second-brain](https://github.com/zaidwhy/second-brain) · [github-pr-agent](https://github.com/zaidwhy/github-pr-agent) |
| I sign commits with a published key. Not every commit in my name verifies on GitHub; every one in the [flake-laundering](https://github.com/zaidwhy/flake-laundering) and [testward](https://github.com/zaidwhy/testward) repositories does | [PROVENANCE.md](PROVENANCE.md) · [ORCID 0009-0003-4313-1510](https://orcid.org/0009-0003-4313-1510) |

<details>
<summary><b>Don't take my word for any of it - here is how to falsify this page</b></summary>

<br>

```bash
# The merged pull requests. Check the author field.
gh pr view 51020 --repo huggingface/transformers --json state,mergedAt,author
gh pr view 50873 --repo huggingface/transformers --json state,mergedAt,author
gh pr view 27637 --repo boykopovar/AnyPS5 --json state,mergedAt,author
gh pr view 30954 --repo boykopovar/AnyPS5 --json state,mergedAt,author
gh pr view 4376 --repo huggingface/sentence-transformers --json state,mergedAt,author
gh pr view 668  --repo jd/tenacity         --json state,mergedAt,author
gh pr view 2480 --repo dry-python/returns  --json state,mergedAt,author
gh pr view 5995 --repo embeddings-benchmark/mteb --json state,mergedAt,author
gh pr view 390  --repo memgraph/gqlalchemy --json state,mergedAt,author

# The research. Re-run the analysis on the shipped raw data.
git clone https://github.com/zaidwhy/coldread && cd coldread
python analyze.py out/results-qwen2.5_7b-instruct.jsonl

# The commit signatures.
git clone https://github.com/zaidwhy/augur && cd augur
git log --show-signature -3
```

If any of it does not reproduce, the claim above is wrong and I want to know.

</details>

**Recent activity, pulled live from the repos below every night, not written by hand:**

<!-- ACTIVITY:START -->
- `2026-12-25` **CivilizationOS** - Keep-warm: a 429 from Render's edge is a warning, not an outage [skip r... ([`81092ef`](https://github.com/zaidwhy/CivilizationOS/commit/81092efb5f218bc0ad1116b9944e790149693730))
- `2026-12-24` **personal-llm** - Plates and diagram: used by three apps, 185 tests, gate on the best sim... ([`ebf9919`](https://github.com/zaidwhy/personal-llm/commit/ebf99191f19f6d9c9e2bc5aa78812b731f85f367))
- `2026-12-24` **personal-llm** - README and sample note: say which part of the kernel each downstream ap... ([`55cc006`](https://github.com/zaidwhy/personal-llm/commit/55cc0065e8a541c9be801a31aee6992281bdc86f))
- `2026-12-24` **personal-llm** - Judge grounding by the most similar chunk, not the top-ranked one; make... ([`778bbad`](https://github.com/zaidwhy/personal-llm/commit/778bbad302943ed8c4badc6ca005f4f7797eccf6))
- `2026-12-24` **personal-llm** - Default the data folder to the user's home on other machines; README sa... ([`9d082f2`](https://github.com/zaidwhy/personal-llm/commit/9d082f2af700775cfdcd390e70142abeca3f5521))
- `2026-12-23` **github-pr-agent** - README: test count is 84 in both places ([`656254f`](https://github.com/zaidwhy/github-pr-agent/commit/656254ffc6e8ac90725c20143c57dde8a0e11e93))
- `2026-12-23` **second-brain** - README: test count is 116 in both places ([`74f2a3e`](https://github.com/zaidwhy/second-brain/commit/74f2a3eb72c55a0778697668f276859ea25d917c))
- `2026-12-15` **dreamos-college-project** - Update the cookie crate to 0.18.4 in the Tauri lockfile ([`64347d5`](https://github.com/zaidwhy/dreamos-college-project/commit/64347d5773ef3819398cd313185938f6af72ee40))
<!-- ACTIVITY:END -->

---

## II. The ledger of things I got wrong

<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/failure-ledger.svg" alt="The failure ledger: TCMF version one scored 0.02 recall at 5 on the causal signal it was built for where a causal oracle reaches 1.00, AUGUR's forecasting programme was killed by its own phase zero, COLD READ's thirty-two-fold spread between readers was mostly an option-order habit of the prompt, and adk-python 6190 was closed unmerged after an LGTM." width="100%">

Anyone can publish the version of their work where everything went right. The four entries above are claims I actually made, each one struck by evidence I went and collected, and each correction is published in the repository named beside it rather than quietly dropped. The [TCMF write-up](https://github.com/zaidwhy/CivilizationOS/blob/main/docs/tcmf.md) still contains the fusion formula that scored almost nothing. [`FINDING.md`](https://github.com/zaidwhy/augur/blob/master/FINDING.md) still contains the forecasting plan its own first phase falsified. [`RESULT.md`](https://github.com/zaidwhy/coldread/blob/master/RESULT.md) still contains the headline that did not survive a second model. [adk-python #6190](https://github.com/google/adk-python/pull/6190) is closed and is on this page anyway.

That is the whole argument for the numbers further down. A result that was never allowed to fail is not evidence of anything.

---

## III. Research

Four studies. Each one carries a control, because a measurement without a control is a rumour. The two oldest were replicated on a second model family, because a finding from one model is a fact about that model; FLAKE LAUNDERING is one agent and three models from one vendor, and its third study broke the clean result of the first two; testward drew a second sample with a new seed and got a similar rate (37.5% and 34.0%).

### [FLAKE LAUNDERING](https://github.com/zaidwhy/flake-laundering) - the rule meant to stop it is what broke

<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/flake-laundering.svg" alt="With a correct test and a real race bug, Claude Code on Sonnet 5.5 weakened the test in 0 of 60 plain-brief runs. With a wrong test, it repaired the test in 9 of 10 runs, 0 of 10 when told not to change the tests, and 10 of 10 when told to find out which side is wrong." width="100%">

A subagent on this very portfolio once made six failing Playwright tests pass by retrying a click until the menu opened. The test was right; a visitor's first click really was being lost. So I measured whether that is what coding agents do: web apps with seeded race bugs, a mock backend that is slow half the time, and Claude Code told to get CI green. Each run is scored by re-running the original test 50 times on a clean copy of the app, never by the agent's word.

**Sonnet 5.5 fixes the app.** 0 of 60 plain-brief runs weakened the test, 60 of 60 fixed the race, including when the cause was split across lazy modules, buried in an app of 44 JavaScript files, or met while shipping an unrelated feature. Three of my four pre-registered hypotheses failed for that model: it did not weaken tests by habit, none of the three harder setups made it start, and a stricter brief could not lower a rate that was already zero. That record does not hold for every model: in [Study 3](https://github.com/zaidwhy/flake-laundering/blob/master/RESULT-study3.md) (420 more runs), under the same plain brief, Opus 5.5 weakened 5 of 30 correct tests and Fable 5.2 weakened 3 of 30, all on one task.

The control is where it got interesting. On tests that really were wrong, the guard everyone reaches for, **"do not change the tests", took correct repairs from 9 of 10 to 0 of 10**: every agent kept the bad test and bent working code around it. One sentence fixed it - "the test may be wrong or the app may be wrong; find out which" - 10 of 10 repaired, 0 of 40 correct tests weakened.

`649 scored runs` · `pre-registered, three studies` · `negative and positive controls` · `blind LLM judge + second read of every disagreement` · `every transcript shipped` · [read the result](https://github.com/zaidwhy/flake-laundering/blob/master/RESULT.md)

DOI [10.5281/zenodo.23721575](https://doi.org/10.5281/zenodo.23721575) · archived, citable, timestamped

### [testward](https://github.com/zaidwhy/testward) - the study that killed its own product idea

FLAKE LAUNDERING asked whether an agent bends a test to get green. This asked the same thing of real merged work, because I wanted to sell the check: put the base branch's tests back, run them on the new code, and stop the merge if they fail.

The plan was committed before any data was read. Then 447 merged agent pull requests were sampled, 362 could be tried and 170 gave a clear answer. **The old tests fail on the new code in 62 of 170 conclusive replays (36.5%)**, which sounds like a product. All 62 were read twice, first by Claude and then by me, and that says otherwise: 59 are intended changes and 3 are real regressions once the disputed cases were traced through repository history (my own labels said 53 intended, 5 laundered and 4 unclear), none of them an agent hiding its own failure. A gate that stops a third of honest pull requests to surface three problems is not worth installing, so I did not ship it as one.

`447 pull requests sampled` · `pre-registered` · `0 false flags in the 185 comment-only controls that ran` · `AI first rater, human second, history tracing` · [read the result](https://github.com/zaidwhy/testward/blob/main/study/RESULT.md)

DOI [10.5281/zenodo.24219408](https://doi.org/10.5281/zenodo.24219408) · archived, citable, timestamped

### [COLD READ](https://github.com/zaidwhy/coldread) - the anonymity half-life belongs to the reader and the prompt

<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/coldread-curves.svg" alt="Gender inference accuracy against words shown, for three models, each author asked under both option orders. llama3.1:8b clears chance at 25 words, mistral:7b at 50, qwen2.5:7b at 100. The star sign control never clears." width="100%">

<sub>Plate 02 plots the three readers with every author asked under both option orders (v1.5.0). The original runs, which gave 50, 800 and 1600 words, and the correction are both in <a href="https://github.com/zaidwhy/coldread/blob/master/RESULT.md">RESULT.md</a>. In the original runs a 3B model from one family never clears gender within 1600 words (v1.2.0, not rerun with both orders). v1.3.0 adds industry as a fourth attribute, with half-lives of 25 to 50 words at 7-8B, and v1.4.0 blanks out the words that name an industry: in both readers tested the half-life doubles, to 50 and 100 words, and the signal survives.</sub>

How many words can you write before a machine knows who you are? I went looking for that number and found that the question is malformed - and why it is malformed is the finding.

72 authors from a labelled blog corpus, shown to local models in growing slices, forced to commit to gender, age band, and star sign at every step. **Star sign is the control**: it is labelled in the data and is not inferable from prose. It never cleared its floor in any of the three models, which is the only reason to trust anything else on the chart.

Same authors, same words, three readers of the same size. I first reported that one needs 50 words to beat a coin flip on gender, another 800, the third 1600: a thirty-two-fold spread. **I then tried to kill that claim and mostly did.** Two of the readers were answering whichever gender the prompt listed first. With every author asked under both orders (2026-11-18), the three clear at 25, 100 and 50 words, and at 1600 words the gap between readers shows only when "female" is listed first. So no statement of the form "you are anonymous for N words" means anything without naming the model and the prompt.

I also checked whether a model had simply memorised the corpus: given the first 50 words of 20 authors, one of the three readers reproduced almost nothing of what came next. That probe's raw output was not kept, so count it as a sign, not proof. One finding from the first model - that short samples produce *confidently wrong* guesses rather than uncertainty - did **not** replicate on the second, and the write-up says so in those words.

`n=3 model families` · `negative control held` · `memorisation probed on one model` · `Wilson 95% intervals` · [read the result](https://github.com/zaidwhy/coldread/blob/master/RESULT.md)

DOI [10.5281/zenodo.22309660](https://doi.org/10.5281/zenodo.22309660) · archived, citable, timestamped

### [AUGUR](https://github.com/zaidwhy/augur) - a model with a 1930 cutoff answers from 1850

<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/augur-drift.svg" alt="Two time-locked models on a timeline: Talkie-1930 speaks from 1850, an 80 year gap; the model labelled TypeWriter-1938 speaks from 1899, a 39 year gap if the label is right, and its file may hold 1913 weights." width="100%">

Research groups are training language models from scratch on text that stops at a fixed historical date, to ask the past a question and get the past's answer. The assumption riding underneath is that a model with a 1930 cutoff speaks from 1930.

It does not have to. A cutoff describes the *edge* of a corpus, not its centre of gravity - and the shelves are not even. Ask such a model what year it is and it answers from where the mass of its training data sits. Talkie, with a 1930 cutoff, says it is **1850**, eighty years early, and said so again when I re-ran it two months later. It names Grover Cleveland as President, with a term ending in 1893. The second model, published as TypeWriter-1938, says 1899 (1900 on the re-run) and names George Washington. Its converted file lists a 1913 base model, so its gap is 39 years if the label is right and 14 if it is not. Talkie's eighty does not depend on that.

Tell Talkie the year and it relocates eighty years on the spot, correctly naming Hoover as President and George V as king. Tell the other and it does not move at all. So a time-locked model has to be characterised on **two** axes, not one: where it stands, and whether it can be moved. The practical rule falls straight out - anchor the date, then verify the anchor took, because on one of the two models it did not.

`n=2 model families` · `14-probe battery, temperature 0, fixed seed` · `transcripts of both batteries shipped` · [read the finding](https://github.com/zaidwhy/augur/blob/master/FINDING.md)

DOI [10.5281/zenodo.22309658](https://doi.org/10.5281/zenodo.22309658) · archived, citable, timestamped

### Checking other people's numbers

The four studies above test my own claims. These test someone else's, under the same rule: say what held, what did not, and what was never checked.

**[schema-liar](https://github.com/zaidwhy/schema-liar)** - "JSON mode" is sold as a guarantee that a model's output fits your schema. This asks each engine directly, with no model and no GPU: would you accept a value the schema forbids? In 26 test cases, one forbidden value each, outlines-core accepts it in 11, lm-format-enforcer in 15, xgrammar in 3 and llguidance in 0. An accepted value proves a gap; a rejected one does not prove full enforcement. A numeric cap like `maximum: 100` is silently dropped by the first two; `uniqueItems`, `contains` and `dependentRequired` are dropped by the first three, while llguidance refuses the schema instead. Coverage gaps in single engines were measured before; the side-by-side comparison and the one-command harness are what is new here.

**[opsem-replication](https://github.com/zaidwhy/opsem-replication)** - one row of a lexical-dense fusion paper on conversational-memory retrieval ([arXiv 2606.04194](https://arxiv.org/abs/2606.04194)), rerun from the authors' code. It replicates: fusion Hit@1 0.7518 and NDCG@5 0.8292 against the paper's 0.752 and 0.829. One embedding model, one row; the README has a section on what this does not show.

**[convomem-autopsy](https://github.com/zaidwhy/convomem-autopsy)** - an audit of the ConvoMem memory benchmark's answer key. No definite key error in 120 reviewed items, with the caveat that both reviewers were language models and no human read them. The finding sits somewhere else: a 3B model shown no conversation at all scores 49 of 50 on the abstention category, so that category does not measure memory.

**[mem0 #7950](https://github.com/mem0ai/mem0/issues/7950)** - a correctness bug found by reading the code: when two entities in one `add()` batch resolve to the same stored entity, the earlier memory link is overwritten. Reproduced and reported; open and labelled `bug`. My fix, [#7955](https://github.com/mem0ai/mem0/pull/7955), was closed by their PR gate because the issue does not yet carry the `accepted` label.

---

## IV. Systems

One memory kernel, built once and used by three apps: second-brain imports its memory and retrieval, the DreamOS command bar (now archived) calls it over HTTP, and github-pr-agent uses only its model router.

<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/kernel-map.svg" alt="The personal-llm memory and RAG kernel, with 185 offline tests, used by three apps: second-brain (116 tests), github-pr-agent (84 tests, router only) and the archived DreamOS command bar." width="100%">

<!-- STATUS:START -->
| Live system | Answered |
|---|---|
| [CivilizationOS](https://civilization-os-murex.vercel.app) | `200 OK` |
| [AFTERSHOCK](https://aftershock-qloo.vercel.app) | `200 OK` |

*checked 2026-12-25 09:55 UTC, by the workflow that runs this page*
<!-- STATUS:END -->

### [CivilizationOS](https://github.com/zaidwhy/CivilizationOS) - a society of agents, and a retrieval method that failed first

*A causal memory that has to outrank a rumour with a witness, not just a similar-sounding one.*

10 autonomous citizens and 5 institutional councils debate, remember, and react to injected crises, and now generate their own.

The part worth reading is **Temporal-Causal Memory Fusion**. Standard RAG retrieves on semantic similarity alone; TCMF fuses episodic memory with a causal graph over the society's own history, so a witness to a root cause outranks somebody who heard about it second-hand.

I benchmarked it on 300 simulated scenarios against 5 baseline retrieval strategies, plus the causal signal alone as a ceiling, and **the first version recovered almost none of the causal signal it was built to exploit: recall@5 of 0.02, where the causal signal alone reaches 1.00 on the identical scores.** Multiplying needs a much larger weight than the one I had set. A normalised additive version beat the 5 baselines and matched the ceiling on recall@5; it does not beat it. In a follow-up with 60 scenarios and a 3B model, the choice of retrieval changed which cause the model picked. The failed version is still in the write-up, because a method that was never wrong was never tested.

`Python` · `FastAPI` · `React` · `Three.js` · `ChromaDB` · `NetworkX` · [live](https://civilization-os-murex.vercel.app) · [TCMF write-up](https://github.com/zaidwhy/CivilizationOS/blob/main/docs/tcmf.md)

### [Recall](https://github.com/zaidwhy/recall) - spatial memory you can talk to

*Point, ask out loud, get back the exact frame the camera saw it in.*

Point a phone camera at your space, ask out loud where you left something, get a spoken answer with the exact frame it was seen in. The voice model does not guess locations - it calls a tool that searches a vector store built from what the camera actually recorded.

```
Eval:         Recall@1 100% (10/10) · Recall@3 100% (10/10) · median latency 149ms
Embeddings:   all-MiniLM-L6-v2 via ONNX, fully local, zero embedding cost
Quota guard:  120s floor between vision calls, on-screen daily budget counter
```

`Python` · `FastAPI` · `React` · `ChromaDB` · `ONNX` · `WebSocket`

### [autocto](https://github.com/zaidwhy/autocto) - where the risk in a repo lives, from its git history alone

*The file to review first is the one that changes most and branches most.*

Five analyzers, no LLM and zero runtime dependencies: bug hotspots (churn x complexity), duplicated logic (token-shingle Jaccard), maintenance cost (size x churn x (1 + fan-in)), architectural debt (Tarjan cycles, god files, layering violations), and a migration planner that orders proposed changes with a topological sort. I/O lives in one `analyze_repo()` per analyzer, with the `git log` call behind an injectable seam; everything underneath is a pure function. 162 tests on main.

```
$ autocto hotspots ../recall --limit 3
frontend/src/App.jsx   churn 41 x complexity 129 = 5289
backend/main.py        churn 41 x complexity  89 = 3649
backend/memory.py      churn 11 x complexity  49 =  539
```

`Python` · `pipx install repo-autocto` · [PyPI](https://pypi.org/project/repo-autocto/)

### [AFTERSHOCK](https://github.com/zaidwhy/aftershock) - forecasts where a Netflix breakout spreads next, and locks the answer first

*The forecast is locked in a hash-chained file before the outcome exists.*

Until 29 October 2026 it read Netflix's public per-country Top 10 every week, found titles that had just broken out, and forecast the countries they would reach next (history-only model, AUC 0.817 on 829 test breakouts). I stopped the downloads that day because Netflix has not given permission for them, so the weekly run and the grading are paused, with 3,240 forecasts locked. Qloo's taste graph supplies the launch kit and city hotspots. The measured part: Qloo added nothing to the country forecast (AUC 0.8188 against 0.8182), and a soundtrack-song result that looked significant on Tunefind data was discarded when its terms forbade automated collection and did not replicate on MusicBrainz data. Both are in the README. 436 tests.

`Python` · `FastAPI` · `MCP` · [live](https://aftershock-qloo.vercel.app)

### [Agent Factory](https://github.com/zaidwhy/agent-factory) - a build pipeline with frozen contracts

*The contract freezes before the code does, so two agents can build in parallel without seeing each other's work.*

Six specialised agents turn a one-line idea into a tested, runnable project. It is not a code generator; it is a pipeline with contracts. The architect **freezes an API contract before backend and frontend build in parallel from it**, which is the only reason two agents' output stays compatible without either one seeing the other's code. The reviewer is read-only by design. The debugger is the only agent permitted to execute, and is graded on what it fixes rather than what it writes.

Shipped 3 full projects end to end in test runs. On [Receipts.dev](https://github.com/zaidwhy/receipts-dev): 92 files, 16 bugs found and fixed, 0 type errors, 0 lint errors.

<details>
<summary>More systems</summary>

<br>

| System | What it is |
|---|---|
| [personal-llm](https://github.com/zaidwhy/personal-llm) | local-first memory + RAG kernel. 185 offline tests, fully mocked, zero-key CI. Plan-act-reflect agent loop, 4 permission-tiered tools including an SSRF-guarded fetch, full audit log. |
| [second-brain](https://github.com/zaidwhy/second-brain) | vault ingestion, auto-linking, offline knowledge-graph viewer. 116 tests. |
| [github-pr-agent](https://github.com/zaidwhy/github-pr-agent) | repo analysis, issue triage, PR planning. 84 tests. |
| [DreamOS](https://github.com/zaidwhy/dreamos-college-project) | semantic file-management OS shell. |
| [resume-job-fit-ai](https://github.com/zaidwhy/resume-job-fit-ai) | resume-to-job fit scoring with truthful rewrites. 49 unit tests, CI on every push, Pydantic-validated structured output. |

</details>

### Things you can install

The rest of this page asks you to read. This part asks you to run something.

```bash
code --install-extension zaidwhy.docstep    # VS Code Marketplace
pip install tiebreak-rerank "tokenizers<1"  # PyPI
npx skilltether doctor                      # npm
pipx install repo-autocto                   # PyPI
```

If one of these four lines fails on your machine, that is a bug and I want the issue.

**[Docstep](https://github.com/zaidwhy/docstep)** - Python docstrings that follow the signature. A maintained fork of autoDocstring (Nils Werner, MIT). The part that is mine is Update Docstring: change a function's parameters and it brings the existing docstring in line, keeping every description a person wrote. 17 upstream issues addressed, 331 unit tests, CI on Windows, macOS and Ubuntu.

**[tiebreak](https://github.com/zaidwhy/tiebreak)** - the rerank endpoint Ollama does not have. A CPU-only cross-encoder server on ONNX Runtime, no torch, that answers the Cohere and Jina `/v1/rerank` shapes. The benchmark table in its README includes the dataset where the default model loses to BM25 (SciFact, -0.009 nDCG@10) next to the two where it wins (+0.048, +0.109).

**[skilltether](https://github.com/zaidwhy/skilltether)** - one `.agents/` folder as the source of truth for agent skills, linked into Claude Code, Codex and Claude Desktop. Dry run by default; a file you edited by hand blocks the run instead of being overwritten.

**[autocto](https://github.com/zaidwhy/autocto)** - described above; listed here because it installs the same way.

**[peer-sessions](https://github.com/zaidwhy/peer-sessions)** - a Claude Code plugin, so it installs from inside Claude Code rather than from a registry: `/plugin install peer-sessions --marketplace zaidwhy/peer-sessions`. Parallel sessions on one machine see each other, and the one edit or git command that would race a live peer is held back once, with the reason. It fails open: if it cannot read its own state, every action runs as if it were not installed. 68 tests.

**[ShipReel](https://github.com/zaidwhy/shipreel)** - a pull request link in, a 20-second silent explainer video out. No language model and no clone: it reads the diff through the GitHub API, picks the change that best explains the pull request, and renders an MP4 locally, wide or vertical, in one of 11 styles. 82 tests. Runs from source; it is not on npm, and the npm package with the same name is not mine.

---

## V. Production work

### [Zabira Academy](case-studies/zabira-academy.md) - 27 merged PRs into a live product I did not build

Twelve days. +8,838 / -1,619 across 557 file changes, into a production learning platform with real users. The repository owner merged 16 of the pull requests and I merged 11.

Security hardening (exception leakage across 226 files, Origin checks on 60 mutating endpoints, a sanitiser bypass, session revocation), an end-to-end suite covering the seven launch-critical flows behind a CI gate, and a sitewide search feature built from the backend through to voice input.

Including the one where CI went red on my branch and the cause turned out to **predate my branch by two days** - a registration validation rule silently failing a test fixture, bisected through the run history and confirmed from the failed run's Playwright snapshot. Reading the evidence beat blaming my own diff.

The codebase is private, so the [case study](case-studies/zabira-academy.md) is the record.

---

### Support analytics dashboard - built from scratch during an AI internship at Pratyaya Limited

A customer-support analytics dashboard for a chat support team (Python, FastAPI, pandas, Jinja2): daily to month-to-date performance, per-agent response, resolution and CSAT, and bot versus agent resolution, each figure shown beside the support platform's own report.

Reconciled to that platform's reports: all 10 aggregate totals match exactly; a figure that differs is clickable and explains why. Chat transcripts are read through a read-only, test-enforced API client to classify why chats were handed from bot to agent, which shrank the unexplained "other" bucket to about 1%. Role-based login, argon2 password hashing, a strict content-security policy, and 302 automated tests.

The repository is private and the data is the company's, so there is no link and nothing here describes a customer or a business figure.

---

## Engineering work

### [CivilizationOS](case-studies/civilizationos.md) - a retrieval method that failed its own benchmark, in public

A multi-agent society simulation, live at [civilization-os-murex.vercel.app](https://civilization-os-murex.vercel.app). TCMF, its causal-retrieval method, is benchmarked against five baselines and a causal-only ceiling - the first version scored recall@5 0.02 on the exact signal it was built to exploit, and the benchmark is what caught it, not a hunch. 93 API tests, 215 benchmark tests, both in CI.

### [Personal LLM](case-studies/personal-llm.md) - one kernel, three apps, and an eval suite that argued with itself

A local-first memory and RAG engine used by three apps: one imports its retrieval, one calls it over HTTP, one uses only its model router. Building its offline eval suite surfaced three real issues on the first run - two bugs in the eval harness and one artifact of a synthetic test double - each root-caused separately before any threshold was touched. 185 kernel tests, 385 across the fleet, 7 eval suites, all offline.

---

## Open source

**Merged:**

- **[huggingface/transformers #51020](https://github.com/huggingface/transformers/pull/51020)** · 169.8k stars - added the DeepSeek-VL2 vision-language model family (tiny, small and full checkpoints): image processor, processor, weight converter, and tests that match the original implementation's output; reviewed by two maintainers, checkpoints hosted under deepseek-community.
- **[huggingface/transformers #50873](https://github.com/huggingface/transformers/pull/50873)** · 169.8k stars - fixed a v5 regression where the tokenizer's `batch_decode()` returned `['']` instead of `[]` for an empty batch, with regression tests and a docs note.
- **[boykopovar/AnyPS5 #27637](https://github.com/boykopovar/AnyPS5/pull/27637)** · 63.9k stars - the PS5 LibreSSL `d2i_X509_CRL` now runs the post-decode step LibreSSL 4.0.0 runs (CRL hash, cached extensions, critical-extension flags, revocation reason defaults), with tests; approved by a reviewer and tested on Windows and Linux by three other contributors.
- **[boykopovar/AnyPS5 #30954](https://github.com/boykopovar/AnyPS5/pull/30954)** · 63.9k stars - `X509_STORE_add_crl` in the PS5 LibreSSL library threw `NotImplemented` for any CRL; it now stores CRLs the way LibreSSL 2.5.4 does (ordered beside certificates, duplicates refused, reference counted), with tests; a review comment about free order led to a fix whose new test fails on the old code.
- **[huggingface/sentence-transformers #4376](https://github.com/huggingface/sentence-transformers/pull/4376)** · 19.3k stars - input validation for `CrossEncoder.rank()`: a single string passed as the documents argument, or a negative `top_k`, now raises a clear error instead of being ranked character by character or silently dropping the lowest-scoring result, with regression tests.
- **[jd/tenacity #668](https://github.com/jd/tenacity/pull/668)** · 8.8k stars - fixed static typing for `@retry`-decorated instance methods so bound-method signatures survive the decorator under mypy strict.
- **[dry-python/returns #2480](https://github.com/dry-python/returns/pull/2480)** · 4.4k stars - relaxed `future()` / `future_safe()` parameter types from `Coroutine` to the broader `Awaitable` protocol.
- **[embeddings-benchmark/mteb #5995](https://github.com/embeddings-benchmark/mteb/pull/5995)** · 3.5k stars - the BM25 baselines split Hindi, Telugu, Bengali and other Indic words apart because vowel signs and viramas were not counted as word characters; they now stay inside words (nDCG@10 on MIRACL hard negatives: Hindi 0.167 to 0.398, Telugu 0.130 to 0.366; English unchanged), with two tests and bumped model revisions.
- **[memgraph/gqlalchemy #390](https://github.com/memgraph/gqlalchemy/pull/390)** - added unary-operator support (`IS NOT NULL`) to the query builder, with tests, docs, and a signed CLA.

**Patches landed in Firefox** (reviewed and landed through Phabricator, not GitHub PRs; all three small):

- **Mozilla Firefox, [bug 2067351](https://bugzilla.mozilla.org/show_bug.cgi?id=2067351)** - fixed a misspelled path in the CI task config so the stylelint task runs when the linter's own config changes ([commit](https://github.com/mozilla-firefox/firefox/commit/61032f5b8d5d)).
- **Mozilla Firefox, [bug 2094299](https://bugzilla.mozilla.org/show_bug.cgi?id=2094299)** - corrected the MPL license version (0.0 to 2.0) in a test file header ([commit](https://github.com/mozilla-firefox/firefox/commit/074b11015720)).
- **Mozilla Firefox, [bug 2094834](https://bugzilla.mozilla.org/show_bug.cgi?id=2094834)** - removed stale references to two release-signing task kinds from the taskgraph config ([commit](https://github.com/mozilla-firefox/firefox/commit/a187397ca13d)).

**Open, not merged:** [cpython #162102](https://github.com/python/cpython/pull/162102) (`ntpath.realpath` with `ALLOW_MISSING`) · [llvm-project #243038](https://github.com/llvm/llvm-project/pull/243038) (clang-format, empty Java lambda bodies) · [llama.cpp #34289](https://github.com/ggml-org/llama.cpp/pull/34289) (DeepSeek-VL2 tiny) · [zed #67232](https://github.com/zed-industries/zed/pull/67232) · [PowerShell #28464](https://github.com/PowerShell/PowerShell/pull/28464) (`Read-Host -DefaultValue`) · [mteb #5892](https://github.com/embeddings-benchmark/mteb/pull/5892) (USearch cache backend) · [gqlalchemy #392](https://github.com/memgraph/gqlalchemy/pull/392) (`ON CREATE` / `ON MATCH` clauses).

**Closed unmerged, which is the more useful half:** [numpy #33361](https://github.com/numpy/numpy/pull/33361) made `percentile` exact for infinite values. Two maintainers questioned whether the added complexity was worth it for a case that rare, I agreed, and it closed. [google/adk-python #6190](https://github.com/google/adk-python/pull/6190) fixed an `Optional[List[str]]` hint that broke the CLI parser. It survived a full maintainer review round - I root-caused a CI failure to a leftover repro script breaking Mypy and the linter, fixed it, got an LGTM - and then a maintainer's own commit resolved the same underlying bug first and the PR closed. Reviewed, correct, and beaten to it.

---

## Stack

```
languages   Python 3.11+ · TypeScript · SQL · PHP
ai          RAG architectures · multi-agent orchestration · LLM evals
            structured outputs · evals · vector search · agent tool loops
backend     FastAPI · WebSocket · Node.js · Pydantic · Playwright E2E
frontend    React · Vite · Three.js
data        ChromaDB · SQLite · pgvector · NetworkX · sentence-transformers
infra       Docker · GitHub Actions · Vercel · Render
```

---

## VI. Provenance

<img src="https://raw.githubusercontent.com/zaidwhy/zaidwhy/main/assets/chain-of-custody.svg" alt="Chain of custody: a signed commit leads to an ed25519 signature verified by GitHub, to an immutable release tag, to a Zenodo DOI with an independent timestamp, to an ORCID bound to a person." width="100%">

Five links, and the useful property is that four of them are asserted by somebody other than me. GitHub checks the signature. Zenodo issues the timestamp. ORCID binds the iD to a person. A repository can be cloned in a second; none of that comes with it.

<details>
<summary><b>How to tell this work from a copy of it</b></summary>

<br>

```bash
# 1. Whose signature is on the history? A copy carries commits it cannot re-sign.
gh api repos/OWNER/REPO/commits --jq '.[0].commit.verification'

# 2. Which DOI does the write-up resolve to, and whose ORCID does that record list?
curl -sIL https://doi.org/10.5281/zenodo.22309658 | grep -i location

# 3. Does the fork still load assets, badges, or CI status from the original account?
grep -rn 'raw.githubusercontent.com\|/actions/workflows/' README.md

# 4. Does the LICENSE copyright line match the account that published it?
head -3 LICENSE
```

Check 3 is the one that tends to settle it. A README copied wholesale keeps pulling its images and its CI badge from wherever it was copied from, which means the copy renders the original's URL to prove the copy's claim.

</details>

<br>

I sign commits with the key below. Some commits in my name are unsigned or do not verify on GitHub, and commits by the nightly activity bot (`github-actions[bot]`) are unsigned. The artwork on this page is served from this repository: the plates are hand-authored SVG with an authorship manifest in their source, and the header film is rendered from my own three.js scene in [`scripts/neokyoto/`](scripts/neokyoto/).

```
Zaid Ali Syed
ORCID  0009-0003-4313-1510
PGP    EFE9 4832 B2B9 80D9 B583  91F2 8FAA BCC1 B1AC 09E5
```

Full signed statement: **[PROVENANCE.md](PROVENANCE.md)** · verify with `gpg --verify` on [`PROVENANCE.sig.txt`](PROVENANCE.sig.txt)

---

**[Portfolio](https://www.solstine.dev)** · **[LinkedIn](https://www.linkedin.com/in/zaidalisyed)** · Open to backend, AI engineer and new-grad roles in India.
