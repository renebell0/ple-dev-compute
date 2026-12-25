# PLE dev-eval compute repo (public, workflow only)

This repository exists for one reason: GitHub-hosted runners are free
and unlimited on public repositories (4 CPU / 16 GB RAM, 6 h per job),
and the PLE dev-set evaluation needs Docker, which the entry
maintainer's machine does not have. It contains **only** the workflow
and this README.

Privacy design:

- The harness entry lives in a **private** repository, checked out per
  job with a read-only fine-grained token (`ENTRY_REPO_TOKEN`),
  credentials not persisted.
- Dev model and judge run on the maintainer's Adaption credits
  (personal API, documented in the competition Writeup) through the
  entry's own proxy, started on the runner with `ADAPTION_API_KEY`
  from secrets. A throwaway per-job gate key is what containers see.
- Artifacts and results are encrypted with `openssl` AES-256-CBC
  (PBKDF2, salt) using `ARTIFACT_PASSPHRASE` **before** upload, with
  1-day retention; plaintext entry/run directories are deleted in the
  same step. Nothing of the harness, tasks or artifacts is public.
- Manual dispatch only. One dev task per job, matrix of 29,
  moderate parallelism.

Decrypt a downloaded bundle locally:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -salt \
  -pass env:ARTIFACT_PASSPHRASE -in bundle-<task>.tgz.enc \
  | tar -xzf - -C ./out
```

## Configuration Ale loads by hand (names only)

Variables: `ENTRY_REPO` (private entry owner/repo), `PLE_KIT_REPO`
(kit clone owner/repo).

Secrets: `ENTRY_REPO_TOKEN` (fine-grained PAT, read-only on the entry
repo only), `HF_TOKEN` (Hugging Face read token, dataset terms
accepted first), `ADAPTION_API_KEY`, `ARTIFACT_PASSPHRASE` (invented
by Ale, stored in his password manager, same value used to decrypt).

## Known limits

Heaviest MCP world tasks (~17 GB images, up to ~12 GB RAM task
container plus serve stack) may not fit a standard runner; those jobs
fail or score 0 and are declared. Eval is wrapped at 5 h 30 inside
the 6 h job cap so encryption/upload always completes.
