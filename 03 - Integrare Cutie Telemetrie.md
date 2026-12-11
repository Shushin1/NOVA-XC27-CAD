---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: nota-tehnica
tags: [xc27, cad, regulament, telemetrie, keep-out-area, xt60]
status: de-verificat
---

← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=22|PDF p.22–23]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=40|Fig. 6 (p.40)]]

# 03 · Integrare Cutie Telemetrie

> [!danger] Keep-Out Area (20°) — Condiție Obligatorie pentru Repetare Zbor
> Fața superioară ($90 \times 90\text{ mm}$) trebuie să aibă <mark class="hl-red">vedere complet neobstrucționată vertical spre cer</mark>, cu zona recomandată deschisă lateral la <mark class="hl-red">20°</mark> deasupra planului superior. Pierderea cutiei în zbor = <mark class="hl-red">0 pct</mark> ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23|PDF p.23]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=40|p.40]]).

^telemetrie-keepout

## Specificații Geometrice (Fig. 6)

| Element | Cote & Poziție | Detalii integrare CAD |
| :--- | :--- | :--- |
| **Gabarit & Masă** | <mark class="hl-blue">90 × 90 × 30 mm</mark> · <mark class="hl-blue">≈ 150 g</mark> | <mark class="hl-yellow">Fig. 6 poate suferi modificări ușoare</mark>; inclus în [[05 - Payload Bay, CG si Pitstop#^payload-orez\|CG]]. |
| **Prindere M3** | De sus, <mark class="hl-blue">2× șuruburi M3</mark> (aduse de echipă) | **2 inserții filetate M3** direct sub cutie, în suport rigid adaptabil. |
| **Găuri prindere** | <mark class="hl-blue">Ø 3.2 mm</mark>, `45 mm` din față, `4 mm` din laterale | <mark class="hl-blue">Pas 82 mm</mark> între centre. |
| **XT60 (față, spre zbor)** | Axa la `15 mm` de bază, `20 mm` din laterale (<mark class="hl-blue">pas 50 mm</mark>) | **Stânga:** XT60 Tată (baterie) · **Dreapta:** XT60 Mamă (ESC). |
| **Arming connector** | Integrat în cutia de telemetrie | Acces manual rapid în [[05 - Payload Bay, CG si Pitstop#^pitstop-120s\|Pitstop (≤ 120 s)]] ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=28\|PDF p.28]]). |

^telemetrie-cote

## Cerințe Operaționale

| Etapă | Cerință / Limită | Consecință / Sursă |
| :--- | :--- | :--- |
| **Montare pre-flight** | După încărcarea payload-ului pe masă | Acces rapid de sus cu șurubelniță/imbus ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=27\|PDF p.27]]). |
| **Demontare post-zbor** | Maxim <mark class="hl-blue">3 min</mark> după aterizare | Predare obligatorie arbitrilor ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=27\|PDF p.27]]). |
| **Defecțiune telemetrie** | <mark class="hl-green">Drept de re-flight</mark> doar cu **Keep-Out 20° respectat** | Fără carbon/structuri deasupra cutiei ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23\|PDF p.23]]). |
| **Pierdere în zbor** | Desprindere cutie = <mark class="hl-red">0 pct pe rundă</mark> | Ancorare solidă M3 ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=23\|PDF p.23]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36\|p.36]]). |

> [!note]- Checklist CAD
> - [ ] Dummy `TelemetryBox_Dummy` ($90 \times 90 \times 30\text{ mm}$, $150\text{ g}$) + con *keep-out* $20^\circ$ fără interferențe #cad ⏫ 📅 2027-04-25
> - [ ] 2 inserții filetate M3 în suport rigid (pas `82 mm`, la `45 mm` de față), acces vertical pentru demontare $\le 3\text{ min}$ #cad ⏫ 📅 2027-04-25
> - [ ] Spațiu frontal liber (`45–55 mm`) pentru XT60 (pas `50 mm`) și acces rapid cu o mână la *arming connector* #cad ⏫ 📅 2027-04-25
