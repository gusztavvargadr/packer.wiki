# Must Do (Next 1-3)

**Status:** Next Priority  
**Last Updated:** 2026-02-14

---

## Build and pipeline

- Make build setup flexible and contributor-friendly (simple, documented onboarding)
- Separate all images to their own files
- Packer meta-build to collect provider, platform, arch info
- Introduce build matrices instead of per-provider builds
- Separate build and release stages (clear artifacts between stages)
- Move to GH actions and migrate away from Azure DevOps
- Streamline build agent setup (automated, reproducible, minimal dependencies)

## Artifacts and verification

- Improve artifact handling (uncompress native images and vagrant boxes before upload; clean up Hyper-V box.xml)
- Test native images, not just Vagrant boxes
- Test shared folders, ssh, rdp for boxes
- Enable debug builds for manual tests (UI, Packer debug logs)

## Images and naming

- Consolidate names and storage (single canonical source, propagate to docs and registry; include versions in names)
- Clean up aliases (prefer direct links to specific versions)
- Add build info to boxes

## Docs readiness

- Add build docs and getting started guide
- Include available platforms and architectures
