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
Last updated: 2026-12-07 (UTC)

- [Official CVE Feed](https://kubernetes.io/docs/reference/issues-security/official-cve-feed/) — This is a community maintained list of official CVEs announced by the Kubernetes Security Response Committee. CVE-2020-8557 Node disk DOS
- [Kubernetes CVEs and Security Vulnerabilities - OpenCVE](https://app.opencve.io/cve/?vendor=kubernetes) — Explore the latest vulnerabilities and security issues of Kubernetes in the CVE database. CVE-2024-5154 Cri-o: malicious container can create symlink on host A
- [Latest Kubernetes Vulnerabilities](https://feedly.com/cve/vendors/kubernetes) — Track the latest Kubernetes vulnerabilities and their associated exploits, patches, CVSS and EPSS scores, proof of concept, links to malware, threat actors, ...
- [Kubernetes CVE Wave: 5 New Flaws Hit AKS in 2026](https://shattered.io/kubernetes-aks-cve-wave-2026/) — Five new Kubernetes and Azure Kubernetes Service vulnerabilities surfaced between April and August 2026, and the most severe one carries a CVSS ...
- [CVE Kubernetes Vulnerability Database - ARMO Platform](https://www.armosec.io/cve-vulnerability-database/) — 3 new NGINX ingress controller vulnerabilities CVE-2023-5043, CVE-2023-5044 and CVE-2022-4886 Oct 27, 2023 - Three security issues were reported by the ...
- [NVD - Search and Statistics - NIST](https://nvd.nist.gov/vuln/search?keyword=kubernetes&resultType=records) — CVE-2026-94197 Oct 14, 2026 F5 Networks An authentication and authorization bypass vulnerability exists in F5 NGINX Kubernetes Ingress Controller (NIC) A flaw .
- [Kubernetes — Latest News, Reports & Analysis](https://thehackernews.com/search/label/Kubernetes) — The vulnerabilities are listed below - CVE-2026-63688 (CVSS score: 10.0) - A missing authentication for critical function vulnerability in the csm- ...
- [Kubernetes Security 2026: CVEs & Hardening](https://www.thnkbig.com/resources/kubernetes-security/) — Current Kubernetes CVEs, hardening checklists, and zero-trust patterns from architectures we ship for FedRAMP, PCI-DSS, and SOC 2. Updated 2026.
- [Experience: Found and reported a Vulnerability in a ...](https://www.reddit.com/r/devsecops/comments/1wjunub/experience_found_and_reported_a_vulnerability_in/) — Experience: Found and reported a Vulnerability in a managed Kubernetes offering · Help - Kubernetes rolling updates · Vulnerability Scanning ...
<!-- KUBE_CVEs_END -->

## Learning Context

Original components were based on exercises from "Programming with Kubernetes" (educative.io) and demonstrate webhook implementations for Kubernetes API server authentication and authorization flows, extended for additional OSS tools that I worked with/or experimented.
