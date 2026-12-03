# B70 branch

vLLM release tag + the B70 changes from [riceharvest/b70-qwen38-cookbook](https://github.com/riceharvest/b70-qwen38-cookbook),
one commit each. The cookbook image overlays this branch's changed files on the stock `vllm/vllm-openai-xpu` image; the
Python side of two changes lives on riceharvest/vllm-xpu-kernels `b70/v0.1.15.4`.

Every change is off until its `B70_*` environment variable turns it on (switches: cookbook `docs/patches.md`).

The commits marked `Co-authored-by: SergiioB` port code from
[SergiioB/intel-arc-pro-b70-inference-cookbook](https://github.com/SergiioB/intel-arc-pro-b70-inference-cookbook)
(commit `1a76136ea1b3f96bba3b20e42041a6fcc95f56fd`), MIT License: see `LICENSE.SergiioB`.

New vLLM release: `git rebase --onto vX.Y.Z v0.32.0` into a new branch `b70/vX.Y`, then bump the pins in the cookbook's
`docker/fork.env`.

## v0.34 port (b70/v0.34, base tag v0.34.0)

Rebased from riceharvest's b70/v0.32 with `git cherry-pick`, one commit per change.

- dropped, fixed upstream: patch_fix_accepted_sync (the V1 model runner it patched was removed in #63373, the V2 runner keeps accepted-token counts on the GPU), patch_spec_greedy_warmup (vllm#59260 is in v0.33).
- patch_asym_gptq, patch_linear_fp8: conflicts with upstream's batch-invariant GPTQ rework and the unquantized-linear dispatch, resolved by hand.
- patch_fix_backward_copy: only the two kernel guards apply, the third hunk patched `collect_mamba_copy_meta`, which no longer exists.
- patch_spec_packed, patch_moe_gemv: nothing in this repo, their code is in the kernels fork and the image's runtime/ directory.
- everything else applied without conflicts, but applying is not working: run the bake-off (ctxfit, loopstress, longgen, parity) before trusting this branch.
