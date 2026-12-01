# Rollup as a Service (RaaS) platform

{% hint style="info" %}
**Status:** in production with selected partners. Partner L2s are live on Ethereum mainnet.
{% endhint %}

Aligned's RaaS platform integrates RISC-V zkVMs, the [ethrex execution client](https://github.com/lambdaclass/ethrex), and our Proof Aggregation Service to offer fast, reliable, and secure one-click ZK-rollup deployment, making it as simple as launching a Web2 service. Aligned will support based sequencing, with transaction ordering governed by Ethereum L1; ethrex is building toward it.

Our RaaS platform will be integrated with our upcoming products to give developers all the tools they need to operate a complete ecosystem: wallet-as-a-service infrastructure for simplified onboarding and [Interoperability](../4_interoperability/1_interoperability.md), which is under active development.

![Figure 1: Aligned Suite of Products](../images/aligned_suite_of_products.png)

## What advantages will Aligned's RaaS platform offer for your project?

Aligned's RaaS platform will offer significant benefits, starting with substantial time and cost savings, enabling teams to deploy rollups faster and more affordably. This accessibility unlocks new use cases that would otherwise be economically unfeasible. A key advantage is customizability and modularity. Our platform will enable easy mixing and matching of different rollup components, helping build the ideal solution for specific needs. From initial deployment to long-term maintenance, we handle upgrades, performance optimization, and assist you in integrating new capabilities as they emerge.

## Why is Aligned using ethrex for ZK-rollups?

Aligned chose ethrex as the rollup stack for our RaaS platform due to its stable, minimalist, and modular design. This aligns with our commitment to reliability and performance, and ensures that we can continue to offer our users the best technology to access Ethereum.

ethrex operates in two modes:

- ethrex L1: a streamlined Ethereum execution client
- ethrex L2: a ZK-rollup client supporting multiple proving systems (SP1 and Trusted Execution Environments (TEEs) in production)

ethrex's design principles emphasize minimalism, clarity, and simplicity, resulting in a codebase that is both fast and resilient. This approach enables rapid iteration and the early adoption of next-generation features, which is crucial for staying ahead in the rapidly evolving blockchain landscape. Additionally, ethrex's vertical integration and minimal dependencies ensure efficient operation and ease of maintenance, enabling low overhead and providing a robust foundation for our services.

By leveraging ethrex, Aligned can offer a streamlined, high-performance RaaS platform that simplifies the deployment of Layer 2 chains, empowering developers to build scalable applications with greater efficiency and control.

## What are Based rollups?

{% hint style="info" %}
Based sequencing is planned. This section and the next describe the target design, not what Aligned's RaaS platform runs today.
{% endhint %}

Based rollups are rollups that use Ethereum L1 proposers and builders for sequencing (ordering its transactions and forming blocks), as opposed to a separate (typically centralized) sequencer. 

Based sequencing is “based on the L1”, meaning that rollups using this design give Ethereum’s validators the power to sequence rollup transactions. This simplifies what a rollup needs to do and lets it take advantage of the extensive, battle-tested infrastructure that makes up Ethereum’s block building market. The result is a rollup architecture that offers greater feature parity with the L1 and many other benefits that are important to customers looking to launch their own rollup.

## The benefits of Based Rollups

Based rollups provide a range of benefits that address many of the shortcomings rollups currently face. Because non-based rollups are not synchronously composable with Ethereum their proliferation has resulted in liquidity fragmentation and the majority of DeFi volume taking place on the L1, which has higher fees. Based rollups enable atomic synchronous composability and full access to Ethereum’s liquidity, ultimately resulting in improved interoperability between apps and smart contracts and greatly improved UX.

By eliminating the need for a dedicated sequencer, based rollups are inherently more decentralized, have stronger liveness guarantees, are more censorship-resistant, and more credibly neutral than non-based rollups. These are core features of Ethereum that make it the best decentralized smart contract platform for high-value, global transactions, features which non-based rollups fail to replicate.

Based rollups benefit from reduced operating costs as they don’t require operators to run a dedicated sequencer, but also make use of the L1s existing block building pipeline. This means based rollups do not need to attract sophisticated actors to provide these services, further reducing costs and improving efficiency.

## How do ZK-rollups use Aligned’s Proof Aggregation Service?

A simplified version of this process can be found in Figure 2. Proofs for batches of rollup transactions (blocks) are sent to Aligned’s Proof Aggregation Service, which converts them into one proof that is verified on Aligned's L1 contract.

![Figure 2: ZK-rollups and the role of Aligned](../images/zk_rollups_and_aligned.png)
