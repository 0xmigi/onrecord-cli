# ⊙ onrecord

Command-line verification diagnostics from [On Record](https://solanaprograms.dev) — explains why a Solana program isn't verified, and prints the exact commands to fix it.

Zero runtime dependencies. Builds nothing and needs no Docker.

```bash
npx github:0xmigi/onrecord-cli verify <program-id>
```

## What `onrecord verify` checks

It reads the program and its on-chain verification PDAs, asks OtterSec's remote builder what happened with each upload, and checks whether the referenced GitHub repo and commit still exist:

| check     | question                                                                            |
| --------- | ----------------------------------------------------------------------------------- |
| `current` | Does the recipe describe the bytes on chain now, or a deploy from before an upgrade? |
| `source`  | Do the repo and commit it points at still exist on GitHub?                          |
| `signer`  | Was it uploaded by the program's current upgrade authority?                         |
| `build`   | Did OtterSec ever build it, and did the bytes match?                                |

Then it names the cause and prints the exact `solana-verify` commands to fix it. Only a genuine build hash mismatch needs a local rebuild, and for that it prints the exact rebuild command.

## Usage

```bash
onrecord verify <program-id | solanaprograms.dev/p/<id>> [-u <rpc>] [--json]
```

- `-u, --url`: RPC endpoint or moniker (`mainnet`, `devnet`, `testnet`, `localhost`). Defaults to mainnet, or `$SOLANA_RPC_URL`.
- `--json`: print the full diagnostic report as JSON.
- `GITHUB_TOKEN`: optional. Raises GitHub's unauthenticated 60 req/hr limit.

Exit code `0` means verified, so you can gate a CI step directly:

```yaml
- name: Check Solana verified build
  run: npx github:0xmigi/onrecord-cli verify <PROGRAM_ID>
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Install from source

Requires Node 20+:

```bash
git clone https://github.com/0xmigi/onrecord-cli.git
cd onrecord-cli
npm install
npm run build
node dist/cli.js verify <program-id>
```

## Why these checks

Measured on mainnet (Sep 2026): 1,028 programs uploaded a verification recipe, 534 are verified, and 318 of the rest have since been closed. Across the 175 live programs that tried and never matched:

| diagnosis                                                           | programs |
| ------------------------------------------------------------------- | -------: |
| recipe describes a deploy the program has since upgraded past       |      107 |
| uploaded but never built (the `remote submit-job` step was skipped) |       28 |
| repo or commit no longer on GitHub                                  |       16 |
| genuine hash mismatch (needs a rebuild to diagnose)                 |       24 |

That's 151 of 175 explained without building anything. Read the full write-up at [solanaprograms.dev/writing](https://solanaprograms.dev/writing).

## More from On Record

- **[solanaprograms.dev](https://solanaprograms.dev)** — live Solana program radar (mainnet + devnet deploys, upgrades, verification status, and builder dossiers)
- **[on-record-rebuilds](https://github.com/0xmigi/on-record-rebuilds)** — rebuild Solana programs from public source without Docker and compare with mainnet
- **[mirror](https://github.com/0xmigi/mirror)** — a Solana program that fingerprints its own code and prints where its source is
- **Plain-text dossiers for agents/LLMs** — `https://api.solanaprograms.dev/api/programs/<id>/dossier.md`

Issues, program label reports, and CLI PRs are welcome here.
