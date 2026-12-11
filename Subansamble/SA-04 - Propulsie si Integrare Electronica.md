---
tip: subansamblu-cad
proiect: XtraChallenge-2027
cod_piesa: "NOVA-04"
responsabil: "TBD"
status: "concept" # concept | cad-in-lucru | review | freeze | fabricat
parte_din_aeronava: true
masa_estimata_g: 150
masa_reala_g: 0
cost_eur: 0
inclus_in_buget: true
material_principal: "Electronice + Firewall compozit/placaj"
onshape_url: ""
fisier_3d: ""
revizie: "v0.1"
tags: [xc27, cad, subansamblu, propulsie, electronica]
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21|PDF p.21–22]]

# SA-04 — Propulsie și Integrare Electronică

> [!info] Fișă Sub-ansamblu CAD — NOVA-04
> - **Cod piesă:** `= this.cod_piesa` · **Revizie:** `= this.revizie` · **Status:** `= this.status`
> - **Responsabil:** `= this.responsabil` · **Material principal:** `= this.material_principal`
> - **Notă masă inițială:** `masa_estimata_g: 150` reprezintă masa cunoscută a cutiei de telemetrie (`≈ 150 g`) — adaugă masele pentru motor, elice, ESC, LiPo 3S, baterie auxiliară, RX și servomotoare imediat ce componentele sunt selectate!
> - **Link Onshape (Web Viewer):** `= choice(this.onshape_url, "[Deschide în Onshape](" + this.onshape_url + ")", "_Adaugă URL în frontmatter: onshape_url_")`

---

## Constrângeri Regulament Aplicabile

- **Motor, elice & ESC:** [[04 - Propulsie si Electronica#^motor-standard|Exclusiv Emax GT2820/06 985kV (suport fix), elice pas fix demontabilă (declarată în TR), ESC ≥ 40 A (fără step-up)]].
- **Baterii, switch & RC:** [[04 - Propulsie si Electronica#^baterii-acces|LiPo max. 3S (XT60 accesibil fără demontare), baterie auxiliară separată (≥ 600 mAh) + întrerupător extern obligatoriu, RC 2.4 GHz fără autonomie/FPV]].
- **Interfață telemetrie:** [[03 - Integrare Cutie Telemetrie#^telemetrie-cote|XT60 Tată (stânga, baterie) & XT60 Mamă (dreapta, ESC) la pas 50 mm + acces arming connector]].

---

## Previzualizare 3D & Capturi

> [!tip]- Model 3D (`3D_Models/`) & Capturi Onshape
> - Model 3D: *(salvează `NOVA-04_Propulsie.stl` în `3D_Models/` și adaugă `![[NOVA-04_Propulsie.stl]]`)*
> - Schemă electrică & traseu cabluri: *(realizează în `Excalidraw/` pentru Planșa 3–4)*

---

## Note de Fabricație & Interfețe

- **Firewall & răcire:** Suport rigid motor pe cotele `Emax GT2820/06 985kV` + canale răcire ESC/LiPo 3S.
- **Interfețe:** Montare în botul [[SA-02 - Fuzelaj si Cala Payload|SA-02 Fuzelaj]], gardă la sol față de [[SA-05 - Tren de Aterizare|SA-05 Tren Aterizare]], conexiuni rapide spre [[SA-01 - Aripa Principala|SA-01]] și [[SA-03 - Ampenaj|SA-03]].

---

## Checklist Pre-Design Freeze

- [ ] Modelul exact al elicei (pas fix) ales, verificat la garda la sol și notat pentru declarare în *Technical Report* #cad ⏫ 📅 2027-04-25
- [ ] Acces extern fără demontare pentru XT60 LiPo 3S și întrerupătorul bateriei auxiliare verificat în CAD #cad ⏫ 📅 2027-04-25
- [ ] Layout electronică complet pregătit pentru [[01 - Desene Tehnice si Rapoarte#^desene-4-planse|Planșa 3–4]] #cad 🔼 📅 2027-04-25
- [ ] Masă totală propulsie+electronică (`masa_estimata_g`) și cost retail (`cost_eur`) actualizate în frontmatter #cad 🔼 📅 2027-04-25
