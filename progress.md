# Progress log

One entry per working session, newest first. Each entry records the date, what was done, what was decided, and what is still open. The build plan and current status live in `CLAUDE.md`; this file is the history.

## Your checklist

Project 3 (remote MCP server), Layer 0:

- [x] 2026-11-21: AWS billing alert confirmed (zero spend budget, Healthy).
- [x] 2026-11-21: Layer 0 committed on `project-3`, CI green, PR #25 merged (`97530e8`).
- [x] 2026-11-21: Layer 1: chose to edit the one test line (`tests/test_corrections.py:264`).
- [ ] Read `walkthroughs/Project3/Layer1_Walkthrough.pdf` when convenient.
- [ ] Layer 1: make the branch (for example `git switch -c project3-layer1`; the uncommitted work moves with it), commit, push, PR, CI green, merge.
- [x] 2026-11-21: Project 3 parallel split kept as proposed.
- [x] 2026-11-21: Layer 2 plan approved; Docker started; Inspector UI test passed (10 LM35 passages).
- [ ] Read `walkthroughs/Project3/Layer2_Walkthrough.pdf`.
- [x] 2026-11-21: Layer 2 committed on `project-3-layer-2`, PR #27 merged (`d60a6d9`), CI green on `main`.
- [x] 2026-11-21: Layer 3 plan approved (Deadline not wired yet; SDK validation text kept); branch `project-3-layer-3` made.
- [ ] Read `walkthroughs/Project3/Layer3_Walkthrough.pdf`.
- [x] 2026-11-21: Layer 3 committed on `project-3-layer-3`, PR #28 merged (`a73695e`), CI green on `main`.
- [x] 2026-11-21: Layer 4 plan approved (single agent; pytest file added on top of the by-hand tests).
- [x] 2026-11-21: Layer 4 `claude mcp add` check passed (Connected; right answer with page citation; removed after).
- [ ] Read `walkthroughs/Project3/Layer4_Walkthrough.pdf`.
- [x] 2026-11-21: Layer 4 committed on `project-3-layer-4`, PR #29 merged (`09467e0`), CI green on `main`.
- [ ] Uninstall the `code-review` and `code-simplifier` plugins (`/plugin`), then restart Claude Code so the `superpowers` setting takes effect.
- [x] 2026-11-21: Layer 5 plan approved (new pool `datasheet-mcp`; `validate_token_resource=False`).
- [x] 2026-11-21: Layer 5 Cognito console work done (plus resource server `mcp-local` for the binding test); real login passed.
- [ ] Read `walkthroughs/Project3/Layer5_Walkthrough.pdf`.
- [x] 2026-11-21: Layer 5 committed on `project-3-layer-5`, PR #30 merged (`8eb7498`).
- [x] 2026-11-21: Layer 6 decisions: fixed windows; 3 per user a minute / 100 a day / 3 reranks a minute; daily place given back when nothing was paid; rerank slot 1 per 20 s (after the review).
- [ ] Read `walkthroughs/Project3/Layer6_Walkthrough.pdf`.
- [x] 2026-11-21: Layer 6 committed, PR #31 merged (`4cbb9b2`).
- [x] 2026-11-21: Layer 7 plan approved (25 s deadline; throttle 5 / 1; new role; ServiceUnavailable readable).
- [ ] Layer 7: make the branch (for example `git switch -c project-3-layer-7`).
- [x] 2026-11-21: Layer 7 console steps done (plus fixes: runtime 3.14, issuer, API ID in the URL and scope, `AURORA_HOST`, the `rds-db:connect` ARN, the throttle command).
- [x] 2026-11-21: Layer 7 deployed tests approved and passed (about $0.002 plus Aurora).
- [ ] Read `walkthroughs/Project3/Layer7_Walkthrough.pdf`.
- [x] Layer 7: commit, push, PR, CI green, merge (PR #32, `7feb1df`).
- [x] 2026-11-22: Layer 8 plan approved (single agent; write-up in README and REPORT; 20 by script + 5 in Claude; teardown scope decided after the demo).
- [x] 2026-11-22: Layer 8b connector added; the LM35 question answered through Claude (35 V, page 4).
- [x] 2026-11-22: start-line zip uploaded; second question asked (ESP32 SRAM, page 26).
- [x] 2026-11-22: `subscriptions=False` zip uploaded and checked (no more 60 s hangs).
- [x] 2026-12-04: Layer 8c plan approved (measure at 1024 MB, then 512 MB; `aud_present` log line kept).
- [x] 2026-12-04: 8c Step 0: Aurora auto-pause delay back to 300 s; branch `project-3-layer-8c`; `build/mcp.zip` uploaded.
- [x] 2026-12-04: 8c measurements approved (about $0.03 plus Aurora) and run; 5 questions asked in claude.ai.
- [x] 2026-12-04: decided: 512 MB, both limits stay 3 a minute, structured result, Aurora budget kept.
- [x] 2026-12-04: `datasheet-mcp` memory back to 512 MB (confirmed by the human; the logs show 512 MB).
- [x] 2026-12-04: Layer 8c PR #35 merged (`3f51ea2`).
- [x] 2026-12-04: decided: no teardown; the MCP server stays deployed, switched off by `MCP_SEARCH_ENABLED`.
- [x] 2026-12-04: Layer 8d branch `project-8-layer-8d` made, `build/mcp.zip` uploaded, `MCP_SEARCH_ENABLED=false` added; off state checked.
- [x] 2026-12-04: Layer 8d PR #36 merged (`ada2e54`). Project 3 complete.
- [ ] Read `walkthroughs/Project3/Layer8_Walkthrough.pdf` (written 2026-12-04, 8 pages).
- [ ] Optional: remove the Cognito pool's test-only parts (the `localhost:8000` resource server, the `localhost:8765` callback).

Project 2 (Cycle 2):

- [x] 2026-10-17: step 2 Aurora test run approved and passed.
- [x] 2026-10-17: step 2 PR merged (#13, `bc7d476`).
- [x] 2026-10-17: Data API parts removed in the console: endpoint disabled, role `rag_data` dropped, secret deleted, `rag-aurora-smoke` trimmed to `rds-db:connect`; the two ARN lines removed from `.env`.
- [x] 2026-10-17: Cycle 2 step 3 plan approved (only `fixed_400_prefix`, only `embedding_cache` copied).
- [x] 2026-10-17: Aurora run of step 3 approved and passed (no Bedrock calls).
- [x] 2026-10-17: one pipeline question on Aurora approved and answered correctly ($0.0023).
- [x] 2026-10-17: step 3 PR merged (#14, `04b54cc`).
- [x] 2026-10-17: Cycle 2 step 4 plan approved (dev user may invoke the function; the function writes to the caches).
- [x] 2026-10-17: Cycle 2 step 4 console work done (concurrency quota 10, so no reserved concurrency).
- [x] 2026-10-17: zip re-uploaded; the deployed tests passed ($0.0026).
- [x] 2026-10-17: zip re-uploaded and the Bedrock timeout variables added; the re-test passed.
- [x] 2026-10-17: step 4 PR merged (#15, `3802ca5`).
- [x] 2026-10-17: Cycle 2 step 5 plan approved (HTTP API; reranker kept and `/api/ask` throttled to 1 per 20 s, burst 3; daily cap of 300 questions counted in Aurora).
- [x] 2026-10-17: step 5 console work done and the deployed tests passed (CORS fixed on the second try).
- [x] 2026-10-17: `API_DAILY_ASK_LIMIT` set back to `300`.
- [x] 2026-10-17: rebuilt zip uploaded (22,686,478 bytes, checked); `documents` 200.
- [x] 2026-10-17: step 5 PR merged (#16, `e0ac474`).
- [x] 2026-10-18: Cycle 2 step 6 plan approved (CloudFront + private S3, `/api/*` through CloudFront, vendor PDF links, uploads by you).
- [x] 2026-10-18: step 0 done: the ST and Toshiba vendor links are the same documents as ours.
- [x] 2026-10-18: step 6 console work done; the free checks through CloudFront passed.
- [x] 2026-10-18: paid ask through CloudFront approved and passed ($0.0003); page tried in a browser, "Open page" works.
- [x] 2026-10-18: rebuilt zip and new `index.html` uploaded and invalidated; Claude checked that CloudFront serves the new page and `/api/documents` answers (17.9 s, Aurora waking).
- [x] 2026-10-18: Toshiba link checked: `#page=5` opened the datasheet in the browser at page 5.
- [x] 2026-10-18: decided option A: the datasheet list is written into the page, so a visit no longer wakes Aurora.
- [x] 2026-10-18: option A `index.html` uploaded (14:55:50 UTC) and invalidated; Claude checked that the page CloudFront serves is byte for byte the local file.
- [x] 2026-10-18: Docker started; the full tests pass (932).
- [x] 2026-10-18: step 6 PR merged (#17, `a811170`).
- [x] 2026-10-18: Cycle 2 step 7 plan approved; the three paid runs approved (about $0.12).
- [x] 2026-10-18: the three step 7 runs done (101 asks, $0.1211).
- [x] 2026-10-18: Aurora's `ServerlessDatabaseCapacity` read for 15:00–17:00 UTC (1.619 ACU-hours).
- [ ] Optional: after a night with no calls, tell Claude so it can run one long-idle cold trial ($0.0003).
- [x] 2026-10-24: step 9b plan approved (review page with Cognito; notes for q08, q24, q33; no feedback on uploads).
- [x] 2026-10-24: step 9b console work done (`datasheet-rag/runs/feedback_setup.md`, steps 1 to 10); the free checks passed.
- [x] 2026-10-24: Docker started; all 1,305 tests ran.
- [x] 2026-10-24: step 9b paid part approved; q08, q24, q33 asked and rated 👎; reviewer login fixed (callback URL, audience); 3 notes written and published.
- [x] 2026-10-24: Discard and the new button rules uploaded (zip 22,777,986 bytes, `review.html`).
- [x] 2026-10-28: chose option 1 (the KB side uses our Titan cosine and the 0.70 line); plan approved, code built.
- [x] 2026-10-28: Docker started; full checks pass (1,314); review 2 of 2 done, 7 of 10 fixed.
- [x] 2026-10-28: zip, `CORRECTION_MIN_SIMILARITY=0.7` and `review.html` uploaded (checked live).
- [x] 2026-10-28: retract fix uploaded, Finish retract clicked, q24 asks approved, note republished, after eval
  approved and run (all 24 passed).
- [x] 2026-10-28: console cleanup of the old notes path.
- [x] 2026-10-28: `CORRECTION_BUCKET` removed from the Lambda.
- [x] 2026-10-28: step 9b PR merged (#23, `c70cd7b`).
- [ ] Read `walkthroughs/Step9b_Walkthrough.pdf` when convenient.
- [x] 2026-10-28: permanent uploads skipped.
- [x] 2026-10-28: step 9c plan approved.
- [x] 2026-10-28: both caps raised to 60 for the 9c runs; Parts B and C run.
- [x] 2026-10-28: the "context" fix zip uploaded and both caps back to 50 (checked).
- [x] 2026-10-28: step 9c PR merged (#24, `6f5852b`).
- [ ] Read `walkthroughs/Step9c_Walkthrough.pdf` when convenient.
- [ ] Optional: delete the branch `cycle-2.9c` (its extra commit `21a8856` is re-applied on `main`).
- [x] 2026-10-28 (done above): choose how the KB side matches notes (`datasheet-rag/runs/feedback_eval.md`, "Decision pending"); then set the 0.70 threshold in the Lambda and run the "after" eval (about $0.07).
- [x] 2026-10-18: step 7 PR merged (#18, `d41d176`).
- [x] 2026-10-23: cost risk decided: fixes 1 to 5 (step 7b in `CLAUDE.md`).
- [x] 2026-10-23: plan reordered: step 8 full KB pipeline with a toggle on the same page, then both tested; step 9 upload, then feedback, on both, then both tested again.
- [x] 2026-10-23: step 7b plan approved (cap 50 a day, off switch as a Lambda variable); code built and reviewed.
- [x] 2026-10-23: step 7b console work done (DynamoDB table with TTL, two inline policies, zip and three Lambda
  variables, `GET /api/documents` deleted, `USAGE_TABLE` in `.env`, page uploaded and invalidated).
- [x] 2026-10-23: Claude's deployed checks for step 7b passed (6 of 6).
- [x] 2026-10-23: step 7b PR merged (#19, `23161dc`).
- [x] 2026-10-23: step 8 plan approved (Managed KB, managed embedder and reranker, default chunking; our `generate()` answers).
- [x] 2026-10-23: step 8a console work done (bucket, Managed KB, Sync, `rag-kb-query`, `KB_ID` in `.env`).
- [x] 2026-10-23: local KB eval approved and run ($0.0588).
- [x] 2026-10-23: step 8d console work done; deployed KB pass approved and run (48 of 49, $0.058).
- [x] 2026-10-24: rebuilt zip uploaded (Claude checked it is live); `KB_DAILY_ASK_LIMIT` raised to 53; q49 asked.
- [x] 2026-10-24: `KB_DAILY_ASK_LIMIT` back to 50 (checked by Claude).
- [x] 2026-10-24: step 8 PR merged (#20, `0bbe078`).
- [x] 2026-10-24: step 8 walkthrough PDF written (`AI-Eng Portfolio\P2 Walkthroughs\Step8_Walkthrough.pdf`); read it when convenient.
- [x] 2026-10-24: refusal-detection fix plan approved and built.
- [x] 2026-10-24: refusal fix deployed (zip, page, invalidation) and merged (#21, `919ac80`).
- [x] 2026-10-24: step 9a plan approved (10 MB, 100 pages, 300 chunks, 5 a day, 24 h; KB `uploads` data source).
- [x] 2026-10-24: step 9a console work in `datasheet-rag/runs/upload_setup.md` done; Claude's free checks passed.
- [x] 2026-10-24: test PDF picked, paid checks approved, both ask caps doubled for the day.
- [x] 2026-10-24: After the upload test: set `API_DAILY_ASK_LIMIT` and `KB_DAILY_ASK_LIMIT` on `datasheet-rag` back to `50`.
- [x] 2026-10-24: Upload the tidied `web\index.html` to the page bucket and invalidate `/index.html`, then tell Claude to check it.
- [ ] Read `walkthroughs/Step9a_Walkthrough.pdf` when convenient.
- [x] 2026-10-24: Step 9a PR: branch, commit, PR, merge.
- [x] 2026-10-23: step 7b walkthrough (in the chat).
- [ ] Walkthrough session 1: Cycle 1 in depth, locally (flow, layers, files, functions, decisions).
- [ ] Walkthrough session 2: Cycle 2 steps 1 to 7 (code, console setup, AWS services).
- [x] 2026-10-22: feedback loop decided: built after the step 8 comparison (Cycle 2 step 9), first on the KB pipeline (9a), then on our pipeline (9b).
- [ ] In the step 9 plan: confirm review by local CLI (recommended) and DynamoDB for feedback (recommended).
- [x] (done) Step 6 console work in `datasheet-rag/runs/frontend_deploy.md`: upload `build\lambda.zip` and click Save, S3 bucket, CloudFront distribution, `/api/*` behavior, clear CORS, `SITE_URL=` in `datasheet-rag\.env`. Then tell Claude.
- [x] Do the step 5 console work in `datasheet-rag/runs/api_gateway.md` (new zip + `API_DAILY_ASK_LIMIT=300`, HTTP API, throttling, CORS, access logs), put `API_URL=` in `datasheet-rag\.env`, then tell Claude.

- [x] 2026-10-14: branch `layer-8b-UI` deleted on GitHub (by the human) and locally (by Claude).
- [ ] First thing: find the test that hung during the pre-commit run (see the end of Session 10b).
- [ ] Optional: check that the README and its screenshot look right on GitHub.
- [ ] Open the PR for the web page redesign and README tidy-up (`web/index.html`, `README.md`, `docs/ui.png`, `progress.md`) and merge it.
- [ ] Start Docker Desktop and run `docker start rag-pg` before any session that uses the pipeline.
- [x] 2026-10-16: PR #12 (Cycle 2 step 1, Aurora smoke test) merged into `main` (`faa47cb`).
- [x] 2026-10-16: Cycle 2 step 1 console work done (cluster, roles, Data API, secret, inline policy `rag-aurora-smoke`, `.env`).
- [x] 2026-10-16 (done): Before Cycle 2 step 1, have ready:
  - which Python versions Lambda supports;
  - access to the AWS console. The dev IAM user can only call Bedrock, so creating Aurora, Lambda, API Gateway and S3 needs another identity, set up by you in the console. Claude never creates credentials.
- [x] 2026-10-14: PR #9 (Layer 8) merged into `main` (`ead7ff3`).
- [x] 2026-10-14: PR #10 (Layer 8b, web UI and README) merged into `main` (`0988c26`); branch `layer-8b-UI` deleted on GitHub.
- [x] 2026-10-14: port fix pushed to `main` (`5adfa43`).
- [x] 2026-10-14: web UI tried locally by the human.

- [x] 2026-10-14: Python 3.13 installed next to 3.14.
- [x] 2026-10-14: Nova Pro price confirmed on the pricing page ($0.80 / $3.20 per 1M tokens).
- [x] 2026-10-14: Layer 7b smoke run and full judge run approved ($0.87 in total).
- [x] 2026-10-14: PR #8 (Layer 7b, RAGAS judge) merged into `main` (`14dd8f1`).

- [ ] Optional spot check of one table page: from `datasheet-rag` with the venv active, run `python scripts\show_parsed.py lm35 4` and compare it with page 4 of the LM35 PDF (this page had a defect that is now fixed).
- [ ] Optional look at the chunks: from `datasheet-rag`, `python scripts\show_chunks.py lm35 6 structure_aware --tables`.
- [x] 2026-10-14: PR #6 (Layer 6, generation and citations) merged into `main` (`b57b216`).
- [x] 2026-10-14: Layer 7a plan approved (split: 7a now, RAGAS as 7b later; Claude drafts the questions, you check; reranker on for all 7 chunking strategies).
- [x] Superseded: the questions were checked by Claude against the rendered PDF pages, at the human's request, and frozen (Layer 7a). The README says so.
- [x] 2026-10-14: Nova Lite price confirmed on the pricing page; Layer 6 smoke run approved and passed 6 of 6.
- [ ] After a restart of the PC, open Docker Desktop and run `docker start rag-pg`.

Needed later:

- [ ] Layer 3: start Docker Desktop and run `docker start rag-pg` (the container does not restart on its own).
- [x] Layer 7a: approve each paid evaluation run after its dry run (done 2026-10-14; $1.31 in total).
- [x] Layer 7b (RAGAS with Nova Pro): done 2026-10-14, $0.87.

Done:

- [x] Four datasheet PDFs gathered.
- [x] AWS account created and Budget alerts set.
- [x] IAM user created and access key saved in `~\.aws\credentials`.
- [x] Database password added to `datasheet-rag\.env`.
- [x] 2026-10-12: the four datasheets confirmed as the final set; first commit pushed to the public repo; Free plan end date confirmed; Budget alerts set up.
- [x] 2026-10-12: PR #1 (Layer 1, hooks, CI workflow) merged into `main`; branch `layer-1-parsing` deleted on GitHub.
- [x] 2026-10-12: the human added themselves to the bypass list of the `main` ruleset, so Claude can push small changes straight to `main`.
- [x] 2026-10-12: table review finished by Claude, 12 of 12 pages: 9 match, 3 have defects.
- [x] 2026-10-13: PR #2 (Layer 2, chunking) merged into `main`; the workflow passed on the PR and on the merge; both layer branches deleted on GitHub.
- [x] 2026-10-13: parallel builds kept for Layers 4 and 7.
- [x] 2026-10-13: PR #3 (Layer 3, embeddings and storage) merged into `main`; the branch deleted locally and on GitHub.
- [x] 2026-10-13: PR #4 (Layer 4, retrieval) merged into `main`; the branch deleted locally and on GitHub.
- [x] 2026-10-12: administrator access removed from the dev IAM user; it now has an inline Bedrock-only policy (InvokeModel on the four project models, Rerank, ListFoundationModels). Titan still embeds; IAM and S3 calls return AccessDenied.

## What is left

Full detail for every item is in `CLAUDE.md`. A layer is finished only when its test passes.

Start of next session:

1. Cycle 2 steps 1 and 2 are done (PR #12, PR #13), and the Data API parts are removed. Step 3 (load the data into Aurora) starts only when the human says so, in plan mode. `db.connect()` reaches Aurora with `DB_TARGET=aurora`; the vectors can be copied from the local `embedding_cache`, so no new Titan calls are needed.
2. Read "Open for Cycle 2" in `datasheet-rag/runs/cycle1_summary.md` first. It covers:
   - the reranker's limit of 3 calls a minute for a public demo (throttle, or serve without it: R@5 0.953, MRR 0.834);
   - the caches that need write access;
   - the Lambda Python version.
3. The web page (`datasheet-rag/web/index.html`) and the API (`rag/api.py`, no HTTP) already exist. Cycle 2 step 6 hosts the same page from S3, and the Lambda handler can call `api.ask`.
4. Check on GitHub that the workflow passed for the push of `5adfa43`.

Carried over from Layer 0:

- [x] Titan V2 price verified on 2026-10-13: $0.02 per 1M input tokens, the same as the value already in `rag/config.py`.

Cycle 1 (local pipeline and evaluation):

- [x] Layer 0: setup and guardrails.
- [x] Layer 1: PDF parsing. `tests/test_parse.py` passes (46 tests) and the manual table review is done: 12 of 12 pages match after the two defects found in it were fixed.
- [x] Layer 2: chunking. Built and reviewed on 2026-10-13; `tests/test_chunk.py` passes (283 tests) and `runs/chunk_counts.csv` is written. PR #2 merged the same day.
- [x] Layer 3: embeddings and storage. Built, loaded and reviewed on 2026-10-13: row counts match Layer 2 (5,501), `vector_dims` is 1024, a re-run changes nothing and costs nothing. PR #3 merged the same day.
- [x] Layer 4: retrieval. Built and reviewed on 2026-10-13; `tests/test_search.py` passes (168 tests), `EXPLAIN` shows `<=>` in the sort, and the by-eye review of five questions is in `runs/search_review.md`. PR #4 merged the same day.
- [x] Layer 5: reranking. Built and reviewed on 2026-10-13; `tests/test_rerank.py` passes (32 tests), the two-chunk test passed on the real model, and the five-question review is in `runs/rerank_review.md`. PR #5 merged the same day.
- [x] Layer 6: generation and citations. Built and reviewed on 2026-10-14; `tests/test_generate.py` passes (39 tests), and the smoke run of 3 answerable and 3 unanswerable questions passed 6 of 6 (`runs/generation_smoke.md`). PR #6 merged the same day.
- [x] Layer 7: evaluation. 7a merged as PR #7, 7b (RAGAS) as PR #8 on 2026-10-14. Hand-built `data/questions.jsonl` (about 40 questions), `metrics.py`, `run_eval.py` with a dry run that prints call count and cost, the strategy comparisons, and RAGAS on the best 3 or 4 strategies. Verify the Nova Pro price before any RAGAS run.
- [x] Layer 8: wrap-up. Built on 2026-10-14: `fixed_400_prefix`, hybrid, reranker, k 10 frozen in `rag/config.py`; `runs/cycle1_summary.md` written; `python -m rag.pipeline` answered three real questions with the right pages, refused a no-answer one, and answered a new one. PR #9 merged.
- [x] Layer 8b: local web UI (`python -m rag.server`) and the recruiter README. PR #10 merged on 2026-10-14; port fix `5adfa43`.

Cycle 2 (deploy, UI, report):

- [x] 1. Aurora smoke test. Passed on 2026-10-16 (`runs/aurora_smoke.md`), PR #12 merged.
- [x] 2. Data access layer: direct IAM-token connection (no Data API); the Layer 3 and 4 database tests pass on Aurora. PR #13 merged.
- [x] 3. Load chunks and vectors into Aurora. Done on 2026-10-17 (`runs/aurora_load.md`); PR #14 merged.
- [x] 4. Lambda. Done on 2026-10-17 (`runs/lambda_deploy.md`); PR #15 merged.
- [x] 5. API Gateway. Done on 2026-10-17 (`runs/api_gateway.md`); PR #16 merged.
- [x] 6. Frontend. Done on 2026-10-18 (`runs/frontend_deploy.md`): CloudFront + private S3, `/api/*` through CloudFront, vendor PDF links; PR #17 merged.
- [x] 7. Deployed evaluation. Done on 2026-10-18 (`runs/deployed_eval.md`); PR #18 merged.
- [x] 7b. Close the Aurora cost risk. Done on 2026-10-23 (`runs/cost_fix.md`); PR #19 merged.
- [x] 8. Knowledge Base pipeline behind the same page (toggle), both tested on the 49. Done on 2026-10-24; PR #20 merged.
- [x] 9a. PDF upload on both pipelines. Done on 2026-10-24; PR #22 merged.
- [x] 9b. Feedback loop on both pipelines. Done on 2026-10-28; PR #23 merged.
- [x] 9c. Both pipelines tested again. Done on 2026-10-28; PR #24 merged.
- [x] 10. Evaluation report and README. Done on 2026-11-01; no demo GIF (the human's choice), the README shows a
  fresh screenshot of the live site instead.
- [x] 10b. Before the LinkedIn post: `API_DAILY_ASK_LIMIT` 150 and `KB_DAILY_ASK_LIMIT` 300 in the Lambda (checked
  2026-11-10), `/api/ask` throttle rate 0.5, burst 10 (set by the human; the dev user cannot read API Gateway).
- [x] 10c. 2026-12-04: both caps back to 50 (read back by Claude) and the `/api/ask` throttle back to rate 0.05,
  burst 3 (set and checked by the human; the dev user cannot read API Gateway).
- [x] 2026-11-22 (demo): Aurora load of the eight AWS guides said yes and done; certificate PDF removed.
- [x] 2026-11-22 (demo): new `build/mcp.zip` uploaded, `SEARCH_SOURCES=curated,guide` set, tested in claude.ai; PR #34 merged (`b1bf291`).
- [x] 2026-11-22 (demo): Aurora auto-pause delay set to 7200 s (min capacity still 0 ACU); the "memory 1024 MB" change went to ephemeral storage (found 2026-12-04).
- [x] 2026-12-04: Aurora auto-pause delay back to 300 s; memory decided in 8c: 512 MB.
- [ ] 11. Teardown checklist (including the Knowledge Base and feedback-loop resources), then confirm in Billing that spend has stopped. Wait until the LinkedIn traffic is over.

## 2026-12-04 — Session 42: Project 3 Layer 8d (write-up, on/off switch)

- The human merged PR #35 (8c) and decided: no teardown; the MCP server stays deployed, off by default, and a Lambda environment variable turns it on for demos. Plan approved (single agent): the switch, then README and REPORT, then the walkthrough PDF as its own step.
- NEW `MCP_SEARCH_ENABLED` (`mcp_handler.read_switch`): `true` on, `false` or not set off, other values refused. NEW `Deps.enabled`, `tools.require_on` (first check in the tool wrapper and in `run_search`, logged at INFO), `SWITCHED_OFF` text; `search_enabled` on the end log line; `switched_off` outcome in `mcp_measure.py`. One test changed: `test_real_deps_get_the_deadline` returned a number from its fake `real_deps`; it now returns a `Deps`, because the setup copies it with the switch set.
- Reviews: `pr-test-analyzer` and `silent-failure-hunter` (with limits on, the user lookup ran before the switch, so a token without `sub` got the wrong text; the off refusal left no log line of its own; the error showed the value after lower-casing), built-in `/code-review` (important: `runs/mcp_deploy.md` did not list the setting, so a redeploy without it would switch the search off unnoticed; nits: a 160-character docstring line, the docstring about a typo, the measure outcome, the Differences log). All fixed. Checks: 1,568 passed; ruff and secrets ok. Review recorded (1 of 2).
- Write-up: Project 3 in `README.md` and a "Remote MCP Server" chapter in `REPORT.md`; NEW `datasheet-rag/runs/mcp_switch.md`; demo script in `walkthroughs/Project3/` (gitignored). `build/mcp.zip` rebuilt (32,563,003 bytes).
- The human made the branch (`project-8-layer-8d`), uploaded the zip, added `MCP_SEARCH_ENABLED=false` and set memory to 512 MB. Off check (free, 22:50 UTC): no token and garbage token 401, metadata 200, a search with a real token got the `SWITCHED_OFF` text in 0.3 s (Lambda 167 ms, no Aurora connect); the log has `search refused: switched off`, `search_enabled: false` and `Memory Size: 512 MB` on every line.
- Walkthrough written: `walkthroughs/Project3/Layer8_Walkthrough.pdf` (8 pages; HTML printed with headless Edge, as before): terms, the connector, the subscriptions hang, the measurement script and its two problems, results, limits and login tests, `aud`, the switch, issues, decisions, what stays.
- The human merged PR #36 (`ada2e54`).
- Project 2 step 10c done: the human set `API_DAILY_ASK_LIMIT` and `KB_DAILY_ASK_LIMIT` on `datasheet-rag` to 50 (read back with boto3: 50 / 50, `DEMO_ENABLED` true) and the `POST /api/ask` throttle to rate 0.05, burst 3 (checked by the human in the console).
- Open: Project 2 step 11 (teardown) is on hold: everything stays deployed, the MCP search off by default. Optional: remove the Cognito pool's test-only parts (`localhost:8000` resource server, `localhost:8765` callback).

## 2026-12-04 — Session 41: Project 3 Layer 8c (measure)

- `progress.md` (the 2026-11-22 demo follow-up) committed and pushed to `main` with the human's yes (`c708e22`, tests skipped, secret scan by hand).
- Plan approved (single agent): measure at 1024 MB (warm, limits, cold twice), then 512 MB (warm, cold), deployed login tests, 5 questions in claude.ai, `runs/mcp_measure.md`.
- Problem found while planning: `mcp_measure.py estimate` would have counted the wrong rerank calls. What: it searches Aurora from this PC, where `SEARCH_SOURCES` is the default `curated`, but the MCP Lambda searches `curated,guide`, so its candidates (and their paid reranks) differ. Fix: the script sets `SEARCH_SOURCES=curated,guide` before `rag.config` loads (only when run as a script), and `estimate` stops if `config` or the SQL built by `rag.db` names other sources.
- `mcp_login.py`: a garbage token must get 401 with `resource_metadata` (local and deployed); with `--deployed` it waits 4 s before the limit loop so the gateway throttle (burst 5, rate 1/s) cannot give a 429 instead of the limit text (review finding).
- `mcp_handler.py`: the end line of a 200 logs `token_aud_present` (only the bool; the token is read without checking it, so refused calls log null; any whitespace after `Bearer`). It settles whether Claude sends `resource=`.
- Review: built-in `/code-review` (1 important: the throttle wait above; 4 nits, 3 fixed; not fixed: `DEPLOYED_SOURCES` is a copy of the Lambda setting, a comment says to change both) and `pr-test-analyzer` (a subprocess test that running the script really sets the sources; the refusal test fails if Aurora is reached). Problem during the fixes: an empty `Authorization` header raised `ValueError` in the new split (one padding value for two names); fixed by padding with two. Checks: 1,547 passed; ruff and secrets ok. Review recorded (1 of 2 for this branch).
- `build/mcp.zip` rebuilt (32,561,985 bytes). The human set the Aurora pause delay to 300 s (the console shows it as hh:mm:ss: 02:00:00 was 2 hours, 00:05:00 is 300 s), made the branch and uploaded the zip.
- `estimate`: 0 questions to embed, 12 rerank calls not cached (the guides changed the candidates), about $0.024. The human said yes to all runs (about $0.03 plus Aurora).
- Problem: the CloudWatch `REPORT` lines said `Memory Size: 512`, though the 2026-11-22 log said 1024 MB. What: the 1024 MB had been typed into Ephemeral storage (the `/tmp` disk), next to Memory. Why it matters: memory sets the CPU share; the disk is unused by this code. Fix: the human set storage back to 512 MB and memory to 1024 MB for the comparison; the order became 512 MB first, then 1024 MB.
- Results (`datasheet-rag/runs/mcp_measure.md`): warm 20/20 at both sizes, 18/18 right page, round trip median 0.69 s (512) and 0.55 s (1024), Lambda median 433 and 319 ms, cold start 3.25 and 3.24 s; `limits` 4th refused; cold (1024 MB, Aurora paused) 23.5 s readable `not_ready`, retry 2.8 s; deployed login all PASS, garbage and wrong-scope tokens 401; claude.ai 5 of 5 right value and page, 6 tool calls all 200, one shared rerank-slot refusal during the comparison question (Claude still answered); every Claude token has `aud`, so Claude sends `resource=`.
- The human asked whether the limit of 3 can be raised: the per-user one can (Lambda variable `MCP_USER_PER_MINUTE`), but it was never reached; the one hit was the shared rerank slot, which follows the account's Bedrock quota for Cohere Rerank. Decided by the human: leave both; keep 512 MB; structured result and the Aurora budget kept.
- `CLAUDE.md` updated: Differences log (3 Layer 8c entries), Status log, Open decisions settled (memory, structured result, Aurora budget, limits), Unverified items settled (Claude sends `resource=`; Lambda cold start 3.2 s).
- Open: the human sets memory back to 512 MB; commit and PR of the 8c branch; then 8d (README, REPORT, demo script) and 8e (teardown).

## 2026-11-22 — Session 40: eight AWS guides added to the MCP search (for the in-person demo)

- Not a layer: the human asked for eight AWS Prescriptive Guidance PDFs to be searchable in claude.ai, permanently, for an in-person demo later today. An "attach a file" MCP tool was ruled out (a tool takes small text arguments, not the PDF; ingesting takes minutes, past the 25 s deadline; uploads are `source='upload'`, kept 24 h and hidden from curated search). The website upload was ruled out for the same 24 h reason.
- Git: the human renamed the repo to `RAG-MCP-on-AWS`; PR #33 (Layer 8a and 8b) was still open, only the local `origin` pointed at the old name (now set to the new URL). PR #33 merged by the human. New branch `add-aws-docs` from `main`.
- `AI Fluency Framework and Foundation.pdf` (a one-page certificate with the human's name) left out; asked the human to move it out of `data/pdfs`.
- Parsed the eight (402 pages, no image-only pages, no unmapped glyphs; text checked on one page). `rag/config.py`: eight `DOCUMENTS` entries (part "AWS ...", revision = newest document-history date, `url: None`) and NEW `DATASHEET_DOCUMENTS` (the original four). `datasheet_mcp/tools.py`: `DatasheetName` and `SEARCH_DESCRIPTION`; `server.py`: `INSTRUCTIONS`, field text "document".
- Five tests now check the original four, not all twelve (Project 2 test change): `test_parse.py` and `test_chunk.py` real-data cases (they expect datasheet tables), `test_page.py` (the website lists the four; it is not redeployed), `test_mcp_measure.py` (the 20 questions); `test_mcp_tool.py` expects the twelve names. Checks: 1,521 passed, 212 skipped (fewer real-data cases); ruff clean.
- Estimate (offline, no database): 605 chunks with `fixed_400_prefix`, about 165,000 tokens, about $0.003 for Titan. The human removed the certificate PDF (checked) and said yes. Aurora dry run $0.0032; real load 605 chunks embedded, $0.0024 (cost log rows written).
- Review (built-in `/code-review`, recorded): important: as stored (`source='curated'`), the guides would reach the live Project 2 site's "All datasheets" search and its evaluations, because both Lambdas share Aurora; also `kb_prepare.py` would add them to the KB. Fixed with the human's yes: guides stored as `source='guide'`; `db._DOCUMENT_FILTER` reads `config.SEARCH_SOURCES` (env `SEARCH_SOURCES`, default `curated`, `upload` refused); `upsert_document(..., source)`; `load_document` passes it; `kb_prepare.py` uses `DATASHEET_DOCUMENTS` (now built from `DOCUMENTS` and checked to be 4). Nits fixed: multi-tenant revision `""` (not "undated"), schema texts say "document". NEW `tests/test_search_sources.py` (9). Checks: 1,530 passed; ruff and secrets ok. Not fixed (nit): Project 2's `api`/`corrections`/`review` accept the guide names locally (deployed Project 2 Lambda runs old code).
- Re-run of the load ($0, 0 embedded) set the 8 to `guide`. Checked on Aurora: 4 curated, 8 guide; with `SEARCH_SOURCES` default an MCP question gets 0 guide passages in the top 10 (the live site is protected); with `curated,guide` it gets 10 from the frameworks guide, and an LM35 question still gets LM35 passages.
- `build/mcp.zip` rebuilt (32,561,453 bytes). For the human: upload it to `datasheet-mcp`, add the Lambda variable `SEARCH_SOURCES=curated,guide`, reconnect or refresh the connector, test in claude.ai. Do not upload the rebuilt `lambda.zip`/`ingest.zip`. `CLAUDE.md` Differences log entry added.
- The human uploaded the zip, set `SEARCH_SOURCES`, and tested in claude.ai: the vector database question got `DB_NOT_READY` first (Aurora paused), Claude's retry returned 10 reranked passages and a cited answer (pp. 4, 7, 15 to 17, 23). PR #34 merged (`b1bf291`).
- Speed for the demo (AWS docs read 2026-11-22: Aurora user guide auto-pause page: delay 300 to 86,400 s, needs min 0 ACU, resume about 15 s, 30 s or more after 24 h paused; Aurora pricing page: $0.12 per ACU-hour, Standard, us-east-1): the human set the auto-pause delay to 7200 s and the `datasheet-mcp` memory to 1024 MB. Both are temporary: delay back to 300 s after the demo; 1024 MB is measured in 8c. Advised: a wake-up question 2 to 5 minutes before the demo.

## 2026-11-22 — Session 39: Project 3 Layer 8 (connect, measure, publish), part 8a

- Plan approved (single agent). Decisions by the human: the Project 3 write-up goes in new sections of `README.md` and `REPORT.md`; 20 questions by script plus 5 asked in claude.ai; the teardown scope (Project 3 only, or both projects) is decided after the demo.
- Docs checked (2026-11-22): claude.com connector pages (add-unlisted, building/authentication): three OAuth client options (Claude's published identity needs `client_id_metadata_document_supported` and `none` auth; "Register automatically" needs DCR; "Use your own OAuth client" with a blank secret is a public client); callback `https://claude.ai/api/mcp/auth_callback`; RFC 8414 or OIDC discovery both accepted; scopes from `scopes_supported`; `resource=` not mentioned; Request headers beta and limited. AWS Cognito DCR page: DCR exists on Essentials/Plus with managed login, open registration needs no token (not turned on). Live discovery of our pool: `openid-configuration` 200 (S256, auth methods `client_secret_basic`/`client_secret_post`, no `registration_endpoint`), `oauth-authorization-server` 400. So the connector uses "Use your own OAuth client" with the existing public client.
- `mcp_handler.request_summary`: an `initialize` request also logs `init_protocol_version`, `client_name`, `client_version` (cut to 100 characters). NEW `scripts/mcp_measure.py` (`estimate`, `warm`, `limits`, `cold`; the deployed scope is built from `MCP_API_URL`, because `MCP_SCOPE` in `.env` is the local server's; rows written to `runs/mcp_measure.csv` as they come; cost printed and a yes asked first). NEW `tests/test_mcp_measure.py`; handler tests added. NEW console guide `datasheet-rag/runs/mcp_connect.md`.
- Review: built-in `/code-review` (2 important, 5 nits, all fixed: `estimate` now connects to Aurora with `target="aurora"` (setting the variable after `config` loaded had no effect); rows saved per call; a yes before paid calls; outcome names for every readable error, matched on the server's own texts; a wake-up call before the warm list; CSV header check; 4 s window margin) and `pr-test-analyzer` (real error texts in the tests, the printed log line, no extra params logged, scope check). Review recorded (1 of 2).
- Checks: secrets ok, ruff ok, 1,717 passed. `build/mcp.zip` rebuilt (32,559,649 bytes). Next: the human uploads it and does the connector steps (8b).
- 8b, first connection (the human: zip uploaded, connector added with "Use your own OAuth client", no secret; the LM35 question answered 35 V, page 4). Lambda log (05:28 to 05:34 UTC): the connector's check before login sends `initialize` with protocol 2025-11-25 (client "Anthropic 1.0.0", user agent `python-httpx`), gets 401 and the metadata; after login every request uses the 2026-07-28 style (`server/discover`, `tools/list`, `prompts/list`, `resources/list`, `tools/call`; user agent `Claude-User`). No `Origin` header on any request. First search: Aurora paused, connect stopped at 19 s, readable `DB_NOT_READY` after 20.2 s; Claude retried by itself and got 200 in 5.0 s (one paid rerank, $0.002).
- Problem: one request (05:32:59) ran to the 60 s Lambda timeout and printed no log line, because the line was printed only when a call ends. Its method is unknown (a guess: a long-lived stream request). The human approved step 1: `lambda_handler` now prints a start line (request id, MCP headers, `Accept`) before the app runs, and the end line carries the same request id. 3 tests added. Checks: 1,723 passed. `build/mcp.zip` rebuilt (32,559,837 bytes); the human uploads it, and the next hang names its method. Step 2 (refuse that request quickly, or lower the Lambda timeout to about 35 s) is decided after.
- Second question in claude.ai (ESP32 SRAM: 520 KB, page 26; again `DB_NOT_READY` first, Claude's retry 200 in 1.7 s). The start lines named the hang: `subscriptions/listen` (2026-07-28: a stream for list-change notices). Claude opens one about every 30 s while a chat is open (the gateway cuts it at 30 s); each held a Lambda to its 60 s timeout (5 seen). Why: the SDK serves it by default and `server/discover` advertised `listChanged`. Fix approved by the human: `MCPServer(..., subscriptions=False)` in `build_server` (mcp 2.3.0 `mcpserver/server.py:184,229`, `lowlevel/server.py:597`): not served (-32601 at once) and `listChanged` false. 2 tests in `tests/test_mcp_app.py`. Checks: 1,725 passed. `build/mcp.zip` rebuilt (32,559,989 bytes) for the human to upload.
- Fix checked (the human uploaded it; new code from 05:50:16 UTC): no `subscriptions/listen` in 2.5 minutes of an open chat, and no refused-retry loop (the last listen, 05:50:00, was on an old instance and timed out at 05:51:00). 6 searches 200: 2.0 s (new question, embed and rerank), then 0.7 to 1.2 s warm. Speed options explained to the human (proposals): Aurora pause delay raised only for the demo and measurements, a wake-up search first, Lambda 1024 MB measured in 8c; budget rebalance and import trimming left; provisioned concurrency and no reranker rejected.
- Session ended by the human. `CLAUDE.md` updated (Differences log: 3 Layer 8 entries; Status log; protocol version, Origin and Cognito login settled; speed options added to Open decisions). Next session: decide the speed options, then 8c (estimate with the cost printed and a yes, warm, limits, cold, 5 questions in claude.ai, deployed login tests, `runs/mcp_measure.md`), then 8d and 8e. Not committed: the Layer 8 files wait for the human's branch and PR at the end of the layer.

## 2026-11-21 — Session 38: Project 3 Layer 7 (deploy), code part

- Plan approved (single agent). Decisions by the human: deadline 25 s (not 28: a cold start runs before the tool); gateway throttle burst 5, rate 1/s on both new routes; new IAM role `datasheet-mcp-lambda`; Bedrock `ServiceUnavailableException` becomes the readable retry error.
- NEW `mcp_handler.py` (Mangum 0.22.0, app built per call, setup once per instance; refuses login off and an `MCP_PUBLIC_URL` that is not `https://<lower-case host>/mcp`; one JSON log line per call with the MCP headers, `origin_present`, user agent, JSON-RPC method; no token or query). NEW `Budget` in `datasheet_mcp/budget.py`; `tools.run_search` checks the deadline before the connect, the question embed and the paid rerank (every page, slot counter time included); readable errors for a database that does not answer, a database setup fault, Bedrock unreachable (place back) and a Bedrock answer cut short (place kept). NEW `limits.QuickCounter` (DynamoDB client with 0.5 s / 1.5 s timeouts and no retry; `rag/usage.py` unchanged). `server.real_budget` reads the worst cases from the settings and refuses settings that do not fit in 25 s. `JWKS_TIMEOUT_S` 5 to 2.
- `scripts/build_lambda.py`: third zip `build/mcp.zip` (32.6 MB zipped, 74.8 MB unzipped, 38 packages). Problem 1: `pinned()` passed `# comment` text to pip (the Project 3 lines have comments); fixed. Problem 2: pip asked for `pywin32` for the Linux zip, because `--platform` does not change how markers like `sys_platform == "win32"` are judged; fixed with `linux_closure` (the exact `.venv` versions, Linux markers, `--no-deps`). `mangum==0.22.0` pinned (requirements and CI).
- Problem 3 (found in review 2's follow-up): botocore's `max_attempts` counts retries, so Project 2's `BEDROCK_MAX_ATTEMPTS=2` is 3 tries. The MCP Lambda sets 0 (one try); `real_budget` counts `+ 1`.
- Docker run of the unpacked zip in `public.ecr.aws/lambda/python:3.14` (free, placeholder settings): 401 with `resource_metadata`, metadata 200, repeated calls fine; without the time settings the function refuses ("cannot fit in the 25.0 s budget"). A wrong Host without a token gets 401, not 421 (the SDK checks the token first). Init took 10.2 s in Docker (files read through a Windows bind mount); the real cold start is measured on Lambda.
- Tests: NEW `tests/test_mcp_handler.py`, `tests/test_build_lambda.py`, deadline and timeout tests in `tests/test_mcp_limits.py`. Checks: secrets ok, ruff ok, 1,683 passed.
- Review: built-in `/code-review` twice (2 of 2 recorded), `silent-failure-hunter`, `pr-test-analyzer`. Fixes listed in the `CLAUDE.md` Differences log. Kept: the search SQL after the connect has no timeout (needs SQL in `rag/db.py`); a refused rerank after a paid embed still gives the daily place back.
- Console work started by the human. Problem: the guide's `update-stage` example named `GET /api/documents` (removed in Project 2 step 7b), so AWS refused the whole command (`NotFoundException`, nothing changed); the example would also have reset `POST /api/ask` to 3 / 0.05, while it is at 10 / 0.5 until step 10c. Guide fixed: copy the routes from `get-stage` as they are, then add the two new ones.
- Console fixes found by the free checks and the console Test: invoke permission was in place; the runtime was Python 3.15 (the cp314 `pydantic_core` would not load: `cannot import name 'ArgsKwargs'`), set to 3.14; `MCP_COGNITO_ISSUER` was not a full https URL; `MCP_PUBLIC_URL`/`MCP_SCOPE` used the account ID instead of the API ID `m6xvt7cua7`. After those: no token 401 with the right `resource_metadata`, metadata 200, `GET /mcp` 404, cold start about 3.2 s init (4.1 s round trip).
- Deployed test 1, first run: the real login and the token check passed; the search got the readable database error in 1.0 s because `AURORA_HOST` was the cluster name `datasheet-rag` (`failed to resolve host`). Code fix: psycopg 3's "failed to resolve host" added to `SETUP_FAULTS` (it was reported as "did not answer"); test added; `mcp.zip` rebuilt (32,559,304 bytes). The human fixed `AURORA_HOST` and uploaded the zip. Next problem: `PAM authentication failed for user "rag_app"` (twice, the second time with Aurora awake), so the role's `rds-db:connect` ARN was wrong; the human copied the working ARN from `datasheet-rag-runtime`.
- Deployed tests passed: test 1 (search 200 in 2.5 s, pages 10, 4, 7; the 4th search of the minute refused with the readable limit text; `GET /mcp` 404) and test 2 with `--resource` (`aud` in the token, accepted; 0.4 s warm). Log: one JSON line per call, refusals at INFO, no token, one cost line ($0.002 rerank); init 3.1 to 3.3 s. Cold test (12 min idle): 23.6 s round trip (init 2.5 s, connect 19 s to its limit) with the readable "did not answer in time", no 504; retry 1.1 s. Aurora woke in more than 19 s both times seen; left as a Layer 8 decision. Spend: $0.002 plus Aurora wake time.
- Checks after the last fix: secrets ok, ruff ok, 1,684 passed. Walkthrough written: `walkthroughs/Project3/Layer7_Walkthrough.pdf` (Terms first, headless Edge). `CLAUDE.md` Status log, unverified items and open decisions updated. Layer 7 ready for the human's branch, commit and PR.
- NEW console guide `datasheet-rag/runs/mcp_deploy.md`. `CLAUDE.md` updated: Differences log (9 Layer 7 entries), Status log, unverified items (wheels, zip size, Mangum in Docker), open decisions (gateway throttle settled). Still open: the human's console steps, then the deployed tests (cost printed first), the walkthrough PDF, and the branch, commit and PR.

## 2026-11-21 — Session 37: Project 3 Layer 6 (limits)

- Plan approved (single agent). Decisions by the human: fixed window (not spacing); 3 searches per user a minute, 100 a day for all users, 3 paid reranks a minute shared; the daily place goes back when nothing was paid for.
- `rag/usage.py`: NEW `take_window` (fixed window item `kind#key#window`, same conditional update as `take`, now shared in `_count_one`) and `window_left_s`. `rag/config.py`: `USAGE_WINDOW_KEEP_S`, `MCP_USER_PER_MINUTE`, `MCP_DAILY_LIMIT`, `MCP_RERANK_PER_MINUTE` (0 = off locally).
- NEW `datasheet_mcp/limits.py` (`Limits`, `SlotRerankClient`, `NotPaid`, `current_user`, `is_throttle`); `tools.run_search` runs blank check, per-user, daily, connect, retrieve with the slot client; throttle becomes a readable ToolError; release rule. `server.py`: `real_limits()`, user id from the token. `rag/rerank.py` and `rag/retrieve.py` unchanged (the slot wraps the rerank client).
- Tests: NEW `tests/test_mcp_limits.py` (64), window tests in `tests/test_usage.py`, a two-token HTTP test in `tests/test_mcp_auth.py`; fake `retrieve` signatures in three Project 3 test files take `rerank_client`. Checks: secrets ok, ruff ok, 1,607 passed.
- Review: built-in `/code-review`, `silent-failure-hunter`, `pr-test-analyzer`. Fixed: a broken rerank counter now gives the daily place back; `real_limits()` refuses to start deployed with a limit missing, or with a limit and no `USAGE_TABLE`; refusals logged at INFO and throttles at WARNING; key and day in counter logs; user id read only when limits are on; `.env.example` block moved; tests through the real `rag.rerank` and `rag.usage`. Problem found: a fixed 1-minute rerank window lets 6 calls out within seconds around a minute boundary (Bedrock allows 3 a minute). The human chose 1 rerank per 20 s window. Kept and recorded: see the `CLAUDE.md` Differences log. Review recorded (1 of 2).
- Not run: the optional by-hand check against the real DynamoDB table.
- `CLAUDE.md` updated: Differences log (6 Layer 6 entries), Status log with the Layer 7 settings, Open decisions (window and numbers settled). Walkthrough written: `walkthroughs/Project3/Layer6_Walkthrough.pdf` (Terms first, headless Edge). Layer 6 ready for the human's branch, commit and PR.
- Layer 6 done: the human merged PR #31 (`4cbb9b2`). Explained on the way: the fixed window and how the server knows a request is the same user (the token's `sub`). Next: Layer 7 (deploy) when the human says so, in plan mode.

## 2026-11-21 — Session 36: Project 3 Layer 5 (login), build part

- Plan approved (parallel: one `layer-builder`, one `test-writer`). Decisions by the human: a new Cognito pool `datasheet-mcp`, separate from Project 2's `datasheet-rag-review`; `validate_token_resource=False`, with the verifier checking `aud` itself when the token has one (explained first: Cognito adds `aud` only with resource binding).
- Checked: `mcp` 2.3.0 source (`AuthSettings`, bearer middleware: verifier `None` gives 401 with `resource_metadata`, a token without the required scope that the verifier accepts gives 403, `validate_token_resource` unset warns); AWS Cognito docs, 2026-11-21 (access token claims, `aud` only with resource binding, `resource` must start with `https://` or `http://localhost`, localhost callbacks allowed, PKCE S256 only, dynamic client registration exists on Essentials); PyJWT 2.15.1 (`PyJWKClient` default timeout 30 s; `PyJWKClientConnectionError` is a `PyJWKClientError`).
- NEW `datasheet_mcp/auth.py` (`CognitoVerifier`); `datasheet_mcp/app.py`: `build_app` gets `verifier`, `public_url`, `issuer`, `scope` (keyword only), and `login_from_env()`. A key list that cannot be fetched raises (500), not 401.
- NEW `tests/test_mcp_auth.py` (62 tests). Checks: secrets ok, ruff ok, 1,502 passed.
- Lead: `pyjwt[crypto]==2.15.1` and `cryptography==50.0.2` pinned in `requirements.txt` and the CI install line; NEW `scripts/mcp_login.py` (real PKCE login, token kept in memory) and `runs/mcp_cognito_setup.md` (console guide).
- Human: Cognito console work done (pool `datasheet-mcp`, resource server `datasheets`, public SPA client, one user; `.env` updated); Docker running. Answered on the way: email as the only sign-in identifier; why SPA (public client, authorization code + PKCE, a person logs in) and not machine-to-machine (client credentials, no user, needs a secret).
- Real login ($0, q01 cached): no token 401 with `resource_metadata`; metadata 200; search with the Cognito token 200 (3 LM35 passages, page 4 among them); token has no `aud`.
- Problem: with `--resource http://localhost:8000/mcp`, Cognito refused the login (`invalid_target`). Why: a bound token's custom scope must belong to a resource server whose identifier is that URL. The human added resource server `mcp-local` (identifier `http://localhost:8000/mcp`, scope `search`); with `MCP_SCOPE=http://localhost:8000/mcp/search` the token had `aud = http://localhost:8000/mcp` and the search returned 200. Layer 7 needs a resource server named after the deployed URL.
- Review: built-in `/code-review` (7 nits), `silent-failure-hunter`, `pr-test-analyzer`. Fixed: server faults give 500 not 401 (also a missing `cryptography`), key lookup in a worker thread, `aud` trailing slash, spaces in settings refused, issuer and scope checked against the verifier, INFO logs on in `main()`, `client_id` cut in logs, readable errors in `mcp_login.py`; 28 tests added. Kept: missing scope gives 401 (test list). Layer 7 notes in `CLAUDE.md`. Checks: 1,530 passed. Real key list fetched in a thread (0.4 s). Review recorded (1 of 2).
- Layer 5 walkthrough written: `walkthroughs/Project3/Layer5_Walkthrough.pdf`, 6 pages (Terms first), made from HTML with headless Edge. Layer 5 ready for the human's branch, commit and PR.
- Layer 5 done: the human merged PR #30 (`8eb7498`). Afterwards, at the human's request, the walkthrough got section 10, "Cognito and tokens from the beginning" (token, claims, `aud`, the `resource` rule); 9 pages. Next: Layer 6 (limits, single agent) when the human says so, in plan mode; decide the open items in `CLAUDE.md` first.

## 2026-11-21 — Session 35: Project 3 Layer 4 (HTTP app, locally)

- Plan approved (single agent). Decision by the human: add `tests/test_mcp_app.py` (automated, in-process) on top of the by-hand curl and Inspector tests.
- Checked in the installed `mcp` 2.3.0 source: `streamable_http_app` returns a Starlette app whose startup runs the session manager once only (a second start raises `RuntimeError ... once per instance`, confirmed by a run); with no security settings the SDK allows only localhost Host values; a 2026-07-28 version header sends the request to the new-style path (GET/DELETE 405, missing `_meta` 400 `-32602`, header mismatch 400 `-32020`). `uvicorn` and `starlette` come with `mcp`; `httpx` is not installed but Starlette's `TestClient` works.
- NEW `datasheet_mcp/app.py`: `build_app(deps, allowed_hosts=None)` (stateless, JSON replies) and `main()` (uvicorn on 127.0.0.1:8000).
- NEW `tests/test_mcp_app.py`: 17 tests with Starlette `TestClient` and fakes.
- By hand against the local database (q01 LM35 question, fully cached, $0, checked before the call): new style 200 (page 4 at rank 2 of 3); missing `_meta` 400 `-32602`; name mismatch 400 `-32020`; `initialize` 200 with no session id, `notifications/initialized` 202, call 200; GET and DELETE with the version header 405; wrong Host 421. Inspector CLI 2.13 over HTTP: `--cli http://127.0.0.1:8000/mcp --transport http --method tools/list` and `tools/call` both exit 0.
- Problem (my mistake, not the server): the first curl batch was written in PowerShell with `( a; b )`, which PowerShell does not allow (round brackets hold one command; `$( )` holds several). Ran the same checks in Bash instead.
- Review: `pr-test-analyzer` (no critical gaps; added Origin 403, `Mcp-Method` and version mismatch 400, unexpected error gives only the generic text over HTTP) and built-in `/code-review` (6 nits; fixed: an empty `allowed_hosts` raises `ValueError`; `uvicorn` imported inside `main()` so the Lambda does not load it; docstring gives the source and date and says a GET with no version header stays open and is blocked at the gateway; the rest recorded in `CLAUDE.md`). Checks: secrets ok, ruff ok, 1,440 passed. Review recorded (1 of 2).
- Layer 4 walkthrough written: `walkthroughs/Project3/Layer4_Walkthrough.pdf` (Terms first), made from HTML with headless Edge.
- The human ran `claude mcp add` against the local server: `claude mcp list` showed Connected, Claude Code called `search_datasheets` and answered the LM35 question with the right value and page citation; then `claude mcp remove`. All Layer 4 tests passed. Local server stopped.
- Layer 4 done: the human merged PR #29 (`09467e0`); CI green on `main`. Next: Layer 5 (login, parallel: `auth.py` builder and test writer) when the human says so, in plan mode.

## 2026-11-21 — Session 34: Project 3 Layer 3 (tool tests and `Deadline`)

- Plan approved (parallel: one `layer-builder`, one `test-writer`). Decisions by the human: `Deadline` is built and tested only, and wired into the tool in Layer 6 or 7 (the steps it limits are not there yet); the SDK's Pydantic text for bad inputs is kept.
- Checked in the installed `mcp` 2.3.0 source and a scratch run with fakes: `from mcp import Client` works in memory; a `ToolError` reaches the client as `Error executing tool search_datasheets: <message>`; any other exception gives only `Error executing tool search_datasheets`, and the SDK logs the traceback at ERROR itself; `anyio` (comes with `mcp`) registers the pytest plugin, so no new package or CI change.
- The human made the branch `project-3-layer-3` from `main` before the build.
- NEW `datasheet_mcp/budget.py`: `Deadline(total_s, clock=time.monotonic)` with `remaining`, `cap`, `require`; `total_s <= 0` raises `ValueError`. Small fix by the builder: `cap` wraps its answer in `float()`, because `min(2, 4.0)` hands back the whole number `2`.
- NEW `tests/test_mcp_tool.py` (31 tests, in-memory `Client`, fakes) and `tests/test_budget.py` (22 tests, fake clock). Checks: secrets ok, ruff ok, pytest 1,414 passed.
- Review started: built-in `/code-review`, `silent-failure-hunter`, `pr-test-analyzer`. `CLAUDE.md`: four Layer 3 lines in the Differences log and a Layer 3 status entry.
- Review agents reported (code review still running). To fix: `Deadline` must reject infinity and NaN; a test that a crash is logged and a `ToolError` is not logged at ERROR; the bad-input tests check the validation text prefix; docstrings on `cap` returning 0.0, the `require` margin, and the message reaching Claude word for word. Reported, not fixed: `cap` of 0.0 as a connect timeout may mean "wait forever" (handle when `Deadline` is wired in); `shape()` labels an unknown document with its raw name and a blank revision (Layer 2 code).
- Built-in code review agreed and rated `cap` returning 0.0 as important. Fixed: `Deadline` refuses a non-finite `total_s`; `cap` refuses a negative or non-finite step limit or margin; the module docstring says to call `require` before `cap` and never pass a 0.0 timeout on; `require`'s docstring says its minimum includes the margin and its message reaches Claude word for word; the clock read-count assertion removed (it tested how the code is written, not what it does); new tests: crash logged with its detail, `ToolError` not logged at ERROR, SDK rejections keep the validation prefix. `cap`'s signature is unchanged (the approved contract); whether it should raise instead is decided when `Deadline` is wired in. Checks: 1,423 passed. Review recorded (1 of 2).
- Layer 3 walkthrough written: `walkthroughs/Project3/Layer3_Walkthrough.pdf`, 5 pages (Terms first), made from HTML with headless Edge.
- Layer 3 done: the human merged PR #28 (`a73695e`); CI green on `main`. Next: Layer 4 (HTTP app, single agent) when the human says so, in plan mode.
- Log commit `9415da3` pushed to `main` (Layer 3 marked done).
- Problem (raised by the human): the Stop hooks showed "Stop hook blocking error" again and again during Layer 3, even while the review was running. Why: both hooks answer with `decision: "block"`, which Claude Code labels as an error, and they ran at every turn end, including turns that ended while the builders and the three reviews were still running in the background; the review gate could not see a review was under way, so it asked again. Fix (`tools/review_gate.py`, `tools/progress_gate.py`): both stay quiet when the hook input's `background_tasks` is not empty; the review request and the log reminder are now `additionalContext` (non-error feedback); failing checks still block. Tested with sample inputs. Source: code.claude.com/docs/en/hooks, read 2026-11-21. Not a layer, so no code review.

## 2026-11-21 — Session 33: Project 3 Layer 2 (stdio MCP server)

- Plan approved (single agent). Checked first: `mcp` 2.3.0 is still the newest on PyPI; its wheel is pure Python (`py3-none-any`), so Python 3.14 is not a problem for the SDK itself. Names read from the 2.3.0 source: `mcp.server.MCPServer`, `mcp.server.mcpserver.exceptions.ToolError`, `mcp.types.ToolAnnotations`; `run()` defaults to stdio; plain (non-async) tools run in a worker thread.
- `mcp==2.3.0` installed in `datasheet-rag\.venv`, added to `requirements.txt` and the CI install line.
- NEW `datasheet_mcp/__init__.py`, `tools.py` (`DATASHEETS`, `Passage`, `SearchResult`, `Deps`, `shape`, `run_search`, `SEARCH_DESCRIPTION`) and `server.py` (`build_server`, `real_deps`, `main`). `Deps` has no `budget_s` yet (the `Deadline` is Layer 3).
- Problem (in my check script, not the code): `tool.inputSchema` raised `AttributeError`. Why: in `mcp` 2.x the Python objects use snake case (`input_schema`); the camel-case name is only the JSON spelling on the wire. Fix: used `input_schema`.
- Checks: secrets ok, ruff ok, pytest 1,149 passed, 212 skipped (unchanged).
- Inspector 2.13.0. Its CLI help shows that the mode flag (`--cli`, `--web`, `--tui`) must come first; stdio servers take `--cwd`. Free checks over stdio passed: `tools/list` shows `search_datasheets` with the enum, limits, defaults, output schema and annotations; a blank query gives our `ToolError` text with `isError: true`; `num_results=11` is rejected by the SDK (Pydantic text) before the function runs.
- The human started Docker. Problem: the first LM35 search failed with `column d.source does not exist`. Why: the local database was made before Cycle 2 step 9a added `documents.source` (and `title`, `expires_at`), and step 9a ran only against Aurora. Fix: `scripts/show_db.py`, which runs the idempotent `db.create_schema` (`ADD COLUMN IF NOT EXISTS`, default `'curated'`); every row count still matches Layer 2. No code change.
- Free check before the call: the q01 question's embedding and all 30 rerank scores for `document=lm35` were cached, so the call cost $0 (no new cost log rows).
- Layer 2 test passed: Inspector CLI call returned passages; then the human ran the Inspector UI: tool listed, LM35 call returned 10 passages, `reranked: true`; page 4 is at rank 2 (recommended operating conditions) and rank 6 (absolute maximum ratings, 35 V, the q01 answer). `printed_page` is null on all of them (LM35's printed numbers equal its PDF pages).
- `CLAUDE.md`: Layer 2 status, two Differences log lines (`Deps` without `budget_s`; the local schema update), the Inspector flags that worked, and the package note. Code review started.
- Review (built-in `/code-review` medium; no extra agents: Layer 2 adds no tests). Fixed: `DATASHEETS` is now built from `config.DOCUMENTS`, and the module stops at import if `DatasheetName` disagrees with it (out of step, the SDK would accept a name that ends in a `KeyError` and only the generic error); the tool description now says `relevance` is the reranker score only when `reranked` is true; `pydantic==2.14.4` pinned in `requirements.txt` (imported directly). Not changed, reported: rounding `relevance` to 4 places can make close search scores equal when the reranker is off (order is kept); rerank pacing in `rag/rerank.py` has no lock, so two overlapping tool calls could both call Cohere inside the pause (Project 2 code, pre-existing; Lambda replaces the pause with the DynamoDB slot in Layer 6). The `CLAUDE.md` finding was already done. Checks: 1,361 passed, 0 skipped (Docker on). Review recorded (1 of 2).
- New rule from the human: walkthroughs are written as a PDF in `walkthroughs/` (not given in the chat), and each starts with a "Terms" section that defines every new term or tool in simple language. Added to `CLAUDE.md` (teach rule) and to Claude's memory.
- Layer 2 walkthrough written: `walkthroughs/Project3/Layer2_Walkthrough.pdf`, 7 pages (Terms first: MCP, Inspector, stdio, JSON-RPC, schema, Pydantic, ToolError and more), made from HTML with headless Edge. `walkthroughs/` is gitignored.
- Layer 2 done: the human merged PR #27 (`d60a6d9`); CI green on `main`. Next: Layer 3 (tool tests and `Deadline`, parallel build) when the human says so, in plan mode.

## 2026-11-21 — Session 32: Project 3 setup (Layer 0)

- Project 3 (a remote MCP server for the datasheet search) is built inside this repo, as its blueprint assumes. The human chose this over a separate repo.
- Branch `project-3` created from `main`. Project 2's `CLAUDE.md` moved to `docs/CLAUDE_project2.md` with `git mv`. The new root `CLAUDE.md` covers both projects: an overview of Project 2 (done) and Project 3 (built on top of it), a short Project 2 section pointing to the old file, the Project 3 blueprint, and the shared rules, environment notes and parallel-build process carried over from Project 2. The human asked for this framing so Project 2 is not pushed aside.
- The project template (`Project-template` on GitHub) was compared with this repo: its hooks, checks, CI workflow and agents are already here and already set up for `datasheet-rag/`, so nothing from it was copied in. The blueprint says to keep Project 2's hooks as they are.
- Problem: the billing alert could not be checked. Why: the dev user `Ibrahim-Dev` has no `budgets:ViewBudget` permission. Fix: the human checks it in the console.
- Decided (proposal, to confirm): Layers 3 and 5 are built in parallel, the rest by one agent (table in `CLAUDE.md`).
- The three Project 3 PDFs moved from the `P3 - MCP` folder to `docs/project3/` (gitignored, like the Project 2 study PDFs). The `P3 - MCP` folder is no longer needed; the human will delete it.
- The human deleted the `P3 - MCP` folder and renamed this folder from `P2 - RAG Pipeline` to `P2 & P3 - RAG and MCP`.
- Problem: after the rename, `pip.exe` and `pytest.exe` in `datasheet-rag\.venv` failed (exit 1, no output). Why: a venv's launcher `.exe` files store the full path of the venv's `python.exe`, which still pointed at the old folder. Fix: `python -m venv .venv` from the base Python 3.14 (rewrites the activate scripts and `pyvenv.cfg` for the new path), then `pip install --force-reinstall --no-deps` of the 8 packages that have launchers, at the same versions. `pip freeze` is unchanged (26 packages). `.venv-ragas` still has the old path; not fixed because Project 3 does not use it.
- Claude Code's memory is stored per folder path, so the four working-rule memories were copied from the old Project 2 memory folder to the new one.
- Checks after the fix: secrets ok, ruff ok, pytest 1,132 passed, 212 skipped.
- Billing alert: the human confirmed the zero spend budget (AWS template, budgeted amount $1) exists, status Healthy.
- `.gitignore`: `agentic-ai-foundations.pdf`, `Architecture.pdf` and `walkthroughs/` were ignored only by this clone's `.git/info/exclude`; now they are in `.gitignore`, plus a `*.pdf` catch-all. `datasheet-rag/runs/demo_script.md` (the step 10 demo GIF script; the demo was dropped) is ignored too.
- Parallel split for Project 3 (Layers 3 and 5): the human said to leave it as proposed.
- Plugins: the human installed `superpowers`, `code-review`, `code-simplifier`, `pr-review-toolkit`, `security-guidance` and `frontend-design`. Decided: `superpowers` off for this repo (`enabledPlugins` in `.claude/settings.json`); `pr-review-toolkit`'s `silent-failure-hunter` (Layers 3, 5, 6, 7) and `pr-test-analyzer` (layers with tests) added to the review step in `CLAUDE.md`; `security-guidance` kept; the plugin `code-review` and `code-simplifier` to be uninstalled by the human (duplicates of the built-in `/code-review` and `/simplify`).
- Layer 0 done: PR #25 merged into `main` (`97530e8`), CI green on the PR. The "Layer 0 done" notes were pushed to `main` (`42d0702`).
- Layer 1 (in progress): plan approved. Built so far: `rag/retrieve.py` (`retrieve_passages` returns `passages`, `reranked` and `timings_ms`; `ms_since` moved there) and `answer_question` in `rag/pipeline.py` now calls it.
- Problem: `test_pipeline_puts_published_notes_first` (`tests/test_corrections.py:264`) fails with `module 'rag.pipeline' has no attribute 'rerank'`. Why: the test puts its fake reranker in through `pipeline.rerank`, which `pipeline.py` no longer imports, and its fake does not accept the `k` that `retrieve_passages` now passes. Fix options asked of the human: edit that one test line (recommended), or keep it unchanged with two workarounds in the code. The human chose to edit the line: it now patches `rerank.rerank` directly with a fake that accepts `k` (recorded in the `CLAUDE.md` Differences log).
- `tests/test_retrieve.py` written (14 tests, fakes only): arguments pass through, defaults left to the steps, timings, a question with no word gives no passages and calls neither embedder nor reranker (reranker on and off), `reranked` follows config, reranker off keeps search order.
- Stale `__pycache__` folders deleted: test failures showed the old `P2 - RAG Pipeline` path, from compiled files made before the rename. Checks: 1,146 passed, 212 skipped; ruff clean.
- The optional free check on the local database was skipped: Docker Desktop was not running.
- Review (built-in `/code-review` medium and `pr-review-toolkit:pr-test-analyzer`). Problem found: `scripts/build_lambda.py` packs a fixed list of `rag` modules, and `retrieve` was not on it. Why it matters: the build checks that every packed file's imports are packed, so the next Project 2 Lambda build would have stopped (and without the check, the Lambda would fail on every request). Fix: `retrieve` added to `RAG_MODULES`; the check passes for both the API and ingest lists. Also fixed: `k` below 1 now raises `ValueError` (a slice with 0 or a negative number gives wrong results silently); the docstring says `reranked` reports the setting; a test that `answer_question` hands its embedder and rerank client to `retrieve_passages`. Not changed: `rag/kb.py`'s own `_ms_since`. Test analyzer: no gaps rated 7 or higher. Checks: 1,149 passed, 212 skipped. Review recorded.
- Layer 1 walkthrough given in the chat (including how one question flows: `retrieve_passages`, then notes, then Nova Lite), then written as a PDF at the human's request: `walkthroughs/Project3/Layer1_Walkthrough.pdf`, 6 pages, built with ReportLab in a scratch venv (code listings read from the repo). `walkthroughs/` is gitignored.

## 2026-11-10 — Session 31: getting ready for LinkedIn traffic

- The human plans a LinkedIn post and asked about raising the Lambda variables so the site does not fail under load.
- Discussed only; nothing changed in AWS or in code. Checked the cap settings in `rag/config.py`.
- Finding: the tightest limit is the Cohere Rerank quota (3 a minute, not adjustable). It allows about 3 new questions
  a minute on the Custom pipeline whatever the Lambda settings are. Over it, people get a 429 "busy" and their cap
  place goes back. The AWS managed side has no reranker limit (Retrieve 600, Nova Lite 100 a minute), but it shares
  the `/api/ask` throttle (0.05 a second, burst 3). Lambda concurrency (10) is not the limit at about 1 s a request.
- Recommended: ours cap 50 to about 150 (at most about $0.60 a day), KB cap 50 to about 300 (about $0.36 a day), and
  the route throttle to about 0.5 / burst 10. The largest cost under steady traffic is Aurora staying awake, about
  $1.50–3 a day. `DEMO_ENABLED=false` is the off switch.
- Optional, not decided: when the reranker is throttled, answer in hybrid search order instead of a 429. It needs its
  own plan and a note in the README, because it changes the frozen setup under load.
- Done by the human: Lambda `API_DAILY_ASK_LIMIT` 150, `KB_DAILY_ASK_LIMIT` 300 (read back with boto3:
  150, 300, `DEMO_ENABLED` true, uploads 5); `/api/ask` throttle rate 0.5, burst 10.
- Problem: the throttle could not be read back. Why: the dev user has no `apigateway` read permission (on purpose,
  least privilege). Fix: the human can check it in CloudShell with `aws apigatewayv2 get-stage`.
- Page (`web/index.html`): a throttling 429 on the Custom pipeline now says the reranker allows 3 questions a minute
  and suggests AWS managed (`askFailure`, `RERANK_BUSY`); reworded at the human's request to "Sorry, the Custom
  pipeline is busy right now. Try again in a minute, or switch to AWS managed.". The daily-limit 429 and the KB side are unchanged. Page
  only, so no Lambda redeploy; it needs an S3 upload and a CloudFront invalidation. Checks pass (1,132, 212 skipped).
- The human uploaded the page and invalidated it. Pre-post checks through `SITE_URL` (all passed, about $0.0015):
  served page equals the local file; http redirects 301 to https; all 15 `limits` refusals as before; 12 empty asks
  at once all got 400, none throttled; KB ask 200 in 2.1 s citing LM35 page 4; ours 200 in 5.0 s citing LM35 page 4;
  the page's `askFailure` run in Node on simulated responses gave the new message only for a throttled ask on ours.
- Problem: the first ask on ours got a 503 after 22.7 s. Why: Aurora was paused and resuming took longer than the
  Lambda's 22 s connect timeout. Fix: none needed; asked again and it answered. A first visitor after a quiet spell
  can see the "waking up" message once.
- At the human's request, a throttled ask on the AWS managed side now says "Sorry, the AWS managed pipeline is busy
  right now. Try again in a minute." (`KB_BUSY`), instead of the API's reranker message. Checked in Node; page tests
  pass. The human uploaded and invalidated it; the live page equals the local file, its own code gives both busy
  messages in Node, and the 15 `limits` refusals pass (free).
- Open: the human's choice on the numbers and the fallback; a CloudShell command for the throttle if wanted; step 11
  after the traffic dies down.

## 2026-11-01 — Session 30: README finished and step 10 published

- Listed what is left for the human (step 10 PR, teardown, Billing checks; optional walkthroughs, long-idle cold
  trial, branch `cycle-2.9c`, RAGAS on KB answers, a second fixed-size KB).
- Decision (the human): no demo GIF. The README header stays a screenshot of the site answering a question.
- Retook `docs/ui.png` from the live site (the old one showed the Layer 8b page, before the toggle, upload and
  ratings): "How much on-chip SRAM does the ESP32 have?" answered 520 KB citing ESP32 page 26. One cached ask, about
  $0.0003.
- `REPORT.md`: the "Demo" section is now "Web Interface" with the screenshot.
- Committed and pushed the step 10 files straight to `main` at the human's request. `datasheet-rag/runs/demo_script.md`
  was left out (there is no demo to script).
- Problem: the first ask got "The database did not answer". Why: Aurora was paused and took longer to resume than the
  Lambda's 22 s connect timeout. Fix: none needed; "Try again" a few seconds later answered. Nothing is paid
  for when the connect fails.
- Checklist: Cycle 2 steps 7b to 10 ticked. Open: step 11 teardown, then the Billing checks.

## 2026-10-31 — Session 29: feedback loop explained

- Question and answer only; no code changed and no paid call made.
- Walked the human through the step 9b feedback loop from the code (`rag/api.py` `feedback`, `rag/review.py`,
  `rag/corrections.py`, `rag/records.py`): saved answers, 👎 / 👍 ratings (comment never reaches the model), the
  five diagnoses (two close the item), draft notes tied to a checked datasheet page, publish with the self-check at
  0.70, matching on both pipelines (pgvector for ours, `notes#list` in DynamoDB for the AWS managed side), retract,
  and the results and limits.
- Problems: none.
- Checklist unchanged. Open as before: the demo GIF, then step 11. Offered next: one note's full journey (q24).

## 2026-10-29 — Session 28: README edits brought into the rest

- The human rewrote `README.md` shorter and made both diagrams: `docs/architecture.png` (updated, adds the feedback
  band) and `docs/Deployment.png` (new).
- Fixed: the README linked `docs/deployment.png`, but the file is `Deployment.png`. Windows ignores the case, GitHub
  does not, so the image would have been broken on GitHub. The link now uses the file's name.
- `REPORT.md`: the Mermaid diagram replaced by both images; the demo link placeholder replaced by a comment for the GIF.
- `demo_script.md`: written for a GIF (no sound, captions, size tips, `docs/demo.gif` under the README title).
- The architecture's C3 card said notes were "saved in DynamoDB, shared by both pipelines"; the human corrected it
  to "Matched from Aurora (custom) or DynamoDB (AWS managed)" (checked).
- Open: the demo GIF, then step 11.

## 2026-10-29 — Session 27: step 10, the report

- Planned in plan mode; plan approved: `C:\Users\muham\.claude\plans\plan-to-build-the-sequential-pearl.md`.
- The human's choices: `REPORT.md` at the repo root, Markdown only; README updated for Cycle 2 **in the human's own
  style** (their PR #11 rewrite; Claude's first README did not match it); the human records the demo from Claude's
  shot list; the human builds the final charts and diagrams from Claude's brief.
- Built (no paid or cloud call):
  - `REPORT.md`: summary, system and deployment (Mermaid), question set and metrics, setup choice, deployed eval,
    custom vs AWS managed, upload, feedback loop, failure analysis, cost, 7 root-cause items, what was learned,
    limits, future work.
  - `README.md`: status, overview, key results, AWS architecture, tech stack (1,344 tests), deployed results,
    custom vs AWS managed, upload and feedback, two new root-cause items, limits and future work without the done
    items, deployed API routes, a link to the report.
  - `datasheet-rag/runs/demo_script.md`: 11 shots, about 8 asks and 1 upload.
  - Figure brief in the chat (5 figures, with the numbers).
- Checks: every relative link resolves; no endpoint, account ID or `SITE_URL` in the files; numbers taken from
  `results*.csv`, `runs/deployed`, `runs/feedback/summary.csv` and the write-ups; writing-guidelines scan (no em
  dashes, filler words or unit spacing issues; ACU and MRR spelled out). `tools/checks.py`: secrets, ruff and
  pytest ok.
- Spend recorded in the report: local cost log $2.55 in total ($2.25 for the local build and evaluation); Cycle 2
  model calls about $0.60 from the step write-ups; Aurora $0.19 during step 7.
- The human read the Billing total: $4.95 for all AWS charges; added to `REPORT.md` and `README.md`.
- The human shared `Architecture.pdf` (the README's diagram, same as `docs/architecture.png`) as the style for the
  new figures; the figure brief now follows its layout.
- Open: the demo recording and its link (placeholders in both files). Then step 11, teardown.

## 2026-10-28 — Session 26: step 9b, one note matcher for both pipelines

- Explained at length why the KB's scores cannot decide whether a note fits: a reranker's score only orders
  passages for one question (its scale moves with the question, so a fit at 0.441 and a non-fit at 0.476 overlap),
  and with the reranker off the score follows the rank. A RAG search never asks "good enough?", it only fills the
  top 10; a note needs a yes/no, so it needs the raw cosine. **The human wants this explanation in the step 9b
  walkthrough.**
- Decision (the human): option 1. The KB side matches notes with the same Titan cosine and the 0.70 line as ours.
  Plan: `C:\Users\muham\.claude\plans\temporal-tinkering-rabbit.md` (approved).
- Built (no paid or cloud call):
  - `rag/corrections.py`: the published list item `notes#published` now holds each note's text and vector (base64
    float32, as pgvector stores it); `kb_match` embeds the question once (only when a note could fit) and keeps
    cosine ≥ `CORRECTION_MIN_SIMILARITY`; publish goes live on both at once (no S3 file, sync or `ingesting`);
    retract drops the note from the list before touching Aurora; at most `CORRECTION_MAX_PUBLISHED` (50) notes.
  - `rag/db.py` `correction_vectors`; `rag/kb.py` notes `Retrieve` removed; `rag/config.py` threshold 0.70, the
    five KB-notes settings removed; `rag/review.py` and `web/review.html` without sync states and polling;
    `correction_eval` `similarities` without `--kb` (writes `similarities_shared.csv`); `deployed_eval` KB plan
    counts a Titan embed, not a second Retrieve.
  - Tests: `tests/test_corrections.py` rewritten for the new flow, plus an equivalence test (pgvector against the
    Python cosine) and a size test for 50 notes; `tests/test_deployed_eval.py`, `tests/test_kb.py` adjusted.
    Ruff clean; 1,097 pass, 212 skipped (Docker Desktop was not running).
- Problem: a KB test started reading the real DynamoDB table. Why: the notes step used to run only when the notes
  data source was set (unset in tests); now it runs whenever notes are on. Fix: `tests/conftest.py` gives every
  test an empty in-memory records store.
- Code review 2 of 2 for step 9b done and recorded (10 findings). Fixed 7:
  - the list was rebuilt from an eventually consistent Scan, so a just-published note could be missed: now each
    publish and retract edits the list in place, read with a consistent `get` and written with a version check
    (`_edit_list`); the item is the new `notes#list` (with a `version`), seeded once from the notes published
    before; the old `notes#published` is no longer read;
  - two edits at once could overwrite each other: the version check makes the loser read again;
  - publish set the record live before the row, so a retract in between, or an error after it, left the sides
    disagreeing: a failure after the record is live now takes the note out again and marks it failed, and a
    retract that came in meanwhile is undone after the row and the list are set;
  - a notes failure (list or embed) failed the whole KB answer after Retrieve was paid: it now answers without
    notes, as ours does;
  - the local server's KB answers read DynamoDB, not the server's own notes: `_State.kb_answer` passes them;
  - the self-check at publish took the top 2 pending notes, so stale pending rows could push a good note out: it
    now reads this note's own similarity;
  - leftover `data_source_id` arguments on `kb.start_ingestion` / `ingestion_status` restored to `main`'s.
  - Not fixed, with reasons: `_result` carried in the API body (an existing design, not a bug); an uncached Titan
    embed per KB question while notes are published (about 3 asks a minute under the API throttle plus 40 upload
    embeds stays under the 60 quota); three Scans per Report visit (demo-sized table).
  - 1,314 tests pass (5 new). `build/lambda.zip` rebuilt (22,819,502 bytes); `ingest.zip` does not need uploading.
- The human uploaded the zip and `review.html` and set `CORRECTION_MIN_SIMILARITY=0.7`; Claude checked all three
  live (code 22,819,502 bytes; the served page equals the local file).
- Bug found by the human at the retract test: retracting the ESP32 p.46 note gave an error, the page still showed
  it published, and further clicks said "already retracted". Why (CloudWatch): the retract set the record, then
  Aurora was paused and the connect timed out after 22.2 s (503), so our row stayed "published" (our pipeline still
  uses the note) and nothing could finish it; the page kept its old view after the error. Fix: a retract whose
  database does not answer leaves the note out of the KB side with `ours` "retracting" and says so (503); retract
  again finishes it (`unfinished_retract`, also true for a note retracted by the old code with `ours` "ready");
  discard finishes it first; the page reloads the note after any error and shows **Finish retract**. 1,316 pass.
  Zip rebuilt (22,819,901 bytes).
- The human uploaded the fix and clicked Finish retract: record `ours`/`kb` off, Aurora row retracted. Retract
  test ($0.0014): q24 on both pipelines through the site refused with no note, as before the note. The human
  republished it; `notes#list` was created (version 1) with all three notes, vectors equal to Aurora's.
- The Notes page shows each note's record, not a live check (the human asked; told plainly). The two older notes
  showed AWS managed "live" before the list existed; the republish made that true. A live list check was offered
  and declined.
- "After" eval ($0.0179): both pipelines 3/3 originals, 6/6 paraphrases (each with its own note), 3/3 negatives
  with no note. Results in `datasheet-rag/runs/feedback_eval.md`.
- Problem: the after run rewrote `runs/feedback/summary.csv` with its own rows only, losing the before rows. Why:
  the summary was built from the current run. Fix: `correction_eval.saved_rows` builds it from every saved
  `<pipeline>_<state>.csv` (1 new test); the file was rebuilt with both states.
- Step 9b spend about $0.18.
- Console cleanup done by the human: notes data source and bucket deleted, `rag-feedback` trimmed to the Scan,
  `KB_CORRECTION_DATA_SOURCE_ID` removed from the Lambda and both lines from `.env`. Checked: `CORRECTION_BUCKET`
  is still on the Lambda (unused, harmless; to remove). The data source list cannot be read by the dev user.
- `CLAUDE.md` (9b status, teardown checklist) and `runs/feedback_setup.md` (a "changed on 2026-10-28" note)
  updated.
- **Step 9b walkthrough** written as a PDF at the human's request: `walkthroughs/Step9b_Walkthrough.pdf`, 8 pages
  (what it adds, the flow, AWS pieces, code file by file, matching, why the AWS managed side shares our matcher
  with the reranker-vs-cosine explanation, keeping the sides in step, safety, tests and reviews, results, snags,
  known limits, how to explain it). Built with ReportLab in a scratch venv; the folder is in `.git/info/exclude`.
- Step 9b is ready for the human's PR (files listed in the chat).
- The human asked to make uploads permanent (today they are deleted after 24 h). Options put to the human; not
  decided or built yet. It would be its own step, in plan mode, before 9c so 9c tests it.
- Permanent uploads: skipped (the human's choice); uploads stay private and are deleted after 24 h.
- Step 9b merged by the human as PR #23 (`c70cd7b`).
- `CORRECTION_BUCKET` removed from the Lambda by the human (checked).
- **Step 9c started** (plan approved: `C:\Users\muham\.claude\plans\temporal-tinkering-rabbit.md`, single agent).
  - Built: `deployed_eval` passes `notes` and `kb_notes` (`KB_PASSES`), row fields `answer_id` and `notes_used`
    (read from the answer's DynamoDB record), a free `compare` command, the Aurora share limited to the step 7
    passes (`AURORA_PASSES`), and `append_row` keeping an older file's header; `send` takes `upload_id`.
    New `rag/eval/upload_eval.py` and `data/upload_cases.jsonl` (4 cases from the 9a checks); `call_api.py` now
    imports its `multipart` from there. Tests: 6 in `test_deployed_eval.py`, `tests/test_upload_eval.py` (8).
    1,330 pass. Code review running.
  - Part A (free): only q08, q24, q33 and their own cases reach 0.70; closest other frozen question q29 at 0.605,
    highest negative c33n at 0.680. Written to `runs/feedback/similarities_shared.csv`.
  - Plans printed: `notes` $0.0131, `kb_notes` $0.0588, 17 minutes each; both caps at 1 of 50 today.
- Code review 1 of 2 for 9c done and recorded (10 findings). Fixed 8:
  - `upload_eval`: network errors give status 0 instead of crashing; asks go through
    `deployed_eval.ask_with_retries` (retries, stop at the daily cap); rows are appended as they arrive, with the
    run's `upload_id`; notes that cannot be read fail a curated case instead of passing it; the wait stops on a
    refused poll or a failed KB side.
  - `compare` counts a no-answer question that stopped being refused as lost; `append_row` gives an empty file a
    header and warns when an older file has no column for a value.
  - `multipart` and the ready rule (`settled`) now live in `rag/uploads.py`, shared by `call_api.py` and
    `upload_eval`, so the smoke-test script no longer imports the eval stack.
  - Not fixed, with reasons: the remaining copy of the upload POST and poll in `call_api.py` (one script, one
    eval; the shared parts are now shared); the 9c passes show no Aurora share and their `same_as_local` compares
    with a local run without notes (both stated in the write-up instead).
- Problem: the Bash heredoc turned the `\r\n` escapes of the moved `multipart` into real line breaks, breaking
  `rag/uploads.py`. Why: the shell expanded them before Python saw the text. Fix: rewritten from Python with the
  backslashes built explicitly; ruff and the tests pass.
- Problem: a test wrote fake rows into the real `runs/deployed/uploads.csv` (the run now appends as it goes). Fix:
  the tests write to a temp file; the stray file (test rows only) was deleted.
- 1,336 tests pass.
- The human raised both caps to 60 (checked) and approved the paid runs.
- **Part B done** ($0.072): `notes` and `kb_notes` 49/49 status 200. Notes were given only to q08, q24, q33, on
  both pipelines. Citation hit: ours 0.977 (cached 0.953), AWS managed 0.884 (step 8 0.837); unanswerable refused
  6/6 on both; answerable refused ours 0/43, KB 1/43. `compare`: on ours q24 and q33 went from refused to right;
  q22 lost its page with no note (the prompt is unchanged for it, so Nova Lite noise); on the KB q24 and q33 fixed,
  q13 gained and q12 lost, both without a note.
- Problem: `kb_notes` showed one Aurora connect (115 ms). Why: that row's CloudWatch line was paired with the
  previous request (the last `notes` ask), flagged "timings differ". Fix: `summary_row` takes the log numbers only
  from rows matched "ok" (1 new test); no KB request connected.
- **Part C stopped:** the upload `2c005c8d02d6abac` was ready on ours in under 2 minutes, but the KB side stayed
  "syncing" past the 15-minute wait (job `TVIH4KI3QK`; 9a took 3.5 minutes). No error in the Lambda log; the dev
  user cannot read the job. Guess, not verified: the KB was still deleting the `corrections` data source. No asks
  were made. `upload_eval run --upload-id` now reuses an upload (1 new test), so no second upload is needed.
- The human synced `uploads` in the console (the `corrections` data source was already gone); the upload's own
  job then reported complete and the record moved to `kb: ready` by itself. The cause of the slow sync is unknown.
- **Part C done** on the same upload (`--upload-id`, $0.0076): ours 4/4; KB 3/4. The KB's u4 reply ("Sorry, I
  cannot find a relevant answer in the given context.") cited nothing and said nothing from the upload, so
  isolation held; it was scored as an answer because the refusal rule did not know "context".
- Fix (the human chose option 1): `generate._SOURCE_MATERIAL` also matches "the / given / provided context" (not
  "in this context"); 3 new test cases. `rescore_refusals.py`: no saved eval answer changes. New free
  `upload_eval rescore` (1 test): kb u4 now passes, so Part C is 8/8. 1,344 tests pass. Zip rebuilt
  (22,831,264 bytes) for the human to upload; the page reads `not_contained` from the API, so it needs no change.
- The human uploaded the zip and set both caps back to 50; Claude checked both (code 22,831,264 bytes; caps 50 / 50).
- Write-up: `datasheet-rag/runs/retest_9c.md`; `CLAUDE.md` marks 9c done. 9c spend about $0.08.
- 9c walkthrough given in the chat, then written as a PDF at the human's request:
  `walkthroughs/Step9c_Walkthrough.pdf`, 5 pages (why, parts A to C, how to read them, privacy and u4, tools,
  problems, spend, how to explain it). Built with ReportLab in a scratch venv, like 9b.
- Step 9c merged by the human as PR #24 (`6f5852b`).
- Problem: Claude edited `progress.md` while the human was making the 9c PR, so that edit went into a second
  branch commit (`21a8856`) that the merge did not include; nothing else was lost. Why: a tracked file was changed
  after the step had been handed over. Fix: the note was re-applied on `main`; from now on, no tracked file is
  changed between handing a step over and the human saying it is merged.
- Still open: step 10 (the report) in plan mode when the human says so.

## 2026-10-24 — Session 25: Cycle 2 step 9b (feedback loop) planned and built, waiting for the console work

**Plan:** `C:\Users\muham\.claude\plans\plan-to-build-9b-effervescent-dream.md`, approved by the human.

**The human's decisions:**
- **Review page.** Review is on a web page with a Cognito login, not a local CLI.
- **Demo notes.** They fix the known failures q08 (misread), q24 and q33 (false refusals).
- **Uploads.** Answers about an upload get no feedback.

**Checked in the docs (`datasheet-rag/runs/feedback_setup.md`):**
- HTTP API JWT authorizer: it checks `client_id` when a token has no `aud`; claims arrive in
  `requestContext.authorizer.jwt.claims`.
- Cognito: Lite and Essentials have 10,000 free monthly active users; `/oauth2/token` allows any origin, so PKCE
  works from the page.
- KB: `.txt` and NUMBER sidecar keys are supported.

**Found:** the `datasheets` data source reads the whole KB bucket (no inclusion prefix). So the notes get their own
bucket and their own data source, `corrections`; in the KB bucket they would have reached the curated search.

**Built:**
- **Records.** `rag/records.py`: answer, rating and note records in `datasheet-rag-usage`, in a MemoryStore or a
  DynamoStore.
- **Notes.** `rag/corrections.py` matches, publishes, verifies and retracts:
  - our side: a `corrections` table with cosine similarity on the question's cached vector;
  - the KB side: a second `Retrieve` on the `corrections` data source, used only if the note's record says
    published.
- **Reviewer API.** `rag/review.py`. `api.feedback` gives one rating per answer, a daily cap, and never touches
  Aurora. Every curated 200 answer gets an `answer_id` and is saved for 30 days.
- **Answer step.**
  - Notes go before the passages on both pipelines, labelled "Verified note".
  - The prompt rule on notes is added only when a note is present, so other prompts are unchanged.
  - A cited note is marked `note: true`.
- **Routes.** The handler has `POST /api/feedback` and `/api/review/*`, with the reviewer group checked on top of
  the JWT authorizer. The local server has the same routes, without a login.
- **Pages.** `web/index.html` has 👍 / 👎 with a reason and an optional comment. `web/review.html` is new: login,
  queue, diagnosis, page text, note form, publish and retract, report.
- **Eval.** `data/correction_cases.jsonl` (12 cases) and `rag/eval/correction_eval.py` (`similarities`, `run`).
- **Tests.** `test_records.py`, `test_feedback.py`, `test_corrections.py` and `test_correction_eval.py`, plus
  additions to `test_handler.py` and `test_page.py`. 1,088 pass; the database tests skip because Docker Desktop was
  not running.

**Code review (1 of 2, recorded).** All 9 findings were fixed, each with a test:
- a one-datasheet KB search now also filters on the curated data source; before, a note's sidecar `document` let
  it in as an ordinary passage;
- a retract during the publish sync stays `remove_pending`, and `refresh` retries the removal sync;
- `refresh` goes live only while the status is still `ingesting`, so a retract that comes in meanwhile wins;
- the model reads only the reviewer's text. The question (maybe the visitor's own words) is used for matching only;
- a note is written before its rating is marked `corrected`;
- the notes `Retrieve` is skipped while no note is published (item `notes#published`);
- `deployed_eval`'s KB plan counts the notes `Retrieve`;
- `DynamoStore.update` refuses an expired item;
- the page route links the stored PDF file.

1,094 tests pass. Both zips are rebuilt (lambda 22,777,448 bytes, ingest 46,476,540).

**Reviewer page redesign (the human's request).** `web/review.html` was rebuilt with the `ui-ux-pro-max` design
system:
- Dark slate by default, with a light toggle kept in `localStorage`. Fonts: IBM Plex Sans and JetBrains Mono.
- A sidebar with counts; the queue as a list beside the open item.
- One-click diagnosis cards, with keyboard keys `J`/`K` (move) and `1`–`5` (diagnose).
- Changes show at once and are refreshed in the background; toasts, skeletons, and `#notes` / `#report` links.

Checked with headless Edge on a local demo server with sample records (desktop and 500 px).

1,305 tests pass, with Docker running, so the `corrections` table test ran on Postgres.

The human asked whether user text can become SQL or code: placeholders everywhere, DynamoDB values kept separate
from expressions, `textContent` on both pages. Prompt injection is limited by what reaches the model.

Cognito offers only Essentials and Plus on this account: keep Essentials. `REVIEW_AUTH` is not set on either
Lambda.

**Console work done by the human, and checked by Claude (results in `runs/feedback_setup.md`):**
- Aurora has the `corrections` table (`create_schema`; connect 18.8 s).
- The Lambda runs the 22,777,448-byte zip, with the four new variables and no `REVIEW_AUTH`.
- Through the site, every reviewer request without a valid token gets 401 from API Gateway, and none reached the
  Lambda.
- Feedback refusals are 400 and 404. No feedback line has `connect_ms`.
- Both pages are served equal to the local files.

**Paid part, started with the human's yes:**
- The "before" eval: 12 cases on both pipelines with notes off, $0.0357 (`runs/feedback/*_before.csv`).
  - Originals passed 0 of 3 on both pipelines. Paraphrases passed 2 of 6 on ours and 1 of 6 on the KB.
  - Negative controls passed 3 of 3.
  - q08's answers give only the typical values, and one paraphrase claims the two parts are the same.
- The human asked q08, q24 and q33 on the site and gave each a 👎. The 3 answers were saved and the 3 ratings
  accepted ($0.0008).
- The reviewer login now works, after two console fixes (`runs/feedback_setup.md`, "Login snags"):
  - the callback URL was not exactly `<SITE_URL>/review.html` (`redirect_mismatch`);
  - the authorizer's Audience was not the client ID ("the token does not have a valid audience").

  Then the queue showed the 3 items.

**Discard (the human's request).** `POST /api/review/corrections/<id>/discard`, `corrections.discard`:
- It works on a draft, failed or retracted note; a failed note is retracted first, so its KB file is deleted.
- The note becomes `discarded` and its rating goes back to the queue as `diagnosed`.
- A published note must be retracted first.
- On the page: a two-click **Discard** button.

Why it was needed: the note form started on ESP32 for a refusal that cited nothing, so a note could land on the wrong
datasheet. The form now starts on "Pick a datasheet…" when nothing was cited, and a draft's sides read
"not published".

Button rules (the human's request, after publishing all three at once: one ingested, two failed "already syncing",
and the failed ones showed both Publish and Retract):
- a draft, failed or retracted note shows **Publish** and **Discard**;
- a publishing, ingesting or published note shows **Retract** only;
- **Publish** is greyed out, with a banner, while any note is syncing;
- a discarded note comes back to the queue filled in (`last_note` on the rating: datasheet, page, text, question);
- a side that found its question reads "ready, not live" until the note is published.

Checked with headless Edge on the demo server. 1,308 tests pass. `lambda.zip` rebuilt (22,777,986 bytes); the zip
and `review.html` are waiting for upload.

Found: ST serves its PDF as a download, so "Open the PDF page" does not open at the page for the STM32. "Show page"
(the stored text) is enough to check a note.

**Notes published, then measured (`datasheet-rag/runs/feedback_eval.md`):**
- The human wrote the three notes and published them one at a time:
  - LM35 p.5 (q08);
  - ESP32 p.46 (q24);
  - STM32 p.71 (q33).

  The live Lambda (22,777,986 bytes) and `review.html` were checked equal to the build.
- **`similarities --kb` ($0.061).** Ours separates the notes:
  - originals score 0.90 to 0.93, paraphrases 0.73 to 0.90;
  - negatives score at most 0.68, and the other frozen questions at most 0.60 (q29).

  So the threshold should be **0.70**; the 0.6 placeholder would give q29 the STM32 note. Not applied yet.
- **The KB's managed-reranker scores are flat** (0.37 to 0.50 for every question). Its own question scores no
  better than a negative, and none reaches 0.5, so the KB uses no note without a datasheet chosen.
- **Probe with `rerankingModelType: NONE` ($0.061, with the human's yes).** The scores only show the rank: about
  0.8 for 1st, 0.45 for 2nd, 0.23 for 3rd, whatever the question. **A Managed KB gives no absolute closeness, so
  no threshold works on its side.**

**Decision pending** (asked; the human paused the session to resume later): how the KB side picks notes.
1. Recommended: the same Titan matcher and 0.70 line as ours, with the note vector kept in DynamoDB. No Aurora,
   about $0.00002 a question, and the notes data source is no longer needed.
2. The KB's top note, only when the visitor picked that datasheet. The negatives would fail.
3. No notes on the KB side.

**9b spend so far:** about $0.16.

**Open, next session:**
1. Explain the options again if needed; the human decides.
2. Build the choice, set `CORRECTION_MIN_SIMILARITY` 0.70 (config and Lambda), redeploy.
3. Run the "after" eval (about $0.07) and the retract test.
4. Optionally, the 403 check with a user outside `reviewers`.
5. Second code review if the KB matching rewrite is large; `CLAUDE.md` final status; the walkthrough; the human's
   PR.

The work is still uncommitted in the working tree on `main`; the human does the branch, commit and PR.

## 2026-10-24 — Session 24: Cycle 2 step 9a (PDF upload) planned, built, deployed, checked and merged (#22)

- Walkthrough PDFs: `Step8_Walkthrough.pdf` moved from `AI-Eng Portfolio\P2 Walkthroughs` into
  `P2 - RAG Pipeline\walkthroughs\` (gitignored through `.git/info/exclude`); the empty folder was removed.
- **Plan approved** (`C:\Users\muham\.claude\plans\alright-so-if-there-serene-papert.md`). The human's choices:
  - limits 10 MB, 100 pages, 300 chunks, 5 uploads a day for everyone, kept 24 h;
  - KB uploads in a second data source `uploads` in the same Managed KB.
- **9a-1 verified in the docs** (`datasheet-rag/runs/upload_setup.md`):
  - Managed KB filters and the reserved `_data_source_id` key;
  - the S3 data source's prefixes, sidecars and incremental sync;
  - the ingestion job fields;
  - presigned POST conditions;
  - cp314 Linux wheels for pdfplumber's dependencies.
  - A filter on `_data_source_id` is not shown in the docs, so a probe checks it after the console work.
- **9a-2 code built** (single agent):
  - `rag/uploads.py`: ids, file names, records and the one-at-a-time lock (DynamoDB or memory), presigned POST.
  - `rag/ingest.py`: check, parse, chunk, paced embed (40 a minute), store, KB hand-off, `run_upload`.
  - `rag/db.py`: `documents.source` / `title` / `expires_at`; searches that name no document read only curated
    rows; `store_upload_document`, `delete_expired_uploads`.
  - `rag/api.py`: `upload_id` on `/api/ask`, `start_upload`, `upload_status`.
  - `rag/kb.py`: curated data source filter, `start_ingestion`, `ingestion_status`.
  - `handler.py`: two upload routes and `ingest_handler`.
  - `rag/server.py`: local upload via PUT and a background thread (our pipeline only).
  - The page: upload control, progress, "Your PDF" option, "Open page" from the visitor's own copy.
  - `scripts/build_lambda.py` builds `build/ingest.zip` (46.5 MB) next to `lambda.zip` (22.8 MB);
    `scripts/call_api.py` has `upload` and `upload-status`.
  - Tests: `tests/test_uploads.py`, `tests/test_ingest.py`, and additions to the api, handler, kb, server, page and
    generate tests. 1,011 pass without Docker.
  - An upload's file name never reaches the prompt: its passages are labelled "Uploaded PDF (upload-<id>)".
- Problem: the Postgres tests skipped at first because Docker Desktop was not running. It is installed per user
  (`%LOCALAPPDATA%\Programs\DockerDesktop`), not in Program Files; Claude started it and `rag-pg`.
- **Code review** done and recorded (1 of 2). All 10 findings fixed:
  - a second local PUT can no longer start a second ingest;
  - a KB question refreshes a syncing upload, so the KB side becomes ready even when the page stopped polling;
  - the page keeps a ready status and the visitor's own datasheet choice while AWS managed indexes;
  - an ingest whose lock was taken by another upload stops;
  - no upload is sent to the KB, and no unfiltered KB search runs, without `KB_CURATED_DATA_SOURCE_ID`;
  - a local upload's Titan rows are not counted in a question's cost;
  - `count_chunks`, `strategy_counts` and `mean_chunk_tokens` count curated rows only;
  - the database is connected only after embedding;
  - expired uploads are also deleted when a question connects.
  - Two cleanups: the DynamoDB helpers are shared with `usage`, and the size message is written once.
  - 1,227 tests pass with Postgres; zips 22,758,591 and 46,457,682 bytes.
- **Console work done by the human** (all 10 steps). Two snags, both fixed:
  - `KB_ID` in `.env` held the KB's ARN (`Retrieve` takes it, the ingestion job calls do not); now the 10-character
    ID.
  - The `update-stage` line was refused because the stage still had the throttle of `GET /api/documents` (route
    removed in 7b); `delete-route-settings` for that key, then the line ran.
- **Claude's checks** (results in `runs/upload_setup.md`):
  - Aurora migration done: `source`, `title`, `expires_at` added; 4 curated documents, 797 chunks.
  - `_data_source_id` filter probe ($0.003): same 10 passages in the same order as unfiltered; the empty uploads
    source gives 0, so the filter is applied.
  - Free deployed checks: all 15 `limits` refusals right, page and redirect OK; S3 refused an 11 MB file sent with a
    real presigned POST (`EntityTooLarge`, 10,485,760). That used 1 of the day's 5 uploads.
  - `DEMO_ENABLED=false` on the upload routes not run (needs the human); covered by the handler tests.
- **Paid checks, the human's yes** (test PDF `agentic-ai-foundations.pdf`, AWS Prescriptive Guidance, 37 pages, 59
  passages; hidden from Git in `.git/info/exclude`; the human doubled both ask caps in the Lambda for the day):
  - 49 curated questions through KB `Retrieve` with the filter ($0.049): 45 identical to step 8; 4 differ at ranks
    5–10 only, and asked again with and without the filter ($0.008) the unfiltered lists vary too, so it is AWS's
    run-to-run variation. First correct rank unchanged on all 49.
  - The upload: ours ready in under 2 minutes, KB ready about 3.5 minutes later. The 3 questions on each pipeline
    cite the right pages (8, 18), and the LM35 question on the upload is refused on both. Without `upload_id`, the
    actor-model question is refused on both, so uploads stay out of the curated search. Spend about $0.08 in all.
- **Problem:** with the real IDs now in `.env`, 3 tests read them (a KB search got the curated filter; the ingest
  handler saw `kb_configured()` true). Fix: an autouse fixture in `tests/conftest.py` blanks
  `KB_CURATED_DATA_SOURCE_ID`, `KB_UPLOAD_DATA_SOURCE_ID` and `UPLOAD_BUCKET` in every test. 1,227 pass.
- **Explained in the chat:** what the Aurora migration is (three added columns, safe to re-run).
- **Page tidied** (the human asked for a cleaner, more professional look), `web/index.html` only:
  - the three steps keep their number and title only (step 2 is now "Search the datasheets");
  - the upload is a paperclip button inside the question box (limits in its tooltip), and its progress a chip inside
    the box;
  - the datasheet list and the pipeline toggle are in one options button ("All datasheets · Custom pipeline") that
    opens a small panel (closes on Escape, a click outside, or focus leaving it).
  - Checked in headless Edge at 1280 and 500 px; 1,227 tests pass. Not uploaded to S3 yet.
- **Step 9a walkthrough** written as a PDF at the human's request (not shown in the chat):
  `walkthroughs/Step9a_Walkthrough.pdf`, 10 pages (flow, AWS resources, code file by file, isolation, decisions,
  tests and review, results, snags, how to explain it, known limits). Built with ReportLab in a scratch venv, so the
  project's requirements are unchanged.
- Both zips are newer than every `.py` file, so the live Lambdas run the repo's code.
- **Closed:** the tidied page is live (equal to `web/index.html`; a first byte compare differed only because the
  local file was read in text mode, which drops the `
` of Windows line endings); the Lambda caps read 50 / 50 and
  uploads 5; merged as PR #22 (`7f605b9`).
- **Next:** 9b (feedback loop on both pipelines), in plan mode, when the human says so.

## 2026-10-24 — Session 23: step 8 finished and merged; refusal-detection fix; toggle renamed

This session ran past midnight (UTC and local), so its first half is logged under Session 22. In short:

- **Step 8 (Managed KB) finished:**
  - deployed KB pass 49/49 (q49 after the human raised the KB cap to 53, now back to 50);
  - code review 1 of 2, 8 of 10 fixed;
  - merged as PR #20 (`0bbe078`).
  - Results: ours R@5 0.977 against 0.860, citation hit 0.930 against 0.837, cost $0.0041 against $0.0012 a
    question; the KB never wakes Aurora.
- **Lost answer explained:** q21's first send was answered in Lambda but never reached the client, so it was resent
  and used a cap place. Where it was lost is not known; the API Gateway access log could show it, but the dev user
  cannot read it.
- **Refusal question:** the human asked why ours showed 5/6 unanswerable refused when Cycle 1 showed 6/6.
  - Only the frozen `gen_prefix_k10` run had 5/6, because of q44's reworded refusal.
  - So q44 was not a KB win.
  - Explained why Nova Lite rewords refusals (likely-text prediction, the "Sorry, I cannot" habit, long context,
    temperature 0 not fully repeatable).
- **Refusal-detection fix** (planned in plan mode, approved, built, reviewed, merged as PR #21 `919ac80`, deployed):
  - wider `is_not_contained`;
  - `scripts/rescore_refusals.py`;
  - the page shows reworded refusals under the notice.
  - Only q44 changed of 493 saved answers.
- **Toggle renamed** at the human's request: "Custom pipeline / AWS managed", with tooltips.
  - A visible "Search engine" label was added, then removed at the human's request; it stays as the group's
    `aria-label`.
  - On a phone the two buttons share the row.
  - Checked in headless Edge.
- **Step 8 walkthrough** written as a PDF for later reading: `AI-Eng Portfolio\P2 Walkthroughs\Step8_Walkthrough.pdf`.

Problems hit (what, why, fix):
- The first re-score dry run stopped on its own safety check.
  - Why: older Layer 7 rows keep label pages in `cited` for refusals of the "sentence, then only labels" kind.
  - Fix: the check now applies only to rows whose flag changes.
- The code review found three more problems:
  - "provided" was in both refusal patterns, so one phrase satisfied both;
  - an uncited partial answer would have been hidden by the notice;
  - the deployed summary was patched by hand, so `same_as_local` went stale.
  - All three were fixed. The rebuild moved our deployed `same_as_local` to 47/49 and 46/49.
- The walkthrough PDF was first saved inside the repo, and the secret scan blocks PDFs there. It was moved outside.
- A path too long for Windows stopped `pypdfium2` installing in a scratch venv. pdfplumber in the project venv was
  used to render pages instead.

Open:
- step 9a (PDF upload), in plan mode, when the human says so;
- the two catch-up walkthrough sessions (Cycle 1; Cycle 2 steps 1–7);
- the docs commit of this entry (waiting for the human's yes).

## 2026-10-23 — Session 22: step 8 planned (Managed Knowledge Base), 8a scripts written

- Nothing on AWS was touched; no paid call.
- The human asked what a Knowledge Base is, what `Retrieve` and `RetrieveAndGenerate` return, and how a system
  passes retrieved chunks to a model. Explained in the chat.
- Facts checked in the AWS docs on 2026-10-23:
  - Custom KBs on S3 Vectors are vector-only (no hybrid).
  - A new **Bedrock Managed KB** type exists:
    - always hybrid; AWS's own embedder and reranker, which cost nothing;
    - `Retrieve` only, with `managedSearchConfiguration`; no `RetrieveAndGenerate`;
    - $5 per GB of raw data a month, $1 per 1,000 `Retrieve` calls;
    - 600 `Retrieve` a minute;
    - `.metadata.json` sidecars on the S3 source;
    - available in us-east-1; Bedrock and AgentCore are on the Free plan list.
  - Automatic page numbers are documented only for OpenSearch Serverless and Aurora, not for the Managed KB.
  - boto3 1.43.111 already has `managedSearchConfiguration`.
- Decisions (the human):
  - **Option 2, the Managed KB**, because it answers "build your own or let AWS handle it".
  - AWS's managed embedder and reranker, default chunking and managed parser.
  - The KB's `Retrieve` feeds our `generate()`, so the answer step is identical and the test isolates retrieval.
- Plan approved (`C:\Users\muham\.claude\plans\plan-to-build-step-fluttering-quilt.md`): 8a ingest and page-number
  probe, 8b code (`rag/kb.py`, `pipeline` field in `api.ask`, toggle), 8c local eval, 8d deploy and deployed eval.
- Built so far:
  - `KB_*` settings and `PIPELINES` in `rag/config.py`;
  - `scripts/kb_prepare.py` (sidecars; `--split` for one PDF per page, needs `pypdf`);
  - `scripts/kb_probe.py` (one `Retrieve`, prints the metadata);
  - the console guide `datasheet-rag/runs/kb_setup.md`.
- 8a done:
  - The human made the bucket, the Managed KB (managed embedder, parser and default chunking, media indexing off,
    deletion safeguard off) and `rag-kb-query`, and put `KB_ID` in `.env`.
  - Sync: about 4 minutes, 4 of 4 PDFs and 4 metadata files.
  - The KB ARN is not shown in the AgentCore console; CloudShell `aws bedrock-agent get-knowledge-base` gives it.
- Probe ($0.001): page numbers come as `_excerpt_page_number`, the 1-based PDF position, as our `page` (checked
  against the parsed LM35). So the whole PDFs stay and the per-page split was dropped (`KB_PAGE_KEY`; `kb_prepare.py`
  simplified). Table chunks carry `_table_id`.
- 8b and 8c code built:
  - `rag/kb.py` (`retrieve`, `to_hit`, `answer_question`, `warnings`, CLI);
  - `pipeline` field in `api.ask`: the KB path never opens a connection and has its own cap kind `kb_asks`,
    `KB_DAILY_ASK_LIMIT`;
  - the handler logs `pipeline`; `kb` is in the Lambda zip;
  - the page toggle and `?p=kb`;
  - `pipeline.format_answer(result, warnings_fn=None)`;
  - `rag/eval/kb_eval.py`, `scripts/compare_pipelines.py`;
  - the deployed eval `--pass kb`; `call_api.py ask --pipeline kb`.
  - Tests: `test_kb.py`, `test_kb_eval.py`, plus KB cases in the api, handler, page and deployed-eval tests.
    836 pass (Docker off, 203 skipped).
- Paid so far: probe $0.001, one KB question $0.0012 ("4 V to 30 V", LM35 page 4, the KB's passage 9 of 10).
- Local KB eval run with the human's yes: $0.0588. Results in `datasheet-rag/runs/kb_compare.md`.
  - KB: R@5 0.860, MRR 0.800, citation hit 0.837. Ours (`gen_prefix_k10`): R@5 0.977, MRR 0.865, citation hit 0.930.
  - The gap is in table lookups and comparisons. The KB refused all 6 unanswerable questions (ours 5).
  - KB cost $0.0012 a question against ours $0.0023.
  - 7 ESP32 passages had no page number (not explained yet).
- 8d prepared: `build/lambda.zip` rebuilt with `kb.py` (22,747,984 bytes); the console steps are in
  `datasheet-rag/runs/kb_setup.md` ("Step 8d console steps").
- 8d console work done by the human (Lambda role policy, zip, `KB_ID` and `KB_DAILY_ASK_LIMIT=50`, page uploaded and
  invalidated).
- Deployed checks passed:
  - the served page equals the local file;
  - `limits` all refused, including the unknown pipeline (400);
  - one paid KB ask through the site, 200 in 2.5 s, LM35 page 4, $0.0012, with no `connect_ms` in the Lambda log.
- Deployed KB pass started with the human's yes (dry run $0.062, 17 minutes); the code review is running at the same
  time.
- Code review (1 of 2) done and recorded, 10 findings. 8 fixed, 848 tests pass:
  - a passage without a datasheet crashed `passage_label` (now "unknown datasheet, page unknown");
  - a page-less source linked `#page=None` (now the plain datasheet link);
  - `KB_DAILY_ASK_LIMIT` defaults to 50 when deployed, never off;
  - the KB place goes back only when the cost log shows nothing was paid;
  - the handler logs only a known pipeline name;
  - a falsy `pipeline` is a 400;
  - the KB plan uses `kb_managed` token means;
  - `pipeline.answer_warnings` is shared;
  - compare_pipelines uses `run_eval._read_csv`.
- Not fixed: `kb_eval` writes only at the end (a re-run costs $0.06); the second agent-runtime client in `kb.py`.
- The fixes are local only. The Lambda still runs the pre-review code, so the zip must be uploaded again after the
  deployed KB pass.
- Deployed KB pass: 48 of 49 answered (all 200), then the KB daily cap (50) stopped q49, as designed. $0.058.
  - KB: citation hit 0.837, 4 answerable refused, client p50 1,656 ms, no Aurora connect in any row.
  - Ours (step 7): 0.930, 2 refused, p50 1,088 ms.
  - q21's first send was answered in Lambda but never reached the client (40 s timeout), so it was retried and
    used the 50th place.
  - Results in `kb_compare.md` and `runs/results_deployed.csv`.
- Zip rebuilt with the review fixes (22,748,347 bytes), for the human to upload.
- 2026-10-24 (UTC):
  - The human uploaded it and raised `KB_DAILY_ASK_LIMIT` to 53. Claude checked the new handler is live (an unknown
    pipeline logs as "unknown").
  - q49 was asked: 200, a correct refusal. The deployed KB pass is complete: 49/49, citation hit 0.837, 6/6
    unanswerable refused, 43/49 same as local, p50 1,662 ms.
  - The lost q21 answer was explained to the human.
  - The human asked why ours shows 5/6 unanswerable refused when Cycle 1 showed 6/6. Only the frozen
    `gen_prefix_k10` local run has 5/6; the other Layer 7 setups and both deployed passes have 6/6.
    - The difference is q44's reworded refusal, which `is_not_contained` misses.
    - `kb_compare.md` was corrected: q44 is not a KB win, and refusals are a tie.
  - The human asked why Nova Lite rewords refusals. Explained: likely-text prediction, the "Sorry, I cannot" habit,
    the long k = 10 context, and temperature 0 not being fully repeatable.
    - Claude recommended a detection-only fix: wider `is_not_contained` plus a free re-score of the saved runs, no
      prompt change, as its own small step before 9a. Not decided yet.
  - Step 8 PR #20 merged (`0bbe078`).
  - The step 8 walkthrough was written as a PDF at the human's request (9 pages: resources, code, decisions, tests,
    review, results, interview answers). It is outside the repo, in `AI-Eng Portfolio\P2 Walkthroughs\`, because
    the secret scan refuses PDFs inside it.
  - The refusal-detection fix was planned:
    - wider `is_not_contained` (no valid citation, plus a missing-information phrase that names the
      datasheets/passages);
    - `scripts/rescore_refusals.py` for a free re-score;
    - tests and docs.
    - A scan of all 493 saved answers found exactly one uncited non-refusal (`gen_prefix_k10` q44).
    - Plan approved by the human; built the same day (single agent, no paid call).
  - Refusal-detection fix built:
    - `generate.is_not_contained` has a third rule (no valid source, plus `_MISSING`, plus `_SOURCE_MATERIAL`).
    - `scripts/rescore_refusals.py`.
    - Tests: 15 new cases in `test_generate.py`; `test_rescore_refusals.py` (6). 869 pass.
  - The first dry run stopped on its own safety check: older Layer 7 rows of the "sentence, then only labels" kind
    keep their label pages in `cited`. Those were refusals already, so the check now applies only to a row whose
    flag changes.
  - Re-score applied (`--write`): only `gen_prefix_k10` q44 changed. Unanswerable refused 0.833 to 1.000; citation
    hit unchanged; a second run finds nothing.
  - Docs updated:
    - `kb_compare.md` (6/6 against 6/6);
    - dated notes in `eval_review.md`, `cycle1_summary.md`, `deployed_eval.md`;
    - `CLAUDE.md`.
  - Code review (1 of 2) done and recorded: 9 findings, 8 fixed.
    - "provided" sat in both patterns, so "is not provided with short-circuit protection" counted as a refusal;
      it was removed from the source pattern.
    - Curly apostrophes, "isn't mentioned" and "cannot be determined" are now matched.
    - The page shows a reworded refusal's own words under the notice, so an uncited partial answer is not hidden.
    - The deployed summary is rebuilt with `deployed_eval.summarise`, not patched. `same_as_local` was stale and is
      now 47/49 (first) and 46/49 (cached).
    - The re-score reuses `deployed_eval._flag` / `_answer` and keeps each file's own header.
    - The 9th, the live Lambda on the old rule, is fixed by the zip upload.
    - 879 tests pass; the docs quoting same-as-local were updated.
  - Zip rebuilt (22,748,983 bytes); `web/index.html` changed too.
  - The human asked for a clearer toggle and chose "Search engine: Custom pipeline / AWS managed" with tooltips. The
    API values are unchanged. Checked in headless Edge at 1280 and 500 px.
  - PR #21 merged (`919ac80`).
  - Claude checked the deployment: Lambda code size 22,748,983 bytes, the served page equals the local file, the
    free refusals unchanged, and the KB cap is 50.
- `.env.example` lists `KB_ID`, and the Lambda's `KB_ID` and `KB_DAILY_ASK_LIMIT`. No bucket name, KB ID or
  account ID is in any repo file (checked).
- `CLAUDE.md` updated: a step 8 entry in Current status, the design row and step 8 outline now describe the Managed
  KB, and the teardown list names the KB resources.

## 2026-10-23 — Session 21: plan for upload, KB pipeline and the cost fix; step 7b built

- Nothing on AWS was touched.
- The human asked how to add PDF upload to both pipelines. Explained: one `ingest_pdf` reusing parse, chunk and load; ingestion in the background because Titan's 60 a minute makes a datasheet take minutes (past API Gateway's 30 s); presigned S3 upload and an ingest Lambda when deployed; uploads private, out of the curated search, deleted after a TTL, and capped.
- Decisions (the human):
  - Step 8 builds the whole KB pipeline, identical to our hosted one, on the same page with a **toggle** (Ours / Knowledge Base); then both are tested and the results saved.
  - Step 9 adds **upload first, then feedback**, to both pipelines, then tests both again (9a, 9b, 9c). This replaces the 2026-10-22 order (feedback on KB, then on ours).
  - The Aurora cost risk is closed first, as step 7b, with fixes 1 to 5: check requests before connecting; delete `GET /api/documents` (reachable by anyone through `SITE_URL` or the `execute-api` address); daily counter in DynamoDB; lower cap; off switch.
- `CLAUDE.md` updated: status "Next" and plan change, decisions table, Cycle 2 steps 7b, 8 and 9, teardown checklist, definition of done.
- Step 7b (cost fix) planned and built (single agent), on the same day:
  - Plan approved by the human: cap 50 a day, off switch as the Lambda variable `DEMO_ENABLED`.
  - A `POST /api/ask` now goes: off switch, route, JSON, question checks (`api.check_ask`, datasheets from
    `config.DOCUMENTS`), daily cap in DynamoDB (`rag/usage.py`, one conditional `UpdateItem` per question), and
    only then Aurora. `api.ask(payload, open_conn, answer_fn=None, counter=None)` opens the connection itself.
  - `GET /api/documents` removed from the Lambda (the local server keeps it). The Aurora counter (`api_usage`
    functions) removed from `rag/db.py`; the table stays on Aurora, unused.
  - Scripts: `call_api.py` lost `documents` and `cors`, `limits` checks more refusals, `usage` reads DynamoDB;
    `invoke_lambda.py check` sends a free empty question; the deployed eval plan reads DynamoDB.
  - New `tests/test_usage.py` (9); handler and API tests check that refused requests never connect.
    799 tests pass (203 skipped: Docker was off).
  - Code review done and recorded (1 of 2): 9 of 10 fixed (details in `datasheet-rag/runs/cost_fix.md`).
  - Checked on the AWS pages: DynamoDB on-demand $0.625 per million writes, $0.125 per million reads (us-east-1);
    the free tier covers provisioned capacity only; TTL deletes are free; DynamoDB is on the Free plan's list.
  - Problem: the zip build stopped with "imports rag modules that are not packed: usage". Why: the build script
    packs only the modules on its list. Fix: `usage` added to `RAG_MODULES` in `scripts/build_lambda.py`.
    `build/lambda.zip` is 22,743,889 bytes.
  - Problem: the chat's connection to the Claude service dropped once mid-reply ("API error"). Nothing in the
    project was affected; work carried on.
- Step 7b console work done by the human (CloudShell confirmed `RouteSettings` no longer lists `GET /api/documents`),
  then Claude's deployed checks, all passed (details in `datasheet-rag/runs/cost_fix.md`):
  - Refusals through `SITE_URL` (404, 400, 413, 415) in 0.13–0.30 s; `invoke_lambda.py check` 400 in 1.55 ms.
  - No request line had `connect_ms`; the human saw `ServerlessDatabaseCapacity` stay at 0.
  - Cap: with today's item set to 50, an ask got 429 `"daily"` and no connect; the count stayed 50.
  - Off switch: 503 `"off"` through `SITE_URL` and the `execute-api` address.
  - Paid: q01 (cached) 200 in 20.6 s with Aurora resuming, "35 V" citing LM35 page 4, $0.0003; count 1 of 50.
  - Problem: the 429's log line was missing on the first look. Why: CloudWatch lines can take a minute to arrive
    (known from step 7). Fix: read the logs again a little later; it was there, with no `connect_ms`.
  - The step 7 cost risk is closed. Step 7b spend $0.0003. `CLAUDE.md` marks step 7b DONE (status and outline)
    and the step 7 cost risk closed.
- Step 7b merged by the human as PR #19 (`23161dc`).
- New rules from the human (written into `CLAUDE.md`): commits of only `CLAUDE.md`/`progress.md` skip the tests;
  after each build, Claude teaches its code step by step in simple language; a future session walks through the
  whole existing pipeline (files, functions, flow, decisions, AWS services) so the human can defend it to employers.
  Console guides stay short; after the console work is checked, Claude explains in the chat what was done and why.
- Still open: step 8 (KB pipeline) in plan mode when the human says so.

## 2026-10-22 — Session 20: review of the feedback-driven RAG design

- Done: read the human's design PDF `feedback_driven_rag_aws_design.pdf` (repo root; its companion ZIP is not in the repo) and reviewed it against this project. No code changed and nothing on AWS was touched.
- Review, in short:
  - Kept: user feedback is a claim, not a fact; human approval before publishing; a saved record per answer (`answer_id`); regression cases per correction; a separate correction index queried on its own.
  - Does not fit as written: datasheets are always the source of truth, so most feedback needs a diagnosis (retrieval miss, misread, false refusal, out of scope) rather than a correction document. A correction must cite the datasheet page it was checked against, or page-level citations break. Corrections on the KB would make the step 8 comparison unfair unless they are off for it. Five DynamoDB tables, EventBridge, Step Functions and reviewer endpoints with Cognito are too much for a one-reviewer demo; a local review CLI removes the need for a login system. A public `/api/feedback` adds a write path while the Aurora cost risk is still open; a DynamoDB table would not wake Aurora and could also hold the daily counter.
  - Proposed order: fix the cost risk first, then step 8, then the feedback loop as its own step (a: `answer_id`, saved record and `POST /api/feedback`; b: review CLI with diagnosis; c: correction store citing the datasheet page; d: `correction_cases.jsonl` before/after plus the 49 for regressions). Report and teardown would each move down by one.
- Explained the full flow to the human step by step (ask and save the record, 👎 feedback, review, diagnosis, correction, publish, checks, report, retract), using q08 as the example.
- Decision (the human): the feedback loop is built **after** the step 8 comparison is finished and tested, so the comparison results are not skewed: first on the **Knowledge Base pipeline** (9a), then on **our pipeline** too (9b). Claude first recorded 9b as optional; the human corrected that, it is planned. Added to `CLAUDE.md` as Cycle 2 step 9 (status line, decisions table, step outline, teardown checklist, definition of done); report and teardown are now steps 10 and 11.
- Still to confirm in the step 9 plan: review by local CLI and DynamoDB for feedback (both recommended).
- Problem: the pre-commit secret check failed on the untracked `feedback_driven_rag_aws_design.pdf` (PDFs in the repo root must not be committed). Why: it sits in the repo root and was not ignored. Fix: added it to `.gitignore`, next to `Project2_Study_Guide.pdf`.
- Still open: the Aurora cost risk (first), then step 8, then step 9a, then 9b.

## 2026-10-18 — Session 19: Cycle 2 step 7 (Deployed evaluation), in progress

- Plan approved (single agent). Three runs through `SITE_URL`: `first` (49 questions; rerank scores not yet in Aurora), `cached` (the same 49 again), `cold` (3 trials, 10 minutes idle before each, q01). The long-idle trial (a night idle) is optional, for the human. Retrieval recall is not re-measured: the API returns only the cited sources, and step 3 showed the same candidates on both databases.
- Built: `rag/eval/deployed_eval.py` (`plan`, `run`, `cold`, `logs`, `summary`), `tests/test_deployed_eval.py` (36, offline), and the `DEPLOYED_*`, `LAMBDA_*`, `HTTP_API_*` and `AURORA_USD_PER_ACU_HOUR` settings in `rag/config.py`. 968 tests pass.
  - Questions go 21 s apart. A 429, a gateway 503/504 or no answer waits 60 s and retries, at most 3 times. The daily-limit 429 stops the run. Rows are appended as answers arrive, and a re-run skips the questions already answered.
  - `logs` reads `/aws/lambda/datasheet-rag` with the dev user's `logs:FilterLogEvents`. It groups lines from START to REPORT per stream and matches each request to a row by time. A match is checked by equal `timings_ms`, so no redeploy was needed to add request ids.
- Prices checked on the AWS pricing pages today (us-east-1): Lambda x86 $0.0000166667 per GB-s and $0.20 per 1M requests; HTTP API $1.00 per 1M; Aurora Serverless v2 $0.12 per ACU-hour (Standard; express configuration is not priced separately on the page).
- Dry run (free, cost log unchanged): 0 embeds, 47 rerank calls (2 questions were cached from earlier steps), 49 answers, $0.107, 17 minutes; the daily cap was at 3 of 300.
- The human approved all three runs (about $0.12, about 65 minutes). All three ran from 15:46 to 16:52 UTC: 101 asks, all 200, no retries. Spend: first $0.1071 (same as the estimate), cached $0.0131, cold $0.0009.
- `logs` matched 101 of 101 rows to a Lambda request with equal timings. The first read missed the last cold trial, because CloudWatch had not stored its lines a minute after the call; a second read matched it.
- Bug found in `summary` and fixed: the three cold trials ask the same question, and keeping the last row per id counted them as one. Cold rows are now all kept, and a test covers it.
- Results so far (`runs/results_deployed.csv`):
  - citation hit 0.930 first / 0.953 cached (local 0.930); answerable refused 2 of 43 (q24, q33, as locally); unanswerable refused 6 of 6 (local 5 of 6: q44's reworded refusal is now the fixed sentence).
  - Per question, client p50 1.09 s (first, real rerank 259 ms) and 0.83 s (cached).
  - Cold, after 10 minutes idle: 21.1–21.7 s, all 200. Aurora resume 17.3–18.1 s and Lambda init about 1.2 s, under API Gateway's 30 s.
  - Model cost per query $0.00219 new and $0.00027 cached; Lambda $0.000009 warm and $0.00017 cold (it is billed while it waits for Aurora); HTTP API $0.000001.
- Differences from the local answers: q22 now cites the right page (51); q25 lost page 19 in the first pass and has it back in the cached one; q30 has one extra citation. The first and cached passes had the same rerank scores and still differ on q25 and q30, so Nova Lite is not fully repeatable at temperature 0.
- Code review done and recorded (1 of 2), 8 of 10 fixed:
  - pacing after a retry;
  - `IncompleteRead`;
  - the daily cap read from config and checked before a run;
  - the local invalid labels;
  - one read of the pass file;
  - one sort of the Lambda requests;
  - 0 attempts;
  - a warning for retried questions.
  - None of them changed this run's numbers. 979 tests pass.
- `runs/deployed_eval.md` written. CLAUDE.md status updated.
- The human read Aurora's `ServerlessDatabaseCapacity` in CloudWatch for 15:00–17:00 UTC: 0.463 and 1.155 ACU averages, so 1.619 ACU-hours, $0.194, or $0.0019 per ask. At demo traffic Aurora costs about as much as Bedrock, because each wake-up keeps it awake for at least 5 minutes. Total per question: $0.0041 new, $0.0022 cached. `summary --aurora-acu-hours 1.6186` written.
- Step 7 is done and merged as PR #18 (`d41d176`). Open: an optional long-idle trial.
- **Cost risk found while discussing the results (to address first next session, the human's choice).** Anyone can keep Aurora awake:
  - every API request connects to it, even an empty question, because `handler.py` connects before the question is checked;
  - the daily cap is counted in Aurora, so it cannot prevent this.
  - Bound: about $1.50–3 a day realistically and $11.52 a day at most (the 4 ACU limit), plus about $0.70 a day of capped questions. It can be stopped in the console within a minute.
  - Options (in `CLAUDE.md`, step 7): check the question before connecting; remove `/api/documents`; move the daily counter out of Aurora; pause the demo (route throttles to 0, VERIFY, or delete the `$default` stage); tear down.
- Claude explained to the human what an API Gateway stage is. Deleting `$default` stops every request before Lambda, but loses the stage's throttling and access-log settings. Throttles at 0 are easier to undo.

## 2026-10-18 — Session 18: Cycle 2 step 6 (Frontend), code built, waiting for the console work

- Plan approved. Decisions (the human):
  - **CloudFront in front of a private S3 bucket, with OAC.** The AWS docs (checked today) say S3 website endpoints are HTTP only and public only.
  - **Same origin.** CloudFront sends `/api/*` to API Gateway, so the page is unchanged and the API's CORS is cleared.
  - **Vendor PDF links, no PDFs in S3.** The datasheets forbid republishing: TI says "Other reproduction and display of these resources is prohibited", and Toshiba says "may not be reproduced without prior written permission".
  - The human uploads in the console.
- CloudFront Free flat-rate plan checked: $0, no overage charges, 1 M requests and 100 GB a month, 5 cache behaviors.
- Built:
  - `config.DOCUMENTS` `url` for each datasheet;
  - `api._pdf_url(name, file)` (local copy, then vendor, then None);
  - the server's allow-list keeps only `/pdfs/` paths;
  - `web/index.html` handles API Gateway's and CloudFront's own errors, shows no retry on the daily limit, and shows "Loading datasheets…";
  - `call_api.py --base site` and `page`;
  - 7 new or changed tests.
- 721 tests pass. Docker was not running, so 207 database tests were skipped. `build/lambda.zip` rebuilt.
- Vendor files: ESP32 and LM35 are byte for byte ours. ST (connection reset, timeout) and Toshiba (403) refuse scripted downloads, so the human checks them in a browser. Toshiba's product page lists the file as 1046 KB, the same size as ours.
- The human confirmed in a browser that the ST and Toshiba vendor links serve the same documents as ours, so all four `url`s stay. The `config.py` comment and step 0 of the guide record this.
- S3 bucket namespace: **Global**. The account regional namespace (added March 2026) puts the account ID in the bucket name, which then shows up in the origin settings and the bucket policy. The guide's step 2 now says so.
- CloudFront distribution `datasheet-rag-web` created by the human:
  - **Pay-as-you-go**, because the wizard offered no plan choice. The console shows the free tier: 1 TB, 10 M requests and 2 M Function invocations a month; after that $0.01 per 10,000 HTTPS requests.
  - **WAF off** (about $14 a month).
  - Settings: private S3 access (OAC), recommended origin settings, recommended S3 cache settings.
- Console work done by the human: zip uploaded, bucket, distribution, API origin, `/api/*` behavior, CORS cleared, `SITE_URL` in `.env`.
  - `SITE_URL` was first entered without `https://`, as the console shows it. `call_api.py` now adds `https://` when it is missing, and the human also fixed `.env`.
- Free deployed checks through CloudFront, all passed:
  - page 200, HTML, the right title; `http://` gets a 301 to `https://`;
  - `/api/documents` 200 in 18.7 s (Aurora waking), 4 datasheets, each with its vendor link (so the new zip is live);
  - limits: 404 / 400 / 413 / 415;
  - CORS cleared: a preflight from another origin gets 404, with no allow-origin header;
  - the throttle still gives 429 through CloudFront.
- Paid ask through CloudFront, approved by the human: "What is the absolute maximum supply voltage of the LM35?" gave 200 in 0.91 s, "35 V [5]", citing LM35 page 4 with the TI link `#page=4`, for $0.0003. The human asked from the page in a browser, and "Open page" opened the vendor PDF. Results table and findings are in `datasheet-rag/runs/frontend_deploy.md`.
- Code review (1 of 2) done and recorded, 5 of 8 findings fixed:
  - no "Try again" on a 4xx other than a throttling 429;
  - deployed, `_pdf_url` always gives the vendor link (new test);
  - `call_api.py page` no longer crashes and needs `--base site`;
  - wording about the revisions;
  - long lines.
- Reported, not changed: vendor revision drift; the Toshiba link may download instead of opening at the page; every page load wakes Aurora through `/api/documents`. Details in `datasheet-rag/runs/frontend_deploy.md`.
- 722 tests pass (207 skipped without Docker). Zip rebuilt (22,687,072 bytes).
- The human uploaded the zip and the page and invalidated; Claude checked that CloudFront serves the new page.
- Page loads woke Aurora:
  - explained to the human, with the cost: cents for normal use, about $20 over two weeks if a bot kept Aurora from pausing (at about $0.12 per ACU-hour, a third-party figure);
  - the human chose option A: the four datasheets are written into `web/index.html` as `<option>`s, and the page no longer fetches `/api/documents`;
  - new `tests/test_page.py` (3 tests) keeps them equal to `config.DOCUMENTS`;
  - 932 tests pass with Docker.
- Toshiba link checked by the human: it opens in the browser at the cited page.
- First re-upload check: CloudFront still served the earlier page. Its S3 object was last modified at 14:39:38 UTC, which is before the option A change, so the human uploads `index.html` again and invalidates again.
- Second upload at 14:55:50 UTC, plus a third invalidation: `/` and `/index.html` now have the same MD5 as the local file (`9dbc408c…`), and the list is in the page. Invalidations used so far: 6 paths (1,000 a month are free).
- Step 6 is finished and ready for the human's PR. Spend $0.0003.
- Open:
  - the code review;
  - the full test run with Docker before the PR.

## 2026-10-17 — Session 17: Cycle 2 step 5 (API Gateway), code built, waiting for the console work

- Plan approved by the human. Decisions:
  - **HTTP API**, not REST. Verified in the AWS docs: per-route token-bucket throttling with a fractional rate, a 30 s integration timeout that cannot be raised, no usage plans or quotas, and CORS preflights answered by API Gateway.
  - **The reranker stays on.** `POST /api/ask` is throttled to rate 0.05 (one every 20 s), burst 3, to match the 3-a-minute Rerank quota. `GET /api/documents` and the stage default get rate 1, burst 5.
  - **A daily cap of 300 questions per UTC day, counted in Aurora.** AWS says REST usage-plan quotas must not be relied on to control costs. Worst case about $0.70 a day.
  - CORS origin `http://localhost:8000` as a placeholder. The browser test from the real page moves to step 6.
- Built:
  - `rag/db.py`: table `api_usage (day, asks)`, `take_daily_ask(conn, limit, day=None)` (one atomic upsert that refuses at the limit), `daily_asks`.
  - `rag/config.py`: `API_DAILY_ASK_LIMIT` from the environment (0, off, locally).
  - `rag/api.py`: `ask` counts a question only after every check passes, and answers 429 `DAILY_LIMIT` when the cap is reached (503 if the database is lost while counting).
  - `scripts/call_api.py`: `documents`, `ask --yes`, `cors`, `limits`, `throttle`, `usage`, with no AWS key except `usage`.
  - 10 new tests (3 in `tests/test_db.py`, 7 in `tests/test_api.py`). 921 tests pass.
- `api_usage` created on Aurora with `db.create_schema` (free). `build/lambda.zip` rebuilt (22,686,211 bytes).
- Console steps for the human are in `datasheet-rag/runs/api_gateway.md`. `CLAUDE.md` updated: step 5 status, and the API and its access log group added to the teardown checklist.
- At the human's request, `runs/api_gateway.md` now walks through each page of the HTTP API "Build" wizard (integrations, routes, stages, review).
- Console finding: the HTTP API Throttling page can set the stage's default route throttling, but not per-route limits ("Use the CLI or an SDK to create custom route settings"). The two route limits are set with `aws apigatewayv2 update-stage --route-settings` in CloudShell, run by the human; `runs/api_gateway.md` step 4 updated. The first try, pasted as two lines joined by `\`, failed with "Unknown options: {...}"; the guide now gives it as one line, plus a `get-stage` check. The CORS table in the guide now lists Expose-Headers as empty.
- Console work done by the human (HTTP API `datasheet-rag-api`, routes, throttling via CloudShell, CORS, access logs, `API_URL` in `.env`). Free deployed tests, details in `datasheet-rag/runs/api_gateway.md`:
  - documents 200 (19.65 s with an Aurora resume); unknown route and wrong method 404 from API Gateway; 501 characters 400, 20 KB 413, form body 415;
  - CORS saved with an empty allow list (values typed but not added with **Add**); the human is fixing it;
  - the `/api/ask` throttle (0.05/s, burst 3, stored correctly per `get-stage`) is loose: 20 of 28 requests got through in 60 s. The human chose to accept it as best effort, so the daily cap of 300 is the exact spend guard;
  - 2 of 12 simultaneous `documents` requests got 503 from API Gateway with no Lambda log line, most likely the account's 10-run concurrency limit (not confirmed).
- CORS fixed by the human and re-tested: allow headers for `http://localhost:8000`, none for another origin. The human found the 429 lines in the access log.
- Paid checks (approved): the question "What is the maximum supply voltage of the LM35?" got 200, "30 V", LM35 page 4, in 3.68 s. It cost $0.0023, not $0.0003, because Claude left out "absolute" from the frozen q01 text, so nothing was cached. 30 V is the recommended operating maximum (the absolute maximum is 35 V). With `API_DAILY_ASK_LIMIT=1`, the same question got 429 `DAILY_LIMIT` with no cost lines in the Lambda log; the human sets it back to 300. Step 5 spend: $0.0023.
- Code review done and recorded (1 of 2). 4 of 8 findings fixed: a Bedrock throttle gives the cap's place back (`db.release_daily_ask`), the daily-limit 429 has `"limit": "daily"` for the page, no f-string SQL, `--count` must be 1 or more. 924 tests pass. `build/lambda.zip` rebuilt (22,686,478 bytes).
- The human uploaded the new zip (size checked: 22,686,478 bytes), set the limit back to 300, and merged PR #16 (`e0ac474`); CI passed.
- Open: Cycle 2 step 6 (Frontend), in plan mode, when the human says so. (free ones first, then q01 and the daily-cap check, under $0.001), the code review and the PR.

## 2026-10-17 — Session 16: Cycle 2 step 4 (Lambda), code built, waiting for the console work

- Plan approved by the human. Decisions: the dev user may invoke this one function and read its logs, so Claude runs the deployed tests; the deployed function writes to the Aurora caches (`rag_app` owns the tables). Single-agent build.
- Built:
  - `rag/config.py`: `RUNS_DIR` from `RAG_RUNS_DIR`; `AURORA_CONNECT_TIMEOUT_S`, `AURORA_CONNECT_ATTEMPTS`, `AURORA_RETRY_PAUSE_S` and `RERANK_MIN_INTERVAL_S` from the environment; new `BEDROCK_MAX_ATTEMPTS` (default 10), used by the three Bedrock clients. Defaults unchanged, so local runs behave as before.
  - `datasheet-rag/handler.py`: `lambda_handler` reads HTTP API 2.0 and REST 1.0 events, routes `POST /api/ask` and `GET /api/documents` to `rag.api`, keeps one connection while warm, answers 503 "the database is waking up" when Aurora does not answer, and prints one JSON log line per request (route, status, timings, spend).
  - `scripts/build_lambda.py`: `build/lambda.zip` with the Linux wheels (22.7 MB zipped, 44.3 MB unzipped); checks that every `rag` module the packed files import is packed. `build/` is gitignored.
  - `scripts/invoke_lambda.py`: calls the deployed function; `ask` needs `--yes`.
  - `tests/test_handler.py`: 26 tests, offline. 905 tests pass.
- Verified: psycopg-binary 3.3.6 has a cp314 manylinux wheel, so the function runs on `python3.14`. The zip ran in `public.ecr.aws/lambda/python:3.14` against the local database: documents 200, empty question 400, init 2.3 s.
- Console steps for the human are in `datasheet-rag/runs/lambda_deploy.md`.
- Console work done by the human: role, function, environment and dev user invoke policy. Lambda's "Concurrent executions" quota is 10, so no reserved concurrency was set; step 5's API Gateway throttling is the guard.
- First deployed call: "No module named 'handler'". The function's code size was 299 bytes, the console's default stub, so the zip upload had not been saved. The human re-uploads. Also fixed: `scripts/invoke_lambda.py` now puts `datasheet-rag` on `sys.path`, as the other scripts do.
- Deployed tests after the re-upload (approved by the human; $0.0026; details in `datasheet-rag/runs/lambda_deploy.md`):
  - cold call with Aurora paused: init 0.96 s, connect 17.9 s, 19.5 s round trip, inside API Gateway's 30 s;
  - warm call 4.6 ms in the function;
  - q01 (cached): "35 V", LM35 page 4, $0.0003;
  - a new question: 1.05 s in the function, and the Aurora caches grew by 1 vector and 30 rerank scores;
  - answer-quality fault seen: "output impedance of the LM35" was answered "0.5 Ω for a 1-mA load", which joins two different datasheet statements (0.1 Ω for 1 mA on page 1, 0.5 Ω typical on page 13). Not a Lambda fault; noted for step 7.
- Code review done and recorded (1 of 2). 7 of 10 findings fixed (list in `datasheet-rag/runs/lambda_deploy.md`). The main one: the handler kept a connection open across warm calls, and Aurora Serverless v2 does not pause while a user connection is open (confirmed in the AWS docs), so the cluster could have stayed awake and billing. Now each request opens and closes its own connection. Also: stage names stripped from the path, a JSON 500 for any failure, Bedrock connect/read timeouts (`BEDROCK_CONNECT_TIMEOUT_S` 5, `BEDROCK_READ_TIMEOUT_S` 20 in Lambda), neutral error messages and `{"cost": ...}` log lines when `config.DEPLOYED`, pins read from `requirements.txt`. 911 tests pass. The zip was rebuilt.
- Re-test after the human's re-upload (q01 approved; $0.0003):
  - warm calls now connect per request in 48–178 ms;
  - after 7 idle minutes the connect took 18.7 s, so Aurora had paused;
  - q01 correct;
  - the two `{"cost": ...}` lines are in CloudWatch.

  Step 4 spend in total: $0.0029. A first CloudWatch filter returned nothing because the lines were not searchable yet; reading the log group a little later showed them.
- Merged by the human as PR #15 (`3802ca5`).
- Open: Cycle 2 step 5 (API Gateway), in plan mode, when the human says so.

## 2026-10-17 — Session 15: Cycle 2 step 3 (load the data into Aurora), code built

- Plan approved by the human. Decisions: only the frozen `fixed_400_prefix` goes to Aurora (797 rows; the experiments stay local), and only `embedding_cache` is copied (3,486 vectors, including the 49 question vectors), so the load makes no Titan calls. `rerank_cache` stays local, so step 7 measures real rerank latency and cost. Single-agent build.
- Built:
  - `rag/db.py`: `connect(schema=None, target=None)`, where `target` overrides `DB_TARGET` so one process can hold both databases; `embedding_rows` (keyset pages of the cache), `embedding_counts`, `database_size`.
  - `rag/copy_cache.py`: `copy_embeddings(source, dest, batch=500)` copies only the vectors the destination lacks. `python -m rag.copy_cache` prints counts, `--run` copies local to Aurora.
  - `scripts/show_db.py`: `--strategy` (repeatable) to expect only those strategies; prints cache counts and the database size.
  - `scripts/compare_targets.py`: hybrid top 30 for the 49 questions on local against Aurora, compared as (document, page, text hash); it stops if a question vector is missing, so no paid call.
  - Tests: `tests/test_copy_cache.py` (7, two local throwaway schemas), 3 more in `tests/test_db_connect.py`. 879 tests pass.
- Local baseline: `fixed_400_prefix` 797 rows (the plan's 805 was a wrong guess), 3,486 cached vectors, database 141 MB, 0 uncached questions.
- Claude explained to the human what goes to Aurora and why: the loader rebuilds the chunks from the parsed files and takes each vector from the target database's cache, so the cache is copied first; `rerank_cache` stays out so step 7's numbers are real; "frozen" means the Layer 8 settings fixed in `rag/config.py` and asserted by a test. Copying the `chunks` rows directly was mentioned as an equal alternative; the human kept the plan.
- Aurora run, approved by the human (details in `datasheet-rag/runs/aurora_load.md`):
  - copy: 3,486 of 3,486 vectors in 44 s (Aurora woke in about 18 s);
  - load dry run: 0 paid calls; load: 797 rows, 0 embedded, 12 s; a second load kept 797;
  - `show_db --strategy fixed_400_prefix`: OK, 1024 dims, 38 MB;
  - `compare_targets.py`: 49 of 49 questions give the same 30 hybrid candidates on both databases;
  - the cost log stayed at 3,122 lines.
- Code review done and recorded (1 of 2). Fixed 4 of 9 findings: cache paging now follows the primary key order, clear messages when either database cannot be reached (`copy_cache`, `compare_targets`), the bad-target error names both sources, and `show_db` on Aurora expects `DEFAULT_STRATEGY` without `--strategy`. Not changed: `rerank_cache` left out (the human's decision), tie order in the compare (49/49 matched), one extra round trip per copy batch, and two findings that were wrong (no connection leak; `CLAUDE.md` was already updated). 879 tests pass. Re-checked on Aurora: a second copy copied 0, and `show_db` without flags says OK.
- Aurora's size went from 38 to 45 MB after the second load: replaced rows stay on disk until Postgres vacuums them. Still far under 1 GB.
- Paid question on Aurora, approved by the human: q01 answered "35 V", citing LM35 page 4 (correct). Search 312 ms, rerank 1,315 ms (real call), answer 690 ms; $0.0023.
- Merged by the human as PR #14 (`04b54cc`).
- Open: Cycle 2 step 4 (Lambda), in plan mode, when the human says so. From step 2: the Lambda needs a shorter connect timeout and fewer attempts than the local 3 × 60 s, to fit API Gateway's 29 s.

## 2026-10-17 — Session 14: Cycle 2 step 2 (data access layer), built

- Claude explained the two ways to reach Aurora (direct IAM-token connection, Data API) and Postgres schemas (`public` vs the throwaway `test_...` schemas, `search_path`).
- Step 2 plan approved by the human. Decision: **direct IAM-token connection, no Data API backend.** The Data API was needed only to keep Lambda out of a VPC, and the express cluster has no VPC. Single-agent build.
- Built so far:
  - `rag/config.py`: `DB_TARGET` (`local` by default, or `aurora`), `AURORA_CONNECT_ATTEMPTS` (3), `AURORA_CA_BUNDLE` (empty means botocore's `cacert.pem`). `AURORA_CLUSTER_ARN` and `AURORA_SECRET_ARN` removed; `.env.example` updated.
  - `rag/db.py`: `connect()` picks the target. `_connect_aurora()` (moved from the smoke script) makes a fresh token, connects with `verify-full`, a 60 s timeout, and retries with a new token. An unknown target or an empty `AURORA_HOST` raises `ValueError`. `DATA_API_SMOKE` removed; `server_info` keeps its SQL.
  - `scripts/aurora_smoke.py`: `direct` and `resume` use `db.connect()`; the `data-api` command is gone.
  - `tests/test_db_connect.py`: 8 offline tests with fake `psycopg.connect` and `boto3`. The Data API statement test in `tests/test_db.py` was removed. 867 tests pass locally.
- Aurora run, approved by the human:
  - `DB_TARGET=aurora pytest tests/test_db.py tests/test_search.py`: 184 passed, none skipped, in 216 s.
  - `aurora_smoke.py direct`: OK; connected in 0.7 s because the cluster was already awake from the tests.
  - Afterwards: 0 test schemas left on Aurora, 0 tables in `public`.
  - No Bedrock calls; only Aurora capacity time.
- The human asked whether to be logged into the console as IAM or root for the run. Neither is needed: the code uses the dev IAM user's access key in `~\.aws\credentials`, not the browser session.
- Problem (small): a one-line `python -c` check with SQL quotes failed in PowerShell. PowerShell read `count(*)` as a command because of the escaped quotes. Fix: ran it from Git Bash instead.
- `CLAUDE.md` updated: Current status, the Cycle 2 database row of the design table, the repo layout, step 2 in the outline.
- Code review done and recorded (1 of 2). 9 findings: 7 fixed, 2 reported.
  - Fixed:
    - a 5 s pause between connect attempts (`AURORA_RETRY_PAUSE_S`). Without it, a refused connection while the cluster wakes used up all 3 attempts in milliseconds;
    - each failed attempt is logged as a warning, so a resume timing shows its retries;
    - the RDS client is built once (`_rds_client`, cached);
    - the connection is closed if setting the schema fails, because an open session would keep Aurora awake;
    - the `conftest.py` skip guard also catches `ValueError` and botocore errors, and its message names the target;
    - `CLAUDE.md` and `runs/aurora_smoke.md` no longer describe the removed commands;
    - the Data API cleanup is on the checklist.
  - Reported, not changed:
    - The DB tests follow `DB_TARGET`. This is on purpose: it is how the tests ran on Aurora. A shell left with `DB_TARGET=aurora` runs them on Aurora too, which costs Aurora time, not Bedrock. Clear it with `Remove-Item Env:DB_TARGET`.
    - The worst-case connect is 3 × 60 s, longer than API Gateway's 29 s. **For step 4:** the Lambda must set a lower timeout and fewer attempts.
  - After the fixes: 869 tests pass locally, and `aurora_smoke.py direct` passes again on Aurora.
- Files changed in step 2 (for the PR): `datasheet-rag/rag/config.py`, `datasheet-rag/rag/db.py`, `datasheet-rag/scripts/aurora_smoke.py`, `datasheet-rag/tests/test_db_connect.py` (new), `datasheet-rag/tests/test_db.py`, `datasheet-rag/tests/conftest.py`, `datasheet-rag/.env.example`, `datasheet-rag/runs/aurora_smoke.md`, `CLAUDE.md`, `progress.md`.
- Still open:
  - ~~the PR by the human~~ merged as PR #13 (`bc7d476`);
- After the merge, the human removed the Data API parts in the console:
  - the endpoint is disabled;
  - the role `rag_data` is dropped;
  - the secret is deleted;
  - `rag-aurora-smoke` keeps only `rds-db:connect`.
  - Claude re-ran `aurora_smoke.py direct`: OK.
- Problems while dropping the role:
  1. The login lines were pasted into an open `psql` session, so psql read them as SQL. The `$(` left a bracket open (prompt `postgres(>`), and nothing ran. Fix: Ctrl+C, then only the SQL.
  2. `DROP OWNED BY rag_data` was refused ("permission denied to drop objects"). Why: on Aurora `postgres` is `rds_superuser`, not a superuser, and PG16+ requires membership of the role. Fix: `GRANT rag_data TO postgres;` first.
  - the human's console cleanup of the Data API parts (see the checklist).

## 2026-10-16 — Session 13: Cycle 2 step 1 (Aurora smoke test), done

- PR #12 merged by the human (`faa47cb`). Before it, Claude explained step 1 in plain language: the two connection ways, why two database users, the inline policy, and that an IAM token is signed from the access key but is not the key. The Data API cleanup waits for the step 2 plan.

Done:
- Planned in plan mode and approved. The plan was single agent; the human chose to test both connection ways, preferring direct, and to run the checks from the laptop.
- Checked in the AWS docs:
  - On the Free plan, Aurora PostgreSQL can be created only with "express configuration": max 4 ACU, 1 GB of storage, 2 clusters.
  - An express cluster has no VPC. It is reached through an internet access gateway with IAM-token login only; the Data API can be turned on afterwards, but only with a separate password user kept in Secrets Manager.
  - Auto-pause needs PG 16.3+ or 15.7+. A resume takes about 15 s (30 s or more after a day).
  - Lambda supports `python3.14` (AL2023, until 2029-06-30).
  - Prices: $0.12 per ACU-hour, $0.10 per GB-month, Data API $0.35 per 1M requests.
- Code:
  - `rag/config.py`: the `AURORA_*` settings.
  - `rag/db.py`: `server_info` and `DATA_API_SMOKE`.
  - `scripts/aurora_smoke.py` with three commands: `direct` (runs the real `db.py` SQL in a throwaway schema), `data-api` and `resume`.
  - `.env.example`, and 4 new tests in `tests/test_db.py`.
  - Checks pass: 663 passed; 199 skipped because Docker was not running.
- The human chose not to set up the AWS Agent Toolkit for now. Console work stays with the human.

- Part A was done by the human in the console:
  - cluster `datasheet-rag` with 0–4 ACU, PostgreSQL 17.9, pgvector 0.8.1;
  - roles `rag_app` and `rag_data`;
  - the Data API, turned on with `aws rds enable-http-endpoint` in CloudShell, because the Modify page has no setting for it;
  - the secret `datasheet-rag/rag_data`;
  - the inline policy `rag-aurora-smoke`;
  - the keys in `.env`.
- Live run, all passed (`runs/aurora_smoke.md`):
  - `direct` connected in 5.7 s and ran all of `db.py` on Aurora.
  - `data-api` round-tripped 1024-number vectors.
  - The pause to 0 ACU was seen twice.
  - Resume took 18.8 s by the direct way and 17.6 s through the Data API.
  - The local database is 134 MB, under the 1 GB limit.
  - 862 tests pass with Docker up.
- Problems met:
  - The express cluster's Modify page has no Data API setting; the CLI turned it on.
  - The IAM JSON editor reported a syntax error after a paste; re-pasting a compact version fixed it.
  - `\du` in PostgreSQL 16 and later no longer shows role membership.

- Code review done (1 of 2), 8 of 10 findings fixed:
  - the IAM token is now sent only after the server certificate is checked (`verify-full`). On Windows that needs botocore's CA bundle, because libpq's `system` store is empty there;
  - the search_path SQL moved to `db.use_schema`;
  - one Data API client per run, so the per-call times are now 0.05–0.09 s;
  - an empty `AURORA_PORT` no longer breaks every import.
- Not changed: a missing pgvector stops the direct test, which matches the stop rule. The only error seen while the Data API resumed was `DatabaseResumingException`, so no other retry was added.
- Both live checks were run again and pass. 862 tests pass.

Open:
- The human's branch and PR.
- Step 2 plan: decide direct IAM-token vs Data API (recommendation: direct). If direct, delete the secret, the `rag_data` role and the Data API endpoint.

## 2026-10-16 — Session 12: plan change, Knowledge Base comparison

- Decided (the human): after the deployed evaluation, Cycle 2 builds a second RAG pipeline with Amazon Bedrock Knowledge Bases and an S3 Vectors store, and compares it with ours. Added as Cycle 2 step 8 in `CLAUDE.md`; report and teardown moved to steps 9 and 10, and the teardown checklist and definition of done now cover the KB resources.
- Approach agreed in discussion: same PDFs, questions and models where possible; compare retrieval (recall@k, MRR) and end-to-end answers (citations, refusals, RAGAS if affordable); reuse `metrics.py` by mapping KB results to `(document, page)`.
- Open, all VERIFY when step 8 is planned: which models the KB accepts, the page-number metadata field, whether S3 Vectors supports hybrid search, KB parser options and prices, S3 Vectors price. The human creates the KB resources and service role in the console.
- No code changed. Next is still Cycle 2 step 1 (Aurora smoke test), in plan mode, when the human says so.

## 2026-10-15 — Session 11: web page redesign

- The human did not like the page: too dark, green, confusing for a recruiter. `datasheet-rag/web/index.html` was rewritten. The JavaScript behaviour and the API are unchanged, and no test depends on the markup.
  - Light theme only, with a blue accent and no green. One font (Inter) instead of JetBrains Mono and IBM Plex Sans.
  - New layout: a top bar (name and a "Source code" link to the GitHub repo), a centred heading, one search box with the datasheet filter and the Ask button inside it, three example questions, and a three-step "how it works" row before the first question. Answers show the question, the answer, and the sources in a column on the right (stacked on phones).
  - Removed: the tech-stack footer (pdfplumber and the other names), the cost note, the evaluation figures in the header, the pipeline steps while loading, and the timing row. Time, cost, passages read and model are now in a collapsed "Response details".
  - Plain wording: "The datasheets don't cover this." for a refusal, "Page 18 (printed 17)" on sources.
- Checked first with sample data while Docker Desktop was off, then by the human on the real server ("perfect").
- `docs/ui.png` retaken in the new design: one real answer from the server ("How much on-chip SRAM does the ESP32 have?", $0.0002), rendered with headless Edge at 1280 x 840. The README alt text now says one cited page.
- README tidied at the human's request: the question-checking sentence now ends "every answer and page was verified", the SHA-256 sentence is gone, and the Datasheets section ends at "save them in `datasheet-rag/data/pdfs/`" (the table below it now has a Datasheet column and a Link column with the human's download links; the File column is gone).
- Problem: the page vanished on refresh because no server was running (starting Docker starts only the database). Restarted with `python -m rag.server`.

## 2026-10-14 — Session 10b: Layer 8b (local web UI, README)

Status at the end: merged as PR #10 (`0988c26`). The port fix found after the merge was pushed straight to `main` with the human's yes.

Done:
- Asked by the human: everything should run locally with a UI like Cycle 2's, and the repo should have a README for recruiters (modelled on the Project 1 README, with no Cycle 2 talk). The plan was approved after the human installed UI skills (`ui-ux-pro-max`, then `web-design-guidelines` and `writing-guidelines`).
- `rag/api.py` (JSON API without HTTP), `rag/server.py` (standard-library server on 127.0.0.1 only, with a Host check, a JSON-only POST, a PDF allow-list, and reconnect after Postgres restarts), `web/index.html`, `datasheet-rag/requirements.txt`, `docs/ui.png`, `README.md`.
- In `pipeline`, `warnings`, `logged_rows` and `spent_since` are now public. New settings `WEB_DIR`, `SERVER_*`, `API_MAX_*`.
- Page design comes from `ui-ux-pro-max`:
  - Swiss minimal style, dark by default, slate with a green accent;
  - JetBrains Mono and IBM Plex Sans; Lucide icons;
  - tokens in three layers, primitive → semantic → component.
- The `web-design-guidelines` audit found 13 issues, all fixed:
  - skip link;
  - `theme-color` and `color-scheme`;
  - `touch-action`;
  - explicit colours on `<option>`;
  - `translate="no"` on code tokens;
  - tabular numbers;
  - `min-width: 0` on a flex child;
  - a pulse animation (opacity only) instead of the background-position shimmer;
  - curly quotes and the ellipsis;
  - a non-breaking space in "p. 30";
  - Title Case;
  - deep links (`?q=&doc=`).
- `writing-guidelines`: 12 fixes applied to the README.
  - One was undone: a password placeholder without angle brackets set off our own secret scan, so `<your_db_password>` stays.
- Tests: `tests/test_api.py` (24) and `tests/test_server.py` (16). 838 pass in all.
- Problems:
  - Two server tests failed now and then with `ConnectionAbortedError`. When the server answered (413, 403) before reading a POST body, Windows reset the connection. `do_POST` now always reads the body (up to 1 MB) first. The server tests passed three runs in a row afterwards.
  - The old one-line `README.md` was UTF-16, and the rewrite kept that encoding. It is now UTF-8.
  - The Chrome extension was not connected, so the UI was checked with `curl` and headless Edge. Headless Edge will not lay a page out narrower than 492 px, which made the 390 px screenshot look cut off; at 500 px it fits.
- Real checks, paid, about $0.012 in all:
  - through the API: ESP32 SRAM p26; LM35 with the datasheet filter p4; TCTH I2C refused; a new question (ESP32 CPU 240 MHz, pp. 30/26/31; it waited 23 s for the rerank quota);
  - screenshots in dark and light;
  - Postgres stopped: 503 with the Docker hint, and it recovered after `docker start`;
  - a path trick on `/pdfs/` gives 404.

- Code review 1 of 2 for Layer 8b (recorded). Layer 8 was merged by the human as PR #9 (`ead7ff3`) during this session, so 8b is its own layer and PR. 10 findings:
  - Fixed:
    - A `?q=` link asked its question as soon as the page opened, so a link from any site could spend money without a click. The link now only fills in the form, and asking waits for the Ask button.
    - The page found `[n]` with its own regex, so a footnote marker copied from a datasheet (`GPIO16[2]`) could show as a citation. `generate.citation_spans` now applies the server's rules, and the API returns `answer_parts`, which the page draws from.
    - A non-text `document` (a list or a number) crashed `api.ask`; it now gets 400.
    - Any unexpected error in a request closed the connection with no answer. The server now returns a JSON 500 and prints the traceback.
    - A client could stall the single-threaded server forever. `Handler.timeout` is now 15 s.
    - An IPv6 Host header without a port (`[::1]`) was refused. Hosts are now parsed with `urlsplit`.
    - The PDF allow-list was read from Postgres on every PDF request. It is now read once.
    - The "spent since" logic was in two places. It is now `costlog.row_count` and `costlog.spent_since`, used by `pipeline`, `api` and `run_eval`.
  - Not fixed, reported:
    - Each question reads the cost log twice (about 3,000 rows, a few milliseconds).
    - The cost shown also counts rows another process writes during the request (noted in `costlog.spent_since`).
  - New tests: 9 in `test_api.py`, 13 in `test_server.py`. Full checks pass: 857 tests.
  - Rechecked on the running server:
    - the page's script parses (`node --check`);
    - a `?q=&doc=` link fills in the form and the datasheet and asks nothing;
    - `answer_parts` comes back for a cached question ($0.0003).
- On the human's second `/claude-in-chrome` the extension connected. The page was tested in real Chrome, about $0.0004:
  - an example chip asked its question (ESP32 SRAM, 520 KB, p. 26);
  - the citation badge highlighted its source card;
  - "Open PDF" opened the datasheet at page 26 of 78, which shows the 520 KB line;
  - a typed question sent with Enter: STM32F205 maximum junction temperature, 125 °C, p. 70;
  - no console errors.
  - A demo GIF, `datasheet_qa_demo.gif`, was downloaded to the browser's download folder; it is not in the repo.
- The human chose to keep the screenshot in the README rather than a GIF. A re-recording without the watermark was aborted.
- Problem found: two servers ran on port 8000 at once (the human's and Claude's).
  - Why: Python's `HTTPServer` sets `SO_REUSEADDR`, and on Windows that lets a second program bind a port already in use; requests then reach either server.
  - Fix: `allow_reuse_address` is off on Windows (`server._Server`), so a second start fails with "Cannot listen on port 8000". Checked against the human's running server, plus a test. 858 tests pass.

- End of session: the human deleted `layer-8b-UI` on GitHub; the local branch remains (optional `git branch -D`). The checklist and "What is left" are rewritten for Cycle 2. `CLAUDE.md` Cycle 2 step 6 now builds on the existing page, and notes that the PDF links need a decision (vendor copyright).

- Problem, not fixed: on the last commit (Markdown only), the pre-commit `pytest -q` hung for more than 6 minutes; a normal run takes about 75 s. Two full runs passed earlier the same evening. This time the human's own `rag.server` was running in another tab, so suspect a test that touches Postgres or the server. That commit was made with `--no-verify` at the human's request ("just force it"). Next session: run `pytest -q -o faulthandler_timeout=60` to see which test hangs, and fix it.

Still open: the hanging test above. Cycle 1 is complete; Cycle 2 starts in plan mode when the human says so.

## 2026-10-14 — Session 10: Layer 8 (Cycle 1 wrap-up)

Status at the end: Layer 8 built and checked on real questions; code review running. Ready for the human's branch, commit and PR.

Done:
- Plan approved (single agent). Decisions (human): `python -m rag.pipeline` does not ask before paid calls and prints what it spent afterwards; the reworded-refusal miss stays a known limit (`is_not_contained` unchanged).
- Chosen and frozen in `rag/config.py`: `fixed_400_prefix`, hybrid, `english`, N 30, reranker on, `TOP_K` 10, `DETECT_PART` off, new `SEARCH_MODE = "hybrid"`. Reason: best on every check in Layer 7 (40/43 correct page cited, 2 false refusals, faithfulness 0.972, relevancy 0.859, R@10 1.000). `rag/eval/experiments.py` `BASELINE` unchanged, so past runs are reproducible.
- Question set frozen: `config.QUESTIONS_SHA256` and a test in `tests/test_questions.py`. The hash is over the text with "\n" line endings, because Git on Windows checks the file out with "\r\n" and CI on Linux with "\n".
- `show_search`, `show_rerank`, `show_generate` accept the prefix strategy in `--strategy`, as their default is now the prefix strategy (first through `config.SEARCHABLE_STRATEGIES`, replaced after the review by `load.strategy_names()`).
- `rag/pipeline.py`: `answer_question(conn, question, document=None, ...)` calls search, rerank, generate in order and adds `passages` and `timings_ms`; `format_answer`; CLI with `--document`. `tests/test_pipeline.py` (10 tests, fakes only).
- Problem: `tests/test_rerank.py::test_k_defaults_to_top_k` failed after `TOP_K` became 10, because it sent only 9 candidates. Fixed in the test (it now sends `TOP_K + 4`). Full checks pass: 797 tests.
- Pipeline check, paid, $0.0033 in all: q01 LM35 35 V p4, q18 ESP32 520 KB p26, q29 STM32 120 mA p70, q47 refused with no sources, and a new question (TCTH022BE operating temperature, −40 to 125 °C, p2, checked in the parsed page). `show_db.py` still OK.
- `runs/cycle1_summary.md` written: setup, decision with numbers, pipeline check, failures by type, known limits, spend ($2.23 for Cycle 1), open items for Cycle 2.
- `CLAUDE.md` updated: Layer 8 status, and the "Candidates and k" decision row now says k 10.
- Code review (1 of 2, recorded), 9 findings:
  - Fixed:
    - `python -m rag.load` with no `--strategy` left out the frozen `fixed_400_prefix`, so a fresh load (for example into Aurora) would make the pipeline find nothing. The default now adds `DEFAULT_STRATEGY`; the dry run shows 0 paid calls locally, because everything is cached.
    - An empty search printed the same "not contained" answer as a real refusal. `format_answer` now warns that no chunks were found (no searchable word, or the strategy is not loaded).
    - A reranker `RuntimeError` was reported as an answer-model failure; the message now names neither.
    - An unreadable cost log (open in Excel) stopped the pipeline before it answered; now it answers and says the log could not be read.
    - `show_generate` estimated 3,000 input tokens per answer; at k 10 it is 4,500 (Layer 7 measured about 4,300).
    - `config.SEARCHABLE_STRATEGIES` was removed; the scripts use `load.strategy_names()`, the one list of loadable strategies.
  - Not fixed, reported:
    - "Spent" counts cost log rows another process writes meanwhile (noted in `_spent_since`).
    - An empty question would call Titan: not so, `search.search` returns no hits for a question with no words and calls nothing; the new warning covers it.
    - `test_frozen_setup` repeats the values: on purpose, so a change of the frozen setup is deliberate.
  - `tests/test_pipeline.py`: 12 tests. Full checks pass (799 tests).

Still open: Cycle 2 starts only when the human says so, in plan mode. First decisions there: reranker quota (3 a minute) for the demo, cache writes, Lambda Python version.

## 2026-10-14 — Session 9: Layer 7b (RAGAS) built and run

Status at the end: Layer 7b built, run on the shortlist ($0.87) and reviewed by hand; code review pending. The notes below are in the order the work happened.

Done:
- Checked before planning: RAGAS 0.4.3 (latest) needs `scikit-network`, which has wheels only up to Python 3.13, none for 3.14, and only 3.14 is installed. RAGAS reaches Bedrock through LiteLLM (`llm_factory("bedrock/<id>", provider="litellm", client=litellm.completion)`). Nova Pro price from third-party pages: $0.80 / $3.20 per 1M input / output tokens (not yet confirmed on AWS).
- Decisions (human): a second venv `.venv-ragas` on Python 3.13 just for RAGAS; judge the exact Layer 7a answers of the four shortlisted setups, with passages rebuilt from the caches (no Nova Lite or Cohere call). Single-agent build: three small files, and the real RAGAS API must be read first.
- `rag/eval/judge_inputs.py`: `load_answers`, `rebuild_passages` (free: cached question vector, cached rerank scores, a rerank client that fails if used), `strip_labels`, `build_sample(s)` (answerable questions only, citations checked against the 7a CSV), `plan_judge`. `tests/test_judge.py`: 18 pass.
- Rebuild check on the real data: all 172 answers (43 × 4 setups) rebuild with the same citations; refusals 2 / 6 / 6 / 7 as in 7a.
- Settings in `rag/config.py`: `JUDGE_*` (price marked VERIFY), `RAGAS_DIR`, `RAGAS_RESULTS` (`runs/results_ragas.csv`, kept in git), `RAGAS_SHORTLIST`. `.venv-ragas/` added to `.gitignore`.

Problem found: the 7a CSV for `gen_prefix_k5` q34 lists a page for a refusal that ended with "[1]" (written before `generate` cleared a refusal's sources). The rebuild check accepts a refusal with or without those labels.

Later in the session:
- The human installed Python 3.13.15 and confirmed the Nova Pro price on the Bedrock pricing page: $0.80 / $3.20 per 1M input / output tokens (now marked verified in `rag/config.py`).
- `.venv-ragas` (Python 3.13) made; pins in `datasheet-rag/requirements-ragas.txt`. Problem: RAGAS 0.4.3 failed on import (`langchain_community.chat_models.vertexai` missing) because pip installed LangChain 0.4, which removed it, and RAGAS does not pin LangChain. Fixed by pinning LangChain to 0.3 and removing the leftover langgraph packages; `pip check` is clean. All 777 tests pass on 3.13 too.
- Read from the installed RAGAS source: `ragas.metrics.collections.Faithfulness` (2 judge calls: statements, then one verdict with reason per statement against all passages joined; NaN when no statement) and `AnswerRelevancy` (`strictness` calls, each writing one question from the answer, cosine with Titan vectors; 0 when noncommittal). Metrics call the LLM asynchronously; `llm_factory(..., provider="litellm", client=<async completion>, adapter="instructor")` uses instructor's JSON mode and sends `temperature`, `top_p` 0.1, `max_tokens`, `response_format` json_object.
- Decision: answer relevancy strictness 1, not RAGAS's default 3: at temperature 0 the three calls would write the same question. To be stated in the review.
- `rag/eval/ragas_run.py`: `logged_completion` (calls 5 s apart, throttling retried with doubling waits, two cost log rows per call), `make_scorers` (Nova Pro through LiteLLM, Titan through our cached `question_vector`), `judge_sample` (keeps statements and reasons of unsupported ones), resumable per-answer CSV `runs/ragas/<experiment>.csv`, summary `runs/results_ragas.csv`, CLI with `--shortlist`, `--limit`, `--dry-run`, `--yes`. `tests/test_judge.py` now 23 tests (no RAGAS import, runs in CI). A free end-to-end check through the real RAGAS code with a fake LiteLLM function passed.
- Dry runs: smoke (3 answers) 9 Nova Pro calls, about $0.02; full shortlist 172 answers, 516 calls, about $0.95 and 46 minutes.

- Smoke run (human's yes): 3 answers of `gen_prefix_k10`, 9 Nova Pro calls, $0.0203 (estimate $0.0209). Nova Pro answered RAGAS's JSON requests through LiteLLM with no retry. Real tokens per answer about 6,900 input and 380 output (estimate 6,700 and 500). Faithfulness 1.0 for all three. Relevancy 1.0 for all three with no Titan call logged: the question written back from each answer was already in `embedding_cache`, so it matched one of our questions word for word (Nova Lite's answers restate the question). To check this in the full run, `ragas_run` now saves that question and the noncommittal flag (a second judge LLM object for relevancy records its replies; RAGAS still computes the score). The 3 smoke rows have the old columns, so they were moved to `runs/ragas/smoke1_gen_prefix_k10.csv` and are judged again in the full run.

- Full run (human's yes): 172 answers, 516 judge calls, no retry or throttling, $0.85 (estimate $0.95), about 33 minutes. 7b total $0.87. Results in `runs/results_ragas.csv` and `runs/ragas_review.md`: `gen_prefix_k10` best (faithfulness 0.972, relevancy 0.859; others 0.83–0.86 / 0.78–0.79). The means follow 7a's false refusals, which the judge scores 0. Over answered questions faithfulness is 0.97–0.995 everywhere; relevancy does not separate setups. The judge found a wrong answer that 7a counted as correct (q08, k 5 setups: LM35 given the LM35A's ±0.2 °C) and a self-contradicting one (q25 at k 10). Judge errors: q33 refusal scored 0 in two setups although its own reason supports it; q34 reason wrong; mis-citations are invisible to it.
- Read by hand: every answer below full marks and every refusal (about 40 rows), plus 8 answers scored 1.0 (all right).
- `CLAUDE.md` updated (status, test commands).

- Code review (1 of 2, recorded), 10 findings:
  - Fixed:
    - The dry run always said "0 already judged".
    - An answer made only of labels would have paid for faithfulness calls and then crashed. It is now refused before any call.
    - `strip_labels` reflowed the whole answer and could join a decimal (".5" became "is.5"). It now removes only the labels and the spaces before them. Checked on all 172 judged answers: no text changed beyond line breaks, so the scores stand.
    - The rebuild check compared citations only, so a refusal could be judged against other passages. It now also requires the top 10 ranking to equal the 7a CSV's `rerank_hits`. All 172 pass.
    - A rebuild error gave a traceback; it now gives a "Cannot rebuild" message.
    - `JUDGE_MIN_INTERVAL_S` is now worked out from `JUDGE_PER_MIN`.
    - The judge cost formula is written once (`judge_inputs.judge_usd`).
    - The done-ids set is built once.
  - Not fixed, reported:
    - Re-running a 7a generation experiment keeps the old judged rows. Delete `runs/ragas/<experiment>.csv` first; this is noted in `CLAUDE.md`.
    - `judge_inputs` reuses private helpers of `run_eval`. The ranking check now catches any drift between the two.
  - `tests/test_judge.py`: 28 tests. Full checks pass (787 tests).

- PR #8 merged by the human (`14dd8f1`).

Still open: Layer 8 (wrap-up), in plan mode, when the human says so.

## 2026-10-14 — Session 8: Layer 7a (evaluation), parallel build in progress

Status at the end: the plan is approved and the build is under way. Agents A (metrics, question loader) and B (runner, experiments, HNSW functions) are done and pass their own checks; the test writer is still working. The question draft is waiting for the human's check. No paid call was made.

Decisions (with the human):
- Layer 7 is split. 7a: questions, metrics, `run_eval`, every retrieval comparison, answers and cheap answer checks for a shortlist. 7b: RAGAS with Nova Pro, planned later, because RAGAS on Python 3.14 and the Nova Pro price are not checked yet.
- Claude drafts the questions from the datasheet text (not from search results); the human checks each one against the PDF.
- The reranker is on for all 7 chunking strategies (about 280 rerank calls, about 95 minutes at 3 a minute, about $0.57).
- One experiment run gives two result rows: the search order (reranker off) and the reranked order (on). The reranker keeps 10 in eval, so recall@1/3/5/10 and MRR@10 all come from one list at no extra cost.
- Experiments are a Python dict in `rag/eval/experiments.py`; no YAML (PyYAML is not installed and is not needed). CLI: `python -m rag.eval.run_eval <names> | --group <g> | --all [--dry-run] [--yes] [--questions PATH]`.
- HNSW is measured without changing the database: the index is built inside a transaction that is always rolled back. pgvector 0.8.7 is installed, so `hnsw.iterative_scan` keeps the strategy filter from returning too few rows. Agent B found that Postgres also needs `enable_sort = off` to use the index; with it, HNSW returned the same 30 of 30 chunks as exact search on a check question.
- Header prefix: strategy `<name>_prefix` stores the same chunks, embedded with "part (document). section" on a line before the text (`load.embed_input`, `load.strategy_inputs`, `config.HEADER_PREFIX`). A plan-only run for `fixed_400_prefix`: 769 texts, about $0.004.

Files so far: `rag/eval/questions.py`, `rag/eval/metrics.py`, `rag/eval/experiments.py`, `rag/eval/run_eval.py`, HNSW functions in `rag/db.py`, eval settings and `HEADER_PREFIX` in `rag/config.py`, the prefix in `rag/load.py`, `runs/questions_draft.md` (49 draft questions).

Problems: printing datasheet text to the Windows console failed on symbols such as Ω (the console uses an old character set). Worked around by writing the text to files; no project code affected.

Integration (later the same session): all three agents reported; `tools/checks.py` passes with 752 tests (163 new in `test_metrics.py`, `test_questions.py`, `test_run_eval.py`). Two fixes:
- `run_eval._upsert` put brand-new result rows at the place of the first replaced row; the contract (and the test) say new rows go at the end. Fixed: a replaced row keeps its place, a new key is appended.
- `db.hnsw_index_count` read `pg_indexes`, which builds the definition text of indexes in every schema and failed once when another test run dropped its throwaway schema at the same time. It now reads `pg_index`/`pg_class`/`pg_am` for the current schema only.
- Not covered by tests, by choice: `main`/the CLI (checked by hand with the dry run) and `write_by_type` (its signature was left to the builder).

Questions (later the same session): the human asked Claude to do the check. Claude rendered the 33 cited PDF pages to images with pdfplumber (the PDF reader of the tools needs poppler, which is not installed) and compared every table value. All 49 matched except q32 (STM32 junction temperature), which now also cites page 71 and gives the per-suffix range. All 49 are in `data/questions.jsonl` and load cleanly: 22 table lookups, 10 single values, 6 rephrased, 5 comparisons, 6 no answer. Side finding: the extracted text of the second table on TCTH page 9 swaps two α column labels (no question uses it).

Dry run of `--all` (no call made, cost log unchanged): 49 embeds, at most 686 rerank calls ($1.37, about 230 minutes). That count is an upper bound, because before the question vectors exist the dry run counts one rerank call per question per experiment; experiments on `fixed_400` share most candidates. `header_prefix` searches nothing until `fixed_400_prefix` is loaded.

Run 1 (approved by the human): baseline plus the six chunking experiments, 49 embeds and 343 rerank calls, $0.686, about 115 minutes. recall@5 / MRR@10 on the 43 answerable questions, search order then reranked: baseline `fixed_400` 0.930 / 0.766 then 0.977 / 0.855; `page` 0.837 / 0.651 then 0.860 / 0.767; `fixed_256` 0.930 / 0.767 then 0.953 / 0.834; `fixed_256_overlap` 0.930 / 0.748 then 0.930 / 0.841; `fixed_400_overlap` 0.907 / 0.765 then 0.953 / 0.843; `structure_aware` 0.953 / 0.770 then 0.977 / 0.844; `fixed_1024` 0.930 / 0.749 then 0.977 / 0.865. One question is 0.023, so most gaps are one or two questions. `page` is clearly worst; the reranker lifts MRR by about 0.08 everywhere. q33 (five-volt-tolerant pin, rephrased) is missed by every strategy; q42 (LM35 vs TCTH supply) is missed at 5 by four. `fixed_400` stays the base for the next runs.

Dry run for Run 2 (`vector_only`, `keyword_only`, `simple_hybrid`, `simple_keyword_only`, `detect_part`, `hnsw`): 0 embeds, 283 rerank calls, $0.566, about 94 minutes. More than the plan's ~160, because each search mode brings new candidates to score.

Run 2 (approved): $0.430 spent (below the estimate, because more scores were already cached than the dry run counted), about 80 minutes. Search order then reranked, recall@5 / MRR@10: `vector_only` 0.814 / 0.674 then 0.977 / 0.848; `keyword_only` 0.860 / 0.665 then 0.977 / 0.874; `simple_hybrid` 0.907 / 0.688 then 0.953 / 0.855; `simple_keyword_only` 0.767 / 0.556 then 0.930 / 0.833; `detect_part` 0.930 / 0.774 then 0.977 / 0.871; `hnsw` identical to `vector_only`, index recall 0.995, and no HNSW index left afterwards. Read: hybrid is the best search order (0.930 at 5 against 0.81 and 0.86), but after reranking hybrid, vector and keyword all reach 0.977, so the reranker hides the gap at k = 5; `english` beats `simple` in both modes; `detect_part` gives the best search-order MRR and does not lose a question. Vector search finds q33 nowhere and keyword search finds q42 nowhere, which is why hybrid has both.

Header-prefix load dry run (`python -m rag.load --strategy fixed_400_prefix`): 797 chunks, 769 texts to embed, about $0.004 and about 13 minutes at 60 calls a minute.

Header prefix (approved): load $0.0049 (245,249 real tokens, 1.3 times the estimate as at Layer 3), 797 chunks stored; run 42 rerank calls, $0.084. Search order recall@1 / @5 / MRR@10 0.767 / 0.953 / 0.834 against 0.651 / 0.930 / 0.766 for plain `fixed_400`, the largest search-order gain of any experiment; reranked 0.977 / 0.865 against 0.977 / 0.855. Only q33 is missed after reranking.

Generation group added to `rag/eval/experiments.py`: `gen_baseline`, `gen_fixed_1024`, `gen_detect_part`, and `gen_prefix_k3` / `_k5` / `_k10` (k on the header prefix, the best search order). Dry run: 294 Nova Lite calls, no rerank or embed call (all cached), about $0.042.

Generation run 1 (approved): 294 Nova Lite calls, $0.050. Reading the flagged answers found two problems, both fixed with the human's yes:
- Nova Lite sometimes writes the refusal sentence and then labels (`... information. [1] [2] [3]`); `is_not_contained` called that an answer, so "unanswerable refused" showed 67–83 % when it was 6 of 6 everywhere, and refusals counted as citation hits. Fix: `is_not_contained` is also true when the answer minus its labels is just the sentence; `citation_hit_rate` counts a refusal as a miss. Tests added.
- Nova Lite refused answerable questions whose answer was in a passage (q25: passage [2] gives tRST 50 µs). The prompt now has a rule to read every passage, tables included, and answer if one gives the fact even in other words, and the sentence is to be given with no citation.
Recount of run 1 under the fixed check (right page cited / answerable refused / unanswerable refused): baseline 36/43, 7, 6/6; fixed_1024 34/43, 7, 6/6; detect_part 36/43, 7, 6/6; prefix k3 36/43, 5, 6/6; prefix k5 37/43, 6, 6/6; prefix k10 40/43, 3, 6/6. Its per-question answers are kept in `runs/eval/gen_old_prompt/`. Also seen: q02 answered 67 µA (the LM35A limit, not the LM35's 80 µA) with fixed_1024 and prefix k3; q24 found the right page but not the chunk with the DAC sentence.

Generation run 2 (new prompt and check): $0.051. Right page cited / answerable refused / unanswerable refused: baseline 36/43, 7, 6/6; fixed_1024 36/43, 6, 6/6; detect_part 37/43, 6, 6/6; prefix k3 34/43, 7, 6/6; prefix k5 37/43, 6, 6/6; prefix k10 40/43, 2, 5/6. The one miss is q44, a reworded refusal ("Sorry, I cannot provide ...") the check does not catch, so it is really 6/6. The prompt change made no measurable difference (moves of one or two questions both ways); it is kept but not counted as an improvement. False refusals (q22, q24, q25, q27) remain the main answer failure.

Bug found while reading the results: `runs/results_by_type.csv` had only the `comparison` rows, because the merge key was (experiment, rerank) and each type replaced the one before. Fixed: `_key` in `run_eval.py` now includes the type, with a test. The file was rebuilt from `runs/eval/*.csv`, with no call: 160 rows.

`runs/eval_review.md` written: the full results table, failures by question type, a read of the flagged answers, and the 7b shortlist (prefix k10, prefix k5, detect_part k5, baseline). Layer 7a total spend $1.31, of which $1.20 was reranking.

`CLAUDE.md` updated: the Layer 7a status (files, results, shortlist, Layer 6 changes, spend), "Next" set to Layer 7b, and the `run_eval` test commands.

Code review of Layer 7a (built-in skill, review 1 of 2, recorded with `tools/review_gate.py --reviewed`). Ten findings. Fixed:
- HNSW `search_ms` timed the throwaway index build; it is now left empty.
- `plan_run` planned HNSW rerank calls from exact search; it now plans them from the HNSW hits. A dry run of `hnsw` shows 3 calls the old plan missed. Run 2 still spent less than its estimate.
- `scripts/show_db.py` called stored `_prefix` strategies STALE. It now checks them against their base strategy's count and ends with OK.
- `generate` kept the sources of a refusal followed by labels; it now returns none.
- A non-text id or source document in `questions.jsonl` raised TypeError; it now raises ValueError naming the line.
- `_mean_chunk_tokens` fetched every chunk; it is now one SQL average, `db.mean_chunk_tokens`.
- `_spent_since` could hide the error that stopped a run when the cost log is malformed; it now warns and returns None.

Reported, not fixed:
- A run with `--questions <other file>` overwrites the real results under the same experiment names.
- A question with no words is embedded in eval, where `search.search` would skip it; every frozen question has words.
- `run_question` looks up the question vector cache twice.

Checks pass: 759 tests.

The human merged the work as PR #7 (`c3f8bb7`). The `runs/` folder stays gitignored, so the eval outputs (`results.csv`, `eval_review.md`) are local only.

Still open: Layer 7b (RAGAS with Nova Pro), in plan mode when the human says so.

## 2026-10-14 — Session 7: Layer 6 (generation and citations)

Status at the end: Layer 6 is done. The smoke run passed 6 of 6, the code review is done and recorded, and the full checks pass with 589 tests (39 in `tests/test_generate.py`). Merged by the human as PR #6 (`b57b216`). Next is Layer 7, when the human says so.

Later the same session:

- The human confirmed the Nova Lite price on the pricing page: $0.06 / $0.24 per 1M input / output tokens (Standard tier). It matches `rag/config.py`.
- Smoke run (`python scripts\show_generate.py --yes`), results in `runs/generation_smoke.md`: 6 of 6 passed. STM32F205 per-pin current 25 mA citing p70, LM35 10 mV/°C citing p1 and p13, ESP32 2.3 V to 3.6 V citing p19; the price, Bluetooth and STM32H743 questions got the fixed sentence. Cost $0.0130 (6 rerank queries $0.012, 6 answers $0.00099, embeddings $0.0000016). Nova Lite answered in 0.3 to 0.6 s. The ESP32 answer is right but leaves out the 3.3 V recommended value and the Table 5-2 note.
- The layer's code review (code-review skill, medium): 10 findings. Fixed 8; checks pass after them (589 tests); recorded with `tools/review_gate.py --reviewed` (review 1 of 2). The fixes:
  - A label glued to a word (`25 mA[1]`) was ignored. Now it counts unless that word with the same brackets is in a passage, which means a copied footnote marker (`GPIO16[2]`).
  - Ranges `[1-3]` were dropped without notice. Now they are written out; a range end past the passages is reported invalid.
  - `is_not_contained` was true for a cited answer that also had the sentence, and false when the final full stop was left out. Now it needs no valid source, and the full stop is optional.
  - The system prompt was filled in at import, so a changed `NOT_CONTAINED` would not reach it. Now `system_prompt()` builds it at each call.
  - A cut-off answer (`max_tokens`) was not marked. `generate` now returns `cut_off`, and the smoke check fails it.
  - The smoke check passed a citation of the right datasheet on the wrong page. Now that is a FAIL.
  - A blocked answer crashed the smoke script. Now that question is a FAIL and the run goes on.
  - The price comment in `rag/config.py` now says the human verified it.
- Not changed:
  - A footnote marker standing alone in a passage (`Note: [3]`) looks like a passage label to the model. Different passage labels (such as `[P3]`) would remove this, but CLAUDE.md fixes the `[n]` form and the smoke run showed no confusion. Watch for it in Layer 7.
  - `_bedrock()` is the third copy of the client factory (embed, rerank, generate). Left as it is; worth one shared helper when Cycle 2 changes client settings.
  - The smoke script searches each cached question twice (estimate, then run). Free, so left.
- The smoke run was not repeated after the fixes. The six answers it got resolve the same way under the new rules, and a re-run would be paid.

What we did:

- Readiness check: `main` clean, Layer 5 merged. Docker was not running at first; later in the session `rag-pg` was up.
- Checked against the AWS docs: Converse is on the `bedrock-runtime` client (`modelId`, `system`, `messages`, `inferenceConfig` with `maxTokens` and `temperature`); the answer has `output.message.content[].text`, `stopReason`, `usage.inputTokens` / `outputTokens`, `metrics.latencyMs`. It needs `bedrock:InvokeModel`, which the dev user has on Nova Lite.
- Nova Lite price from an AWS blog: $0.06 per 1M input and $0.24 per 1M output tokens. The live pricing page could not be read (drawn by script); the human is to confirm it.
- Plan approved by the human (single agent). Built:
  - `rag/config.py`: `GENERATE_MODEL_ID`, `GENERATE_MAX_TOKENS = 512`, `GENERATE_TEMPERATURE = 0.0`, the two prices, `NOT_CONTAINED`.
  - `rag/generate.py`: `passage_label`, `build_context`, `SYSTEM_PROMPT`, `build_prompt`, `call_llm`, `resolve_citations`, `is_not_contained`, `generate`.
  - `tests/test_generate.py`: 30 tests with a fake client; nothing paid.
  - `scripts/show_generate.py`: 3 answerable and 3 unanswerable questions through hybrid search, rerank and Nova Lite, with PASS/FAIL. Dry run: 6 embeddings, at most 6 rerank calls, 6 answers, about $0.0135 and 100 seconds of waiting. Stopped at the question; nothing paid yet.

Decisions:

- A passage is labelled `[n] <part> (<document>), page <page>`, plus the printed page when it differs. Chunks keep their full text.
- When the passages do not hold the answer, the model must reply with one fixed sentence (`config.NOT_CONTAINED`), so "not contained" is detected exactly, not guessed.
- Citations accepted: `[n]`, `[n, m]`, `[n][m]`, `[n] [m]`. Ranges like `[1-3]` are not read; the prompt asks for separate labels.
- Each call writes two cost log rows: input tokens and output tokens, each with its own price. A failed log write only warns.
- A stop reason other than `end_turn` or `max_tokens` raises, after the cost is logged.
- No answer cache: the calls cost almost nothing and the quota is 100 a minute.

Problems:

- What: a datasheet footnote marker such as `GPIO16[2]` looks exactly like the citation `[2]`. Why: the parser writes bare footnote markers in brackets (Layer 1), and the model may copy them. Fix: a bracket glued to a letter or digit is not read as a citation, and the prompt asks for a space before each `[n]`. Tested.
- What: the plan's expected ESP32 answer (3.0 V to 3.6 V) was a guess. Why: written before reading the datasheet. Fix: the parsed text says 2.3 V to 3.6 V (p19, Table 5-2 p51); the script expects that.

Still open:

- Layer 7: reworded refusals are not detected as "not contained"; check the unanswerable questions' answers by eye. Watch whether answers leave out conditions (the ESP32 case).
- Cycle 2: `generate` makes no database writes; the client factory is repeated in three modules.

## 2026-10-13 — Session 6: Layer 5 (reranking)

Status at the end: the code and tests are written and the full checks pass with 550 tests (32 new in `tests/test_rerank.py`), and the layer's code review is done. Layer 5 is done: the two-chunk test passed on the real model and the five-question review is in `runs/rerank_review.md`. Cohere access was refused at first and works now (see "Problem"). Merged as PR #5 (`0603520`). Next is Layer 6, when the human says so.

What we did:

- Checked against the AWS docs before planning:
  - Reranking is the `rerank` call on the `bedrock-agent-runtime` client, with one query, a list of inline text sources and the model ARN `arn:aws:bedrock:us-east-1::foundation-model/cohere.rerank-v3-5:0`. The answer gives `index` and `relevanceScore` per source.
  - IAM actions: `bedrock:Rerank` and `bedrock:InvokeModel` on the model. A third-party model also needs `aws-marketplace:ViewSubscriptions` and `aws-marketplace:Subscribe`.
  - Price: $2.00 per 1,000 queries; one query covers up to 100 documents, and a document over 500 tokens (question included) counts as several.
- Plan approved by the human (single agent).
- Built:
  - `rag/config.py`: `RERANK_MODEL_ID`, `RERANK_ENABLED`, `RERANK_MAX_DOCS = 100`, `RERANK_MIN_INTERVAL_S = 20`, `RERANK_USD_PER_QUERY = 0.002`.
  - `rag/db.py`: table `rerank_cache` and the functions `cached_rerank_scores`, `store_rerank_scores`.
  - `rag/rerank.py`: `rerank(conn, question, candidates, k)`, `uncached_count`, `calls_needed`, `rerank_text`, `rerank_key`, `model_arn`.
  - `tests/test_rerank.py`: 32 tests after the review with a fake client and a fake clock; nothing paid.
  - `scripts/show_rerank.py`: the two-chunk test, then the five Layer 4 questions before and after reranking. It prints the paid calls and asks first.
- The dry run printed 6 calls, about $0.012; the human said yes.
- Real run: the two-chunk test passed (per-pin row 0.4708, total-current row 0.0761; rows of STM32F205 Table 12, page 70). One `rerank` row is in the cost log ($0.002).
- `CLAUDE.md` updated: the Layer 5 status entry, the Cohere access note, and `rerank_cache` in the Schema section.
- The layer's one code review (code-review skill): 10 findings. Fixed 4, checks pass after them (550 tests), review recorded with `tools/review_gate.py --reviewed`:
  - A call is logged to the cost log as soon as its answer arrives, so an incomplete answer or a failed later page is still logged.
  - The 20 seconds are counted from the end of a request, not its start, so time spent in boto3's retries does not shorten the gap.
  - The cache key is the model id only. The token limit is not in it, because the cut text is what is hashed; a change of the limit re-sends only the texts it cuts. The two scores of the first real call were stored under the old key, so the two-chunk test is paid once more ($0.002).
  - Switched off, `rerank` returns copies with `search_score` too, so both paths give the same hit shape.
- Review findings not changed:
  - The characters / 4 measure runs low (Titan measured 1.29 times more), so a chunk cut to 400 estimated tokens may be over the 500 tokens AWS counts as one document. With 30 candidates this cannot pass 100 documents, so a call is still one query. A call with close to 100 long documents could be billed as 2 while the log says 1.
  - The spacing is per process: a second process started within 20 seconds is not held back and relies on the retries.
  - boto3 may repeat a request after a timeout, and a paged answer is more than one request; both are logged as one query.
  - Only `scripts/show_rerank.py` creates `rerank_cache` (through `db.create_schema`). It exists in `rag-pg` now; a new database gets it from `create_schema`.
  - A dry run followed by the real run reads the cache twice.
- After the access fix: `python scripts\show_rerank.py --yes` made 6 calls ($0.012); a second run made 0. Cost log: 7 `rerank` rows, $0.014 in total.
- Five-question review (`runs/rerank_review.md`): an answer chunk is at rank 1 for four of five questions (three before). The reworded LM35 question gained the most (answer chunks from 4 and 11 to 1 and 2). The STM32 question is mixed: Table 12 moved to rank 1, but the p104 text chunk left the top 5 and contents pages came in. "TCTH022BE supply voltage" stays at rank 4. Scores differ in level between questions (best hit 0.87 against 0.60).

Problem:

- What: the second rerank call was refused with "not authorized to perform the required AWS Marketplace actions (aws-marketplace:ViewSubscriptions, aws-marketplace:Subscribe)".
- Why: Cohere Rerank is sold through AWS Marketplace. The first use of such a model makes AWS subscribe the account to it, and the dev user's Bedrock-only policy does not allow that. The first call was answered before AWS finished that check.
- Fix, as it went: the human added the two actions to the dev user as an inline policy. (The managed policy `AmazonBedrockMarketplaceAccess` was the first idea and is the wrong one: it is for SageMaker-hosted Bedrock Marketplace models and has neither action.) The next run was refused once more, but it started the subscription: AWS emailed that the Cohere Rerank v3.5 offer was accepted (agreement start 21:00 UTC). A run a few minutes later went through.

Decisions:

- The Rerank API is used, not InvokeModel with a Cohere body (that body could not be verified).
- A score is cached per (question, sent text, model), because the model scores each pair on its own. So a re-run is free, changing k costs nothing, and only texts not seen before are sent.
- The text sent is cut so that question plus text stay within `RERANK_MAX_TOKENS` (400, characters / 4). The hit keeps its full text. A full `fixed_400` chunk loses its last few dozen characters; `page` and `fixed_1024` chunks are scored on their first part.
- Calls are spaced 20 seconds apart inside one process; boto3 adaptive retries cover throttling beyond that.
- The cost log gets one row of 1 query per call (the API does not report billed units).
- A returned hit is a copy with `score` = relevance score and `search_score` = the score it came in with.

Still open:

- Done later the same day: the human deleted the temporary Marketplace policy and merged the layer. One new rerank call made after the deletion was answered ($0.002, 8 queries and $0.016 in total), so the Bedrock-only policy is enough now that the account is subscribed.
- Layer 7: use `rerank.calls_needed` in the dry run and print the time.
- Cycle 2: `rerank` writes to the database (the cache), like `question_vector`.

## 2026-10-13 — Session 5: Layer 4 (retrieval), parallel build in progress

Status at the end: Layer 4 is built, reviewed and merged (PR #4, `37b6163`). The full checks pass with 518 tests (350 existing plus 168 in `tests/test_search.py`). The by-eye review is in `runs/search_review.md`. Next is Layer 5, when the human says so.

What we did:

- Readiness check: `main` clean, `rag-pg` up, 5,501 chunks stored.
- Tried the search rules on the real chunks before writing the contract (read-only queries on `fixed_400` and `page`):
  - Plain `ts_rank` fails the part-number test. For "TCTH022BE supply voltage" the top hit was an STM32 table-of-contents chunk, because `ts_rank` counts matches and does not know that `TCTH022BE` is rare (2 chunks) and `supply` is common. Weighting each term by rarity puts a chunk with the part number first. It runs in 1 to 25 ms.
  - With the rarity weight, no stop-word list of our own is needed, so `english` vs `simple` stays a one-change comparison.
  - One term at a time through `plainto_tsquery` is safe for any input; an empty or all-stop-word question returns no rows.
  - `EXPLAIN` on the vector query shows `Sort Key: (c.embedding <=> ...)`; exact search took 63 ms.
- Plan approved by the human (parallel: two `layer-builder` agents and one `test-writer`).
- Step 0 by the lead, before the agents started (350 tests still pass):
  - `rag/config.py`: `DEFAULT_STRATEGY = "fixed_400"` (a placeholder until Layer 8), `KEYWORD_CONFIGS`, `KEYWORD_CONFIG = "english"`, `RRF_C = 60`, `DETECT_PART = False`, `PART_ALIASES`.
  - `text_hash` and `embed_key` moved from `rag/load.py` to `rag/embed.py` (load imports them), so the query path does not import the PDF and chunking code.
  - The `database` and `conn` fixtures moved from `tests/test_db.py` to a new `tests/conftest.py`.
- `scripts/show_search.py` written by the lead (not run yet): vector, keyword (`english` and `simple`) and hybrid top 5 for five questions. It prints the paid calls and asks first.
- Agents started together: builder A owns `rag/db.py` (`nearest_chunks`, `keyword_chunks`, `explain_nearest`), builder B owns `rag/search.py`, the test writer owns `tests/test_search.py`.

- Agent reports, all three finished with no departure from the contract:
  - Builder A: `nearest_chunks`, `keyword_chunks` and `explain_nearest` added to `rag/db.py`. On the real `fixed_400` rows, "TCTH022BE supply voltage" returns a TCTH chunk first and `EXPLAIN` shows `<=>` in the Sort Key.
  - Builder B: `rag/search.py` with `query_terms`, `rrf`, `detect_part`, `question_vector`, `vector_search`, `keyword_search`, `hybrid_search` and `search`.
  - Test writer: `tests/test_search.py`, 168 tests, all passing; the pure-function tests need no database.
- Integration by the lead: read both builders' code, ran `tools/checks.py` (518 passed), and ran keyword and hybrid searches through the joined code on the real chunks (read-only). Nothing had to be changed to make the pieces fit.
- Noted by builder A for Layer 7: a datasheet filter changes the keyword ranking, because inside one datasheet its own part number is no longer rare.

- By-eye review, after the human's yes: `python scripts\show_search.py` made 5 Titan calls (70 tokens, about $0.0000014, 5 cost log rows); a second run made 0. Hybrid had an answer chunk in the top 5 for all five questions and at rank 1 for three. The two sides failed on different questions: keyword search found the LM35CA accuracy table that the vector side had at rank 10, and the vector side found the quiescent current table for the reworded question. `english` beat `simple` on two questions. The weak one is "TCTH022BE supply voltage": the answer chunk does not contain the part number, so it is only at hybrid rank 4. Written up in `runs/search_review.md`.
- The layer's one code review (code-review skill): 9 findings, none a wrong result on the current data. Fixed 6:
  - `search()` returns `[]` for a question with no words in every mode, and never sends it to Titan.
  - Arguments left as `None` take their value from `rag/config.py` or `embed.embed_text` when the function is called, not at import. So a setting changed later is used, and an embedder replaced in a test cannot be bypassed into a paid call. This changes the default values in the contract (told to the human in the hand-over).
  - `nearest_chunks` orders chunks with equal distance by id, in Python, so the raw `<=>` stays alone in `ORDER BY`.
  - New `search.uncached_questions`, used by `show_search.py` to count paid calls, so the count and the cache use one key.
  - The keyword columns in `rag/db.py` are derived from `config.KEYWORD_CONFIGS`.
  - `show_search.py` explains a Bedrock refusal instead of a traceback; `hybrid_search` computes the ranks once.
- Not changed, recorded in `CLAUDE.md`: `detect_part` matches by prefix (`LM358` would select LM35; it is an experiment, off by default); the question cache is keyed on the exact text and grows with every new question (a Cycle 2 decision).
- Checks after the fixes: 518 passed. Review recorded with `tools/review_gate.py --reviewed`. `python scripts\show_db.py` still ends with "OK".
- `CLAUDE.md` status updated: Layer 4 built, Layer 5 next.

Decisions:

- Keyword rank = sum over question terms of rarity weight × `ts_rank(..., 1)`, where the weight is `ln(1 + (N - df + 0.5) / (df + 0.5))`.
- Tie rule for RRF: score descending, then chunk id ascending.
- Question vectors are kept in `embedding_cache` (`search.question_vector`), as planned for Layer 7.

Still open:

- Done later the same day: the human merged Layer 4 as PR #4 (`37b6163`) and deleted the branch locally and on GitHub. Local `main` matches `origin/main`.
- Known keyword limits found on the real data, not fixed in this layer: Postgres keeps `VDD/VBAT` as one token (322 such tokens), so `VDD` does not match it; `STM32F205` as an exact word is in 1 chunk (the datasheet writes `STM32F205xx` and `STM32F20x`), and prefix matching is not used because `GPIO1` would then match `GPIO16`; `-40` is stored as a signed token, so `40` does not match it.

## 2026-10-13 — Session 4: Layer 3 (embeddings and storage), in progress

Status at the end: Layer 3 is built, loaded, reviewed and merged (PR #3). 350 tests pass; 5,501 chunks are stored with vectors; the load cost $0.0173. Next is Layer 4, when the human says so.

What we did:

- Plan approved by the human (single agent). Measured while planning: 5,501 chunks over the seven strategies, but only 2,604 different texts, because table chunks repeat across strategies of the same size.
- Checked the Titan V2 request in the Bedrock user guide: `inputText` (one string per request), `dimensions` (1024, 512 or 256), `normalize` (default true); the response has `embedding` and `inputTextTokenCount`. The page does not state the input limit; the longest chunk is 6,476 characters, far below the 8,192 tokens / 50,000 characters usually quoted.
- New `rag/db.py` (all SQL): `connect`, `create_schema`, `upsert_document`, `replace_chunks`, the embedding cache functions, `count_chunks`, `strategy_counts`, `embedding_dims`, `list_documents`, `sample_chunks`, and the test-schema helpers.
- New `rag/load.py`: `plan_load` (no paid call), `load_document`, and the command `python -m rag.load` (prints calls and cost, stops) / `python -m rag.load --run`.
- `rag/embed.py`: `embed_texts` (4 calls at a time, one cost log row per batch), adaptive retries on the client. `rag/costlog.py`: `read_rows`. `rag/config.py`: `EMBED_WORKERS`, `EMBED_BATCH`, `DOCUMENTS`.
- New `tests/test_db.py` (15 tests, throwaway schema, fake embedder, skips without Postgres), `tests/test_embed.py` (6 tests, fake Bedrock), `scripts/show_db.py` (the acceptance check).
- `python -m rag.load` created the three tables in `rag-pg` (free) and printed: 2,604 paid calls, about 666,540 tokens, about $0.0133.

Decisions:

- Vectors that were paid for are kept in an `embedding_cache` table keyed by the SHA-256 of the text. A text is embedded once, a re-run costs nothing, and a stopped run carries on.
- Cost log: one row per batch of up to 100 texts, not one per call.
- Schema against the draft: `documents.name` unique plus a `file` column; `chunks.chunk_index`; two keyword columns `tsv_english` and `tsv_simple`, each with a GIN index, so Layer 4 can compare them without a migration.
- Document details in `rag/config.py`: STM32F205/207 (DS6329 Rev 18), TCTH0xxxE (Rev. 2.0.A), ESP32 (Version 5.3), LM35 (SNIS159H).

Problems:

- A test showed that after one failed embedding call, calls queued behind it could still run (a worker takes its next text before the failure is noticed). Fixed with a shared stop flag in `embed_texts`.
- The TCTH file is named `..._20230425` but its pages print `2026-04-07, Rev. 2.0.A`. The printed revision is what is stored.

- Paid step 1, after the human's yes: `python -m rag.load --run --doc TCTH022BE_datasheet_en_20230425`. 110 calls, 30,087 real tokens ($0.0006), 1.18 times the estimate; 234 rows stored, 7 cost log rows.
- Paid step 2, after a second yes with the corrected figure (2,494 calls, about 755,000 tokens, about $0.015): `python -m rag.load --run` started. It runs at about 1 call per second, because the account's Titan request limit is low and the client slows down when throttled. No call fails and nothing costs more; the load takes about 40 minutes and each batch of 100 is saved as it goes.
- The "Schema" section of `CLAUDE.md` now shows the tables as built (source: `_TABLES` in `rag/db.py`).
- The layer's one code review ran with the code-review skill while the load ran: 10 findings, none a wrong result in the data. Fixed 8: the Bedrock client is made before the worker threads start; a cost log that cannot be written no longer throws away paid vectors (it prints a warning with the tokens); a database error mid-load gets the same plain "run it again" message as a Bedrock error, and the spend summary cannot hide another error; `--run` now asks `[y/N]` before paid calls unless `--yes` is given; a document detail given as None keeps its stored value, and a document missing from `config.DOCUMENTS` prints a warning; `scripts/show_db.py` flags stored rows for a document or strategy that no longer exists, and gives the `docker start rag-pg` hint; `tests/test_db.py` connects in a session fixture, not at import. Not changed: `EMBED_DIMENSIONS` is still fixed in the table columns (the docstring now says a change needs new tables), and each load still asks the cache twice (cheap). Checks pass after the fixes (350 tests); review recorded with `tools/review_gate.py --reviewed`.

- The full load finished (exit 0) after about 45 minutes: 833,043 tokens, $0.0167, 38 cost log rows. With step 1 the layer cost 863,130 tokens, $0.0173, in 45 batch rows. Real tokens were 1.29 times the characters / 4 estimate.
- Acceptance checks, all passed: `python scripts\show_db.py` shows every one of the 28 document and strategy counts equal to Layer 2 (311, 1,038, 1,062, 797, 805, 911, 577; total 5,501) and `vector_dims` 1024. A second `python -m rag.load --run` made 0 paid calls, added 0 cost log rows, and left the counts unchanged.
- The human asked why the load was slow. Answer: batches of 100 arrive exactly 100 seconds apart whatever their token count, so the limit is on requests (about 60 a minute), not on text size or the database. More workers do not help. The quota can be read, and an increase requested, in Service Quotas (Amazon Bedrock, Titan Text Embeddings V2 requests per minute, us-east-1); not checked yet.
- `CLAUDE.md` status updated: Layer 3 done, Layer 4 next.

Still open:

- Done later the same day: the human merged Layer 3 as PR #3 (`4d20ab2`) and deleted the branch locally and on GitHub. Local `main` matches `origin/main`.
- Document ids in `documents` are 1, 8, 22 and 29, not 1 to 4: each repeated upsert uses up a number from the id counter. Harmless; nothing depends on the values.
- Layer 7: at about 1 Titan call per second, 40 questions take about 40 seconds per run unless question vectors are cached. Decide in the Layer 7 plan.
- Confirmed by the human in Service Quotas (us-east-1): Titan Text Embeddings V2 on-demand is 60 requests a minute on this account (AWS default 6,000) and 300,000 tokens a minute, both "Not adjustable". The slow load was this quota, and it cannot be raised from that page. 
- The human then read the other three quotas (requests a minute, all "Not adjustable", AWS default in brackets): Cohere Rerank 3.5 is 3 (250), Nova Lite 100 (2,000), Nova Pro 13 (250), Nova Pro latency-optimized 1 (10, not used). The rerank quota is the tight one: one call every 20 seconds, so 40 questions take at least 14 minutes per reranked run, and the public demo could rerank only 3 questions a minute. Consequences are written into `CLAUDE.md` (Current status): pace and cache rerank calls at Layer 5, limit and cache reranked runs at Layer 7, print time as well as cost in dry runs, and decide the demo's reranker use in the Cycle 2 plan. Seeing a quota row does not prove access to Cohere; the first call at Layer 5 is still the test.

## 2026-10-13 — Session 3: Layer 2 (chunking), the first parallel build

Status at the end: Layer 2 is done and merged (PR #2). Next is Layer 3, when the human says so.

What we did:

- Confirmed on GitHub that the workflow passed for the three pushes to `main` that triggered it (first runs of the push trigger).
- Verified the Titan V2 price from the Bedrock pricing page, pasted by the human: $0.02 per 1M input tokens on-demand, $0.01 batch. It matches `EMBED_USD_PER_1K_TOKENS = 0.00002`; only the comment in `rag/config.py` changed.
- Region: the console opened in Ohio (us-east-2). The console region is only a view; the code sets `us-east-1` in `rag/config.py` and there is no `~\.aws\config` to override it. No regional AWS resource exists yet.

- Set up parallel layer builds at the human's request. Added `.claude/agents/layer-builder.md` and `.claude/agents/test-writer.md`, and a "Parallel layer builds" section in `CLAUDE.md` (which layers split, how a build runs, the rules for the agents). The same two definitions and the rules, with project details removed, went into `..\project-template` (`CLAUDE.md`, `SETUP.md`, `.claude/agents/`). No agent has been run yet.

Decisions:

- The 40 evaluation questions will be written together at Layer 7, not by the human alone.
- Parallel builds: Layers 2, 4 and 7 are built by several agents with Claude as the lead; Layers 3, 5, 6 and 8 and the Cycle 2 steps by one agent unless a plan says otherwise. The lead joins the pieces, runs the full checks and runs the one code review. Agents own separate files in the normal folder (no worktrees, because the parsed files and the venv are not in git), never use git, never make paid calls and never edit the shared files. The test writer works from the plan and does not read the new code. Layer 2 is the trial: keep or drop on the result.

- Git rule tightened by the human: Claude asks before every commit to `main`, small changes included. Reason: Claude pushed two commits to `main` this session (the Titan price note, the parallel-build setup) without saying so first. Written into `CLAUDE.md` and the project template.
- Layer 2 plan approved by the human (chunking, first parallel build): seven strategies, token measure of characters divided by 4, chunks never cross a page, tables written one row per line with their header labels, text labels and units filled down but never numbers, "Figure" tables skipped. Three agents: text builder (`rag/chunk_text.py`), table builder (`rag/chunk_tables.py`), test writer (`tests/test_chunk.py`); the lead writes `rag/chunk_base.py`, `rag/chunk.py` and `scripts/show_chunks.py`.
- Layer 2 build started, in the working folder on `main` with nothing committed (the human will branch, commit and open the PR at the end). The lead wrote `rag/chunk_base.py` (token measure, chunk format), the chunking settings in `rag/config.py`, `rag/chunk.py` (joins the chunkers, writes `runs/chunk_counts.csv`) and `scripts/show_chunks.py`. Three agents were started together: text builder, table builder, test writer.- Text builder reported: `rag/chunk_text.py` written, ruff clean, its own check passed on all four files (no chunk over its size, fixed chunks reproduce each page's words). It tightened the heading rule beyond the plan: a line ending in `:` is rejected, a section number cannot start with 0, a title starting with a unit (`1 Mbyte`) is rejected, and a contents page gives no headings. Known heading misses it reported: all-capital titles (`3.25 SDIO`), titles starting with a digit (`6.3.20 12-bit ADC characteristics`), the unnumbered TCTH sections 1 to 9, and a few numbered footnotes wrongly taken as headings. 
- Table builder reported: `rag/chunk_tables.py` written to the plan, ruff clean, all 259 tables chunk within 256, 400 and 1024 tokens. It also reported that the plan's rules gave wrong output on real tables (see "Problems hit").
- Test writer reported: `tests/test_chunk.py`, 262 tests written from the plan without reading the code; all passed against the builders' first versions.
- Integration by the lead: three rules in `rag/chunk_tables.py` changed (below), the tests for them rewritten and 12 added. `tools/checks.py` passes: 323 tests. `python -m rag.chunk` wrote `runs/chunk_counts.csv`. Table chunks read by eye for STM32 pages 14, 70, 83; LM35 pages 5, 6, 9; ESP32 pages 14, 20, 68; TCTH pages 2, 6. 
- Code review (the one review for this layer, recorded with `tools/review_gate.py --reviewed`): 10 findings. Fixed 6: a group header that starts in the first column (STM32 Table 8, pages 46 to 56: the package names over the pin numbers) is now read as a two-row header, so a pin number says which package it belongs to; a heading row inside a table is no longer filled down into the rows under it; a long cell in a split row is cut between words, not mid-word; `chunk.text_chunks` no longer fails for `page`; a heading with no text of its own joins the block below it (heading-only chunks went from 43 to 17); the `rerank_limited` comment in `rag/config.py` now says that a 400-token chunk can still pass the reranker's limit by the length of the question. Found while checking the first fix: ESP32 page 11 has a figure's text caught in the table's first row, so a group header over 60 characters is now ignored. Not fixed, listed under "Still open": three-row headers, a bus index at the very end of a cell, the slow word loop, two copies of `hard_cut`. One finding was judged not a defect (a `null` in both header rows takes the label on its left).
- Final checks: `tools/checks.py` passes, 329 tests (46 Layer 1, 283 Layer 2).
- Final chunk counts for the four datasheets together (text + table): `page` 311 + 0; `fixed_256` 460 + 578 = 1,038; `fixed_256_overlap` 484 + 578 = 1,062; `fixed_400` 375 + 422 = 797; `fixed_400_overlap` 383 + 422 = 805; `structure_aware` 489 + 422 = 911; `fixed_1024` 306 + 271 = 577. Ten figure tables are skipped (7 STM32, 3 LM35). Per-document numbers are in `runs/chunk_counts.csv`.
- The human branched, committed and merged Layer 2 as PR #2; the workflow passed on the PR and on the merge to `main`. The human then kept parallel builds for Layers 4 and 7, and started `rag-pg` for Layer 3.
- How the parallel build went: the three agents took about 3 to 6 minutes each, side by side, and used about 260,000 tokens between them. The tests written without sight of the code passed first time against both builders, so the contract was clear enough. The table builder's report was the most useful output: it followed the plan and then listed the real tables where the plan was wrong, which a single builder might have quietly worked around. Cost: the lead still had to rewrite three rules and their tests at integration, because the plan's table rules had not been tried on real data first. Lesson for Layer 4: try the contract's rules on real data during planning.

Problems hit:

- Layer 2, merged cells filled into the wrong row. What: on ESP32 page 14 one pin's functions (`ADC1_CH7, RTC_GPIO5`) were copied onto the ten pins below it, and on STM32 page 14 "Yes" was copied into the wrong part columns. Why: the parser writes every merged cell as `null`, whether it is merged with the cell above or the cell to its left, and the plan's rule read every `null` as "same as above". Fix: a `null` is filled from above only when it comes before the first filled cell of its row, or sits in a unit column. Any other `null` is read as part of the cell on its left, and that cell is labelled with all the columns it covers (`LM35 MIN / LM35 TYP / LM35 MAX: ±0.4`).
- Layer 2, group labels on two-row headers. What: STM32 Table 23 labelled the maximum at 25 °C as "Typ", and TCTH page 6 gave the 25 °C maximum the label of the -40 to 125 °C group. Why: the plan shared a group label out evenly over the sub-columns and ignored that a `null` header cell belongs to the header on its left. Fix: a filled header cell names its own column, a `null` takes the group on its left, and only blank cells are shared out.
- Layer 2, footnote stripping removed real data. What: `EMAC_TXD[0](O)` lost its bus index and `2[15]-1` became `2-1`. Why: any `[n]` or `(n)` was treated as a footnote marker. Fix: a marker is removed only at the end of a word, and never when numbered 0.
- Layer 2, a number written with a space after its sign (`≤ 3.6`) was not seen as a number and could be copied down. Fix: the number test allows one space after the sign.

- The Cost and usage box on the console home showed access denied. Why: the human was signed in as the dev IAM user, which has had a Bedrock-only policy since 2026-10-12. Fix: browse the console as root or an admin; leave the dev user narrow.
- `python scripts\show_parsed.py lm35` crashed with `IndexError`. Why: the page number was left off. Fix: `python scripts\show_parsed.py lm35 4`. The script gives no usage message for this case.
- Cohere Rerank 3.5: as root, "Open in playground" and the three-dot menu were greyed out in the Bedrock console. This does not show whether access is granted. Left for the first call at Layer 5.

Still open:

- Cohere Rerank 3.5 access and the rerank IAM action names (Layer 5).
- Parallel builds: for Layer 4, try the contract's rules on real data during planning (the `/agents` command no longer exists; the two definitions loaded without a restart).
- Layer 2 known limits, for Layer 7 to keep in mind:
  - Sections are missed for all-capital titles (`3.25 SDIO`), titles that start with a digit (`6.3.20 12-bit ADC characteristics`) and the unnumbered TCTH sections 1 to 9; a few numbered footnotes are taken as headings (STM32 page 116, ESP32 pages 23 and 25). A check that heading numbers never go backwards would remove those.
  - Tables with three header rows keep only two: the third comes out as a data row (STM32 pages 84, 160, 161; the ESP32 GPIO matrix, pages 63 to 68).
  - A merged cell in a value column is left empty, so some LM35 "Tested Limit" and "Design Limit" lines carry no value. A value that spans columns is labelled with all of them. The real fix is for the parser to record whether a merged cell joins the cell above or the cell beside it.
  - Three uncaptioned figure fragments are still chunked as tables (STM32 pages 103 and 163, TCTH page 8).
  - A bus index at the very end of a cell (`PA[15]`) would be stripped as a footnote marker. None occurs in the four datasheets.

## 2026-10-12 — Session 2: pre-build checklist and Layer 1 (PDF parsing)

Status at the end: Layer 1 code and automated tests done. The manual table review is one third done (4 of 12 pages). Next is the rest of that review, then Layer 2.

What we did:

- Cleared the pre-build checklist: four datasheets confirmed final, first commit pushed by the human, Free plan date and Budget alerts confirmed.
- Replaced AdministratorAccess on the dev IAM user with an inline Bedrock-only policy. Titan still embeds; IAM and S3 calls return AccessDenied.
- Wrote `rag/parse.py`: text and tables per page, header and footer removal, printed page labels, table captions, output to `runs/parsed/<doc>.json` (each page has `text`, `text_outside_tables` and `tables`). All four files parse in about 30 seconds: 311 pages, 263 tables.
- Wrote `tests/test_parse.py` (38 tests, all pass), `conftest.py` so `import rag` works under pytest, and `scripts/show_parsed.py` for the table review.
- Checked one table page per datasheet against a rendered image of the PDF page. Every value, unit and symbol matched. Recorded in `runs/parse_review.md`.

- Added the hooks: `.githooks/pre-commit` and `tools/checks.py` (secret scan, ruff, pytest before each commit), and a Claude Code Stop hook (`.claude/settings.json`, `tools/review_gate.py`) that reruns the checks and asks for a code review when code has changed. Installed `ruff`, added `ruff.toml`, and fixed the 4 lint findings in the existing code.
- Ran the built-in code review on all of it (10 findings). Fixed 7: header removal now drops only the exact flagged lines; the pre-commit secret scan reads the staged copy of each file; the password pattern covers quoted values and `POSTGRES_PASSWORD` and no longer trips on an empty `KEY=` line; tables that only mention a figure are kept (this restored the revision-history tables: 257 to 263 tables); captions need `Table n.` or `Table n:`; a caption is inherited only by a table at the top of its page; image-only pages print a warning. Left as known limits: a footnote marker directly after a number can read as part of the value; lint and tests in the pre-commit hook run on the working files, not the staged copies; the review gate records a review as requested, not as done.

Decisions:

- Claude builds a layer only when told to, starting in plan mode and building after the plan is approved. Layer 1 was started without that go-ahead; this rule is the correction.
- Build issues are explained in simple language: what, why, how to fix.
- Work reaches GitHub through a PR that the human opens and merges.
- Code review: once per layer, before the PR. After fixing findings, re-run the checks only. A second review only if a fix rewrote logic substantially; never more than two per layer. The Stop hook was rewritten to follow this, and Claude records each review with `python tools/review_gate.py --reviewed`. This layer has both of its reviews recorded.
- The human does all git commits and pushes. `CLAUDE.md` and `progress.md` stay tracked in the public repo.
- `x_tolerance` 1.5 for all files; the pdfplumber default of 3 glued words together in the ESP32 and LM35 files.
- Subscripts are joined to their base character ("VDD", not "V" and "DD" on separate lines).
- µ and Ω are stored in one spelling each; Symbol-font glyphs in the STM32 file are mapped to real characters.
- A header or footer is a line that repeats at the same height in the page margin on at least 3 pages. Table captions and rows inside tables are protected.
- Merged table cells are stored as `null`; filling them down is left to the chunker.

Problems hit:

- None of the datasheets is scanned.
- The Read tool cannot render PDF pages here (no poppler), so pages were rendered with pdfplumber's `to_image` for the visual check.
- Some figures are still parsed as tables (STM32 ballout and timing diagrams, LM35 graph grids). Listed in `runs/parse_review.md`.

Still open:

- The human's 8 pages of the table review.
- Parser decisions from the second review, for the Layer 2 plan: the header rule removes a margin line that repeats on only 3 pages (CLAUDE.md says "most pages"); tables can carry a "Figure n." caption and LM35 graph grids are still kept as tables; the caption fallbacks accept some non-captions ("Sprocket Holes", "Voltage"); a table dropped as a figure grid is not counted anywhere; a scanned PDF with a text stamp on each page would not be detected.
- Hook limit: lint and tests in the pre-commit hook run on working files, not staged copies.
- Titan V2 price (before Layer 3).
- The rerank IAM action names in the new policy are from memory (verify at Layer 5). Cohere may need a one-time Marketplace enablement from the console.

- Added `.github/workflows/tests.yml`: on pull requests into `main` it installs the dependencies and runs ruff and pytest the way `tools/checks.py` does. On GitHub 14 tests run and the 6 datasheet tests skip (the PDFs are not in git).
- Found and fixed a paid-call leak: `pytest -q` was collecting `scripts/test_embed.py` because of its name and running it on import, so every test run (and every hook run) made a real Titan call. Added `pytest.ini` (`testpaths = tests`) and a `__main__` guard in the script.
- Second code review (10 findings, none on the workflow). Fixed 2 in `tools/checks.py`: a failed git command now fails the secret scan instead of passing with nothing scanned, and deleted files count as changes; the scan also catches a Postgres connection URL that has a password in it. The other 8 are parser heuristics and hook limits, left open and listed under "Still open".
- After PR #1 was merged, added the progress-log hook: `tools/progress_gate.py` as a second Stop hook. It sends Claude back to write or update today's entry in this file when files have changed and the log has no entry for today or is older than the latest change. Tested for each case. It was not given a code review: it is a small tooling change, not a layer.
- The human started the table review and found a split header on LM35 page 6 ("TEST CONDI" | "TIONS"). What: one header cell came out as two. Why: the header spans two columns, but the table was detected with a border through it, so the word was cut there. Fix: `rejoin_split_cells` in `rag/parse.py` reads two cells as one when a word crosses their border. It repaired the same fault on LM35 pages 4, 7, 8, 9 and 10 and dropped four graph grids that had been kept as tables (259 tables now, 39 tests). `scripts/show_parsed.py` now prints an aligned grid with a key (`^` merged, `-` empty).
- Rules added by the human: PRs are for layer builds only and the human handles those; small changes are committed and pushed straight to `main` by Claude; the code review runs once at the end of a layer, called by Claude, never for small changes.
- Noticed, not fixed: LM35 pages 7 and 10 lost their inherited caption after the "top of page" rule (an unnumbered heading sits above the table); two-line vertical labels in the STM32 pin tables read in reverse order ("type Pin" for "Pin type"). Both go into the Layer 2 plan.
- Workflow: added a run on pushes to `main` (skipped when only Markdown changed), pinned the runner to `ubuntu-24.04`, and moved to `actions/checkout@v6` and `actions/setup-python@v6` to clear GitHub's Node 20 warning. Not yet run on GitHub.
- Git rule changed by the human: Claude commits and pushes small changes straight to `main`; the human keeps branches, PRs and merges for layer builds. The first push was rejected ("push declined due to repository rule violations") because `main` has a ruleset that requires a PR; the human added themselves to its bypass list and the push then went through.
- Claude finished the table review at the human's request: rendered the 8 remaining pages as images and compared them with the parsed tables. Match: STM32 71 and 90, ESP32 55, TCTH 2 and 4. Defects: LM35 4 and 6 (a value loses its MIN/TYP/MAX column where the PDF draws no line between those columns, because the parser finds columns from ruled lines) and ESP32 20 (`GPIO16` with footnote 2 reads `GPIO162`, because the raised digit has no space before it). Neither is fixed; both are written up in `runs/parse_review.md` with a fix idea.
- `show_parsed.py` shows an empty cell as `(blank)`, so it cannot be mistaken for a dash printed in the PDF.

- Fixed both table defects at the human's request, the same day. (1) Values with no column lines: `split_values_by_column` gives each number the column it sits under (102 LM35 rows on pages 4, 6, 7, 9, 10). (2) Glued footnote markers: a raised number is written in brackets, `GPIO16[2]`. The first version of each fix broke something else, caught by comparing every changed row before and after: centred values in truly merged cells were moved to one column (STM32 features table, TCTH page 2), and I2C became `I[2]C`. Both were corrected (a centred single number is left alone; a raised number followed directly by a letter is part of a name) and each has a test. The three defect pages were re-checked against the page images and now match. 46 tests pass.
- Made a reusable project template at `..\project-template` (next to this project, not in this repo): the hooks, the checks, the two Claude Code Stop hooks, the GitHub workflow, lint and test settings, a `CLAUDE.md` holding the working rules with a marked place for the blueprint, an empty `progress.md` and a `SETUP.md`. Everything specific to this project was removed. Tested on a fresh copy: checks, secret scan, both gates before and after a first commit.

Spend this session: 19 single-sentence Titan calls (361 tokens, about $0.000007). One was the intended policy test; 18 came from the pytest leak described above.

## 2026-10-11 — Session 1: Layer 0 (setup and guardrails)

Status at the end: Layer 0 done. Next is Layer 1, PDF parsing.

What we did:

- Confirmed the Python environment: `.venv` on Python 3.14.6, with `pdfplumber`, `psycopg`, `boto3`, `numpy` and `pytest` importing.
- Created `.gitignore` at the `P2 - RAG Pipeline` root before any other file, then ran `git init` there (branch `main`, no commits yet). Ignored: `.env`, `.aws/`, `.venv/`, `__pycache__/`, `runs/`, `datasheet-rag/data/pdfs/`, `Project2_Study_Guide.pdf`.
- Created the folder layout under `datasheet-rag/` (`rag/`, `rag/eval/`, `data/pdfs/`, `runs/`, `tests/`, `scripts/`) and moved the four datasheets into `data/pdfs/`.
- Wrote `rag/config.py` (region, model ID, N and k, `.env` loader), `rag/costlog.py` (appends to `runs/cost_log.csv`), `rag/embed.py` (one Titan V2 call) and `scripts/test_embed.py`.
- Started the `rag-pg` container. pgvector 0.8.7 is installed and psycopg connects with the password from `.env`.
- Set up AWS credentials. Notepad had saved the file as `[default].txt`; it was renamed to `credentials`.
- Passed the Layer 0 test: `scripts/test_embed.py` printed `1024` and added one row to the cost log.

Decisions:

- The git repo root is `P2 - RAG Pipeline`, so `CLAUDE.md` and `progress.md` are tracked; the code lives in `datasheet-rag/`.
- The datasheet PDFs stay out of git (vendor copyright).

Checked against AWS:

- Titan Text Embeddings V2: model ID `amazon.titan-embed-text-v2:0`; request fields `inputText`, `dimensions`, `normalize`; response fields `embedding`, `inputTextTokenCount`. `normalize` defaults to true.
- Bedrock in us-east-1 lists `amazon.nova-lite-v1:0`, `amazon.nova-pro-v1:0` and `cohere.rerank-v3-5:0`. Only Titan has been invoked.
- Cohere Rerank 3.5 is $2.00 per 1,000 queries, one query covering up to 100 chunks.

Problems hit:

- The first `InvokeModel` call returned "Your account is currently being verified". It succeeded on a retry some minutes later with no change on our side.

Still open:

- The Titan V2 price in `rag/config.py` (`EMBED_USD_PER_1K_TOKENS`) is from memory, because the pricing page did not show the figure. Confirm before Layer 3.
- The access key has administrator access; `CLAUDE.md` calls for a key scoped to the Bedrock models.

Spend so far: one Titan embedding call of a single sentence (see `runs/cost_log.csv`).
