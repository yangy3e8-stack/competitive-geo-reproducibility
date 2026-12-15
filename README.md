# Competitive-GEO Publication-Safe Reproducibility Bundle

This is the public-release version of the Competitive-GEO materials. It contains the MIT-licensed implementation, configurations, aggregate results, state-transition summaries, and redistribution-safe arena manifests. It intentionally omits raw E-GEO and Amazon-derived query/product text, prompts, cached model responses, and final documents.

## Data and licensing boundary

The code in code/ is released under the MIT license. That license does not apply to E-GEO, Amazon Reviews 2023, product descriptions, rankings, prompts, or model outputs. E-GEO is distributed under CC BY-4.0 with upstream terms for product fields. Amazon Reviews 2023 does not provide a blanket redistribution license. Users must obtain the upstream E-GEO data directly and comply with its current terms, the Amazon source terms, removal requests, and applicable law.

The files in data/ contain only arena IDs, candidate IDs, SHA-256 hashes, and candidate counts. Hashes enable verification without redistributing source text. The local full JSONL files used to create these manifests are not part of this public package.

## Reconstructing the fixed arenas

1. Obtain E-GEO from its official source: https://huggingface.co/datasets/psbagga17/E-GEO.
2. Follow the upstream license and acceptable-use conditions.
3. Convert the local E-GEO files with code/scripts/convert_egeo.py.
4. Run code/scripts/build_public_manifests.py against the local converted JSONL.
5. Compare the generated manifests with data/arena_manifest_500.csv, data/arena_manifest_100.csv, and data/arena_manifest_20.csv.

The manifest generator writes identifiers and hashes only. It does not publish or upload source text.

## Included materials

- code/ contains the Competitive-GEO implementation and experiment scripts.
- data/ contains publication-safe fixed-arena manifests.
- results/final/ contains aggregate tables, per-query metric tables, manifests, and state-transition summaries. Raw documents, prompts, caches, checkpoints, and model responses are excluded.
- CURRENT_BUNDLE.json records the camera-ready configuration.

## Reproduction

The calibrated 500-query experiments require a locally reconstructed input file:

    cd code
    python3 scripts/run_formal_experiments.py \
      --data /path/to/local/egeo_stratified_500.jsonl \
      --output ../results/reproduction_500 \
      --limit 500 \
      --suite all

Dynamic open-weight validation additionally requires Ollama and the named checkpoints:

    python3 scripts/run_local_llm_validation.py \
      --data /path/to/local/egeo_stratified_100.jsonl \
      --output ../results/reproduction_open_weight_100 \
      --limit 100 \
      --models qwen3:14b gemma3:12b \
      --seeds 13 29 47 \
      --counterbalance-order

The calibrated suite is cached-LLM-calibrated simulation, not online commercial reranking. The open-weight suite uses dynamic local-LLM ranking.

## Complete experiment map

The public package separates deterministic simulation from local-model audits:

| Stage | Purpose | Main output |
|---|---|---|
| 500-query calibrated suite | Main comparison of independent, greedy self-play, opponent-aware self-play, ranker robustness, heterogeneous budgets, platform mechanisms, and ablations | summary tables, per-query metrics, trajectories, and mechanism tables |
| Zero-edit-cost and zero-fidelity-penalty counterfactuals | Decompose aggregate utility loss into editing, fidelity, and exposure-quality reallocation | utility decomposition tables |
| Adoption sweep at 25%, 50%, 75%, and 100% | Test whether erosion grows with the share of adopting publishers | adoption summary tables |
| 20-round finite-horizon stress test | Distinguish short-run stabilization from persistent cycling | convergence, cycle, and state-transition tables |
| 100-query OpenWeight validation | Check the qualitative pattern with Qwen3-14B and Gemma3-12B, three seeds, and counterbalanced order | cross-model validation tables |
| 50-arena proxy agreement audit | Compare the calibrated proxy with an independent model judge | Spearman, Kendall, Top-1, and pairwise agreement |
| User-side audit | Measure answer completeness, source diversity, and unsupported-claim rate on frozen initial/final states | user-outcome table |
| Sensitivity analysis | Vary exposure temperature, exposure weight, and legacy rank weight | parameter-sweep tables |

The aggregate outputs for these stages are retained under results/final/. Files containing raw documents, prompts, model responses, caches, checkpoints, or final edited text are deliberately excluded from this public package.

## One-command local workflow

After obtaining E-GEO under its upstream terms and reconstructing the three local JSONL files as code/data/egeo_stratified_500.jsonl, code/data/egeo_stratified_100.jsonl, and code/data/egeo_stratified_20.jsonl, run the available stages from the code directory:

    bash scripts/run_revised_experiments.sh --local-limit 100 --long-rounds 20 --require-local

This command runs the 500-query calibrated suite, zero-cost counterfactuals, adoption sweep, utility decomposition, a 20-round stress test, 100-query local-model validation, proxy agreement, and the default user-side audit. Use --skip-local, --skip-proxy, --skip-user, or --skip-adoption when the corresponding resource or model is unavailable. The script writes resumable outputs under outputs/ and never uploads data.

For the complete 100-query user-side audit, run the user-outcome script separately on a locally reconstructed trajectory file:

    python3 scripts/run_user_outcome_audit.py \
      --input outputs/revised_calibrated_all/canonical_final_documents.jsonl \
      --output outputs/user_outcome_audit_100.csv \
      --model qwen3:14b \
      --arenas 100

All local-model stages require Ollama, the named checkpoints, and a running endpoint. The public package does not include model weights or API credentials.

## Public archival recommendation

Publish the code repository on GitHub and archive the exact release on Zenodo or Dataverse to obtain a DOI. Do not upload raw benchmark text until redistribution rights are confirmed. If those rights are unavailable, publish only this manifest-based package and the reconstruction instructions.

## Citation

Please cite Competitive-GEO and the upstream E-GEO benchmark:

- Repository: https://github.com/yangy3e8-stack/competitive-geo-reproducibility
- Archive DOI: https://doi.org/10.5281/zenodo.25217270
