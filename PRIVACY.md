# Privacy

This page covers the Primed Systems hardened runner image sold on the Azure Marketplace, and the
AKS application, Primed DevOps Agents AKS.

## What the image sends to us

Nothing. The image contains no telemetry and no call-home of ours, and Primed Systems runs no
service that the image contacts. We cannot see your virtual machines, your jobs, your code or
your logs.

## What a virtual machine made from the image does contact

- **GitHub or Azure DevOps**, because you register it there as a runner or agent.
- **Your own Azure Key Vault and the Azure instance metadata service**, to read the registration
  credential you put in the vault.
- **Whatever your jobs contact**: package feeds, container registries and so on.
- **The vendors of tools in the image.** Some of the pre-installed tools check for updates or
  send usage data to their own makers under their own default settings. That data goes to those
  vendors, not to us, and each tool documents how to turn it off.

## The AKS application

- **It sends nothing to us.** The application has no telemetry of ours, and it contacts no service
  that we run. We cannot see your cluster, your jobs, your code or your logs.
- **We never receive your Azure DevOps token.** You keep it in a Kubernetes Secret in your own
  cluster. The application and KEDA send it only to your Azure DevOps organization, to sign in.
- **Your cluster contacts** your Azure DevOps organization, the container registry it pulls the
  image from, and whatever your jobs contact. As above, some tools in the image can contact their
  own makers.
- **Usage for billing.** Microsoft measures the CPU cores that the running agents request, bills
  you for them, and reports the usage to us.

## What we receive when you buy

Microsoft operates the Azure Marketplace and handles the purchase and the billing. Through the
Marketplace, Microsoft gives us:

- the contact details of the buyer: name, email address, company and country;
- how much the image or the application was used, so that Microsoft can pay us.

We use the contact details to support the product and to tell you about security updates to
it. We do not sell them or pass them to anyone else. Microsoft's own handling of your data is
described in Microsoft's privacy statement.

## Support requests

Support is handled in this repository's public issue tracker. Anything you write there is
public, so leave out secrets, tokens, internal hostnames and anything else you would not want
others to read. For anything private, including a security problem, write to
support@primed-systems.com instead.

## Questions and requests

To ask what we hold about you, or to have it corrected or deleted, write to
support@primed-systems.com.

Last updated 2026-12-31.
