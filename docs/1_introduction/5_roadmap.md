# Roadmap

This page lists every Aligned product, its current status and what comes next. It is updated when a status changes.

Last updated: December 1, 2026.

![The Aligned roadmap: the status of every product](../images/aligned_roadmap.png)

## Proof Aggregation Service

**Status:** live on mainnet alpha. See the [Architecture page](../2_proof_aggregation_layer/architecture/README.md).

The service aggregates SP1 compressed proofs today. More proving systems are on the roadmap: see [Supported Verifiers](../2_proof_aggregation_layer/architecture/4_supported_verifiers.md).

## Rollup-as-a-Service

**Status:** in production with selected partners. Partner L2s are live on Ethereum mainnet. See the [RaaS Platform page](../3_raas/1_raas_platform.md).

- Aligned will support based sequencing, with transaction ordering governed by Ethereum L1. ethrex is building toward it.
- ethrex L2 already supports the Proof Aggregation Service. Migrating Sovra's SovraChain onto it is planned, with no estimated date.

## Wallet-as-a-Service

**Status:** in production with selected partners.

The platform is not generally available and its interfaces are still changing. Third parties cannot integrate it until Aligned has allowlisted them. See the [Wallet-as-a-Service introduction](https://docs.alignedlayer.com/wallet-as-a-service/introduction).

## Interoperability

**Status:** under active development. See the [Interoperability page](../4_interoperability/1_interoperability.md).

- Chains launched with Aligned will share one native bridge, the ethrex Shared Bridge. Transfers between those chains will settle through Ethereum L1.
- An intent-based design for connecting to chains outside Aligned is in research.

## Lambda VM

**Status:** under active development, not yet meant for production use.

Lambda VM is an open-source zkVM that Aligned is building with LambdaClass and 3MI Labs. It is going to be used to prove chains launched with Rollup-as-a-Service, and its proofs will be batched through the Proof Aggregation Service. Its milestones are tracked on the [Lambda VM roadmap](https://yetanotherco.github.io/lambda_vm_roadmap/).
