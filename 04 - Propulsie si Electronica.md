---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: nota-tehnica
tags: [xc27, cad, regulament, propulsie, electronica, emax, lipo]
status: de-verificat
---

← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins]] · [[Rezumat CAD - Esential pe Categorii|Rezumat]] · [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21|PDF p.21–22]]

# 04 · Propulsie și Electronică

> [!danger] Interdicții Eliminatorii
> Motor exclusiv <mark class="hl-blue">Emax GT2820/06 985kV</mark> *(<mark class="hl-yellow">nou în 2027</mark>)* · <mark class="hl-red">Fără pas variabil (v1.03)</mark> · <mark class="hl-red">Fără reductor</mark> · <mark class="hl-red">Fără step-up converters (v1.02)</mark> · <mark class="hl-red">Fără alimentare RX/servo din bateria principală</mark> · <mark class="hl-red">Fără autonomie / GPS / FPV</mark> ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=2|PDF p.2–3]], [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21|p.21–22]]).

## Propulsie

| Componentă | Specificație obligatorie | Reguli inspecție & Pitstop |
| :--- | :--- | :--- |
| **Motor** | <mark class="hl-blue">Emax GT2820/06 985kV</mark>, 1 buc., nemodificat | **Suport fix**, accesibil la inspecție și înainte de fiecare zbor ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=21\|PDF p.21]]). |
| **Elice** | 1 buc., <mark class="hl-red">pas fix</mark> (fixă/pliabilă, <mark class="hl-yellow">v1.03</mark>), spinner/piulițe | **Demontabilă** (test motor), turație = motor, **declarată în TR**; fără schimbare model între faze/pitstop ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=28\|PDF p.28]]). |
| **ESC** | Comercial, <mark class="hl-blue">≥ 40 A continuu</mark> | Fără modificarea tensiunii (<mark class="hl-red">step-up interzise</mark>, <mark class="hl-yellow">v1.02</mark>; [[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=22\|PDF p.22]]). |

^motor-standard

## Baterii, Acces & Radio Control

| Subsistem | Cerințe obligatorii | Acces & Restricții |
| :--- | :--- | :--- |
| **Baterie principală** | <mark class="hl-blue">LiPo max. 3S (≤ 12.6 V)</mark>, paralel permis | Etichetă vizibilă · **XT60 accesibil fără demontarea părților principale** (trape permise) · <mark class="hl-red">Nu se schimbă în Pitstop</mark>. |
| **Baterie auxiliară** | <mark class="hl-red">Separată obligatorie</mark> pt. RX & servo (<mark class="hl-green">rec. ≥ 600 mAh</mark>) | **Întrerupător obligatoriu** între bateria aux și RX, **acționabil fără demontare** ([[XC_27_TR_V1.03_CAD_Highlighted.pdf#page=22\|PDF p.22]]). |
| **Radio Control** | <mark class="hl-blue">2.4 GHz</mark> (standard UE), *throttle cut* programat | Stabilizare asistată permisă · <mark class="hl-red">Autonom / GPS / waypoints & FPV INTERZISE</mark>. |

^baterii-acces

> [!note]- Checklist CAD
> - [ ] Firewall & suport fix pe cotele `Emax GT2820/06 985kV` + gardă elice $\ge 30\text{–}50\text{ mm}$ + demontare rapidă elice #cad ⏫ 📅 2027-04-25
> - [ ] Trapă baterie LiPo 3S (etichetă vizibilă, acces XT60 spre [[03 - Integrare Cutie Telemetrie#^telemetrie-cote|telemetrie]]) + răcire ESC/LiPo #cad ⏫ 📅 2027-04-25
> - [ ] Întrerupător extern baterie auxiliară montat accesibil fără demontare + antene 2.4 GHz la $90^\circ$ departe de carbon #cad ⏫ 📅 2027-04-25
