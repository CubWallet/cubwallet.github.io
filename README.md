# cubwallet.github.io

Website of [CubWallet · 小熊钱包](https://github.com/CubWallet/cubwallet-extension), served at **https://cubwallet.github.io/**.

| Path | Content | Source |
| --- | --- | --- |
| `/` | Landing page | `site/` in this repo |
| `/trade/` | CubWallet Trade (trading web app) | `apps/trade` in CubWallet/cubwallet-extension |
| `/p2p/` | CubWallet P2P (fiat P2P web app) | `apps/p2p` in CubWallet/cubwallet-extension |
| `/safe/` | CubWallet Safe (off-chain multisig collaboration page) | `apps/safe` in CubWallet/cubwallet-extension, built with `npm run safe:build` |
| `/manage/` | CubWallet Manage (wide-screen account management page) | `apps/manage` in CubWallet/cubwallet-extension, built with `MANAGE_BASE=/manage/ node scripts/build-manage.mjs` |
| `/test-dapp/` | dApp test page for the wallet's provider API (same idea as MetaMask's test-dapp) | `examples/dapp-test` in CubWallet/cubwallet-extension |
| `/docs/` | Developer docs (Chinese + English) | `docs/` in CubWallet/cubwallet-extension, built with `npm run docs:build` |
| `/version.json` | Which extension ref and commit the live site was built from | generated |

## How it deploys

`.github/workflows/deploy.yml` checks out the **public** extension repo read-only, builds the trade app with
`TRADE_BASE=/trade/`, the P2P app with `P2P_BASE=/p2p/`, the Safe app with `SAFE_BASE=/safe/` and
`VITE_SAFE_QUEUE_URL=https://safe-api.bitface.date`, and the Manage app with `MANAGE_BASE=/manage/ node scripts/build-manage.mjs`,
assembles `_site/` and deploys it with GitHub Pages (Actions). No secrets or deploy keys.
If the extension ref has no `apps/safe` or `safe:build`, that step is skipped.
If the extension ref has no `apps/manage` or `scripts/build-manage.mjs`, the Manage step is skipped.

- **Push** to `main` here → deploy.
- **Actions → Deploy cubwallet.github.io → Run workflow** → deploy (optionally pick an extension branch/tag/sha).
- **Schedule** every 30 min → rebuilds only if the extension repo's `DEFAULT_REF` moved since the live `version.json`.
  So a change on that ref is live within ~30 minutes, or immediately with a manual run.

Note: GitHub disables scheduled workflows after 60 days without activity in this repo; re-enable in the Actions tab (or push any commit).
