# Gitignore and data hygiene

> [!IMPORTANT]
> Do not push data, produced data, or sensitive information to remote repositories unless there is explicit approval and a documented exception.

A `.gitignore` file tells Git which files and folders to ignore. This prevents clutter, protects sensitive information, and keeps your repository fast, auditable, and shareable.

## Why it matters

- Security and privacy: credentials, tokens, personal data, and licensed vendor files must never be public or broadly shared.
- Legal/compliance: leaking NDA/proprietary materials or personal data can violate contracts and laws.
- Performance: large binaries and generated artifacts bloat history and slow down clones, fetches, and CI.
- Reproducibility: committing outputs instead of the process hides how they were produced and leads to conflicts and drift.
- Cost: storage, transfer, and CI minutes increase when repos carry bulky artifacts.

## What to ignore by default

- Secrets and auth: `.env`, `.env.*`, `*.key`, `*.pem`, `id_*`, `*.pfx`, cloud creds, VPN configs, license files.
- Local settings: editor configs, OS files (Thumbs.db, `.DS_Store`), IDE caches, Python venvs, node_modules.
- Build/temporary files: `build/`, `dist/`, `out/`, `*.log`, `*.tmp`, coverage reports, caches.
- Produced data/artifacts: simulation results, reports, plots, exported binaries, compressed archives.
- Large raw/processed datasets: anything under `data/`, `datasets/`, `results/`, unless explicitly whitelisted.
- EDA outputs and vendor tool caches: run directories, scratch, waves, checkpoints, license logs.

> [!WARNING]
> Do NOT commit simulation, synthesis, or fault-simulation directories. They contain elaborated designs, intermediate netlists, large waveforms, and proprietary tool cache artifacts. These must be reproducible from source + scripts.

Common directory names to keep out of version control (add to `.gitignore`):

- `simulation/`, `sim/`
- `synthesis/`, `synth/`
- `fault-sim/`, `fault_sim/`, `faultsim/`, `fsim/`
- Tool-generated `runs*/`, `work*/`, `waves*/`, temporary elaboration folders

> [!NOTE]
> If a specific artifact must be versioned, document the reason and scope it narrowly (see “Exceptions” below).

## Recommended project structure for data

- data/raw/ — original, immutable inputs (ignored)
- data/interim/ — intermediate, temporary files (ignored)
- data/processed/ — results derived from code (ignored)
- data/external/ — third-party data (ignored unless small and license allows)
- docs/ or reports/ — human-readable summaries and small samples (committed)

Keep only small, non-sensitive samples in the repo under `docs/` or `samples/` to illustrate formats.

## Sample .gitignore snippet

```gitignore
# OS/editor/IDE
.DS_Store
Thumbs.db
.vscode/
.idea/
*.swp

# Environments and dependencies
.venv/
.env
.env.*
node_modules/

# Build and temp
build/
dist/
out/
*.log
*.tmp
coverage/
.cache/

# Data (default: ignore all project data)
# Commit only tiny, non-sensitive samples via explicit negation rules if needed.
data/
datasets/
results/
!data/samples/**

# EDA and vendor tool outputs
runs*/
work*/
waves*/
# Simulation / synthesis / fault simulation (elaborated design artifacts)
simulation/
sim/
synthesis/
synth/
fault-sim/
fault_sim/
faultsim/
fsim/
*.wdb
*.sim
*.jou
license.log
```

> [!TIP]
> Use negation (`!path`) sparingly to include only minimal, non-sensitive samples (e.g., `data/samples/README.md`, `data/samples/example.csv`).

## Exceptions (rare and documented)

Only commit data/artifacts when all are true:

- It is small (< a few MB) and non-sensitive.
- It is required to run examples/tests.
- Licensing allows redistribution.
- The reason is documented in the README or a per-folder `README.md`.

If you must track large files, prefer an external store (S3/Drive/own server) and fetch in CI/scripts. As a last resort, consider Git LFS with clear retention policy (but avoid using Git LFS for sensitive data).

## If you accidentally committed sensitive or bulky files

1. Remove from history (not just the latest commit):
   - Use `git filter-repo` (recommended) or BFG to purge files and their history.
2. Rotate secrets immediately (invalidate tokens, change passwords, revoke keys).
3. Force-push the cleaned history (coordinate with your team beforehand).
4. Add proper `.gitignore` rules to prevent reintroduction.
5. Open a brief incident note in the repo (or internal tracker) so the team is aware.

## Quick checklist before pushing

- [ ] No credentials, tokens, or license files are present.
- [ ] `data/`, `results/`, and tool output directories are ignored.
- [ ] Only minimal, non-sensitive samples are committed (if any), with docs.
- [ ] Reproducible scripts/notebooks produce outputs from inputs on demand.
- [ ] Any exceptions are explicitly documented and approved.

