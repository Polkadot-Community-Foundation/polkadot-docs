---
title: dotNS Architecture
description: The cooperating contracts on Polkadot Hub that back the dotNS registry, covering name records, ownership, content references, and PopRules enforcement.
categories: Apps, Reference
---

# Architecture

## Introduction

dotNS is implemented as a set of cooperating contracts on Polkadot Hub, not as a single monolithic registrar. The split exists because the responsibilities are genuinely different: holding name records, deciding who may register a label, setting the deposit, and holding that deposit are separate jobs, and each gets its own contract.

This page documents what each contract is responsible for at a conceptual level, so a Product developer building against the dotNS surface knows which contract handles which interaction.

!!! note "Where to find addresses and ABIs"
    This page documents conceptual responsibilities rather than per-contract interfaces. For the deployed contract names and their addresses, see [MainNet Contracts](/reference/apps/infrastructure/dotns/mainnet-contracts/) and [TestNet Contracts](/reference/apps/infrastructure/dotns/testnet-contracts/); generate the ABIs you build against from the artifact published with each release.

## Conceptual Responsibilities

Every contract resolves its siblings through a single protocol registry, a keyed address book that is the only address an integration has to configure by hand. The contract set behind it covers the registry's job in three families:

- **Registry core**: The contracts that hold the name records themselves:

    - A registry contract holding the `(namehash → record)` mapping and gating who can write to each record.
    - Resolver contracts responding to queries and holding the records themselves: the `contenthash`, addresses, text entries, chat keys, and reverse names. There is no separate records contract; a resolver is where a record lives.
    - A per-user label store holding the readable label strings for the names an account owns, which is the only route back from a `namehash` to the text it came from.
    - A lens contract listing the names issued to one person, for clients that enumerate a person's names rather than resolve a single one.

- **Registration and pricing**: The contracts that gate who can register what:

    - A PopRules contract that places a label in a length band and decides who may register it, with the deposit coming from a separately registered cost model.
    - Controller contracts that orchestrate the registration flow: the PopRules check, collecting the deposit where one applies, and the write to the registry. The public commit-reveal path and the personhood gateway are separate controllers.
    - A registrar contract that is the ERC-721 carrying ownership of public and personhood names, so owning one means holding its token. It mints on a controller's instruction, burns a name only when governance revokes it, and holds no pricing or personhood policy of its own. A device name is the exception: it has no token, and its ownership lives on the registry record as a subname under a controller-held container.
    - An escrow contract holding the deposits registrations pay. Deposits are refundable and stay in escrow, so no value is routed to a treasury. It also runs the release, redeem, withdraw, and reclaim lifecycle by which a name returns to circulation. See [Escrow and Deposits](/reference/apps/infrastructure/dotns/escrow/).
    - A cost model registry naming the pricing contract in force, which governance can repoint. The deployed model charges one deposit for every name it admits, whatever its length.
    - A whitelist contract holding the per-name grants that the reserved registration path spends.

- **Lifecycle**: What happens to a name after registration. Neither case has a contract of its own:

    - Owner changes for an existing name happen on the registrar itself. Its transfer hook rebinds the name's escrow deposit to the new holder, and every transfer is free. A gateway-issued name cannot transfer at all: a personhood name is a soulbound token, and a device name has no token. See [Name Transfers](/reference/apps/infrastructure/dotns/transfer/).
    - Governance-routed operations, spread across the contracts they act on: grants are issued on the whitelist, a name is revoked on the registrar, the registry, or the PoP controller, depending on its kind, and each upgradeable contract authorizes its own upgrade. See [Governance](#governance).

A Product developer rarely interacts with the contracts directly: the [CLI](/reference/apps/infrastructure/dotns/cli/) and the higher-level [Register and Publish](/apps/deploy-your-app/) flow wrap the registration interactions. A Product reading name resolution data does so through the standard chain-client surface, calling into the resolver contract via the typed PAPI descriptor for Polkadot Hub.

## Governance

Two roles administer dotNS:

- **Admin**: Upgrades the contracts, repoints the protocol registry, issues and revokes grants, opens the short-name band, replaces the cost model, withdraws the escrow's protocol fee balance, and revokes names.
- **Maintainer**: Tunes bounded operational values alongside the admin: the escrow cooldown and redeem window, the reservation duration, and the whitelist's request window, caps, and grant period. Where lowering a value could disrupt something under way, the maintainer can only raise it, which covers the reservation duration, the grant period, and the grant batch cap. It can lengthen a request window the admin opened and cannot open one.

The admin is the chain's Root origin. An admin function checks that its caller is Root, and the check passes only for a Root call made to the contract itself, so a contract reached later in the same Root call does not inherit the authority.

The maintainer is the account registered under the `maintainer` key of the protocol registry. Root sets and removes it, and the role stays empty until the key is set.

On Polkadot, both roles belong to on-chain governance, so no private key administers dotNS. Root is dispatched by referendum, and the maintainer is a keyless account of the dotNS gateway pallet that only a governance origin can act through. On TestNets, the sudo pallet dispatches Root.

A deployment starts with a third role, a bootstrap owner recorded on the protocol registry, which wires and upgrades the contracts alongside Root and can never grant, revoke, or evict a name. The role cannot be transferred, and one call on the protocol registry ends it on every contract. It has ended on the deployments these pages list: `owner()` on the protocol registry returns the zero address.

### Revoking a Name

Root can take back any name: a public name, a reserved name, a subname at any depth, a device name, or a personhood name. The numeric containers that device names sit under are the one exception. Three calls cover the cases:

| Call                                                 | Takes back                                                              |
|:-----------------------------------------------------|:------------------------------------------------------------------------|
| `DotnsRegistrar.revoke(tokenId)`                     | A name from the public or reserved path, including one held in escrow.  |
| `DotnsRegistry.revokeSubname(parentNode, labelhash)` | A subname other than a device name, whoever holds its parent.           |
| `DotnsPopController.revokeName(label)`               | A device or personhood name the gateway issued.                         |

A revocation is final. It clears the name's records and subnames, removes its escrow position, and burns its token when it has one, so the name is available again at once under the usual rules, to whoever registers it first. Any deposit the position still holds is credited to the previous holder's pull-payment balance. See [Escrow and Deposits](/reference/apps/infrastructure/dotns/escrow/).

A revocation does not touch reservations. A reservation on the name's stem keeps the stem closed to the public path until it is claimed, cleared, or evicted.

A revocation does not reach the dotNS gateway pallet either. The pallet keeps its own record of each account's names and each person's alias, so a gateway-issued name is revoked in one governance batch with a gateway pallet call that clears that record. The pallet has no such call yet, and until it does, a revoked personhood holder cannot be issued another personhood name.

## Where to Go Next

<div class="grid cards" markdown>

- <span class="badge learn">Learn</span> **PopRules and Pricing**

    ---

    The bands PopRules evaluates: name length, the PoP tier each band requires, and the deposit.

    [:octicons-arrow-right-24: Reference](/reference/apps/infrastructure/dotns/poprules-pricing/)

- <span class="badge learn">Learn</span> **MainNet Contracts**

    ---

    The Polkadot addresses for the dotNS contract set, and how to resolve them from the protocol registry.

    [:octicons-arrow-right-24: Reference](/reference/apps/infrastructure/dotns/mainnet-contracts/)

- <span class="badge learn">Learn</span> **TestNet Contracts**

    ---

    The current TestNet addresses for the dotNS contract set, tracked as the surface stabilizes.

    [:octicons-arrow-right-24: Reference](/reference/apps/infrastructure/dotns/testnet-contracts/)

</div>
