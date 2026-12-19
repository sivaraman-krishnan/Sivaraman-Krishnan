# Hi, I'm Sivaraman Krishnan 👋

**Principal Software Engineer** at Microsoft, based in Seattle, WA.

I build AI-agent infrastructure and the identity and observability systems that make it reliable and secure in production.

### Areas of focus
- **Model Context Protocol (MCP) and AI agent infrastructure**: MCP servers, clients and SDKs
- **OpenTelemetry and observability**: tracing, metrics and telemetry pipelines for distributed and AI systems
- **Identity and security**: OAuth 2.0, OpenID Connect, Microsoft Entra ID
- **Platforms**: C# / .NET, TypeScript, Azure cloud and distributed systems

### Open-source contributions

| Project | Contribution | Status |
|---|---|---|
| [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk), the official MCP C# SDK | [#2048](https://github.com/modelcontextprotocol/csharp-sdk/pull/2048): fix OpenTelemetry `mcp.*.operation.duration` metrics double-counting every request (fixes [#2043](https://github.com/modelcontextprotocol/csharp-sdk/issues/2043)) | Open |
| [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) | [#2049](https://github.com/modelcontextprotocol/csharp-sdk/pull/2049): log canceled requests (such as `subscriptions/listen` disconnects) as canceled, not as handler failures (fixes [#2045](https://github.com/modelcontextprotocol/csharp-sdk/issues/2045)) | Open |
| [serilog/serilog](https://github.com/serilog/serilog) | [#2264](https://github.com/serilog/serilog/pull/2264): report the batch being retried when `BatchingSink` shuts down, so fallback sinks receive it (fixes [#2262](https://github.com/serilog/serilog/issues/2262)) | Open |
| [TanStack/table](https://github.com/TanStack/table) | [#6684](https://github.com/TanStack/table/pull/6684): forward `delete`/`defineProperty` in the Svelte and Vue live context proxy (fixes [#6681](https://github.com/TanStack/table/issues/6681)) | Open |
| [linq2db/linq2db](https://github.com/linq2db/linq2db) | [#6514](https://github.com/linq2db/linq2db/pull/6514): fix Access `LIKE` escaping of bracket pairs (fixes [#6334](https://github.com/linq2db/linq2db/issues/6334)) | Approved |
| [dandi/dandi-archive](https://github.com/dandi/dandi-archive) | [#3070](https://github.com/dandi/dandi-archive/pull/3070): delete a dandiset's manifest files from storage when the dandiset is deleted (fixes [#2728](https://github.com/dandi/dandi-archive/issues/2728)) | Open |
| [dandi/dandi-archive](https://github.com/dandi/dandi-archive) | [#3071](https://github.com/dandi/dandi-archive/pull/3071): remove embargo tags in one S3 call per object instead of two, the cause of a large unembargo timeout (fixes [#2579](https://github.com/dandi/dandi-archive/issues/2579)) | Open |
| [DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | [#3606](https://github.com/DeepLabCut/DeepLabCut/pull/3606): centralize frame-key handling; fixes empty re-identification training data for videos with 10, 100 or 1000 frames (part of [#3489](https://github.com/DeepLabCut/DeepLabCut/issues/3489)) | Merged |
| [DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | [#3634](https://github.com/DeepLabCut/DeepLabCut/pull/3634): parse frame keys with one shared helper in the stitcher, tracklet refinement, outlier extraction and video tools; fixes the tracks video when OpenCV's frame count differs from the stored one (follow-up to #3606, related to [#3489](https://github.com/DeepLabCut/DeepLabCut/issues/3489)) | Merged |
| [DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | [#3635](https://github.com/DeepLabCut/DeepLabCut/pull/3635): fix `evaluate_network` failing when a per-bodypart `pcutoff` is combined with `comparison_bodyparts` | Merged |
| [DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | [#3638](https://github.com/DeepLabCut/DeepLabCut/pull/3638): fix `ignore_bodyparts` dropping the wrong bodyparts during tracking, and skeleton tracking failing with ignored or unique bodyparts | Merged |
| [DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | [#3653](https://github.com/DeepLabCut/DeepLabCut/pull/3653): fix `refine_tracklets` failing to load the tracklets written by current DeepLabCut (fixes [#3648](https://github.com/DeepLabCut/DeepLabCut/issues/3648), an issue I reported) | Open |
| [DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | [#3655](https://github.com/DeepLabCut/DeepLabCut/pull/3655): fix `evaluate_network` failing when `comparison_bodyparts` selects only some unique bodyparts (fixes [#3650](https://github.com/DeepLabCut/DeepLabCut/issues/3650), an issue I reported) | Open |
| [DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) | [#3660](https://github.com/DeepLabCut/DeepLabCut/pull/3660): fix stitching failing after the skeleton tracker misses an animal, and keep its predictions from outvoting real identities (fixes [#3649](https://github.com/DeepLabCut/DeepLabCut/issues/3649), an issue I reported) | Open |
| [jspsych/jsPsych](https://github.com/jspsych/jsPsych) | [#3752](https://github.com/jspsych/jsPsych/pull/3752): correct progress bar for experiments with skipped (`conditional_function`) and repeated (`loop_function`) timelines (fixes [#3351](https://github.com/jspsych/jsPsych/issues/3351)) | Open |
| [jspsych/jsPsych](https://github.com/jspsych/jsPsych) | [#3753](https://github.com/jspsych/jsPsych/pull/3753): fix corrupted video and audio recording data when the MIME type lists several codecs (fixes [#3445](https://github.com/jspsych/jsPsych/issues/3445)) | Open |

### Recognition
- Credited as a reviewer in the [MCP C# SDK v2.5.0 release notes](https://github.com/modelcontextprotocol/csharp-sdk/releases/tag/v2.5.0).
- Credited as a reviewer in the [MCP C# SDK v2.4.1 release notes](https://github.com/modelcontextprotocol/csharp-sdk/releases/tag/v2.4.1), for reviewing [#2034](https://github.com/modelcontextprotocol/csharp-sdk/pull/2034).
- Code reviews on the MCP C# SDK, including [#2054](https://github.com/modelcontextprotocol/csharp-sdk/pull/2054), [#2062](https://github.com/modelcontextprotocol/csharp-sdk/pull/2062), [#2064](https://github.com/modelcontextprotocol/csharp-sdk/pull/2064), [#2065](https://github.com/modelcontextprotocol/csharp-sdk/pull/2065), [#2068](https://github.com/modelcontextprotocol/csharp-sdk/pull/2068) and [#2081](https://github.com/modelcontextprotocol/csharp-sdk/pull/2081).

### Connect
- LinkedIn: [sivaraman-krishnan](https://www.linkedin.com/in/sivaraman-krishnan-76661617/)

<sub>Open-source contributions listed here are personal work, made in my individual capacity.</sub>
