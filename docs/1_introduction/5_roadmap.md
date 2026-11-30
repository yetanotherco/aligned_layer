# Roadmap

This page lists every Aligned product, its current status and what comes next. It is updated when a status changes.

Last updated: November 30, 2026.

| Product | Status | What comes next |
| --- | --- | --- |
| [Proof Aggregation Service](../2_proof_aggregation_layer/architecture/1_overview.md) | Live on mainnet alpha | More proof systems |
| [Rollup-as-a-Service](../3_raas/1_raas_platform.md) | In production with selected partners | Based sequencing; SovraChain on the Proof Aggregation Service |
| [Wallet-as-a-Service](https://docs.alignedlayer.com/wallet-as-a-service/introduction) | In production with selected partners | General availability |
| Interoperability | In active development | Shared bridge between chains launched with Aligned |
| Lambda VM | Under active development, not yet meant for production use | Proving chains launched with Rollup-as-a-Service |

## Proof Aggregation Service

**Status:** live on mainnet alpha.

The service aggregates SP1 compressed proofs today. More proof systems are on the roadmap: see [Supported Verifiers](../2_proof_aggregation_layer/architecture/4_supported_verifiers.md).

## Rollup-as-a-Service

**Status:** in production with selected partners. Partner L2s are live on Ethereum mainnet.

- Aligned will support based sequencing, with transaction ordering governed by Ethereum L1. ethrex is building toward it.
- ethrex L2 already supports the Proof Aggregation Service. Migrating Sovra's SovraChain onto it is planned, with no estimated date.

## Wallet-as-a-Service

**Status:** in production with selected partners.

The platform is not generally available and its interfaces are still changing. Third parties cannot integrate it until Aligned has allowlisted them. See the [Wallet-as-a-Service introduction](https://docs.alignedlayer.com/wallet-as-a-service/introduction).

## Interoperability

**Status:** in active development.

- Chains launched with Aligned will share one native bridge, the ethrex Shared Bridge. Transfers between those chains will settle through Ethereum L1.
- An intent-based design for connecting to chains outside Aligned is in research.

## Lambda VM

**Status:** under active development, not yet meant for production use.

Lambda VM is an open-source zkVM that Aligned is building with LambdaClass and 3MI Labs. It is going to be used to prove chains launched with Rollup-as-a-Service, and its proofs will be batched through the Proof Aggregation Service. Its milestones are tracked on the [Lambda VM roadmap](https://yetanotherco.github.io/lambda_vm_roadmap/).
