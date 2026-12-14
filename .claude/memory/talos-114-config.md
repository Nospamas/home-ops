---
name: talos-114-config
description: Talos 1.14 multi-doc config under topf: why machine.kubelet stays v1alpha1, which generated docs are deleted, and parity choices
metadata:
  type: project
---

Patches were migrated to the 1.14 multi-doc format on 2026-12-13. topf generates config with the contract of the node's **running** version (`render --online`/`apply`), otherwise with `talosVersion` from topf.yaml. The 1.14 contract adds generated default docs that the patches must neutralise.

**`machine.kubelet` deliberately stays v1alpha1** (`all/11-machine-kubelet.yaml.tpl`), and the generated `KubeletConfig` is deleted. The reason: a `KubeletConfig` doc takes precedence and its `ExtraMounts()` returns nil. 1.14 kubelet only auto-mounts `/var/mnt` **ro,rslave**, so the openebs-hostpath local PVs under `/var/mnt/host-nvme` (the CNPG postgres instances) would be bind-mounted read-only. Because v1alpha1 is used, the kubelet image must be set explicitly from `.KubernetesVersion`.

Generated docs that are deleted or overridden:
- `KubeFlannelCNIConfig`: deleted (Cilium is the CNI).
- `KubeProxyConfig` / `KubeCoreDNSConfig`: `enabled: false`.
- `SecurityProfileConfig`: `workloadIsolation: false` (upgraded nodes default to off; untested with Longhorn's iSCSI).
- `FilesystemTrimConfig`: deleted (upgraded nodes don't have it; weekly fstrim on the hang-prone FireCuda NVMe is a separate decision).
- `KubeNodeConfig`: the control-plane taint and the exclude-from-external-load-balancers label are deleted.
- `KubeAuthenticationConfig`: keep the generated default (anonymous allowed only on `/livez|/readyz|/healthz`). 1.14 adds httpGet startup/liveness/readiness probes to the kube-apiserver static pod; disabling anonymous makes them 401, so the apiserver is killed every ~4 min and the node never reports ready (hit on ctrl-01, 2026-12-14).

**Known gap:** with `UnattendedInstallConfig` there is no `machine.install`, and the installer reads `GrubUseUKICmdline()` as false. This only affects work-01 (GRUB/nocloud) on upgrades after the migrated config is applied.

**Verify offline:** copy `talos/` to a scratch dir, replace `secrets.sops.yaml` with plaintext output from `talosctl gen secrets`, then run `topf render` and `talosctl validate --mode metal`. With the real patches at the 1.13 contract this reproduced the live configs exactly, apart from secrets.
