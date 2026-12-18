# Hardened GitHub Actions Runner & Azure DevOps Agent

> **Live on Azure Marketplace:** the runner on
> [Ubuntu 24.04 and 26.04 LTS](https://marketplace.microsoft.com/en-us/product/primed-systems.hardened-runners)
> and the runner on
> [Windows Server 2025](https://marketplace.microsoft.com/en-us/product/primed-systems.primed-hardened-runner-win25).
> The deploy commands in QUICKSTART.md and examples/ have not yet been run against the published
> offers. This notice is removed when they have.

Documentation and release evidence for the Primed Systems hardened runner images, sold on the
Azure Marketplace.

- **[QUICKSTART.md](QUICKSTART.md)**: deploy a VM from the image and register it as a GitHub
  Actions self-hosted runner or an Azure DevOps agent.
- **[examples/](examples/)**: Terraform and Bicep templates that deploy and register a runner.
- **[Releases](../../releases)**: for each image release, the signed evidence bundle: the
  benchmark scan result (Ubuntu 26.04 has none yet; its bundle has a vulnerability report
  instead), the list of operating-system packages, the register of known failures, and a manifest
  of file hashes. QUICKSTART.md shows how to verify the signature.

The Ubuntu images are built from Microsoft's open-source `actions/runner-images` project (MIT
licence) on the Ubuntu 24.04 LTS and 26.04 LTS images published by Canonical, with our hardening
on top. The Ubuntu 24.04 image supports CIS Level 1 compliance posture as measured by OpenSCAP;
it is not a certification. The Ubuntu 26.04 image is not scored yet. For the Windows Server 2025
image and its measurement, see [QUICKSTART.md](QUICKSTART.md#windows-server-2025). Primed Systems
is not affiliated with, endorsed by or certified by CIS or Canonical. Ubuntu is a registered
trademark of Canonical Ltd.

The build code is in a private repository.

**Support.** Questions and problems: open an [issue](../../issues). Issues are public, so for
anything private, including a security problem, write to support@primed-systems.com.
How we handle data: [PRIVACY.md](PRIVACY.md).
