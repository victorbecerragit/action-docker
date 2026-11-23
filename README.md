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
Last updated: 2026-11-23 (UTC)

- [Official CVE Feed](https://kubernetes.io/docs/reference/issues-security/official-cve-feed/) — This is a community maintained list of official CVEs announced by the Kubernetes Security Response Committee. CVE-2020-8557 Node disk DOS
- [Kubernetes CVEs and Security Vulnerabilities - OpenCVE](https://app.opencve.io/cve/?vendor=kubernetes) — Explore the latest vulnerabilities and security issues of Kubernetes in the CVE database. High (CVSS 3.1) Updated Nov 12, 2026 View CVE
- [Kubernetes Security Vulnerabilities | Top Risks](https://www.google.com/goto?url=CAESfAHEIkXXtjGiz1MeQMU6Jrc6ibNV8hDItiSEkIQ32rihGdo9Iq_4ibOoPsmtuTOLgTKGRsaKdC-vSljaTHyNJcaZvNVy3vQZuipn8fUxzYA-mSKSASx0et_OxhZRD16T6MHcFvHW6_slfDrWuxebdxUyFQS_Ke48LEmu6Mg) — Learn the most critical Kubernetes security vulnerabilities, common misconfigurations, and why clusters are often exposed by default.
- [The Most Common Kubernetes Security Issues and ...](https://www.google.com/goto?url=CAESjAEBxCJF182yJ96XpriSUvVaKrrZiJb4eNBIz-hnS-VfZOKFu84XSytxiKG4ydbDsNzc1Re4FniloBnqKCw8baRMhHLY-GYoH7YuDXAex6lHyLNiqMdbIRA6H8V4RLO2BD9Ux1yTCOaSGeH34G9Eo9p71nMSViRWrS2l4HGjeAoR3XISe2f9VIa163dbHQ) — The Top 7 Kubernetes security threats · 1. Vulnerable container images · 2. Kubernetes API vulnerabilities · 3. Cluster misconfiguration · 4.
- [CVE Kubernetes Vulnerability Database - ARMO Platform](https://www.google.com/goto?url=CAESbwHEIkXXl858_V3SieJ70MJc6KlYqjKCAIScARWiK6-zFIs3reI-ptW67ID0aGERW4JyxSKa2KdMvl3esSTxvx99uiqcHS3bjtbcV83v7AY5XBJil0Bn5UJj4_OlC3BLryqvGVb0ZE0dx6Xp8gMx7A) — 3 new NGINX ingress controller vulnerabilities CVE-2023-5043, CVE-2023-5044 and CVE-2022-4886 Oct 27, 2023 - Three security issues were reported by the ...
- [Unpatchable Vulnerabilities of Kubernetes: CVE-2020-8554](https://www.google.com/goto?url=CAESngEBxCJF1xiHl0Zjg3emgbYE_qziMDCec7_-U3BXVNAFiBNr6RGDrw2WZhsVkj5gz8DAv6x_GUEyUWyFUZvtSNvRQRvFwEAF8VDD4DcV9dZHMeDYMMbbdZKNd1s7Jo45kFk7qzqeXr1193fHWxUeHkRxwMt_hbVABv9zStV44WJscT-1Rqp3p40jCe_9S90hAdlMI6wZrLUc5FYoRCTkZQ) — The first of our unpatchable four vulnerabilities is CVE-2020-8554, Traffic hijacking with CVE-2020-8554
- [The Top 5 Kubernetes CVEs of 2024: Have You Patched ...](https://www.google.com/goto?url=CAESpQEBxCJF19zknlpRujx7ElGGSB93Qjf5ZuA8LzG_QyFgFnnrOIgIQLMX6MNFHBd9G_vfhwKV7sQ07beCULFZihH_L2ggwCbGRIHzOCOCP0jwmFWevmhTC_P-XhN0Rxi_hSbnvKBr-5oFMPQ8DmuD0CKgQmr7CSNMW60R41Ij1tMKeaaTtx8jklSby1w4bOEWRV_33pjSUoJO8qH_BpGqWhk1xvbz15U) — First disclosed on March 29, 2024, CVE-2024-3094 was last modified on November 21, 2024 and reported by Red Hat, Inc. The base score for this ...
- [Latest Kubernetes Vulnerabilities](https://www.google.com/goto?url=CAESZgHEIkXXIBu3Sf0l_XIx7BiMsutK_6ZR07R1tJSa89i0ERrUZvO1wgzKsKnbq9oogyM65iieHrRS0FPwEFlrytfXQSyPohvwjmqMI3hM8MsIUz5dHax4X6Cp0cYw5thfc66FN4daTA) — Track the latest Kubernetes vulnerabilities and their associated exploits, patches, CVSS and EPSS scores, proof of concept, links to malware, threat actors, ...
- [Top 10 Kubernetes Security Issues](https://www.google.com/goto?url=CAESlQEBxCJF1zrPZHPPrrEiOOWx7vUHA8gKC5wDZHycxfHXweVrEeBeDdpFrDInYeioru1OhmFPno_Ch-cNAU1mQjawSKqLJ_3v6yv7zk9fZi1cvvYeS13ZqDnMpOO9sBBUAo4fULoAWli9NiwcaSGZ_wFQlyIny8TAcsKTFOWvGrdd2LCbYcO7SFyvXSEc3DMaNBFuJmzK4w) — #1. Unauthorized Access and Privilege Escalation · #2. Insecure API Server Configuration · #3. Vulnerable Container Images · #4. Network Policy ...
<!-- KUBE_CVEs_END -->

## Learning Context

Original components were based on exercises from "Programming with Kubernetes" (educative.io) and demonstrate webhook implementations for Kubernetes API server authentication and authorization flows, extended for additional OSS tools that I worked with/or experimented.
