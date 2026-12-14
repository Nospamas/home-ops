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

**work-01 GRUB cmdline (not a gap):** losing `machine.install.grubUseUKICmdline` is harmless. The v1.14.8 installer forces UKI cmdline when an `UnattendedInstallConfig` doc exists, or when `machine.install` is absent (`cmd/installer/cmd/installer/install.go:87-97`). GRUB then takes the cmdline embedded in the installer UKI: nocloud defaults plus the schematic's `extraKernelArgs` (`bootloader/grub/install.go:275`). `machine.install` cannot be added back: a config with both is rejected (`config/types/runtime/unattended_install.go:190`). So **work-01 kernel args go in `talos/schematics/work-01.yaml` only.** Tuppr uses a per-node installer (`nocloud-installer/<work-01 schematic>`), so the schematic is what applies.

Live cmdline on 1.14.8 (2026-12-13): `talos.platform=nocloud console=tty1 console=ttyS0 net.ifnames=0 slab_nomerge pti=on consoleblank=0 printk.devkmsg=on selinux=1 module.sig_enforce=1 proc_mem.force_override=never`, which is already the UKI cmdline. Note `net.ifnames=0` comes from the nocloud platform defaults.

Pre-upgrade check: the logic runs in the *target* installer, so before bumping past 1.14.x, confirm it still exists there:
`curl -fsSL https://raw.githubusercontent.com/siderolabs/talos/<tag>/cmd/installer/cmd/installer/install.go | grep -n -A6 'UnattendedInstallConfig() != nil'` should still set `grubUseUKICmdline = true`. After the upgrade, `talosctl -n 192.168.0.4 read /proc/cmdline` should be unchanged apart from intended schematic edits.

**Verify offline:** copy `talos/` to a scratch dir, replace `secrets.sops.yaml` with plaintext output from `talosctl gen secrets`, then run `topf render` and `talosctl validate --mode metal`. With the real patches at the 1.13 contract this reproduced the live configs exactly, apart from secrets.
