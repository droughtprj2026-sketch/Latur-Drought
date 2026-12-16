## Summary

<!-- Briefly describe what this PR changes and why. -->

Closes #

## Type of Change

- [ ] Bug fix (`fix:`)
- [ ] New feature or scientific index (`feat:`)
- [ ] Scientific audit / analysis / documentation (`docs:`)
- [ ] CI / maintenance (`chore:`)

## Verification

Run both checks before requesting review:

- [ ] `python -m pytest scripts/tests -q` passes
- [ ] `cd frontend && npx tsc --noEmit && npm run build` passes

## Scientific & Security Checklist

- [ ] No hard-coded months, tehsils, village counts, fallback values, or accuracy claims
- [ ] No synthetic `--fixture` data or raw `.tif` rasters committed
- [ ] No secrets, `.env` files, or `service_role` / GEE keys included
- [ ] If any threshold, weight, or palette changed: `config/composite*.yaml`, `classify.py`, `classify.ts`, `metrics.ts`, and docs are updated together
- [ ] `CHANGELOG.md` / `DEVELOPER.md` / `RUN.md` updated if CLI, formula, or workflow behaviour changed
