# Interoperability

{% hint style="info" %}
**Status:** under active development. Nothing on this page is available in production yet.
{% endhint %}

Payments need stablecoins and liquidity, and most of it lives outside any single chain. Aligned's interoperability layer is being built to connect chains launched with [Rollup-as-a-Service](../3_raas/1_raas_platform.md) with each other and with Ethereum L1.

## Design today

Chains launched with Aligned will share one native bridge, the [ethrex](https://github.com/lambdaclass/ethrex) Shared Bridge. Transfers between those chains will run on that bridge and settle through Ethereum L1, so no third-party bridge is needed.

Interoperability is being built into the same stack as the chain and the wallet.

## Scope

The shared bridge connects chains launched with Aligned, and those chains with Ethereum L1. Chains outside Aligned are not in scope of the shared bridge.

## In research

An intent-based design for connecting to chains outside Aligned is in research. It has no specification or date yet.

## Assets, fees and settlement time

Supported assets, fees and settlement times are not defined yet. They will be documented here once they are.

See the [roadmap](../1_introduction/5_roadmap.md#interoperability) for the status of every product.
