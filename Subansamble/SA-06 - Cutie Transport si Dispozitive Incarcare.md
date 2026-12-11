---
tip: subansamblu-cad
proiect: XtraChallenge-2027
cod_piesa: "NOVA-06"
responsabil: "TBD"
status: "concept" # concept | cad-in-lucru | review | freeze | fabricat
parte_din_aeronava: false
masa_estimata_g: 0
masa_reala_g: 0
cost_eur: 0
inclus_in_buget: false
material_principal: "TBD"
onshape_url: ""
fisier_3d: ""
revizie: "v0.1"
tags: [xc27, cad, subansamblu, cutie-transport, payload]
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21|PDF p.21]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=27|p.27]]

# SA-06 — Cutie Transport și Dispozitive Încărcare

> [!info] Fișă Sub-ansamblu CAD — NOVA-06
> - **Cod piesă:** `= this.cod_piesa` · **Revizie:** `= this.revizie` · **Status:** `= this.status`
> - **Responsabil:** `= this.responsabil` · **Material principal:** `= this.material_principal`
> - **Parte din aeronavă (OEW):** `false` *(exclus automat din calculul OEW în [[07 - Dashboard Mase, Buget si Subansamble|Dashboard 07]])*
> - **Link Onshape (Web Viewer):** `= choice(this.onshape_url, "[Deschide în Onshape](" + this.onshape_url + ")", "_Adaugă URL în frontmatter: onshape_url_")`

> [!warning] Atenție la Bugetul de 450 € (Regulă v1.03)
> - **Cutia de transport** este **exclusă** din bugetul de 450 € (`inclus_in_buget: false`).
> - **Dispozitivele de încărcare / descărcare payload** (pâlnii, casete, buncăre) **INTRĂ în bugetul de 450 €** și trebuie să încapă simultan în cutie! Dacă au cost semnificativ, treceți costul lor într-o fișă separată `SA-07` cu `inclus_in_buget: true` și `parte_din_aeronava: false`, sau includeți-l în costul [[SA-02 - Fuzelaj si Cala Payload|SA-02]].

---

## Constrângeri Regulament Aplicabile

- **Limită dimensiuni interioare:** [[02 - Cutie Transport si Modularitate#^regula-1300mm|L + l + H ≤ 1300 mm]] *(țintă CAD: 1285–1290 mm)*.
- **Conținut obligatoriu & timp asamblare:** [[02 - Cutie Transport si Modularitate#^continut-cutie|Aeronavă + dispozitive payload simultan]] · [[02 - Cutie Transport si Modularitate#^timp-asamblare|Asamblare recomandată < 30 min (fereastră reală 25 min)]].
- **Regulă buget:** [[06 - Structura, Buget si Penalizari#^buget-450|Cutie exclusă din 450 €, dispozitive payload incluse în 450 €]].

---

## Previzualizare 3D & Capturi

> [!tip]- Model 3D (`3D_Models/`) & Capturi Onshape
> - Model 3D packing complet: *(salvează `NOVA-06_Packing.stl` în `3D_Models/` și adaugă `![[NOVA-06_Packing.stl]]`)*
> - Schemă așezare piese pentru [[01 - Desene Tehnice si Rapoarte#^desene-4-planse|Planșa 3–4]]: *(capturi Onshape)*

---

## Note de Fabricație & Interfețe

- **Protecție interioară:** Inserții spumă EVA/polistiren extrudat pentru a proteja bordurile de fugă, ampenajul și elicea.
- **Interfețe:** Găzduiește simultan [[SA-01 - Aripa Principala|SA-01]], [[SA-02 - Fuzelaj si Cala Payload|SA-02]], [[SA-03 - Ampenaj|SA-03]], [[SA-04 - Propulsie si Integrare Electronica|SA-04]], [[SA-05 - Tren de Aterizare|SA-05]] și dispozitivele de încărcare/descărcare orez.

---

## Checklist Pre-Design Freeze

- [ ] Ansamblu 3D `Packing_TransportBox` verificat cu toate piesele + dispozitive payload, $L+l+H \le 1290\text{ mm}$ #cad ⏫ 📅 2027-04-25
- [ ] Dispozitivele de încărcare/descărcare orez contorizate în BOM-ul de $450\text{ €}$ #cad ⏫ 📅 2027-04-25
- [ ] Test fizic real de despachetare și asamblare completă în `< 30 min` #cad ⏫ 📅 2027-06-22
