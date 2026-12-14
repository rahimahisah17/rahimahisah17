<p align="center">
  <img src="./banner%20%281%29.gif" alt="RAHIMAH SULAYMAN - Cloud & DevOps Engineer" width="100%">
</p>

<h3 align="center">
AZ-104 Certified | KCNA Certified | Linux Enthusiast | PL-300 Certified | Cloud & DevOps Engineer 

</h3>
<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=24&duration=3000&pause=1000&color=0EA5E9&center=true&vCenter=true&width=900&lines=AZ-104+Certified;Microsoft+Certified:+Power+BI+Data+Analyst+Associate;KCNA+Certified;Cloud+%26+DevOps+Engineer;Linux+Enthusiast;Building+Cloud+Projects;Always+Learning+Something+New" alt="Typing SVG" />
</p>

## About Me
- Passionate about Linux, Cloud Computing and Open-Source Technologies
- Currently building hands-on projects in **Linux, Git, GitHub and Microsoft Azure**
- Continuously learning **Docker, Kubernetes, Bash Scripting and DevOps**
- Goal: To become a highly skilled **Cloud & DevOps Engineer**
- I believe in learning by building real-world projects.

## Certifications

- **Microsoft Certified: Azure Administrator Associate (AZ-104)** • [View Certificate](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/1BC3CDABA4EBB49?sharingId=573E6CF4FC4F787C)

- **Microsoft Certified: Power BI Data Analyst Associate** • [View Certificate](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/5F1BFD3BA9DAA7EB?sharingId=573E6CF4FC4F787C)

- **Linux Foundation Certified: Kubernetes and Cloud Native Associate (KCNA)** • [View Certificate](https://ti-user-certificates.s3.amazonaws.com/e0df7fbf-a057-42af-8a1f-590912be5460/d07ddc58-5cbd-4cc2-9e0c-e433da000788-rahimah-sulayman-1e90dda2-e5f5-4d4b-88bc-a946f045ab9a-certificate.pdf)

## Microsoft Applied Skills

- ✅ **Get started with identities and access using Microsoft Entra** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/E7D069662D457C96?sharingId=573E6CF4FC4F787C)

- ✅ **Get started with cloud security and monitoring tasks** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/CD7BEF407B8544AD?sharingId=573E6CF4FC4F787C)

- ✅ **Configure secure access to your workloads using Azure networking** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/7A151363CFF9E4A1?sharingId=573E6CF4FC4F787C)

- ✅ **Accelerate AI-assisted development by using GitHub Copilot** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/8277483F65FD6700?sharingId=573E6CF4FC4F787C)

- ✅ **Get started with Azure management tasks** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/50D01B627B10D39?sharingId=573E6CF4FC4F787C)

- ✅ **Secure storage for Azure Files and Azure Blob Storage** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/7695DE94C0F14312?sharingId=573E6CF4FC4F787C)

- ✅ **Resolve GitHub issues by using GitHub Copilot** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/4DF61593A72681A9?sharingId=573E6CF4FC4F787C)

- ✅ **Administer Active Directory Domain Services** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/7A411D88F7CD377D?sharingId=573E6CF4FC4F787C)

- ✅ **Deploy cloud-native apps using Azure Container Apps** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/F1BB3FC2F7D56801?sharingId=573E6CF4FC4F787C)

- ✅ **Implement security through a pipeline using Azure DevOps** • [View Applied Skill](https://learn.microsoft.com/api/credentials/share/en-us/RahimahSulayman-0915/B46FB8CE6E6F6232?sharingId=573E6CF4FC4F787C)
  
## Open Source Contributions

  Successfully contributed to and merged changes into public GitHub projects.

### PinpointPro

Contributed to **PinpointPro**, an open-source location intelligence project, by improving project documentation and maintaining contributor records.

### Contributions

#### ✅ PR #7 – Browser Prerequisites Documentation
- Clarified browser prerequisites in the project's `README.md` by adding examples of modern browsers that support ES6 modules.
- Improved the onboarding experience for new users by making setup requirements clearer.

🔗 **Pull Request:** https://github.com/raphgm/pinpointpro/pull/7

---

#### ✅ PR #3 – CONTRIBUTORS.md Update
- Added my details to the project's `CONTRIBUTORS.md` as a **Phase 2 Project Contributor**.
- Helped keep contributor records accurate and acknowledge community participation.

🔗 **Pull Request:** https://github.com/raphgm/pinpointpro/pull/3

---

### LibreDB Studio

Contributed to **LibreDB Studio**, an open-source multi-database management studio, by fixing a security issue in its Docker setup.

### Contributions

#### ✅ PR #1039 – Publish Postgres containers on loopback only

- Fixed [#1011](https://github.com/libredb/libredb-studio/issues/1011): three Docker Compose files exposed a Postgres container with default credentials on every network interface. Bound it to `127.0.0.1` in `docker-compose.yml`, `docker/postgres.yml` and `database-compose.yml`.
- Checked the docs for anything that relied on the open port, and verified each file with `docker compose config`.
- Reviewed and merged by the maintainers, with all CI checks passing.

🔗 **Pull Request:** [libredb/libredb-studio#1039](https://github.com/libredb/libredb-studio/pull/1039)

---

#### ✅ PR #1041 – Fix the `postgres:18` data mount

- Fixed [#792](https://github.com/libredb/libredb-studio/issues/792): `postgres:18` expects its data volume at `/var/lib/postgresql`, but the Compose files mounted `/var/lib/postgresql/data`, so the database container exited at startup and never loaded its seed data.
- Reproduced the failure on a fresh volume, then verified the fix with the real files: the container started healthy and the seed created `libredb_dev` with 10 tables.
- Applied the fix in `docker-compose.yml`, `docker/postgres.yml`, `docker-compose.example.yml` and the `docs/STORAGE.md` snippet, with a note on how to migrate a volume from the old layout.
- Reviewed and merged by the maintainers, with CI passing.

🔗 **Pull Request:** [libredb/libredb-studio#1041](https://github.com/libredb/libredb-studio/pull/1041)

---

### cloudcost-cli

Contributed to **cloudcost-cli**, an open-source, provider-neutral FinOps data platform, by adding automated tests and CI for its cost-policy engine.

### Contributions

#### ✅ PR #9 – Policy SQL tests and a CI workflow

- Added `pytest` as a dev dependency (with the lockfile updated) and a GitHub Actions workflow that runs the test suite on pull requests and on pushes to `main`.
- Wrote unit tests for the `aks_idle_nodepool` policy, running its SQL against a small in-memory DuckDB table, and covering the CPU threshold, the cost formula and the exclusions.
- Merged by the maintainer, and the workflow has passed on Python 3.13 on the project's repo.
- Part of issue [#6](https://github.com/raphgm/cloudcost-cli/issues/6).

🔗 **Pull Request:** [raphgm/cloudcost-cli#9](https://github.com/raphgm/cloudcost-cli/pull/9)

---

#### ✅ PR #10 – Policy SQL tests for four more policies

- Added a shared `run_policy` test fixture and 34 unit tests for the `rightsizing_utilization`, `old_snapshots`, `idle_container_registries` and `idle_app_service_plans` policies, running each policy's SQL against small in-memory DuckDB tables.
- Checked that the tests catch regressions by deliberately breaking a copy of each policy in 17 ways (boundaries, prices, joins, aggregates, filters); every change made at least one test fail.
- Reviewed by the maintainer, who re-ran the suite and spot-checked the tests against the real policy SQL, then merged it.
- Part of issue [#6](https://github.com/raphgm/cloudcost-cli/issues/6).

🔗 **Pull Request:** [raphgm/cloudcost-cli#10](https://github.com/raphgm/cloudcost-cli/pull/10)

---

### Terraform Proxmox SDN

Contributed to **Terraform Proxmox SDN**, an open-source Terraform provider for managing Proxmox SDN resources, by adding validation for SNAT and host-level L3 routing configuration.

### Contributions

#### ✅ PR #63 – Validate SNAT requires host L3
- Added plan-time validation to reject `enable_snat = true` when `enable_host_l3 = false`, ensuring SNAT is only configured through the host-level L3 gateway.
- Added Terraform plan tests covering invalid SNAT and host L3 combinations, as well as valid host-managed L3 and edge-routed configurations.
- Verified the implementation with `terraform test -no-color`, with **29 tests passing and 0 failures**.
- Formatted the validation test and verified that `terraform fmt -check -recursive` passes.

🔗 **Pull Request:** [hybridops-tech/terraform-proxmox-sdn#63](https://github.com/hybridops-tech/terraform-proxmox-sdn/pull/63)

---

### Impact

- Successfully submitted **7 merged pull requests**.
- Both contributions were **reviewed, approved, and merged** by the project maintainer.
- Demonstrated proficiency with GitHub's open-source collaboration workflow, including forks, feature branches, pull requests, code reviews, and merges.

Looking forward to contributing to more open-source projects in Cloud, DevOps, Linux, and Kubernetes.

- [![PR #7](https://img.shields.io/badge/PR%20%237-Merged-success)](https://github.com/raphgm/pinpointpro/pull/7)
  [![PR #3](https://img.shields.io/badge/PR%20%233-Merged-success)](https://github.com/raphgm/pinpointpro/pull/3)
  [![PR #1039](https://img.shields.io/badge/PR%20%231039-Merged-yellow)](https://github.com/libredb/libredb-studio/pull/1039)
  [![PR #1041](https://img.shields.io/badge/PR%20%231041-Merged-yellow)](https://github.com/libredb/libredb-studio/pull/1041)
  [![PR #9](https://img.shields.io/badge/PR%20%239-Merged-orange)](https://github.com/raphgm/cloudcost-cli/pull/9)
  [![PR #10](https://img.shields.io/badge/PR%20%2310-Merged-orange)](https://github.com/raphgm/cloudcost-cli/pull/10)
  [![PR #63](https://img.shields.io/badge/PR%2363-Merged-blue)](https://github.com/hybridops-tech/terraform-proxmox-sdn/pull/63)

---

## Connect with Me

<p align="left">
  <a href="https://www.linkedin.com/in/rahimah-sulayman" target="_blank">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" height="40" alt="LinkedIn"/>
  </a>

  <a href="mailto:rahimahisah17@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" height="40" alt="Email"/>
  </a>

  <a href="https://dev.to/rahimah_dev" target="_blank">
    <img src="https://d2fltix0v2e0sb.cloudfront.net/dev-badge.svg" height="40" alt="DEV Community"/>
  </a>
</p>

## ☁️ Cloud & DevOps Stack
<p align="left">
  <img src="https://skillicons.dev/icons?i=azure,aws,gcp,kubernetes,docker,terraform,linux,bash,git,github,githubactions,powershell,python,js,vscode,ansible,prometheus,grafana,nginx,mongodb,postgres,mysql,ubuntu=7" />
</p>


## Featured Projects

### [AFROVANT](https://www.afrovant.com.ng/)

> **AI-powered community reporting platform connecting people, evidence, and local action.**

A full-stack platform designed to help communities **report, document, and track local issues** using location-aware and AI-powered capabilities.

**Tech Stack:** `React` `Vite` `JavaScript` `Tailwind CSS` `Node.js` `Express` `GPS`

**[Live Website](https://www.afrovant.com.ng/) · [GitHub](https://github.com/rahimahisah17/AFROVANT)**

---
### [Raikart](https://github.com/rahimahisah17/raikart)

> **A modern, full-stack e-commerce application built with React, Node.js, Express, and PostgreSQL.**

The project is designed as a practical learning platform for **Docker, containerisation, cloud integrations, CI/CD and Kubernetes** with features such as product browsing, authentication, shopping carts, wishlists, checkouts, payments.

**Tech Stack:** `azure` `cicd` `express` `firebase` `nodejs` `react`

**[GitHub Repository](https://github.com/rahimahisah17/raikart)**

---

### [Bloom](https://github.com/rahimahisah17/bloom)

> **A daily puzzle game combining deterministic challenges, progress tracking, and a rewarding garden experience.**

A modern puzzle app featuring **daily grids, difficulty levels, user profiles, subscriptions, streaks, share cards, and garden unlock rewards.**

**Tech Stack:** `React` `Vite` `TypeScript` `Tailwind CSS` `Firebase` `Firestore` `Cloud Functions` `Paystack`

---

### [AKS Kubernetes Lab](https://github.com/rahimahisah17/aks-kubernetes-lab)

> **A nine-part Azure Kubernetes Service (AKS) project.**

It covers **cluster provisioning, Kubernetes workloads, networking, persistent storage, autoscaling, FinOps, and Azure resource cleanup, with version-controlled manifests and practical technical write-ups.**

**Tech Stack:** `aks` `autoscaling` `containers` `kubernetes manifests` `yaml` `kubectl` `azure`

**[GitHub Repository](https://github.com/rahimahisah17/aks-kubernetes-lab)**

---

### [Cloud DevOps CI/CD Lab](https://github.com/rahimahisah17/cloud-devops-ci-cd-lab)

> **Production-inspired DevOps workflow demonstrating automated CI/CD, containerization, and modern Git practices.**

A hands-on project that follows the software delivery lifecycle from **feature development and pull requests to automated builds, Docker image creation, and publishing to GitHub Container Registry (GHCR).**

**Tech Stack:** `Git` `GitHub` `GitHub Actions` `Docker` `GHCR` `Nginx` `Linux`

**[GitHub Repository](https://github.com/rahimahisah17/cloud-devops-ci-cd-lab)**

---

### [Linux Commands Documentation](https://github.com/rahimahisah17/linux-commands)

> **Hands-on Linux command reference built for aspiring Cloud and DevOps Engineers.**

A practical documentation project covering Linux navigation, file management, text processing, and searching — with **tested commands, examples, explanations, terminal output, and real-world use cases**.

**Tech Stack:** `Linux` `Bash` `WSL` `Git` `CLI`

**[GitHub Repository](https://github.com/rahimahisah17/linux-commands)**

---

### [Simple Container Lab](https://github.com/rahimahisah17/simple-container-lab)

> **Hands-on containerization lab demonstrating how applications are packaged, built, and run with Docker.**

A practical DevOps lab covering the complete workflow from **creating a Node.js application and Dockerfile to building images, running containers, and managing the project with Git and GitHub.**

**Tech Stack:** `Docker` `Node.js` `Linux` `Git` `GitHub` `WSL`

**[GitHub Repository](https://github.com/rahimahisah17/simple-container-lab)**

---

### [Global Retail Production Infrastructure Lab](https://github.com/rahimahisah17/globalretail-prod-lab)

> **Production-style Azure infrastructure lab demonstrating cloud provisioning, networking, security, and real-world troubleshooting.**

An Azure infrastructure project built with **Azure CLI**, featuring Linux and Windows virtual machines, VNet networking, NSGs, Availability Zones, Nginx, IIS, and hands-on troubleshooting of deployment and connectivity challenges.

**Tech Stack:** `Microsoft Azure` `Azure CLI` `Linux` `Windows Server` `VNet` `NSG` `Nginx` `IIS`

**[GitHub Repository](https://github.com/rahimahisah17/globalretail-prod-lab)**

---









