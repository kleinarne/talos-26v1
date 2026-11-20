# Disaster recovery

> **Status: SKELETON — almost entirely unrehearsed.** Drafted 2026-10-10 from
> memory notes; every hardware, storage, and service fact must be verified
> against the live system. The 2026-11-08 board swap exercised only pool
> import on the existing install; VM rebuild, cluster bootstrap, and data
> restore (the runbook's Phase C/D —
> docs/runbooks/board-swap-etcd-isolation.md, Execution report) were NOT
> executed and remain theory. Execute a full rehearsal recovery on a spare
> disk/VM before relying on this document. After each real or rehearsal recovery, update
> this file from what actually happened (see RECOVERY-REPORT pattern in
> dwoitzik/homelab-infrastructure).

## What must survive (assumption list)

If these are gone, this document cannot help:

1. This repository (public GitHub, clone on desktop as hedge)
2. SOPS/age private key — password manager and/or paper copy (exact
   location deliberately not recorded in this public repo)
3. VolSync/Restic backup data + CNPG backups in Garage buckets.
   CNPG layer verified 2026-10-19: nightly barman base backups for every
   CNPG database except grafana (see "Known gaps"), staggered ~00:25–01:01
   UTC, plus continuous WAL archiving; ~30d recovery-window retention
   (operator prunes store + Backup CRs at aging-out; verified by catalog
   listing and CR census — 31 completed backups per database). Restore
   targets/credentials live in the SOPS clusterenv (`credentials.garage`
   block per app values). Note: schedules run UTC.
4. The storage disks themselves (ZFS pools, confirmed on-host
   2026-10-10: boot-pool; whippedcream = 2 TB SSD mirror (upgraded from
   1 TB), hosts the Talos VM system zvol and other VM zvols; strawberry
   = HDD mirror, hosts Garage (TrueNAS app; config, data, metadata and
   snapshot storage on hostpaths under /mnt/strawberry/appdata/garage-bk/
   — corrected 2026-11-20 from the TrueNAS UI) and holds zvol
   replications of whippedcream; chocolate-mint = RAID-Z1 3x8 TB,
   zfs replication target for the Garage appdata subtree
   (strawberry → chocolate-mint; pool-death cover only)
   **[VERIFY: chocolate-mint's actual replication datasets/mounts on
   the G3 live read → docs/runbooks/board-swap-etcd-isolation.md]**
5. DDNS (DOMAIN_0 in the SOPS-encrypted clusterenv) — router-side
   (UXG-Lite), survives cluster loss
6. Off-site copy of backups — **[MISSING: currently the backup target
   (Garage) runs on the TrueNAS host itself. See "Known gaps".]**

## Recovery phases

### Phase 0 — Preconditions
- [ ] Working desktop (CachyOS) with repo clone, SSH keys, SOPS age key
- [ ] Physical access to the TrueNAS host

### Phase 1 — Hardware and TrueNAS
- [ ] Reinstall TrueNAS SCALE 25.10.8 **[VERIFY: use an installer image you
      actually want to recover to]**
- [ ] Import ZFS pools (do not re-create; import preserves datasets and
      Garage backup data)

### Phase 2 — Backup target first
- [ ] Re-provision the Garage TrueNAS app (config/data as hostpaths
      under /mnt/strawberry/appdata/garage-bk/ — verified 2026-11-20
      from the TrueNAS UI) on the strawberry pool
- [ ] Verify buckets accessible and VolSync/CNPG backup data intact

### Phase 3 — Cluster
- [ ] Recreate the Talos VM **[VERIFY: still Clustertool? post-migration
      this step changes per ADR-001]**
- [ ] Bootstrap cluster from repo manifests (Kustomize + Flux)
- [ ] Verify Flux reconciles workloads

### Phase 4 — Data
- [ ] Restore PVCs via VolSync/Restic from Garage buckets
- [ ] Restore in the dependency order per the board-swap runbook's
      Phase C window sequence (blocky → lldap + authelia → unifi →
      forgejo → Home Assistant → media apps → paperless-ngx,
      vaultwarden, immich, nextcloud, actualserver → observability →
      librespeed last)
- [ ] Restore CNPG databases from backups — bootstrap each Cluster in
      recovery mode against the same object store (TC values
      `cnpg.main.mode: recovery` + `recovery: { credentials: ... }`;
      `recovery.enabled` no longer exists — the common ≥30.4 values
      schema rejects it, trueforge-org/truecharts#54863; barmanObjectStore
      destinationPath, endpointURL, and S3 credentials from the app's
      clusterenv values). Base backup + WAL = PITR from the oldest
      retained backup (~30d window).
- [ ] CAUTION — fresh-install backup clobbering (PKM Cluster Disaster
      Recovery founding artifact, 2026-11-14): a fresh install fires the
      first VolSync sync and the immediate CNPG scheduled backup BEFORE
      restored data is in place. Suspend backup writers first
      (install → restore → verify → unsuspend): on restore day set
      `scheduledBackups[].suspend: true` and volsync `src.enabled: false`
      per app, and unsuspend only after verifying the restore.
- [ ] CAUTION when verifying: `kubectl get backup` resolves to
      Longhorn's kind on this cluster and shows empty — always
      `kubectl get backup.postgresql.cnpg.io -A` (see
      docs/operating-floor.md, "Cluster-state verification").

### Phase 5 — Verification checklist (per service)
- [ ] Blocky DNS (LAN hostname resolution — restores first or other
      services' hostnames fail; concrete order: Phase C window
      sequence in docs/runbooks/board-swap-etcd-isolation.md)
- [ ] Unifi controller
- [ ] lldap + authelia (auth dependency for other services)
- [ ] Home Assistant (E3DC solar)
- [ ] Paperless — verify document data restored from PVC backup
- [ ] Jellyfin
- [ ] Grafana / kube-prometheus-stack
- [ ] Loki logging, OpenObserve
- [ ] Forgejo + PKM vault repo (per ADR-003; verify push/pull from
      mobile Working Copy)
- [ ] VolSync nightly backup jobs run again and succeed
- [ ] HTTPS reachable for all services (cert-manager/reverse proxy)
      **[VERIFY: reverse proxy setup]**

## Known gaps (fix before relying on this)

- **Backup target co-located with the cluster:** Garage runs on the
  TrueNAS host.
  A house-level event (fire, ransomware across the box) loses the backup
  data too. Add an encrypted off-site copy (friend's box or object
  storage) — this outranks any documentation concern.
- **Rehearsal never executed:** this document is theory until a rehearsal
  recovery has been performed and written up. The Phase C/D execution
  addendum (2026-11-20, docs/runbooks/board-swap-etcd-isolation.md)
  makes the NVMe rebuild drill that rehearsal; this entry closes with
  the Phase D report.
- **WireGuard clients** have a known DNS-update issue after reconnect —
  do not lose remote access during recovery expecting WireGuard DNS to
  "just work".
- **Stale VM zvols from earlier rebuilds:** whippedcream carries two
  superseded dated talos_systemdrive zvols (~166 GB total), and
  strawberry holds orphaned replication zvols (cluster_v3 ~426 GB and
  ~485 GB under "temporarybackups", cluster_v2 ~41 GB, plus an empty
  cluster_recoverytest stub) whose source zvols no longer exist on
  whippedcream. Until an off-site copy exists these are de facto the most
  recent full-VM copies — keep them, but prune after the board-swap
  Phase D passes (docs/runbooks/board-swap-etcd-isolation.md) so a real
  recovery does not have to disambiguate zombie cluster_v3 copies.
- **[FILL IN: secrets inventory — everything not covered by SOPS in the
  repo]**
- **lldap and authelia have CNPG backups but no committed restore path**
  (found 2026-11-15 while fixing the common-30.4 schema breakage: neither
  sets `cnpg.main.mode: recovery`, so a rebuild bootstraps both clusters
  empty). Restore-path values plus backup-writer suspend guards are
  gated G1 work in the PKM Cluster Disaster Recovery project.
  Status 2026-11-20: values and guards parked as talos-26v1 draft
  PR #496 (G1 restore paths for both apps, G2 fleet-wide writer
  suspends, plus a line-ending fixup); merge at the Phase C window
  open; these gap entries close by reference to the board-swap
  Phase D execution report.
- **CNPG restores never exercised:** backups are proven present and
  coherent (2026-10-19 census), but a recovery-bootstrap drill has never
  been run. Until it has, Phase 4 CNPG restore is theory, consistent
  with this document's overall rehearsal gap.
- **grafana is deliberately unbacked at the CNPG level** (decided
  2026-10-19, superseding the previously drafted backups-block fix):
  its database holds no durable content — zero custom dashboards
  exist and the kube-prometheus-stack defaults are chart-provisioned
  from this repo. Grafana is reconstructible from the Helm release
  alone; the VolSync PVC layer remains as crash-snapshot insurance.
  Revisit on the first dashboard created in the grafana UI: move it
  to Git-provisioned dashboards or explicitly accept its loss; add a
  CNPG backup config only if UI-created state cannot live in Git.
