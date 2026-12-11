# Implementation Plan — bootc (image mode) support for `edpm_accel_drivers`

Target audience of this section: human readers and AI agents during teh feature design iterations

| | |
|---|---|
| **Component** | Ansible role `edpm_accel_drivers` (`OpenstackDataPlaneService: accel-drivers`) |
| **Status** | Container-first implementation and denylist-aware boot-policy checks are present (D21, B7). Remote execution and runtime/hardware qualification remain pending. See §10 for scope and deviations. |
| **Created** | 2026-11-19 (rev. 6 — **the role owns the injector**: `driver_supply: container-injected` now means `edpm_accel_drivers` configures a node-local EDPM service that starts a digest-pinned privileged driver container on every boot, and the certified artifact becomes a *pair* of digests (D19, D20). Rev. 5 had only *recognized* the route; rev. 4 the image family and the certification contract; rev. 3 the release-artifact supply model.) |
| **Updated** | 2026-12-07 (rev. 7 — `denylist_modules` declares intentional module suppression; per-NodeSet kernel arguments replace mandatory blacklist files, and a booted-host policy check against the selected injector before loading is proposed but not yet implemented, D21.) |
| **Scope premise** | Accelerator drivers on bootc are a **supported combination on RHEL 10**, at parity with RHEL 9 package mode. RHEL 10 supplies the NVIDIA driver; the **release image build** bakes static drivers matched to the kernel of the bootc base image the release pins. On bootc the role never installs — it validates that the image does. The artifact this produces is a **family of vendor-specific hardened images**, not one universal image (§4 D17); AMD supply is undetermined (§9). |
| **Design axis** | Everything reduces to one contract: the **common-denominator image contract** (§1.2.1) — target-independent image content that any GPU consumption model needs, and therefore the single spec that every member of the image family satisfies and that the role validates. The family is indexed by **(vendor, driver profile)**; **passthrough mode is never an image axis** (D14, D17). CNV/KubeVirt/DRA appear in §1.2 as **technical background only**. |

---

## 1. Context

`edpm_accel_drivers` installs NVIDIA/AMD GPU drivers at deployment time by mutating the
running host: `dnf install`, `grubby`, `dracut`, `grub2-mkconfig`, optional DKMS builds or
NVIDIA `.run` installers. On bootc/image-mode hosts this is impossible, and the role
therefore hard-fails on bootc.

The consequence for the product is that GPU / vGPU compute nodes cannot use the bootc
image model at all, and on RHEL 10 the bootc image model is the strategic deployment path.
Any bootc NodeSet that lists the `accel-drivers` service fails its
`OpenStackDataPlaneDeployment` at the first task of the playbook.

### Immutable OS image mode

On bootc the host is a container image:

* `/usr` is a read-only image layer — no runtime layering (bootc has no
  `rpm-ostree install` equivalent), no `depmod` writes, no DKMS output path;
* `/etc` and `/var` are writable and merge over the image baseline;
* `/boot` is effectively immutable (even kargs need the `unshare -m` remount trick used in
  `roles/edpm_kernel/tasks/kernelargs.yml`);
* kernel, initramfs and kmods are image artifacts, replaced wholesale by `bootc switch` / `bootc upgrade`.

### RHEL 10 driver supply

The driver/kernel pairing is a release-artifact property. Three facts define the supply model:

1. **RHEL 10 supplies the accelerator drivers.** NVIDIA support is a Red Hat deliverable on
   RHEL 10: `rhel-drivers` (§1.1, KCS 7134876) installs signed, prebuilt kernel modules from
   the Extensions/Supplementary channels for the kernel it is run against. The driver is
   therefore not a customer-authored artifact, and DKMS is not part of the supported path
   (§4 D2).
2. **The kernel is bound to the release, so the pairing is deterministic.** A RHOSO release
   maps to one bootc base image (`rhel10/rhel-bootc:<x.y>`), which pins the kernel release
   `k(R)` (not on z-stream, just that release). The image build installs the Red Hat driver
   set for that kernel and ships `/usr/lib/modules/k(R)/` complete. Nothing is selected,
   compiled or matched at deploy time (§4 D4, D16).
3. **What RHOSO does not do is install at runtime.** The `accel_drivers` role's install logic
   exists for mutable hosts and for site-supplied artifacts. On bootc that entire path is
   replaced by validation - proving the running node is that image (§4 D1, D16), because the
   image already carries the result.

Two residual gaps are stated rather than papered over:

* **AMD.** RHEL 10's supported packaging route for the `amdgpu` kmod is not settled for this
  plan's purpose, and ROCm is a separate user-space install in every documented path (§1.1).
  AMD bootc nodes are therefore *validated but make no supply claim* until that is decided
  (§9).
* **vGPU.** The vGPU host driver (AIE/GRID vGPU Manager) is a vendor entitlement, not a RHEL
  channel deliverable, so that flavor's image content remains a vendor-supplied build input
  (§4 D13, D16). It is the one place where the image supplier (not Red Hat) sources the kmod.

### A supply model requires more than one OS image

The supply model above fixes who pairs the kernel with the kmod and when (build time §4 D16).
It does not define how many images a release produces. An ideal scenario — one universal bootc
image carrying every accelerator stack, deciding at runtime what the node is — is
technically reachable (§4 D14 separates runtime/boot policy from image content) but provides
a poor design:

| Pros | Cons |
|---|---|
| every consumption model needs the same denominator (§1.2.1) | the denominator is *per vendor*: NVIDIA datacenter, NVIDIA vGPU host and AMD are different kmods, different userlands (`nvidia-smi`/NVML vs ROCm) and different suppliers (§4 D13, D16) |
| runtime state covers the passthrough differences | carrying every vendor stack puts every vendor's kmod, userland and firmware in the blast radius of every node — CVE/errata tracking, image size, initramfs cost, boot time — for nodes that use exactly one |
| fewer artifacts to build and qualify | one image makes per-SKU qualification undecidable: a driver bump for one SKU re-qualifies (or invalidates) all of them, and a support case cannot name which combination was actually tested |
| simpler for the operator | the vGPU host driver is a customer entitlement, so it cannot be part of a universally published artifact; and a multi-gigabyte appliance is the opposite of a "hardened" image |
| RHOSO already ships exactly one | RHEL AI ships a family of per-vendor and per-platform bootc images (§1.1) |

So the design target is a **family of vendor-specific hardened images** — one per vendor and
driver profile, built from one shared pipeline and qualified individually (§4 D17) — plus a
certification contract under which a customer, partner or OEM can build and certify their own
image instead of waiting for a release artifact (§4 D18). "Vendor" is an image axis;
passthrough mode is still not (§4 D14): a single NVIDIA datacenter image serves compute, MIG,
SR-IOV VF creation, HGX NVLink partitioning and full-PF passthrough, because those differ in
runtime state only.

RHEL AI created the precedent worth copying into RHOSO: `bootc-nvidia-rhel9`, `bootc-amd-rhel9`,
`bootc-intel-rhel9`, plus per-cloud `bootc-aws-nvidia-rhel9`, `bootc-azure-nvidia-rhel9`, `bootc-azure-amd-rhel9`,
`bootc-gcp-nvidia-rhel9` — the GPU enablement drivers and CUDA are distributed by Red Hat in
those images, and the supported surface is the product's own UI/CLI/API rather than the driver
package (§1.1). That is the shape proposed here. What the precedent does not license is the
two hard cases: RHEL AI embeds no vGPU drivers, does not support NVIDIA GPU PCIe passthrough,
and Red Hat's precompiled signed driver-container path excludes vGPU and GPUDirect Storage (§1.1).
A vendor-specific family is a packaging and qualification decision. It provides no evidence
that any particular combination is supported.

### `edpm_ddp_package` role as a pattern

Two axes are: the release ships its family (§4 D17), and vendors and end users customize
— a vGPU entitlement, an OEM board, a site's own kmod, a firmware drop-in. Certification (§4 D18)
exists precisely because customization is expected rather than exceptional, and the customized
image is not a second-class artifact: it satisfies the same contract and is validated by the
same code.

There is already a documented customization model in `edpm-ansible` repo, and the accelerator
path should reuse it instead of inventing a parallel one:

* `dev-docs/bootc.md` documents image-mode customization and image-build verification (its worked
  example is the DDP firmware drop-in);
* `docs/source/playbooks/select_kernel_ddp_package.rst` states the division of labour in one
  sentence — *"In image mode on bootc hosts, the role validates the profile baked into the image
  and the matching payload in the currently running kernel's initramfs; it does not modify
  firmware, run dracut, or reload the driver"* — and points at the doc for customization.

So when a custom image needs the driver in the initramfs, follow the DDP steps:

```dockerfile
# per /usr/lib/modules/* — kver passed explicitly, never uname -r in a build container
RUN set -eu; for modules_dir in /usr/lib/modules/*; do \
      kver=$(basename "$modules_dir"); \
      dracut --force --add-drivers nvidia "${modules_dir}/initramfs.img" "${kver}"; \
    done && bootc container lint
```

And the EDPM role's job becomes to prove the running image agrees with itself, and the nodeset
data inputs (like `driver_profile`). And refuse to rebuild anything on bootc.

### Injector container as a complementory supply route

There is an alternative way (OCP mainstream) for a kernel module to reach a node: GPU Operator and KMM
both deliver a driver as a privileged container. When a RHOSO NodeSet declares
`driver_supply: container-injected`, `edpm_accel_drivers` configures a node-local EDPM
service that starts a digest-pinned, privileged driver container on every boot (§4 D19, D20).
The reason is operational: EDPM has no GPU Operator and no KMM, it relies on systemd/quadlets.

| Supply route | Where the kmod lives | Who owns the lifecycle | Certificate |
|---|---|---|---|
| **in the OS image** (default) | `/usr/lib/modules/<k(R)>/*.ko`, RPM-owned, inside the image digest | the release image build (D16, D17) | one digest |
| **in an injector container** | the container image's own tree, loaded at boot by a privileged quadlet unit (D20); nothing is written into the host's `/usr/lib/modules` | `edpm_accel_drivers` role (D20) | OS plus per-vendor injector digests (D19) |
| **no accelerator stack** | — | — | n/a |

Three mechanical facts shape the second row:

* **`/usr` is read-only at runtime on bootc**, and rpm-ostree layering is unsupported in image
  mode, so the injector cannot install into `/usr/lib/modules`; it loads modules from its own
  filesystem (`modprobe -d` — the documented OCP recipe, §1.1). The module is not in the OS image,
  not in its digest, not in its rpmdb — the image-side validation inverts to cleanliness and the artifact identity includes the OS and every vendor injector (D19).
* **Boot ordering becomes a property we state and test.** The unit runs before
  `edpm_libvirt.target` and `edpm_nova_compute.service`. The container stays alive for
  driver/user-space readiness, and the Fabric Manager unit orders after it (D15, D20)
  — a mechanism adapted from the OCP recipe, §1.2, for external EDPM compute hosts.
* **Image mode still expects modules to be image content.** Red Hat's bootc+NVIDIA answer says so
  (§1.1, KCS 7148400), and an out-of-tree module stays third-party supported whatever the delivery
  mechanism (article 7127610). The role reports therefore `image_mode_native: false` for this
  mode: RHOSO owns the automation and the validation, the vendor owns the module.

What it buys for RHOSO: driver updates decouple from OS image rebuilds. One driver-free OS
image across vendors makes a driver CVE fix a container-artifact update, and gives AMD and
vGPU a route without a Red Hat-built vendor image (§9). This does **not** promise a live
driver replacement or less dataplane downtime: changing the injector digest while its
module is loaded is rejected and requires a drained maintenance reboot (D20).

What it costs: the kernel↔module pairing stops being a build-time guarantee and becomes a deploy-time
assertion that must be re-proven on every `bootc upgrade`. The mitigation is digest-pinned injectors
per (driver, kernel), rejection of staged deployments until reboot, a startup-time comparison
with the booted kernel, and a versioned post-reboot check (D20, H4), with OS and all injector digests in every
report (B8). A mismatch leaves the node without the injected driver until a matching injector
is deployed; it is not a pre-reboot check against a staged kernel.

### 1.1 Red Hat precedents and facts

| Source | Status | Fact used in this plan |
|---|---|---|
| [KCS 7134876](https://access.redhat.com/solutions/7134876) — *How to install NVIDIA and AMD AI accelerator drivers on RHEL-10* | **Verified**, upd. 2025-12-11 | RHEL **10.1+**: `rhel-drivers` is a CLI in **AppStream** (`dnf install rhel-drivers`). Sub-commands `list` / `install` / `remove`. `install --auto-detect` is the **default** and *detects the accelerator hardware present on the system*; `install --force <driver>` installs regardless of hardware-compat checks. It enables the required repos (**Extensions**, **Supplementary**) and installs the latest Red Hat drivers. `rhel-drivers install nvidia` → full stack (OpenRM kernel-mode driver + CUDA user-mode), then `reboot` → `nvidia-smi`. **AMD is two-step**: `rhel-drivers install amdgpu` for the kmod, then `dnf install rocm rocm-devel` for user mode. |
| [KCS 7148400](https://access.redhat.com/solutions/7148400) — *bootc RHEL 10 image with NVIDIA GPU support for MicroShift* | **Unverified**, upd. 2026-11-03 | Demonstrates in-image install: `FROM registry.redhat.io/rhel10/rhel-bootc:10.2` + `RUN dnf install -y rhel-drivers && rhel-drivers install nvidia && dnf install -y nvidia-container-toolkit …`. Requires dracut drop-ins baked into the image (`/etc/dracut.conf.d/99-blacklist-nouveau.conf` with `omit_drivers+=" nouveau "`, `99-nvidia-early.conf`, `/etc/modprobe.d/blacklist_nouveau.conf`). RHEL 10.1+ ships the OSS driver signing cert in the kernel trusted keyring → no MOK enrollment. **Environment caveat: RHEL 10.1/10.2 + MicroShift 4.21/4.22, which is Technology Preview** — usable as technique reference, **not** citable as an RHOSO-supported recipe. Its load-bearing conclusion for §4 D19 is unambiguous: GPU resources are unavailable "unless the accelerator driver and the container-runtime/Kubernetes integration layers are **baked into the image at build time**", and "installing these components only after boot does not produce a durable, re-buildable image". |
| [KCS 7137784](https://access.redhat.com/solutions/7137784) — *Support policy for image mode for RHEL* | **Verified**, upd. 2026-03-19 | "Image Mode is RHEL" → support coverage identical to package mode. Official RHEL packages fully supported. **Third-party OEM drivers in image mode follow standard RHEL policy** — Red Hat cooperates, vendor owns resolution. Images built with documented tools (`bootc`, `dnf` in a RHEL/UBI base) are supported; from-scratch images are not. |
| [RHOSO 18.0 — Deploy data plane nodes with Image Mode (bootc) images](https://access.redhat.com/documentation/red_hat_openstack_services_on_openshift/18.0/configure-assembly_deploying_dataplane_nodes_image_mode_images) | **Technology Preview** | "Nodes using an Image Mode image cannot update individual RPM packages. All updates must be included in an updated Image Mode image." Build uses `edpm-image-builder/bootc/Containerfile` + `rhsm.sh` + `bootc.fact`. |
| RHEL for NVIDIA 26.03 — *Install NVIDIA kernel and user mode drivers on a host / on a guest* | Current doc | Both use `dnf install rhel-drivers; rhel-drivers install nvidia; reboot`. The guest page's *manual alternative* is EPEL + `dnf -y install nvidia-open dkms` — i.e. **DKMS is still a documented package-mode path in RHEL**, just not one RHOSO accepts and not one image mode can host. |
| MicroShift *Installing with image mode for RHEL* (4.19–4.22) | Current doc | "The rpm-ostree file system is not supported in image mode and must not be used to make changes" → confirms there is **no runtime layering** escape hatch. |
| [RHEL AI support policy](https://access.redhat.com/support/policy/updates/rhelai/policy) | Current policy page | RHEL AI is distributed as **bootc appliance images**; the GPU enablement drivers and CUDA are distributed by Red Hat **in the RHEL AI images** and are supported through the product's own UI/CLI/API; Image Mode is supported under the product's GA terms. This is Red Hat's own precedent for **vendor-specific image variants** instead of one universal image. |
| `registry.redhat.io/rhelai1` image family (KCS 7121027, 7092463, 7091815) | Current docs | A switchable family: `bootc-nvidia-rhel9`, `bootc-amd-rhel9`, `bootc-intel-rhel9`, `bootc-aws-nvidia-rhel9`, `bootc-azure-nvidia-rhel9`, `bootc-azure-amd-rhel9`, `bootc-gcp-nvidia-rhel9`, `disk-image-nvidia-rhel9` (plus `instructlab-*`). Identity is readable at runtime (`/etc/os-release` `VARIANT`/`VARIANT_ID`, `bootc status`) and switching is `bootc switch --mutate-in-place --transport registry <ref>` — so the running image can be **named and checked** by the role (§4 D18). |
| [KCS 7108111](https://access.redhat.com/solutions/7108111) — *RHEL AI on VMware with GPU* | Current | RHEL AI images do **not** include NVIDIA vGPU drivers — "Red Hat currently has no plans or discussions to embed the NVIDIA vGPU drivers in RHEL AI images" — and RHEL AI does **not** support NVIDIA GPU PCIe passthrough (vendor-side RFE tracked). This is the **boundary** of the family model. |
| [Article 7148695](https://access.redhat.com/articles/7148695) — *Consuming Signed NVIDIA Accelerator Drivers on OpenShift* | Current | Prebuilt **signed driver containers** (`registry.redhat.io/nvidia/gpu-driver-rhel9`; RHEL 10: `nvidia/doca-driver-rhel10`) consumed via `usePrecompiled: true`; the precompiled path does **not** support NVIDIA vGPU or GPUDirect Storage. The same boundary seen from the container side. |
| OCP *Specialized hardware and driver enablement* (4.17–4.22, 5.0) | Current doc | The **injector-container** route, documented: "The driver container must run with the **privileged** security context in order to **load** the kernel modules on the host" — a DaemonSet with the `privileged` SCC whose `lifecycle.postStart` is `modprobe -v -d /opt <module>`. Note the `-d`: modules are loaded **out of the container's own tree**, and nothing is written into the host's `/usr/lib/modules`. Build dependencies come from the **Driver Toolkit**, matched to the RHCOS kernel of that OCP release; **KMM** is the operator form. Precedent for the *transport* in §4 D19/D20 — and specifically an **OpenShift** precedent: the mechanism is borrowed, the ownership model is not (there is no operator to own it on EDPM, which is why this role renders the unit itself). |
| [Article 7127610](https://access.redhat.com/articles/7127610) — *Support for open-source, out-of-tree kernel modules signed by Red Hat* | Current policy | Red Hat builds, signs and ships only in-tree components; an out-of-tree (OOT) module is **third-party supported**, and a case whose root cause is the OOT module is redirected unless it reproduces **without the module**. The rule is about provenance, not delivery: it applies identically whether the module arrived by RPM, by image build, or by runtime injection (§4 D19). |

**What the RHEL AI precedent settles, and what it does not.** It settles the *shape*: a family
of vendor-specific images with the driver baked in, where the supported surface is the product
rather than the package — which is what §4 D17 adopts. It does **not** transfer support: RHEL AI
excludes vGPU drivers and PCIe passthrough, and the precompiled driver-container path excludes
vGPU and GPUDirect Storage, so neither the family shape nor RHCOS/CNV immutability may be read as
evidence for a RHOSO combination. The support statement for RHOSO still rests on the RHEL 10
supply model plus per-SKU qualification of each family member (§4 D16, D17).

**Supply-model premises — product position, not KB claims, and the basis for §4 D16.** On
RHEL 10 the NVIDIA driver is Red Hat-supplied; the EDPM bootc *release image build* installs it
statically for the kernel of the base image the release pins, so kernel and kmod are paired at
build time; and "RHEL 10 EDPM bootc + accelerator driver" is a supported combination at parity
with RHEL 9 package mode. The KB's package-*name* silence (below) does not weaken this, because
the contract is provenance-based, not name-based (§4 D12, D16).

**Negative results (important):**

* Searching `okp` for `kmod-nvidia` / `nvidia-driver` returns *"No documents in store okp
  mention kmod-nvidia, nvidia-driver"*. The manual "NVIDIA RPM path" package set that the
  Red Hat article lists is therefore **not confirmed by any KB article as a bootc image
  recipe**. The only KB-documented image-mode mechanism is `rhel-drivers install <driver>`
  inside the Containerfile. **The plan must not assert a fixed package set.**
* `okp` has no hit for "dkms" + image mode, i.e. there is **no Red Hat statement that DKMS is
  supported in image mode**. Combined with the "no rpm-ostree changes" statement above, DKMS
  at runtime is technically impossible on bootc regardless of policy (§4 D2).

### 1.2 Technical background and the common denominator for RHOSO

OpenShift CNV/KubeVirt and upstream DRA ships GPUs on immutable workers today, so the mechanisms are a free
source of constraints. Analyzing the background yields the common denominator — the minimum set of image
content that must be present on the host to enable either of consumption models.
Because that denominator is target-independent, it is the right base for universal bootc image build
automation (one build contract, `N` vendor-specific members — §1, D17). It is also what B-group validates
and H1 documents (§1.2.1).

| OpenShift / CNV mechanism | What it actually relies on | What it contributes to the common denominator |
|---|---|---|
| Normal VM execution (KVM/vhost) | in-box modules from the RHCOS kernel | Nothing — these are in-box modules; the denominator is about the vendor stack only |
| Whole-GPU passthrough — **static pre-binding** (GPU Operator VFIO Manager, IOMMU kargs via `MachineConfig`; the classic operator flow) | devices bound to `vfio-pci` ahead of time, so those devices are never owned by the vendor compute driver | `vfio-pci` is in-box kernel content, so its availability belongs to the base image. Denominator: require the module without a binding of it. |
| Whole-GPU passthrough — **PF or VF, incl. a MIG partition passed through as a device** | the datacenter driver is installed and `nouveau` is blacklisted on the host in the most common configuration, while no `vfio-pci` pre-binding is used; without the host driver, Fabric-Manager static partitioning cannot be created | Denominator: driver artifacts plus effective modules suppression. Kernel arguments can provide that policy without blacklist files in the image (D21); binding remains consumer-owned. The role already depends on the host driver via `/usr/lib/nvidia/sriov-manage` (VF creation). Pure static PF passthrough has different loading requirements (§1.2.2). |
| Whole-GPU passthrough — **dynamic full-GPU flow** (upstream NVIDIA DRA GPU driver, `FabricManagerPartitioning`) | the compute driver is present: the NVIDIA DRA plugin requires the target GPUs to be visible to NVML when it starts, then activates the exact Fabric Manager partition, binds the selected GPUs to VFIO, and deactivates that partition when the GPUs return to the NVIDIA driver | Same denominator as above, and it proves the ordering: NVML visibility precedes any on-demand bind, so the driver must already be image content. Also contributes `nvidia-fabricmanager` as an image-provided package (service lifecycle is consumer-side) |
| NVIDIA vGPU | **NVIDIA vGPU Manager in an operator-managed driver container** — explicitly not the bootable OS image | No transfer: a container split does not exist on bootc, so the denominator must carry the kmod in `/usr/lib/modules/<image kernel>` |
| NVIDIA vGPU — **host driver requirement** | the host needs the vGPU host driver (AIE / GRID vGPU Manager) — a different host package set from the datacenter driver — while guests run their own guest drivers | Second denominator axis: the host package set genuinely differs, so one universal image cannot be both → the artifact driver profile (§4 D13). Guest drivers stay out (consumer/guest side) |
| Build deps for the above | **Driver Toolkit**, built by Red Hat against the exact RHCOS kernel of that OCP release | Not in the denominator (no Red Hat toolkit for an arbitrary image kernel) — it only reinforces that the build must resolve its deps against the image kernel itself |

What we can see is static pre-binding of every GPU to `vfio-pci` is not a generic prerequisite
for any passthrough configuration:

* Loading `vfio-pci` ≠ binding devices to it. The module is in-box kernel content and can
  be loaded while every GPU is still owned by the NVIDIA compute driver; only an explicit
  bind (driver_override/`new_id` + bind, or kernel args at boot) moves a device over.
* NVIDIA's upstream KubeVirt VFIO flow requires the compute driver on the host rather
  than excluding it.
  Sources: [Fabric Manager partitioning](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/fabric-manager-partitioning/),
  [KubeVirt VFIO GPU passthrough](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/kubevirt-vfio-gpu-passthrough/).

Red Hat's KBs seem silent on this - neither the static nor the dynamic flow may be cited
as a Red Hat-supported recipe for a RHEL 10 EDPM bootc node in RHOSO. Equally, the dynamic
flow does not establish CNV/OpenShift bootc support, and it is not an SR-IOV VF passthrough
sequence (VF passthrough is a different mechanism with a different mdev/vfio story).

Implications for this plan (formalised as the 'common denominator' in §1.2.1):

1. The core requirement gets stronger, not weaker: in the most common configuration every
   GPU use case — compute, MIG, PF/VF passthrough, and static Fabric-Manager partitioning —
   needs the datacenter driver installed and `nouveau` blacklisted on the host, independent
   of whether anything is bound to `vfio-pci`. A bootc image that omits the driver therefore
   does not merely lack an accelerator: it cannot cover Fabric-Manager static partitioning
   at all. Hence:
   * there is no "passthrough-only" validation variant that skips the compute stack
     (§4 D12, B2);
   * effective `nouveau` suppression is mandatory for NVIDIA nodes, including early boot;
     validated kernel arguments can supply it without image-baked drop-ins (D21, E3);
   * a declared supply must provide its driver artifacts, but artifact availability does not
     imply loading: pure static PF passthrough without FM intentionally suppresses `nvidia`
     through a user-provided `denylist_modules` and boot policy (§1.2.2, D21).
2. vGPU is a different host image, not a variant of the same one: the host carries the
   vGPU Manager (AIE/GRID host driver) while guests carry guest drivers. Validation must
   therefore know which profile it is looking at (§4 D13) — checking for the datacenter
   driver on a vGPU node would produce a confidently wrong verdict.
3. The role must not bind devices to `vfio-pci` (new non-goal, §2). Device binding is a
   consumer-side decision (kernel args). A deploy-time static bind would destroy the NVML
   visibility both static and dynamic FM flow depend on, and is unrecoverable without a
   reboot on bootc.
4. Do not conflate mechanisms: the role's `nvidia_mig_partitioning` applies static MIG
   instances at deploy time (`nvidia-smi mig -cgi …`), which is not like DRA's dynamic
   `FabricManagerPartitioning` (on-demand partition activation at allocation time). One must
   not be implemented in terms of the other. `nvidia-fabricmanager` is always an image
   package whose activation is a NodeSet parameter (D15) — `accel-drivers` enables/starts the
   packaged unit on bootc, but never installs it and never binds devices.

### 1.2.1 The common denominator — the universal GPU bootc image contract

Collapsing the OpenShift specifics away (they are background, not scope), every consumption
model reduces to the same requirements on the host OS image. This table is the actual
deliverable of §1.2: it is the design target for the validation logic (B-group) and the
specification that universal bootc image-build automation (H1) has to satisfy.

| # | Denominator artifact | Needed by | Why it cannot be dropped |
|---|---|---|---|
| 1 | exactly one kernel, shipped in the image | anything | bootc replaces kernel + initramfs + `/usr/lib/modules` together on `bootc switch`/`upgrade`; there is no second, selectable kernel (D4) |
| 2 | a signed kmod matching that kernel, under `/usr/lib/modules/$(uname -r)/` | anything | the only ABI-valid module; on RHEL 10 it is the Red Hat driver set for the release-pinned kernel (D16); provenance is checkable via `modinfo -n` → `rpm -qf` → `modinfo -F sig_key`/`vermagic` (D3, D12) |
| 3 | driver userland (`nvidia-smi`, NVML, `libnvidia-*`; ROCm separately for AMD) | host-driver consumption modes; available but unused in pure static PF passthrough | NVML visibility precedes MIG, VF creation, FM partitioning and dynamic handover; static PF passthrough without FM does not require a successful `nvidia-smi` run (§1.2, D21) |
| 4 | effective `nouveau` suppression in early boot and the running host | any NVIDIA node | validate the configured denylist against booted kernel arguments and module configuration (D21); `module_blacklist=nouveau` can enforce this without blacklist files, while `rd.driver.blacklist=nouveau` plus `modprobe.blacklist=nouveau` provides the automatic-loading policy |
| 5 | `nvidia-fabricmanager` package + its activation units present in the image | HGX/NVSwitch (required), MIG / FM-partition passthrough (optional), standard-PCIe PF | static FM partitioning cannot be created without it; installation is image content, activation is a NodeSet parameter (D15) — rows 2-3 need the units present, rows 1/4 must not start them |
| 6 | `vfio-pci` module available; vendor-driver loading follows the NodeSet's declared denylist | modes that assign devices through VFIO | module payload is image content; static pre-binding or dynamic handover is consumer-owned policy. An expected `nvidia` blacklist on a static-passthrough node is valid, not a reason to build a second image (D14, D21). |
| 7 | `/etc` carries only runtime non-defaults (modprobe, systemd units, MIG state) | role runtime work | `/etc` is the only layer the role may write on bootc (D6) |
| 8 | a flavor choice: datacenter (rows 1-2, Red Hat channel) vs vGPU/AIE host driver (rows 3-4, vendor-supplied), chosen by the node's GPU role, never by binding style | HGX/NVSwitch & bare-metal CUDA vs SR-IOV-VF/MIG-partition & time-sliced vGPU | the host package sets differ and the vGPU host driver cannot run host-side CUDA; the split follows the node role (§1.2.2), so it stays one pipeline + one build arg (D13, D14) |
| 9 | initramfs driver payload **opt-in** | early-boot driver load | costs image size and rebuild discipline; validated only when `require_initramfs_payload: true` (D5) |

Consumer-side or consumer-owned things are retained outside of the denominator:
`vfio-pci` binding (and the `nvidia`/`amdgpu` blacklist that goes with a static pre-bind),
Fabric Manager activation (its units are baked but switched on per NodeSet, D15), IOMMU etc. kernel args
(covered by `edpm_kernel` kargs), guest drivers, CUDA toolkit containers, and the owning of the
driver package set itself (§2 non-goals, §1).

The value of the denominator is that the artifact portions of rows 1-6 (+8) are
target-independent, while effective boot policy is validated per NodeSet (D21): a build that
satisfies them is correct for compute, MIG, SR-IOV VF creation and PF/VF passthrough on
whatever hardware the image is eventually deployed to. That is exactly what "universal image
build automation" needs, and it is also why the driver choice cannot be auto-detected at
build time (§1) — the package selection is a build input; the contract above is what makes
the result verifiable per target. Row 8 is the single honest exception, and the reason D13
exists.

**Unification consequence (D14).** The denominator buys one image per a driver flavor
instead of per a passthrough mode. Host-driver modes leave `nvidia` available and suppress
`nouveau`; pure static PF passthrough without FM declares both modules in `denylist_modules`
and applies boot-time suppression plus consumer-owned VFIO pre-binding. Both policies use the
same image. Kernel arguments belong to `edpm_kernel`, and B7 validates the policy actually
booted, rather than prescribing blacklist files in the OS image (D21).

Dynamic handover remains available when host-side initialization is needed. Fabric Manager
is switched on only for modes that need it (§1.2.2, D15). The flavor axis stays orthogonal:
datacenter vs vGPU host driver, chosen by the node's GPU role, both from one build pipeline
via a single build argument (H1).

That pipeline emits a family of vendor-specific images rather than one universal image (§4 D17):
the vendor/flavor axis multiplies the artifact count and the qualification work, while the
passthrough-mode axis still multiplies nothing, because it is runtime state (§4 D14).

### 1.2.2 Passthrough mode matrix

Per-mode host requirements:

| Passthrough mode | Host NVIDIA driver loaded? | `vfio-pci` boot pre-bind? | Fabric Manager? |
|---|---|---|---|
| Full PF, standard PCIe | No — blacklist `nouveau` **and** `nvidia` | Yes (recommended) | No |
| Full PF, HGX / NVSwitch | **Yes** — datacenter driver | No — bind **after** FM init | **Yes** (NVLink partitioning) |
| SR-IOV VF / MIG partition | **Yes** — vGPU / AIE host driver | No — VFs created dynamically | Optional (NVLink P2P unsupported on MIG) |
| Time-sliced vGPU | **Yes** — vGPU / AIE host driver | No | No — managed by the vGPU driver |

### 1.2.3 The common denominator for bootc OS image

Reading the intersection of the matrix — this is what §1.2.1 rows 5, 6 and 8 must say,
and it is the rule set the plan commits to:

* **Artifact presence and loading are separate.** The selected supply mode determines the
  required artifacts. Pure static PF passthrough without FM intentionally keeps `nvidia`
  unloaded; host-driver modes need it available. A declared `image` supply retains artifact
  validation even when its module is denylisted. A driver-free NodeSet that needs
  no accelerator management omits `accel-drivers` from `spec.services`; the role
  is not invoked and performs no vendor-policy validation (§10, D21).
* **`nvidia` or `amdgpu` blacklisting and `vfio-pci` pre-binding are not in the image content.**
  They appear in exactly one row, as that row's optimisation; promoting them into the image would
  break the other three. They are user-supplied boot/runtime NodeSet policy applied by
  `edpm_kernel` and the consumer, and validated against `denylist_modules` input (D14, D21).
* **Fabric Manager is always installed, but activation is runtime and parameter-driven.** The
  package and its activation units are image content (rows 2-3 need them; rows 1 and 4 must
  not run them), while the service lifecycle is a NodeSet (ansible vars) parameter, not an
  image variant (D15). For HGX the service must be up before the consumer binds anything.
* **Driver type is a build argument** — datacenter vs vGPU/AIE host driver — because rows 1-2 and
  rows 3-4 need different host package sets (D13, D14).
* **`nouveau` blacklisting stays unconditional** for every NVIDIA node, in all four rows.
* **SR-IOV VFs come from two different mechanisms, and neither pre-binds.** The datacenter path
  (what this role already orchestrates through `/usr/lib/nvidia/sriov-manage` and
  `nvidia_mig_partitioning.yml`) creates VFs for PCI passthrough; the vGPU/AIE host driver
  creates VFs for vGPU. Both are created at runtime, which is why §1.2.2 row 3
  says no pre-bind — and the distinction is a flavor + profile question (D13), not an
  image-content question.
* **Vendor is an image axis; passthrough mode is not.** Nothing in the four rows above asks for a
  per-mode image — they describe runtime requirements that a single per-vendor image satisfies.
  What does change image content is the vendor and the driver profile (§4 D13): NVIDIA datacenter,
  NVIDIA vGPU host and AMD are separate hardened images in one family (§4 D17), and the row above
  is served by the relevant member at runtime.

**Conclusion:** on a RHOSO bootc node there is exactly one
kernel — the image's — so the driver must be inside that same image, matching that kernel.
That is the supply model (§1, D16): RHEL 10 supplies the driver, the release build installs it
for `k(R)`. What §1.2 contributes is the technical denominator that model must satisfy, and
it holds independently of any consumer: on OpenShift the driver is either unnecessary (in-box
modules; pure static passthrough performs no NVML/Fabric-Manager work — a RHOSO node needs
the driver as soon as partitioning is involved), held outside the OS image with a Red
Hat-managed kernel match (vGPU Manager container, Driver Toolkit), or present on the host in an
upstream-only, DRA-based flow. None of those give RHCOS immutability as evidence for our case —
they give the row-by-row contract in §1.2.1. What remains is qualifying each family member
against a concrete hardware SKU end-to-end, which is an engineering gate with a CI-built member
and a Tier-2 report (§7, D17, D18).

### 1.3 What the edpm accel drivers role can and cannot do

* It **cannot** be the thing that makes the driver/kernel/hardware combination valid — the
  release image build owns that (D16). Anything it does at deploy time on bootc is
  verification, not installation.
* It **can** guarantee the node refuses to join with a wrong/missing/foreign driver instead of
  booting into a GPU-less compute node — that is an improvement (§2 goal 1).
* It **can** keep MIG/SR-IOV orchestration working, which is runtime `/etc` state and is
  genuinely bootc-legal (§4 D6).
* It **can** validate the contract that makes one member serve every passthrough style — driver
  artifacts plus the declared NodeSet's effective module policy (D14, D21) — and identify
  which member it is running (D17, D18), which is the cheapest possible guard against both the
  "per-mode image" and the "one image for everything" mistakes.
* It **cannot** (and must not) perform the runtime `vfio-pci` handover or its teardown
  sequencing: that is consumer-side state, done after the node is up (D14, §2 non-goals).
* It **can** switch Fabric Manager on or off per node from a NodeSet ansible vars — a
  `/etc`-only, upgrade-preserved action (D15), which is the one activation the image cannot
  decide for itself.
* It **can** offer `rhel-drivers` as an install method on **mutable** RHEL 10 hosts, where
  local detection is meaningful — the package-mode counterpart of the same Red Hat supply
  model (§4 D11).

---

## 2. Goals / Non-goals

**Goals**

1. `edpm_accel_drivers` runs to completion on bootc hosts, in a **validation-only** mode
   that fails loudly when the image does not carry a supportable driver — with exactly one
   exception: a *declared* injector supply, where the role also deploys the service that loads the
   module (D19, D20), because on EDPM nothing else would own it.
2. Keep today's mutable/package behaviour byte-for-byte unchanged on EL9/EL10 RPM hosts.
3. Keep the genuinely bootc-compatible runtime features working: NVIDIA MIG partitioning,
   SR-IOV unit management, and Fabric Manager **activation** (the packaged unit only, D15).
4. Enforce the "no DKMS / no unsigned locally-built module" support policy via **artifact
   provenance** on bootc — stronger than the current name-based heuristic, which already
   leaks on el10.
5. Define the **common-denominator image contract** (§1.2.1) — the minimum, target-independent
   image content that makes *any* GPU consumption model possible: one spec for bootc image
   build automation to satisfy (via `rhel-drivers` on RHEL 10.1+ — the release path — or a
   vendor RPM set for the vGPU flavor) and one spec for the role to validate, which is what
   makes a GPU bootc image reviewable and verifiable per target.
6. Deliver **parity with RHEL 9 accelerator support** in image mode: the same vendor/driver
   matrix (NVIDIA today; AMD pending §9) is deployable on bootc, with the driver supplied by
   RHEL 10 and baked by the release image build for the release's pinned kernel (D16). Driver
   updates are image updates, never role actions.
7. Keep the image count at **one per vendor × driver flavor, never one per passthrough mode**
   (D14, D17): driver artifacts are shared, while module suppression and VFIO binding are
   per-NodeSet policy (D21). This is what makes shared build automation cheaper than
   the alternative of per-mode images.
8. Deliver the accelerator images as an explicit **family of vendor-specific hardened images**
   built from one shared pipeline (D17), and define the **certification contract** (D18) under
   which a customer/partner/OEM-built image is validated by the same rules, identified by
   reference and digest, and reported by the node as a named combination — so the
   single "golden bullet" image is a documented, reasoned non-choice rather than an accident.

**Non-goals**

* Building or publishing GPU bootc images from this repo, and **owning the driver package
  set**. On RHEL 10 the driver is Red Hat-supplied and the release image build installs it
  (§1, D16); this repo neither ships, signs nor versions it, and only documents and validates
  the result.
* **Deploy-time** kernel↔kmod pinning. The release build already pairs one kernel with one
  kmod by construction (D16); on bootc the kernel *is* an image property, so the deploy-time
  invariant is simply "the baked kmod matches the baked kernel" (§4 D4).
* Making `kernel_pin` meaningful on bootc (explicitly rejected).
* Supporting DKMS/`.run` at runtime on bootc (rejected, see D2/D3).
* Validating actual GPU/NIC hardware behaviour — the role validates *artifacts*, not silicon,
  and cannot validate a driver/kernel/hardware combination for a device that is not present
  at deploy time.
* Binding GPUs to `vfio-pci` / making passthrough or DRA allocation work. Module presence is
  image content; **binding is a consumer-side decision** (hypervisor, NVIDIA DRA plugin,
  operator). A deploy-time static bind would also destroy the NVML visibility the upstream
  dynamic Fabric-Manager-partition flow requires (§1.2, D12).
* **Performing, ordering or babysitting the runtime `vfio-pci` handover** (unbind `nvidia` →
  bind `vfio-pci`), including teardown of `nvidia-persistenced`/Fabric Manager and any
  FLR-safe sequencing. That is D14 consumer-side work; the role neither does it nor blocks it.
* Shipping separate image variants solely to select passthrough policy. Per-NodeSet
  `module_blacklist` / `modprobe.blacklist` and consumer VFIO arguments are permitted;
  the accelerator role validates them but does not write them (D14, D21).
* Shipping **one universal accelerator image** carrying every vendor stack ("golden bullet") —
  feasible, documented as rejected: blast radius, vendor entitlement, undecidable per-SKU
  qualification and loss of digest→combination traceability (§1, D17).
* **Certifying hardware or blessing a vendor on the customer's behalf.** Certification is a
  contract plus a machine-readable validation report (D18); the role validates artifacts and
  reports facts, it never issues a support statement for a third-party/OEM kmod (KCS 7137784
  keeps those vendor-owned).
* Implementing, configuring or validating **any** CNV / KubeVirt / DRA GPU allocation flow.
  Those appear in §1.2 **only** as technical background for deriving the common denominator;
  nothing in this role touches a `ResourceSlice`, a `VirtualMachine`, a VMI device list, a
  kubectl plugin, or the lifecycle of an operator-managed driver container. §4 D20 does configure a
  **node-local** injector unit, but purely as the supply route this role owns (D19); that is not
  CNV/KubeVirt/DRA work and touches none of those APIs.
* **Building, publishing, signing or certifying the injector *image*** — GPU Operator, KMM, or a
  vendor/site-built no-operator equivalent. Those images are not RHOSO artifacts: the role runs
  one, digest-pinned, as a service (D20) and reports the combination as **uncertified** (D19).
  Supply, entitlement, signing and per-kernel rebuilds stay with the image owner (H6).

---

# Implementation plan

Target audience of this section: AI agents in SDLC iterations during the feature developement
and maintanance of a user facing documentation.

## 3. Constraints & evidence base

| Constraint | Evidence |
|---|---|
| blanket block today | `tasks/main.yml:3-6` |
| driver install writes `/usr` | `tasks/install_from_rpm.yml`, `tasks/repo_config.yml` |
| initramfs/grub regeneration | `tasks/boot_config.yml` |
| kernel pin needs `grubby` + writable `/boot` + dnf excludes | `tasks/kernel_pin.yml` |
| `.run`/DKMS compile on host | `tasks/nvidia_from_run.yml`, `tasks/download_from_custom_url.yml:31-55` |
| DKMS policy is name-based, misses el10 | `tasks/dkms_restrictions.yml:14-27`, `molecule/*/prepare.yml` comments |
| runtime state work is `/etc`-based (bootc-legal) | `tasks/disable_module.yml`, `tasks/nvidia_mig_partitioning*.yml`, `templates/*.j2` |
| bootc fact source | `roles/edpm_bootstrap/facts/bootc.fact` → `/etc/ansible/facts.d/bootc.fact`; gathered by `playbooks/accel_drivers.yml:11-17` |
| precedent: validation-only bootc mode | `roles/edpm_ddp_package/tasks/main.yml:24-31` + `tasks/validate_bootc.yml` + `molecule/bootc/` |
| precedent: **initramfs payload validation technique** (clone it, don't reinvent) | `roles/edpm_ddp_package/tasks/validate_bootc.yml` — `uname -r` → `/usr/lib/modules/<k>/initramfs.img` → `sha256sum` on-disk vs `lsinitrd -f …` piped to `sha256sum` |
| precedent: **image-customization doc + "role does not customize" contract** | `docs/source/playbooks/select_kernel_ddp_package.rst` ("it does not modify firmware, run dracut, or reload the driver"; "see `dev-docs/bootc.md`") and the DDP Containerfile example in `dev-docs/bootc.md` (dracut loop over `/usr/lib/modules/*` with explicit kver) |
| customized images are in scope, not a corner case | vendor/end-user customization is the reason D18 exists (§1, §4 D17/D18); the DDP doc already models it |
| molecule bootc fact injection already supported | `molecule/common/test_deps/defaults/main.yml:26` (`test_deps_bootc_fact`), `roles/edpm_kernel/resources/molecule/prepare-bootc.yml` |
| package download already skipped on bootc | `roles/edpm_download_cache/tasks/packages.yml:80-88` |
| role docs page exists / playbook page missing | `docs/source/roles/role-edpm_accel_drivers.rst`; no `docs/source/playbooks/accel_drivers.rst` |
| service wiring | `openstack-operator/config/services/dataplane_v1beta1_openstackdataplaneservice_accel_drivers.yaml` |
| precedent: **role-owned node-local container service** (clone it; do not invent a second deployment path) | `roles/edpm_nova/tasks/install.yml` → `include_role: osp.edpm.edpm_container_standalone` with `edpm_container_standalone_use_quadlet: true`; template `roles/edpm_nova/templates/quadlet/nova_compute.container.j2` (`PodmanArgs=--privileged`, `PodmanArgs=--pid=host`, `[Unit] After=/Requires=`, `[Service] Restart=always`, `[Install] WantedBy=multi-user.target`, `Label=managed_by=edpm_ansible`) (§4 D20) |
| quadlet render/restart machinery is already idempotent | `roles/edpm_container_standalone/tasks/quadlet.yml` — render to `/var/lib/edpm-config/quadlet-rendered` → inject `# config_hash=` → copy to `/etc/containers/systemd` → `daemon_reload` only when changed → restart only changed units → ensure all started (§4 D20) |
| legacy container path cannot express unit ordering | `roles/edpm_container_manage/tasks/create.yml` + `plugins/modules/container_systemd.py` manage restart policy but expose no `Before=`/`After=`/privileged keys → the quadlet path is required for `Before=edpm_libvirt.target edpm_nova_compute.service` (D20) |
| image build location | `s2i-openstack-containers/containers/edpm/edpm-bootc/Containerfile`; DDP example in `dev-docs/bootc.md`; RHOSO 18.0 Image Mode doc (TP) uses `edpm-image-builder/bootc/Containerfile` |
| **RHEL 10 supplies the NVIDIA driver; the release pairs kernel↔kmod by construction** | okp KCS 7134876 (Verified) + supply-model premise (§1.1): `rhel-drivers` is the Red Hat channel, and the bootc base image fixes the kernel, so the build-time driver install *is* the pairing (§4 D16) |
| **this repo installs nothing on bootc; install logic serves mutable hosts and site artifacts** | `tasks/repo_config.yml`, `tasks/install_from_rpm.yml`, `tasks/download_from_custom_url.yml` are the mutable path; the bootc path is B-group validation (§4 D1) |
| **RHEL 10 Red Hat driver path = `rhel-drivers`** | okp KCS 7134876 (Verified): RHEL 10.1+, AppStream, `list`/`install`/`remove`, `--auto-detect` default, `--force <driver>`, enables Extensions + Supplementary |
| **in-image driver install is the documented bootc technique** | okp KCS 7148400 (Unverified, MicroShift TP): `rhel-drivers install nvidia` in Containerfile + mandatory dracut drop-ins; RHEL 10.1+ signing cert already trusted (no MOK) |
| **image mode = RHEL, but third-party drivers stay vendor-owned** | okp KCS 7137784 (Verified) |
| **no runtime layering escape hatch** | MicroShift image-mode doc: "rpm-ostree file system is not supported in image mode"; RHOSO 18.0 Image Mode doc: nodes "cannot update individual RPM packages" |
| **no KB-confirmed fixed kmod package set** | okp negative result: no document mentions `kmod-nvidia`/`nvidia-driver` → validation must be name-independent (§4 D12) |
| **Red Hat ships a *family* of vendor/cloud-specific bootc images, not one image** | okp: RHEL AI Support Policy page, `registry.redhat.io/rhelai1` family, KCS 7121027/7092463/7091815 (§1.1) |
| **the family model is packaging, not a support claim — vGPU and PCIe passthrough are outside RHEL AI** | okp KCS 7108111 ("no plans … to embed the NVIDIA vGPU drivers"), article 7148695 (precompiled path excludes vGPU and GPUDirect Storage) |
| **image identity is readable at runtime, so a certified image can be checked per node** | `bootc status --json` (already read by `roles/edpm_bootstrap/facts/bootc.fact`), `/etc/os-release` `VARIANT`/`VARIANT_ID` (okp KCS 7092463) |
| **image-mode support does not extend to from-scratch or arbitrary images** | okp KCS 7137784 (Verified): images built with `bootc`/`dnf` on a RHEL/UBI base are supported; from-scratch images are not → the certification contract anchors every member to the release base image (D18) |
| **the injector-container route exists, and how it loads modules** | okp OCP *Specialized hardware and driver enablement* (4.17–5.0): the driver container "must run with the privileged security context in order to load the kernel modules on the host", via a DaemonSet with the `privileged` SCC and `postStart: modprobe -v -d /opt …` — loaded from the **container's** tree, nothing written to the host's `/usr/lib/modules` (§4 D19) |
| **out-of-tree modules stay third-party supported whatever the delivery mechanism** | okp article 7127610: a case is redirected unless it reproduces **without** the OOT module — so RPM, image content or injection changes the trust anchor, not the support owner (§4 D19) |
| **Red Hat's own bootc answer for accelerators is "bake it"** | okp KCS 7148400: without the driver baked at build time, "installing these components only after boot does not produce a durable, re-buildable image" → the injected route is automated by this role (D20) but stays uncertified (D19) |
| **no Red Hat position on vfio / passthrough / Fabric Manager partitions** | okp negative result: no document mentions `vfio`, `vfio-pci`, `passthrough`, `fabric`, `partitioned` → only upstream NVIDIA DRA docs describe the dynamic flow (§1.2); neither static nor dynamic binding may be cited as a RHOSO/RHEL-supported recipe |

---

## 4. Design decisions

### D1 — Explicit supply dispatch with owned runtime actions

The host platform supplies a default, while top-level `driver_supply` is the one
explicit selector. Image-reference presence and observed loaded state never choose
an installation/deployment route. Every role invocation requires at least one
enabled vendor before supply validation. A missing-vendor declaration fails with
guidance to omit `accel-drivers` from the NodeSet service list when it is not needed;
this preflight failure leaves injector boot configuration and running state untouched.

```text
main.yml (failure boundary)
  -> deploy.yml
     -> setup_config.yml + validate_sources.yml
     -> package: kernel_pin / driver_install / boot_config
     -> image: validate_bootc / validate_image / policy checks / report
     -> container-injected: validate_bootc / prepare_injector loop / injector loop / report
     -> role-owned MIG/SR-IOV reconciliation, only when explicitly managed
  -> failure_handler.yml: report the original failure; inhibit subsequent boots
     only for scoped host/driver validation or injector deployment failures
```

Image mode remains read-only with respect to driver/kernel artifacts. Injector mode
owns the injector service only. Package mode retains existing installer operations.
Policy-only changes do not enter the injector's deployment hash. Before-listed
services and targets remain entirely under their owning roles (D20, D22).

Reporting and role-owned MIG/SR-IOV failures still fail deployment, but never
invoke next-boot-only inhibition for any vendor. Clear failure scope before
report/result aggregation and before runtime preflight or reconciliation. Keep
the affected vendor's and its peers' existing boot activation unchanged.

### D2 — DKMS rejection splits into two independent asserts

Per earlier design discussion, DKMS is rejected on bootc for **two unrelated reasons** and
they must be separate asserts with separate messages:

1. **Technical (bootc-only, permanent):** module management by DKMS requires writing
   `/usr/lib/modules/<kver>/`, `depmod`, and initramfs regeneration. Impossible in image
   mode. Also, DKMS's purpose (auto-rebuild on kernel change) is structurally impossible
   because kernels only change via image switch, which replaces `/usr`.
2. **Policy (RHOSO, pre-existing):** a tainted or locally-built unsigned kernel
   module is outside RHOSO support scope and defeats the fleet-wide signed-image story.
   Keep the current assert, keep the message, but fix its detection (D3) and reword it so
   it does not claim that RHEL itself forbids DKMS — RHEL **does** document DKMS in package
   mode (RHEL for NVIDIA guest page: EPEL + `dnf -y install nvidia-open dkms`). The correct
   statement is: *RHOSO does not support DKMS-managed drivers; on image mode DKMS is also
   technically impossible.*

Keeping them separate means the technical rule survives any future relaxation of the taint
policy, and the policy rule still applies to mutable RHEL 10 hosts.

**Also:** compiling a module *during `podman build`* is **not** rejected — provided the
result lands in the image as an RPM-installed, signed kmod (provenance preserved). Only
*runtime DKMS management* and *unsigned bakes* are rejected.

**Why bootc needs its own rejection even though RHEL already rejects DKMS** — the two rules
answer different questions and neither subsumes the other:

| | mutable RHEL host | bootc host |
|---|---|---|
| can DKMS even run? | yes (it is a documented RHEL path) | **no** — no `/usr` writes, no `depmod`, no initramfs rebuild, no rpm-ostree layering |
| what does DKMS buy? | rebuild on kernel update | nothing: the kernel only changes via image switch, which replaces `/usr` and the DKMS-built module with it |
| how does failure surface? | `dkms autoinstall` fails at `dnf upgrade` time → visible, recoverable | only **after** the next reboot, as a GPU-less compute node that already joined the cluster (D7) |
| provenance | module traceable to dkms state | image digest claims the module is image content while it was compiled on a host → digest→content guarantee silently broken; no RPM to audit, host-local MOK keys needed for Secure Boot |
| policy | RHOSO does not support tainted/local modules | same, **plus** the RHOSO Image Mode value proposition (bit-identical, signed, fleet-wide images) is defeated per-host |

### D3 — Enforce the policy by provenance on bootc (and backport to mutable)

On bootc everything in `/usr` is RPM-owned, so the property can be checked directly instead
of guessing from `module_stream`/`package_name` strings:

* the module that would load for `uname -r` resolves (`modinfo -n`), and
* its file is owned by a package (`rpm -qf`), and
* `dkms` / `akmods` packages are absent, and
* the module carries a signature (`modinfo -F sig_key` non-empty), and
* the first whitespace-separated token of `modinfo -F vermagic` equals the running
  kernel release from `uname -r` (the D20 release-component rule). Keep the full
  vermagic as metadata; trailing build flags such as `SMP` and `preempt` are not
  part of the release comparison. An empty value fails validation.

This closes the el10 hole described in §1. Apply the same provenance check to the mutable
path as a follow-up task (G1) so RHEL 10 RPM hosts stop silently using DKMS.

### D4 — `kernel_pin` is rejected on bootc, not silently ignored

Explicit failure with an actionable message ("kernel is an image property; rebuild the image
with the required kernel and `edpm_accel_drivers.bootc.expected_kernel`"). Instead of pinning,
validate:

* `uname -r` equals `bootc.expected_kernel` (when set) — that value is the release's `k(R)`
  (§4 D16), so a mismatch means the node is not running the release image, and
* the first whitespace-separated token of the kmod's `modinfo -F vermagic` equals
  `uname -r`; preserve the full string for reporting, not full-string equality.

### D5 — Initramfs: consistency is always checked, presence is opt-in (the DDP role's technique)

A driver in the initramfs is only needed when it must be live in early boot (vGPU, early KMS),
so *presence* stays opt-in behind `bootc.require_initramfs_payload: false`. But a **stale or
half-rebuilt initramfs** is the classic customization defect — dracut run before the driver was
installed, or run for one kernel directory only — and it silently produces a node whose early
boot disagrees with its own `/usr/lib/modules`. So:

| Check | When | Failure meaning |
|---|---|---|
| **consistency** — the module bytes inside `initramfs.img` equal the module bytes in `/usr/lib/modules/<k>/` | **always**, whenever a driver payload is present in the initramfs | the image was customized without re-running dracut (or rebuilt the wrong kernel's initramfs); the image contradicts itself |
| **presence** — a driver payload *must* be in the initramfs | only with `bootc.require_initramfs_payload: true` | an early-boot requirement was configured but the image does not provide it |

**This is not a new mechanism — it is a direct clone of `edpm_ddp_package`.** That role already
defined the pattern for exactly this situation, and this plan reuses it verbatim:

* resolve the running kernel (`uname -r`) → `/usr/lib/modules/<k>/initramfs.img`, assert it
  exists, is a regular file and non-empty;
* `sha256sum` the on-disk module **and** `lsinitrd -f <path> <initramfs> | sha256sum` the
  extracted copy (with `set -o pipefail`, `changed_when: false`, `failed_when: false` then one
  `assert` on both `rc` and the compared digests);
* same failure voice: *"…bake it into the image, switch to that image, and reboot. The role does
  not rebuild initramfs on bootc."*

**Rebuilding the initramfs is an image-build step, not a role step** — for the release members
(H1) and equally for a vendor- or end-user-customized image (§1, "Customized images are the
normal case"). The recipe is the one already documented in `dev-docs/bootc.md` for DDP and
referenced by `docs/source/playbooks/select_kernel_ddp_package.rst`, applied to the driver
instead of the firmware payload: `dracut --force --add-drivers <module> … "${modules_dir}/
initramfs.img" "${kver}"` **for every `/usr/lib/modules/*` directory, with the kver passed
explicitly**, followed by `bootc container lint`. `uname -r` must never be used inside the
Containerfile — it reports the *builder's* kernel, not the image's.

**When the driver is *not* in the image, both checks are moot.** With
`driver_supply: container-injected` (D19) there is no image-owned module for the initramfs to
disagree with, so D5 inverts into two assertions: `require_initramfs_payload` **must** be `false`
(nothing was baked, so nothing can be required), and any `nvidia`/`amdgpu` payload found in an
initramfs is a build defect worth failing on — a half-customized image that is neither the
supported route nor a clean injected node.

### D6 — MIG / SR-IOV stays, with preflight asserts

`nvidia_mig_partitioning*.yml` and `templates/*` only touch `/etc/systemd/system`,
`systemctl`, `nvidia-smi` and `/usr/lib/nvidia/sriov-manage` — all legal on bootc when the
driver is baked. Add preflight asserts that those binaries exist before reaching them, so
the failure is a clear message instead of a mid-play `command not found`.

### D7 — Validate the booted deployment; keep artifact and loaded-state checks separate

A staged image is not the running system. The implemented contract (§10) rejects staged
deployments until reboot, then validates the booted image and `uname -r`. Read the running
`/proc/cmdline` for D21's module policy: future BLS entries or a changed `edpm_kernel_args`
value cannot authorize loading into the current kernel. Even after reboot, `lsmod` does not
prove image provenance or ABI compatibility; retain `rpm -q`, `modinfo -k` and file checks.
Hardware binding and full post-reboot qualification remain H4 work.

**One exception, and it is narrow:** a *declared* injector supply (D19) makes loaded state a
legitimate observation of the **booted running system**, never of the image. Update-safety,
startup-completion and owned-injector-readiness checks are mandatory for this supply mode,
without a user flag (§9 item 13.c). They are always *versioned*: host
`/sys/module/<module>/version`, a successful current-boot loaded identity, the running
container's immutable image ID, the container artifact's vermagic release component,
and vendor user-space readiness must agree (D20, H4). Host `modinfo -n` is not a
loaded-module lookup and is not an injection acceptance check.

### D8 — Separate participation, validation and deployment controls

`driver_supply` selects `package`, `image`, or `container-injected` for all enabled
vendors; the role processes each enabled vendor sequentially. Platform defaults remain
container injection on bootc and package installation on mutable hosts. The `bootc`
namespace holds shared host acceptance policy: kernel/OS identity, strictness,
signature/initramfs requirements and report destination. Injector configuration and
driver-version expectations belong to each vendor, including on mutable hosts.

```yaml
edpm_accel_drivers:
  driver_supply: container-injected
  vendors:
    nvidia_gpu:
      enabled: true
      module: nvidia
      expected_driver_version: ""
      denylist_modules: [nouveau]
      injector:
        image: "registry.example/nvidia@sha256:<digest>"
        unit_name: accel_driver_nvidia_gpu
        volumes: []
        before: [edpm_libvirt.target, edpm_nova_compute.service]
    amd_gpu:
      enabled: true
      module: amdgpu
      expected_driver_version: ""
      denylist_modules: []
      injector:
        image: "registry.example/amd@sha256:<digest>"
        unit_name: accel_driver_amd_gpu
        volumes: []
        before: [edpm_libvirt.target, edpm_nova_compute.service]
  bootc:
    strict: true
    expected_kernel: ""
    expected_image: ""
    require_signed_module: true
    require_initramfs_payload: false
    report_path: /var/lib/openstack/accel-drivers/bootc-report.json
```

Each vendor's image contract must match `vendors.<vendor>.module`; the image owns
its module root, native loader and readiness commands. Unit names and primary module
names must be distinct across enabled injectors. No global injector or global driver
version overrides exist. One module per injector never limits the number of enabled
vendors on the host. Different vendor driver versions are checked independently.

Vendor participation does not uninstall an old injector. Removing or renaming an
existing injector requires explicit retirement of its service/state entry. MIG/SR-IOV
belongs to NVIDIA's injector and user-space selection regardless of vendor loop order.
Shared boot policy still checks every enabled vendor and rejects cross-vendor conflicts.
The published image-family packaging policy does not restrict the role to one vendor.
An image-supply invocation validates all enabled vendors against the same booted OS.

### D9 — Transitional guard ordering

The blanket fail at `tasks/main.yml:3-6` is removed **in the same PR** that introduces
`validate_bootc.yml` + the package-mode guards. It must never be removed alone, otherwise
bootc deployments proceed and silently produce GPU-less compute nodes.

### D10 — Keep image-reference strictness separate from required validation

Ship Groups A–E with vendor participation and `bootc.strict: true` by default.
Strict mode requires a digest-pinned injector reference or local immutable image ID;
`strict: false` permits development tags. In either case the role resolves and deploys
an immutable image ID. Required artifact, kernel, boot-policy and readiness checks
continue to fail on errors. Strictness is neither a supply-route approval flag nor a
support/certification statement, and there is no separate unsupported-supply override.

### D11 — `rhel-drivers` as a **package-mode** method on RHEL 10.1+ (same supply model, mutable hosts)

`rhel-drivers` is the Red Hat-shipped answer for RHEL 10 accelerators (KCS 7134876,
Verified), and on a *mutable* host its local hardware detection is exactly right: it probes
the accelerators actually present and installs the matching Red Hat driver, enabling
Extensions + Supplementary on the way.

```yaml
vendors:
  nvidia_gpu:
    method: repo            # repo | rhel_drivers | custom_url   (default: repo → no change)
```
with `method: rhel_drivers` → `dnf install rhel-drivers` then
`rhel-drivers install {{ driver }}` (`--auto-detect` default, `--force` opt-in).

Constraints on this option:

* **Package mode only.** `rhel-drivers` is a *local-system installer*, **not an
  image-builder mode**: it detects the accelerator on the machine it runs on. Inside a
  Containerfile build host there is usually no target GPU, so auto-detect cannot select the
  driver for the eventual device. That is why the bootc path must not use it, and why an
  image build must pass an explicit driver **and** use `rhel-drivers install --force <driver>`
  when the hardware-compatibility checks cannot pass, as on a GPU-less builder (KCS 7134876).
  Naming the driver alone is sufficient only when those checks succeed in the build environment;
  explicit selection does not itself bypass them. The force option changes installation-time
  hardware probing, not the target-kernel, signature or per-SKU validation requirements.
* AMD still needs a second step (`dnf install rocm rocm-devel`); the role would only own the
  kmod half.
* Scoped as a **separate PR**: it is the mutable-host counterpart of the supply model that
  D16 makes mandatory in image mode, so the two must not contradict each other — but it
  changes behaviour on the path people use today, so it must not ride along with the bootc
  refactor.

### D12 — Validation must be name-independent and per-target

Consequences of the two negative KB results (§1.1):

* **No hardcoded package list.** The plan must not assert `nvidia-driver` /
  `kmod-nvidia-open` / `amdgpu-dkms`. `rhel-drivers` chooses the package set itself and the
  KB never names it. The validated property is *provenance* (D3): "the module for this
  kernel is RPM-owned, signed, and its vermagic matches".
* **No `rhel-drivers` invocation in bootc mode.** Running it at deploy time would be a
  runtime install (impossible and pointless: it would target the running host rather than
  create the release-pinned image artifact — see D7).
* **Per-SKU qualification happens with the image; the node only reports.** Driver/kernel/
  hardware combinations are settled when an SKU's image is qualified (D16), never by a generic
  build and never at deploy time. B6 still reports exactly which combination the node has
  (`nvidia-smi --query-gpu=name`, driver version, kernel release) so a support case starts from
  facts and a wrong image is identifiable in one line.
* Vendor identity check stays explicit: `vendor_name` → expected module family
  (`nvidia*` vs `amdgpu`), failing if e.g. `amd_gpu.enabled: true` but no `amdgpu` module is
  baked.

### D13 — Driver profile is an artifact/build contract

Datacenter and vGPU host drivers are different artifact families, even when their
primary kernel module names match. The image producer and hardware qualification
pipeline select and verify that flavor. The accelerator runtime exposes no
`driver_profile` switch and does not install or reconfigure a flavor by declaration.

Select the intended immutable OS/injector artifact. Runtime validation checks its
module, kernel, provenance metadata and image-owned readiness contract; these checks
alone do not prove datacenter/vGPU certification. NVIDIA vGPU host packages come from
the entitled vendor channel and guest drivers remain outside this role. AMD's ROCm
user space remains a separate artifact concern. Keep profile qualification in the
image build and H4/H5 records, rather than implying an unimplemented NodeSet policy.

### D14 — One image per (vendor, driver **flavor**), never one per passthrough mode

Within a family member, the design target is a **single bootc host image that serves every
consumption model** for its vendor/profile, because the difference between "compute node", "MIG
node", "SR-IOV VF node" and "full PF passthrough node" is *runtime state*, not image content.
(This is the axis rule; how many members the release ships is D17.)

* **Ship artifacts; select loading policy per NodeSet.** Host-driver modes suppress
  `nouveau` and leave `nvidia` available for FM, MIG, VF creation and CUDA. Static PF
  passthrough without FM intentionally denylists `nvidia` too (D21).
* **Dynamic handover is a runtime unbind/bind.** For a node that needs the full PF after host
  management, the consumer unbinds `nvidia` from that specific PCI address and binds
  `vfio-pci` (`driverctl`, the OpenShift/KubeVirt GPU operator, or the site's own systemd
  unit). **The role never does this** (§2 non-goal) and the image never pre-configures it.
* **Keep the shared image mode-neutral.** Do not build a second image just to add a
  `nvidia` blacklist, `vfio-pci.ids=`, `driver_override` or a bind unit. A NodeSet may
  configure static pre-binding without changing the image. B7 checks declared intent and
  booted policy; effective `modprobe --showconfig` output alone cannot establish whether
  a rule came from the image, writable `/etc`, or the kernel command line (D21).
* **The one legitimate axis is the driver *flavor*** (D13): datacenter vs vGPU **host** driver.
  Both share the same module architecture (`nvidia.ko`, `nvidia-uvm.ko`,
  `nvidia-modeset.ko`, …) and the same packaging shape, so **one build skeleton with a single
  build argument** (`--build-arg DRIVER_SOURCE=…`) produces either flavor with identical
  modprobe config, systemd units and role tasks (H1), as two members of the family (D17). The
  flavor is chosen per **node role**, never per passthrough mode.

**Two caveats that must be documented, not papered over:**

1. **The vGPU host driver cannot run host-side CUDA workloads.** It supports SR-IOV VFs, MIG
   VFs and time-sliced vGPUs for *guests*, not container GPU workloads on the host. A cluster
   that mixes bare-metal container GPU workloads with vGPU VMs therefore still needs **both
   flavors** (per node, via the shared pipeline) — this is exactly why D13 exists and why
   `driver_profile` must be explicit rather than inferred.
2. **Runtime PF handover needs a clean teardown.** Unbinding `nvidia` and binding `vfio-pci`
   works cleanly on current enterprise GPUs (Ampere/Hopper/Blackwell) *provided* nothing holds
   the device: `nvidia-persistenced` and Fabric Manager must release it, and no CUDA context
   may be live. On older architectures a runtime handover can hit Function-Level-Reset
   problems; the fallback there is a boot-time binding in the **consumer's** boot config, or a
   reboot — a site decision, not an image variant this project ships, and with **no Red Hat KB
   position** (§3 negative result).

Role obligations under D14: validate *configuration* against `denylist_modules`, accept
intentional static-passthrough suppression, and reject conflicts with a requested injector
or host-driver feature (D21). Never bind/unbind or mutate kernel args/initramfs. Report
driver identity, kernel release and relevant effective policy so failures are diagnosable.

**Scope of this rule — it is about the *passthrough-mode* axis only (see D17).** "One image" here
means *one image per (vendor, driver profile) serves every passthrough mode*. It is **not** a
statement that the release ships a single image: the family in D17 has one member per (vendor,
profile), and every member obeys this rule. Per-nodeset blacklist and VFIO kernel arguments
do not create a new image variant; vendor and driver-profile differences do. A "golden bullet" that folds all vendors
into one artifact is the mirror-image mistake — rejected in D17 for blast radius, entitlement,
qualification and auditability, not because it would break the runtime handover.

### D15 — Fabric Manager belongs to its service owner

FM artifact availability, required readiness and lifecycle ownership are separate.
The accelerator role exposes no host or injector FM lifecycle switch. In container
supply, the native entrypoint owns FM and other supporting daemons, and the image's
fixed readiness probe must check them when its loader requires them. User-space
fallback never bypasses a failed image-owned readiness probe. In image supply, the
owner of the host service configures and validates FM; this role does not enable,
disable, start, stop or inspect that service.

Build-time image profiles and hardware qualification determine which FM capabilities
are required. Those are not NodeSet instructions to an arbitrary injector entrypoint.
Modules required by the image's daemon contract must be declared by the image for
pre-start blacklist validation. Contradictory module policy fails rather than changing
FM configuration or silently loading a denied module. Other roles retain ownership
of their consumers and any dependencies they require.

### D16 — Driver supply and the kernel pairing are release-artifact properties

The pairing that makes a GPU node work is created **once, at image build time**, and it belongs
to the RHOSO release rather than to any node:

```
RHOSO release R
  └─ bootc base image   rhel10/rhel-bootc:<x.y>      fixed by R
       └─ kernel release   k(R)                      exactly one, immutable
            └─ Red Hat driver set for k(R)           rhel-drivers, signed, prebuilt
                 └─ /usr/lib/modules/k(R)/*.ko       image content
```

Consequences the role, its variables and its messages must reflect:

* **`expected_kernel` is `k(R)`, not a free-form knob.** It is the kernel of the base image the
  release pins, and validation compares it against `uname -r`. A node running a different
  kernel release is running a *different image* — exactly the failure `validate_bootc.yml`
  exists to catch, and the one that would otherwise surface as a GPU-less compute node after
  the last upgrade.
* **`kernel_pin` stays rejected (D4).** Its intent — "make the kmod's kernel the booted
  kernel" — is satisfied structurally here; attempting it at deploy time could only break the
  pairing.
* **No fixed package set is asserted (D12).** Red Hat chooses the package set for `k(R)`; the
  role checks provenance (`modinfo -n` → `rpm -qf` → `sig_key`/`vermagic`), so a naming change
  in the channel never invalidates the check.
* **Driver updates are image updates.** A new driver means a new `k(R')` and a new image;
  `bootc switch`/`upgrade` replaces kernel, initramfs and kmods together (§1). The role must
  never be an update mechanism, and the release note must say that driver upgrades arrive as
  image updates (E4/H3).
* **The two flavors have different suppliers** (D13): `datacenter` from the Red Hat channel,
  `vgpu` from the vendor entitlement. the artifact driver profile therefore also records *who
  supplies the kmod*, and the build pipeline takes it as a build arg (H1).
* **AMD makes no supply claim yet** (§9). `amd_gpu` bootc validation still works — the kmod
  either is or is not baked — but the plan does not assert a RHEL 10 channel for it, and ROCm
  remains a separate user-space install in every documented path (§1.1).

**What D16 does not decide.** It defines the *pairing* — one base image → one kernel → one
matching kmod — and therefore the determinism every validation rests on. How many artifacts the
release publishes from that pairing, which combinations are named as supported, and how a
non-release artifact gets accepted are D17 and D18.

### D17 — A family of vendor-specific hardened images, not one universal image

The release base image stays untouched and shared; each accelerator capability is a **thin,
vendor-specific layer** on top of it, published as its own artifact:

```
release base image   rhel10/rhel-bootc:<x.y>     (from R, unmodified — D16)
  │
  ├─ edpm-gpu-nvidia-datacenter    NVIDIA datacenter driver + CUDA userland
  │                                + nvidia-fabricmanager (installed, NOT enabled — D15)
  ├─ edpm-gpu-nvidia-vgpu          NVIDIA vGPU host driver (vendor entitlement — D13)
  │                                + nvidia-fabricmanager (installed, NOT enabled)
  ├─ edpm-gpu-amd                  amdgpu kmod (supply route open, §9) + ROCm user space
  └─ edpm (default)                no accelerator stack at all
```

Rules the family must obey:

1. **One member per (vendor, driver profile)** — never per passthrough mode (D14), and never per
   hardware SKU (SKU differences are runtime state plus qualification records, not content).
2. **Shared skeleton, per-member thin layer.** One Containerfile skeleton parameterised by
   `BASE_IMAGE` and `DRIVER_SOURCE` (H1) so the members cannot drift, with dnf/rhel-drivers usage
   confined to the layer that needs it.
3. **"Hardened" means narrow.** Each member carries only its own vendor's stack, and the build
   strips what it needed only transiently — no compilers, no `kernel-devel`, no DKMS leftovers, no
   vendored `.run` payloads, no `dnf` history. After the layer, the member should differ from the
   default EDPM image only by what §1.2.1 requires.
4. **The default EDPM image stays driver-free.** CPU-only nodes must not inherit GPU blast radius,
   and a GPU NodeSet pointing at the default image is a *loud* failure, not a silent GPU-less node
   (B2/B8, test matrix).
5. **Every member satisfies §1.2.1 in full** — rows 1-7 and 9 identically, row 8 as that member's
   own profile — and ships `nvidia-fabricmanager` installed-but-disabled where the vendor provides
   it (D15).
6. **Each member is qualified per SKU** on real hardware (§7 gate). Qualification is a property of
   the tuple *(image digest, SKU, driver version, kernel release)*, recorded — never implied by
   the image existing.
7. **Identity is machine-readable** and checked by the role: reference + digest from
   `bootc status`/`/etc/os-release`, compared with `bootc.expected_image` (D18).
8. **Versioning follows the release**: base image, `k(R)` and driver version appear in the tag and
   in the qualification record, so a support case maps a node to exactly one artifact.

Why not the alternatives:

* **Golden bullet single image** — rejected in §1 (blast radius, entitlement, undecidable
  qualification, digest→combination traceability). Note the runtime mechanics still hold: the
  rejection is about artifact *shape*, not about D14's runtime handover.
* **Per-passthrough-mode images** — forbidden (D14); passthrough differences are runtime state.
* **Per-SKU images** — this is per-passthrough-mode's cousin and multiplies into the whole
  hardware matrix; SKUs are qualified against a member, they do not get their own.

This repo still does **not** build or publish the family (§2 non-goals); it defines the contract
the members satisfy (E3/H1) and validates a running member (Group B).

### D18 — Certification contract for customer-, partner- and OEM-built images

The family covers what Red Hat ships; sites will still build their own (a different kmod, an OEM
board, a region-specific stack). "Certify" must therefore mean something checkable, not a
handshake — and it is precisely the validation-only design of D1 that makes it possible.

**Two tiers, because not everything can be checked in one place:**

| Tier | Runs where | Checks | Output |
|---|---|---|---|
| **1 — structural** | CI / the customer's build host, **offline against the image filesystem** (no target hardware, no running node) | lineage from the release's bootc base; one kernel; RPM-owned signed kmod with matching `vermagic`; consistency of any initramfs payload (D5); mode-neutral shared-image defaults (D14); FM present but disabled; no runtime build residue; `bootc container lint` clean. Blacklist files are optional when deployment supplies kernel-argument policy; mark that policy check deferred, never inspect the builder's `/proc/cmdline`. | build fails or artifact checks pass with deployment-policy validation outstanding |
| **2 — authoritative** | a **real node of the target SKU**, after `bootc switch` + reboot, converging the role | artifact identity plus effective booted policy (D21). Host-driver modes validate loading/NVML and their requested features; static PF passthrough validates expected driver suppression and consumer-owned VFIO binding instead. Match expected kernel, driver and image identities. | the **certification report** (B8), including the selected policy; §10 limits the implemented report to validation evidence |

**The certification report is the deliverable.** A JSON document (B8) naming image reference +
digest, kernel release, driver version, driver profile, enabled vendors, GPU model and count,
Fabric Manager state, and every check with pass/skip/fail **plus the §1.2.1 row it implements**.
It is attached to the support case and to the per-SKU qualification record, and its schema is
stable across members so reports from different SKUs are comparable.

**Contract clauses, and where each is enforced:**

| # | Clause | Enforced by |
|---|---|---|
| C1 | built `FROM` the release's bootc base image of the matching release (or a documented supported equivalent); never from-scratch | Tier 1 |
| C2 | the kernel is the base image's `k(R)` — not replaced, not pinned, not rebuilt | Tier 1 + B4 |
| C3 | driver provenance: RPM-owned, signed, `vermagic` matches `k(R)`, and declared `driver_profile` matches what is actually baked | Tier 1 + B2/B3 |
| C4 | configured denylist enforced at the required boot stages; NVIDIA retains `nouveau` suppression. Accept verified kernel arguments instead of mandatory image-baked blacklist files (D21). | B7; deployment-time check when policy is external to the image |
| C5 | shared-image defaults remain mode-neutral; per-node `nvidia` suppression and VFIO pre-binding agree with the declared denylist and consumption mode, and do not conflict with a requested injector (D21) | Tier 1 for baked defaults; B7 for booted policy |
| C6 | Fabric Manager present and shipped disabled (where the vendor provides it) | B7 + D15 |
| C7 | no DKMS, no `akmods`, no `.run` installers, no compiler toolchain left behind | B3 + G1 |
| C8 | user space present for the vendor (`nvidia-smi`/NVML; ROCm for AMD, validated only as separate) | B2/B6 |
| C9 | the image is identified: reference + digest recorded and matched against `expected_image` | B8 |
| C10 | if the driver (or its firmware) must be in early boot, the initramfs was rebuilt for **every** `/usr/lib/modules/*` directory with an explicit kver, and its payload is byte-identical to the on-disk module — never a stale or half-rebuilt image | Tier 1 + B5 |
| C11 | the driver is supplied **inside the image**: a node whose module arrives from a privileged container is not certifiable, whatever else passes (§4 D19) | B9 |

**Image identity enforcement.** When `bootc.expected_image` (D8) is set, a mismatch
fails independently of `bootc.strict`. The report records the observed reference and
digest. Strictness controls injector input-reference pinning (D10), while certification
and per-SKU qualification remain separate from the role's artifact validation (§10).

**Boundary.** Certification says *"this artifact satisfies the contract and the checks passed"*.
It does not create a Red Hat support obligation for a third-party or OEM kmod — KCS 7137784 keeps
those vendor-owned — and it is not a hardware acceptance test: Tier 2 runs on *the SKUs the
customer declares*, so an unlisted SKU is unqualified even if its report looks good. Nor does it
say anything about a node whose driver was supplied outside the image (D19) — that node simply
has no certificate to present.

### D19 — Driver supply is **declared**, and `container-injected` inverts the image checks

`driver_supply` explicitly selects `package`, `image` or `container-injected`.
Platform defaults are described in D8; the table below covers the image-supplied
routes. Validation branches on the *declaration*, never on an
observation. The role never guesses a supply route from `lsmod`, `nvidia-smi` or `modinfo -n`
(D7). For `container-injected` it also stops being a bystander: the role **owns the node-local
lifecycle** of the privileged driver container (D20), because EDPM ships no GPU Operator and no
KMM, so nothing else on the node is both responsible for the injector and able to validate it.

| Mode | Artifact checks plus booted-host policy (D21) | Node-side acceptance (post-reboot only) | Certified? |
|---|---|---|---|
| `image` | artifact checks B2–B8; initramfs consistency where payload exists; D21 policy matches `denylist_modules`, accepting kernel arguments or existing effective file policy | load/NVML checks only for host-driver modes; expected suppression and consumer-owned VFIO binding for static PF passthrough (H4) | original certification proposal; implemented scope is §10 |
| `container-injected` | **cleanliness, not presence** in the OS image, checked for every enabled vendor; no competing vendor module or runtime build residue; `require_initramfs_payload: false`; immutable injector identity and matching module metadata. D21 separately checks booted kernel restrictions, host/container module configuration, requested denylist and device-binding conflicts before injector startup. | enabled/active injector, versioned loaded-module checks, expected userspace and FM behaviour; a matching digest/vermagic alone cannot prove loading is permitted | no hardware/support certification claim (§10) |

Role invocation requires at least one enabled vendor, independently of supply selection
and strictness. An empty vendor configuration or all vendors disabled fails preflight;
it is not a successful no-op. Omit `accel-drivers` from the NodeSet `spec.services`
when no accelerator management is needed. That omission neither certifies image
cleanliness nor retires an existing injector. The no-enabled-vendor failure itself
does not invoke boot cleanup or alter existing injector activation; other failures
retain the normal bootc next-boot-only safety handling.

**Why the image is still checked** — "just check whether the module is loaded" is the wrong
shortcut for five independent reasons:

1. **Phase.** A staged update is not the booted deployment. Reject it until reboot (D7, §10),
   and compare module metadata and policy with the running kernel, not future boot entries.
2. **Ambiguity.** "Not loaded yet" and "injection failed, wrong version, wrong kernel" are the
   same observation. A green deploy on a GPU-less node is the worst outcome this role can
   produce.
3. **No digest.** Loaded state cannot anchor the report (B8) or a qualification record (H5). The
   anchor includes the OS image and **each vendor injector image**. Record every
   resolved digest with its vendor; declared expectations are `bootc.expected_image`
   and `vendors.<vendor>.injector.image`, subject to D10 reference strictness.
4. **Double driver.** A half-baked module left in the image *plus* an injected one is the classic
   ABI mismatch: the user space (libcuda/NVML, from the image) and the loaded module disagree, and
   it surfaces as an opaque CUDA error at VM start rather than at deploy. Proving the image is
   **clean** is the check that prevents this — the inverse of C3, not a weaker version of it.
5. **Boot policy.** The exact same OS and injector digests can behave differently under
   different kernel arguments. `module_blacklist` blocks insertion into the shared host
   kernel even from a privileged container; `modprobe.blacklist` changes userspace loading
   policy. D21 checks both, so a policy conflict is not misreported as an ABI/image mismatch.

**Consequences, encoded as behaviour:**

* `bootc.strict: true` accepts `container-injected` with a digest-pinned reference
  or local immutable image ID when the required checks pass. `strict: false`
  additionally accepts development tags, resolving them to immutable image IDs.
  No second override controls supply acceptance; `certified: false` remains a
  report fact for either strictness setting (D10, §10).
* The report (B8) records `driver_supply`, the injector reference + digest,
  `image_mode_native: false` and `certified: false` with the reason, so an escalation starts from
  facts instead of from an argument about how the module got there.
* **The role starts the injector** (`tasks/injector.yml`, D20): a digest-pinned privileged
  quadlet unit that runs on every boot, ordered before its consumers. The route therefore becomes
  boot-order-testable, appears in the report as a managed unit rather than as folklore, and a bad
  injector fails the *deploy* instead of the node.
* Loaded-state checks are mandatory for injector update safety, startup and role-owned runtime
  readiness on the booted system (D7, D20). H4 adds full post-reboot hardware
  qualification; neither check is controlled by a user-facing loaded-driver flag.
* The role still does **not** build, publish or certify the injector *image*. Owning the unit is
  not owning the artifact: RHOSO ships no injector image, so the image is a site- or
  partner-provided reference pinned to the release kernel (§2, H6).

**Rejected alternative — "treat the injected route as equal".** It would retire the image digest
as the trust anchor, while RHOSO's image-mode support story (KCS 7137784) and the whole
certification contract (D18) are built on that anchor. Recognize-and-report keeps the customer
working without pretending the anchor is intact.

**Rejected alternative — "leave the injector to whoever runs it".** This was rev. 5's position and
it fails on three counts: EDPM has no operator that would own the DaemonSet (GPU Operator and KMM
are OpenShift mechanisms, §1.1); the injector is **boot-order-critical** (a consumer needs NVML at
start), and a unit nobody owns cannot be ordered, retried or tested; and validation would then
have to trust a declaration that nobody on the node maintains. Rendering and starting one quadlet
unit is a small, testable amount of work that converts an unknown into a checked property.

### D20 — The injector unit: a digest-pinned privileged quadlet, rendered and started by this role

For `driver_supply: container-injected`, the role processes all enabled vendors and
deploys one node-local service per vendor through the existing EDPM container mechanism.
Each image owns its module loader. Throughout this section, `injector` means the current
`vendors.<vendor>.injector`, not a global service or a single-vendor host restriction.

**Mechanism.** First loop over all enabled vendors with `vendor_name` to inspect each
image, host cleanliness, contract, artifact metadata, loaded identity and module policy.
Only after every vendor passes does a second loop persist and deploy each prepared
injector. Recheck that vendor's loaded identity/policy immediately before its writes.
Failure during preflight never replaces an earlier vendor's container. Deployment is
sequential, not transactional: a vendor failure leaves other vendors' running state and
boot activation unchanged. Inhibit subsequent boots only of that vendor's ownership-checked
injector. The overall Ansible deployment still fails; this does not promise to continue
creating new injectors after a failed preflight. Existing healthy vendor units remain
independently bootable.

Use `edpm_container_standalone` with one vendor's Quadlet definition per deployment,
`edpm_service_name: accel-drivers` and `edpm_container_state_append: true` on **every**
iteration. Append changes only `services.accel-drivers.containers` in the EDPM registry;
it neither combines containers into one Quadlet nor creates a shared systemd unit/pod.
Every injector keeps its own `.container` and generated `.service` file.

The shared state writer appends and deduplicates exact, case-sensitive container names,
retaining existing order. Repeated runs therefore retain each name once. Do not replace
the list on the first iteration: that could discard another deployed vendor if a later
iteration fails. Tracking runs through the ordinary standalone role, after successful
unit deployment; no accelerator-specific state-write bypass or separate union rewrite
is needed. Preflight still rejects silent retirement of existing units outside the full
requested set.

Each vendor has a unique policy/helper path, loaded-identity file and report entry.
The helper inspects that injector's primary/companion dependency closure using its
image root (with host fallback only for dependencies), never looking up a different
vendor's primary module inside the current image. Its policy retains all vendors' denylist declarations for conflict detection, but
validates only its own declared suppression and required primary/companion/dependency
closure. An unrelated AMD blacklist or validation failure never blocks NVIDIA's startup,
and conversely. Cross-vendor declarations still fail when they conflict with the current
vendor's required module. Shared kernel failure or a prohibited dependency needed by both
vendors may legitimately fail both. Each container's modprobe rules apply only to its own
module closure; they do not configure another vendor's loader.
MIG tooling and generated owned-unit dependencies always
select the `nvidia_gpu` injector, even when another vendor is processed last.

**Template contract** — `templates/quadlet/accel_driver.container.j2`:

* `[Unit]` retains `Before={{ injector.before | join(' ') }}`, defaulting to
  `edpm_libvirt.target` and `edpm_nova_compute.service`. These are external ordering
  references only. The role writes no drop-ins/dependencies for them and does not
  inspect, start, stop, restart or verify any listed unit. Their owning roles decide
  whether to require this injector or implement a readiness dependency.
* `[Container]` uses the inspected immutable image ID, its native entrypoint/CMD,
  privileged host-kernel access, and only image-contract-approved read-only mounts.
  No user command override can replace the image's loader contract.
* The own-unit healthcheck confirms the expected primary module/version.
  `ExecStartPre` checks kernel and module policy; `ExecStartPost` verifies the image's
  own readiness probe, live module/image identity and compatible user space before
  recording successful startup. `Before=` orders start jobs; it is not a guarantee
  that another role's consumer waits for success or refuses to start after failure.
* Only this injector is enabled at boot. No owned-injector readiness service or external
  consumer drop-in is created. Role-owned MIG/SR-IOV operations use the injector's
  runtime helper to verify readiness before invoking their tools.

**Image-owned loader contract.** The OCI label `io.openstack.edpm.accel-drivers`
contains a version-1 JSON object (D22). It states the primary module, module-tree
root, additional required modules, fixed container readiness command and any
source-local user-space probe. The role checks it against the vendor expectation
and real module metadata before starting the native entrypoint. The image producer
must test that the native loader honors this contract; metadata is an attestation,
not a sandbox or static proof of arbitrary privileged code.

The tree remains container-owned and indexed there. Host `modinfo -n` need not
resolve it; the role neither publishes it into the host index nor runs host depmod.
The container remains alive for its supporting processes and user space. Hardware
qualification and checking the actual loaded module remain independent of artifact
metadata.

**Discovery and idempotency are inherited, not re-invented.** `edpm_container_standalone` renders
to `/var/lib/edpm-config/quadlet-rendered`, injects the `# config_hash=` marker, copies the unit to
`/etc/containers/systemd`, runs `daemon_reload` **only** when the rendered content changed, restarts
**only** the changed units, then ensures every unit is started. Those mechanics do not make a
driver digest change safe: the D20 gate below must run **before** rewriting the unit or stopping
its existing container. An unchanged resolved image identity remains a no-op. A changed digest
may reach the normal one-restart path only when the supplied driver module is absent.

**Digest changes with a loaded module — proposed safety contract (B10, F6).** Reject a
change of resolved injector image identity while the supplied module is loaded, even when
the old and new images report the same driver version. Also reject an already-loaded module
whose supplying image identity cannot be established. Report the current/requested image
identities and observed module version; leave the existing unit, container and user space
unchanged. This running-state check is an update-safety gate, not a replacement for D7's
artifact/provenance validation.

The recovery is a **maintenance reboot**, not an automatic unload/reload: drain workloads,
prevent the old injector and dependent GPU consumers from automatically starting during
the maintenance boot, and reboot. Confirm that the supplied module is absent, deploy/start
the matching new injector, then verify the loaded module and user-space versions before
returning consumers to service. Rebooting while allowing the old injector to reload the old
module merely recreates the rejected condition. The role does not perform live replacement,
unbind devices, or silently unload modules to make an update pass.

No supplied-entrypoint replacement contract is specified here, so this design does not
assume one. In particular, a container restart or `modprobe -d` invocation is not evidence of
replacement: [kmod's modprobe contract](https://github.com/kmod-project/kmod/blob/master/man/modprobe.8.scd)
allows a successful no-op when the module is already loaded. A future live-replacement
exception would require a cited, versioned vendor entrypoint contract covering quiescence,
unloading, reloading, dependency ordering and verification; it is outside this design.

**Deploy-time assertions, all before a unit is rendered:**

* Each enabled vendor supplies its own primary-module expectation; the versioned image
  contract must name that same module and provide its loader tree and native probes.
* Strict mode requires an immutable injector reference. Development tags are resolved
  to immutable IDs with `strict: false`; neither path bypasses validation.
* Inspect actual module metadata and compare its vermagic release token with the
  booted kernel and optional `bootc.expected_kernel`. Staged deployments require reboot.
* Read the previous successful-start record and check its module before considering
  a new module family. An absent requested module never authorizes replacement while
  the previous recorded module is still loaded. Unknown loaded identity fails closed.
* Validate declared denylist policy against primary, companion and dependency modules;
  contradictory requirements fail without configuring the loader or changing kernel args.
* Validate all read-only mount destinations against the image contract and protect
  its module tree and native loader. No command override changes the attested loader.
* Validate current owned-service readiness after deployment, including when only policy
  changes. No operation checks another role's `before`-listed service or target.

**Automatic user-space selection (resolved §9 item 13.a).** There is no source-selection
boolean. First require the image-owned `readiness` argv to succeed inside the injector.
This fixed-owner probe covers its required vendor daemons; its failure is fatal and
never triggers host fallback. Then validate compatible user space inside the container,
or try the host if that candidate is absent/incompatible. Fail if neither satisfies
all checks. NVIDIA always checks nvidia-smi driver versions against the loaded module.
The image contract's optional source-local `userspace_check` supplements that check;
other vendors require it. These commands are read-only producer contracts, not NodeSet
shell overrides. Injector startup checks driver-compatible user space independently
of optional MIG/SR-IOV tooling. Before a managed runtime operation, recheck readiness
and require both executable tools in one namespace, trying the container first and
then the host. Missing MIG/SR-IOV tools fail this runtime phase without rejecting
otherwise healthy injector startup or inhibiting subsequent injector boots.

The saved loaded identity includes the observed successful-start user-space source.
The deployment report and role-owned runtime helper recheck the current source, without
pinning it or controlling other roles' consumers. Hardware qualification and actual
fabric/device ownership remain separate responsibilities. No live module replacement,
FM service creation or external service gate is part of this role.

**Failure coverage:** malformed/mismatched image contract; artifact or kernel mismatch;
old module still loaded when changing image/family; denylist conflict; image-owned
readiness failure; no driver-compatible user space. These driver-validation or
injector-deployment failures may inhibit only future boots of the affected owned
injector and leave running services alone. Shared host validation retains its
explicit host-wide scope. Reporting, missing MIG/SR-IOV tools, GPU discovery,
partition/VF configuration and runtime helper failures fail deployment with no
boot-inhibition cleanup for any vendor. Other roles decide how they respond.


---

### D21 — Denylist-aware boot policy, independent of driver artifacts

**Follow-up implemented December 7, 2026; hardware qualification pending.** The previous
`tasks/validate_bootc.yml` assertion **Require accelerator modules to remain loadable**
rejected every vendor-module `blacklist` or `install` entry, ignoring
`vendors.<vendor>.denylist_modules`. That rejects intentional static NVIDIA passthrough
without FM, and contradicts the existing AMD default that denylists `amdgpu` itself.
Replace it with desired-versus-effective policy validation, not a blanket exception for
NVIDIA or an inference from whether FM happens to be running.

**Desired policy.** Collect the denylist of every enabled vendor, preserving which vendor
declared each module. Validate names and detect cross-vendor contradictions: a module
cannot simultaneously be intentionally disabled and required by another enabled consumer.
Validate all declared denylist entries, not just `nouveau` or the vendor's primary module.
Keep NVIDIA's existing `nouveau` safety requirement and diagnose a declaration that drops
it. For each vendor module:

* **In the denylist:** require effective suppression appropriate to its boot/runtime use;
  allow an intentionally blacklisted image-owned module and retain its artifact checks.
  Static PF passthrough without FM must keep the NVIDIA driver unloaded; a kernel-enforced
  blacklist is the robust policy when explicit loaders could otherwise load it.
* **Outside the denylist:** reject unexpected suppression of the module or required
  dependencies. Distinguish an automatic-loading policy mismatch from an actual insertion
  prohibition; a `blacklist` line does not by itself prove a module is unloadable.
* **Requested injector or host-driver feature:** reject an intentionally disabled module
  required by the injector image contract or this role’s MIG/SR-IOV workflow.
  Other service owners validate their own requirements. Do this
  before service creation/start. A silent injector skip would leave an inconsistent supply
  declaration; direct `insmod` or `modprobe --ignore-install` is not a policy workaround.

**Effective policy sources and their different strengths:**

| Source | Meaning | Validation consequence |
|---|---|---|
| Booted `/proc/cmdline`: `module_blacklist=<modules>` | kernel-enforced insertion prohibition for named loadable modules | applies to host and privileged injector alike, including direct insertion and dependencies; container-local configuration cannot override it. Accept for intentional suppression, reject for a required injector module/dependency. |
| Booted `/proc/cmdline`: `modprobe.blacklist=<modules>` | kmod automatic-loading blacklist, not a kernel insertion prohibition | can be bypassed by explicit loading/dependency handling; evaluate the actual loader contract. kmod includes these entries in `modprobe --showconfig`, so that output does not prove a file was baked into the OS image. |
| Booted `/proc/cmdline`: `rd.driver.blacklist=<modules>` | dracut/initramfs loading policy | early-boot evidence only; pair with host policy when suppression must continue after switch-root. It is not a substitute for `module_blacklist` when direct insertion must be prevented. |
| Effective host and injector `modprobe --showconfig` | file-backed blacklists, install overrides and command-line-derived kmod policy | inspect both execution environments read-only; host `/etc/modprobe.d` is not automatically the container's configuration. Recognize disabling overrides, and do not classify every arbitrary `install` command as a proven blocker or execute it during validation. |

Read `/proc/cmdline` explicitly: `modprobe --showconfig` is not a complete view of
`module_blacklist` or dracut policy. Parse exact argument keys and comma-delimited module
names, including beginning/end-of-line and no-final-newline cases; avoid substring matches
such as `nvidia` matching `nvidia_drm`. Use canonical module names for kernel-enforced
entries, account for kmod's hyphen/underscore handling separately, and reject ambiguous
repeated arguments rather than inventing precedence. Retain the source and scope of every
match rather than flattening hard, automatic and initramfs-only policies into one boolean.

**Configuration simplification.** Prefer `edpm_kernel_args` for per-NodeSet image-mode
policy. Accept a booted kernel-enforced blacklist without requiring redundant
`/etc/modprobe.d` or `/etc/dracut.conf.d` files. Automatic-loading-only policy can use
`rd.driver.blacklist` plus `modprobe.blacklist`; existing file-based policy remains valid
when its early-boot and running-host coverage is verified. Changing blacklist arguments
does not require rebuilding the OS image or initramfs, but it **does require a reboot**.
This does not relax D5's checks or supply missing VFIO modules/dependencies to the initramfs.

Example for a NodeSet with an image-owned NVIDIA artifact, pure static PF passthrough and
no FM or other NVIDIA-dependent host service:

```yaml
edpm_accel_drivers:
  driver_supply: image
  vendors:
    nvidia_gpu:
      enabled: true
      denylist_modules: [nouveau, nvidia]
  features:
    nvidia_mig:
      manage: false
edpm_kernel_args: >-
  module_blacklist=nouveau,nvidia
  modprobe.blacklist=nouveau,nvidia
  rd.driver.blacklist=nouveau,nvidia
```

The kernel-enforced argument is the decisive insertion barrier here; the other two make
userspace/early-boot policy explicit. Merge these with the NodeSet's existing arguments.
Consumer-owned VFIO selection, for example `vfio-pci.ids=<vendor:device,...>` and early
`rd.driver.pre=vfio-pci`, is separate and requires the needed VFIO payload. Blacklisting
alone does not bind devices. These module blacklists are host-wide, not per PCI address;
they cannot implement mixed host-NVIDIA and VFIO use on the same node. Dynamic/FM-assisted
flows leave the host driver available and use the consumer's per-device handover instead.

**The booted kernel and injector image form a policy contract as well as an ABI contract.**
Reject staged deployments until reboot (D7, §10). Compare the selected injector module and
its required dependency closure with the **running** kernel arguments and the loader's
effective configuration before rendering/starting its unit. Inspect injector metadata and
configuration without executing the privileged native entrypoint. If that entrypoint needs
additional modules or daemons, its documented contract and qualification must cover them;
do not claim complete loader validation from the primary module name alone.

Matching OS/per-vendor injector digests and `vermagic` are insufficient when
`module_blacklist=nvidia` prevents the injector from loading `nvidia`, or VFIO pre-binding
removes the GPUs that its health check/FM expects. Treat those as **boot-policy conflicts**,
not missing artifacts or a reason to rebuild a compatible injector. Recheck the relevant
policy at every injector startup as well as deploy time: kernel arguments can change without
changing the kernel release or either image digest. Future BLS entries and requested
`edpm_kernel_args` are desired state, not proof that the current kernel permits injection.

Diagnostics must name the module, declaration, conflicting argument/configuration source,
running kernel and injector identity, and advise changing the NodeSet policy or selected
supply, applying kernel arguments through `edpm_kernel`, and rebooting before retrying.
Never remove denylist entries, unbind devices or restart a live driver to repair this
automatically. Report only relevant policy arguments, not the entire potentially sensitive
kernel command line, alongside the artifact identities and pass/fail/skip evidence (B8).

**Sources for parameter semantics:** [Linux kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)
(`module_blacklist`), [kmod configuration parser](https://raw.githubusercontent.com/kmod-project/kmod/master/libkmod/libkmod-config.c)
(`modprobe.blacklist`), [dracut command-line documentation](https://dracut-ng.github.io/dracut.html)
(`rd.driver.blacklist`, `rd.driver.pre`), and [Red Hat KCS 6978452](https://access.redhat.com/solutions/6978452)
(verified distinction between `module_blacklist` and `modprobe.blacklist`; listed applicability
is RHEL 7–9, so this is semantic background rather than a RHEL 10/RHOSO support claim).

### D22 — Authoritative configuration ownership contract

This unreleased WIP defines one current configuration contract, reflected in the
runtime argument schema. Fold design changes into that contract directly, without
compatibility aliases or migration machinery for earlier drafts. Keep implementation
mechanics and developer test instructions in this specification; the role RST covers
user configuration, operational behavior and GPU consumption choices.

| Inputs | Meaning and owner |
|---|---|
| `driver_supply`, `vendors.*.enabled` | One supply route, sequential processing of every enabled vendor. At least one enabled vendor is required. Omit `accel-drivers` from NodeSet `spec.services` when unused; this preflight failure leaves injector boot activation untouched. |
| `bootc.expected_*`, `strict`, signature/initramfs requirements | Acceptance criteria. They compare artifacts/booted state and never select a kernel, build an image or configure the native loader. OS-image expectations are rejected on mutable hosts. |
| `vendors.*.module`, `vendors.*.expected_driver_version` | Per-vendor artifact expectations, checked against that image and its contract. They are not loader commands. |
| `denylist_modules` | Image supplies validate effective policy; package mode applies unload/blacklist operations. Conflicts with required injector modules fail. |
| `vendors.*.injector` image, unit name, approved mounts, `before` | Per-vendor own-service deployment controls. `before` changes only the injector's ordering; other services remain entirely owned by their roles. |
| `features.nvidia_mig.manage/geometries`, package `kernel_pin` | Explicit mutating operations. MIG currently includes VF creation; empty/short geometry lists clean up owned state. False management is hands-off, not removal. |
| RPM repository versus custom URL | Mutually exclusive package sources. Image routes reject package-install declarations, including on mutable hosts. |
| Image-owned readiness | Runs only inside the injector and validates its supporting daemons. Failure is fatal; no host fallback for this check. |
| User-space compatibility | Automatic container-first/host fallback, independently of fixed-owner daemon readiness. Non-NVIDIA images declare a source-local probe in their contract. |
| Report identities and sources | Observations, not requested control values. The saved loaded identity describes successful startup; the deployment report rechecks current owned-service readiness. |

The image label `io.openstack.edpm.accel-drivers` is JSON with `version: 1`,
`module`, `module_root` and a nonempty absolute-executable `readiness` argv list.
Optional `required_modules`, `userspace_check` and `mount_targets` default to empty
lists. A non-NVIDIA image must provide `userspace_check`. Approved mount targets are
exact read-only destinations; module trees remain protected. The native image command
must be present. Unknown versions, malformed fields or a primary-module mismatch fail
before starting the loader. Readiness probes are producer-owned read-only commands.

#### Module expectation, image root and resolved filename

`Select the vendor module expectation` in `tasks/prepare_injector.yml` selects a **module
name**, not a file or a loader instruction. `vendors.<vendor>.module` remains a
public acceptance criterion. There is no duplicate `vendors.<vendor>.injector.module` input
and no user-supplied `module_path`; the image owns its module-tree layout.

The implemented data flow is:

1. `tasks/setup_config.yml` recursively merges user configuration with role defaults
   and collects enabled vendor keys. Common preflight rejects an empty enabled list
   without boot cleanup; omit the NodeSet service when it is not needed. The defaults are
   `vendors.nvidia_gpu.module: nvidia` and `vendors.amd_gpu.module: amdgpu`.
   Enabling one of these vendors without specifying `module` retains that default;
   an explicit vendor `module` replaces the expectation, not the image's loader.
2. Both injector preflight and deployment loop over the complete enabled-vendor list
   with `vendor_name`. The selection task sets `_edpm_accel_drivers_expected_module`
   from `_edpm_accel_drivers_config.vendors[vendor_name].module`. It never selects the
   first vendor globally or discovers a loader command. Prepared artifacts and results
   are stored by vendor; each new deployment iteration restores only that vendor's
   context and resets transient loaded identity, preventing last-vendor state leakage.

3. The role inspects the selected immutable image and passes that expectation to
   `files/module_policy.py::inspect_image_contract`. The OCI label's `module` must
   equal the expected vendor module; mismatch fails before the native loader starts.
   The role does not silently adopt the image's module name or infer the vendor from it.
4. The validated label supplies `module_root`. `tasks/prepare_injector.yml` passes it as the
   internal `_edpm_accel_drivers_module_root` to `tasks/validate_module.yml`, together
   with the expected module name. Internal task variables are derived values, not
   additional public configuration options.
5. `validate_module.yml` runs `modinfo` in a read-only inspection container using
   the pinned image ID, without executing the native loader. It passes
   `-b <image-contract.module_root> -k <booted-kernel-release> -F <field> <module>`
   for `filename`, `version`, `vermagic` and `sig_key`. Thus the actual artifact
   path is discovered from the image's module index and recorded as
   `_edpm_accel_drivers_module_info.filename`; it is not an input named `module_path`.
   Missing/unresolvable metadata fails validation rather than falling back to the
   host module tree or another module.
6. Deployment uses the image's native entrypoint/CMD. Neither the selected name nor
   the inspected root reconfigures that loader; the image producer must make the
   declared contract agree with its implementation. Subsequent loaded-module and
   image-owned readiness checks verify runtime state independently (D20, H4).

For example, enabling `nvidia_gpu` alone yields expectation `nvidia`. An injector
label declaring `module: nvidia` and `module_root: /opt` is checked using
`modinfo -b /opt -k <booted-release> -F filename nvidia` inside that image. Its indexed
module tree is `/opt/lib/modules/<booted-release>/`; the returned filename may be
`/opt/lib/modules/<booted-release>/extra/nvidia.ko`. The exact filename is discovered,
not prescribed by the role. A label naming `amdgpu` fails the expectation check;
a label naming `nvidia` with no resolvable artifact fails the metadata check.

Policy data/helper updates are not included in the own Quadlet's configuration hash.
Revalidation of an unchanged healthy injector checks policy, the recorded module family,
image identity and readiness without restarting it. Actual image/mount/ordering changes
remain own-service lifecycle changes. The no-enabled-vendor preflight error leaves
existing boot activation unchanged. Ownership-checked vendor driver-validation or
injector-deployment failures retain next-boot-only inhibition for that vendor;
only explicitly host-scoped validation can affect all injectors. Clear that scope
before preparing report results, writing reports or performing MIG/SR-IOV runtime
preflight/reconciliation. Failures in those phases preserve every vendor's boot
activation, even when the runtime helper discovers a new readiness failure.

## 5. Task breakdown

Legend: each task lists **files**, the **change**, and **verification**. Tasks are executed
in order; groups A–E are one PR, F is the same PR's test half, G and H are follow-ups
(D11/PR 5 is a separate optional PR).

### Group A — Dispatcher + hard rejects (no behaviour change on RPM hosts)

- [ ] **A1 — Dispatch by explicit supply and preserve ownership.**
  Files: `tasks/main.yml`, `tasks/deploy.yml`, `tasks/setup_config.yml` and
  `tasks/validate_sources.yml`. Follow D1: validate declarations and platform
  compatibility, then use package, image or injector actions. On bootc, failure
  handling affects only the owned injector's subsequent boots. Before-listed units
  are never probed or modified. Mutable package defaults remain unchanged; selecting
  a mutable-host injector now requires explicit `driver_supply: container-injected`.
  Verify platform defaults, incompatible/inactive declarations, no-enabled-vendor
  rejection without boot cleanup, and unchanged package scenarios. No FM host-service
  branch is introduced.

- [ ] **A2 — Reject `kernel_pin` on bootc with an actionable message.**
  Files: `tasks/main.yml` (pre-check), `tasks/kernel_pin.yml` (defensive assert).
  Change: `assert` that `not _edpm_accel_drivers_bootc` when
  `kernel_pin.enabled | bool`; message must say the kernel is an image property and point to
  `bootc.expected_kernel`.
  Verify: new negative molecule case asserts the failure message.

- [ ] **A3 — Guard the download/cache entry point.**
  Files: `tasks/download_cache.yml`.
  Change: skip when bootc (mirrors `roles/edpm_download_cache/tasks/packages.yml:80-88`
  which already skips the accel packages path on bootc; the role's own entry point is
  currently unguarded).
  Verify: `molecule/download_cache` still passes; a bootc-true run is a no-op.

- [ ] **A4 — Reject `.run` and DKMS in bootc mode (technical + policy split).**
  Files: `tasks/download_from_custom_url.yml`, `tasks/dkms_restrictions.yml`.
  Change: in `dkms_restrictions.yml`, resolve `_edpm_accel_drivers_is_dkms` to
  `false` on bootc only *after* adding the two distinct asserts from D2 (technical first,
  policy second) so failure messages stay unambiguous; add the bootc technical assert to
  the `.run` path too. Message wording matters: the bootc assert must say *image mode cannot
  host runtime module builds* (and that the module must be baked as image content) — it must
  **not** claim that RHEL forbids DKMS, because it does not (D2); the RHOSO policy sentence
  stays with the policy assert.
  Verify: unit-style molecule cases for both messages.

### Group B — `validate_bootc.yml` (the core deliverable)

This group is the **denominator checker**: B2-B5 + B7 map one-to-one onto §1.2.1 rows 1-4 and
9, and B8 closes the loop by identifying *which* family member is being validated (D17/D18).
B9 and B10 sit outside the denominator: they dispatch on the *declared* supply route and, for the
injector, deploy the service — they add no new image requirement. That is what keeps validation
honest — it validates the *contract* that image build
automation satisfies, not an arbitrary package list.

- [ ] **B1 — Vendor preflight and minimal host facts.**
  Files: `tasks/setup_config.yml`, `tasks/failure_handler.yml`, `tasks/validate_bootc.yml`.
  Require at least one enabled vendor before supply validation and host inspection.
  A no-vendor failure advises enabling the intended vendor or omitting `accel-drivers`
  from NodeSet `spec.services`; propagate the failed deployment without creating,
  modifying or removing boot-inhibition state. Gather minimal host facts only after
  valid participation. Verify the exception for all supplies/platforms and retain
  bootc cleanup for unrelated configuration, artifact and readiness failures.

- [ ] **B2 — Driver presence + version assertions (name-independent, D12).**
  Files: `tasks/validate_bootc.yml`.
  Change: for each enabled vendor, **resolve the module for the running kernel**
  (`modinfo -n <family>`; fail if the family is absent) and read the version from the
  installed driver's own reporting (`modinfo -F version`, or `nvidia-smi --query-gpu=driver_version`
  when the module is loaded) — **do not** hardcode `nvidia-driver` / `kmod-nvidia-open` /
  `amdgpu-dkms` (D12; `rhel-drivers` picks the set, and no KB article confirms any fixed
  name). Assert version matches `vendors.<vendor>.expected_driver_version` when set, regardless
  of strictness; otherwise report the observed version without an expected-version comparison.
  Verify: molecule positive (mock RPM installed in `prepare.yml` under a *deliberately
  non-obvious* package name, to prove the check is name-independent) and negative
  (`expected_driver_version` mismatch). Expectations are chosen by
  the artifact driver profile (D13), so a vGPU node is not judged against the datacenter stack.

- [ ] **B3 — Provenance assertions (D3).**
  Files: `tasks/validate_bootc.yml`.
  Change: `rpm -qf` on the resolved kmod path
  (`/usr/lib/modules/$(uname -r)/*/nvidia*.ko*`), assert it is owned; assert
  `dkms`/`akmods` not installed; assert `modinfo -F sig_key` non-empty when
  `require_signed_module | bool`.
  Verify: negative case with a hand-copied unsigned module → fails with provenance message.

- [ ] **B4 — Kernel / vermagic assertions (D4).**
  Files: `tasks/validate_bootc.yml`.
  Change: compare `uname -r` to `bootc.expected_kernel` (when set) and
  `modinfo -F vermagic` to the running kernel.
  Verify: negative case with mismatched `expected_kernel`.

- [ ] **B5 — Initramfs consistency (always) + presence (opt-in) — D5.**
  Files: `tasks/validate_bootc.yml` — **clone the task sequence of
  `roles/edpm_ddp_package/tasks/validate_bootc.yml`**, don't paraphrase it: resolve `uname -r`,
  set `/usr/lib/modules/<k>/initramfs.img`, `stat` it (exists/regular/non-empty), `sha256sum`
  the on-disk module, `lsinitrd -f <module path> <initramfs> | sha256sum` the extracted copy,
  then a single `assert` on `rc` and digest equality.
  Change: run the **consistency** comparison unconditionally whenever the driver payload is
  present in the initramfs (a mismatch means dracut was not re-run after the driver was
  installed, or the wrong kernel directory was rebuilt → fail); enforce **presence** only when
  `bootc.require_initramfs_payload` is true. Failure text follows the DDP voice: "bake it into
  the image, switch to that image, and reboot. The role does not rebuild initramfs on bootc."
  Verify: four molecule cases against a `cpio`-built fake initramfs (the pattern in
  `roles/edpm_ddp_package/molecule/bootc/prepare.yml`, `pkg_extras: dracut cpio`): (a) payload
  present and matching → pass; (b) payload present but with stale bytes → fail with the
  consistency message; (c) `require_initramfs_payload: true` and payload absent → fail with the
  presence message; plus (d) no payload and flag false → pass silently.

- [ ] **B6 — Final "validation scope" report.**
  Files: `tasks/validate_bootc.yml`.
  Change: `debug` summary stating exactly what was and was not validated (artifacts only,
  no hardware/NIC acceptance) — mirrors the DDP role's closing message, avoids false
  confidence in support escalations.

- [ ] **B7 — Denylist-aware boot-policy validation (denominator rows 4/6, D14, D21).**
  Files: `tasks/validate_bootc.yml`, shared policy-check logic used by injector startup,
  `tests/test_accel_drivers_bootc.py`, and bootc molecule scenarios.
  Change: replace the unconditional vendor-module blacklist rejection with D21's policy:
  * validate all enabled vendors' `denylist_modules`; preserve the NVIDIA `nouveau` guard,
    allow declared `nvidia`/`amdgpu` suppression, and detect required-module contradictions;
  * read booted `/proc/cmdline` and effective module configuration; parse `module_blacklist`,
    `modprobe.blacklist` and `rd.driver.blacklist` with their distinct scopes;
  * accept sufficient kernel-argument policy without demanding image-baked blacklist files;
    retain existing file-based paths when their effective coverage is verified;
  * check injector module/dependencies against booted restrictions before startup, including
    the injector's own module configuration; explicit loading must not bypass declared intent;
  * leave VFIO ownership to the consumer: expected static pre-binding is not a blanket
    failure, but it conflicts with an injector/host feature that requires those GPUs;
  * retain artifact/ABI/signature checks for the selected supply even when a module is
    intentionally disabled. Keep actual loading/binding acceptance separate (D7, H4).
  Verify: F7 and §6 cover positive static-passthrough cases, kernel-only policy, unexpected
  suppression, missing expected policy, injector conflicts, and booted-versus-requested state.
  Failure messages identify the source and required reboot rather than always requesting an
  OS-image rebuild.

- [ ] **B8 — Artifact identity and validation evidence.**
  Files: `tasks/validate_bootc.yml`, `tasks/report.yml`.
  Compare the booted OS identity with `bootc.expected_image` when configured and fail
  mismatches independently of strictness. Report actual OS/injector identities, module
  metadata, effective policy, the image-owned contract and revalidated owned-service
  readiness. The loaded identity and user-space source are observations, not inputs.
  Hardware/profile qualification and certificates are supplied by image-build/H4/H5
  workflows, not inferred from this runtime report; `certified` remains false.

- [ ] **B9 — Explicit supply dispatch and validation (D19, D22).**
  Files: `tasks/setup_config.yml`, `tasks/validate_sources.yml`, `tasks/validate_bootc.yml`.
  `driver_supply` selects package installation, bootc image validation or injector
  deployment. Defaults depend only on host platform, never image-reference presence.
  Reject package mode on bootc, image mode on mutable hosts, conflicting package URLs,
  inactive injector declarations and unverifiable OS-image expectations.
  Image supply validates baked artifacts; injector supply validates OS cleanliness,
  image contract and kernel/module policy. No enabled vendor is a preflight failure,
  not a skip path; leave existing injector boot configuration untouched for that
  failure. Strictness controls reference pinning, not required checks or support claims.
  Verify both platform defaults, explicit overrides, invalid cross-mode inputs,
  competing module payloads and no-vendor rejection. Without the NodeSet service,
  the role is not invoked. No supply is inferred from loaded state or tool availability.

- [ ] **B10 — Own the injector service, preserve other roles' boundaries (D20, D22).**
  Files: `tasks/prepare_injector.yml`, `tasks/injector.yml`, the own Quadlet
  template and `files/module_policy.py`.
  1. Validate the explicit supply selection, image identity and image-owned versioned
     loader contract against each enabled vendor's module expectation. Inspect
     actual module metadata; compare its release token with the booted kernel.
  2. Read the previous successful-start record before considering the requested module.
     Reject a module-family/image change while the previous module is loaded, including
     when the newly requested module is absent. Preserve the current service on failure.
  3. Validate desired module policy without applying it. Store validated policy separately
     from the container deployment hash. A policy-only change must not restart the same
     healthy injector; revalidate that injector in place after updating its policy.
  4. Render and deploy only the accelerator injector's Quadlet. `injector.before` creates
     ordering edges in this unit only. No drop-in, readiness gate, service-state query,
     dependency injection or lifecycle operation targets libvirt, Nova compute or any
     other listed external unit. B10 verifies only the accelerator-owned service.
  5. Complete startup only after the image's fixed readiness probe succeeds, followed by
     container-first/host-fallback user-space checks. A daemon readiness failure is fatal
     and cannot be converted to host-tool fallback. Record actual loaded identity and
     observed user-space source; keep vendor daemon lifecycle inside its native owner.
  Verify: immutable image changes require an absent old/new supplied module; loaded-family
  changes fail before service replacement; policy-only changes preserve container ID and
  start time; own readiness remains mandatory; external unit files/states are untouched.
  Clear vendor failure scope after owned-driver readiness succeeds and before
  result aggregation or runtime dispatch. Limit failure inhibition to driver
  validation/deployment; reporting and MIG/SR-IOV work never inhibit injector boots.
  Failure cleanup never stops live work.

### Group C — MIG / SR-IOV enablement on bootc

- [ ] **C1 — Preflight asserts for runtime tooling.**
  Files: new preamble in `tasks/nvidia_mig_partitioning.yml`.
  Change: assert `nvidia-smi` and `/usr/lib/nvidia/sriov-manage` exist when
  `features.nvidia_mig.manage | bool`; message names the packages that must be baked.
  Check managed tools only during runtime preflight/dispatch, after injector
  startup has validated driver-compatible user space. Keep failure scope `none`
  throughout runtime preflight and reconciliation, including runtime helper
  readiness rechecks. Preserve all injector boot activation on runtime failures.
  Verify: negative cases for missing tools in both sources, GPU discovery,
  partition/VF setup and helper failures; report the original error without
  creating or changing boot-inhibition state.

- [ ] **C2 — Verify unit installation paths are bootc-legal.**
  Files: `tasks/nvidia_mig_partitioning_gpu.yml`, `nvidia_mig_partitioning_cleanup.yml`,
  `templates/*.j2`.
  Change: none expected (all `/etc/systemd/system` + `systemctl`), but confirm no writes to
  `/usr/lib/systemd/system`, and confirm `daemon_reload` behaviour in the molecule bootc
  scenario.
  Verify: molecule `bootc` + MIG converge installs `.service`/`.path`/`.target` and
  enables them.

- [ ] **C3 — Document the immutability trade-off.**
  Files: docs (see E2).
  Change: note that `/etc/systemd/system` units are host state (not image state) and are
  therefore lost on node reprovision; offer "ship units in the image" as a follow-up if
  immutability parity is required.

- [ ] **C4 — Verify image-owned vendor readiness without owning FM.**
  Files: `files/module_policy.py` and image contract fixtures.
  Run the image's fixed readiness probe inside the injector and reject its failure
  before trying user-space fallback. The image producer includes FM checks when
  required. No host FM service is inspected or managed by this role; host service
  owners and H4 qualify image-supply fabric readiness. Test that an unhealthy injector
  daemon cannot be hidden by compatible host user-space tools.

### Group D — Defaults, argument spec, metadata

- [ ] **D1t — Add the `bootc` block to defaults.**
  Files: `roles/edpm_accel_drivers/defaults/main.yml`.
  Change: exactly as in D8.
- [ ] **D2t — Mirror the ownership contract in argument specs.**
  Expose the top-level explicit supply selector, vendor participation/module expectation,
  existing image-supply acceptance criteria and own injector image/name/mount/ordering
  controls. Remove redundant enablement, module/root/kernel, command and health overrides.
  Do not expose FM activation/provider or driver-profile knobs. Document which fields
  validate state, which mutate owned state, and which are observations (D22). Signature
  metadata checks do not claim key trust. Mutable package denylist enforcement remains
  distinct from read-only image-supply policy validation. Geometry cleanup is an explicit
  mutating operation; disabling management leaves existing state untouched.

- [ ] **D3t — Declare EL10 support.**
  Files: `roles/edpm_accel_drivers/meta/main.yml`.
  Change: `galaxy_info.platforms` gains `versions: ['9', '10']`.

### Group E — Documentation

- [ ] **E1 — Role page.**
  Files: `docs/source/roles/role-edpm_accel_drivers.rst`.
  Change: new "Image mode (bootc)" section: two-mode contract, what must be baked, the
  variable table (including `driver_supply`, `expected_image` and image contract metadata), failure
  semantics, how the role identifies the running family member, and the explicit
  "validation-only, no hardware check" caveat, and the one thing on bootc where the role *acts*
  rather than validates: it renders and starts the injector service. Include `driver_supply` with
  its three values and, for `container-injected`, what the role does — prove the image is clean,
  then deploy a digest-pinned privileged quadlet unit ordered `Before=edpm_libvirt.target edpm_nova_compute.service`, record
  `certified: false`, enforce input-reference strictness (D19, D20) — plus what it does **not** do: no `vfio-pci`
  binding, no user-space injection, and no publishing, signing or certifying of the injector image.
  Give the operator-visible consequences: a new `edpm_accel_driver.service` unit, where its logs
  are, and how to tell "injector failed" (`systemctl status`) from "wrong image" (the report).
- [ ] **E2 — Playbook page (missing today).**
  Files: new `docs/source/playbooks/accel_drivers.rst` (+ entry in
  `docs/source/playbooks.rst`), **structurally parallel to
  `docs/source/playbooks/select_kernel_ddp_package.rst`**, including its two load-bearing
  sentences adapted to this role: (a) "in image mode on bootc hosts, the role validates the
  driver baked into the image and the matching payload in the currently running kernel's
  initramfs; it does not install packages, run dracut, or reload the driver"; (b) "for image-mode
  bootc customization and image-build verification, see `dev-docs/bootc.md`. Runtime role
  validation does not customize the image." Keeping the two pages the same shape is what stops a
  second, divergent customization story from appearing.
- [ ] **E3 — Image-build contract in the specification; user-facing pointer.**
  Files: this specification (D5/D13/D16, H1/H3) and the role RST. Keep the detailed
  build recipes, loader contract, validation algorithms, state files and developer
  test instructions here, cross-referencing `dev-docs/bootc.md` and the Image Mode
  Containerfile. The RST gives configuration examples, supported image prerequisites,
  denylist/kernel-argument guidance, the GPU mode table and operational limitations,
  with a pointer here for implementation details.
  Specification content: state plainly that the driver is **image content supplied by RHEL 10 and installed by
  the release image build** for the release's pinned kernel (§1, D16); a site only adds driver
  content when it extends the image (vGPU vendor package, AMD, or a site-built kmod) and must
  stay on that same kernel. Distinguish **artifact availability from runtime use**:
  MIG/VF/FM flows need the host driver; pure static PF passthrough without FM intentionally
  suppresses it. Both retain `nouveau` suppression, which may be supplied by kernel
  arguments rather than image files (D21). Then list what
  the image must contain — **as the numbered denominator checklist of §1.2.1**, one item per
  row, so an image (or a build pipeline) can be reviewed against the same list the role
  validates:
  * RHEL 10.1+ Red Hat-channel members on a GPU-less builder:
    `dnf install -y rhel-drivers && rhel-drivers install --force <nvidia|amdgpu>`.
    Use the selected driver name, not auto-detection, and require `--force` whenever the
    local hardware-compatibility checks cannot pass (KCS 7134876, D11). Naming the driver
    alone is sufficient only when those checks succeed in that build environment. The
    vGPU member uses its separate vendor-host-driver installation path (H1), not this command.
    In either path, assert that the intended profile's module actually resolves for the
    image kernel and passes RPM ownership, signature/vermagic and initramfs checks;
    `--force` does not waive any of those checks or hardware qualification;
  * AMD: ROCm user space is a **separate** install (`dnf install rocm rocm-devel`);
  * show D21's kernel-argument route first: `module_blacklist` for kernel-enforced suppression,
    `modprobe.blacklist` for kmod policy, and `rd.driver.blacklist` for initramfs policy;
    explain their different strengths and the reboot requirement. File-based blacklist/
    dracut drop-ins are an alternative, not mandatory just to express loading policy;
  * **the customization recipe is the DDP recipe, not a new one**: point at `dev-docs/bootc.md`
    (its worked DDP example) and give the accelerator form of the same step — `dracut --force
    --add-drivers <module> … "${modules_dir}/initramfs.img" "${kver}"` for **every**
    `/usr/lib/modules/*` directory, kver explicit (never `uname -r` in a build container), then
    `bootc container lint`. State that this is only needed when the driver must be live in early
    boot (vGPU / early KMS), that the role never rebuilds an initramfs on bootc, and that a
    half-rebuilt initramfs is caught by validation (D5);
  * **one image per driver flavor, never per passthrough mode** (D14): select the denylist
    and boot policy per NodeSet. Static PF passthrough without FM may blacklist `nvidia`
    and pre-bind to VFIO; host-driver modes leave it available. Show the declared denylist
    alongside matching kernel arguments and explain why a NVIDIA-loading injector conflicts
    with the static policy (D21). Dynamic `vfio-pci` handover remains consumer-owned; give its teardown requirement
    (`nvidia-persistenced` and Fabric Manager released, no live CUDA context) plus the
    older-architecture FLR caveat with the reboot/boot-time-binding fallback;
  * rebuild affected initramfs payloads when image contents change (D5), then run
    `bootc container lint`; kernel-argument-only policy changes need a reboot, not dracut;
  * optionally `nvidia-persistenced` / `/usr/lib/nvidia/sriov-manage` (MIG/SR-IOV runtime,
    Group C);
  * **`nvidia-fabricmanager` is always baked, and shipped *not enabled*** (D15): required for
    HGX/NVSwitch (NVLink partitioning, static FM partitioning), optional for MIG, must not run
    on standard-PCIe PF or plain compute nodes. Its image or service owner controls activation; document the **ordering invariant** — for HGX the service must be
    up *before* any FM-partition/passthrough bind, so a consumer unit needs
    `After=nvidia-fabricmanager.service`;
  * **vGPU hosts are the other flavor** (D13/D14): the host carries the vGPU host driver
    (AIE/GRID vGPU Manager) instead of the datacenter driver, and guests carry their own
    guest drivers. Document that the flavor is chosen by **node role** (bare-metal container
    GPU workloads vs vGPU VMs) — because the vGPU host driver cannot run host-side CUDA, a
    mixed cluster needs both flavors, from the same build pipeline with one build argument —
    and that neither flavor is a passthrough-mode variant;
  * **the family and its members** (D17): a table of `edpm` (default, no accelerator stack),
    `edpm-gpu-nvidia-datacenter`, `edpm-gpu-nvidia-vgpu`, `edpm-gpu-amd` — one row per member
    with vendor, profile, what it adds over the default image, which consumption models it
    serves, and which SKUs it is qualified on. State that the members share one skeleton so they
    cannot drift, that the **default image carries no driver at all**, and that all members obey
    "one image per (vendor, flavor), never per passthrough mode" (D14/D17). Add the
    **certification checklist** (D18 clauses C1-C9) as the reviewable form of this section, and
    say plainly that a site/partner/OEM image is accepted by *satisfying the checklist and
    producing a Tier-2 report*, not by asking for a rebuild;
  * RHEL 10.1+ signs the OSS driver into the kernel trusted keyring → no MOK enrollment is
    needed. KCS 7148400 stays a *technique* reference (Unverified, MicroShift TP) for the
    exact build steps — dracut drop-ins, explicit driver argument, lint — which is what this
    plan adopts; support for the RHOSO combination rests on §1/D16, not on that article.
- [ ] **E4 — Initial feature documentation.**
  Files: `docs/source/roles/role-edpm_accel_drivers.rst`.
  Describe the current unreleased feature directly, without draft-API upgrade steps
  or instructions to reconcile artifacts from earlier designs. Describe
  controls and expectations separately: explicit supply/vendor participation,
  expected booted artifact identity, image-owned loader/readiness metadata, and
  role-owned MIG/SR-IOV operations. The selected image's producer owns profile/FM
  requirements; external service owners configure and order their own services.
  No role-generated dependency fragments belong to libvirt/Nova or other consumers.

### Group F — Testing & CI (in-repo)

- [ ] **F1 — New `molecule/bootc` scenario.**
  Files: `roles/edpm_accel_drivers/molecule/bootc/{molecule.yml,prepare.yml,converge.yml,verify.yml,expect-validation-failure.yml}`.
  Change: `molecule.yml` uses `ubi10/ubi-init` + `pkg_extras: cpio` (pattern from
  `roles/edpm_ddp_package/molecule/bootc/molecule.yml`); `prepare.yml` includes
  `molecule/common/test_deps` with `test_deps_bootc_fact: true` (already supported,
  `molecule/common/test_deps/defaults/main.yml:26`) and installs the mock driver RPM built
  from the existing `test_package/mock-nvidia-driver.spec`.
  Verify: scenario green; asserts validation passes and MIG units get installed.
- [ ] **F2 — Negative scenarios.**
  Files: `molecule/bootc/expect-validation-failure.yml` cases for: missing driver,
  version mismatch, unsigned module, `kernel_pin` requested, `.run`/DKMS requested.
- [ ] **F3 — Vagrant stub.**
  Files: `roles/edpm_accel_drivers/molecule/bootc_vagrant/molecule.yml` with
  `test_sequence: []` — matches the repo convention
  (e.g. `molecule/nvidia_repo_vagrant/molecule.yml`).
- [ ] **F4 — Confirm Zuul coverage.**
  Files: `zuul.d/jobs.yaml` (job `edpm-ansible-molecule-edpm_accel_drivers`, lines 24-32).
  Change: no change expected if the job enumerates scenarios from the role's `molecule/`
  dir (verify; if it uses an explicit list, add `bootc`). Confirm ansible-core 2.19+
  compatibility (cs10 job) — no truthy-string conditionals, no double templating.
- [ ] **F5 — Family conformance job (Tier 1, D18).**
  Files: CI job in whatever repo hosts the image build (this role's CI only if the build lands
  here).
  Change: run the Tier-1 structural checks over **every** family member and over a deliberately
  broken image (driver removed, shared-image defaults force a per-mode `nvidia` blacklist,
  `nvidia-fabricmanager` enabled by default,
  module unsigned), so the *checker* is tested as well as the artifacts. Cheap because it needs
  no hardware and no bootc boot.
  Verify: the four broken images fail with the clause that failed (C1-C11), the good ones pass.
- [ ] **F6 — Injected-route coverage (D19).**
  Files: `molecule/bootc/` (B9's four cases) plus one **cross-mode negative**.
  Change: the cross-mode negative is the important one — an image that is *clean* (no driver) must
  still **fail** in `driver_supply: image` mode with "bake the driver into the image", and an
  image that *carries* a driver must fail in `container-injected` mode. The two modes must never
  silently accept each other's images; that is the double-driver failure to prevent.
  Also cover the **service** half (B10/D20) in the same scenario: the unit is enabled and active
  after converge; a digest change with the module absent causes exactly one restart while
  unchanged injectors retain container ID and start time. A changed digest with the module already loaded
  fails before changing the unit/container, with either selected user-space source,
  and equal-version/different-digest cases. Simulate a maintenance reboot with the old
  injector inhibited, then require a fresh matching load and actual loaded-module/user-space
  agreement before role-owned runtime operations resume. A new container whose on-disk module looks correct
  but whose user space sees the old loaded module must fail readiness/version validation.
  The rendered unit carries `Before=edpm_libvirt.target edpm_nova_compute.service`, `--privileged` and
  `WantedBy=multi-user.target`; and failure inhibition affects only subsequent injector boots; a validated retry
  restores only this role’s inhibition and leaves administrator masks unchanged.
  Verify: each case hits its own message; the report in case (a) carries `certified: false`.

- [ ] **F7 — Denylist and boot-policy regressions (D21).**
  Files: `tests/test_accel_drivers_bootc.py` and the existing bootc molecule scenarios.
  Cover declared NVIDIA/AMD self-denylists; missing and unexpected suppression; kernel-only
  policy with no blacklist files; and the distinct hard/automatic/initramfs-only meanings.
  Extend the existing unconditional-blacklist regression into expected-versus-unexpected
  cases rather than deleting its protection against accidental policy conflicts.
  Exercise exact token boundaries, comma lists, canonical module naming, no trailing newline,
  ambiguous repeated arguments, and `modprobe --showconfig` including command-line blacklists.
  Verify a matching injector digest/vermagic still fails on a blocked module or dependency;
  host and container configuration differ; denylisted injector declarations fail before any
  service start; and requested future arguments never override booted `/proc/cmdline`.
  Test startup again with the same kernel release but changed policy, and assert diagnostics/
  report evidence identify the source without dumping unrelated kernel arguments. Keep live
  module loading, VFIO binding and hardware acceptance in H4, not unit-test claims.

### Group G — Policy enforcement backport

- [ ] **G1 — Provenance check for mutable hosts (follow-up PR).**
  Files: `tasks/dkms_restrictions.yml`, `molecule/nvidia_repo/*`.
  Change: after install, assert the module that loaded is RPM-owned and not DKMS-managed
  (`rpm -qf $(modinfo -n <family>)`, `rpm -q dkms akmods`), instead of inferring DKMS from
  `module_stream`/`package_name` strings. This closes the el10 "DKMS-based repo passes
  silently" gap and makes the policy assert effective. **Also reword the policy message**
  (D2): the claim is *RHOSO does not support DKMS-managed drivers* — RHEL itself documents a
  DKMS path (RHEL for NVIDIA guest, EPEL + `nvidia-open dkms`), so the current "not supported
  on RHEL systems" wording overstates it.
  Verify: el10 molecule run fails with a clear message when a DKMS-built module is present.
- [ ] **G2 — Deduplicate the two policy asserts into `tasks/validate_driver_policy.yml`.**
  Files: new shared include used by both modes (policy only; technical assert stays in the
  bootc path).

### Group H — Cross-repo follow-ups (tracked here, executed elsewhere)

- [ ] **H1 — GPU bootc image **family** build: one skeleton, N vendor-specific members.**
  Repo: `s2i-openstack-containers` / `edpm-image-builder` (whichever owns the EDPM bootc
  Containerfile at the time); site extensions reuse the same skeleton.
  Per D16 the kernel↔kmod pairing is created here; per D17 the output is a **family**, not one
  image.
  Change: one Containerfile skeleton parameterised by `--build-arg BASE_IMAGE=<release
  rhel-bootc>` and `--build-arg DRIVER_SOURCE=<nvidia-datacenter|nvidia-vgpu|amd>`, emitting one
  hardened member per (vendor, driver profile) plus the untouched default EDPM image that carries
  no accelerator stack. Select the installation path **before** common image finishing:
  * `DRIVER_SOURCE=nvidia-datacenter`: install `rhel-drivers` from AppStream, then use
    `rhel-drivers install --force nvidia` on a GPU-less builder; retain the Red Hat driver
    channel and the release-pinned kernel pairing (D11/D16, KCS 7134876).
  * `DRIVER_SOURCE=amd`: retain the Red Hat-channel path with
    `rhel-drivers install --force amdgpu`, after installing `rhel-drivers`, and install
    ROCm user space separately. The release's AMD supply/qualification gate remains §9.
    For both channel members, omit `--force` only when the build environment's hardware
    compatibility checks succeed; explicitly naming a driver is not a bypass (E3).
  * `DRIVER_SOURCE=nvidia-vgpu`: install the **vendor-supplied vGPU Manager host-driver
    package(s)** from the entitled vendor repository or approved package artifacts,
    outside the Red Hat driver channel. Supply a signed, prebuilt host module for the
    image's pinned kernel; do not substitute `rhel-drivers install nvidia`, a datacenter
    package, or a guest driver. Its `nvidia` host module must be installed in the image's
    kernel module tree and resolvable by D13's `modinfo -k <image-kernel> -n nvidia` check
    against that image, with RPM ownership identifying the vendor vGPU host package.
    Missing entitlement, host module, or matching prebuilt kernel payload fails the build;
    there is no silent fallback to the datacenter member or runtime DKMS.
  All members then use E3's common finishing and validation: required initramfs payload
  configuration, the **DDP-shaped dracut loop** — `for modules_dir in
  /usr/lib/modules/*; do kver=$(basename "$modules_dir"); dracut --force --add-drivers <module>
  "${modules_dir}/initramfs.img" "${kver}"; done` (explicit kver; `uname -r` inside a Containerfile
  reports the builder's kernel, not the image's) — `bootc container lint`, and
  then the strip step that makes the member *hardened* rather than merely "driver added"
  (no compilers, no `kernel-devel`, no installers, no `dnf` history — D17 rule 3). Publish each
  member under its own tag into the release namespace and register it in a **family manifest**
  (image ref → vendor, driver profile, base image, `k(R)`, driver version, qualified SKUs) that
  H2, H3 and the role's `bootc.expected_image` all read.
  This is the **artifact portion of §1.2.1 expressed as build steps** (rows 1-6 and 8).
  The skeleton stays mode-neutral; *vendor + driver selection* are build parameters, while
  effective loading/binding policy is a NodeSet deployment check (D21). Do not create
  per-passthrough-mode images by baking different `nvidia` blacklists or VFIO binding rules;
  apply those choices through NodeSet kernel arguments and consumer configuration instead
  (D14, D17). Offline CI records external policy checks as deferred, not passed.
  **Contract, not a recipe:** the pipeline must *check* its own output against §1.2.1 **and** the
  D18 Tier-1 clauses for **every** member (F5), so a non-conformant member never reaches a
  release. The role then re-checks the same rows per node (Group B) and reports the digest (B8),
  so drift between build and validation is caught in CI or at deploy time — never on a running
  compute node.
- [ ] **H2 — Operator-side guidance/validation.**
  Repo: `openstack-operator`, `config/services/dataplane_v1beta1_openstackdataplaneservice_accel_drivers.yaml`
  + CRD docs.
  Change: document that `accel-drivers` on a bootc NodeSet requires an
  `spec.baremetalSetTemplate.osBootcContainerImage` naming a **member of the image family**
  (D17) or a certified site build (D18) — the *default* EDPM image carries no accelerator stack
  and must fail loudly rather than boot a GPU-less node. Surface the per-NodeSet knobs that
  cannot be image content: the enabled vendors (which select the member together with
  the artifact driver profile, D13), the image/service owner’s FM policy (D15 — `enabled` on HGX/NVSwitch
  NodeSets, `disabled` elsewhere), and `bootc.expected_image` (D18 — the certified reference the
  node must be running). Optionally a webhook that warns when the service is enabled with
  `osImageType: bootc` and either no image is set or the image is not in the family manifest
  (H1), since that combination can only fail at deploy time.
- [ ] **H3 — Product docs.**
  Repo: `rhoso-customer-docs` / `dev-docs`.
  Change: "GPU on bootc" procedure that matches the supply model and the artifact shape.
  **Start with the selection table** — which family member for which node (D17): default `edpm`
  for no GPU; `edpm-gpu-nvidia-datacenter` for bare-metal CUDA, MIG, SR-IOV VF and full-PF
  passthrough; `edpm-gpu-nvidia-vgpu` for vGPU hosts; `edpm-gpu-amd` for AMD/ROCm — each with the
  consumption models it is qualified for and the note that **passthrough style is not part of
  the choice** (it is runtime state). Then the flow: pick the member → set it as
  `osBootcContainerImage` → set the artifact driver profile / the image/service owner’s FM policy /
  `bootc.expected_image` → declare denylist/kernel arguments → deploy and reboot → mode-aware
  verification (host-driver modes: `nvidia-smi`; static PF: expected suppression/VFIO binding;
  both: B8 policy evidence) →
  driver updates as **image updates**. State the caveats explicitly: (a) any *site-built* image must install the
  driver for the same kernel as the base image it starts from, with an explicit driver argument
  (`rhel-drivers` requires `--force <driver>` when local compatibility checks cannot pass in a
  build context); (b) the driver/kernel/**hardware** combination is qualified per SKU, per family
  member, not at deploy time; (c) AMD needs ROCm installed separately and has no settled supply
  route yet (§9); (d) one image carrying every vendor stack is *possible but not a supported
  shape* — say why in one paragraph (§1) so operators do not build it by accident.
  **Customization path for end users and vendors** (§1): the image may be customized, and the
  accelerator customization page must be written as the sibling of the DDP one — same
  `dev-docs/bootc.md` section, same dracut loop with an explicit kver, same "the role validates,
  it does not rebuild the initramfs" sentence — so a site learns one customization model for
  every EDPM role. Note explicitly that a customized image keeps the same contract and is
  validated by the same code, and that initramfs work is only needed for early-boot drivers.
  **Certification path for site/partner/OEM images** (D18): the C1-C10 checklist, the Tier-1
  offline checks (run it in your own CI, F5 harness), the Tier-2 run on the target SKU, and the
  report to attach to a support case — plus the boundary that certification is not a Red Hat
  support statement for a third-party kmod. Include D21's NodeSet denylist/kernel-argument
  examples and the reboot boundary; policy-only changes do not require a different image.
  Also state that **static pre-binding of GPUs to
  `vfio-pci` is not a universal prerequisite** (upstream dynamic Fabric-Manager-partition flows
  require the GPUs to be NVML-visible, §1.2) and that it is an upstream, not a
  Red-Hat-documented, procedure.
  Conversely — and this is the point operators most often get wrong — **"no `vfio-pci`
  binding" does not mean "no host driver"**: PF/VF and MIG/Fabric-Manager-partition passthrough
  still need the datacenter host driver and a `nouveau` blacklist; vGPU needs the vGPU host
  driver (AIE/GRID vGPU Manager) on the host and guest drivers in the guests.
  Finally, document the Fabric Manager split (D15): the image provides the package and its
  units, while their image/service owner decides activation and verifies required
  fabric readiness. The accelerator role exposes no FM lifecycle control and does
  not alter the owner's consumer dependencies (D15, D22).
- [ ] **H4 — Post-reboot loaded-state validation (candidate).**
  Design a follow-up that verifies `lsmod`/`nvidia-smi` *after* the bootc reboot, since the
  role intentionally cannot use `lsmod` at deploy time (D7). Naturally folds into the D18 Tier-2
  certification run, which happens on the rebooted node. For `container-injected` this is the
  check that closes D19's loop and it must therefore be versioned, not boolean:
  `/sys/module/<module>/version` equals the validated/declared version, the successful
  loaded identity matches the current boot ID/kernel/module/unit and pinned image ID,
  the running container uses that image, and the vendor user-space readiness/version
  check succeeds in the automatically selected source (container first, host fallback).
  Require `edpm_<unit>.service` active with startup completed. Validate
  artifact vermagic inside the injector using its own image-built module index: only
  its first whitespace-separated token must equal `uname -r`. Host `modinfo -n` may
  fail and is neither required nor accepted as proof of injection. No host module
  index mutation is needed. Absent modules, stale identities and residual old modules
  fail acceptance even if container artifact metadata matches (D20).
  Make acceptance mode-aware (D21): static PF passthrough expects denylisted NVIDIA modules
  absent, FM inactive and the intended devices owned by VFIO, not `nvidia-smi` success.
  Record relevant booted arguments with OS/injector identities. Exercise hard-blacklist
  refusal from the actual injector and the soft-blacklist/explicit-loader distinction on
  disposable test hardware; a policy-only reboot must be covered even when `uname -r` is unchanged.
- [ ] **H5 — Qualification records per family member × SKU.**
  Repo: whichever owns the release artifacts + `rhoso-customer-docs`.
  Change: keep the map *(image digest, SKU, driver version, kernel release) → qualified* per
  member, sourced from D18 Tier-2 reports, and publish the supported subset (D17 rule 6). This is
  what makes "vendor-specific hardened images" a support claim instead of a naming convention —
  and it is the only place where per-SKU statements are allowed to live.
- [ ] **H6 — Keep the injected route visible as "recognized, uncertified", and state who supplies
  the injector image (D19, D20).**
  Repo: none in this repo (support matrix / release notes / injector-image owner).
  Change: list the injector route in the support matrix with exactly that wording, and state what
  the role does about it — validates a clean image, deploys and orders a digest-pinned privileged
  unit (`edpm_accel_driver.service`), reports `certified: false`, and enforces D10's
  input-reference policy without a second supply-approval override. Also state
  what the role requires *from* the image owner: an `@sha256:`-pinned image providing the module
  for the release kernel with an image-built container module index, a long-lived
  entry point providing driver/user-space readiness, and a rebuild whenever the kernel
  moves. Host `modinfo -n` resolution is not part of that contract (H4).
  If the route is ever to become *supported*,
  that needs a product-owned artifact — injector images per release kernel, per-SKU qualification,
  and a stated position on skew at `bootc upgrade` — a product decision, not a role change.

---

## 6. Test matrix

| Scenario | Mode | Expectation |
|---|---|---|
| `default`, `nvidia_repo`, `amd_repo`, `amd_custom_url_rpm`, `nvidia_custom_url_rpm`, `download_cache*`, `kernel_pin` | package | unchanged, green |
| `nvidia_mig*` (3 scenarios) | package | unchanged, green |
| `bootc` (new, driver baked) | bootc | validation passes, MIG units installed, no dnf/dracut/grubby invoked |
| `bootc` + no driver baked | bootc | fails: "bake the driver into the image" |
| `bootc` + version mismatch | bootc | fails in both strictness settings; reference-policy relaxation does not bypass compatibility checks (D10). |
| `bootc` + unsigned module | bootc | fails with provenance message |
| `bootc` + signed kmod owned by an oddly-named package (e.g. `rhel-drivers`-chosen set) | bootc | **passes** — proves validation is name-independent (D12) |
| `bootc` + driver present but ROCm/user-space absent (AMD) | bootc | warns: kernel driver validated, user-space stack is out of scope |
| `bootc` + `method: rhel_drivers` requested | bootc | fails: local-system installer has no meaning on an immutable node (D11/D12) |
| `bootc` + `kernel_pin.enabled: true` | bootc | fails with "kernel is an image property" |
| `bootc` + `.run` / DKMS | bootc | fails with technical message (not the taint message) |
| `bootc` + `require_initramfs_payload: true`, payload absent | bootc | fails with the initramfs message (DDP voice: bake it, switch, reboot) |
| `bootc` + driver payload present in the initramfs but with **stale bytes** (dracut not re-run after the driver was installed) | bootc | fails the **always-on consistency** check: extracted SHA-256 ≠ on-disk module (D5) |
| `bootc` + payload absent, `require_initramfs_payload: false` | bootc | passes — presence is opt-in, consistency only applies to a payload that exists (D5) |
| `bootc` + NVIDIA enabled but no effective `nouveau` suppression | bootc | fails naming missing policy and its boot stage; offers `edpm_kernel_args` plus reboot rather than requiring image-baked files (B7, D21) |
| `bootc` + declared `image` supply but no driver artifact, including passthrough | bootc | fails artifact validation; intentional suppression does not waive the selected supply contract (D21) |
| vGPU profile selected but datacenter payload built | image qualification | image-build/H4 checks reject the wrong artifact family; this is not an unimplemented runtime profile knob (D13). |
| `bootc` + `driver_supply: container-injected` + clean image + valid declaration | bootc | **passes**, and the report records `driver_supply`, injector digest and `certified: false` (D19) |
| `bootc` + `driver_supply: container-injected` + a module also baked under `/usr/lib/modules` | bootc | fails: double-driver hazard — the image must be clean or the declaration is wrong (D19) |
| `bootc` + `driver_supply: container-injected` + `strict: true` + valid immutable reference | bootc | passes the reference-policy check without another override; all required supply checks still apply, and the report retains `certified: false` (D10, D19). |
| `bootc` + `container-injected`, converge with a valid declaration (service half) | bootc | the injector quadlet is rendered, enabled and **active**; unit carries `Before=edpm_libvirt.target edpm_nova_compute.service`, `--privileged`, `WantedBy=multi-user.target` (D20) |
| `container-injected` + external `before` references | bootc | only the owned injector contains ordering edges; no external drop-ins, service queries or lifecycle operations occur. Its own startup readiness must complete; consumers choose their own dependencies. |
| injector fails or is condition-skipped after reboot | bootc | fail owned injector readiness; role-owned runtime commands refuse to execute. Other roles own their consumer behavior, and running workloads are not stopped. |
| readiness record belongs to a previous boot or wrong module/image | bootc | owned injector checks reject stale identity; an old success file is insufficient. |
| clean host with no host `modinfo -n` resolution, matching container artifact plus live module/identity/user space | bootc | passes injection acceptance; host module index remains unchanged. Matching container metadata with an absent/wrong-version loaded module fails (D20, H4). |
| `bootc` + `container-injected`, changed resolved injector digest, supplied module absent | bootc | allowed update: exactly one restart of the changed vendor's injector service; unchanged injectors retain container ID and start time (D20) |
| `bootc` + changed injector digest while its module is loaded, either selected user-space source | bootc | rejects **before** unit replacement/container stop; old container and user space remain unchanged. Report old/requested identities and loaded version, require the D20 maintenance reboot, and prevent new user space being paired with the old module. Same-version/different-digest changes are also rejected. |
| `bootc` + already-loaded injector module with unknown supplying image identity | bootc | fails closed with maintenance-reboot guidance; a matching version string or on-disk module is not proof of the loaded artifact's identity (D20) |
| `bootc` + maintenance reboot with old injector inhibited, module absent, matching new injector | bootc | starts the new injector; actual loaded-module version agrees with the validated artifact and user-space readiness/version check before role-owned runtime operations resume (D20, H4) |
| `bootc` + new container user space but old module still loaded | bootc | fails loaded-module/identity validation before user-space fallback even if container artifact metadata passes; owned injector readiness fails (D20) |
| injector with valid container and host user space | bootc | selects the container first and records its source; host probing is unnecessary (D20). |
| container user space absent or incompatible; host candidate satisfies the loaded driver | bootc | automatically selects host user space, without a user flag (D20). |
| neither user-space candidate satisfies compatibility/readiness | bootc | fails with both reasons, publishes no successful identity and fails owned injector readiness (D20). |
| custom NVIDIA healthcheck succeeds but both candidates' nvidia-smi versions mismatch | bootc | fails; custom readiness cannot bypass loaded-module/NVIDIA user-space validation (D20). |
| MIG/SR-IOV requested; container lacks a required executable, host has the complete compatible tool set | bootc | selects host for the entire tool set; runtime dispatch rechecks and uses that source (D20). |
| injector startup after reboot, with no loaded-driver opt-in | bootc | loaded-state checks remain mandatory; image artifact validation retains its separate contract, and H4 hardware qualification remains separate (§9 item 13.c). |
| `bootc` + `container-injected`, `injector.image` given as a tag | bootc | requires `strict: false`; deployment always uses the resolved immutable ID. Required validation remains enforced, and the report records the input reference and resolved identity (D10, D19/D20). |
| `bootc` + `container-injected`, staged deployment awaiting reboot | bootc | rejects convergence until reboot; does not claim a pre-reboot staged-kernel compatibility check (D7, D20) |
| `bootc` + `container-injected`, startup the inspected module vermagic kernel release ≠ booted `uname -r` | bootc | refuses loading and reports both kernels ("injector provides modules for `<k1>`, booted kernel is `<k2>`"); node remains without the injected driver until a matching injector is deployed (D20) |
| `bootc` + `container-injected`, injector unit disabled on the node | bootc | fails with the "module will be gone after the next reboot" message; the role does not silently re-enable (D20) |
| injector daemon readiness fails, but host user space is compatible | bootc | fixed image-owned readiness fails before user-space fallback; no host FM service is created or managed. |
| `bootc` + clean (driver-free) image in `driver_supply: image` mode | bootc | fails with "bake the driver into the image" — the modes never accept each other's images (D19, F6) |
| datacenter profile selected but vGPU payload built | image qualification | reject the wrong artifact family during image qualification (D13). |
| `bootc` + `image` supply, valid artifacts, `denylist_modules: [nouveau, nvidia]`, matching booted blacklist args, static PF passthrough without FM/MIG | bootc | **passes policy validation** without blacklist files; consumer-owned VFIO pre-binding is valid, and hardware binding is checked separately (D21, H4) |
| `bootc` + `nvidia` suppressed but absent from the desired denylist | bootc | fails an unexpected-policy check, identifying whether the source is kernel-enforced, kmod or file policy (B7, D21) |
| `bootc` + AMD `amdgpu` explicitly/default denylisted, effective policy present, `image` supply and no amdgpu-dependent host consumer | bootc | **passes policy validation**; generic desired-policy handling, not a NVIDIA-only exception (D21) |
| `bootc` + expected suppression exists only as `rd.driver.blacklist` with no running-host policy | bootc | fails insufficient coverage after switch-root; early-boot policy alone does not satisfy whole-boot suppression (D21) |
| `bootc` + required `nouveau` suppression via booted `module_blacklist=nouveau`, no blacklist files | bootc | **passes policy validation**; kernel-enforced policy satisfies early and late insertion blocking (D21) |
| `bootc` + valid injector digest/vermagic but its module or a required dependency is in booted `module_blacklist` | bootc | fails **before injector start**, naming the kernel policy and injector identity; a privileged container cannot bypass the host kernel restriction (D21) |
| `bootc` + injector requests a module declared in `denylist_modules`, even with only `modprobe.blacklist` | bootc | fails conflicting intent before service creation; explain that explicit loading may technically work but violates the declared suppression contract (D21) |
| `bootc` + clean host policy but a disabling install override in the injector's effective configuration | bootc | fails loader-policy validation; host-only `modprobe --showconfig` cannot certify container policy (D21) |
| `bootc` + blacklist removed from desired/BLS arguments but still present in `/proc/cmdline` | bootc | fails with reboot guidance; planned arguments do not change the booted kernel (D7, D21) |
| unchanged kernel release and OS/injector digests, reboot with newly conflicting blacklist arguments | bootc | startup policy guard refuses the loader; matching identity/vermagic alone is insufficient (D21) |
| `bootc` + both `nvidia` and `vfio-pci` available, no contradictory denylist or binding policy | bootc | **passes policy validation** for host-driver/dynamic-handover mode; actual ownership remains an H4 acceptance check (D14, D21) |

| `bootc` + release image (Red Hat NVIDIA driver for `k(R)`), `strict: true` (default) | bootc | **passes** — the supported reference case: no `dnf`, no `dracut`, no `grubby` (D16) |
| `bootc` + baked/injected kmod whose first vermagic token equals `uname -r`, with trailing `SMP preempt mod_unload` flags | bootc | passes the release-component compatibility check; full-string equality is never required (D3, D20) |
| `bootc` + baked/injected kmod with empty vermagic or first token ≠ `uname -r` | bootc | fails compatibility validation, reporting expected/running release and observed metadata (D3, D20) |
| `bootc` + `expected_kernel` ≠ `uname -r` | bootc | fails naming both values and the running image (D16) |
| bootc with a vendor-sourced vGPU host-driver artifact | bootc | validate module/provenance metadata and observed identity; the role makes no profile or support-certification claim (D13, §10). |
| H1 Red Hat-channel member built without the target GPU and unable to pass local compatibility checks | image build | uses `rhel-drivers install --force <selected-driver>`; still requires a resolvable, RPM-owned, signed module for the image kernel, matching vermagic and valid initramfs payload (D11/E3/H1) |
| H1 `DRIVER_SOURCE=nvidia-vgpu` with entitled vendor host-driver artifacts | image build | uses the separate vendor installation path; D13 resolves the vGPU host module for the image kernel and verifies vendor-package ownership. A datacenter/guest-only payload or missing vGPU module fails; no Red Hat-channel fallback. |
| `bootc` + `expected_image` set to the platform's datacenter member | bootc | passes; report records reference **and digest** (D18) |
| bootc expected_image differs from the booted reference/digest | bootc | fail identity validation with expected and actual values, independently of strictness. |
| bootc expected_image matches a site-built image | bootc | validate and report the matching identity; certified remains false and qualification is external. |
| `bootc` + default EDPM image (no accelerator stack), `driver_supply: image`, any vendor enabled | bootc | fails naming the member to use (D17: the default image carries no driver). A declared `container-injected` supply instead uses the clean-host checks above. |
| Two enabled vendors with different images, module roots and driver versions | both, injected | both pass sequential preflight and deploy distinct services; every contract matches its vendor; both identities and policy evidence appear under vendor keys. |
| Second vendor has an invalid contract, ABI, version, dependency policy or loaded identity | both, injected | preflight fails before either vendor's persistent policy/service changes; only the failed vendor's ownership-checked injector may be inhibited; other vendors' boot activation remains unchanged. |
| Duplicate injector unit names or primary modules | both, injected | fails before deployment rather than overwriting a service or loading the same primary module twice. |
| NVIDIA followed by AMD with MIG enabled | both, injected | NVIDIA tools, helper path and unit dependencies still select NVIDIA; AMD readiness never requires NVIDIA tools. |
| Unchanged dual-vendor retry or change to only one unloaded vendor | both, injected | unchanged services retain ID/start time; only the changed injector restarts; EDPM state retains both names exactly once. |
| Cross-vendor primary/companion/dependency denylist conflict | both, injected | host-wide policy rejects the conflicting declaration; each image is inspected only for its own artifact/dependency closure. |
| Vendor driver-validation or injector-deployment failure after ownership checks, including partial deployment | bootc | inhibit only that vendor's known injector for future boots. Other vendors retain running state, boot activation and registry entries; no global fallback or Quadlet scan. |
| Explicit shared host-kernel/OS validation failure | bootc | host-scoped cleanup may inhibit all known accelerator units for future boots; scope is cleared before vendor work. |
| Early configuration, pre-ownership, result aggregation or report failure | bootc | deployment fails without guessing cleanup targets or inhibiting any vendor, including the last processed vendor; no-enabled-vendor behavior remains unchanged. Report rendering, directory creation and report writes all preserve existing boot-inhibition state. |
| Valid injector with MIG enabled but runtime tools missing in both container and host | bootc | driver startup and identity recording succeed with compatible driver user space; runtime preflight fails without next-boot inhibition for any vendor. |
| MIG/SR-IOV discovery, geometry, VF creation, runtime helper or runtime-unit failure after successful driver deployment | bootc | preserve the original failure and all injector boot activation; create, change or remove no boot-inhibition state. Retain this behavior even when a runtime helper's readiness recheck fails. |
| NVIDIA startup with unrelated AMD suppression, and the converse | both | scoped policy ignores unrelated vendor requirements; each unit still validates its own module/dependencies and cross-vendor conflicts affecting those modules. |
| Repeated native append with two vendors and a failure between iterations | both | the EDPM service registry retains existing and successfully deployed names exactly once; each vendor remains a separate Quadlet/service. |
| Configured injector name collides with another role's unit | both | ownership validation rejects it before it enters the cleanup target map; cleanup never claims arbitrary configured names or other EDPM service entries. |
| No enabled vendors, including omitted vendor settings or all vendors disabled; every supply and strictness setting | both | fails preflight with guidance to enable a vendor or omit `accel-drivers` from NodeSet `spec.services`. No injector boot-cleanup drop-in or permission file is created, changed or removed; running state stays unchanged (D19, B1, B9). |
| NodeSet omits `accel-drivers` from `spec.services` | both | the role is not invoked; no driver validation, deployment or boot cleanup occurs, and any pre-existing injector requires its own explicit lifecycle management. |
| `bootc` + two vendors' stacks in one image | bootc | warns: golden-bullet shape, not a supported artifact shape; report names the ambiguity (D17) |
| bootc + B8 report schema | bootc | report actual OS/injector identities, kernel/module metadata, module policy, image contract and owned-service readiness evidence; certified remains false. |

Guard rails: every test asserts that in bootc mode **no task touches `dnf`, `dracut`,
`grubby`, or `grub2-mkconfig`**, and that **no task binds or unbinds a device to/from
`vfio-pci`** (module presence is image content; binding is a runtime, consumer-side handover,
§1.2, D14). The family/certification rows are the cheap half: they need no hardware, and F5 runs
the same clauses over the built members offline (D18 Tier 1) so an artifact-shape regression is
caught before a node ever boots it.

---

## 7. Rollout

1. **PR 1** — Groups A–E + F (single reviewable unit, D9 respected). No user-visible change
   on RPM hosts. `bootc.strict: true` is the default; development tags require an explicit
   `strict: false`, while required validation remains enforced in both settings (D10).
2. **PR 2** — publish the **first family member** — `edpm-gpu-nvidia-datacenter` —
   once it is built in CI (F5 green, H1) and
   validated end-to-end on real hardware (D18 Tier 2). The support position is settled (§1, D16),
   so this is an engineering gate, not a product one. Remaining members (`nvidia-vgpu`, `amd`)
   join the family as they clear the same gate; an absent member is simply not offered, and
   validation fails a node asking for missing required artifacts rather than degrading
   to the default image, independently of strictness.
3. **PR 3** — Group G (provenance backport + policy-message rewording for mutable/RHEL 10).
4. **PR 4+** — Group H2/H3 docs and operator validation.
5. **PR 5 (optional, independent)** — D11 `method: rhel_drivers` for mutable RHEL 10.1+
   hosts. Deliberately last: it changes behaviour on the path people use today.

**Where the injector unit (D20) lands in this sequence:** B10 ships in PR 1, because it is the same
reviewable unit as D19's dispatch and it is the only *action* the bootc path takes. It is reachable
only when a NodeSet declares `driver_supply: container-injected` and enables a vendor.
Strict mode accepts immutable injector references; development tags require `strict: false`.
No rollout phase adds a separate supply-approval flag or bypasses the required checks.
The report remains uncertified regardless of strictness. No member of the image family,
and no other group, depends on the injector existing.

Rough effort: A–E ≈ 1–2 engineer-weeks (C4 / Fabric Manager activation is small but needs the
four molecule cases before it can be trusted; B8's report schema adds ~2 days; B10's unit +
template + idempotency cases ≈ 2–3 days because the quadlet path is inherited, not written);
F ≈ +3–5 days
(incl. the two D14 negative cases, the image-owned readiness contract cases and the three
`expected_image` cases); F5 ≈ +2–3 days (Tier-1 harness, no hardware needed); G ≈ 2–3 days;
D11 ≈ 3–4 days; H1 skeleton + first member ≈ 3–5 days once the build repo is agreed (each
additional member is a thin layer, ~1 day); H3 docs ≈ 2–3 days larger than before because the
selection table and the certification path are new prose. The only unbounded item is **hardware
access per member per SKU** for the D18 Tier-2 runs (§7 step 2) — that grows with the family, so
it is the argument for qualifying members incrementally rather than all at once.

---

## 8. Risks & mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| **Kernel↔driver skew in the image** — a base-image bump without rebuilding the driver set, or a site image built on another base, yields a kmod that cannot load (`vermagic` mismatch) and a node that boots GPU-less | **High** | D16 makes `k(R)` explicit and machine-checked (`expected_kernel`, `vermagic`, `sig_key`); `validate_bootc.yml` turns the skew into a hard deploy failure instead of a surprise after `bootc switch`; H1 rebuilds the driver set per base-image bump; dedicated CI row for the mismatch |
| **Build↔validation drift** — the pipeline and the role disagree about what the image must contain (a §1.2.1 row added or renamed, a dracut drop-in forgotten, Fabric Manager missing) | **High** | one contract (§1.2.1) with two independent checkers: the H1 build asserts it, the B-group re-asserts it per node; drift fails at deploy instead of on a compute node |
| **Site images diverge from the release pairing** (site-built or vendor kmod for a different kernel than the base image) | **High** | H3 states the rule (same kernel as the base image, explicit driver argument); D16 validation rejects foreign `vermagic`/unsigned kmods; B6 reports the observed driver/kernel/GPU so escalations start from facts |
| `rhel-drivers` auto-detection or unforced compatibility checks run in a **build** context without the target GPU | Medium | H1/E3 use `rhel-drivers install --force <selected-driver>` for Red Hat-channel members when local compatibility checks cannot pass; naming the driver alone suffices only when those checks succeed. Validate the actual profile/kernel module and its provenance regardless of force; vGPU uses the separate vendor-host-driver path. |
| Fixed-package-set validation (`kmod-nvidia`/`nvidia-driver`) would be wrong — no KB article confirms that set for bootc | Medium | D12: provenance-based, name-independent checks; B2 test uses a deliberately odd package name |
| **AMD supply route unsettled** — no RHEL 10 channel decision for the `amdgpu` kmod in this plan, and ROCm is always a separate user-space install | **High** | AMD bootc nodes are validated-only: the role checks whatever is baked and reports it, docs make no supply claim, §9 keeps it open; no AMD bootc SKU statement until decided |
| An AMD SKU mistaken for supported because the kmod validates | Medium | Same row's reporting: validation reports *artifacts*, and E3/H3 say ROCm is out of the role's validation scope |
| Driver silently lost after an image switch to a non-GPU image | **High** | That is precisely what `validate_bootc.yml` turns into a hard deploy failure |
| **Artifact presence is confused with required driver loading** | **High** | Validate the selected supply's artifacts independently of policy. Host-managed MIG/VF/FM needs the driver; static PF passthrough without FM intentionally suppresses it. Use `denylist_modules`, not a blanket passthrough assumption (D21). |
| vGPU node judged against datacenter expectations (or vice versa) | Medium | the artifact driver profile (D13) + two profile-mismatch test cases; failure message names the actual missing artifact |
| **A node's passthrough policy is accidentally applied to host-driver consumers** | **High** | Keep image artifacts reusable and scope denylist/kernel arguments to the NodeSet. B7 validates intended suppression and conflicts, allowing static VFIO policy but rejecting it for an injector or MIG/FM/VF consumer that needs the host driver (D14, D21). |
| **Matching OS/injector digests and vermagic conceal a boot-policy conflict** | **High** | Check booted `module_blacklist`, `modprobe.blacklist`, early-boot policy and effective loader configuration at deploy and every startup. Report the source/module/identities; changing future boot arguments requires reboot, not an injector rebuild (D21, F7). |
| **A userspace blacklist is mistaken for a kernel-enforced insertion barrier** | **High** | Preserve policy strength and scope. Explicit/dependency loading can bypass automatic-loading blacklists; `module_blacklist` is enforced by the shared host kernel. Static passthrough acceptance verifies actual suppression and binding separately (D21, H4). |
| **Runtime PF handover does not complete cleanly** — FLR/teardown failures when unbinding `nvidia` (device held by `nvidia-persistenced`, Fabric Manager, or a live CUDA context), more likely on older GPU architectures | Medium | Out of the role's hands (§2 non-goal): documented teardown prerequisite + reboot/boot-time-binding fallback (E3/H3); B6 reports driver/flavor/kernel so the failure is diagnosable; H4 post-reboot check; no Red Hat KB position is stated rather than implied support (§3) |
| **Fabric Manager lifecycle crosses ownership boundaries** | High | The native image/service owner controls FM; its declared readiness covers required daemons. This role creates neither host FM services nor external consumer dependencies (D15, D22). |
| "One image per vendor" is misread as "one image for **both flavors**" (datacenter + vGPU host driver in a single artifact) | Medium | E3/H3 state the vGPU host driver cannot run host-side CUDA, so a mixed cluster needs **two members** from the same skeleton (D17); D13's `driver_profile` plus B8's identity check make the mismatch a loud failure rather than a silent one |
| Users perceive "validation-only" as "pointless" | Medium | E1/E4 docs + `debug` scope report (B6); position as "the role proves the node runs the release image, so a broken image fails at deploy instead of on a compute node" (§1, D16) |
| `strict: false` is mistaken for a validation bypass | Medium | D10 limits it to accepting development image tags; resolve and deploy an immutable ID, record both identities, and keep required image/kernel/driver/policy/readiness failures fatal. |
| MIG units are host state lost on reprovision | Medium | Documented (C3); follow-up to ship units in the image |
| Post-reboot state not validated | Medium | Explicitly out of scope for the image route (D7, H4) so nobody assumes `lsmod` was checked; for `container-injected`, H4 verifies host sysfs module/version, current-boot successful identity, running container image and vendor readiness against validated container artifact metadata. Host `modinfo -n` is not a loaded-module check and may fail on a clean host. This loaded-state acceptance remains a prerequisite of any future support decision (§9 item 13). |
| **Family sprawl** — every new SKU "needs" its own image, so the family drifts into a per-SKU (then per-mode) matrix nobody can qualify | **High** | D17 rule 1 (one member per vendor × profile) with the alternatives named and rejected; the family manifest (H1) is the closed list; §9 keeps AMD/vGPU membership a decision, not an invitation |
| **A member is published without per-SKU qualification**, so "vendor-specific image exists" is read as "combination supported" | **High** | D17 rule 6 + H5 qualification records; D18 Tier 2 before the member is offered; E3/H3 state that an existing artifact is not a support statement |
| **Golden bullet reappears by accretion** — someone adds another vendor's stack to an existing member "to save an image", and every node inherits the blast radius and the entitlement question | **High** | B8 warns on multi-vendor images with the D17 rationale in the message; E3 lists the member contents explicitly; the strip step in H1 keeps members narrow |
| **Half-rebuilt initramfs in a customized image** — dracut run before the driver was installed, run for one `/usr/lib/modules/*` directory only, or invoked with the *builder's* `uname -r`, so early boot disagrees with `/usr/lib/modules` | **High** | D5's always-on consistency check (extracted vs on-disk SHA-256, the DDP technique) turns it into a deploy-time failure; D18 C10 + Tier 1 check every modules directory at build time; the documented recipe loops `/usr/lib/modules/*` with an explicit kver (E3/H1/H3) |
| **A second customization story appears** — accelerator docs invent their own dracut/Containerfile recipe that drifts from the DDP one users already follow | Medium | E2/E3/H3 make the accel pages structurally parallel to `select_kernel_ddp_package.rst` + `dev-docs/bootc.md` and reuse the identical dracut loop; the role's messages use the same voice as the DDP role |
| **Injected driver diverges from the image after a bootc update** — the injector was built for the previous kernel while `bootc upgrade` swaps kernel + module tree as one transaction it is not part of, so the node can boot a kernel its injector has no module for | **High** (only when `container-injected`) | the role rejects staged deployments until reboot (D7/D20). Injector startup then compares the kernel-release component of the inspected module vermagic (or recorded validated module metadata when unset) with the **booted** kernel, reports both kernels on mismatch, and refuses loading; the node remains without the injected driver until a matching injector is deployed. This is the existing startup-time check, not a pre-reboot staged-kernel check. `strict` controls reference pinning while kernel checks apply in both settings (D10, D19); every report records injector digest + kernel release; H4's post-reboot check verifies the live module version, current-boot identity, running container image and vendor readiness against the container artifact's vermagic release component, without relying on host `modinfo -n`. |
| **Injector digest changes while the old module remains loaded**, exposing new container user space to that module | **High** | D20's update gate rejects the change before stopping the old container or rewriting its unit, regardless of automatic user-space selection and including same-version/different-digest changes. Require a drained maintenance reboot with the old injector inhibited, then verify a fresh matching module/user-space pair. Generic entrypoints have no assumed live-replacement contract; B10/F6/§6 test rejection, unchanged old service, and post-reboot recovery. |
| **An uncertified supply route is mistaken for image-owned drivers** — a customer-run injector makes a node look healthy, and an escalation later finds the driver was never image content | Medium | `driver_supply` must be declared; `certified: false` + reason remains in every report regardless of strictness (B9); the mode is never inferred from `lsmod` (D7); the unit is role-managed, so "the injector is running but the image was never clean" is a failed deploy rather than two unrelated facts (D20). |
| **The role now owns a privileged long-running container** — a new failure surface (unit disabled, container crash-looping, a stale digest) and a privilege decision that used to belong to the customer | Medium | one unit and digest per enabled vendor, one role owner (D20); digest pinning + startup-time booted-kernel comparison + unit-state check make each failure explicit; `Label=managed_by=edpm_ansible` so nothing else claims it; the unit is only deployed for declared injector supply with an enabled vendor, leaving the image-supply route without a new injector. A no-vendor invocation fails without boot cleanup. Required checks remain enforced and `certified: false` prevents confusing validation with a support claim (D10, D19). |
| **A customer's hand-rolled injector collides with the role's unit** — both try to load the same module, one restarts while the other is mid-load, or the customer unit is ordered after its consumer | Medium | Reject a foreign Quadlet, a conflicting static unit/container name, or an already-loaded module without established injector identity before deployment. Leave the foreign service untouched; its owner manages its lifecycle. The report names only this role's injector (D20, H6). |
| **Build↔validation drift of the *family manifest*** — the manifest, the published tags and `bootc.expected_image` disagree after a rebuild | Medium | D18 compares reference **and digest**; H5 records digests; a stale manifest fails deploy instead of silently re-pointing a tag |
| **Certification is mistaken for a Red Hat support statement** for a third-party/OEM kmod | Medium | D18 boundary clause + KCS 7137784 (third-party drivers vendor-owned); H3 spells out what certification does and does not buy |
| Divergence from DDP role conventions over time | Low | Both roles share the same contract shape; consider a shared `bootc_validate` snippet later |

---

## 9. Open questions

None of these blocks Groups A-G: every one is an *artifact, packaging or qualification* decision,
and the plan states the default it assumes while the decision is open. Ordered by how much they
change the deliverable.

1. **AMD as a family member** — is `edpm-gpu-amd` a member the release publishes, and what is the
   supported route for the `amdgpu` kmod (Red Hat channel vs vendor), with ROCm as a documented
   separate install? Until decided, the member does not exist, AMD bootc nodes are validated but
   make no supply claim, and the plan asserts no AMD supply anywhere (§1, D17).
2. **vGPU as a family member** — is `edpm-gpu-nvidia-vgpu` a published member (vendor-entitled
   content, build arg + validation), or site-build-only with a selected vGPU host-driver artifact failing
   on the default image with an actionable certification message? Note the precedent cuts against
   embedding it (KCS 7108111: no plans to embed vGPU drivers in RHEL AI images), which makes
   site-build + certification the likely answer (§1.1, D18).
3. **Does the family need per-platform members** — the RHEL AI precedent has per-cloud variants
   (`bootc-aws-*`, `bootc-azure-*`, `bootc-gcp-*`). EDPM targets bare metal, so the assumption is
   one member per (vendor, profile) with **no** platform axis; if platform-specific enablement
   ever appears it would require *amending D17 rule 1* — a deliberate decision — and must never
   arrive as a per-mode or per-SKU variant.
4. **Which release ships the first member**, and which build invocation produces it —
   `rhel-drivers install nvidia` or `--force nvidia` where the compatibility probe cannot run on a
   GPU-less builder (§7 step 2, H1). This is the one build-time detail the reference pipeline must
   pin.
5. **Tag/namespace scheme and manifest ownership** — where the members are published (release
   namespace per image family?), and whether the family manifest and the Tier-1 harness (F5) live
   in the build repo or here. This decides what `bootc.expected_image` documentation points at
   (D18).
6. **Is `expected_image` mandatory for GPU bootc NodeSets** — i.e. is naming the certified artifact
   a mandatory support requirement or optional (default empty = report only)? Related: is
   `expected_driver_version` mandatory for a release profile? Runtime expectations
   remain optional additional checks; artifact vermagic must always match the running
   kernel. Product qualification may require stronger release-profile inputs (D16).
7. **Who signs the qualification records** (H5) — per member × SKU, sourced from D18 Tier-2
   reports. Without an owner the family is a naming convention rather than a support statement
   (D17 rule 6).
8. **FM lifecycle ownership is resolved:** the native injector image or
    external host-service owner controls activation; this role validates only its own
    image-owned readiness contract and exposes no FM lifecycle knob (D15, D22).
9. **Is `bootc.require_initramfs_payload: true` the default for vGPU SKUs** (D5)? Presence is the
   only part that is a policy call — the consistency check runs regardless, so a stale
   customized initramfs fails either way.
10. **Should Group G (provenance on mutable hosts) merge into PR 1**, so one policy implementation
    never coexists with the name-based heuristic?
11. **Do the docs say anything about passthrough/DRA?** Those flows are out of scope (§2); the open
    point is only whether H3 gives them one pointer sentence ("the consumer owns binding") or omits
    them. The denominator does not change either way.
12. **Does the support model allow the runtime `vfio-pci` handover on a bootc node** (unbind
    `nvidia` → bind `vfio-pci` for a full PF), and who owns the teardown/FLR sequencing (D14)? If
    it is not allowed, the family still stands, but H3 must document the **boot-time** binding
    fallback as the only supported passthrough route — a docs change, not a role or image-contract
    change.
13. **The injector route's long-term position, with source/readiness decisions resolved** (D19,
    D20). The assumption is that `container-injected` stays **recognized but uncertified**: the role
    deploys and validates the unit, `strict` controls input-reference pinning, and every report carries
    `certified: false`. (a) **Resolved December 10, 2026:** user-space selection is
    automatic, container first and host fallback, with failure when neither candidate
    satisfies live compatibility and requested tooling. `injector.provides_userspace`
    is not a user knob; report the observed source instead (D20). The digest-change
    guard remains independent of this selection. (b) Does a
    reference injector image ever ship (pinned per release kernel, per-SKU qualified, H6), or does
    every customer own that artifact? (c) **Resolved December 10, 2026:**
    `require_loaded_driver` is not exposed or read as a user option. Injector supply
    always requires loaded-module/identity validation for update safety, startup and
    owned-injector readiness. D18 Tier-2/H4 retains full post-reboot hardware qualification;
    image artifact validation does not require unconditional driver loading. A NodeSet
    without accelerator management omits the service; invoking it without an enabled
    vendor fails preflight without boot cleanup (D7, D19).

---

## 10. Outcome

### Current implementation

The implementation uses **container-first** supply on bootc, with explicit top-level
`driver_supply` selection. Mutable hosts default to `package`; either platform may
explicitly select `container-injected`, while `image` is bootc-only. The role chooses
or builds no vendor image. Invocation requires an enabled vendor; an empty enabled
list fails without touching injector boot activation. Omit `accel-drivers` from
NodeSet `spec.services` when unused. The role validates the supplied image's loader contract
(D22), then deploys its native entrypoint through `edpm_container_standalone`.

Image-supply expectations validate existing state. The module tree and readiness
commands come from the image contract, not NodeSet overrides. Strictness controls
immutable input references only. Required artifact, kernel, provenance, policy and
readiness checks apply independently. Kernel arguments belong to `edpm_kernel`.

The read-only `files/module_policy.py` checker implements D21's denylist-aware host
and injector policy validation. `validate_policy.yml` invokes it at deployment;
startup invokes it before the native loader on every boot. Sufficient booted kernel
arguments replace mandatory blacklist files. Policy changes require the applicable
reboot, not an OS-image rebuild. Artifact validation remains independent of intentional
suppression, including static PF/no-FM passthrough with consumer-owned VFIO binding.

Staged bootc deployments require reboot before validation. Injector startup compares
the inspected artifact's vermagic release token with the validated and booted kernels
and reports those kernels on mismatch. Supporting daemons, including required Fabric
Manager processes, belong to the native image's readiness contract. Automatic
container-first/host-fallback user-space discovery cannot hide a failed image-owned
daemon check. The injector's `before` values only order its own unit: no external
consumer unit is queried, modified or gated (B10).

The deployment report records OS identity and module metadata plus `injectors`
keyed by vendor. Each entry records reference, resolved identity, unit, image contract,
loaded identity and observed user-space source. `module_policy.host` records the shared
host contract; `module_policy.vendors` retains each vendor's scoped policy evidence. No last-vendor value
replaces another vendor's results. Only relevant blacklist arguments are
reported; unrelated kernel arguments are omitted. The report is a deployment snapshot;
later startup failures appear in the injector journal. Signature metadata is not
signing-key trust. Release builds, driver-profile/per-SKU qualification and support
certification remain outside this implementation. Actual loading, device binding and
fabric isolation require H4 acceptance; dependency inspection cannot infer an arbitrary
entrypoint's hardware requirements.

### Runtime state and failure handling

The image label `io.openstack.edpm.accel-drivers` carries D22's versioned contract.
An example producer-owned payload is:

```json
{
  "version": 1,
  "module": "nvidia",
  "module_root": "/opt",
  "readiness": ["/usr/local/bin/driver-ready"],
  "required_modules": [],
  "userspace_check": [],
  "mount_targets": []
}
```

The readiness executable is supplied by the image producer. Non-NVIDIA images require
a source-local `userspace_check`; the empty example is for NVIDIA, whose version check
is mandatory. Approved extra mounts use `source:destination:ro` and an exact
`mount_targets` destination, preserving native-loader and module paths. The metadata is
an attestation, not a sandbox for arbitrary privileged code.

Validated policy/helper files live under
`/var/lib/openstack/accel-drivers/<unit_name>-policy.json` and `.py`, independently of
the Quadlet configuration hash. Policy-only updates revalidate an unchanged healthy
injector without restarting it. Actual image, mount or ordering changes remain
own-service lifecycle changes subject to D20's loaded-module update guard.

Successful startup writes `<unit_name>-loaded.json` in the same directory, recording
image ID, module/version, boot ID, kernel and observed user-space source. The guard
reads the previous successful record before checking the requested module, so an
absent new module cannot hide an old loaded family. Unknown/corrupt loaded identity
fails closed. If the record is missing, prior policy may conservatively identify a
previous module and block replacement; policy never authorizes adoption of an
already-loaded module. This ongoing update-safety state remains required for normal
deployments, independently of the absence of draft-API compatibility machinery.

`--check-ready` validates live owned-injector state without writing a success record.
Startup and this deployment check require driver-compatible user space, independently
of optional MIG/SR-IOV tools; missing runtime tools cannot reject a healthy injector.
`--exec-tool` revalidates readiness and dispatches role-owned MIG/SR-IOV operations to
one compatible namespace containing both `/usr/bin/nvidia-smi` and
`/usr/lib/nvidia/sriov-manage`. Generated MIG/SR-IOV units require and follow the owned
injector. Host tools are the automatic fallback when the container cannot satisfy the
complete runtime tool set. Runtime preflight/reconciliation runs with failure scope
`none`, including helper readiness failures. External consumers are outside these
helper operations.

The no-enabled-vendor preflight failure is an explicit exception to boot cleanup.
Identify it by the registered vendor-requirement assertion and its false evaluated
result, rather than matching message text or relying on a possibly stale vendor list.
The shared failure handler marks the error handled and re-raises its original guidance
before any boot-cleanup task, so the enclosing playbook rescue cannot add inhibition.
No Quadlet/drop-in, current-boot permission file or running-service state is changed;
existing inhibition is left intact too. The message asks for a valid vendor or service
omission, not workload draining or reboot. Other failures use the explicit scopes below.

Bootc cleanup uses explicit internal failure scope, reset to `none` in the role and
public playbook. It is never inferred from whichever vendor happened to run last:

* `vendor`: injector preflight/deployment or per-vendor image validation. Target
  only the named vendor's ownership-checked unit from the current
  invocation's map. Establish unit ownership before image/ABI/policy checks, so those
  failures can safely inhibit that injector. If ownership has not been established,
  reject the input without guessing a unit or widening cleanup to other vendors.
* `host`: explicitly bracket shared booted-kernel, OS identity and host build-manager
  checks. These apply to the whole host, so target the registered accelerator units plus
  ownership-checked units from the current invocation.
* `none`: early argument/configuration errors, no-vendor rejection, reporting/bookkeeping,
  MIG/SR-IOV runtime preflight/reconciliation and work outside the scopes above. Fail
  deployment without changing any injector's boot activation. Clear vendor scope after
  successful validation/readiness and before result aggregation. Explicitly reset scope
  on report entry and before runtime work; runtime failures never reacquire vendor scope.

The handler preserves the original error, and recommends maintenance reboot only when
it actually inhibited an injector. Vendor-scoped cleanup does not read the global
registry to broaden its target set. Host-scoped cleanup reads only the known
`accel-drivers` entry; neither path scans Quadlets. Scope changes do not stop, restart,
mask or reload running services. All unaffected vendors retain their boot configuration.

There is no Quadlet directory scan, glob-based discovery or content-marker filtering
in failure cleanup. For each unique known name, validate the name's path-safe syntax and
inspect only `<quadlet_dir>/edpm_<unit_name>.container`; skip absent files and reject
symlinks/nonregular targets. Only existing known injectors receive the directly derived
`edpm_<unit_name>.container.d/99-edpm-accel-failure.conf` fragment, clearing `WantedBy`,
`RequiredBy` and `Alias` and adding `ConditionPathExists` for
`/run/edpm-accel-drivers/edpm_<unit_name>.allow`. Unregistered files outside the current
validated vendor set are outside cleanup's ownership boundary. Registry read/parse and
per-unit write failures are reported without substituting a filesystem-wide search.

First inhibition creates that boot-local permission file so current-boot starts remain
permitted even if another component reloads systemd. Cleanup itself never stops,
restarts, masks or reloads services. After reboot, the cleared `/run` permission also
blocks dependency-triggered starts. Repeated failures do not recreate permission for an
injector already inhibited on a later boot. Current service status need not change.

A validated retry removes only this role's inhibition, regenerates boot activation and
removes the current-boot exemption, leaving an unchanged healthy injector running.
Administrator masks and other drop-ins remain untouched. Cleanup errors are reported
alongside the original failed deployment. Check mode and mutable hosts are unchanged;
unreachable hosts, invalid playbook syntax and interrupted controllers cannot guarantee
rescue execution. Draining workloads and performing a required maintenance reboot are
separate operator actions, not automatic driver unloading or replacement.

Injected artifacts remain in the container-owned index. Host `modinfo -n` may fail;
no host `depmod` or host module-tree publication is performed. Artifact path/vermagic
come from `modinfo -b <module_root> -k <booted-release>` in the pinned image. H4 checks
host sysfs module/version, current-boot successful identity, running container image
and vendor readiness separately; artifact inspection alone is not proof of injection.

### Delegated developer verification

`roles/edpm_accel_drivers/molecule/bootc_container` runs on a disposable GPU-free,
mutable RHEL-compatible systemd host with Podman 5.4+, cgroup v2, `rpm`, `modprobe`,
`dracut` (`lsinitrd`), `python3` and `cpio` preinstalled. The controller needs Molecule,
the Ansible collection and its normal dependencies. Run from the role directory:

```console
EDPM_ACCEL_TEST_ALLOW_HOST_CHANGES=1 molecule test -s bootc_container
```

The scenario builds two dummy images with native entrypoints, synthetic module metadata
and NVIDIA CLI output; it never loads a real kernel module. Bootc identity and module
policy fixture commands are confined to the scenario PATH. The dummy startup wrapper
and process-scoped `sitecustomize.py` adapter supply synthetic sysfs data only to the
disposable injector's checker; host commands and real sysfs remain untouched.

Coverage includes supply dispatch, native image contract validation, health/readiness,
boot activation, image replacement when no module is loaded, rejection while the previous
module remains loaded, EDPM tracking, cache skipping and unchanged kernel arguments.
Policy-only updates and failed deployments preserve container ID/start time; validated
retries restore next-boot activation without restarting an unchanged healthy injector.
The scenario checks `before` ordering strings only in the owned Quadlet and creates no
consumer fixtures or readiness gates. Cleanup removes only recorded scenario-owned
fixtures and startup-policy files. Live Ansible/Molecule runs and GPU/fabric acceptance
require their respective infrastructure; synthetic coverage makes no hardware claim.
