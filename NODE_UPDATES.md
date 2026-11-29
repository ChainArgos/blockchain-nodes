# Node Version Updates

This file documents the workflow for bumping the upstream version of a blockchain node packaged in this repo. It applies to every AI agent listed in [SKILLS.md](SKILLS.md) and to humans.

Given a GitHub release URL like `https://github.com/bnb-chain/bsc/releases/tag/v1.7.3`, bump the matching `docker-<pkg>/build.toml`, inspect any chain-config drift, and open a PR. **Never merge** — stop at the PR URL (see [AGENTS.md](AGENTS.md) for the merge gate). (Exception: a session goal that explicitly authorizes autonomous merging constitutes the merge confirmation for its in-scope PRs.)

## When to run this workflow

When the user provides, or clearly references, a GitHub release URL for a blockchain node tracked in this repo. Typical phrasings:
- "update bsc to https://github.com/bnb-chain/bsc/releases/tag/v1.7.3"
- "new bor release: https://github.com/0xPolygon/bor/releases/tag/v2.7.1"
- "bump geth https://github.com/ethereum/go-ethereum/releases/tag/v1.17.2"

If the URL does not match `https://github.com/<org>/<repo>/releases/tag/<tag>`, stop and ask for a release URL.

## Workflow

Follow these steps in order.

### 1. Parse the URL

Extract `org`, `repo`, and `tag` from the path. Examples:
- `https://github.com/bnb-chain/bsc/releases/tag/v1.7.3` → `org=bnb-chain`, `repo=bsc`, `tag=v1.7.3`
- `https://github.com/ethereum-optimism/optimism/releases/tag/op-node/v1.16.12` → `org=ethereum-optimism`, `repo=optimism`, `tag=op-node/v1.16.12`

### 2. Look up the mapping

Read `.node-updates/mappings.toml`. Among entries where `repo == "<org>/<repo>"`, pick the one whose `tag_prefix` is the **longest** prefix of `tag`. An empty `tag_prefix` matches only when no longer prefix is available for the same repo.

If no entry matches, STOP and print:

```
No mapping for <org>/<repo>. Add an entry to .node-updates/mappings.toml:

[[mapping]]
repo = "<org>/<repo>"
tag_prefix = "<prefix-or-empty-string>"
docker_dir = "docker-<name>"
package = "<name-from-build.toml>"
```

### 3. Derive the version

Take `tag`, strip the matched `tag_prefix` from the front, then strip a single leading `v` if present. Examples:
- `tag=v1.7.3`, `tag_prefix=""` → version `1.7.3`
- `tag=op-node/v1.16.12`, `tag_prefix="op-node/"` → version `1.16.12`
- `tag=celo-v2.2.2`, `tag_prefix="celo-"` → version `2.2.2`
- `tag=10.6.3`, `tag_prefix=""` → version `10.6.3`

### 4. Check current state

Read `<docker_dir>/build.toml`. If `[package].version` already equals the new version, STOP with "already at v<version>" — no changes, no branch, no commit.

### 5. Update `build.toml` and `Dockerfile` ARG defaults

Edit `<docker_dir>/build.toml`:
- Set `[package].version = "<new-version>"`.
- If the `[package].build` field **currently exists**, set `[package].build = "1"`. If it does not exist, do not add it.
- If `<org>/<repo> == "ethereum/go-ethereum"` AND `[vars].git_commit` exists in `build.toml`: fetch `https://geth.ethereum.org/downloads`, regex the HTML for `geth-linux-amd64-<version>-([0-9a-f]{8})\.tar\.gz` where `<version>` is the resolved version, and update `[vars].git_commit` to the captured 8-char SHA. If the page fetch fails or the filename is not found, pause and ask the user to paste the 8-char commit SHA; use their response.
- If the `Dockerfile` consumes a `[vars]` value in a `FROM` image tag (e.g. arbitrum's `nitro-node:v${ARBITRUM_VERSION}-${GIT_COMMIT}`): resolve the suffix from the upstream registry tag listing of that image and update `[vars]` to match. For arbitrum (`offchainlabs/nitro-node`) fetch `https://hub.docker.com/v2/repositories/offchainlabs/nitro-node/tags?name=v<version>-&page_size=100`. The listing is paginated: follow `next` until it is exhausted. The suffix is the bare commit hash, the tag `v<version>-<suffix>` without any `-arm64`, `-amd64`, `-slim`, `-stripped`, `-validator` or `-dev` variant suffix; the bare tag must list both `linux/amd64` and `linux/arm64`. If no listed tag matches `v<version>-<suffix>`, STOP and ask the user. Never invent a `[vars]` value; every value must come from a verified upstream artifact.

Do not touch any other fields in `build.toml`.

Then sync `<docker_dir>/Dockerfile`: every `ARG <NAME>=<default>` must equal its `build.toml` source — the package-version ARG (e.g. `GETH_VERSION`) must equal the new `[package].version`, and each `[vars]` key maps to `ARG <UPPERCASED_KEY>` with the same value (e.g. `[vars].git_commit` → `ARG GIT_COMMIT`). `ARG TARGETARCH` stays bare (BuildKit-provided, no default). CI enforces this (`dockerfile_arg_defaults_match_build_toml` in `docker-build.rs`): a drifted default fails the build, so a version bump that touches only `build.toml` is incomplete.

### 6. Run sync-config.rs (if present)

If `<docker_dir>/sync-config.rs` exists: run `./sync-config.rs` with the working directory set to `<docker_dir>`. Treat the script output as **upstream reference material**, not as automatically correct repo content.

STOP if the script is broken, in any of these ways:
- it exits non-zero;
- an upstream file it fetches no longer exists (for example a renamed or removed config file or release asset);
- the container image it reads is not published for the new version.

When you STOP, print the script's output, tell the user the working tree is in a partial state, and do not commit. Do not invent a replacement source; repairing `sync-config.rs` is a separate change.

If `sync-config.rs` does not exist: skip silently.

### 7. Reconcile config drift

Compare the tracked files under `<docker_dir>` before and after running `sync-config.rs`.

If `.node-updates/approved-config-overrides/<package>.toml` exists, use it as the reviewed baseline for already-approved local overrides.

Rules:
- Each approved-override record stores the reviewed upstream value and the approved local value for a specific file/key pair.
- If a diff matches an existing approved override exactly, restore the approved local value and do not flag it as new work.
- If the sync introduces **new options, new sections, or new files**, STOP and ask the user what to do next. Do not commit those additions automatically.
- If the sync changes a key that already has an approved override but the new upstream value no longer matches the recorded reviewed upstream value, STOP and ask the user whether the override record should change.
- If the sync changes or removes an existing value that is **not** covered by an approved override, STOP and ask the user what should be kept. Do not guess.
- After the user approves a new local override or approves adopting a new upstream value over an old override, update `.node-updates/approved-config-overrides/<package>.toml` in the same change so future updates know that decision.
- Typical override candidates include monikers, listen/advertise addresses, telemetry toggles, Prometheus toggles, execution-engine URLs, JWT paths, and other environment-specific paths.

### 8. Show the diff

Run `git status` and `git diff` and display the output to the user. Summarize what changed in one line (e.g., "Updated bsc-geth from v1.7.2 to v1.7.3; refreshed config/config.toml and config/genesis.json.").

If you restored config files after matching approved overrides, say so explicitly. If there were new or changed upstream values outside the approved override record, list them separately and wait for guidance.

### 9. Create branch and commit

Run:

```bash
git switch -c release/<package>-<version>
git add <docker_dir>
git commit -s -m "$(cat <<'EOF'
chore(<package>): bump to v<version>

<release-url>
EOF
)"
```

If `git switch -c` fails because the branch already exists, STOP and ask the user how to proceed.

### 10. Push and open the PR

Run:

```bash
git push -u origin release/<package>-<version>
gh pr create --title "chore(<package>): bump to v<version>" --body "$(cat <<'EOF'
<release-url>
EOF
)"
```

Print the PR URL. STOP. Do not merge — per [AGENTS.md](AGENTS.md), agents never merge without explicit per-PR confirmation. (Same session-goal exception applies.)

## Things to double-check

- The `[package].name` in `build.toml` matches the `package` field in the mapping entry. If it doesn't, the mapping is wrong — fix the mapping, not the build.toml.
- Only reset `[package].build` to `"1"` if that field already existed in the file.
- Edit `[vars]` only as step 5 prescribes: `[vars].git_commit` for `ethereum/go-ethereum`, and values that the `Dockerfile` consumes in a `FROM` image tag. Never edit `[vars]` otherwise.
- Do not invent URLs. Only fetch the exact URLs specified: the user-provided release URL, `https://geth.ethereum.org/downloads` for the Ethereum special case, and the registry tag listing URL that step 5 gives for arbitrum when it requires re-deriving a `[vars]` image-tag suffix.
- For nodes with `sync-config.rs`, consult `.node-updates/approved-config-overrides/<package>.toml` before deciding whether a config diff is already approved or needs human review.
- Branch name is `release/<package>-<version>` where `<version>` has no leading `v`.
- Commit subject includes the `v` prefix: `chore(<package>): bump to v<version>`.
