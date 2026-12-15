---
title: Name Transfers
description: Transferring ownership of a .dot name to another account, covering which names can move, what a transfer costs, and what the new owner inherits.
categories: Apps, Reference
---

# Name Transfers

## Introduction

A `.dot` name is owned by an account on Polkadot Hub. A transfer changes _who controls the name's record_: who can update where it points (its `contenthash`), sell it on, or set administrative fields. The name itself and what it resolves to stay the same.

Not every name can move. dotNS hands out names by two routes, the paid public path and the personhood gateway (see [PopRules and Pricing](/reference/apps/infrastructure/dotns/poprules-pricing/)). A name registered on the public path is transferable. A gateway-issued name is non-transferable: it identifies the person or device that earned it, and it stays with them until governance revokes it. Read `isSoulbound(tokenId)` on the registrar before offering a transfer; a device name has no `tokenId`, so for a dotted shape ask `isPopIssued(label)` on the PoP controller instead.

This page documents the conceptual transfer flow and the rules dotNS enforces on it.

!!! warning "Provisional"
    The exact dispatch path for a name transfer (which contract call, the precise parameter shape) and the acceptance or rejection mechanics on the receiving side are still being finalized. This page documents the conceptual model and the rules the contracts enforce; the per-call reference will be added once confirmed.

## What Changes on Transfer

A transfer modifies one field of the name's record: the _owner_. Specifically:

- The new owner becomes the account that can sign updates to the name's record (changing the `contenthash`, transferring again, setting fields).
- The name itself — the dotted string the user sees — does not change.
- The attached `contenthash` does not change. Users navigating to the name continue to see the same Product bundle they saw before, unless and until the new owner updates it.
- Nothing else is cleared either. The name arrives with its records, its subnames, and its resolver pointer exactly as the previous owner left them.
- The PoP tier the original owner used to qualify for the name does _not_ transfer with the name. The new owner inherits the name regardless of their own PoP tier, and any later `PopRules`-evaluated operation is checked against the new owner's status.
- The deposit follows the name rather than the account that paid it. The escrow rebinds the refund recipient to the new holder, and nothing is refunded at transfer time. See [Escrow and Deposits](/reference/apps/infrastructure/dotns/escrow/).

## Transfers Are Free

Every transferable name moves for free, whatever its length and whatever tier the sender and the recipient hold. The length bands apply at registration only: once a name is registered, it can go to any account, including one that could not have registered it. A transfer costs gas and nothing else, and one that carries value reverts.

The deposit, when the name has one, moves with it. The escrow rebinds the position to the new holder, and nothing is refunded at transfer time. See [Escrow and Deposits](/reference/apps/infrastructure/dotns/escrow/).

## Reservations Do Not Transfer

A stem reserved for a device-name holder to claim later as a personhood name is tied to the _account_ the gateway named, not to the name's record. Reservations cannot be transferred on their own. The account the gateway named either claims the stem or lets the reservation lapse.

A device name cannot be transferred at all, so the reservation question never arises from the name itself.

## What a Product Should Know

A Product reading a name's record from chain state should treat the owner field as _mutable_. A name pointing at the Product today may be transferred to a new owner tomorrow; the new owner may update the `contenthash` to a different Product. Products that depend on a specific name (linking to it, referencing it from on-chain state) should verify the `contenthash` at use, not cache the assumption that "name X points at this Product forever."

A transfer clears nothing, so a name bought from another holder arrives carrying the seller's records and subnames. A subname keeps its own owner, so the seller keeps write access to every subname they created until the buyer removes them, one at a time with `deleteSubname` or all at once with `clearSubnames` on the registry. A seller handing over a clean name clears it first, and a buyer should check what a name carries before relying on it. Releasing a name into escrow does clear it, so the next holder of a released name starts clean.

## Where to Go Next

<div class="grid cards" markdown>

- <span class="badge learn">Learn</span> **Name Mechanism**

    ---

    The resolution flow that turns a name into bytes — what a Host actually does between the user typing a `.dot` and a Product loading.

    [:octicons-arrow-right-24: Reference](/reference/apps/infrastructure/dotns/name-mechanism/)

- <span class="badge learn">Learn</span> **Architecture**

    ---

    The contract responsibilities split, including which contract handles the transfer dispatch.

    [:octicons-arrow-right-24: Reference](/reference/apps/infrastructure/dotns/architecture/)

</div>
