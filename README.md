<table>
  <tr>
    <td width="67%" valign="top">
      <h1>Roaim</h1>
      <p><strong>Software & Infrastructure Engineer · BSAI @ Air University</strong></p>
      <p>
        I build low-level systems, cloud-native infrastructure, and applied AI tooling—working across
        <strong>C++</strong>, <strong>Python</strong>, and <strong>Go</strong> from container/GPU orchestration and
        runtime internals to agentic execution systems and regular upstream open-source patches.
      </p>
      <p>
        <strong>Focus:</strong> Kubernetes internals (<code>kubectl</code>, CSI, DRA), GPU scheduling & device plumbing,
        distributed C++ training (LibTorch), and agentic/MCP tooling.<br />
<strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/roaimkhan">roaimkhan</a>
      </p>
    </td>
    <td width="33%" valign="top">
      <img src="./assets/f117.png" alt="F-117 Nighthawk" />
      <p align="center"><sub><em>"We don't rise to the level of our goals,</br> we fall to the level of our systems."</em></sub></p>
    </td>
  </tr>
</table>
## PRs & Upstream Patches

### Major Upstream — Merged & Approved

| Repository | PR | Title / Change | Status |
| :--- | :--- | :--- | :--- |
| `kubernetes/kubernetes` | `#141589` | `kubectl: disallow label and annotate modifications when --list is set` *(Sep 10)* | `MERGED` |
| `kubernetes/kubernetes` | `#141479` | `docs(dra): document force-deleted pods as exclusivity edge case` *(Aug 31)* | `MERGED` |
| `kubernetes-sigs/kueue` | `#14387` | `fix(resource): deep copy resolved quantities in merge` *(Aug 14)* | `MERGED` |
| `pytorch/pytorch` | `#176825` | `feat: Extend device checks to support privateuse1 for shared at::native...` *(Apr 2)* | `MERGED` |
| `opencv/opencv_contrib` | `#4020` | `Fix: preserve _min_disp in DisparityWLSFilterImpl init()` *(Oct 11, 2025)* | `MERGED` |
| `run-llama/llama_index` | `#20615` | `feat(tools): add Moss search engine integration` *(Feb 6)* | `MERGED` |
| `run-llama/llama_index` | `#20596` | `fix(agent): handle empty LLM responses with retry logic and add test cases` *(Feb 2)* | `MERGED` |
| `run-llama/llama_index` | `#20600` | `test(tei-rerank): add test coverage for rerank retry coverage` *(Feb 2)* | `MERGED` |
| `run-llama/llama_index` | `#20588` | `fix(decorator):adds logic to llm_retry_decorator for async methods.` *(Jan 30)* | `MERGED` |
| `run-llama/llama_index` | `#20560` | `fix(nvidia-rerank): fix initialization logic for on-prem auth` *(Jan 28)* | `MERGED` |
| `run-llama/llama_index` | `#20535` | `fix(dashscope): remove empty tool_calls from assistant messages` *(Jan 26)* | `MERGED` |
| `langchain-ai/langchain-google` | `#1548` | `docs: Updating default location for vertexai` *(Feb 2)* | `MERGED` |
| `google-gemini/gemini-cli` | `#15103` | `Docs` *(Dec 17, 2025)* | `MERGED` |
| `kubernetes/kubernetes` | `#141743` | `pkg/volume/csi: handle unrecognized volume health conditions and record health metrics` *(Open · Sep 1)* | `APPROVED` |
| `volcano-sh/volcano` | `#5854` | `scheduler/framework: restore pod node name on unallocate` *(Open · Aug 12)* | `APPROVED` |

### Other Closed & Project PRs

| Repository | PR | Title / Change | Status |
| :--- | :--- | :--- | :--- |
| `kubeflow/sdk` | `#330` | `fix: replace mutable default set with None in wait_for_job_status` *(Oct 25)* | `CLOSED` |
| `google-gemini/gemini-cli` | `#19749` | `feat: add command context to BeforeAgent and AfterAgent hooks` *(Mar 16)* | `CLOSED` |
| `google-gemini/gemini-cli` | `#19973` | `feat(config): make API retry settings configurable` *(Feb 24)* | `CLOSED` |
| `Roaimkhan/insight_to_action` | `#2` | `Update README header to remove subtitle` *(Jul 30)* | `MERGED` |
| `Roaimkhan/insight_to_action` | `#1` | `Correct punctuation in README.md` *(Jul 30)* | `MERGED` |
| `Roaimkhan/3D-MODEL-GENERATOR` | `#1` | `feat: implemented start_preview_task and get_preview_task without making them endpoints` *(Apr 22)* | `MERGED` |
| `Roaimkhan/mock-hackathon` | `#1` | `Implementing Research Agent` *(Apr 17)* | `MERGED` |
