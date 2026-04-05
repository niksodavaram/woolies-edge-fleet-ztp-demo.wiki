Summary of the Repository 

Scaffold an end-to-end zero-touch provisioning and GitOps pipeline for migrating Woolworths edge store hardware from Windows/VMware to RHEL 9 and OpenShift SNO, including golden image build, bootstrap automation, cluster install manifests, workloads, and secrets management.

Enhancements:

Define a TOML-based RHEL Image Builder manifest to capture OS customizations, migration phase metadata, and image provenance for the golden image.
Introduce Packer configuration, kickstart file, and hardening/sysprep scripts to build a CIS-compliant RHEL 9 golden image for Dell DTCP edge nodes.
Add Ansible bootstrap inventory, global variables, and roles for security hardening, Kubernetes preparation, networking, and telemetry across the fleet.
Provide OpenShift SNO base install and agent configuration plus store-specific kustomize overlays to standardize single-node cluster deployment per store.
Add MachineConfig resources to enforce store-specific kernel, container runtime, and node identity settings on SNO nodes.
Define Kubernetes manifests for core workloads including Scan Assist AI, legacy Windows checkout via KubeVirt, and Dynatrace observability with GPU overlays where applicable.
Configure Argo CD app-of-apps root and per-store child Applications to drive GitOps-based rollout of workloads to each store cluster.
Introduce External Secrets Operator and Vault policies to centralize and securely inject cluster and observability secrets from HashiCorp Vault into store clusters.
Build:

Add Packer variable files and output configuration for production golden image builds.
Documentation:

Add high-level architecture, technology stack, quick start, repository layout, and security/compliance documentation for the edge fleet ZTP solution.
Introduce a detailed phased migration runbook describing activities and criteria from foundation through decommission across all stores.

