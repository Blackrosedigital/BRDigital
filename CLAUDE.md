# Black Rose Digital website

The company website and brand assets: `index.html` (one-page site), `privacy.html`, `terms.html`, and `brand/` (logos and `BRAND.md`). Hosted on GitHub Pages from `main`.

## Engineering playbook

This repo follows the Black Rose Digital engineering playbook (`Blackrosedigital/engineering-playbook`, private).

- **Where it is:** clone it beside this repo as `../engineering-playbook`. If it is not there, read files with `gh api repos/Blackrosedigital/engineering-playbook/contents/<path> --jq .content | base64 -d`. Never copy playbook files into this repo.
- **Read before acting:** `README.md`, the `playbook/` file for the area you are working in, and this product's annex, `annexes/brdigital.md`.
- **Precedence:** the playbook sets the floor. This file and the annex may be stricter, never looser.
- **Agents:** `.claude/agents/` holds the six shared agents (architect, security, code-review, testing, devops, compliance). They are synced from the playbook; do not edit them here.
- **Three gates, all approved by Christopher:** design (architect, security), merge (code-review, testing, security), release (devops, compliance).
- **Records:** ADRs in `docs/adr/`, threat models in `docs/security/`, compliance checklists in `docs/compliance/`, runbooks in `docs/runbooks/`.

### Commands

- Run: open `index.html` in a browser, or serve the folder with any static server
- Checks: none automated yet (see the annex: link, HTML and accessibility checks to add)

## House rules

- Follow `brand/BRAND.md` for colours, type and logo use.
- Keep `privacy.html` and `terms.html` true whenever services, pricing or data collection change.
- No analytics, cookies or third-party scripts without a consent mechanism.
