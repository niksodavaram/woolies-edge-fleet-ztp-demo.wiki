Woolies Edge Fleet ZTP Demo – Architecture & CI/CD
This repository demonstrates a retail edge platform for Woolworths‑style stores, built around RHEL 9 + MicroShift, GitOps, and Zero‑Touch Provisioning (ZTP).

It is designed as a reference implementation that you can walk through in an interview or demo: from image build, through ZTP, to GitOps‑based store workload rollout, with both GitHub Actions CI and in‑cluster Tekton/ArgoCD manifests.
High‑Level Architecture
Store Edge Node

Golden Image (RHEL 9 Edge / OSTree)

Hardened base image, CIS‑aligned.

MicroShift, Greenboot, security tooling (AIDE, auditd, OpenSCAP) baked in.

Built via image metadata (image.toml) and Packer/Ansible.

Zero‑Touch Provisioning (ZTP)

PXE + Kickstart (store-default.ks) install the OSTree image.

Post‑install writes /etc/woolies/node-metadata.json (store id, tier, migration phase, region).

Greenboot gates each boot on MicroShift health.

MicroShift Cluster (on the node)

Runs store workloads (POS, observability, cold‑chain, etc.).

Uses external secrets (Vault) and GitOps to pull configuration.

GitOps & Environment Model
GitOps Flow

Platform & workloads are defined as Git manifests in this repo.

GitHub Actions validates every change (image, infra, security, ZTP logic).

ArgoCD manifests in the repo represent how GitOps would reconcile clusters in a real environment.

In a real cluster, ArgoCD and Tekton would be deployed:

Tekton for in‑cluster pipelines (image promotion, config validation).

ArgoCD as the GitOps controller (syncing clusters from this repo).

In this public demo, GitHub Actions is the active CI path. Tekton/ArgoCD YAML is shipped as platform design artefacts, not wired to a live cluster.

Repository Layout
text
woolies-edge-fleet-ztp-demo/
  00-provisioning/        # Image metadata, Kickstart, Packer/Ansible
  01-bootstrap/           # Ansible roles + Molecule tests (hardening, networking, k8s-prep)
  02-infrastructure/      # Cluster & infra manifests (install-config, agent-config, etc.)
  03-workloads/           # Store workloads (POS, cold-chain, observability, etc.)
  04-secrets-cicd/
    argo-cd/              # ArgoCD Applications / ApplicationSets (GitOps model)
    external-secrets/     # External Secrets Operator + Vault wiring
    tekton/               # Tekton tasks & pipeline manifests (reference only)
  05-migration/           # Phased Windows → MicroShift migration model (P0–P4)
  tests/
    conftest/             # OPA/Rego policy tests
    inspec/               # CIS RHEL9 + OS health profiles
    godog/                # BDD scenarios (ZTP + migration)
  .github/
    workflows/            # GitHub Actions pipelines (active CI)
CI/CD – GitHub Actions (Active)
GitHub Actions is the only CI/CD system actually executed in this demo.

Workflows

CI – Packer + Ansible + Lint

Validates image build playbooks and Packer templates.

Runs YAML/Ansible linting.

Golden Image CI – Build · Scan · Publish

Builds the RHEL 9 edge image.

Scans it for vulnerabilities.

Publishes to a registry (or simulates this in the demo).

Security — CVE scan · compliance

Runs image and dependency scanning.

Enforces minimum security baseline before merge.

04 · Infrastructure Tests
Composite infra validation pipeline that runs on every PR touching infra/ztp:

Conftest – OPA Policy Tests

Validates:

image.toml (image content, registry mirrors, hardening flags).

store-default.ks Kickstart (partitions, SELinux, audit, firewall).

Infrastructure manifests (agent configs, install configs, workloads, secrets).

Enforces things like:

No privileged/root containers.

No :latest tags.

External Secrets Operator instead of inline Kubernetes Secret data.

Molecule – Ansible role verification

Runs Molecule scenarios for:

hardening

networking

k8s-prep

Ensures bootstrap roles converge and are idempotent.

Godog – BDD (ZTP + migration)

Scenarios under tests/godog/features describe:

End‑to‑end ZTP: PXE → OSTree boot → microshift health → ACM/ArgoCD registration.

Phased migration (P1–P4) with a KubeVirt bridge for Windows POS VMs.

InSpec – CIS RHEL9 + OS Health

Controls for:

SELinux enforcing, policy, and microshift SELinux module.

Greenboot wiring and rollback gates.

Partitioning (tmp/var/home) and audit rules.

All of these are wired together so that PRs cannot be merged unless the infra tests pass, once you add them as required status checks in branch protection.

Tekton & ArgoCD (Reference Only)
The repo also includes in‑cluster CI/CD manifests for the target OpenShift environment:

Tekton (reference manifests)

Located under 04-secrets-cicd/tekton/:

tasks/

conftest-task.yaml – OPA policy tests from inside the cluster.

molecule-task.yaml – Molecule runs for bootstrap roles.

godog-task.yaml – BDD tests.

inspec-task.yaml – InSpec checks.

argocd-task.yaml – ArgoCD manifest validation / dry‑run.

pipeline.yaml

Orchestrates the above tasks in sequence as a single platform pipeline.

event-listener.yaml (optional)

Example of how a GitHub webhook could trigger Tekton in a real cluster.

In this public demo, these files are not applied to a real cluster. They are provided to show how the design would be implemented with OpenShift Pipelines in production.

ArgoCD (reference manifests)

Located under 04-secrets-cicd/argo-cd/:

ArgoCD Applications and ApplicationSets for:

Platform stack (MicroShift addons, ESO, monitoring).

Store workloads, using store labels and migration phase as selectors.

Per‑store overlays driven by labels (tier, region, migration phase).

Again, in this repo ArgoCD manifests are design artefacts only. In a real environment, ArgoCD would watch this repo and sync clusters automatically.

Migration Model (Windows → MicroShift)
The migration design is captured in:

image.toml annotations (e.g. woolies.migration.current_phase)

/etc/woolies/node-metadata.json

Godog BDD features in tests/godog/features/migration.feature

Key ideas:

P1: Windows VM (via KubeVirt bridge) + MicroShift POS workloads run in parallel.

P2/P3: 48‑hour “clean trading” windows required before cut‑over, gates enforced via labels/annotations and ArgoCD waves.

Rollback: Greenboot + OSTree allow rollback to the previous deployment if MicroShift health checks fail.

This gives you a strong narrative for how legacy POS workloads can be migrated without downtime, using GitOps and A/B rollback.

How to Use This Repo (Demo Flow)
Open the Actions tab

Show the workflows:

CI – Packer + Ansible + Lint

Golden Image CI

Security — CVE scan

04 · Infrastructure Tests

Run a workflow manually

Because each one has workflow_dispatch, you can click Run workflow to demonstrate CI.

Walk through tests/

Explain how Conftest, Molecule, Godog, and InSpec combine to give confidence in:

Image build

ZTP

Platform bootstrap

Store workloads

Migration safety

Point at Tekton & ArgoCD directories

Explain that in a real OpenShift cluster, these manifests would be applied, with GitHub webhooks triggering Tekton and ArgoCD doing continuous GitOps reconciliation.

Summary
GitHub Actions: active CI for this public demo repo.

Tekton + ArgoCD: fully modelled, not executed here, representing the intended production platform.

ZTP + MicroShift: modelled end‑to‑end, from image build to store workloads and phased migration.