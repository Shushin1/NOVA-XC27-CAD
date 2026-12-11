---
tip: subansamblu-cad
proiect: XtraChallenge-2027
cod_piesa: "NOVA-03"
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
tags: [xc27, cad, subansamblu, ampenaj]
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=17|PDF p.17]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=20|p.20]]

# SA-03 — Ampenaj (Stabilizator Orizontal & Vertical)

> [!info] Fișă Sub-ansamblu CAD — NOVA-03
> - **Cod piesă:** `= this.cod_piesa` · **Revizie:** `= this.revizie` · **Status:** `= this.status`
> - **Responsabil:** `= this.responsabil` · **Material principal:** `= this.material_principal`
> - **Link Onshape (Web Viewer):** `= choice(this.onshape_url, "[Deschide în Onshape](" + this.onshape_url + ")", "_Adaugă URL în frontmatter: onshape_url_")`

---

## Constrângeri Regulament Aplicabile

- **Cote obligatorii Planșa 1:** [[01 - Desene Tehnice si Rapoarte#^desene-12-cote|Distanță bord atac aripă–ampenaj, anvergură/coardă stabilizator orizontal, înălțime/corzi stabilizator vertical]].
- **Marcaje pe derivă:** [[06 - Structura, Buget si Penalizari#^marcaje-10cm|Număr echipă ≥ 10 cm pe ambele fețe ale unei suprafețe verticale]] *(preferabil stabilizatorul vertical)*.
- **Toleranțe inspecție:** [[01 - Desene Tehnice si Rapoarte#^tolerante-desene|±3.5% (< 1 m) · ±1% (≥ 1 m)]] — schimbarea tipologiei după Design Freeze atrage până la `-200 pct`!

---

## Previzualizare 3D & Capturi

> [!tip]- Model 3D (`3D_Models/`) & Capturi Onshape
> - Model 3D: *(salvează `NOVA-03_Ampenaj.stl` în `3D_Models/` și adaugă `![[NOVA-03_Ampenaj.stl]]`)*
> - Detaliu îmbinare demontabilă & comenzi profundor/direcție: *(capturi Onshape / `Excalidraw/`)*

---

## Note de Fabricație & Interfețe

- **Modularitate:** Îmbinare demontabilă cu ghidaje anti-eroare pentru packing în [[SA-06 - Cutie Transport si Dispozitive Incarcare|SA-06 Cutie Transport]] și asamblare rapidă (`< 30 min`).
- **Interfețe:** Fixare pe grinda/coada [[SA-02 - Fuzelaj si Cala Payload|SA-02 Fuzelaj]], tije/servomotoare din [[SA-04 - Propulsie si Integrare Electronica|SA-04 Electronică]].

---

## Checklist Pre-Design Freeze

- [ ] Stabilizatorul vertical are suprafață plană suficientă pentru marcajul de **min. 10 cm** pe ambele fețe #cad ⏫ 📅 2027-04-25
- [ ] Toate cotele ampenajului și distanța bord atac aripă–ampenaj verificate pentru Planșa 1 #cad ⏫ 📅 2027-04-25
- [ ] Sistem prindere demontabilă cu auto-centrare verificat în `Packing_TransportBox` #cad 🔼 📅 2027-04-25
- [ ] Masă estimată (`masa_estimata_g`) și cost retail (`cost_eur`) actualizate în frontmatter #cad 🔼 📅 2027-04-25
