# Changelog

## Table of Contents

- [Changelog](#changelog)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [1. Inception - From Script to Django (March - June 2020)](#1-inception---from-script-to-django-march---june-2020)
  - [2. Restructure & ORM Migration (February - April 2021)](#2-restructure--orm-migration-february---april-2021)
  - [3. Docker & the First CI/CD (June - September 2021)](#3-docker--the-first-cicd-june---september-2021)
  - [4. Kubernetes & Security Hardening (October - December 2021)](#4-kubernetes--security-hardening-october---december-2021)
  - [5. Tekton CI/CD (May - October 2022)](#5-tekton-cicd-may---october-2022)
  - [6. Full ORM Conversion & Pipelines-as-Code (November 2022 - October 2023)](#6-full-orm-conversion--pipelines-as-code-november-2022---october-2023)
  - [7. Knative & Dependency Automation (November - December 2023)](#7-knative--dependency-automation-november---december-2023)
  - [8. GitOps & PostgreSQL (February - December 2024)](#8-gitops--postgresql-february---december-2024)
  - [9. SNO, Vault Removal & Storage Evolution (March - September 2025)](#9-sno-vault-removal--storage-evolution-march---september-2025)
  - [10. Renovate & UX Overhaul (December 2025 - February 2026)](#10-renovate--ux-overhaul-december-2025---february-2026)
  - [11. CNPG & Gateway API (March - October 2026)](#11-cnpg--gateway-api-march---october-2026)

## Overview

This document traces the evolution of Analytics for Spotify: from a
single-user script that pulled playlist tracks into a database, to a
multi-user, self-hosted Django application with real-time monitoring,
historical import, Chart.js analytics, and a distributed worker
architecture deployed on Kubernetes. Changes are grouped into thematic
eras at month-level granularity; routine dependency bumps are omitted
unless the bump itself was a milestone.

## 1. Inception - From Script to Django (March - June 2020)

The project began as a script-based tool for tracking Spotify listening
history, then pivoted to a proper web application within weeks.

- **March 2020**: Initial commit - pull all songs from playlists into a database, hourly graphs, local files support, and a threaded checker for unplayable playlist songs.
- **April 2020**: **Django** inception, replacing the script architecture - web-based login, multi-user support, userID hashing with salt, and encryption for stored user caches.
- **May - June 2020**: Configuration polish, production testing tweaks, and the first sample images.
- **Key Tech:** Python, Django, SQLite, Chart.js frontend.

## 2. Restructure & ORM Migration (February - April 2021)

A cleanup era: the project was renamed, reorganized, and migrated off
raw SQL onto the Django ORM.

- **February - March 2021**: **Project rename** (SpotifyAnalytics → Analytics for Spotify), folder restructure (`web` → `webFrontend`, song monitoring service split into its own folder), and an encryption code purge.
- **April 2021**: **Transition from raw SQL to Django models**, with an initial Django model set, foreign-key cleanup, and a song ID updater thread for Spotify's server-side ID changes.
- **April 2021**: **GitHub Actions** introduced, plus Coveralls code coverage with split production/develop badges.
- **Key Tech:** Django ORM, GitHub Actions, Coveralls.

## 3. Docker & the First CI/CD (June - September 2021)

Containerization and continuous integration arrived, alongside the
worker architecture that still defines the app's scaling model.

- **June 2021**: **Docker** setup with **GitLab CE CI/CD**, external database support, and per-branch image tags.
- **July - August 2021**: **Worker database** and worker ID tracker - workers can be created and killed, displayed per user, and prevented from double-booking the same user; **keep alive** support added.
- **August 2021**: Database optimization for above-the-fold queries and playlist song inserts, with logging for failed inserts.
- **September 2021**: Content filtering - podcasts and ads ignored in tracking; timezone bugfixes for the daily/hourly charts.
- **Key Tech:** Docker, GitLab CI/CD, worker threads.

## 4. Kubernetes & Security Hardening (October - December 2021)

Deployment moved to Kubernetes, and the security posture was hardened
across the stack.

- **October 2021**: **Kubernetes configs** added, alongside secret detection and SAST scanning in the pipeline.
- **November 2021**: Hardening - **prevent running as root**, **read-only root filesystem**, liveness probes, configmap → secret migration, and removal of `django.contrib.auth`/`messages` in favor of purpose-built auth.
- **December 2021**: **CSRF support** (cookies, origins), GitLab IaC scanner with a hybrid scanning mode, JavaScript linting, and test coverage moved from Nose to Coverage.
- **Key Tech:** Kubernetes, GitLab SAST/IaC, CSRF protection.

## 5. Tekton CI/CD (May - October 2022)

CI/CD migrated from GitLab to **Tekton** with Pipelines-as-Code-style
webhook triggers, and the codebase got its first real documentation.

- **May 2022**: **Tekton CI/CD inception** - git webhook triggers, deployment pipelines, Vault configuration, and a switch to cluster tasks with namespace resource quotas.
- **June - July 2022**: Workers fully converted from SQL to ORM; deployment branch definitions and auth-redirect fixes; base image moved to Python 3.10 (Debian Sid); Apache2 rootless regression rolled back.
- **October 2022**: **Code documentation** pass across setup.py, the Spotify backend, and the monitoring backend; Tekton route and build speed tweaks.
- **Key Tech:** Tekton, Vault, Kubernetes.

## 6. Full ORM Conversion & Pipelines-as-Code (November 2022 - October 2023)

The migration away from raw SQL, started with the initial model set in
2021, was completed: the remaining code paths moved onto the Django
ORM, and CI/CD moved onto Pipelines-as-Code, the pipeline model the
project still runs today.

- **November 2022**: Code documentation continued across the views and credentials modules.
- **December 2022**: **MariaDB 10.6 → 10.10** upgrade, SQL query parameter hardening, Kubernetes **startup probes**, **Tekton privilege reduction**, and container image/Containerfile cleanup.
- **January 2023**: SSL support and Tekton command updates.
- **March - April 2023**: **Full ORM conversion** - listening history, playlist songs, credentials, views, and the maintenance scripts moved off raw SQL onto the Django ORM, including a native replacement for MySQL `GROUP_CONCAT`; playlist-songs bulk import, query optimization, and a **Python 3.11** venv.
- **September - October 2023**: **Pipelines-as-Code** adoption - application pipeline and base image on Tekton, settled by the git-auth workspace fix.
- **Key Tech:** Django ORM, MariaDB, Pipelines-as-Code, Tekton.

## 7. Knative & Dependency Automation (November - December 2023)

The app explored serverless deployment and started automating its
dependency hygiene.

- **November 2023**: **Knative** manifests created for serverless deployment; PR pipeline added; **Dependabot** configured; CodeQL workflow updated.
- **December 2023**: Cache testing and listening-history data tuning (playlist songs data adjustments).
- **Key Tech:** Knative, Dependabot, CodeQL.

## 8. GitOps & PostgreSQL (February - December 2024)

Deployment became fully GitOps-driven, and the database moved to
PostgreSQL.

- **February 2024**: **ArgoCD** adoption and a switch to the **External Secrets Operator**; Pipelines-as-Code pipeline updates and buildah base image work.
- **April - November 2024**: **Workload Identity Federation** registry push tokens, Pi-hole DNS integration, ArgoCD notifications, and Knative queue-proxy fixes.
- **December 2024**: **PostgreSQL** switch from the previous database; **Clair** image scanning inception; Quay short-lived auth; Chart.js line-tension smoothing; keep-alive thread error handling.
- **Key Tech:** ArgoCD, External Secrets Operator, PostgreSQL, Clair, Quay.

## 9. SNO, Vault Removal & Storage Evolution (March - September 2025)

The deployment adapted to the homelab's shift to single-node and edge
topologies, and secrets moved out of the pipeline.

- **March 2025**: **SNO (Single Node OpenShift) support**; **Vault dependency removed from the pipeline**.
- **April - May 2025**: CI namespace separation and network policies; KFCA-based deploy auth switched to the **short-lived token API**.
- **August - September 2025**: Postgres/MinIO **backup target switches**, MinIO UNAS gateway for OKD, and the Postgres microshift switch with storage updates.
- **Key Tech:** Single Node OpenShift, MinIO, short-lived tokens.

## 10. Renovate & UX Overhaul (December 2025 - February 2026)

Dependency management was consolidated under Renovate, and the
frontend got its largest feature push to date.

- **December 2025**: **Renovate configured** - dependency waves (including a major Django upgrade) replaced ad-hoc Dependabot bumps.
- **February 2026**: **Dashboard home page** with global aggregated stats, **night mode** (light/dark/auto with persistence), **historical data upload support**, multi-stage base image, and a **docs site inception** (API, architecture, references).
- **February 2026**: Robustness fixes - graceful handling of non-whitelisted users, cross-origin check, user-deletion confirm box, and load-time optimization.
- **Key Tech:** Renovate, Chart.js, multi-stage builds.

## 11. CNPG & Gateway API (March - October 2026)

The database platform converged on CloudNativePG, and ingress migrated
to the Kubernetes Gateway API.

- **March - May 2026**: **CloudNativePG conversion** with HA fixes; **Knative dropped** for the internal deployment.
- **August - October 2026**: Postgres tuning - `wal_keep_size` increases and an 8Gi WAL storage PVC resize.
- **October 2026**: **Gateway API migration** - per-app ListenerSets and Certificates, listener-set-only HTTPRoutes, and a dedicated external namespace with gateway tenancy.
- **October 2026**: **DB/token resilience** for worker loops and the thread registry; refresh-token crash fix making artist linking resilient to revoked tokens.
- **Key Tech:** CloudNativePG, Gateway API, ListenerSets.
