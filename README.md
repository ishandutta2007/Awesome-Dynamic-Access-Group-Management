![Awesome Dynamic Access & Group Management](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Category-IAM%20%26%20IGA-blue?style=flat-square" alt="Category IAM & IGA"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Dynamic Access & Group Management

> **Curated Directory of Top Dynamic Access Control, Attribute-Based Access Control (ABAC), Identity Governance & Administration (IGA), Just-in-Time (JIT) Privileged Access, SCIM 2.0 Provisioning & Fine-Grained Authorization Platforms (SaaS & Open-Source)**  
> *Last updated: December 2026*

This repository tracks the leading **commercial SaaS platforms** and **open-source GitHub projects** for **Dynamic Access & Group Management**. Modern IAM and IGA systems automate user group memberships from live HR/directory attributes (department, role, location, manager hierarchy), enforce Just-in-Time (JIT) time-bound access approvals in Slack/Teams, synchronize entitlements via SCIM 2.0 and LDAP, run periodic access certifications, and evaluate fine-grained RBAC/ABAC/ReBAC permissions across SaaS, cloud, and Kubernetes environments.

**Ideal for:** IAM Architects, SecOps & Security Engineers, IT Administrators, Platform Engineers, and DevSecOps Teams.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Identity Governance and Administration (IGA)** market is valued at approximately **$9.6B–$10.7B in 2026** (growing at ~13.5%–15.1% CAGR), within a broader **IAM market of ~$25B–$30B**. The sector is **moderately concentrated at the enterprise core**—anchored by large incumbents like Microsoft Entra ID, Okta, SailPoint, and Saviynt—while remaining **fragmented at the innovation edge**, where specialized startups compete rapidly on Just-in-Time (JIT) access, Non-Human Identity (NHI) governance, and AI-agent authorization.

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by company size (market cap / valuation / revenue).*

| Platform | Description | Company Size (Valuation / Revenue) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID Dynamic Groups](https://microsoft.com)** | Enterprise cloud directory capability that automatically adds or removes users and devices from security and Microsoft 365 groups using boolean membership rules over user attributes. | **~$3T+** Market Cap (NASDAQ: MSFT) | **$7/user/month** (Entra ID P1, billed annually; included in M365 Business Premium/E3) | **Free tier** included with Azure/M365 (basic user/group management, SSO, Security Defaults MFA; no dynamic groups); **free trial** for P1/P2 |
| **[Okta Group Rules & Identity Governance](https://okta.com)** | Cloud identity and access management platform featuring attribute-based dynamic group assignment rules, automated SCIM lifecycle provisioning, and self-service access requests. | **~$35B–$38B** Market Cap (~$2.92B FY26 revenue) | **$6/user/month** (Starter, billed annually, $1,500 annual min); **$17/user/month** (Essentials with OIG) | **30-day free trial** for Workforce Identity Starter (no permanent free tier) |
| **[Rippling Supergroups](https://rippling.com)** | HR-driven dynamic group engine that automatically calculates and updates user memberships across apps, devices, Slack channels, and permissions in real time based on any employee attribute or custom formula. | **$16.8B** Valuation ($1B+ ARR) | **$8/user/month** (plus monthly base fee) | **14-day free trial** for IT solutions (no permanent free tier; 6 months free for eligible VC-backed startups) |
| **[SailPoint Identity Security Cloud](https://sailpoint.com)** | Enterprise Identity Governance and Administration (IGA) platform automating role-based access control (RBAC), separation-of-duties (SoD) policies, access certifications, and lifecycle provisioning. | **~$13.5B–$14.2B** Market Cap ($1.125B FY26 ARR) | **~$75,000/year** minimum annual contract (~$60–$90/identity/year list; ~$6–$13/identity/month negotiated) | **No self-service free trial or free tier** (guided demo / PoC via sales only) |
| **[Saviynt Enterprise Identity Cloud](https://saviynt.com)** | Converged IGA and Privileged Access Management (PAM) platform governing fine-grained application entitlements, cloud infrastructure access, and continuous compliance reviews. | **$3.0B** Valuation ($300M+ ARR) | **~$15–$25/user/month** (estimated enterprise quote, annual minimum) | **Free tier (Zuma Insights)** for analytics/visibility; no self-service trial for core IGA (PoC via sales/AWS Marketplace) |
| **[JumpCloud Dynamic Groups](https://jumpcloud.com)** | Open directory platform enabling IT teams to automate user and device group memberships using attribute rules across LDAP, RADIUS, SSO, and MDM policies. | **~$2.6B** Valuation ($100M+ est. ARR) | **$9/user/month** (Device Management, annual); **$11/user/month** (SSO); **$3/user/month** à la carte | **30-day free trial** for new accounts (legacy 10 users / 10 devices free tier grandfathered for pre-Feb 2024 accounts) |
| **[Veza](https://veza.com)** | Identity security and authorization graph platform visualizing effective permissions across SaaS, data warehouses, and cloud IAM to enforce least privilege and access governance. | **~$1.0B–$1.2B** Acquisition by ServiceNow (2026) | **Custom annual contract** (quote-based on identity volume & connected systems; no public per-user rate) | **No self-service free trial or free tier** (guided PoC/demo via sales/AWS Marketplace only) |
| **[ConductorOne](https://conductorone.com)** | Modern Identity Governance and Just-in-Time (JIT) access control platform automating Slack/Teams access requests, time-bound privilege elevation, and user access reviews. | **$350M** Valuation (~$10M–$50M est. revenue) | **~$4,300–$8,000/year** (entry-level annual contract; $8,000–$20,000+/year mid-market) | **No self-service free trial or free tier** (guided demo via sales only) |
| **[Lumos](https://lumos.com)** | Autonomous identity and SaaS management platform featuring self-service app stores, time-bound JIT access approvals, automated offboarding, and entitlement discovery. | **~$154M** Est. Valuation (~$27M est. ARR) | **Custom annual contract** (quote-based on employee count & app volume; no public per-user rate) | **Free identity assessment** & guided demo (no self-service free trial or permanent free tier) |
| **[Opal Security](https://opal.dev)** | Modern identity and access governance solution offering self-service JIT access workflows, least-privilege recommendations, and automated group/role sync across cloud and SaaS apps. | **~$88M+** Post-Series B Valuation (~$17M est. revenue; $59M raised) | **Custom annual contract** (quote-based on identity count & integrations; no public per-user rate) | **No self-service free trial or free tier** (guided demo via sales/AWS Marketplace only) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[Keycloak](https://github.com/keycloak/keycloak)** <a href="https://github.com/keycloak/keycloak/stargazers"><img src="https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white" alt="GitHub_Stars"/></a>  
  Industry-standard CNCF open-source Identity and Access Management server supporting hierarchical groups, dynamic attribute-to-group mappers, fine-grained authorization policies, and federation.

- **[Authelia](https://github.com/authelia/authelia)** <a href="https://github.com/authelia/authelia/stargazers"><img src="https://img.shields.io/github/stars/authelia/authelia?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source authentication and authorization server providing 2FA, SSO (OIDC), and fine-grained group/attribute-based access control rules for reverse proxies.

- **[Authentik](https://github.com/goauthentik/authentik)** <a href="https://github.com/goauthentik/authentik/stargazers"><img src="https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white" alt="GitHub_Stars"/></a>  
  Flagship open-source Identity Provider (IdP) featuring flexible Python-based expression policies for dynamic group assignment, RBAC, SSO (OIDC/SAML/LDAP), and SCIM 2.0 outbound provisioning.

- **[Teleport (Community Edition)](https://github.com/gravitational/teleport)** <a href="https://github.com/gravitational/teleport/stargazers"><img src="https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Zero-Trust Identity-Native Infrastructure Access platform providing dynamic RBAC mapping from IdP groups to SSH, Kubernetes, databases, and internal web apps with JIT access requests.

- **[Casbin](https://github.com/casbin/casbin)** <a href="https://github.com/casbin/casbin/stargazers"><img src="https://img.shields.io/github/stars/casbin/casbin?style=social&color=white" alt="GitHub_Stars"/></a>  
  Popular open-source authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Node.js, Java, Rust, and .NET with dynamic role-hierarchy evaluation.

- **[ZITADEL](https://github.com/zitadel/zitadel)** <a href="https://github.com/zitadel/zitadel/stargazers"><img src="https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native, multi-tenant open-source identity infrastructure written in Go featuring event-sourced audit trails, organizations, project roles, and programmable actions for dynamic role assignment.

- **[OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)** <a href="https://github.com/oauth2-proxy/oauth2-proxy/stargazers"><img src="https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social&color=white" alt="GitHub_Stars"/></a>  
  Reverse proxy and static file server providing authentication and group-membership authorization using Google, GitHub, Keycloak, Authentik, and OIDC providers.

- **[Casdoor](https://github.com/casdoor/casdoor)** <a href="https://github.com/casdoor/casdoor/stargazers"><img src="https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white" alt="GitHub_Stars"/></a>  
  UI-first Identity and Access Management (IAM) / Single-Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, SCIM, and dynamic role/group permissions.

- **[Logto](https://github.com/logto-io/logto)** <a href="https://github.com/logto-io/logto/stargazers"><img src="https://img.shields.io/github/stars/logto-io/logto?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modern open-source Auth0 alternative offering multi-tenant organizations, RBAC, OIDC/OAuth 2.1, and programmable role/permission management for SaaS apps.

- **[Ory Kratos](https://github.com/ory/kratos)** <a href="https://github.com/ory/kratos/stargazers"><img src="https://img.shields.io/github/stars/ory/kratos?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native, API-first identity and user management system written in Go with customizable identity schemas, hooks, and webhooks for dynamic group/role sync.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** <a href="https://github.com/open-policy-agent/opa/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF graduated declarative policy-as-code engine (`Rego`) used across Kubernetes, microservices, and API gateways to evaluate dynamic attribute- and group-based access rules.

- **[Dex (CNCF)](https://github.com/dexidp/dex)** <a href="https://github.com/dexidp/dex/stargazers"><img src="https://img.shields.io/github/stars/dexidp/dex?style=social&color=white" alt="GitHub_Stars"/></a>  
  Lightweight open-source OpenID Connect (OIDC) federated identity connector bridging upstream LDAP, SAML, GitHub, and Google groups into Kubernetes and cloud-native applications.

- **[SpiceDB (AuthZed)](https://github.com/authzed/spicedb)** <a href="https://github.com/authzed/spicedb/stargazers"><img src="https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source, horizontally scalable permissions database implementing Google Zanzibar's model to evaluate dynamic group memberships and nested resource permissions in milliseconds.

- **[LLDAP (Light LDAP)](https://github.com/lldap/lldap)** <a href="https://github.com/lldap/lldap/stargazers"><img src="https://img.shields.io/github/stars/lldap/lldap?style=social&color=white" alt="GitHub_Stars"/></a>  
  Lightweight, fast, opinionated open-source LDAP authentication server written in Rust with a clean web UI for managing users, groups, and self-hosted app directories.

- **[OpenFGA (CNCF)](https://github.com/openfga/openfga)** <a href="https://github.com/openfga/openfga/stargazers"><img src="https://img.shields.io/github/stars/openfga/openfga?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-performance, flexible fine-grained authorization system inspired by Google Zanzibar for modeling dynamic relationship-based access control (ReBAC) and nested groups.

- **[Kanidm](https://github.com/kanidm/kanidm)** <a href="https://github.com/kanidm/kanidm/stargazers"><img src="https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modern, security-hardened identity management server written in Rust featuring dynamic nested groups, integrated LDAP/RADIUS/OAuth2/OIDC, and hardware passkey authentication.

- **[Permit.io OPAL (Open Policy Administration Layer)](https://github.com/permitio/opal)** <a href="https://github.com/permitio/opal/stargazers"><img src="https://img.shields.io/github/stars/permitio/opal?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source real-time policy and data synchronization layer keeping distributed OPA/Cedar authorization nodes updated with live group and attribute changes.

- **[Ory Keto](https://github.com/ory/keto)** <a href="https://github.com/ory/keto/stargazers"><img src="https://img.shields.io/github/stars/ory/keto?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native open-source permission server implementing Google Zanzibar's access control lists (ACLs) and relation tuples for dynamic group and role inheritance.

- **[Pomerium](https://github.com/pomerium/pomerium)** <a href="https://github.com/pomerium/pomerium/stargazers"><img src="https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source identity-aware access proxy enforcing dynamic, context-aware authorization policies based on IdP group claims and device posture on every HTTP/TCP request.

- **[Gatekeeper (OPA Gatekeeper)](https://github.com/open-policy-agent/gatekeeper)** <a href="https://github.com/open-policy-agent/gatekeeper/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/gatekeeper?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF open-source validating and mutating admission controller for Kubernetes enforcing dynamic group-based RBAC guardrails and policy compliance across clusters.

- **[Boundary (HashiCorp)](https://github.com/hashicorp/boundary)** <a href="https://github.com/hashicorp/boundary/stargazers"><img src="https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source identity-based access management tool providing dynamic host catalogs and session-based zero-trust access without exposing credentials.

- **[Cedar (AWS)](https://github.com/cedar-policy/cedar)** <a href="https://github.com/cedar-policy/cedar/stargazers"><img src="https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fast, formally verified open-source policy language and authorization engine written in Rust for expressing fine-grained RBAC and ABAC permissions over dynamic user groups.

- **[Common Fate (`common-fate/granted`)](https://github.com/common-fate/granted)** <a href="https://github.com/common-fate/granted/stargazers"><img src="https://img.shields.io/github/stars/common-fate/granted?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source cloud access CLI and identity workflow tools simplifying multi-account AWS/cloud role assumption and short-lived Just-in-Time privilege elevation.

- **[FreeIPA](https://github.com/freeipa/freeipa)** <a href="https://github.com/freeipa/freeipa/stargazers"><img src="https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white" alt="GitHub_Stars"/></a>  
  Battle-tested open-source integrated security information management solution combining Linux LDAP, Kerberos, DNS, and dynamic automember group rules based on host/user attributes.

- **[Evolveum midPoint](https://github.com/Evolveum/midpoint)** <a href="https://github.com/Evolveum/midpoint/stargazers"><img src="https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white" alt="GitHub_Stars"/></a>  
  Comprehensive enterprise open-source Identity Governance and Administration (IGA) platform offering automated role mining, dynamic organizational trees, SoD policies, and access certification campaigns.

- **[Apache Syncope](https://github.com/apache/syncope)** <a href="https://github.com/apache/syncope/stargazers"><img src="https://img.shields.io/github/stars/apache/syncope?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise-grade open-source digital identity management and provisioning system supporting dynamic rule-based groups, RBAC/ABAC delegation, and multi-target identity synchronization.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms or open-source projects. Please keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Dynamic-Access-Group-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Dynamic-Access-Group-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Dynamic Access & Group Management**! 🙌  
If you found this curated list helpful:
- ⭐ **Star** this repository on GitHub
- 🍴 **Fork** it to customize for your team
- 📢 **Share** it with fellow IAM, SecOps, and platform engineering peers
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

Pricing, valuation, and Stars_Count figures are compiled from public sources and market estimates for informational purposes and may change over time. Always verify current pricing and licensing directly with the respective vendor or project.
