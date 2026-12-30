# WebSSH stack — agent rules

## Config changes: branch + PR only

This deploy tree tracks `https://github.com/d3adc3II/webssh`.

For **any configuration change** (especially `docker-compose.yml`, overlays, Traefik-related labels/env, trusted-proxy settings, deploy docs in-repo):

1. Update `main`: `git fetch origin && git checkout main && git pull --ff-only origin main`
2. Create a branch: `git checkout -b config/<topic>`
3. Make changes, verify (`docker compose config`, health/UI checks as appropriate)
4. Commit on the feature branch (include `Co-Authored-By: Warp <agent@warp.dev>`)
5. Push: `git push -u origin HEAD`
6. Open a PR to `main`: `gh pr create --base main --fill` (or equivalent with title/body)
7. **Do not merge** the PR unless the user explicitly requests merge

Do **not** commit or push configuration directly to `main`.

### Runtime paths (not always in git)

Site-only Traefik ops live under `/home/d3/containers/traefik/` (compose pin, `docs/webssh.md`). Prefer documenting those in the PR body when a related compose change is opened here.
