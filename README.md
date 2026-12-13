## Upstream Patches & PRs

Regular contributions shipped across GPU/container orchestration, PyTorch internals, and open-source AI tooling.

| Repository | PR | Scope & Impact | Status |
| :--- | :--- | :--- | :--- |
| `kubernetes-sigs/dra-driver-nvidia-gpu` | `#1657` | GPU SM clock-locking (`smLockedMHz`) via NVML in `gpu-kubelet-plugin` | `PATCH` |
| `kubernetes/kubernetes` | `#141589` | Disallow label/annotation edits when `kubectl` `--list` is set | `MERGED` |
| `kubernetes/kubernetes` | `#141743` | CSI storage volume health error handling | `PATCH` |
| `kubernetes/kubernetes` | `#141479` | Document force-deleted pods as a DRA exclusivity edge case | `MERGED` |
| `kubernetes-sigs/kueue` | `#14387` | Deep-copy resource quantity merging to stop mutation bugs | `MERGED` |
| `volcano-sh/volcano` | `#5854` | Batch scheduling & workload execution fixes | `PATCH` |
| `pytorch/pytorch` | `#176825` | Extend C++ tensor/device checks for `privateuse1` backends | `MERGED` |
| `pytorch/pytorch` | — | Patches across `torch.onnx` & `torch._inductor` | `PATCH` |
| `run-llama/workflows-py` | `#252` | Workflow execution & reliability fixes | `MERGED` |
| `langchain-ai/langchain-google` | `#1548` | Google integration & SDK fixes | `MERGED` |
| `google-gemini/gemini-cli` | `#15103` | CLI tooling & reliability fix | `MERGED` |
| `opencv/opencv_contrib` | `#4020` | `contrib` module patch | `MERGED` |

> **Focus areas:** Low-level device/driver plumbing, Kubernetes scheduling & DRA/CSI internals, C++/runtime backend support, and production agentic tooling.
