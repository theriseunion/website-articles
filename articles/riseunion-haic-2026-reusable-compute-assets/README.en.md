[简体中文](./README.md) · [All articles](../../README.en.md) · [Read on the website](https://www.theriseunion.com/en/blog/riseunion-haic-2026-reusable-compute-assets.html)

# Domestic Compute Needs Reusable Assets, Not Just Accelerators: HAIC 2026 Roundtable

RiseUnion · 2026-12-24 10:10 (UTC+08:00) · [Original WeChat article (Chinese)](https://mp.weixin.qq.com/s/voXhUHZ4hsGSot9nHAq3wQ)

In discussions with industry partners about joint delivery of compute infrastructure and replication of proven solutions, RiseUnion COO Shen Ou offered a direct answer: turn each adaptation effort into a reusable asset.

The 2026 AI Innovation Conference of the Guanghe Organization (HAIC 2026) was recently held at the China National Convention Center in Beijing. Guided by the National Innovation Center for Advanced Computing Industry, the event adopted the theme "The Agent Wave: Reshaping Compute" and attracted its largest attendance to date.

![](./images/inline-01.png)

Photo: The HAIC 2026 artificial intelligence innovation conference

As the industry moves beyond repeatedly asking whether domestic accelerators are available, the roundtable "Ecosystem Collaboration: Bridging the Last Mile of Deployment" brought the discussion back to a more practical question: with chips, frameworks and models growing more capable, why does putting them into production and replicating deployments at scale remain slow?

In a discussion with industry partners about joint delivery of compute infrastructure and replication of proven solutions, RiseUnion COO Shen Ou offered a direct answer: turn each adaptation effort into a reusable asset.

## Compute Is Available; Reusable Adaptation Is What Is Missing

In practice, crossing this "last mile" requires three things first.

### 01 | Pool Compute Resources

With chips from multiple vendors and workloads from multiple departments, deployments that still dedicate each machine to a single purpose create structural underutilization. In heterogeneous environments encompassing Hygon CPUs, DCUs based on the c86 architecture and other types of domestic accelerators, the first step is to break down siloed isolation. Unified management, allocation and scheduling according to business scenarios enable compute resources to be used effectively and let AI process Tokens without resource concerns. This is a prerequisite for bringing AI into production.

### 02 | Consolidate Interfaces

Three recurring sources of friction consume time in joint delivery:

- Interface adaptation: across the five layers of chips, drivers, frameworks, models and platforms, a mismatch in any one layer causes rework during integration testing;

- Lost experience: a working approach remains within an individual project team, and a different chip or model requires validation from scratch;

- Duplicated infrastructure: building a separate platform for each chip type duplicates spending on management, billing and operations.

The answer is **upfront certification, validated combinations co-developed with chip partners, and a standard deployment architecture that defines responsibilities.**

This is an area in which RiseUnion continues to invest. Its compute management platform passed compatibility certification with Hygon DCUs in October 2024, and completed compatibility certification with Hygon's latest BW1100 in September this year.

![](./images/inline-02.jpg)

Figure: Hygon BW1100 compatibility certification

At the same time, we turn engineering experience gained on domestic accelerators into reusable inference recipes. Once a model and card combination has been validated and adapted, it can be deployed directly in the corresponding customer environment, rather than rediscovered in every project.

### 03 | Make the Costs Clear

As of March 2026, China's average daily Token invocation volume had exceeded **140 trillion. Tokens are both a core element of AI applications and a unit for settling compute consumption. When everything ultimately comes down to Tokens, a platform must do more than schedule infrastructure: it must account for every cost, protect every access point and retain every invocation trace.**

Through the Rise AI Compute Platform, RiseUnion brings these three tasks together in a reusable product loop: **unified management and end-to-end observability across more than 10 chip types** at the infrastructure layer; and a unified entry point for Token services, policy-based intelligent traffic distribution and consolidated dual-track billing at the service layer, connecting "managing cards" with "accounting for costs."

## Deployment: Two Validations in Financial Production Environments

Theories must ultimately be tested in production. In finance, RiseUnion has two types of practice that can serve as references.

**[Practice 1] Elastic pooling across two regions and three data centers, with uninterrupted business migration**

A policy bank established unified management across three data centers in Beijing and Zhuhai. After introducing elastic GPU partitioning, compute utilization improved by **more than 30%**, with no interruption during business migration.

**[Practice 2] More than 100 cards, 16 models, and a 100% efficiency increase**

At a joint-stock commercial bank, the RiseUnion platform manages dozens of Hygon DCU servers and deploys 16 models of different parameter sizes. Working closely with Hygon ecosystem partners, RiseUnion also helped the customer improve inference efficiency on the K100AI by 100%.

## Closing Thoughts

The "last mile" of compute used to be held back by adaptation; now it is held back by replication.

The maturity of a compute ecosystem depends not only on peak chip performance, but also on whether experience can be reused and capabilities transferred. As the industry enters a new phase of Agents and the Token economy, RiseUnion will continue working with the Guanghe Organization and industry partners to turn each jointly refined adaptation into replicable standards and platform assets, making heterogeneous compute truly **usable, manageable and accountable.**

### About RiseUnion

Beijing RiseUnion Technology Co., Ltd. (RiseUnion) focuses on AI compute management and scheduling. It has completed compatibility certification with more than 10 domestic chip vendors and is a core contributor to the CNCF Sandbox project HAMi. The company is recognized as a national high-tech enterprise and a Beijing specialized and innovative SME, and leads the AIIC Compute Resource Pooling Working Group. It has achieved large-scale production deployments in finance, government and enterprise, defense, transportation, healthcare and other industries.

RiseUnion is committed to making compute as readily available as water and electricity, building an intelligent, controllable and efficient computing foundation for enterprise AI transformation.

For more information, visit **riseunion.ai** or call **400-605-2336.**

---

[Read this article on the RiseUnion website](https://www.theriseunion.com/en/blog/riseunion-haic-2026-reusable-compute-assets.html) · [Explore more articles](https://www.theriseunion.com/en/blog/company.html)
