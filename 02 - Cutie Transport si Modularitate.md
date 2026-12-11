---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: nota-tehnica
tags: [xc27, cad, regulament, cutie-transport, modularitate]
status: de-verificat
---

← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21|PDF p.21]]

# 02 · Cutie Transport și Modularitate

> [!danger] Regula 1300 mm — Dimensiuni Interioare
> Suma dimensiunilor **interioare** ale cutiei: <mark class="hl-red">L + l + H ≤ 1300 mm</mark> *(<mark class="hl-green">țintă CAD: 1285–1290 mm</mark>)* ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21|PDF p.21]]).

^regula-1300mm

## Conținut Cutie (v1.03)

| Regim | Elemente | Sursă |
| :--- | :--- | :--- |
| **Obligatoriu simultan** | Toate piesele aeronavei (dezasamblare permisă) + <mark class="hl-yellow">dispozitivele de încărcare/descărcare payload (v1.03)</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=3\|PDF p.3]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=27\|p.27]] |
| **Exclus din cutie** | Scule, feronerie/organe asamblare, consumabile, radiocomandă, piese de schimb | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21\|PDF p.21]] |

^continut-cutie

## Asamblare, Orar & Buget

| Parametru | Valoare / Program | Detalii |
| :--- | :--- | :--- |
| **Timp asamblare** | Recomandat <mark class="hl-green">&lt; 30 min</mark> | Fereastră reală dimineața: **25 min** ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21\|PDF p.21]]). |
| **Ziua Tehnică (`06/07`)** | Cutie `08:45–09:30` · Asamblare `09:30` | UPV Valencia ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=13\|PDF p.13]]). |
| **Zile Zbor (`07–09/07`)** | Cutie `08:00–08:20` · Asamblare `08:20` · Zbor `08:45` | Torre RC Casinos ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=25\|PDF p.25]]). |
| **Regim buget 450 €** | Cutie: **exclusă** · Dispozitive payload: <mark class="hl-yellow">incluse (v1.03)</mark> | Vezi [[06 - Structura, Buget si Penalizari#^buget-450\|Buget 450 €]]. |

^timp-asamblare

## Penalizări Cutie Transport

| Abatere | Penalizare | Sursă |
| :--- | :--- | :--- |
| **Depășire $\le 1\text{ cm}$** peste 1300 mm | <mark class="hl-yellow">-10 pct / discrepanță</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36\|PDF p.36]] |
| **Depășire $> 1\text{ cm}$** peste 1300 mm | <mark class="hl-red">Până la -500 pct / discrepanță</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36\|PDF p.36]] |
| **Extragere piese fără autorizație** | <mark class="hl-red">-50 pct + zbor anulat (repetat: DQ)</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21\|PDF p.21]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36\|p.36]] |

^penalizari-cutie

> [!note]- Calculator / Checklist
> ```math
> L_mm = 700
> l_mm = 350
> H_mm = 220
> suma_mm = L_mm + l_mm + H_mm
> marja_ramasa_mm = 1300 - suma_mm
> ```
> - [ ] Subansamblu CAD `Packing_TransportBox` (aeronavă + dispozitive payload, fără interferențe) #cad ⏫ 📅 2027-04-25
> - [ ] Baionete aripi dimensionate (inclusiv [[06 - Structura, Buget si Penalizari#^test-aripa-10cm|test wingtips 10 cm]]) + pini anti-rotație #cad ⏫ 📅 2027-04-25
> - [ ] Îmbinări rapide ampenaj + conectori MPX etichetați + packing inclus pe [[01 - Desene Tehnice si Rapoarte#^desene-4-planse|Planșa 3–4]] #cad 🔼 📅 2027-04-25
> - [ ] **Test fizic:** Asamblare completă din cutie cronometrată în `< 30 min` #cad ⏫ 📅 2027-06-22
