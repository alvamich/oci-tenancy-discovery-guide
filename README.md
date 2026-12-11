Discover OCI workloads, trace custom application dependencies, and choose the right IAM identity domain type.

# OCI Tenancy Discovery Guide

Discover what runs in an Oracle Cloud Infrastructure (OCI) tenancy, which people and applications depend on it, and which IAM identity domain type fits their needs. This walkthrough is intended for cloud administrators and application owners taking responsibility for an unfamiliar environment.

## 1. Identify the tenancy and review scope

1. In the OCI Console, open **Profile → Tenancy**. Record its name, tenancy OCID and home region in your private inventory.
2. List the subscribed regions and compartment hierarchy. Record the identity and permissions used for discovery, the collection date and any compartments you cannot inspect.
3. Match the tenancy OCID to the asset register, subscription and business owner. If a parent tenancy manages billing, ask its billing administrator for a cost report filtered to the tenancy OCID. Compare services and SKUs with the inventory. A low bill can still be consistent with an active sign-in or recovery dependency.

[Tenancy details](https://docs.oracle.com/en-us/iaas/Content/General/tenancy/Viewing_the_Tenancy_Details_Page.htm) · [Finding resources](https://docs.oracle.com/en-us/iaas/Content/GSG/Concepts/finding-resources.htm) · [Cost reports](https://docs.oracle.com/en-us/iaas/Content/Billing/Concepts/costusagereportsoverview.htm)

## 2. Discover workloads and shared services

Open **Governance & Administration → Tenancy Explorer**, select the root compartment and include subcompartments. Explorer provides a cross-region view for supported resource types. Use the appropriate regional service console to investigate an item or fill a coverage gap.

| Look for | Ask the owner |
| --- | --- |
| Compute, Kubernetes clusters, databases and storage | What application uses this resource? Which team operates it? |
| DNS, load balancers, network gateways, VPN and FastConnect | What remote system or location depends on this route or endpoint? |
| Keys, certificates, backups and disaster recovery | What depends on this key or backup, and when was it last used or recovery-tested? |
| Integration services and scheduled jobs | What triggers the job, which endpoint does it call and who can confirm a successful run? |

[Tenancy Explorer and supported resource types](https://docs.oracle.com/en-us/iaas/Content/General/Concepts/compartmentexplorer.htm)

## 3. Build a repeatable inventory

**ShowOCI** is an inventory reporting example in Oracle’s Python SDK repository. Follow its setup instructions, open OCI Cloud Shell in the intended tenancy and run the following from the directory containing `showoci.py`:

```sh
mkdir -p tenancy-inventory
python3 showoci.py -dt -a -csv tenancy-inventory
```

Keep the output in a private working location. Record the tool version, regions covered and permission errors so the next reviewer can reproduce the collection. Publish only fictional or sanitized examples. [Oracle ShowOCI README](https://github.com/oracle/oci-python-sdk/blob/master/examples/showoci/README.md)

**Resource Manager** can provide deployment context from existing stacks and job history. If authorized to create a discovery stack, use **Create stack → Existing compartment** to capture Terraform configuration for supported resources. Repeat for relevant workload compartments. Selecting the root captures tenancy-scoped resources. Protect exported state, which may contain sensitive configuration. [Resource Manager discovery](https://docs.oracle.com/en-us/iaas/Content/ResourceManager/Concepts/resource-discovery.htm)

**OCI Console AI**, where available, can help narrow a search. Try *“Which integration or database resources can I see in this compartment and region?”* Verify the returned resources in their service consoles and record the scope inspected. [OCI Console AI](https://docs.oracle.com/en-us/iaas/Content/GSG/Concepts/consoleai-overview.htm)

## 4. Map identities and access

Under **Identity & Security → Domains**, check the root and relevant compartments. For each domain, record its type, owner and purpose, then trace these three paths:

- **Human access:** User → group → OCI policy or application role → resource or application. Count active and inactive users and identify administrators, external users and emergency accounts.
- **Workload access:** Resource → dynamic-group matching rule → IAM policy → target resource. Review tenancy and compartment policies, including any cross-tenancy permissions.
- **Federated access:** External identity provider → routing or provisioning rule → domain user or group → application. Record which team owns the identity provider and how access is removed.

[Listing identity domains](https://docs.oracle.com/en-us/iaas/Content/Identity/domains/to-view-identity-domains.htm) · [Exporting domain users](https://docs.oracle.com/en-us/iaas/Content/Identity/datatransfer/export-users.htm) · [IAM security structure](https://docs.oracle.com/en-us/iaas/Content/cloud-adoption-framework/iam-security-structure.htm)

## 5. Trace custom applications and token usage

Open **Integrated applications** in each domain. Record the owner, environment, assignments and business purpose for each registration. Verify that the deployed application references the same domain. Two examples illustrate how to establish actual use:

| Example | Match the configuration | Confirm activity |
| --- | --- | --- |
| Employee portal using SAML single sign-on | Compare the entity ID and sign-in destination with the portal owner’s configuration. | Check the domain’s Application Access report for a successful portal sign-in. |
| Scheduled reporting job using OAuth client credentials | Match the issuer URL and client ID to the deployed job. Record its scopes, target API and schedule. | Ask the owner for successful token-request counts and a completed job in the same period. A quarterly job may require a longer observation window. |

If investigating a charge, align the domain, SKU and billing period with the observed traffic. Billing totals alone do not identify a calling application. Keep passwords, client secrets and token values out of reports.

[Viewing application details](https://docs.oracle.com/en-us/iaas/Content/Identity/applications/view-details-applications.htm) · [Application Access report](https://docs.oracle.com/en-us/iaas/Content/Identity/reports/application-access.htm) · [OAuth access tokens](https://docs.oracle.com/en-us/iaas/Content/Identity/api-getstarted/AccessToken.htm)

## 6. Select an identity domain type

Assess each domain individually. Count users and applications, identify the population served, check peak authentication and token-request rates, and list the features each application uses. For workforce domains, use the following as a starting point.

| Domain type | When to consider it | Selected published limits or features |
| --- | --- | --- |
| Free | OCI administration and a small set of custom integrations | 2,000 users, 250 groups, two non-Oracle apps and five external identity providers. Supports federation and OAuth. Check for dependencies on SMS, which Free excludes. |
| Oracle Apps | A qualifying Oracle subscription provides the domain entitlement and the application mix fits | 1,000,000 users, 10,000 groups, two non-Oracle apps and five external identity providers. |
| Oracle Apps Premium | An Oracle enterprise application needs EBS Asserter or App Gateway, or the Oracle application environment needs other supported hybrid features | Ten non-Oracle apps. App Gateway is available for Oracle enterprise apps. |
| Premium | Workforce IAM across a broader custom application estate | Supports App Gateway for custom enterprise apps and a published limit of 5,000 non-Oracle apps. |

Free and Oracle Apps use no IAM domain meters. Check Oracle’s definitions and exceptions when counting custom applications. For a consumer or partner population, also evaluate **External User** and **External Active User**. Oracle restricts direct conversions to Oracle Apps, including from Free and Premium. Confirm entitlement, available targets, object counts, API rate limits and feature compatibility before proposing a change.

[IAM domain types, features, limits and metering](https://docs.oracle.com/en-us/iaas/Content/Identity/sku/overview.htm) · [Changing a domain’s type](https://docs.oracle.com/en-us/iaas/Content/Identity/domains/to-change-identity-domain-type.htm)

## Discovery worksheet

Copy this table into a private working document. The example is fictional.

| Workload or app | Location | Domain | Owner | Dependency | Evidence | Open question |
| --- | --- | --- | --- | --- | --- | --- |
| Month-end reporting job | Outside OCI | Workforce domain | Finance IT | Requests OAuth tokens for the reporting API | Owner matched the deployed client ID and confirmed a successful month-end run | What is the peak token-request rate during close? |

For each domain, finish with a proposed type, the requirement that drives it, the evidence supporting it and any checks still open.


## Copyright and disclaimer

Copyright © 2026 [copyright owner]. All rights reserved.

Except as permitted by applicable law or GitHub’s Terms of Service,
copying, adapting, or redistributing the original content of this guide
requires prior written permission from the copyright owner. Linked
third-party materials remain subject to their respective terms.

This guide is provided for informational purposes, “as is,” without
warranty. Verify the guidance against current Oracle documentation and
test changes in your own environment. To the extent permitted by
applicable law, the author disclaims liability for losses arising from
use of this guide.
