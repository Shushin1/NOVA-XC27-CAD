---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: nota-tehnica
tags: [xc27, cad, regulament, desene-tehnice, rapoarte, design-freeze]
status: de-verificat
---

← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=15|PDF p.15–18]]

# 01 · Desene Tehnice și Rapoarte

> [!danger] Design Freeze — 01/05/2027 (23:59)
> Nicio modificare nu este permisă după predarea Appendix II. Aeronava fizică trebuie să respecte desenele la inspecție, în zbor și **inclusiv în/după Pitstop** ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=2|PDF p.2]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=18|p.18]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=28|p.28]]).

^design-freeze

## Appendix II — Cele 4 Planșe A3 (60 pct)

| Planșă  | Vedere (ISO, <mark class="hl-red">fără linii ascunse</mark>) | Conținut obligatoriu / recomandat                                                                                                        |
| :-----: | :----------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
|  **1**  | **3-View proiecție europeană**                               | **Față** stânga-sus · **Sus** dedesubt · **Lateral** dreapta · <mark class="hl-blue">Tabel 11 parametri</mark> sub lateral.              |
|  **2**  | **Izometrică**                                               | Perspectivă izometrică completă (*Isometric Perspective Drawing*), fără linii ascunse.                                                   |
| **3–4** | **Adiționale**                                               | Layout electronică, structură internă, detalii, aranjare în [[02 - Cutie Transport si Modularitate#^regula-1300mm\|cutia de transport]]. |

^desene-4-planse

## Planșa 1 — 12 Cote & Tabel Parametri

| Zonă | Cele 12 cote obligatorii verificate la inspecție |
| :--- | :--- |
| **Aripă principală (3)** | Anvergură · Coardă încastrare · Coardă extremitate |
| **Aeronavă (4)** | Lungime totală · Înălțime totală · Distanță bord atac aripă–ampenaj · <mark class="hl-blue">Poziție CG</mark> |
| **Stabilizator orizontal (2)** | Anvergură · Coardă încastrare |
| **Stabilizator vertical (3)** | Înălțime · Coardă încastrare · Coardă extremitate |

^desene-12-cote

| Categorie | Tabel obligatoriu sub vederea laterală (11 parametri) |
| :--- | :--- |
| **Aripă (5)** | Profile aripă principală · MAC · Anvergură · Aspect ratio ($AR$) · Suprafață ($S$) |
| **Ampenaj (2)** | Profile stabilizatoare · Suprafață stabilizatoare |
| **Aeronavă & Mase (4)** | Lungime aeronavă · <mark class="hl-blue">Volum cargo</mark> · **OEW** · **MTOW** |

^desene-tabel

## Toleranțe la Inspecție

| Domeniu / Abatere               |           Toleranță / Prag           | Penalizare                                                                                                                                                            |
| :------------------------------ | :----------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dimensiuni $\ge 1\text{ m}$** |  <mark class="hl-yellow">±1%</mark>  | <mark class="hl-yellow">-4 pct / cm</mark> suplimentar ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=2\|PDF p.2]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=18\|p.18]]) |
| **Dimensiuni $< 1\text{ m}$**   | <mark class="hl-yellow">±3.5%</mark> | <mark class="hl-yellow">-4 pct / cm</mark> suplimentar                                                                                                                |
| **Modificări față de desene**   |           Minore / Majore            | <mark class="hl-yellow">-5 pct/discr.</mark> / <mark class="hl-red">până la -200 pct</mark> ([[06 - Structura, Buget si Penalizari#^tabel-penalizari\|Penalizări]])   |

^tolerante-desene

## Cerințe Rapoarte (PR & TR)

| Raport / Secțiune                                           | Limită & Punctaj                       | Cerințe obligatorii                                                                                                                                                                                                                                           |
| :---------------------------------------------------------- | :------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Preliminary Report** (<mark class="hl-blue">01/03</mark>) | Max. 2 pag. A4 + 8 figuri · **10 pct** | Configurație, materiale, organizare, dificultăți, pași următori, stabilitate longitudinală, mase preliminare (`-5 pct` fără imagini conceptuale; [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=15\|p.15]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=36\|p.36]]). |
| **Technical Report** (<mark class="hl-red">01/05</mark>)    | Max. 30 pag. A4 · **125 pct**          | Font `11 pt`, margini `2.5 cm` st/dr/sus & `2.0 cm` jos *(fără copertă, cuprins, nomenclatură, anexe)*; declarare [[04 - Propulsie si Electronica#^motor-standard\|model elice]].                                                                             |
| **Structural Design (în TR)**                               | <mark class="hl-blue">25 pct</mark>    | Materiale + proprietăți, iterații structurale per componentă, tipologie, îmbinări, mase finale, **încovoiere statică aripă + diagramă manevră** (<mark class="hl-green">FEA punctat pozitiv</mark>).                                                          |
| **Alte secțiuni TR**                                        | 35 + 10 + 60 pct                       | *Aerodynamic Design* (35), *Manufacturing* (10), *Appendix I Budget* ([[06 - Structura, Buget si Penalizari#^buget-450\|≤ 450 €]]), *Appendix II Drawings* (60).                                                                                              |

^cerinte-rapoarte

> [!note]- Calculator / Checklist
> ```math
> cota_mare_mm = 1800
> tol_1pct_mm = cota_mare_mm * 0.01
> cota_mica_mm = 420
> tol_3_5pct_mm = cota_mica_mm * 0.035
> ```
> - [ ] **Preliminary Report:** Imagini design conceptual + stabilitate + mase preliminare #cad 🔼 📅 2027-02-25
> - [ ] **Planșa 1 (3-View ISO):** Toate cele 12 cote obligatorii + tabelul cu 11 parametri verificate #cad ⏫ 📅 2027-04-25
> - [ ] **Export Appendix II:** Exact 4 pagini fizice A3, zero linii ascunse, valori identice cu TR #cad ⏫ 📅 2027-04-25
> - [ ] **Planșele 3–4:** Layout electronică, structură internă și packing în cutie incluse #cad 🔼 📅 2027-04-25
