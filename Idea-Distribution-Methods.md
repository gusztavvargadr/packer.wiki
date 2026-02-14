# Idea: Alternative Distribution Methods (Docker, WSL, Cloud Dev)

**Status:** Exploring  
**Created:** 2026-02-14  
**Last Updated:** 2026-02-14

---

## Overview

Explore building and distributing development/demo environments using alternative methods beyond traditional VM images: Docker containers, WSL distributions, and cloud-hosted development machines.

## Scope

### Docker
- **Container images**: Build Docker images for Linux development environments
- **Multi-architecture**: ARM64 and x86_64 Docker images
- **Registry publishing**: Push to Docker Hub, GitHub Container Registry, or private registries
- **Variants**: Minimal, development, kitchen environments

### Windows Subsystem for Linux (WSL)
- **WSL2 support**: Create custom WSL2 distributions
- **Ubuntu variants**: WSL distributions with pre-loaded development tools
- **Installation method**: Streamline WSL distro deployment

### Cloud Dev Machines
- **Cloud-hosted environments**: AWS/Azure cloud-based development VMs
- **Pre-made dev machines**: Images with IDE, build tools, cloud SDKs pre-installed
- **Instant availability**: Accessible from any machine
- **Cost & cleanup**: Automated scaling, shutdown, and cleanup

## Exploration Areas

- [ ] **Docker builds**: Can Packer build Docker images? (Packer has Docker builder)
- [ ] **WSL support**: How to package Packer builds as WSL distributions?
- [ ] **Container registry**: How to automate publishing to registries?
- [ ] **Cloud dev machines**: Existing solutions? (GitHub Codespaces, AWS Cloud9, Devbox, etc.)
- [ ] **Cost analysis**: Docker vs traditional VM distribution—download sizes, storage, bandwidth
- [ ] **Provisioning**: Can we reuse Chef Policyfiles for Docker/cloud builds, or need different approach?
- [ ] **Testing & validation**: How to test Docker containers, WSL distros in CI/CD?

## Known Blockers & Constraints

- **Scope creep**: Docker, WSL, and cloud dev are quite different; may require different build pipelines
- **Licensing**: Some distributions (Ubuntu) have specific license terms for containerization
- **Testing infrastructure**: Docker/WSL/cloud testing may require different CI/CD setup
- **Chef applicability**: Chef provisioning may not be ideal for lightweight containers; scripting might be better
- **Market fit**: Unclear demand vs. existing solutions (Codespaces, Devbox, etc.)

## Implementation Plan

### Phase 1: Research & Feasibility
- [ ] Can Packer's Docker builder handle our provisioning workflow?
- [ ] What's the simplest path to WSL distribution creation?
- [ ] Do we have a viable use case for cloud dev machines?
- [ ] Compare to existing solutions (Devbox, Codespaces, GitHub Actions containers)

### Phase 2: Docker (If Viable)
- Create a simple Docker image build configuration using Packer Docker builder
- Test with one sample (e.g., `docker-ubuntu-development`)
- Automate publishing to GitHub Container Registry or Docker Hub
- Document Docker image variants and usage

### Phase 3: WSL (If Viable)
- Research WSL distribution packaging tools
- Create a sample WSL distribution from Packer-built Ubuntu root
- Test import and usage on Windows systems
- Evaluate difficulty vs. value

### Phase 4: Cloud Dev Machines (Low Priority)
- Possibly just publish pre-built images to cloud marketplaces
- Document how users can launch cloud dev machines
- May not be a primary focus compared to Docker/WSL

## Related Items

- **Ideas**: [ARM64 Support (multi-architecture)](Idea-ARM64-Support)
- **Ideas**: [Cloud Platform Expansion](Idea-Cloud-Platforms)
- **Should-Do**: Review image lifecycle and cleanup

## References & Resources

- Packer Docker builder: https://www.packer.io/plugins/builders/docker
- WSL2 custom distributions: https://learn.microsoft.com/en-us/windows/wsl/
- GitHub Container Registry: https://ghcr.io/
- Devbox: https://www.jetpack.io/devbox/
- GitHub Codespaces: https://github.com/features/codespaces
