# 🏦 Liquidity Vault — Solana (Anchor + Raydium CLMM)

Сквозной жоба: пайдаланушы токендерін қабылдап, оларды **Raydium CLMM** ликвидтілік пулына орналастыратын DeFi-vault.

`Anchor 0.30.1` · `SPL Token` · `PDA` · `CPI` · `Raydium CLMM`

| Апта | Тақырып | Не жасалды | Толығырақ |
|:---:|---|---|---|
| 8 | РК1; BUILD SPRINT: каркас Liquidity Vault | Config аккаунты, пайдаланушы PDA-сы, share-токен | [docs/week-08.md](docs/week-08.md) |
| 9 | Vault: депозит және share-токендер | `deposit` — токен салу → share алу | [docs/week-09.md](docs/week-09.md) |
| 10 | CPI және vault-тан шығару | `withdraw` — share жағу → PDA қолтаңбасымен қайтару | [docs/week-10.md](docs/week-10.md) |
| 11 | AMM және CLMM (Raydium) | Тест токендері, devnet CLMM пулы, vault стратегиясы | [docs/week-11.md](docs/week-11.md) |
| 12 | Swap через Raydium | `swap_via_raydium` — vault-тан своп, slippage шектеуі | [docs/week-12.md](docs/week-12.md) |
| 13 | Позиция в CLMM-пуле | Позиция ашу, комиссия жинау, жабу, rebalance | [docs/week-13.md](docs/week-13.md) |

## Іске қосу

```bash
yarn install
anchor keys sync
anchor build
anchor test
```

Талаптар: Rust, Solana CLI ≥ 1.18, Anchor CLI 0.30.1, Node 18+, Yarn.

## Devnet скрипттері

```bash
solana config set --url devnet && solana airdrop 2
anchor deploy --provider.cluster devnet
yarn week11:tokens && yarn week11:pool 1 && yarn week11:setup
yarn week12:swap A 100
yarn week13 open 5 1000 && yarn week13 status
```
