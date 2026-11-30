# cubwallet.github.io

Website of [CubWallet · 小熊钱包](https://github.com/CubWallet/cubwallet-extension), served at **https://cubwallet.github.io/**.

| Path | Content | Source |
| --- | --- | --- |
| `/` | Landing page | `site/` in this repo |
| `/trade/` | CubWallet Trade (trading web app) | `apps/trade` in CubWallet/cubwallet-extension |
| `/test-dapp/` | dApp test page for the wallet's provider API (same idea as MetaMask's test-dapp) | `examples/dapp-test` in CubWallet/cubwallet-extension |
| `/version.json` | Which extension commit the live site was built from | generated |

## How it deploys

`.github/workflows/deploy.yml` checks out the **public** extension repo read-only, builds the trade app with
`TRADE_BASE=/trade/`, assembles `_site/` and deploys it with GitHub Pages (Actions). No secrets or deploy keys.

- **Push** to `main` here → deploy.
- **Actions → Deploy cubwallet.github.io → Run workflow** → deploy (optionally pick an extension branch/tag/sha).
- **Schedule** every 30 min → rebuilds only if the extension repo's `DEFAULT_REF` (normally `main`) moved since the live `version.json`.
  So a change merged in the extension repo is live within ~30 minutes, or immediately with a manual run.

> **Temporary (Dec 2026):** `DEFAULT_REF` in `deploy.yml` (and the manual-run default) is set to `rebrand-cubwallet` so the live
> site shows the CubWallet names before that branch is merged. After the merge, set both back to `main`, push, and check
> that `/version.json` shows `"extension_ref":"main"`.

Note: GitHub disables scheduled workflows after 60 days without activity in this repo; re-enable in the Actions tab (or push any commit).
