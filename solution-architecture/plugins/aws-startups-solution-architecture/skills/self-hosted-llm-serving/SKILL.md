---
name: self-hosted-llm-serving
description: "This skill should be used when a startup that pays every GPU replica from a fixed cost ceiling and cannot commit to capacity for years decides whether to serve an open-weight or fine-tuned LLM online on an engine it runs itself, such as vLLM or SGLang on Amazon EKS, Amazon ECS or Amazon EC2, or already does and pays for a GPU that sits idle much of the day or costs more per token than the API it replaced. Covers the break-even between the idle GPU floor and per-token or scale-to-zero managed options, computed from measured traffic at on-demand list price before credits, and the choice between one warm replica without redundancy and scale to zero, priced against measured cold start, with a planned answer for requests that arrive during it. Not for engine tuning, memory sizing or benchmarking on their own, running a model on SageMaker endpoints or Bedrock Custom Model Import, offline batch inference, training, or serving one model across several nodes."
license: Apache-2.0
metadata:
  audience: startup
---

# Self-Hosted LLM Serving

Decide whether a startup should serve an open-weight or fine-tuned LLM online on a self-managed engine (vLLM or SGLang) on Amazon EKS, Amazon ECS or Amazon EC2, and how much idle capacity to keep if it does.

Two startup constraints change both answers: a fixed cost ceiling, and capacity that cannot be committed to for years. The first replica is new spend, billed every hour whether or not traffic arrives. So stay managed until measured traffic crosses a break-even computed at on-demand list price before credits, and run one warm replica without redundancy, or none, with a planned answer for the requests that meet a cold start. Memory sizing, engine tuning and benchmarking read the same for any company; this skill uses them only as the measurements those two decisions need.

## Decisions, and why the startup answer differs

| Decision             | Large company                                                                                                                                                    | This skill                                                                                                                                                                                                       | Why                                                                                                                                                                            |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Self-host or managed | Places the model on reserved or committed GPU capacity where one more replica costs little, or self-hosts ahead of traffic when a platform standard calls for it | Stays managed until measured traffic crosses the break-even; self-hosts earlier only for a recorded constraint, such as data handling terms or an architecture no managed option serves                          | The floor is paid from a fixed ceiling from its first hour, before any traffic arrives                                                                                         |
| Price basis          | Prices replicas at its company-wide negotiated or committed rate                                                                                                 | On-demand list price before credits                                                                                                                                                                              | There is no commitment to amortize the GPU against, committing for a year or more locks in the floor, and credits run out while the floor keeps running                        |
| Minimum capacity     | Runs N+1 warm replicas across Availability Zones so users never meet a cold start                                                                                | One warm replica without redundancy, or scale to zero, with a written answer for requests during a cold start or an outage                                                                                       | Each warm replica is billed every idle hour, and a second one doubles the largest line in the break-even                                                                       |
| Capacity after idle  | Holds On-Demand Capacity Reservations or committed capacity, so a scale-out lands on GPUs it already has                                                         | Treats every start from zero as a capacity request that can fail: allows several instance types and Availability Zones, counts failed starts, and makes the cold-start answer cover a start that never completes | A Capacity Reservation is billed at the On-Demand rate whether or not an instance runs in it, so holding capacity costs the same as the warm replica that scale to zero avoids |

## Scope

Apply this skill when all of these hold:

- The workload is online, interactive or near-interactive text generation from one LLM, optionally with fine-tuned adapters.
- The team runs the engine itself on EKS, ECS or EC2, or is deciding whether to.
- The hardware is NVIDIA GPUs, with one model server per node and tensor parallelism only within one instance. AWS Inferentia and Trainium use the Neuron SDK, whose engine setup and measurements differ, and are out of scope for this version.

Do not apply it to engine tuning, memory sizing or benchmarking asked on their own, running a model on SageMaker endpoints or Bedrock Custom Model Import, offline batch work, training, embedding or diffusion models, or one model sharded across several nodes. For a self-managed engine's settings, use the documentation of the engine version in use; route the rest to the owners listed under Upstream skills where one exists.

## Rule for numbers

Do not estimate a number in prose. Take GPU memory and replica capacity from **`references/measurements.md`**, cold start from **`references/idle-floor.md`**, prices from `Skill("aws-core:aws-billing-and-cost-management")`, and compute the break-even in a script under that skill's deterministic calculation rule. Without measured traffic, run only the floor screen in step 1 when a current bill exists, and otherwise return the procedure and the list of missing measurements instead of a number.

## Decisions in order

### 1. Self-host or stay managed

Start with the floor screen in **`references/self-host-or-managed.md`**; if it rules self-hosting out, stay managed and stop. Otherwise compare the idle GPU floor (the smallest replica that serves the traffic, running all month) against measured per-token spend and against the two managed options that scale to zero: Bedrock Custom Model Import and SageMaker endpoints with inference components. Price the self-managed option twice in the same script, with a minimum of one warm replica and with a minimum of zero, so this decision and the next come from one set of numbers. Output the break-even traffic number per option at each minimum, and the options ruled out by constraints; do not judge the company's stage.

### 2. Idle floor: one warm replica or scale to zero

Choose between one warm replica, accepting no redundancy, and scale to zero, priced against measured cold-start time, with an answer for a start that cannot get GPU capacity, and decide in advance what happens to requests that arrive during a cold start or an outage. Read **`references/idle-floor.md`**.

Both decisions consume the GPU fit and replica capacity in **`references/measurements.md`**.

## Required deliverables

- A break-even record: measured traffic profile, latency target, replica capacity per allowed instance type, the on-demand list prices used with their lookup date, both minimum replica counts priced, and the script that computed the result.
- A written idle-floor decision: warm replica, scale to zero or a schedule between them, the measured cold start, and what users see during a cold start or an outage.
- A measurement record per allowed instance type: the GPU, the engine startup log line that shows the memory budget at the configured context and concurrency, and the replica capacity at the latency target, with the image digest, engine version and flags measured. The capacity holds only for those values, so deploy exactly them.

## Upstream skills

Invoke these for the mechanics they own, which read the same for any company:

- **`Skill("aws-core:amazon-bedrock")`**: per-token model invocation, the comparison point in step 1.
- **`Skill("aws-core:aws-ai-ml")`**: Bedrock Custom Model Import, SageMaker endpoints including adapter serving, and inference benchmarking and optimization on SageMaker endpoints. It hands shared KV cache tiers for self-hosted vLLM or SGLang to the `distributed-kv-caching` skill.
- **`Skill("aws-core:aws-billing-and-cost-management")`**: current prices and every cost calculation.
- **`Skill("aws-core:aws-containers")`**: EKS and ECS compute, GPU nodes, Karpenter, ECS Managed Instances, load balancing on EKS, and service scaling.
- **`Skill("aws-core:aws-compute")`**: EC2 GPU instance candidates, Auto Scaling groups, warm pools and Spot on EC2.
- **`Skill("aws-core:aws-storage")`**: staging model weights in Amazon S3.
- **`Skill("aws-core:aws-observability")`**: scraping engine metrics and alarming on them.
- **`Skill("aws-startups-solution-architecture:self-hosted-llm-batch-inference")`**: recurring offline inference where latency does not matter.

## Reference files

- **`references/self-host-or-managed.md`**: Read first, before choosing any GPU. Defines the constraints that rule out options, the traffic measurements, the managed comparators, fine-tunes sharing one floor, and the break-even calculation.
- **`references/idle-floor.md`**: Read before setting minimum capacity. Defines the warm-replica and scale-to-zero options, how to measure and shorten cold start, when a second floor starts, Spot on a single replica, and idle node retention.
- **`references/measurements.md`**: Read before pricing a GPU and after every configuration change. Defines GPU fit from the engine's startup log and replica capacity at the latency target.

## Anti-patterns

- Self-hosting because per-token prices look high, without measuring traffic or computing the break-even against the idle floor.
- Pricing the break-even at a committed rate the company does not hold, or after credits.
- Two warm replicas for redundancy the ceiling cannot pay for, or one warm replica with nobody having decided what users see when it is down.
- Scale to zero without measuring cold start or deciding what happens to requests that arrive during it.
- Scale to zero on one GPU instance type in one Availability Zone, with no answer for a start that cannot get capacity.
- A GPU node pool that keeps empty GPU nodes for hours or days after the last pod leaves.
- One endpoint, and one GPU floor, per fine-tune of the same base model.
