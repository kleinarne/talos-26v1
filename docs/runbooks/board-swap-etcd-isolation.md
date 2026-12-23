# Runbook: Host board swap + dedicated NVMe pool for the cluster VM

> **Status: EXECUTED — board swap 2026-11-08, Phase C
> rebuild-from-backups drill 2026-11-20; Phase D verification
> PARTIAL.** Restores verified in-cluster 2026-11-20; first
> scheduled backup cycle on the rebuilt cluster completed green
> (census 2026-11-21; execution reports below). Phase D
> measurement items (fsync acceptance numbers, ADR-001 load
> test, NVMe SMART monitoring) and the VM-placement verification
> remain open. Hardware models are published per the ADR-002
> redaction rule (models are publishable context, not secrets;
> device serial numbers are not).
>
> **Phase C/D execution addendum added 2026-11-20** (hard gates
> G1–G4 in Preconditions, window sequence + restore order in
> Phase C, verification detail in Phase D, restore-window rollback
> semantics — session-ratified plan). Executed actuals live in
> the 2026-11-08 and 2026-11-20 execution reports below;
> checkboxes stay unchecked until verified.

## Goal

Structural fix for the etcd fsync freeze mechanism (ADR-001) per ADR-004:
swap the host mainboard to one with M.2 sockets, create a dedicated
single-device ZFS pool on the spare 1 TB NVMe, and rebuild the cluster VM
with its system/EPHEMERAL disk on that pool. The rebuild doubles as the
live rehearsal of DISASTER-RECOVERY.md Phases 3–4 (Phases 1–2 were
exercised by the 2026-11-08 bring-up: pool import on the existing
install, no reinstall step).

## Preconditions

- [ ] Replacement mainboard purchased: ASRock Rack X470D4U, used
      (2026-10-10, per the ADR-004 Amendment). The Ryzen 5 4500 is NOT
      explicitly covered by the board's official CPU support list
      (4000-series appears only as G-Series or PRO) — compatibility
      rests on evidence: the B450D4U-V1L (same platform, same BIOS
      family, same user manual) runs the 4500 in production today.
      Do NOT buy a spare CPU to bench-test this: it would prove the
      board, not the 4500
- [ ] No pre-window bench — no spare PSU exists. All board checks run
      in-window instead (Phase A0 + Phase A): after shutdown, power the
      X470D4U on the desk from the host's own PSU (board + PSU only, no
      CPU/RAM — the AST2500 runs on standby power): BMC reachable on the
      dedicated IPMI LAN port via a direct laptop link or isolated
      L2 segment; update the AST2500 BMC firmware there (the update
      needs a network — "before LAN exposure" means before the REAL
      LAN, which an isolated in-window link satisfies identically);
      read the installed BIOS version in the BMC web UI and flash the
      current BIOS via IPMI (supported with no CPU installed — a used
      2019–2020 board may predate Ryzen-4000 support); seat the spare
      NVMe in M2_1 (physical seating only — the BMC cannot enumerate
      it; real M.2 verification happens at Phase C pool creation
      regardless); record BIOS/BMC versions
- [ ] DOA-board risk is accepted explicitly: the board was bought used
      with zero pre-window power-on, so a dead board is discovered only
      after production shutdown. If the seller offers a return window
      or POST proof, use it before the window; otherwise the revert
      path makes it a lost window, not lost data
- [ ] CPU/RAM-dependent checks (POST, 4 DIMMs, ECC) are NOT benchable
      outside the window — the 4500 and the DIMMs only exist inside the
      running host. They run as the in-case first boot in Phase A (the
      desk-powered Phase A0 checks deliberately avoid a second assembly
      cycle); 8-SATA-port health is verified at Phase B pool import
      (no spare disks exist)
- [ ] ECC verified active on the CURRENT system (2026-10-10,
      `dmidecode -t memory`: Total Width 72 bits; 4x Samsung
      M391A2K43BB1-CPB DDR4-2133 ECC UDIMM) — expected to carry over,
      re-verify after the swap. Renoir has no EDAC MC driver: corrected
      errors are silent, uncorrectable errors surface as MCE — claim
      ECC operation, not ECC telemetry. The DIMMs are DDR4-2133 by SPD
      (ECC UDIMMs ship without XMP): 2133 MT/s is the module ceiling,
      not a board fault, and the swap does not change it
- [ ] Case fit: the X470D4U is micro-ATX like the current board — no
      case-fit risk (this precondition is closed)
- [ ] Spare NVMe wiped (`nvme format` / `blkdiscard`); SMART baseline
      saved (2026-10-10: 6% used, 0 media errors, full spare)
- [ ] Fresh etcd snapshot taken and stored off-host
      (`talosctl -n <node> etcd snapshot <file>`)
- [ ] Desktop recovery kit verified per DR Phase 0: repo clone, SSH keys,
      SOPS age key
- [ ] Nightly VolSync/CNPG backups green; Garage buckets accessible
- [ ] Current host outputs re-saved on execution day:
      `zpool status` and `zfs list -t volume` (topology findings as of
      2026-10-10 are already recorded in ADR-001/ADR-004 and here)

### Phase C hard gates (addendum 2026-11-20 — all hold before the window opens)

- [ ] **G1 — lldap + authelia restore paths** (DR-skeleton known gap,
      found 2026-11-15): committed `cnpg.main.mode: recovery` +
      `password` + `recovery: { credentials: garage }` for both,
      mirroring the nextcloud/immich/paperless-ngx/vaultwarden
      pattern — parked as commit 1 of PR #496. Before merging: read
      the live values from the `lldap-cnpg-main-urls` /
      `authelia-cnpg-main-urls` secrets into the SOPS clusterenv keys
      `LLDAP_CNPG_PASSWORD` / `AUTHELIA_CNPG_PASSWORD` while the old
      VM still runs — the restored cluster then accepts the app
      credentials regardless of CNPG operator password re-apply
      behavior (continuity, not a semantic bet)
- [ ] **G2 — backup-writer suspend guards, one commit** (DR-skeleton
      clobber caution, 2026-11-14): every CNPG `scheduledBackups`
      entry suspended, every VolSync pusher `src.enabled: false`,
      forgejo's raw ReplicationSource `spec.suspend: true` — parked
      as commit 2 of PR #496 with a line-ending fixup commit on top;
      settle afterwards = `git revert <fixup> <G2>` once every
      restore is verified. Merge at window start, immediately
      before stopping the VM; if the window slips, do not merge
      early — production would run without fresh backups until the
      settle commit
- [ ] **G3 — storage facts corrected + replication guard**:
      strawberry hosts Garage (TrueNAS app, hostpaths under
      /mnt/strawberry/appdata/garage-bk/ — corrected in
      DISASTER-RECOVERY.md); run the initial zfs replication
      strawberry → chocolate-mint (recursive over the garage appdata
      subtree) BEFORE the window, a final incremental immediately
      before the old VM stops, and leave a periodic replication task
      in place afterwards as the standing guard. This buys
      pool-death cover only — the box-death / off-site gap stays
      open and still outranks everything. [VERIFY:
      chocolate-mint's actual replication datasets/mounts on the
      live read]
- [ ] **G4 — proof inventory, all green before stopping anything**:
      nightly VolSync syncs succeeded + snapshot census per
      `ReplicationSource.status` (operating floor) plus a restic CLI
      listing WITH timestamps as the pre-change rollback proof; CNPG
      backup census via `kubectl get backup.postgresql.cnpg.io -A`
      (fully qualified; ~31 completed per database expected; grafana
      deliberately unbacked); fresh etcd snapshot stored off-host;
      desktop recovery kit per DR Phase 0; [VERIFY: VM disk layout —
      system zvol name, whether Longhorn/OpenEBS data lives on the
      same vdisk or a second one, zvol placement for the rebuilt VM;
      both rebuilt disks land on tank-vm]

## Phase A0 — Desk-powered board checks (window start, ~30 min)

- [ ] Shut down production; pull the host PSU and desk-power the X470D4U
      (board + PSU only, no CPU/RAM): BMC reachable, AST2500 firmware
      updated on the isolated link, installed BIOS version read, current
      BIOS flashed via IPMI, spare NVMe seated in M2_1 (physical check
      only — enumeration happens at Phase C); record BIOS/BMC versions
- [ ] Abort is cheapest here: nothing is disassembled except the PSU —
      a dead board ends the window before any teardown (reinstall the
      PSU in the old host and power back up)

## Phase A — In-case build and first boot (~45 min)

- [ ] Mount the X470D4U in the case; transfer CPU, RAM; install the GPU
      in PCIE6 (top slot, x16). A dual-slot card ends at PCIE5 — PCIE5
      stays usable with a true 2.0-slot card, PCIE4 (bottom) is never
      blocked. Do not populate PCIE4 simultaneously unless GPU x8 is
      acceptable (PCIE6 + PCIE4 auto-switch to x8/x8)
- [ ] Do NOT reinstall the SAS HBA (it is the cold spare)
- [ ] NVMe already seated in M2_1 (Phase A0) — verify screw and socket
      after in-case handling; M2_2 stays free for the planned AI VM disk
- [ ] Reconnect all 8 SATA data disks onto the 8 onboard SATA ports
      (exactly 8 ports, zero headroom; port order is irrelevant to ZFS
      import, but photograph the mapping anyway)
- [ ] First boot IS the POST test: verify POST, all 4 DIMMs detected,
      ECC active in BIOS — fails → revert to the old board (rollback
      below) and abort the window
- [x] In BIOS: set boot device order. KVM video needs BOTH settings
      (corrected after execution — Onboard VGA alone was NOT enough,
      observed 2026-11-08): BIOS → Advanced → Chipset → Onboard VGA =
      Enabled, AND Primary Graphics Adapter = Onboard. With only
      Onboard VGA enabled, the GPU still became the primary console and
      the KVM stayed black until Primary Graphics Adapter = Onboard
      was set
- [ ] Expect the onboard NICs to differ from the previous board (dual
      Intel i210 GbE + dedicated IPMI LAN port) — interface names WILL
      change in TrueNAS (Phase B)

## Phase B — TrueNAS bring-up (DR Phases 1–2)

- [ ] TrueNAS boots from its boot device
- [ ] Fix network config for the renamed interfaces
- [ ] Import all data pools (import, never recreate)
- [ ] All 8 disks online in `zpool status` — this IS the 8-port health
      check (no spare disks exist — these ports are only testable
      live). 2 of the 8 ports hang off the ASM1061 behind the chipset:
      a disk showing link resets goes on a native X470 port instead
- [ ] Verify Garage comes up and buckets are reachable (DR Phase 2)
- [ ] Re-verify ECC active (`dmidecode -t memory`: Total Width 72 bits;
      ignore the type-16 "Error Correction Type" field — it is
      unreliable in vendor DMI tables). Non-ECC here is a HALT, not a
      note: on this board with this verified CPU/RAM combo it means
      wrong DIMMs or a config fault

## Phase C — NVMe pool + cluster rebuild (DR Phases 3–4)

- [ ] Create the single-device pool on the NVMe (working name `tank-vm`),
      no redundancy, ashift=12
- [ ] Recreate the cluster VM with its system disk as a zvol on `tank-vm`
      **[VERIFY: Clustertool zvol placement or manual VM edit needed?]**
- [ ] Before destroying anything: the attached system zvol is confirmed
      (midclt vm.query, 2026-10-10) as
      whippedcream/vm-zvols/talos_systemdrive_2026-09-14 — keep it as the
      rollback zvol
- [ ] Bootstrap the cluster from repo manifests; if the Flux `dependsOn`
      restore waves (ADR-001 option 0) are not merged yet, keep the
      one-chart-at-a-time procedure — do not let all restores fire at once
- [ ] Restore PVCs via VolSync/Restic and CNPG databases from Garage
      backups (batched)

Phase C window sequence (addendum 2026-11-20; **no version bumps
inside the window** — the rebuilt cluster comes up on the
repo-pinned Talos 1.13.10 / Kubernetes 1.36.4, exactly what the
backups expect; platform bumps are separate, later, small windows):

1. Stop the cluster VM. **Do not destroy anything** — the current
   system zvol (whippedcream/vm-zvols/talos_systemdrive_2026-09-14)
   is the rollback zvol and stays until Phase D passes.
2. Create `tank-vm` on the NVMe: single device, ashift=12, no
   redundancy (accepted risk per ADR-004 — backups plus the
   strawberry → chocolate-mint replication cover it; this drill is
   the proof).
3. Recreate the VM: fresh system zvol (and data vdisk, if separate —
   G4 VERIFY) on tank-vm; same vCPU/RAM/NIC config; GPU passthrough
   carried as configured 2026-11-08; SPICE bind 127.0.0.1 at
   recreation (Console access section below).
4. Final replication sync strawberry → chocolate-mint.
5. Bootstrap: Talos 1.13.10 pinned installer (same factory
   schematic), apply configs, then Flux from repo manifests — which
   now carries the G1/G2 commit state: charts install, backup
   writers suspended, CNPG clusters restore from Garage in recovery
   mode. Keep the one-chart-at-a-time procedure — the Flux
   `dependsOn` restore waves (ADR-001 option 0) are still unmerged
   (only the tuppr plans Kustomization uses `dependsOn`).
6. Restore order (DR Phase 5 dependency order): **blocky (DNS; no
   restore — GitOps renders it) → lldap + authelia (auth for
   everything behind) → unifi → forgejo → Home Assistant
   external-service → media (jellyfin, qbittorrent, sonarr, radarr,
   prowlarr) → paperless-ngx, vaultwarden, immich, nextcloud,
   actualserver → observability (grafana reconstructs from the
   chart, no restore) → librespeed (throwaway, last)**. Per app:
   release reconciles → PVC pulled via the VolSync restore mover →
   CNPG restores complete (`kubectl get cluster.postgresql.cnpg.io`
   healthy, app logs clean) → mark verified.
7. Settle commits once verified: revert the G2 commit pair (batch;
   per-app only if the day stretches), and keep `mode: recovery`
   committed exactly like the other four apps — standing
   seed-on-empty behavior.

## Phase D — Verification

- [ ] All DISASTER-RECOVERY.md Phase 5 checklist items pass
- [ ] etcd disk fsync latency in a healthy band (etcd Prometheus metrics
      or `talosctl etcd status`)
- [ ] The ADR-001 acceptance test: simulated restore burst under AI load
      does not freeze the cluster
- [ ] NVMe SMART monitoring added to Grafana (Percentage Used,
      Media and Data Integrity Errors)
- [ ] fsync latency actually measured against the pre-swap numbers —
      this window produces the ADR-001/ADR-004 acceptance numbers,
      do not skip the comparison
- [ ] Nightly backups green again on the new storage; one voluntary
      restore spot-check post-window (cheap; keeps the certificate
      warm)
- [ ] Zombie zvols pruned (cluster_v3 / cluster_v2 / temporarybackups
      per the DR skeleton caution) — only after Phase D green — so a
      real recovery never has to disambiguate them
- [ ] Execution report appended to this runbook: verified actuals only

## Execution report (2026-11-08 — verified actuals)

Scope: only what was verified live during and after the window is
recorded here. Timings and pre-console-fix bench actuals are left to
the operator's own notes.

**Phase C/D status: NOT executed.** tank-vm was not created, the VM
was not rebuilt, and the ADR-001/ADR-004 acceptance tests have not
run — the spare NVMe is still empty. The structural fix this runbook
exists for (etcd fsync isolation per ADR-004) is still pending; only
its hardware prerequisite is now in place. The 2026-11-08 window
covered the board swap, bring-up, console fix, and GPU passthrough —
not the migration.

- Console fix (in-window correction): the Phase A BIOS law was
  incomplete. With Onboard VGA = Enabled alone, the GPU still became
  the primary console and the AST2500 KVM stayed black. Fix: Primary
  Graphics Adapter = Onboard, verified — KVM shows full POST and
  console. The Phase A checklist above is corrected accordingly.
- IOMMU: Enabled in BIOS (AMD CBS → NBIO Common Options) as the
  prerequisite for GPU passthrough.
- GPU passthrough: the GTX 1050 Ti (10de:1c82) enumerates on the new
  board at 10:00.0 (ASPEED at 22:00.0). Isolated in SCALE
  (isolated_gpu_pci_ids = 0000:10:00.0), host driver vfio-pci
  confirmed, GPU device attached to the cluster VM, and 10de:1c82
  verified present inside the node (driverless — the NVIDIA
  driver/extension work is post-window; patches/nvidia.yaml is an
  inert leftover from a previous attempt and the seed for it).
- Residue found and cleared: SCALE GPU isolation carried a stale entry
  from the old board (0000:27:00.0) that silently survived the swap.
  Lesson recorded in docs/operating-floor.md (hardware-change
  verification).
- GPU audio function 10:00.1 (HDMI audio) stays host-bound — SCALE
  isolation binds the GPU function only. Harmless for headless
  transcoding; if a VM boot ever fails with the GPU attached, isolate
  or pass 10:00.1 as well.
- TrueNAS updated in-window 25.10.7 → 25.10.8, sharing its single
  reboot with the GPU attach.
- VM autostart stays on (DR-correct steady state — the stack
  self-recovers after host reboots).
- BMC hardening: default admin password changed, custom admin account
  created, BMC moved to the management VLAN (switch-side access port;
  BMC-side VLAN tagging deliberately off — a BMC factory reset wipes
  BMC-side VLAN config and would orphan an untagged BMC on a trunk
  port). Cross-VLAN firewall rule pending.
- Cluster verified healthy after the final boot (DNS answers via
  blocky; node sees the GPU).

## Execution report (2026-11-20/21 — Phase C drill; verified actuals)

Basis: the commit/PR record of this repo (#496–#503), live
cluster census output read by the operator on 2026-11-21 (operating
floor verification rules), and operator-confirmed storage facts
from the same day's session (garage relocation, G3 window-time
replication, first salpica replication run). Only what those sources
support is claimed here.

**Drill executed; every restore verified; the backup write path
confirmed the first night after the rebuild.**

- Phase C ran per the addendum's window sequence: G1/G2 gates
  merged (#496, 16:05 UTC), VM stopped, rebuild from repo-pinned
  manifests, restores in the addendum's dependency order.
- In-window fixes (#499–#502): unifi restore destination re-enabled
  (missed by the G2 sweep); forgejo ReplicationSource guard field
  is spec.paused, not a CNPG-style suspend; invalid restic.unlock
  dropped from the restore destination.
- Restores verified in-cluster (per the settle commit #503): four
  CNPG recoveries (immich, nextcloud, paperless-ngx, vaultwarden)
  plus authelia and lldap via the G1 recovery wiring; authelia and
  vaultwarden PVCs; forgejo data PVC restored via the one-shot
  ReplicationDestination (completed 20:31:42Z, verified in the UI,
  PKM vault confirmed browsing); all VolSync destinations synced.
- Settle (#503, merged 20:39 UTC): the G2 writer suspends revert —
  15 VolSync pushers re-enabled, 6 CNPG ScheduledBackups resumed,
  forgejo paused guard removed, temporary forgejo restore
  destination deleted. G1 recovery wiring kept as the standing
  seed-on-empty posture.
- Backup verification 2026-11-21 (live kubectl census per the
  operating floor — qualified kind names and ReplicationSource
  status, never absence of errors): a CNPG catch-up generation
  completed 20:43 UTC 2026-11-20 for all six databases right after
  the settle, and the first scheduled nightly cycle on the rebuilt
  cluster completed green — 6/6 backup.postgresql.cnpg.io
  completed 00:25–01:01 UTC 2026-11-21 (vaultwarden 00:25, immich
  00:35, nextcloud 00:38, paperless-ngx 00:46, lldap 00:58, authelia
  01:01); VolSync 16/16 pushers Successful with lastSyncTime
  00:01–01:11 UTC (media apps first in the window, unifi 00:33,
  forgejo 01:07, per their crons). The drill therefore proved both
  directions: restore-from-backups and resumed backup writes.

Phase D still owes (operator-confirmed open as of 2026-11-21):

- [ ] [VERIFY] Rebuilt VM placement: confirm the system zvol's pool
      (tank-vm per plan) before ticking any Phase D storage item
- [ ] etcd fsync latency vs pre-swap numbers — the ADR-001/ADR-004
      acceptance numbers, not yet measured
- [ ] ADR-001 acceptance test: restore burst under AI load
- [ ] NVMe SMART monitoring in Grafana
- [ ] Zombie zvol prune — cluster_v3 / cluster_v2 / temporarybackups
      confirmed still present 2026-11-21
- [ ] Standing replication guard (G3, corrected 2026-11-21): the
      window-time cover executed as designed — one-time garage-dataset
      replication to chocolate-mint before the VM shutdown
      (operator-confirmed; [VERIFY: chocolate-mint replication
      datasets/mounts on the live read] stays). The periodic
      strawberry → chocolate-mint task was never placed and is
      obsolete: Garage moved to whippedcream/encrypted/appdata/garage
      (2026-11-20, before the backup wave — the verified census ran
      against the new location), and strawberry retirement is in
      progress (SMR mirror member). A scheduled off-site
      replication to salpica ran for the first time the night of
      2026-11-20/21 — a cover class G3's design could not provide.
      [VERIFY: task scope, schedule, raw/encrypted sends — the
      snapshot currently fires BEFORE the VolSync/CNPG wave
      (00:01–01:11 UTC), misaligning the off-site copy by a backup
      generation; align it after the wave. Retain the frozen
      chocolate-mint replica until salpica proves consecutive green
      cycles, then prune it in the strawberry-retirement cleanup —
      the off-site gap is closed only when proven, not when first
      run]
- [ ] whippedcream co-location decision: the backup plane now
      shares the pool that hosts the VM zvols — one pool death takes
      cluster state and all backups together, making the open
      VM-placement verification above load-bearing for the ADR-004
      etcd-fsync isolation goal. Record a deliberate decision (ADR or
      runbook line) once placement is confirmed

## Reference: current VM config (midclt vm.query, 2026-10-10)

VM `talos_cluster` (id 6), RUNNING, autostart on. 32 GB RAM, 1 socket ×
5 cores × 2 threads, cpu_mode HOST-MODEL, UEFI (OVMF_CODE.fd), no TPM,
no secure boot. VIRTIO disk via zvol (system zvol:
whippedcream/vm-zvols/talos_systemdrive_2026-09-14), VIRTIO NIC on br0,
SPICE display bound to 0.0.0.0 with password — change the bind to
127.0.0.1 at recreation (see "Console access" below). The Talos installer ISO
(strawberry/encrypted/install/metal-amd64.iso) is still attached as CDROM
— a rebuild leftover; do not carry it over unless reinstalling. Display
password and NIC MAC deliberately not recorded (ADR-002 redaction rule;
the disk `serial` in the VM config is a libvirt-emulated value, not a
hardware identifier).

Update 2026-11-08: a GPU device (isolated 0000:10:00.0, GTX 1050 Ti)
is attached to the VM; see the Execution report. Config otherwise as
recorded above.

## Reference: X470D4U PCIe / M.2 layout (per ADR-004 Amendment)

Expansion slots, top → bottom: PCIE6 (x16 physical and electrical, Gen3,
CPU lanes; auto-switches to x8/x8 when PCIE4 is also populated; supports
x4/4/4/4 bifurcation), PCIE5 (x8 physical, x4 electrical, CPU lanes —
LSI 9207-8i HBAs confirmed working there by owners), PCIE4 (x16 physical,
x8 electrical, CPU lanes). A dual-slot GPU in PCIE6 ends exactly at
PCIE5: tight but usable with a true 2.0-slot card; 2.2-slot and thicker
cards block PCIE5; PCIE4 is never blocked. M.2: M2_1 (PCIe 3.0 x2 or
SATA3) and M2_2 (~2 GB/s class, x4/x2 depending on documentation) — both
chipset-attached, not CPU lanes; accepted per ADR-004 (bandwidth is not
the goal, fsync-latency isolation is). Onboard storage: 8 SATA ports
(6x X470 chipset incl. 1 SATA-DOM port, 2x ASMedia ASM1061) — exactly
enough for the 8 data disks, zero headroom. Networking: dual Intel i210
GbE + dedicated IPMI LAN port (AST2500 with RTL8211E NCSI). BMC hygiene:
update AST2500 firmware on an isolated link before real-LAN exposure;
never expose the BMC to WAN.

## Console access (VM display)

At recreation, bind the SPICE display to 127.0.0.1 instead of 0.0.0.0
and reach the console from the desktop through the existing SSH path:

    ssh -N -L 5902:127.0.0.1:5902 -L 5903:127.0.0.1:5903 root@<truenas-host>
    remote-viewer spice://127.0.0.1:5902     # or browser: http://127.0.0.1:5903

Keep the SPICE password: the loopback bind, the SSH key, and the password
are layered, and the password remains the gate on the tunneled port.
DR Phase 0 already requires SSH keys on the desktop, so console access
adds no new recovery dependency. This is the documented
TrueNAS/remote-viewer pattern; no secrets, IPs, or internal hostnames
recorded (ADR-002 rule). Verify the bind after the swap on the host:

    ss -tlnp | grep 590    # expect 127.0.0.1 entries only

## Rollback

- New board fails to POST with the CPU: revert to the old board — a
  full second board swap (disassemble, remount, re-cable 8 SATA,
  reseat GPU); budget 1.5–2 h, not minutes. Interface names revert
  with the board, and SATA port order is irrelevant to ZFS import, so
  the old host comes back without config churn. Keep the old board
  until Phase D passes; sell only after the write-up.
- SATA port or cabling trouble mid-swap: install the SAS HBA (cold spare)
  in PCIE4 (x8, never blocked by the GPU) and continue; PCIE5 is only
  usable if the GPU is a true 2.0-slot card (2.2-slot and thicker cards
  block it) — check GPU thickness before relying on it. Do not abort
  the maintenance window over a port issue.
- Rebuild stalls: the old VM zvol stays untouched until Phase D passes —
  do not destroy it early.
- Phase C restore-window semantics (addendum 2026-11-20): before
  first divergence (same day, pre-restore) — destroy the new zvols,
  reattach the old system zvol, boot. After the first successful
  restores the old zvol's etcd is stale: rollback then means
  retry-from-backups, not revert — which is exactly what this drill
  is testing. If two apps restore and a third will not, abort means
  old zvol + known-good empty-gap analysis, restoring the missing
  app from its same Garage backup on the old box. Do not fight it.

## Afterward

- [ ] Write the recovery report; update this runbook and
      DISASTER-RECOVERY.md with actuals (pool names, timings, surprises)
- [ ] Resolve the [VERIFY] markers in ADR-001, ADR-004, and here
- [ ] Sell or rehome the replaced mainboard
