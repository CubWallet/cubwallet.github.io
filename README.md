# cubwallet.github.io

Website of [CubWallet · 小熊钱包](https://github.com/CubWallet/cubwallet-extension), served at **https://cubwallet.github.io/**.

| Path | Content | Source |
| --- | --- | --- |
| `/` | Landing page | `site/` in this repo |
| `/trade/` | CubWallet Trade (trading web app) | `apps/trade` in CubWallet/cubwallet-extension |
| `/test-dapp/` | dApp test page for the wallet's provider API (same idea as MetaMask's test-dapp) | `examples/dapp-test` in CubWallet/cubwallet-extension |
| `/docs/` | Developer docs (Chinese + English) | `docs/` in CubWallet/cubwallet-extension, built with `npm run docs:build` |
| `/version.json` | Which extension ref and commit the live site was built from | generated |

## How it deploys

`.github/workflows/deploy.yml` checks out the **public** extension repo read-only, builds the trade app with
`TRADE_BASE=/trade/`, assembles `_site/` and deploys it with GitHub Pages (Actions). No secrets or deploy keys.

- **Push** to `main` here → deploy.
- **Actions → Deploy cubwallet.github.io → Run workflow** → deploy (optionally pick an extension branch/tag/sha).
- **Schedule** every 30 min → rebuilds only if the extension repo's `DEFAULT_REF` moved since the live `version.json`.
  So a change on that ref is live within ~30 minutes, or immediately with a manual run.

> **TEMPORARY:** `DEFAULT_REF` is currently `dev-docs` so the new developer docs and the completed test dApp can go live before that branch is merged. Set it back to `main` when the extension branch is released.

Note: GitHub disables scheduled workflows after 60 days without activity in this repo; re-enable in the Actions tab (or push any commit).
