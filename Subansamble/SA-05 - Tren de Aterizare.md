---
tip: subansamblu-cad
proiect: XtraChallenge-2027
cod_piesa: "NOVA-05"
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
tags: [xc27, cad, subansamblu, tren-aterizare]
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=42|Fig. 11 (p.42)]]

# SA-05 — Tren de Aterizare

> [!info] Fișă Sub-ansamblu CAD — NOVA-05
> - **Cod piesă:** `= this.cod_piesa` · **Revizie:** `= this.revizie` · **Status:** `= this.status`
> - **Responsabil:** `= this.responsabil` · **Material principal:** `= this.material_principal`
> - **Link Onshape (Web Viewer):** `= choice(this.onshape_url, "[Deschide în Onshape](" + this.onshape_url + ")", "_Adaugă URL în frontmatter: onshape_url_")`

---

## Constrângeri Regulament Aplicabile

- **Pistă & bonus decolare scurtă:** [[06 - Structura, Buget si Penalizari#^pista-tren|Pistă asfalt 60 × 10 m cu granulație grosieră (+ iarbă/pământ); bonus +25% (≤ 20 m) și +12.5% (≤ 40 m)]] ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=42|PDF p.42 · Fig. 11]]).
- **Buget & accesorii comerciale:** [[06 - Structura, Buget si Penalizari#^buget-450|Roțile și structura trenului comerciale sunt permise și intră în bugetul retail de 450 €]] *(piese de schimb identice recomandate!)*.
- **Gardă elice & acces payload:** Trenul trebuie să asigure gardă sigură pentru [[04 - Propulsie si Electronica#^motor-standard|elicea cu pas fix]] și să nu blocheze descărcarea în [[05 - Payload Bay, CG si Pitstop#^pitstop-120s|Pitstop ≤ 120 s]].

---

## Previzualizare 3D & Capturi

> [!tip]- Model 3D (`3D_Models/`) & Capturi Onshape
> - Model 3D: *(salvează `NOVA-05_Tren.stl` în `3D_Models/` și adaugă `![[NOVA-05_Tren.stl]]`)*
> - Diagramă unghi incidență la sol & *tail strike clearance*: *(capturi Onshape / `Excalidraw/`)*

---

## Note de Fabricație & Interfețe

- **Dimensionare:** Roți rezistente la abraziune pe asfalt grosier; ancorare în cadre structurale ale [[SA-02 - Fuzelaj si Cala Payload|SA-02 Fuzelaj]] (independent de cala payload).
- **Modularitate:** Demontabil ușor pentru încadrare în [[SA-06 - Cutie Transport si Dispozitive Incarcare|SA-06 Cutie Transport]] ($\le 1300\text{ mm}$).

---

## Checklist Pre-Design Freeze

- [ ] Gardă la sol elice ($\ge 30\text{–}50\text{ mm}$) și *tail strike clearance* verificate în CAD #cad ⏫ 📅 2027-04-25
- [ ] Geometrie optimizată pentru rulaj scurt ($\le 20\text{ m}$ — bonus `+25%`) și zero interferență cu trapa de orez #cad 🔼 📅 2027-04-25
- [ ] Masă estimată (`masa_estimata_g`) și cost retail (`cost_eur`) actualizate în frontmatter #cad 🔼 📅 2027-04-25
