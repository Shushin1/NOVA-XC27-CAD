---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: nota-tehnica
tags: [xc27, cad, regulament, payload, cg, pitstop, bonus-incarcare]
status: de-verificat
---

← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23|PDF p.23]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=27|p.27–28]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=31|p.31–32]]

# 05 · Cală Payload, CG și Pitstop

> [!danger] Siguranță Trapă & Reguli Pitstop (≤ 120 s)
> Dacă inspectorul cere îmbunătățiri la sistemul de închidere a trapei (risc deschidere în zbor), <mark class="hl-red">se pierde integral bonusul de încărcare (+25%)</mark> ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=32|PDF p.32]]). În Pitstop sunt <mark class="hl-red">interzise modificările structurale</mark> și schimbarea bateriei/modelului de elice ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=28|PDF p.28]]).

^pitstop-120s

## Specificații Cală Orez & CG

| Parametru | Specificație | Notă CAD / Sursă |
| :--- | :--- | :--- |
| **Payload** | <mark class="hl-blue">Orez vrac (ρ ≈ 0.89 kg/L)</mark>, min. <mark class="hl-blue">200 g</mark> | MTOW legal $\le 25\text{ kg}$; complet închis & imobilizat *(pierderea reduce scorul)* ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23\|PDF p.23]]). |
| **Independență structurală** | <mark class="hl-red">Structura nu poate depinde de payload / tăvițe</mark> | Valabil și pt. separatoare sau casete demontabile ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23\|PDF p.23]]). |
| **CG dublu (v1.01)** | Verificat pre-flight <mark class="hl-yellow">cu și fără payload</mark> | <mark class="hl-green">Centrați volumul calei pe CG-ul gol</mark> ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=2\|PDF p.2]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=24\|p.24]]). |
| **Dispozitive încărcare (v1.03)** | Permise (pâlnii, casete, buncăre) | <mark class="hl-yellow">Intră în cutia 1300 mm & buget 450 €</mark> ([[02 - Cutie Transport si Modularitate#^regula-1300mm\|02]] · [[06 - Structura, Buget si Penalizari#^buget-450\|06]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=3\|p.3]]). |

^payload-orez

## Operare Misiune & Pitstop

| Etapă | Limite | Secvență / Reguli |
| :--- | :--- | :--- |
| **1. Încărcare pe masă** | Max. **3 membri** · max. <mark class="hl-blue">4 min</mark> | La final aeronava e gata de zbor (rămân doar bateria principală și [[03 - Integrare Cutie Telemetrie#^telemetrie-cote\|telemetria]]; [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=27\|p.27]]). |
| **2. Zbor 1 + Planare** | Configurație MTOW (cu orez) | Zbor tur + planare cu payload complet imobilizat. |
| **3. Pitstop pe pistă (v1.03)** | Max. **3 membri** · max. <mark class="hl-blue">120 s</mark> | Deconectare *arming* → descărcare integrală + reparații → reconectare *arming* + <mark class="hl-yellow">semnal vizual arbitru</mark> ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=28\|p.28]]). |
| **4. Zbor 2 Piloane** | Configurație OEW (fără orez) | Circuit piloane ($10 \times 100\text{ m}$) fără modificări față de desene. |

## Formule Bonus Încărcare (+25%)

$$B_{Loading} = 1 + 0.25 \cdot \tau, \qquad \tau = \max\left(0, \min\left(1, \frac{T_{ref} - T_{CD}}{T_{ref} - T_{\min}}\right)\right)$$

| Parametru | Formulă / Semnificație | Unitate |
| :--- | :--- | :---: |
| **$T_{\min}(M_{PL})$** | $26 + 1.3 \cdot M_{PL}$ *(<mark class="hl-green">prag pt. bonus maxim +25%</mark>)* | $\text{s}$ |
| **$T_{ref}(M_{PL})$** | $90 + 17 \cdot M_{PL}$ *(prag sub care bonusul = `0%`)* | $\text{s}$ |
| **$M_{PL}$ / $T_{CD}$** | Masa de payload / Suma timpilor încărcare + descărcare | $\text{kg}$ / $\text{s}$ |

^formula-loading

> [!note]- Calculator / Checklist
> ```math
> masa_orez_kg = 2.0
> densitate_kg_per_L = 0.89
> volum_teoretic_L = masa_orez_kg / densitate_kg_per_L
> volum_proiectat_cm3 = volum_teoretic_L * 1000 * 1.15
> ```
> ```math
> M_PL_kg = 2.0
> T_CD_s = 45
> T_min_s = 26 + 1.3 * M_PL_kg
> T_ref_s = 90 + 17 * M_PL_kg
> tau = max(0, min(1, (T_ref_s - T_CD_s) / (T_ref_s - T_min_s)))
> B_Loading = 1 + 0.25 * tau
> ```
> - [ ] Volum cală (+10–15% marjă), independență structurală și aliniere CG gol/plin verificate #cad ⏫ 📅 2027-04-25
> - [ ] Trapă cu zăvor mecanic pozitiv + etanșeitate anti-pierdere boabe + dispozitive incluse în cutie & buget #cad ⏫ 📅 2027-04-25
> - [ ] **Test fizic Pitstop:** Cronometrare reală $T_{CD}$ (țintă $\le 45\text{ s}$, pitstop $\le 120\text{ s}$) #cad 🔼 📅 2027-06-22
