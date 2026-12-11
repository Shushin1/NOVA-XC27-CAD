---
tip: subansamblu-cad
proiect: XtraChallenge-2027
cod_piesa: "NOVA-XX"
responsabil: "TBD"
status: "concept" # concept | cad-in-lucru | review | freeze | fabricat
parte_din_aeronava: true
masa_estimata_g: 0
masa_reala_g: 0
cost_eur: 0
inclus_in_buget: true
material_principal: "TBD"
onshape_url: ""
fisier_3d: ""
revizie: "v0.1"
tags: [xc27, cad, subansamblu]
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf|PDF v1.03]]

# <% tp.file.title %>

> [!info] Fișă Sub-ansamblu CAD — NOVA UPB
> - **Cod piesă:** `= this.cod_piesa` · **Revizie:** `= this.revizie` · **Status:** `= this.status`
> - **Responsabil:** `= this.responsabil` · **Material principal:** `= this.material_principal`
> - **Link Onshape (deschide în Web Viewer):** `= choice(this.onshape_url, "[Deschide în Onshape](" + this.onshape_url + ")", "_Adaugă URL în frontmatter: onshape_url_")`

---

## Constrângeri Regulament Aplicabile

- Adaugă link-uri directe `#^block-id` către cerințele relevante din notele `01`–`06` (ex. [[01 - Desene Tehnice si Rapoarte#^design-freeze|Design Freeze 01/05/2027]]).

---

## Previzualizare 3D & Capturi

> [!tip]- Model 3D (`3D_Models/`) & Capturi Onshape
> Salvează exportul `.stl` / `.3mf` / `.obj` în `3D_Models/` și încorporează-l mai jos:
>
> - Model 3D: *(înlocuiește cu `![[NOVA-XX.stl]]`)*
> - Capturi / Schițe: *(lipește capturi Onshape sau link `Excalidraw/`)*

---

## Note de Fabricație & Interfețe

- **Proces fabricație:** CNC / Laser / Print 3D / Compozit *(completează)*
- **Interfețe cu alte sub-ansamble:** *(ex. baionete, inserții M3, trasee cabluri)*
- **Toleranțe critice:** [[01 - Desene Tehnice si Rapoarte#^tolerante-desene|±1% (≥ 1 m) · ±3.5% (< 1 m)]]

---

## Checklist Pre-Design Freeze

- [ ] Geometrie finalizată în Onshape, fără interferențe cu sub-ansamblele adiacente #cad ⏫ 📅 2027-04-25
- [ ] Masă estimată (`masa_estimata_g`) și cost retail (`cost_eur`) actualizate în frontmatter pentru [[07 - Dashboard Mase, Buget si Subansamble|Dashboard 07]] #cad 🔼 📅 2027-04-25
- [ ] Export model `.stl` / `.3mf` salvat în `3D_Models/` și planșe verificate #cad 🔼 📅 2027-04-25
