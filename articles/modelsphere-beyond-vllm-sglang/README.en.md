[简体中文](./README.md) · [All articles](../../README.en.md) · [Read on the website](https://www.theriseunion.com/en/blog/modelsphere-beyond-vllm-sglang.html)

# Already Using vLLM and SGLang: What Can ModelSphere Add?

RiseUnion · December 7, 2026, 10:07 (UTC+08:00) · [Original WeChat article (Chinese)](https://mp.weixin.qq.com/s/3Y-1PfIzdOb50iL176KeaQ)

For enterprises already using vLLM and SGLang, ModelSphere adds value through deployment recipes, service continuity during peaks and exceptions, reuse of computation, and ongoing optimization for business needs.

In [Same Model, Same Compute: Why Does Inference Efficiency Differ?](https://mp.weixin.qq.com/s?__biz=MzkyMTc0MzM1NA==&mid=2247485258&idx=1&sn=88fcde953cf41436028ea79d6cf16dcb&scene=21#wechat_redirect), we explained how engine configuration, cache reuse and request allocation jointly affect inference efficiency, and why the same compute resources can produce different service output.

The model is already deployed on vLLM or SGLang. Batching, parallelism and KV cache settings have been tuned for the current hardware and business workload. Each instance can process requests relatively efficiently, with test results supporting both throughput and responsiveness.

The next step is to optimize business operations. How should requests be distributed among instances? When traffic suddenly increases, which requests can be admitted, and when is additional capacity needed? If a backend fails halfway through a response, how can the content already delivered remain useful?

**The execution efficiency of an individual instance determines how requests are computed once they arrive; request coordination and operational governance across instances further affect how long users wait, whether previous computation can be reused, and whether tasks can be completed.**

The staged tests in the previous article demonstrated the benefits of combining these two layers. This article looks more closely at what ModelSphere does at the business operations layer.

![After single-instance tuning: request allocation, peak-load handling and interruption recovery](./images/inline-01.png)

## 1. From a Tuned Instance to a Continuously Running Service

Enabling KV caching allows an engine to reuse previously processed prefixes. Once a service has multiple replicas, however, subsequent requests may still require recomputation if they reach an instance without the relevant cache. Even a well-tuned instance needs request allocation to help make effective use of existing caches.

The same applies to traffic peaks and failures. Larger batches can improve throughput, but they cannot make finite resources accept every request at once. A healthy instance can receive new calls, but it does not automatically know what another instance has already delivered to a user.

ModelSphere provides capabilities at these boundaries: cache-aware routing organizes requests; SLO-based rate limiting and elasticity manage admission and capacity; and a continuation gateway handles streaming interruptions suitable for continuation. A model catalog and deployment recipes preserve the operational starting point, organizing models, engine images and configurations for deployment, updates and subsequent tuning.

This allows a tuned configuration to remain effective as traffic changes and multiple instances work together.

## 2. Do Three Things Well for Each Request

### Continue an Interrupted Answer

When half of a streaming answer has already reached a user, restarting the request repeats earlier work and may produce different content.

While forwarding a response, ModelSphere's continuation gateway records the text already emitted and detects abnormal disconnections or prolonged periods without output. For requests suitable for continuation, it combines the original context with the existing answer to establish a new starting point for generation, then continues within the remaining output budget. Subsequent fragments retain the original response identifier, allowing the client to keep receiving the same answer without resubmitting the entire task.

This capability focuses on tasks already in progress. Existing text provides the basis for recovery, and the engine taking over continues generation from that content, reducing the user's need to resubmit, wait and organize results. Requests involving tool calls also have execution state and require corresponding recovery strategies.

**Once the service is available again, how can an answer already in progress continue?** Article 4 will follow an interruption to explain anomaly detection, the starting point for continuation and the handling of tool calls.

### During Traffic Peaks, Manage Admission and Capacity Against Response Targets

Busy accelerators do not necessarily mean users receive results promptly. When requests surge, waiting time can reach the business's tolerance limit before throughput does.

ModelSphere incorporates time to first Token and per-request output speed into traffic governance. The entry point dynamically adjusts its concurrency limit using recent response metrics. When service slows, admission is tightened first, and excess requests promptly receive rate-limit responses, leaving room for executing requests to finish. When service recovers and requests are still being rejected by the concurrency limit, admission is gradually relaxed. An autoscaling controller also uses response and rejection patterns over a period of time to adjust instance counts within resource and replica constraints.

These mechanisms address different timescales. Rate limiting immediately affects new requests, while additional instances must first be allocated resources, load models and pass readiness checks. After the peak subsides, observation windows and cooldown mechanisms reduce replicas, avoiding repeated model loading in response to minor traffic fluctuations.

**How can an existing service's responsiveness be protected before new compute is ready?** Article 5 will examine rate limiting, business queues and autoscaling along the same traffic-peak curve.

### Account for Existing Caches When Allocating Requests

The fact that several instances can accept requests does not mean they incur the same cost for a particular request. Some have already processed the relevant history; others need to compute it from scratch.

ModelSphere's cache-aware routing first uses prefix records to find instances with a better chance of reusing previous computation. If such an instance is already significantly overloaded relative to a low-load alternative, it instead selects the instance with a lower load. When there is no suitable prefix match, low-load instances are also preferred. The benefits of existing caches and the costs of concentrated traffic are considered together in each allocation.

This is particularly useful for multi-turn Agents, shared system prompts and repeated document context: the model continues answering new questions while stable prefixes are reused where possible. Routing effectiveness must be assessed using both actual cache hits and user waiting time to determine whether reduced computation translates into service benefits.

**Should a request go to a busy instance with a cache or an idle instance without one?** Article 6 will examine this trade-off.

## 3. Bring Real Business Workloads into Automatic Tuning

Operational safeguards address current requests, but configurations must also evolve with the business.

As inputs get longer and tool calls become more frequent, previously suitable batching and device-memory settings may need retuning. Relying only on the initial deployment recipe makes it difficult to tell whether the hardware has further performance headroom.

ModelSphere's AutoTune organizes this work into a repeatable testing process: specify the model, candidate parameter ranges and optimization targets; launch candidate configurations on actual hardware; compare results using consistent tests; and replay captured business traffic where needed. Candidates that exceed latency or quality constraints are excluded. Better-performing configurations are tested again and compared against the baseline.

Teams can then compare which configurations perform better, what workloads they suit and whether they meet business requirements. Validated configurations are retained alongside versions and test conditions as a basis for future deployment and the next round of optimization.

**Deployment recipes, operational workloads, performance baselines, configuration searches and result validation thus form a continuous optimization process.** Article 8 will explain how to bring real business into tuning rather than merely comparing an idealized set of load-test numbers.

## 4. Bring These Capabilities Together in One Service

Deployment management determines how a service runs. Continuation and traffic protection handle operational exceptions. Cache routing changes the computational cost of requests. AutoTune then tests configurations against actual workloads. Together, they translate optimization of models, engines and hardware into the answers users receive.

![ModelSphere production inference platform: deployment tuning and production operations](./images/inline-02.png)

Deployment, operations and tuning connect with one another: recipes provide the starting point for launch, operations produce real workloads and metrics, and testing and retesting help teams select the next configuration.

For enterprises already using vLLM and SGLang, ModelSphere's value lies in these concrete steps: deploy from a recipe, maintain service through traffic peaks and exceptions, retain reusable computation, and continuously find operating approaches better suited to the business.

The next three articles will examine the three areas that most directly affect user experience: **continuing interrupted output, handling peak request traffic, and coordinating caches with routing.**

END

### About RiseUnion

Beijing RiseUnion Technology Co., Ltd. (RiseUnion) is a software provider with full-stack compute infrastructure service capabilities. Through a unified AI compute management platform, it offers an end-to-end solution for GPU cluster scheduling, large-model training and inference services, cloud-edge collaboration and compute operations. It has completed compatibility certification with more than 10 domestic chip vendors and has partnered with 4Paradigm to open-source ModelSphere, an adaptive large-model inference infrastructure platform. RiseUnion is recognized as a national high-tech enterprise and a Beijing specialized and innovative SME, and leads the AIIC Compute Resource Pooling Working Group. It has achieved large-scale production deployments in finance, government and enterprise, defense, transportation, healthcare and other industries.

RiseUnion is committed to making compute as readily available as water and electricity, building an intelligent, controllable and efficient computing foundation for enterprise AI transformation.

For more information, visit **riseunion.ai** or call **400-605-2336.**

---

[Read this article on the RiseUnion website](https://www.theriseunion.com/en/blog/modelsphere-beyond-vllm-sglang.html) · [Explore more articles](https://www.theriseunion.com/en/blog.html)
