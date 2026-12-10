# GA106 local inference candidate

This record covers the isolated user-directory inference candidate tested on
the target macOS 26.7.1 VM.

## Source and scope

- The CUDA libraries were rebuilt from Hackintosh-cuda `v0.2.8`, commit
  `ab78d40266c9f8a8648a8ea0a1130d64dc78bedb`, with a single
  `10de:2504 -> sm_86` mapping in `cuda/device_target.h`.
  [Upstream source and license](https://github.com/GeekAudio/Hackintosh-cuda/tree/ab78d40266c9f8a8648a8ea0a1130d64dc78bedb)
- The package base was the bundled AI ZIP, SHA-256
  `dcf05e9c68f7848bee363fc1ac44ddb7114a03e00bbab2cc2cd2f56a7e155300`.
  The ZIP and the NVK renderer came from the official NullMoth 3.3 archive,
  commit `8e5351e1367fa00663312415f3a371cf7aebfa05`, archive SHA-256
  `f974ad6260532405b7e941e1f291ff84fe2d55914edfddaf60c825b6a3221bca`.
  The renderer extracted from the archive and the copy used by the launcher
  both hashed to `aea0ff958931fc728b7282c9bc1400180787bfcea8c2c8717949bf2f3101c1c0`.
  [Official NullMoth 3.3 release](https://github.com/nullmoth/nvidia-macos-driver/releases/tag/v3.3)
- RTX 3060 was reported as `CUDA0: NVIDIA GeForce RTX 3060 (NVK GA106-A)`.

The original header SHA-256 is
`faab6c56d4d7d80c5542642bcaacf2680f4232144a6a82416e5ce389a32586a1`.
The patched header SHA-256 is
`1a1f94b13dee2a9cc16ac0e6ab8205d69cca9d4d8cff64881b0ef6190b2a6742`.
The upstream CUDA device query skipped this PCI ID. The source patch returns
the GA106 compute capability without editing the official binaries. The local
test directory retains `original-SHA256SUMS`, `candidate-0.2.8-SHA256SUMS`,
and the license and notices in the candidate package.

The isolated vector probe passed sizes 1, 64, 65 and 4099, including guard checks. Qwen3-8B Q4_K_M was the official file with LFS SHA-256 `d98cdcbd03e17ce47681435b5150e34c1417f50b5c0019dd560e4882c5745785`.

## Inference result

The ordinary CUDA path offloaded 37/37 layers and reached 27.05 token/s in an
earlier 128-token test. DSpark offloaded the target model 37/37 layers and the
draft model 6/6 layers. With Flash Attention off, draft width 4, and draft
ubatch 16, the strict 128-token candidate reached 45.30 token/s in the fastest
run. A later paired run measured 17.85 token/s for ordinary decoding and
32.36 token/s for DSpark.

The fastest DSpark output diverged from ordinary greedy output after the first
93 characters. A configuration that matched the ordinary output byte-for-byte
measured 14.38 token/s. The launcher uses ordinary decoding by default.

## User launcher and rollback

[`scripts/llama-infer-ga106`](../scripts/llama-infer-ga106) uses the tested
candidate and renderer under `~/.local/share/nullmoth-3.3/`. It verifies pinned
component hashes and checks that the CUDA probe reports the expected GA106
device before launching inference. On the test VM the stable entry point is
`~/.local/bin/llama-infer-ga106`.

The launcher retest on December 10 loaded 37/37 layers on CUDA0, generated
128 tokens, and measured 28.69 token/s across 127 timed decode steps. A test
with a mismatched renderer stopped before the GPU probe.

```sh
~/.local/bin/llama-infer-ga106 --list-devices
~/.local/bin/llama-infer-ga106 \
  -m ~/.local/share/nullmoth-3.3/models/Qwen3-8B-Q4_K_M.gguf \
  -ngl 37 -fa off -n 128 -p 'Explain how a CPU cache works.'
```

To disable the entry point, move it out of `~/.local/bin/`. The launcher runs
on demand under the macOS user account. System driver installation and boot
tests require a separate deployment with a recoverable full VM backup.
