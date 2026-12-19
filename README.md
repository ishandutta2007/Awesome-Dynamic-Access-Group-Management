# Awesome-Dynamic-Access-Group-Management

# Top Dynamic Access & Group Management Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Attribute-Based Group Rules (ABAC), Identity Governance & Administration (IGA), Just-in-Time (JIT) Privileged Access, SCIM Provisioning & Fine-Grained Authorization*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Dynamic Access & Group Management**. These systems automate user group memberships based on live HR/directory attributes (department, role, location, manager hierarchy), enforce Just-in-Time (JIT) time-bound access approvals via Slack/Teams, synchronize entitlements via SCIM 2.0 and LDAP, run periodic access reviews, and evaluate fine-grained RBAC/ABAC/ReBAC permissions across SaaS, cloud, and Kubernetes environments.

**Examples** include Rippling Supergroups, Okta Groups, Microsoft Entra Dynamic Groups, JumpCloud, SailPoint, Saviynt, ConductorOne, Opal Security, Lumos, and Veza (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack Identity Governance & Administration (midPoint, Syncope), Open-Source Identity Providers with dynamic group rules (Authentik, Keycloak, ZITADEL, Kanidm), Just-in-Time access workflows (Common Fate, Teleport), and fine-grained authorization engines (OpenFGA, SpiceDB, Casbin, OPA) — ideal for IAM architects, SecOps engineers, IT administrators, and platform builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Rippling Supergroups](https://rippling.com)**  
  HR-driven dynamic group engine that automatically calculates and updates user memberships across apps, devices, Slack channels, and permissions in real time based on any employee attribute or custom formula.

- **[Okta Group Rules & Identity Governance](https://okta.com)**  
  Cloud identity and access management platform featuring attribute-based dynamic group assignment rules, automated SCIM lifecycle provisioning, and self-service access requests.

- **[Microsoft Entra ID Dynamic Groups](https://microsoft.com)**  
  Enterprise cloud directory capability that automatically adds or removes users and devices from security and Microsoft 365 groups using boolean membership rules over user attributes.

- **[JumpCloud Dynamic Groups](https://jumpcloud.com)**  
  Open directory platform enabling IT teams to automate user and device group memberships using attribute rules across LDAP, RADIUS, SSO, and MDM policies.

- **[SailPoint Identity Security Cloud](https://sailpoint.com)**  
  Enterprise Identity Governance and Administration (IGA) platform automating role-based access control (RBAC), separation-of-duties (SoD) policies, access certifications, and lifecycle provisioning.

- **[Saviynt Enterprise Identity Cloud](https://saviynt.com)**  
  Converged IGA and Privileged Access Management (PAM) platform governing fine-grained application entitlements, cloud infrastructure access, and continuous compliance reviews.

- **[ConductorOne](https://conductorone.com)**  
  Modern Identity Governance and Just-in-Time (JIT) access control platform automating Slack/Teams access requests, time-bound privilege elevation, and user access reviews.

- **[Opal Security](https://opal.dev)**  
  Modern identity and access governance solution offering self-service JIT access workflows, least-privilege recommendations, and automated group/role sync across cloud and SaaS apps.

- **[Lumos](https://lumos.com)**  
  Autonomous identity and SaaS management platform featuring self-service app stores, time-bound JIT access approvals, automated offboarding, and entitlement discovery.

- **[Veza](https://veza.com)**  
  Identity security and authorization graph platform visualizing effective permissions across SaaS, data warehouses, and cloud IAM to enforce least privilege and access governance.

## Open-Source GitHub Projects

- **[Authentik](https://github.com)**  
  Flagship open-source Identity Provider (IdP) featuring flexible Python-based expression policies for dynamic group assignment, RBAC, SSO (OIDC/SAML/LDAP), and SCIM 2.0 outbound provisioning.

- **[Keycloak](https://github.com)**  
  Industry-standard CNCF open-source Identity and Access Management server supporting hierarchical groups, dynamic attribute-to-group mappers, fine-grained authorization policies, and federation.

- **[Evolveum midPoint](https://github.com)**  
  Comprehensive enterprise open-source Identity Governance and Administration (IGA) platform offering automated role mining, dynamic organizational trees, SoD policies, and access certification campaigns.

- **[Apache Syncope](https://github.com)**  
  Enterprise-grade open-source digital identity management and provisioning system supporting dynamic rule-based groups, RBAC/ABAC delegation, and multi-target identity synchronization.

- **[ZITADEL](https://github.com)**  
  Cloud-native, multi-tenant open-source identity infrastructure written in Go featuring event-sourced audit trails, organizations, project roles, and programmable actions for dynamic role assignment.

- **[Kanidm](https://github.com)**  
  Modern, security-hardened identity management server written in Rust featuring dynamic nested groups, integrated LDAP/RADIUS/OAuth2/OIDC, and hardware passkey authentication.

- **[LLDAP (Light LDAP)](https://github.com)**  
  Lightweight, fast, opinionated open-source LDAP authentication server written in Rust with a clean web UI for managing users, groups, and self-hosted app directories.

- **[FreeIPA](https://github.com)**  
  Battle-tested open-source integrated security information management solution combining Linux LDAP, Kerberos, DNS, and dynamic automember group rules based on host/user attributes.

- **[OpenFGA (CNCF)](https://github.com)**  
  High-performance open-source fine-grained authorization engine inspired by Google Zanzibar, modeling dynamic relationship-based access control (ReBAC) and nested group hierarchies.

- **[SpiceDB (AuthZed)](https://github.com)**  
  Open-source, horizontally scalable permissions database implementing Google Zanzibar's model to evaluate dynamic group memberships and nested resource permissions in milliseconds.

- **[Ory Keto](https://github.com)**  
  Cloud-native open-source permission server implementing Google Zanzibar's access control lists (ACLs) and relation tuples for dynamic group and role inheritance.

- **[Casbin](https://github.com)**  
  Popular open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Node.js, Java, Rust, and .NET with dynamic role-hierarchy evaluation.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF graduated declarative policy-as-code engine (`Rego`) used across Kubernetes, microservices, and API gateways to evaluate dynamic attribute- and group-based access rules.

- **[Cedar (AWS)](https://github.com)**  
  Fast, formally verified open-source policy language and authorization engine written in Rust for expressing fine-grained RBAC and ABAC permissions over dynamic user groups.

- **[Teleport (Community Edition)](https://github.com)**  
  Open-source Zero-Trust Identity-Native Infrastructure Access platform providing dynamic RBAC mapping from IdP groups to SSH, Kubernetes, databases, and internal web apps with JIT access requests.

- **[Pomerium](https://github.com)**  
  Open-source identity-aware access proxy enforcing dynamic, context-aware authorization policies based on IdP group claims and device posture on every HTTP/TCP request.

- **[Common Fate (`common-fate/granted` & JIT Access Workflows)](https://github.com)**  
  Open-source cloud access CLI and identity workflow tools simplifying multi-account AWS/cloud role assumption and short-lived Just-in-Time privilege elevation.

- **[Gatekeeper (OPA Gatekeeper)](https://github.com)**  
  CNCF open-source validating and mutating admission controller for Kubernetes enforcing dynamic group-based RBAC guardrails and policy compliance across clusters.

- **[Dex (CNCF)](https://github.com)**  
  Lightweight open-source OpenID Connect (OIDC) federated identity connector bridging upstream LDAP, SAML, GitHub, and Google groups into Kubernetes and cloud-native applications.

- **[OAuth2 Proxy](https://github.com)**  
  Reverse proxy and static file server providing authentication and group-membership authorization using Google, GitHub, Keycloak, Authentik, and OIDC providers.

### Additional Strong Open-Source Options

- **[Permit.io OPAL (Open Policy Administration Layer)](https://github.com)** — Open-source real-time policy and data synchronization layer keeping distributed OPA/Cedar authorization nodes updated with live group and attribute changes.
- **[Boundary (HashiCorp)](https://github.com)** — Open-source identity-based access management tool providing dynamic host catalogs and session-based zero-trust access without exposing credentials.
