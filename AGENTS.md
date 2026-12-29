# Agents: backlog and TODO tracker

This file is the single TODO list for the repo. Project context, decisions and evidence live in
`CLAUDE.md`. When an item closes, mark it `[x]` with the date and a one-line outcome, then move it
to **Done** below.

## Open

### Base image

- [ ] Re-run the 3.6.2 FIPS check on a real FIPS-enabled RHEL host when one is available; the
      simulated check does not replace it. Run `import cv2`, `import vllm` and `hashlib.md5()` in
      the image (expect md5 blocked, both imports fine), then start one small model end to end.
- [ ] Rebuild and push the approach-1 images that are still used (`gpt-oss/120B`,
      `granite/4.0-h-small-FP8`, `nemotron/70B-FP8`, `granite-guardian/3.2-5B`,
      `qwen3-embedding/8B`, Gemma) only if they are deployed from our own images rather than
      mirrored ModelCars; their Containerfiles now say 3.6.2 but published images are still 3.3.3.
      Standalone deployments pick up 3.6.2 on the next ArgoCD sync.

### Mirroring

- [ ] Mirror the needed ModelCars into the disconnected registry. All 99 buildable models have one;
      see `redhat_modelcar` / `modelcar_gb`. Size by `modelcar_gb`, not `weights_gb`.

### Verification on a live cluster or image

- [ ] Confirm `layer_types` in the gemma-3-12b-it config once downloaded (sliding-window ratio is
      assumed in the sizing docs).
- [ ] Test an `image` volume pod on the target OCP 4.21.z. It is the only way left to settle whether
      the built-in SCCs allow it (fixed in 4.20.15 and 4.22; 4.21 undocumented).
- [ ] Test `oci://` end to end on RHOAI 3.5 with `LLMInferenceService`. Documented as supported in
      both books, but every worked example uses `hf://`.

### Support

- [ ] Open a support case for RHOAI model serving on FIPS-enabled clusters. Docs confirmed silent
      twice (2026-10-04).

### Backlog: Qwen4 support (added 2026-12-29)

Qwen released Qwen4 on Hugging Face on 2026-12-03. Found on 2026-12-29 via the HF API:

| Repo | Notes |
|---|---|
| `Qwen/Qwen4-35B-A3B` | Upstream, MoE (35B total, ~3B active), not gated |
| `Qwen/Qwen4-35B-A3B-FP8` | Upstream FP8 |
| `RedHatAI/Qwen4-35B-A3B-NVFP4` | Red Hat rebuild |
| `RedHatAI/Qwen4-35B-A3B-MXFP4xFP8` | Red Hat rebuild |
| `RedHatAI/Qwen4-35B-A3B-MoNE20`, `-FP8-MoNE20`, `-NVFP4-MoNE20` | Red Hat rebuilds (MoNE20 variant; meaning not yet checked) |
| `RedHatAI/Qwen4-35B-A3B-speculator.dflash2` | Speculative-decoding draft model, not a standalone model |

Architecture is `Qwen4MoeForConditionalGeneration` (`model_type: qwen4_moe`). No ModelCar exists
yet: probed `rhai/modelcar-*:3.0`, `rhelai1/modelcar-*:1.5` and bare `rhai/*:3.0` for five name
forms on 2026-12-29, with a known-good Gemma path as the control.

- [x] **Q1 architecture gate: answered 2026-12-29, no Red Hat runtime can serve Qwen4 yet.**
      `Qwen4MoeForConditionalGeneration` first shipped in upstream vLLM **v0.36.0** (PR
      vllm-project/vllm#71659, merged 2026-12-04; absent at v0.35.0, `registry.py:655` at v0.36.0;
      both verified). Red Hat runtimes, all below 0.36.0:

      | Image | Newest tag | vLLM |
      |---|---|---|
      | `rhaiis/vllm-cuda-rhel9` (our base) | 3.3.7 | 0.13.0 |
      | `rhaii/vllm-cuda-rhel9` (GA, renamed) | 3.6.2 (2026-12-16) | 0.31.0 (label verified) |
      | `rhaii-preview/vllm-cuda-rhel9` | `v0.35.0` (2026-12-15) | 0.35.0 |
      | `rhaii-preview/vllm-cuda-rhel9:nemochonk` | 2026-12-18 | unknown; metadata has no version |

      No Red Hat doc or support article mentions Qwen4. Evidence: `logs/q1-qwen4-arch.md`,
      `logs/q1b-rhaii-ga.md` (gitignored).
- [ ] **Q1a: watch for a Red Hat runtime with vLLM >= 0.36.0.** Check new `rhaii/` GA tags
      (`skopeo inspect --config ... | jq '.config.Labels["com.redhat.aiplatform.vllm.version"]'`)
      and new `rhaii-preview/` tags. Until then, Qwen4 may run on non-FIPS test clusters with
      upstream `docker.io/vllm/vllm-openai:v0.36.0` (decided 2026-12-29; conditions in `CLAUDE.md`,
      "Upstream vLLM runtime as a stopgap"). FIPS clusters stay blocked on this item.
- [ ] Q1c: add a `standalone-upstream/` overlay for the Qwen4 ModelCar using
      `vllm/vllm-openai:v0.36.0` pinned by digest, with the `qwen4` tool/reasoning parsers, a
      writable `HOME`/`HF_HOME`/`VLLM_CACHE_ROOT`, and a not-FIPS / not-supported warning. Needs
      the Qwen4 ModelCar build first.
- [ ] Record Red Hat's support posture for information (not a gate; see "Sourcing policy" in
      `CLAUDE.md`): is any Qwen4 variant in the *Validated models* docs matrix or the HF
      validated-models collection? Add the rows to `model-list.txt` and regenerate both CSVs
      (`weights_gb` from canonical safetensors shards, per the method in `CLAUDE.md`).
- [ ] Re-run `./hack/probe-modelcars.sh` before building and periodically after. If a Qwen4
      ModelCar appears, switch to the ModelCar path (`standalone/` + `rhoai/` variants) by default.
      Until then, building our own image is the expected path, even if Qwen4 isn't Red Hat-supported.
- [ ] Tool calling: upstream vLLM uses `--tool-call-parser qwen4 --reasoning-parser qwen4` (added
      in PR #71659; vLLM Qwen4 recipe). Confirm the Red Hat tool-calling guide matches once a
      release adds Qwen4. Needed before it can be an OLS candidate. Native context is 1,048,576
      tokens (`text_config.max_position_embeddings`); size for a practical `--max-model-len`.
- [ ] Pick the variant(s) to support. Likely first choice is a single-GPU quantized build
      (upstream `Qwen/Qwen4-35B-A3B-FP8`, or `RedHatAI/...-NVFP4`, which needs Blackwell). Note the HF `safetensors.total`
      reports ~56.8B parameters for a "35B" model, so measure size from shard files, not
      parameter counts.
- [ ] Add a `qwen4/<variant>/` directory. Shape (per the ModelCar decision in `CLAUDE.md`):
      a self-built weights-only ModelCar plus `standalone/` and `rhoai/` variants, served by a
      Red Hat runtime that passes Q1a. Use Red Hat's ModelCar instead if one appears.
- [ ] Add GPU sizing via `hack/gen-sizing-docs.py` (10 users at native context) and update the
      model table in `CLAUDE.md`.
- [ ] Evaluate the `speculator.dflash2` draft model for speculative decoding once the base model
      serves.

## Done

- [x] Move the base image from `rhaiis/vllm-cuda-rhel9:3.3.3` to `rhaii/vllm-cuda-rhel9:3.6.2`:
      **done 2026-12-29.** Simulated FIPS check PASS with a valid negative control; every
      architecture, flag, tool parser and template path the repo uses is present in 3.6.2. All
      image references updated (Containerfiles, `standalone*` deployments, `hack/`, READMEs,
      sizing docs). Evidence: `logs/fips-rhaii-3.6.2.md`; details in `CLAUDE.md`, "Key Decisions".
- [x] Verify Gemma 3/4 architecture registration: **resolved 2026-12-29.** Both are registered in
      3.6.2 (checked in-image).
- [x] Make a self-built ModelCar the default build artifact for models without a Red Hat
      ModelCar: **adopted 2026-12-29** (Dan). Recorded in `CLAUDE.md`, "Two sourcing models".
      Procedure summary and comparison: `logs/modelcar-build-doc.md`.
- [x] Q1b, pull `nemochonk` to check Qwen4 in-image: **skipped 2026-12-29** (Dan). Wait for a GA
      runtime (Q1a) instead.
- [x] Decide whether the two non-Red Hat Qwen3 builds (`qwen/32B` → `Qwen/Qwen3-32B`,
      `qwen/3.8B` → `Qwen/Qwen3-4B`) are wanted: **not wanted, 2026-12-29** (Dan). Lack of Red Hat
      support is not the reason (it isn't required); the ModelCar default applies because Red Hat ships
      supported ModelCars that cover both sizes: `RedHatAI/Qwen3-8B-FP8-dynamic` (Validated, OLS
      candidate 2) for the small slot, and `RedHatAI/Qwen3.6-35B-A3B` / `-FP8` / `-NVFP4` and
      `Qwen3.5-35B-A3B-FP8-dynamic` (all Validated) for the ~32B slot. Qwen4 is *not* the
      replacement yet: no ModelCar, and its architecture is probably not in the GA runtime. Do not
      run `hack/batch-build.sh`. The directories and the script are kept as deprecated reference
      examples of the build-your-own-image approach, marked so in `CLAUDE.md`.
- [x] Push granite and nemotron images to quay.io/danclark: **obsolete 2026-10-04**. Both ship as
      Red Hat ModelCars, as does gpt-oss-120b. Mirror instead of building.
- [x] Verify Containerfiles for gpt-oss and qwen use single-layer `COPY --chown --chmod`:
      **verified 2026-10-04**, all three already correct.
- [x] Remove `route.yaml` from gpt-oss and qwen `openshift/` dirs: **done 2026-10-04**.
- [x] Update granite and nemotron READMEs to the RedHatAI HF repo names.
- [x] Resolve the `LLMInferenceService` apiVersion conflict: **closed 2026-10-04**. The CRD serves
      both v1alpha1 and v1alpha2; the repo targets v1alpha2.
- [x] Determine whether `imagePullSecrets` is needed for the ModelCar: **closed 2026-10-04**.
      `spec.storageInitializer` has only `enabled`; the cluster-wide pull secret covers it.
- [x] Confirm `modelcar-llama-3-1-8b-instruct-fp8-dynamic:1.5` matches the HF repo: **closed
      2026-10-04** by comparing layer sizes with shard sizes. gpt-oss-20b's ModelCar carries an
      extra ~13.75 GB layer, which explains its 3x size.
- [x] Per-model GPU sizing docs (`docs/`, `hack/gen-sizing-docs.py`): 10 concurrent users at
      native context, with exact EC2 instance types. Commits 877e886, 6462d44, d3cb72d.
