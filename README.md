# action-docker

This repository demonstrates automated Docker image building and publishing to Docker Hub using GitHub Actions.

## Overview

The project contains multiple containerized services related to Kubernetes authentication and authorization, with automated CI/CD pipelines that build and push Docker images on every push to the `main` branch.

## What This Project Does

### GitHub Actions Automation

A GitHub Actions workflow (`.github/workflows/docker-image.yml`) automatically:

1. **Triggers on code push** to the `main` branch
2. **Sets up Docker Buildx** for multi-platform builds
3. **Authenticates with Docker Hub** using encrypted credentials
4. **Caches Docker layers** to optimize build times
5. **Builds and pushes 7 Docker images** to Docker Hub:
   - `dind` - Docker-in-Docker environment with additional commands
   - `authn-webhook` - Kubernetes authentication webhook service
   - `authz-webhook` - Kubernetes authorization webhook service
   - `directpv-discover` - DirectPV discovery tool
   - `serp-api-python` - Python SERP API service image
   - `serp-api-go` - Go SERP API service image
   - `mcp-scraper` - MCP scraper service image

### Project Components

- **authn-webhook**: A simple HTTP server implementing Kubernetes token-based authentication webhook for the kube-apiserver
- **authz-webhook**: A simple HTTP server implementing Kubernetes authorization webhook for the kube-apiserver
- **dind**: Docker-in-Docker container with extended functionality
- **kubectl-directpv**: DirectPV discovery service for Kubernetes persistent volumes
- **serp-api**: Python-based SERP API service
- **serp-api/go-serp**: Go-based SERP API service
- **mcp-scraper**: MCP scraper service

## How It Works

When you push to `main`:
1. GitHub Actions automatically triggers the workflow
2. Docker images are built using the Dockerfile in each service directory
3. Images are tagged with either fixed versions or `latest`, depending on the service
4. All images are pushed to Docker Hub at `victorbecerra/[service-name]`
5. Build layers are cached to speed up subsequent builds

## Weekly Kube CVE Trends

This section is updated weekly by a GitHub Actions workflow that pulls the latest Kubernetes vulnerability results and writes a short report into the README.

<!-- KUBE_CVEs_START -->
Last updated: 2026-11-30 (UTC)

- [Kubernetes CVEs: KEV Listings & Public Exploits - CVE Radar](https://cve.socradar.io/vendors/kubernetes) — Kubernetes: 110 CVEs in the CVE catalog, 4 critical, 0 on the CISA KEV catalog and 24 with a public exploit. Monthly history, top products and weakness ...
- [Kubernetes Security, K8s Vulnerability ...](https://www.youtube.com/watch?v=SphkLePChSU) — This Kubernetes Security webinar is designed for security professionals, network administrators, CIOs, CTOs, and CISOs.
- [Echo: k8s.io/kubernetes: security update to 1.29.13](https://www.tenable.com/plugins/cloud-security/457993) — Vulnerability Information ; Exploit Available: true ; Exploit Ease: Exploits are available ; Patch Publication Date: 11/24/2025 ; Vulnerability ...
- [Understanding Current Threats to Kubernetes Environments](https://daily.dev/posts/understanding-current-threats-to-kubernetes-environments-fxdltzw1h) — Unit 42 researchers document a 282% increase in Kubernetes-related threat actor operations over the past year, with the IT sector accounting ...
- [Kubernetes Security in 2025: A Deep Dive into the ... - Kubezilla](https://kubezilla.io/kubernetes-security-in-2025-a-deep-dive-into-the-industrys-most-critical-challenge/) — Kubernetes clusters are not secure by default. This single fact explains why misconfigurations account for 45% of security incidents. The sheer ...
- [NVD Vulnerability Search - NVD - Search and Statistics](https://nvd.nist.gov/vuln/search?resultType=records&cpeFilterMode=cpe&cpeName=cpe:2.3:a:kubernetes:kubernetes:1.19.0:alpha0:*:*:*:*:*:*) — NVD Vulnerability Search ; CVE-2023-2431, Jun 16, 2023, Kubernetes, A security issue was discovered in Kubelet that allows pods to bypass the seccomp profile ..
- [Known Vulnerabilities (CVE) in alpine/kubectl:1.34.2](https://sliplane.io/tools/cve/alpine/kubectl:1.34.2) — Docker image scan results for alpine/kubectl:1.34.2. See all known vulnerabilities found by our Docker image vulnerability scanner.
- [k0s patches container escape vulnerability](https://www.mirantis.com/blog/k0s-patches-container-escape-vulnerability/) — k0s today patched a container escape vulnerability in runc (CVE-2024-21626) that allows hackers to compromise the host filesystem and cause ...
- [Latest Announcements topics](https://discuss.kubernetes.io/c/announcements/5) — Announcements ; \[Security Advisory\] CVE-2026-3864: CSI Driver for NFS path traversal via subDir may delete unintended directories on the NFS server.
<!-- KUBE_CVEs_END -->

## Learning Context

Original components were based on exercises from "Programming with Kubernetes" (educative.io) and demonstrate webhook implementations for Kubernetes API server authentication and authorization flows, extended for additional OSS tools that I worked with/or experimented.
