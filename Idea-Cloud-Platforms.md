# Idea: Cloud Platform Expansion (AWS & Azure)

**Status:** Exploring  
**Created:** 2026-02-14  
**Last Updated:** 2026-02-14

---

## Overview

Expand Packer to build and publish VM images natively to AWS and Azure, in addition to the existing EC2 support. This enables users to build custom cloud-native images directly to their cloud infrastructure.

## Scope

### AWS
- **EC2 AMI building**: Custom Ubuntu and Windows AMIs
- **Artifact publishing**: Direct to AWS account or AWS Marketplace
- **Spot instance support**: Already implemented; ensure reliability
- **Region flexibility**: Target specific regions or multi-region builds

### Azure
- **Managed image support**: Create Azure VMs as Managed Images
- **Image Gallery support**: Shared Image Gallery for organization
- **Platform-specific**: Handle Azure VM agent, WAAGENT provisioning
- **Marketplace**: Potential for publishing to Azure Marketplace

## Exploration Areas

- [ ] AWS AMI building maturity: review current state, gaps, improvements
- [ ] Azure Managed Image support: test current Packer provider capability
- [ ] Provisioning differences: do Ubuntu/Windows provision differently on AWS vs Azure?
- [ ] Cost & quotas: understand build costs, image storage, artifact cleanup
- [ ] CI/CD integration: how to securely manage cloud credentials in GitHub Actions
- [ ] Testing & validation: how to test cloud images? (Packer's test provisioner, user data, etc.)
- [ ] Marketplace publishing: requirements, approval process, automation potential

## Known Blockers & Constraints

- **Credentials**: Secure management of AWS/Azure credentials in CI/CD
- **Cost**: Cloud image builds consume credits; need cost controls and cleanup
- **Image artifacts**: AMI/Managed Images accumulate; need retention policy and cleanup automation
- **Testing**: Validating cloud-specific behavior (networking, agents, IAM, etc.)
- **Multi-region**: AWS multi-region publishing adds complexity

## Implementation Plan

### Phase 1: Evaluate Current State
- Review existing Amazon EBS provider usage in builds
- Test Azure provider with current samples (if available)
- Document advantages/gaps vs. native cloud tooling
- Identify which cloud samples to prioritize (likely Ubuntu Server and Windows 11)

### Phase 2: AWS Improvement
- Audit current Amazon EBS builds for missing features or optimizations
- Add documentation and examples for AWS-specific settings
- Set up CI/CD credential management for AWS builds
- Create AWS sample (e.g., `aws-ubuntu-server`, `aws-windows-11`)

### Phase 3: Azure Implementation
- Set up Azure credentials and test Azure Managed Image provider
- Build basic Windows and Ubuntu samples for Azure
- Document Azure-specific configuration and constraints
- Test Azure VM agent integration

### Phase 4: Marketplace & Automation
- Explore automated AMI/Image publishing to marketplaces
- Implement image cleanup and retention policies
- Document cost management and quotas

## Related Items

- **Nice to Have**: [Development images (cloud-based)](Idea-Cloud-Dev-Machines)
- **Ideas**: Docker boxes, WSL boxes, alternative distribution methods

## References & Resources

- Packer AWS provider: https://www.packer.io/plugins/builders/amazon
- Packer Azure provider: https://www.packer.io/plugins/builders/azure
- AWS EC2 documentation: https://docs.aws.amazon.com/ec2/
- Azure VM documentation: https://docs.microsoft.com/en-us/azure/virtual-machines/
