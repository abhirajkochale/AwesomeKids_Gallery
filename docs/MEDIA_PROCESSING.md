# Media processing and accuracy proposal

## Processing contract

1. An administrator selects an event and starts a bounded upload to private R2 staging. For multipart uploads the API controls part numbers, expiries, upload ownership and completion. Verify length and integrity before queuing. Resume using the server's recorded upload state.
2. The local processor claims a job through the API and heartbeats a renewable lease. It validates content, checks available disk, and streams the source into isolated temporary storage. Enforce limits on bytes, decoded dimensions, duration, file count and concurrency.
3. Photos receive orientation correction, unnecessary metadata removal (including GPS), optimized display variants and thumbnails without upscaling. Use Pillow and evaluate Pillow-HEIF only if sample formats require it.
4. Probe video with FFprobe and use FFmpeg to produce browser-compatible progressive MP4 with H.264 and AAC when an audio stream is present. Target up to 1080p, preserve aspect ratio, avoid upscaling, remove unnecessary metadata and create a poster. Benchmark NVIDIA acceleration and CPU fallback before choosing profiles.
5. Upload variants with checksums to lease-scoped destinations. Commit the verified variant set once against the active job revision. Expired claims cannot complete. Interrupted work re-enters the bounded retry flow. Do not expose partial results.
6. Staff review results and associations before publication. Apply documented retention to local temp files, abandoned upload parts, staging and superseded variants. Report progress and sanitized failure codes. Provide a Windows launcher once processing is functional.

Use a local workstation with sufficient disk space and an NVIDIA GPU where supported. Scope the processor's dedicated, revocable credential to processing operations. Validate codec support, recovery, visual quality, storage growth and throughput with representative non-sensitive media. [Local tool checks](PROGRESS.md)

Cloudflare documents presigned URLs as scoped bearer capabilities. Validate multipart operations and allowed CORS headers with the development bucket before production, and proxy delivery through the Worker for revocation-aware authorization. [R2 presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/) · [R2 APIs](https://developers.cloudflare.com/r2/api/)

## Staff review and accuracy

- Support many students per item and many items per student. Batch assignment creates individual links with provenance, attributable review and per-link correction or removal. Class membership alone supplies no evidence of appearance.
- Allow reviewed whole-video links when justified and reviewed time ranges for each appearance. Staff can correct, merge or remove ranges. Publish only reviewed associations and expose only approved moments within approved associations.
- Build synthetic labeled evaluation sets with duplicate names, multi-student photos, missed appearances, multiple timestamps, wrong assignments and revoked links. Compare photo and video-level precision and recall against labels, measure timing errors against labeled ranges, and check duplicates, identity and access boundaries. Publish measured performance only with the evaluation method and sample.
- Automated retrieval must exactly reproduce the approved, authorized fixture records. Accuracy of human labels is evaluated independently against the reference set.

Any separately authorized AI research is independent of this workflow. OpenCV, ONNX Runtime, YuNet, SFace, CompreFace and DeepFace are evaluation candidates only. Use consenting adults or synthetic media, deployment-specific evaluation and license checks. Generic benchmarks alone are insufficient. Custom model training and child biometric indexing are outside the initial project.
