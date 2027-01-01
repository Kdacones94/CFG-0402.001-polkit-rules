## Summary
- Target Submodule / Repository: `Kdacones94/CFG-0402.001-polkit-rules`
- Taxonomy ID (`[ACTION]-[SUBSYSTEM][TASK].[VARIANT]`): `CFG-0402.001`

## Checklist
- [ ] Script is idempotent and safe to re-run non-interactively
- [ ] `README.md` includes `category` and `script number` at the top and a `## Package Dependencies` section
- [ ] Required Debian packages are listed in `# Depends:` and `metadata/manifest.json`
- [ ] ShellCheck (`shellcheck -x bin/CFG-0402.001-polkit-rules.sh scripts/hooks/post-commit`) and `bats tests/` pass
- [ ] `metadata/MANIFEST.sha256` is updated if tracked script or unit files changed
