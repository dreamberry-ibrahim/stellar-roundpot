# Stellar RoundPot

A rotating savings pot (ROSCA) on Stellar Soroban testnet. A group of members contributes to a shared pot each round, and the pot pays out to one member in turn — the classic savings circle, enforced by a smart contract instead of trust in an organizer.

Built for Stellar Hacks: Full Orbit (DoraHacks).

## How it works

1. Members join a pot with a fixed contribution amount and a payout order.
2. Each round, every member contributes to the pot contract.
3. When the round is fully funded, the contract pays the whole pot to that round's recipient.
4. The next round begins, and the payout rotates to the next member until everyone has received once.

## Testnet deployment

- Network: Stellar testnet (Soroban)
- Pot contract: `GCF2KZF4VAY7XZQWLGABHUEQ6BV3MPSNCPHS2M2KYPFLEUFS6PWH652R`
- Payout transaction: `91df5abb9787073354bb7c59682447a5796f4f249ee6cf16944f94075f7c2224`
- Explorer: https://stellar.expert/explorer/testnet/tx/91df5abb9787073354bb7c59682447a5796f4f249ee6cf16944f94075f7c2224

## Tests

Contract test suite: 7/7 tests passing.

## Source

Full project source is in `stellar-roundpot.zip` in this repository.

## Team

Ibrahim


## Run it

```bash
git clone https://github.com/dreamberry-ibrahim/stellar-roundpot.git
cd stellar-roundpot
unzip stellar-roundpot.zip
cargo test   # contract tests: 7/7 passing
```

Then deploy/invoke the Soroban contract on Stellar testnet with the Stellar CLI, or inspect the live testnet deployment and payout transaction linked above.

DoraHacks build: https://dorahacks.io/build/55293
