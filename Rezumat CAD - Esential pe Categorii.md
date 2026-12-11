---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: rezumat-rapid
tags: [xc27, cad, regulament, rezumat]
status: de-verificat
---

← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[07 - Dashboard Mase, Buget si Subansamble|Dashboard PLM (07)]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf|PDF Adnotat v1.03]]

# Rezumat CAD — Esențial pe Categorii

**Legendă culori (notițe & PDF):** <mark class="hl-red">Critic / Eliminatoriu</mark> · <mark class="hl-yellow">Toleranțe / v1.01–v1.03</mark> · <mark class="hl-blue">Cote & Specificații</mark> · <mark class="hl-green">Bonusuri & Ținte</mark>

## 1. Termene & Livrabile

| Dată & Livrabil | Reguli & Punctaj | Referință |
| :--- | :--- | :--- |
| <mark class="hl-blue">01/03/2027</mark> · **Preliminary Report** | Max. 2 pag. A4 + 8 figuri · 10 pct · `-2 pct/zi` (max `-20`) | [[01 - Desene Tehnice si Rapoarte#^cerinte-rapoarte\|01 · Rapoarte]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=13\|PDF p.13]] |
| <mark class="hl-red">01/05/2027</mark> · **Technical Report + Appendix II** | Max. 30 pag. A4 (125 pct) + 4 planșe A3 (60 pct) · <mark class="hl-red">DESIGN FREEZE</mark> (`-5 pct/zi`) | [[01 - Desene Tehnice si Rapoarte#^design-freeze\|01 · Freeze]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=15\|PDF p.15]] |
| <mark class="hl-blue">29/06/2027</mark> · **Flight Proof Video** | Decolare + 1 tur orizontal + aterizare · `-5 pct/zi` (max `-30`) | [[00 - Cuprins - XC27 Proiectare CAD#^termene-cad\|00 · Termene]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=19\|PDF p.19]] |
| <mark class="hl-blue">06–09/07/2027</mark> · **Competiție Valencia** | Ziua Tehnică `06/07` (UPV) · Zboruri `07–09/07` (Torre RC Casinos) | [[00 - Cuprins - XC27 Proiectare CAD#^termene-cad\|00 · Orar]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=13\|PDF p.13]] |

## 2. Desene Tehnice & Toleranțe

| Parametru | Specificație | Referință |
| :--- | :--- | :--- |
| **Appendix II** | <mark class="hl-blue">4 planșe A3</mark>, standard **ISO**, <mark class="hl-red">fără linii ascunse</mark> | [[01 - Desene Tehnice si Rapoarte#^desene-4-planse\|01 · Planșe]] |
| **Planșa 1 (3-View)** | Proiecție europeană (Față stânga-sus, Sus sub față, Lateral dreapta) · <mark class="hl-blue">12 cote</mark> + <mark class="hl-blue">tabel 11 parametri</mark> | [[01 - Desene Tehnice si Rapoarte#^desene-12-cote\|01 · 12 Cote]] · [[01 - Desene Tehnice si Rapoarte#^desene-tabel\|11 Param.]] |
| **Planșele 2, 3–4** | Pl. 2 = Izometrică · Pl. 3–4 = Adiționale (electronică, structură, aranjare cutie) | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=17\|PDF p.17–18]] |
| **Toleranțe inspecție** | <mark class="hl-yellow">±1% (≥ 1 m)</mark> · <mark class="hl-yellow">±3.5% (&lt; 1 m)</mark> · <mark class="hl-red">Nicio modificare după 01/05/2027</mark> | [[01 - Desene Tehnice si Rapoarte#^tolerante-desene\|01 · Toleranțe]] |

## 3. Cutie Transport & Modularitate

| Parametru | Specificație | Referință |
| :--- | :--- | :--- |
| **Dimensiuni interioare** | <mark class="hl-red">L + l + H ≤ 1300 mm</mark> | [[02 - Cutie Transport si Modularitate#^regula-1300mm\|02 · 1300 mm]] |
| **Obligatoriu simultan** | Tot avionul + <mark class="hl-yellow">dispozitivele de încărcare/descărcare payload (v1.03)</mark> | [[02 - Cutie Transport si Modularitate#^continut-cutie\|02 · Conținut]] |
| **Exclus din cutie** | Scule, feronerie, consumabile, RC, piese de schimb | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21\|PDF p.21]] |
| **Timp asamblare** | Recomandat <mark class="hl-green">&lt; 30 min</mark> (`08:20–08:45` în zilele de zbor) | [[02 - Cutie Transport si Modularitate#^timp-asamblare\|02 · Asamblare]] |

## 4. Cutie Telemetrie

| Parametru | Specificație (Fig. 6) | Referință |
| :--- | :--- | :--- |
| **Gabarit & Masă** | <mark class="hl-blue">90 × 90 × 30 mm</mark> · <mark class="hl-blue">~150 g</mark> *(posibile modificări ușoare)* | [[03 - Integrare Cutie Telemetrie#^telemetrie-cote\|03 · Fig. 6]] |
| **Prindere mecanică** | De sus, <mark class="hl-blue">2× M3</mark> în **2× inserții M3** ($\varnothing 3.2\text{ mm}$, `45 mm` față, `4 mm` laterale, <mark class="hl-blue">pas 82 mm</mark>) | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=40\|PDF p.40]] |
| **XT60 & Arming** | Față (spre zbor), `15 mm` bază, `20 mm` laterale (<mark class="hl-blue">pas 50 mm</mark>): **Tată** stânga (baterie), **Mamă** dreapta (ESC) · acces rapid **arming** | [[03 - Integrare Cutie Telemetrie#^telemetrie-cote\|03 · XT60]] |
| **Keep-Out Area** | <mark class="hl-red">Fața superioară liberă spre cer + con 20°</mark> (<mark class="hl-green">condiție re-flight</mark>) · demontare max. `3 min` | [[03 - Integrare Cutie Telemetrie#^telemetrie-keepout\|03 · Keep-Out]] |

## 5. Propulsie & Electronică

| Componentă | Specificație | Referință |
| :--- | :--- | :--- |
| **Motor** | Exclusiv <mark class="hl-blue">Emax GT2820/06 985kV</mark> nemodificat (<mark class="hl-yellow">diferit de 2026</mark>), 1 buc., suport fix & accesibil | [[04 - Propulsie si Electronica#^motor-standard\|04 · Motor]] |
| **Elice** | 1 buc., <mark class="hl-red">pas fix</mark> (fixă/pliabilă, <mark class="hl-yellow">v1.03</mark>), demontabilă, fără reductor, declarată în TR | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21\|PDF p.21–22]] |
| **ESC** | <mark class="hl-blue">≥ 40 A</mark> continuu · <mark class="hl-red">fără step-up converters</mark> (<mark class="hl-yellow">v1.02</mark>) | [[04 - Propulsie si Electronica#^motor-standard\|04 · ESC]] |
| **Baterie principală** | LiPo max. <mark class="hl-blue">3S (≤ 12.6 V)</mark>, etichetă vizibilă, **XT60 accesibil fără demontare** · nu se schimbă în Pitstop | [[04 - Propulsie si Electronica#^baterii-acces\|04 · Baterii]] |
| **Auxiliară & RC** | <mark class="hl-red">Baterie separată obligatorie</mark> RX/servo (rec. $\ge 600\text{ mAh}$) + **switch fără demontare** · RC `2.4 GHz` (<mark class="hl-red">fără autonom/GPS/FPV</mark>) | [[04 - Propulsie si Electronica#^baterii-acces\|04 · RC]] |

## 6. Cală Payload, CG & Pitstop

| Parametru | Specificație | Referință |
| :--- | :--- | :--- |
| **Payload** | <mark class="hl-blue">Orez vrac (ρ ≈ 0.89 kg/L)</mark>, min. <mark class="hl-blue">200 g</mark> (MTOW $\le 25\text{ kg}$), complet închis și imobilizat | [[05 - Payload Bay, CG si Pitstop#^payload-orez\|05 · Payload]] |
| **Structură & CG** | <mark class="hl-red">Independență structurală</mark> față de payload/tăvițe · <mark class="hl-yellow">CG verificat pre-flight gol și plin (v1.01)</mark> | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23\|PDF p.23–24]] |
| **Încărcare & Pitstop** | Masă max. <mark class="hl-blue">4 min</mark> · Pitstop pistă max. <mark class="hl-blue">120 s</mark> (deconectare arming → descărcare → reconectare + semnal vizual) | [[05 - Payload Bay, CG si Pitstop#^pitstop-120s\|05 · Pitstop]] |
| **Bonus încărcare** | <mark class="hl-green">Până la +25%</mark> · <mark class="hl-red">trapă nesigură = pierdere integrală bonus</mark> · $T_{\min} = 26 + 1.3 M_{PL}$, $T_{ref} = 90 + 17 M_{PL}$ | [[05 - Payload Bay, CG si Pitstop#^formula-loading\|05 · Formule]] |

## 7. Structură, Pistă, Marcaje & Buget

| Parametru | Specificație | Referință |
| :--- | :--- | :--- |
| **Configurație** | Aripă fixă electrică, originală (roți și structură tren comerciale permise) | [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=20\|PDF p.20]] |
| **Test static aripă** | Pre-flight înainte de fiecare zbor: ridicare cu payload de <mark class="hl-red">wingtips (palme max. 10 cm)</mark> | [[06 - Structura, Buget si Penalizari#^test-aripa-10cm\|06 · Test 10 cm]] |
| **Pistă & Decolare** | Asfalt <mark class="hl-blue">60 × 10 m</mark> granulație grosieră · bonus decolare <mark class="hl-green">+25% (≤ 20 m)</mark> / <mark class="hl-green">+12.5% (≤ 40 m)</mark> | [[06 - Structura, Buget si Penalizari#^pista-tren\|06 · Pistă]] |
| **Marcaje** | Nr. echipă (`#01`–`#17`) min. <mark class="hl-blue">10 cm</mark> pe aripă (sus + jos) și ambele fețe derivă + logo **UPB / NOVA** | [[06 - Structura, Buget si Penalizari#^marcaje-10cm\|06 · Marcaje]] |
| **Buget maxim** | <mark class="hl-blue">≤ 450 € (retail)</mark>: materiale, consumabile, electronice, matrițe, <mark class="hl-yellow">dispozitive payload (v1.03)</mark> · Exclus: cutie, scule, RC, spares, stickere | [[06 - Structura, Buget si Penalizari#^buget-450\|06 · Buget]] |

## 8. Red Flags — Penalizări Critice

| Abatere | Penalizare | Referință |
| :--- | :--- | :--- |
| **Cutie transport** | $> 1\text{ cm}$: <mark class="hl-red">până la -500 pct</mark> · $\le 1\text{ cm}$: <mark class="hl-yellow">-10 pct</mark> · extragere neautorizată: <mark class="hl-red">-50 pct + void (repetat = DQ)</mark> | [[02 - Cutie Transport si Modularitate#^penalizari-cutie\|02 · Cutie]] |
| **Desene & Freeze** | Majore: <mark class="hl-red">până la -200 pct</mark> · minore: <mark class="hl-yellow">-5 pct/discr.</mark> · cote: <mark class="hl-yellow">-4 pct/cm</mark> · lipsă desene: <mark class="hl-red">-20 pct + 0</mark> | [[01 - Desene Tehnice si Rapoarte#^tolerante-desene\|01 · Desene]] |
| **Piese de schimb** | Neprezentate la inspecție / improvizate pe teren: <mark class="hl-yellow">-25% scor zbor (doar 75%)</mark> | [[06 - Structura, Buget si Penalizari#^buget-450\|06 · Spares]] |
| **Inspecții & Zbor** | Eșec Ziua 1: <mark class="hl-yellow">-20 pct</mark> · Pre-flight: <mark class="hl-red">0 pct</mark> · pierdere telemetrie/componentă: <mark class="hl-red">void (0 pct)</mark> | [[06 - Structura, Buget si Penalizari#^tabel-penalizari\|06 · Penalizări]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36\|PDF p.36]] |
