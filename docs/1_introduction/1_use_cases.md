# Use cases

Teams use Aligned to launch remittances, neobanks, stablecoin payments and digital identity systems, and to run their own chains and ZK-rollups that settle on Ethereum. Each use case below names the product it is built on.

## Remittances

Built on [Wallet-as-a-Service](https://docs.alignedlayer.com/wallet-as-a-service/introduction).

Senders sign in with email or Google, approve with Face ID, a fingerprint or the screen lock, and send dollar stablecoins that settle on Ethereum. There is no seed phrase to write down and the network fee is covered.

Every transfer needs two signatures, enforced on-chain: one from the user's passkey and one from Aligned. A stolen phone alone can't move funds, and Aligned alone can't either.

See [Remittances](https://alignedlayer.com/use-cases/remittances) on alignedlayer.com.

## Neobanks

Built on [Wallet-as-a-Service](https://docs.alignedlayer.com/wallet-as-a-service/introduction).

One SDK integration puts a non-custodial wallet behind the sign-up an app already has, so users never leave the app. With the mobile SDK, a team builds its own white-label wallet and controls the UI and the onboarding flow.

Aligned is the second signer on every transaction, never a custodian.

See [Neobanks](https://alignedlayer.com/use-cases/neobanks) on alignedlayer.com.

## Stablecoin payments

Built on [Wallet-as-a-Service](https://docs.alignedlayer.com/wallet-as-a-service/introduction).

Customers hold and send dollar stablecoins from a wallet inside the app. Payments settle on Ethereum every day of the week, weekends and holidays included. The customer approves with a passkey and the network fee is covered.

See [Stablecoin payments](https://alignedlayer.com/use-cases/stablecoin-payments) on alignedlayer.com.

## Digital identity

Built on [Wallet-as-a-Service](https://docs.alignedlayer.com/wallet-as-a-service/introduction) and [Rollup-as-a-Service](../3_raas/1_raas_platform.md).

SovraWallet, built on Aligned's Wallet-as-a-Service, gives citizens a wallet behind a sign-in they already know. Keys stay on the device and there is no seed phrase to lose.

With [Propia](https://blog.alignedlayer.com/propia-the-public-trust-layer-for-verifiable-credentials/), the open protocol built by Sovra, LambdaClass and Aligned, a verifier checks a credential against a public registry instead of calling the issuer. The registry holds no personal data.

[Sovra](https://blog.alignedlayer.com/aligned-sovra-partner-to-power-digital-trust-in-latin-america/) serves 8M+ citizens across Argentina, Mexico and Colombia and runs its own chain, SovraChain, through Rollup-as-a-Service. See [Custom chains](#custom-chains) below.

See [Digital identity](https://alignedlayer.com/use-cases/digital-identity) on alignedlayer.com.

## Custom chains

Built on [Rollup-as-a-Service](../3_raas/1_raas_platform.md).

A team that needs its own rules, its own throughput or its own registry can run a dedicated chain that Ethereum settles. The chain is built with ethrex, and Aligned deploys and operates it through Rollup-as-a-Service.

Transactions run in batches. Every batch is proven, and Ethereum verifies the proof before it accepts the new state. Settlement belongs to no single party, Aligned included: anyone can check the finalized state with their own node.

### SovraChain

SovraChain is [Sovra](https://sovra.io/)'s chain for digital identity. Sovra was the first major client to start building with Rollup-as-a-Service.

An identity registry on a shared database depends on one operator for its availability, the order of its updates and its history. On SovraChain, registry updates (new issuers, key changes, revocations) run in batches that Ethereum verifies with a short proof, which keeps population-scale updates affordable. No issuer, government or infrastructure provider controls settlement.

ethrex L2 already supports the Proof Aggregation Service. Migrating SovraChain onto it, so many proofs share one verification on Ethereum, is planned, with no estimated date.

See [SovraChain](https://alignedlayer.com/partners/sovra) on alignedlayer.com.

## ZK-rollups and Ethereum scaling

Built on the [Proof Aggregation Service](../2_proof_aggregation_layer/architecture/README.md) and [Rollup-as-a-Service](../3_raas/1_raas_platform.md).

Rollups produce ZK proofs of state transitions and need to verify (settle) those results on Ethereum. Verification can cost ZK-rollup operators millions per year, and infrequent verification to save on gas leads to longer exit windows and worse UX.

### **How Aligned helps:**

- Aggregates many rollup proofs into a single recursive proof verified on Ethereum, so the cost of on-chain verification is amortized across the whole batch.
- Keeps full L1 security and adds no cryptoeconomic trust assumptions: the aggregated proof is checked by an Ethereum smart contract like any other ZK proof.

{% hint style="success" %}
Our RaaS makes launching ZK-rollups (ethrex stack) possible in one click and is integrated with our Proof Aggregation Service to reduce costs. Aligned will support [based sequencing](https://blog.alignedlayer.com/aligned-raas-based-rollups-to-build-the-future-of-ethereum/), with transaction ordering governed by Ethereum L1; ethrex is building toward it.
{% endhint %}

## How proof aggregation works

Developers submit their ZK proofs to the Proof Aggregation Service, where they are aggregated into a single recursive proof that is then verified on Ethereum. By aggregating many proofs into one, the cost of on-chain verification is amortized across the batch, so you effectively pay a fraction of the full price, plus a small aggregation fee.

Because the final proof is verified by an Ethereum smart contract, this carries the full cryptographic security of Ethereum. The tradeoff is latency: proofs are settled within the aggregation window, which defaults to 24 hours.

See the [architecture page](../2_proof_aggregation_layer/architecture/README.md) and the [deep dive](../2_proof_aggregation_layer/architecture/2_deep_dive.md) for the details.

## Supported proof systems

Aligned currently aggregates SP1 compressed proofs, with more zkVMs on the roadmap. See [Supported Verifiers](../2_proof_aggregation_layer/architecture/4_supported_verifiers.md).

## Featured projects & posts

- [All the proof aggregation solutions will use RISC-V zkVMs](https://blog.alignedlayer.com/all-the-proof-aggregation-solutions-will-use-risc-v-zkvms/)
- [Aligned RaaS: Based ZK-rollups using ethrex](https://blog.alignedlayer.com/why-is-aligned-using-ethrex-for-based-zk-rollups/)
- [Why based rollups?](https://blog.alignedlayer.com/aligned-raas-based-rollups-to-build-the-future-of-ethereum/)
