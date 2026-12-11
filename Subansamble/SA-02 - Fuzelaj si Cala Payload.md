---
tip: subansamblu-cad
proiect: XtraChallenge-2027
cod_piesa: "NOVA-02"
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
tags: [xc27, cad, subansamblu, fuzelaj, payload]
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23|PDF p.23]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=40|Fig. 6]]

# SA-02 — Fuzelaj și Cală Payload

> [!info] Fișă Sub-ansamblu CAD — NOVA-02
> - **Cod piesă:** `= this.cod_piesa` · **Revizie:** `= this.revizie` · **Status:** `= this.status`
> - **Responsabil:** `= this.responsabil` · **Material principal:** `= this.material_principal`
> - **Link Onshape (Web Viewer):** `= choice(this.onshape_url, "[Deschide în Onshape](" + this.onshape_url + ")", "_Adaugă URL în frontmatter: onshape_url_")`

---

## Constrângeri Regulament Aplicabile

- **Cală orez & CG dublu:** [[05 - Payload Bay, CG si Pitstop#^payload-orez|Orez vrac (ρ ≈ 0.89 kg/L, ≥ 200 g), independență structurală totală, CG verificat gol & încărcat]].
- **Pitstop & siguranță trapă:** [[05 - Payload Bay, CG si Pitstop#^pitstop-120s|Descărcare ≤ 120 s + zăvor mecanic sigur]] *(respingerea trapei anulează integral bonusul +25%)*.
- **Integrare telemetrie:** [[03 - Integrare Cutie Telemetrie#^telemetrie-cote|90 × 90 × 30 mm, 2 inserții M3 (pas 82 mm), XT60 (pas 50 mm), acces arming connector]].
- **Keep-Out Area:** [[03 - Integrare Cutie Telemetrie#^telemetrie-keepout|Fața superioară liberă + deschidere 20° spre cer]] *(obligatoriu pentru re-flight)*.

---

## Previzualizare 3D & Capturi

> [!tip]- Model 3D (`3D_Models/`) & Capturi Onshape
> - Model 3D: *(salvează `NOVA-02_Fuzelaj.stl` în `3D_Models/` și adaugă `![[NOVA-02_Fuzelaj.stl]]`)*
> - Secțiune cală orez & mecanism trapă: *(adaugă capturi Onshape sau schițe `Excalidraw/`)*

---

## Note de Fabricație & Interfețe

- **Structură:** Cadre structurale independente de cala payload; tăviță rigidă cu 2 inserții M3 pentru cutia de telemetrie.
- **Interfețe:** Încastrare [[SA-01 - Aripa Principala|SA-01 Aripă]], tub/prindere [[SA-03 - Ampenaj|SA-03 Ampenaj]], firewall [[SA-04 - Propulsie si Integrare Electronica|SA-04 Propulsie]], cadre tren [[SA-05 - Tren de Aterizare|SA-05 Tren Aterizare]].

---

## Checklist Pre-Design Freeze

- [ ] Centroid cală orez aliniat pe CG-ul gol; independență structurală verificată fără casetă/separatoare #cad ⏫ 📅 2027-04-25
- [ ] Dummy telemetrie ($90 \times 90 \times 30\text{ mm}$) + con *keep-out* $20^\circ$ fără interferențe în Onshape #cad ⏫ 📅 2027-04-25
- [ ] Mecanism zăvorâre mecanică trapă + etanșeitate anti-pierdere orez finalizate #cad ⏫ 📅 2027-04-25
- [ ] Masă estimată (`masa_estimata_g`) și cost retail (`cost_eur`) actualizate în frontmatter #cad 🔼 📅 2027-04-25
