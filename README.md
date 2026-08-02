# Sanford Lab — Bioinformatics

Analysis code, cluster documentation, and protocol notes for the Sanford Lab
direct-RNA sequencing work at UC Santa Cruz.

Christian Ortiz · MCD Biology, UCSC · Sanford Lab / Miga Lab

---

## What's here

| Path | Contents |
|---|---|
| `docs/` | Cluster and tool references |

### Documentation

- **[`docs/slurm-phoenix-cheatsheet.md`](docs/slurm-phoenix-cheatsheet.md)** — SLURM
  reference for the Phoenix cluster. `sbatch` / `squeue` / `sacct` / `sinfo`, every
  format code, job states, pending-reason codes, array jobs, and how to size a job
  from measured precedent instead of guessing. Every node name and number was read
  off the cluster, not copied from documentation.

---

## What is deliberately NOT here

No sequencing data. No BAMs, no FASTQ, no count matrices, no result tables, no
reference genomes. Those live on the cluster at
`/private/groups/migalab/cfortiz/` and are covered by `.gitignore`.

This matters: the direct-RNA work involves unpublished results and constructs made
by other people in the lab. Code and documentation are safe to version; data is not
mine to publish.

---

## Cluster

| | |
|---|---|
| Login node | `mustard` |
| Compute nodes | `phoenix-06` … `phoenix-24` |
| Scheduler | SLURM |
| Node size | 256–384 cores, ~2 TB RAM |

---

## Conventions

Filenames follow `YEAR_MONTH_DAY_PROJECT_DOCTYPE_specific-content_vN.ext`. The
content slot is mandatory — no bare `notes.md` or `handoff.docx`. Date only, no time.
Hyphens inside a slot, underscores between slots.

Scripts record, in their header, every environment value they hardcode and where
that value was verified. A path that has not been checked on the filesystem is
marked `UNVERIFIED` rather than assumed.
