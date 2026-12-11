---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: nota-tehnica
tags: [xc27, cad, regulament, structura, buget, penalizari, wingtips, marcaje]
status: de-verificat
---

← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=20|PDF p.20–21]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=24|p.24]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36|p.36]]

# 06 · Structură, Buget, Marcaje și Penalizări

> [!danger] Test Static Încovoiere Aripă — Pre-Flight (înainte de FIECARE zbor)
> Cu **payload încărcat**, **2 membri** ridică aeronava de <mark class="hl-red">wingtips (palme max. 10 cm dinspre vârf)</mark> *(al 3-lea membru doar pt. stabilizare bot/coadă la aripi în săgeată/multiplane/zburătoare)* → <mark class="hl-red">ranforsare CAD obligatorie pe ultimii 10 cm</mark> ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=24|PDF p.24]]).

^test-aripa-10cm

## Configurație, Pistă & Bonus Decolare

| Parametru | Specificație | Referință |
| :--- | :--- | :--- |
| **Configurație & Originalitate** | Aripă fixă electrică, **100% originală** *(permise roți și structură tren comerciale)* | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=20\|PDF p.20]] |
| **Pistă (Torre RC Casinos)** | Asfalt <mark class="hl-blue">60 × 10 m</mark> granulație grosieră + iarbă/pământ | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=25\|PDF p.25]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=42\|Fig. 11 (p.42)]] |
| **Bonus decolare scurtă** | <mark class="hl-green">+25% (≤ 20 m)</mark> · <mark class="hl-green">+12.5% (≤ 40 m)</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=32\|PDF p.32]] |

^pista-tren

## Identificare & Marcaje

| Element | Specificație obligatorie | Zone de amplasare |
| :--- | :--- | :--- |
| **Număr echipă (`#01`–`#17`)** | <mark class="hl-blue">Înălțime minimă 10 cm</mark> | **Extrados aripă** · **Intrados aripă** · **Ambele fețe suprafață verticală** (derivă) ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=20\|PDF p.20]]) |
| **Logo / Acronim instituție** | <mark class="hl-blue">UPB / NOVA</mark> | Amplasat vizibil pe aeronavă |

^marcaje-10cm

## Buget 450 € & Piese de Schimb

| Inclus în <mark class="hl-blue">450 €</mark> (preț retail, fără reduceri/donații) | Exclus din 450 € |
| :--- | :--- |
| Materiale structurale *(orice material permis)*, consumabile, electronice | Piese de schimb (*identice, prezentate la inspecție; <mark class="hl-yellow">improvizate = 75% scor</mark>*) |
| Matrițe, șabloane, structuri auxiliare, <mark class="hl-yellow">dispozitive payload (v1.03)</mark> | Elemente estetice (stickere), scule, RC, cutia de transport, livrare, taxe |

^buget-450

## Penalizări Critice CAD (PDF p.36)

| Abatere | Penalizare | Referință |
| :--- | :--- | :--- |
| Lipsa desenelor în Raportul Tehnic | <mark class="hl-red">-20 pct + 0 pct desene</mark> | [[01 - Desene Tehnice si Rapoarte#^desene-4-planse\|01 · Desene]] |
| Abateri cote peste toleranțe ($\pm 1\%$ / $\pm 3.5\%$) | <mark class="hl-yellow">-4 pct / cm</mark> | [[01 - Desene Tehnice si Rapoarte#^tolerante-desene\|01 · Toleranțe]] |
| Modificări minore / majore față de desene | <mark class="hl-yellow">-5 pct/discr.</mark> / <mark class="hl-red">până la -200 pct</mark> | [[01 - Desene Tehnice si Rapoarte#^design-freeze\|01 · Freeze]] |
| Depășire cutie $\le 1\text{ cm}$ / $> 1\text{ cm}$ | <mark class="hl-yellow">-10 pct</mark> / <mark class="hl-red">până la -500 pct</mark> | [[02 - Cutie Transport si Modularitate#^regula-1300mm\|02 · Cutie]] |
| Extragere piese din cutie fără autorizație | <mark class="hl-red">-50 pct + void (repetat: DQ)</mark> | [[02 - Cutie Transport si Modularitate#^penalizari-cutie\|02 · Cutie]] |
| Piese schimb neprezentate / improvizate | <mark class="hl-yellow">-25% scor zbor (doar 75%)</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21\|PDF p.21]] |
| Eșec Inspecție Ziua 1 / Pre-flight (2 min) | <mark class="hl-yellow">-20 pct</mark> / <mark class="hl-red">0 pct rundă</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36\|PDF p.36]] |
| Pierdere telemetrie sau componentă fundamentală | <mark class="hl-red">Zbor anulat (0 pct)</mark> | [[03 - Integrare Cutie Telemetrie#^telemetrie-keepout\|03 · Telemetrie]] |

^tabel-penalizari

> [!note]- Calculator / Checklist
> ```math
> buget_max_eur = 450
> cost_estimat_eur = 380
> rezerva_eur = buget_max_eur - cost_estimat_eur
> ```
> ```math
> OEW_kg = 1.8
> payload_kg = 2.0
> telemetrie_kg = 0.15
> MTOW_kg = OEW_kg + payload_kg + telemetrie_kg
> ```
> - [ ] Ranforsare CAD ultimii $10\text{ cm}$ *wingtips* + tren asfalt grosier (decolare $\le 20\text{ m}$) #cad ⏫ 📅 2027-04-25
> - [ ] Zone marcaje `≥ 10 cm` (aripă sus/jos + derivă ambele fețe) + BOM retail $\le 450\text{ €}$ & piese schimb #cad ⏫ 📅 2027-04-25
> - [ ] **Test fizic static aripă:** Ridicare *wingtips* ($\le 10\text{ cm}$) cu payload complet #cad ⏫ 📅 2027-06-22
