# Idea: ARM64 Support (Local & Cloud)

**Status:** Exploring  
**Created:** 2026-02-14  
**Last Updated:** 2026-02-14

---

## Overview

Expand Packer image building to support ARM64 architecture for both local hypervisors and cloud platforms. This includes Windows 11 ARM64 and Ubuntu ARM64 variants across multiple providers.

## Scope

### Local Providers
- **QEMU**: ARM64 support via KVM (Linux/macOS)
- **VirtualBox**: ARM64 support (limited; ARM64 host only)
- **Parallels**: ARM64 native support (macOS M-series)
- **Hyper-V**: Windows 11 ARM64 support

### Cloud Providers
- **AWS EC2**: AWS Graviton instances (ARM64)
- **Azure**: ARM64 VM instances

### OS Variants
- **Ubuntu**: ARM64 LTS and cloud image builds
- **Windows**: Windows 11 ARM64 enterprise edition

## Exploration Areas

- [ ] Provider support matrix: which providers support ARM64? Which require special configuration?
- [ ] Guest OS constraints: do Windows/Ubuntu ARM64 differ from x86_64 provisioning?
- [ ] Chef client availability for ARM64 (should be standard)
- [ ] Testing infrastructure: can we test ARM64 images on x86_64 hosts? (likely not; QEMU emulation too slow)
- [ ] Build parallelization: ARM64 builds may be slower; how do we parallelize?
- [ ] CI/CD considerations: Azure DevOps/GH Actions support for ARM64 runners?

## Known Blockers & Constraints

- **Hardware**: Testing ARM64 images requires ARM64 hardware (can't easily test on x86_64 in CI)
- **Performance**: QEMU emulation is slow for functional testing
- **Windows licensing**: ARM64 eval builds may have different constraints
- **Provider maturity**: Some providers (VirtualBox ARM64) are new/unstable

## Implementation Plan

### Phase 1: Research & Setup
- Identify target providers and their ARM64 support level
- Test QEMU ARM64 locally (on ARM host or via emulation)
- Check available OS images for ARM64 (Windows 11, Ubuntu)
- Verify Chef client availability

### Phase 2: First Provider (Likely QEMU or AWS)
- Add QEMU ARM64 support with dedicated build config
- OR start with AWS Graviton (cloud-based, easier to test)
- Create ARM64-specific Packer source blocks
- Document ARM64-specific provisioning differences

### Phase 3: Expand
- Add additional providers (Parallels, VirtualBox, Hyper-V for Windows ARM64)
- Create ARM64 samples alongside x86_64 (similar to current ubuntu-server structure)
- Update CI/CD to build ARM64 when available

## Related Items

- **Nice to Have**: [VirtualBox ARM64 exports](Nice-to-Have)
- **Nice to Have**: [Parallels provider](Nice-to-Have)
- **Ideas**: AWS cloud platform, Azure cloud platform

## References & Resources

- QEMU documentation: https://www.qemu.org/
- AWS Graviton: https://aws.amazon.com/ec2/graviton/
- Windows 11 ARM64: https://learn.microsoft.com/en-us/windows/arm/
