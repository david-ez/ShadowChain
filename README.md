# ShadowChain - Crypto Collectible Battler NFT Smart Contract

## Overview

ShadowChain is a blockchain-based NFT battler system where users can mint, own, upgrade, and battle collectible characters. Each NFT has unique stats and belongs to a specific tier that determines its initial attributes. Battles are logged on-chain, ensuring transparency and verifiable outcomes.

## Key Features

* **Minting**: Users can create characters by paying a minting fee. Each NFT has offense, resilience, vitality, rank, and tier.
* **Ownership Tracking**: Characters are linked to their owners through an on-chain ownership map.
* **Combat System**: Players initiate battles between NFTs. Outcomes are based on offense versus resilience stats, with results recorded permanently in combat history.
* **Progression**: Owners can upgrade their characters to increase attributes and rank.
* **Transparency**: All combat logs and character stats are stored on-chain.

## Contract Components

* **Error Codes**: Unauthorized actions, invalid NFTs, low balances, and prohibited combat are restricted.
* **Data Maps**:

  * `nft_data`: Stores character stats.
  * `nft_ownership`: Tracks NFT ownership.
  * `combat_log`: Records battle history.
* **Variables**:

  * `creation_cost`: STX fee required to mint a new NFT.
  * `token_id_counter`: Tracks the next NFT ID.
  * `nft_supply`: Tracks total NFTs minted.

## Functions

* **Public Functions**:

  * `mint_nft`: Create a new character by paying the minting fee.
  * `initiate_combat`: Battle two NFTs and record the victor.
  * `upgrade_nft`: Level up an NFT, increasing its stats.
* **Read-only Functions**:

  * `get-nft-stats`: Retrieve NFT stats by ID.
  * `get-nft-holder`: Retrieve NFT ownership by ID.

## Usage Flow

1. Contract initializes with a minting cost of 0.1 STX.
2. Users mint new NFTs and receive them with stats based on tier.
3. Owners can battle their NFTs against others, with outcomes stored on-chain.
4. Owners can upgrade their NFTs to strengthen them for future battles.
