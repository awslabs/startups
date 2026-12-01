# Measurements the Two Decisions Need

GPU fit and replica capacity read the same for any company. This skill needs them because they set the two numbers its decisions turn on: the hourly price of the smallest replica that serves the traffic, which is the floor in `references/self-host-or-managed.md`, and how much traffic one replica carries before a second floor starts billing, which sets the replica count there and the scale-out threshold in `references/idle-floor.md`.

Measure on the exact instance type, engine version, engine flags and model revision that will run in production. A number from another GPU, another engine version or a prompt set with different lengths does not transfer.

## GPU fit

Shortlist GPUs in a script from:

- Weights size from the staged model files at the chosen dtype or quantization.
- KV cache bytes per token from the model's `config.json`: 2 times layers times key-value heads times head dimension times bytes per element. Sliding-window, latent or hybrid attention use less; the engine log below is authoritative.
- Context per request from measured traffic: p99 input tokens plus p99 output tokens, not the model's maximum context.
- The concurrency the latency target needs, from the replica capacity sweep below.

Then start the engine on the candidate GPU and read its startup log before sending traffic, and again after every configuration change:

- vLLM logs `GPU KV cache size: <N> tokens` and `Maximum concurrency for <L> tokens per request: <X>x`, where L is the configured `--max-model-len`, not the measured context. Read X with `--max-model-len` at the value production will run. Requests longer than it are rejected, so a value below the model's maximum is a bounded context length that has to pass the evaluation set (see below). If X is below the concurrency the latency target needs, the GPU does not fit this workload.
- SGLang logs `max_total_num_tokens`, `max_running_requests`, `context_len` and `available_gpu_mem` once the server is ready. Divide `max_total_num_tokens` by the measured context per request to get the concurrency it can hold.

Sources: vLLM v0.31.0 `vllm/v1/core/kv_cache_utils.py`; SGLang v0.5.21 [hyperparameter tuning](https://github.com/sgl-project/sglang/blob/v0.5.21/docs/docs/advanced_features/hyperparameter_tuning.mdx).

Every configuration that keeps the model on one GPU and passes the evaluation set (a bounded context length, a bounded number of requests in flight, a quantized KV cache or quantized weights) is a cheaper floor to price; the documentation of the engine version in use covers how to set each one. With one warm replica, an out-of-memory restart is an outage, so size for slightly less concurrency than the last gigabyte allows.

## Replica capacity

Replica capacity is the highest concurrency at which the p99 latency targets still hold with no preemptions, reported with the output tokens per second at that point. Both numbers go into the break-even script.

- Write the latency target before running: time to first token and time per output token, each at a stated percentile.
- Build the workload from production logs or the API bill being replaced: token length distributions including the p99 request, the real system prompt and chat template, and the measured adapter mix if adapters are served. Remove personal or customer data from any prompt set copied out of production.
- Sweep concurrency on the target instance, from a client in the same Availability Zone, after a discarded warm-up: `vllm bench serve` with `--goodput ttft:<ms> tpot:<ms>` ([benchmark CLI](https://docs.vllm.ai/en/v0.31.0/benchmarking/cli/)), or `python3 -m sglang.bench_serving` with `--max-concurrency` and `--flush-cache` ([bench_serving](https://github.com/sgl-project/sglang/blob/v0.5.21/docs/docs/developer_guide/bench_serving.mdx)). Between runs, restart the server or reset its prefix cache (`vllm bench sweep serve` resets caches between runs), so prompts left in the cache do not inflate throughput.
- While the sweep runs, scrape the server's metrics, because the benchmark client does not report preemptions. Record the increase of the preemption counter over each step after the warm-up: vLLM `vllm:num_preemptions` (exposed as `vllm:num_preemptions_total`), and SGLang `sglang:num_retracted_requests_total`, since SGLang calls a preemption a retraction (defined in [`metrics_collector.py`](https://github.com/sgl-project/sglang/blob/v0.5.21/python/sglang/srt/observability/metrics_collector.py)). Record the peak of the running-requests gauge: vLLM `vllm:num_requests_running` on `/metrics` ([production metrics](https://docs.vllm.ai/en/v0.31.0/usage/metrics/)), SGLang `sglang:num_running_reqs`, exported only when the server starts with `--enable-metrics` ([production metrics](https://github.com/sgl-project/sglang/blob/v0.5.21/docs/docs/references/production_metrics.mdx)). That gauge is the scale-out signal in `references/idle-floor.md`.
- Keep one result file per configuration: instance type and Region, engine and client versions, image digest, model and adapter revisions, every engine flag, the startup log lines, the workload, the sweep and the capacity. Re-run it after any engine, flag, model or instance change.

Tuning an engine beyond these two numbers reads the same for any company: use the documentation of the engine version in use, and `Skill("aws-core:aws-ai-ml")` for SageMaker endpoints and for shared KV cache tiers, which it hands to the `distributed-kv-caching` skill.
