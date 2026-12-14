# Updating GutOmicsAtlas data

Short operator guide: **where files live** and **what to restart** after a swap.
Paths below are absolute on this host. App code lives in `/home/ubuntu/website/webserver/`; bulk data lives under `/home/ubuntu/website/data/`.

---

## Quick map

| What users see | Where the bytes live | Served / used by |
|----------------|----------------------|------------------|
| scRNA Result Chart plots | RDS under `data/REVISED_DATA/scRNA/…` | R `scRNAfunction.R` (9025), `EECplot.R` (9028) |
| snATAC Result Chart plots | RDS under `data/atac/…` | R `atacallcells.R` (9026), `atacepithelial.R` (9027) |
| Spatial gene PNGs | `data/Xenium/Xenium figures/{GENE}.png` | FastAPI `/st/…` and `/data/st/…` |
| Overview / static figures | `webserver/frontend/public/imgs/` | Built into `frontend/dist/imgs/` → `/imgs/…` |
| Download buttons (RDS, `.R`, CSV) | `webserver/revision_prepared/downloads/` | FastAPI `/downloads/…` |
| Gene dropdowns | `frontend/src/data/*.ts` (+ `gene_data/*.json` for AI) | Frontend build; AI allowlists |

After changing **RDS**, restart the matching R server(s).  
After changing **frontend imgs / gene lists / UI**, rebuild the frontend (or run `utils/restart_webserver.sh`).  
After changing **`/downloads`**, restart Python only if the mount was added/removed; new files in that folder are picked up immediately.

```bash
cd /home/ubuntu/website/webserver
bash utils/restart_r_servers.sh      # all four R backends
bash utils/restart_webserver.sh      # npm build + server.py
```

---

## 1. scRNA RDS (live Result Charts)

| Cell type | Stage | File |
|-----------|-------|------|
| Epithelial | Fetal | `/home/ubuntu/website/data/REVISED_DATA/scRNA/Fetal/Epithelialcells/fetalsample.rds` |
| Epithelial | Adult | `/home/ubuntu/website/data/REVISED_DATA/scRNA/Adult/Epithelialcells/adultintestine.rds` |
| Enteroendocrine | Fetal | `/home/ubuntu/website/data/REVISED_DATA/scRNA/Fetal/EECs/eecupdated.rds` |
| Enteroendocrine | Adult | `/home/ubuntu/website/data/REVISED_DATA/scRNA/Adult/EECs/adultEECs.rds` |

Paths are hardcoded in `resources/scRNAfunction.R` and `resources/EECplot.R`.

**Update:** replace the file (keep the same name), then restart:

- Epithelial → `gut_scrna_epi` (port **9025**)
- EEC → `gut_scrna_eec` (port **9028**)

Optional: clear stale plot cache `rm -f /tmp/r_cache_gut_scrna_epi/*` (or `_eec`).

---

## 2. snATAC RDS (live Result Charts)

| View | File |
|------|------|
| All cell types | `/home/ubuntu/website/data/atac/All_cells/allcellsatac.rds` |
| Epithelial | `/home/ubuntu/website/data/atac/Epithelial/Epithelialnew.rds` |

Fragment files stay under `/home/ubuntu/website/data/atac/source-selected/…` (paths set inside the R scripts).

**Update:** replace the RDS (same name). For all-cells, keep `DefaultAssay ← "ATAC"` in `resources/atacallcells.R` before `CoveragePlot`. Restart:

- All cells → `gut_atac_all` (**9026**)
- Epithelial → `gut_atac_epi` (**9027**)

Optional: `rm -f /tmp/r_cache_gut_atac_all/*` (or `_atac_epi`).

---

## 3. Spatial transcriptomics gene PNGs

- **Live dir:** `/home/ubuntu/website/data/Xenium/Xenium figures/`
- **URL:** `/st/{GENE}.png` (same files as `/data/st/{GENE}.png`)
- **Naming:** `{GENE}.png` (e.g. `LGR5.png`), not the long pack names

**Update:** drop/replace PNGs in that folder. No R restart. If the gene set changes, update `frontend/src/data/stGenes.ts` and `gene_data/st_genes.json`, then rebuild the frontend.

Overview / Spatial area static panels are **not** these files — they are under `frontend/public/imgs/spatial_trans_*.png`.

---

## 4. Overview figures & other static UI images

- Edit/copy into `frontend/public/imgs/`
- Rebuild: `cd frontend && npm run build` (or `utils/restart_webserver.sh`)

Common names: `scRNAumap*.png`, `scRNAdotplot*.png`, goblet/region CSVs used as DEG downloads from `/imgs/…`.

---

## 5. User downloadables (`/downloads/…`)

- **Dir:** `webserver/revision_prepared/downloads/`
- Layout mirrors modality, e.g. `scrna/fetal/epithelial/fetalsample.rds`, `snatac/allcells/atacallcells.R`, `spatial/…`
- Frontend links are hardcoded in `Scrna.tsx` / `Snatac.tsx` / `SpatialTranscriptomics.tsx`

**Update:** replace files in place (same relative paths). Restart Python only if you change `server.py` mount logic.

---

## 6. Gene dropdown / allowlists

| UI | Source file |
|----|-------------|
| scRNA (+ snATAC epithelial suggestions) | `frontend/src/data/scrnaGenes.ts` ↔ `gene_data/rna_atac_genes.json` |
| snATAC **all cells** | `frontend/src/data/atacAllGenes.ts` ↔ `gene_data/atac_all_genes.json` (from `atacallcellsgenes.csv`) |
| Spatial gene search | `frontend/src/data/stGenes.ts` ↔ `gene_data/st_genes.json` |

Keep the `.ts` and `.json` pairs in sync, then rebuild the frontend. AI chat uses the JSON via `gene_lists.py`.

---

## Checklist for a collaborator data drop

1. Identify modality (scRNA / snATAC / spatial / static overview / downloads).
2. Back up the live file (`mv foo.rds foo.rds.bak` or `*.pre_YYYYMMDD`).
3. Install under the **exact** path/name above.
4. Restart the right service(s); smoke-test one gene and `/health`.
5. If downloads or overview images changed, update `revision_prepared/downloads/` or `public/imgs/` and rebuild as needed.
6. If gene lists changed, regenerate the matching `*.ts` / `*.json` and rebuild.

See also: main [README.md](README.md) (architecture / restarts), [AI_README.md](AI_README.md) (chat tools).
