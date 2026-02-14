# Should Do (Planned)

**Status:** Planned  
**Last Updated:** 2026-02-14

---

## Build and tooling

- Use Cake SDK
- Automate build agent setup
- Clean up bootstrap/cleanup to rely more on Chef
- Review which steps belong in Packer vs Cake

## Images and lifecycle

- Make deprecation policy explicit (archive instead of delete; add box messages)
- Automate version cleanup
- Separate users for Packer vs Vagrant across platforms
- Review image sizes and compression options
- Full cleanup and sysprep for native stage
- Review core CPU/memory defaults
- Randomize user passwords

## Platform specifics

- Windows updates and post-boot behavior (OOB updates, optimizations, auto-updates, worker process)
- Windows and Ubuntu power modes
- Ubuntu HWE kernel defaults and cloud-image builds
- Ubuntu Desktop XRDP login consistency

## Providers

- Verify provider options vs manual creation
- Verify OS-specific settings for all providers
- Verify provider versions (Hyper-V, VMware)
- Improve provider experience to reduce manual builds (e.g., VMware on macOS)

## Docs

- Auto-update release notes as part of build
- Test pages build and link availability
- Measure download counts automatically
- Document download sources [https://github.com/matthewomccorkle/windows_eval_links](https://github.com/matthewomccorkle/windows_eval_links)
