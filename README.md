# PLE dev-eval compute repo (public, workflow only)

This repository exists for one reason: GitHub-hosted runners are free
and unlimited on public repositories (4 CPU / 16 GB RAM, 6 h per job),
and the PLE dev-set evaluation needs Docker, which the entry
maintainer's machine does not have. It contains **only** the workflow,
this README, `LICENSE` and `NOTICE`. Nothing has been run from it yet.

Privacy design:

- The harness entry lives in a **private** repository, checked out per
  job with a read-only fine-grained token (`ENTRY_REPO_TOKEN`),
  credentials not persisted.
- A preflight job aborts before any eval starts if any secret or
  variable is missing, or if `ARTIFACT_PASSPHRASE` is shorter than 16
  characters. Only names are logged, never values.
- Dev model and judge would run on the maintainer's Adaption credits
  (personal API) through the entry's own proxy, started on the runner
  with `ADAPTION_API_KEY` from secrets and a throwaway per-job gate
  key; the proxy refuses to start without the gate key. The judge
  model (`qwen3.5-397b`) only approximates the leaderboard judge.
- Eval stdout goes to a file inside the encrypted bundle; the public
  log shows only the exit code and a summary (also written to the job
  summary). Artifacts, the complete run directory (`run/` with
  `attempt*/` deliverables and logs, for re-grading and merging) and
  the eval log are encrypted with `openssl` AES-256-CBC (PBKDF2,
  600,000 iterations, salt) using `ARTIFACT_PASSPHRASE` **before**
  upload, with 1-day retention. An EXIT trap deletes plaintext on
  every exit path of the eval step, and a final always-run step
  deletes plaintext even if an earlier step failed. If eval fails, the
  tail of `proxy.log` is included inside the bundle for diagnosis.
- Manual dispatch only. One dev task per job, matrix of at most the
  29 known task ids (unknown ids are refused in the plan job),
  parallelism clamped to 1–10, one run per dev model at a time
  (queued, never cancelled).

**Declared discrepancy, unresolved:** the cloned kit's
`docs/rules.md` requires committed artifacts to come from the harness
running the `model_api` declared in `submission.yaml`, while the
official Kaggle competition page has allowed a documented
local/personal model for dev artifacts and changing `model_api`
afterwards. This README does not claim the personal-model route is
permitted. Before any artifacts from this route are delivered, the
official page in force must be re-verified and the route documented
in the Writeup.

Decrypt a downloaded bundle locally:

```bash
mkdir -p out
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -salt \
  -pass env:ARTIFACT_PASSPHRASE -in bundle-<task>.tgz.enc \
  | tar -xzf - -C ./out
```

Merging the 29 bundles into the entry: decrypt each bundle into its
own directory, then import each task's run into the entry with the
kit, one task at a time (each import updates only that task's folder
and leaves the rest untouched):

```bash
# from a clone of the PLE kit, entry at ../entry, bundles decrypted
# under ./bundles/<task>/ (each containing run/, artifacts/,
# eval-stdout.log, run-info.txt)
for d in bundles/*/; do
  uv run python -m kit artifacts ../entry --from "$d/run"
done
uv run python -m kit artifacts ../entry   # review what landed
```

Check each `run-info.txt` eval exit code before merging; a task whose
eval failed may have partial or no artifacts and would score 0.

## Configuration the maintainer loads by hand (names only)

Variables: `ENTRY_REPO` (private entry owner/repo), `PLE_KIT_REPO`
(kit clone owner/repo).

Secrets: `ENTRY_REPO_TOKEN` (fine-grained PAT, read-only on the entry
repo only), `HF_TOKEN` (Hugging Face read token, dataset terms
accepted first), `ADAPTION_API_KEY`, `ARTIFACT_PASSPHRASE` (at least
16 characters, invented by the maintainer, stored in his password
manager, same value used to decrypt).

## Known limits

Heaviest MCP world tasks (~17 GB images, up to ~12 GB RAM task
container plus serve stack) may not fit a standard runner; those jobs
would fail or score 0 and are declared. Eval is wrapped at 5 h 30
inside the 6 h job cap so encryption/upload always completes. Actions
are pinned by major tag, not commit SHA: the SHAs could not be
verified against official sources when this was written, and copying
an unverified SHA from a blog would be worse than a tag. Residual,
declared: pin `actions/checkout`, `actions/upload-artifact` and
`astral-sh/setup-uv` by SHA after verifying each in its own
repository.
