---
tip: subansamblu-cad
proiect: XtraChallenge-2027
cod_piesa: "NOVA-01"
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
tags: [xc27, cad, subansamblu, aripa]
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=24|PDF p.24]]

# SA-01 — Aripa Principală

> [!info] Fișă Sub-ansamblu CAD — NOVA-01
> - **Cod piesă:** `= this.cod_piesa` · **Revizie:** `= this.revizie` · **Status:** `= this.status`
> - **Responsabil:** `= this.responsabil` · **Material principal:** `= this.material_principal`
> - **Link Onshape (Web Viewer):** `= choice(this.onshape_url, "[Deschide în Onshape](" + this.onshape_url + ")", "_Adaugă URL în frontmatter: onshape_url_")`

---

## Constrângeri Regulament Aplicabile

- **Test static încovoiere (*wingtips*):** [[06 - Structura, Buget si Penalizari#^test-aripa-10cm|Ridicare cu payload, palme max. 10 cm dinspre vârf]] — ranforsare locală obligatorie pe ultimii $10\text{ cm}$ ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=24|PDF p.24]]).
- **Marcaje obligatorii:** [[06 - Structura, Buget si Penalizari#^marcaje-10cm|Număr echipă ≥ 10 cm pe extrados și intrados aripă]] + logo **UPB / NOVA** ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=20|PDF p.20]]).
- **Cote verificate la inspecție:** [[01 - Desene Tehnice si Rapoarte#^desene-12-cote|Anvergură, coardă încastrare, coardă extremitate]] (toleranțe [[01 - Desene Tehnice si Rapoarte#^tolerante-desene|±1% / ±3.5%]]).
- **Segmentare cutie transport:** [[02 - Cutie Transport si Modularitate#^regula-1300mm|Toate tronsoanele aripii trebuie să încapă în L+l+H ≤ 1300 mm]].

---

## Previzualizare 3D & Capturi

> [!tip]- Model 3D (`3D_Models/`) & Capturi Onshape
> - Model 3D: *(salvează `NOVA-01_Aripa.stl` în `3D_Models/` și adaugă `![[NOVA-01_Aripa.stl]]`)*
> - Capturi profil / lonjeron / baionete: *(adaugă capturi Onshape sau schițe `Excalidraw/`)*

---

## Note de Fabricație & Interfețe

- **Structură internă:** Lonjeron principal, nervuri, baionete cu pini anti-rotație, ranforsare locală *wingtips* ($0\text{–}100\text{ mm}$).
- **Interfețe:** Prindere pe [[SA-02 - Fuzelaj si Cala Payload|SA-02 Fuzelaj]], conectori rapizi servomotoare eleroane/flapsuri spre [[SA-04 - Propulsie si Integrare Electronica|SA-04 Electronică]], packing în [[SA-06 - Cutie Transport si Dispozitive Incarcare|SA-06 Cutie Transport]].

---

## Checklist Pre-Design Freeze

- [ ] Analiză încovoiere statică + caz *wingtips* ($10\text{ cm}$, MTOW) finalizată pentru *Structural Design* #cad ⏫ 📅 2027-04-25
- [ ] Lungimea tronsoanelor aripii verificată în `Packing_TransportBox` ($\le 1300\text{ mm}$) #cad ⏫ 📅 2027-04-25
- [ ] Masă estimată (`masa_estimata_g`) și cost retail (`cost_eur`) actualizate în frontmatter #cad 🔼 📅 2027-04-25
- [ ] Export `.stl` / `.3mf` salvat în `3D_Models/` #cad 🔼 📅 2027-04-25
