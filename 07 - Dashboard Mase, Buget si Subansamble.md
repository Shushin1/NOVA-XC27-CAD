---
proiect: XtraChallenge-2027
echipa: NOVA-UPB
departament: CAD-Design
regulament_versiune: v1.03
tip: dashboard-plm
tags: [xc27, cad, regulament, plm, dataview, mase, buget]
status: de-verificat
---

**Navigare:** ← [[00 - Cuprins - XC27 Proiectare CAD|Cuprins MOC]] · [[#Indicatori Live (OEW · Buget · Freeze)|KPI Live]] · [[#Tabel Sub-ansamble CAD|Tabel Sub-ansamble]] · [[#Reguli Rapide PLM|Reguli PLM]] · [[Canvas/Arhitectura_NOVA_XC27.canvas|Canvas]]

# Dashboard Mase, Buget și Sub-ansamble (PLM)

Panou live alimentat automat de **Dataview** și **DataviewJS** din fișele aflate în folderul `Subansamble/`. Editează câmpurile YAML ale oricărei fișe `SA-XX` pentru actualizare instantanee.

---

## Indicatori Live (OEW · Buget · Freeze)

```dataviewjs
const BUDGET_LIMIT = 450;
const pages = dv.pages('"Subansamble"').where(p => p.tip === "subansamblu-cad");

let oewEstG = 0;
let oewRealG = 0;
let bugetConsumat = 0;
let totalSA = 0;
let readySA = 0;

for (const p of pages) {
  totalSA++;
  const est = Number(p.masa_estimata_g) || 0;
  const real = Number(p.masa_reala_g) || 0;
  const cost = Number(p.cost_eur) || 0;
  const isAircraft = (p.parte_din_aeronava !== false) && (p.cod_piesa !== "NOVA-06");
  const inBudget = p.inclus_in_buget === true;
  const st = String(p.status || "").toLowerCase().trim();

  if (isAircraft) {
    oewEstG += est;
    oewRealG += real;
  }
  if (inBudget) {
    bugetConsumat += cost;
  }
  if (st === "freeze" || st === "fabricat") {
    readySA++;
  }
}

const bugetPct = Math.min((bugetConsumat / BUDGET_LIMIT) * 100, 100);
const bugetRamas = BUDGET_LIMIT - bugetConsumat;
const overBudget = bugetConsumat > BUDGET_LIMIT;
const budgetColor = overBudget ? "#dc2626" : (bugetPct >= 80 ? "#d97706" : "#16a34a");

const freezePct = totalSA > 0 ? Math.round((readySA / totalSA) * 100) : 0;
const freezeColor = freezePct === 100 ? "#16a34a" : "#2563eb";

const container = dv.el("div", "");
container.style.display = "grid";
container.style.gridTemplateColumns = "repeat(auto-fit, minmax(220px, 1fr))";
container.style.gap = "12px";
container.style.margin = "8px 0 14px 0";

function makeCard(title, mainVal, subText, barPct, barColor) {
  const card = document.createElement("div");
  card.style.padding = "12px 14px";
  card.style.borderRadius = "8px";
  card.style.background = "var(--background-secondary)";
  card.style.border = "1px solid var(--background-modifier-border)";

  const h = document.createElement("div");
  h.textContent = title;
  h.style.fontSize = "0.82em";
  h.style.fontWeight = "600";
  h.style.color = "var(--text-muted)";
  h.style.marginBottom = "4px";
  card.appendChild(h);

  const v = document.createElement("div");
  v.textContent = mainVal;
  v.style.fontSize = "1.35em";
  v.style.fontWeight = "700";
  v.style.color = "var(--text-normal)";
  card.appendChild(v);

  const s = document.createElement("div");
  s.textContent = subText;
  s.style.fontSize = "0.82em";
  s.style.color = "var(--text-muted)";
  s.style.marginTop = "4px";
  card.appendChild(s);

  if (barPct !== null) {
    const track = document.createElement("div");
    track.style.height = "8px";
    track.style.borderRadius = "999px";
    track.style.background = "var(--background-modifier-border)";
    track.style.marginTop = "8px";
    track.style.overflow = "hidden";

    const fill = document.createElement("div");
    fill.style.height = "100%";
    fill.style.width = `${Math.max(0, Math.min(100, barPct))}%`;
    fill.style.background = barColor;
    fill.style.borderRadius = "999px";
    track.appendChild(fill);
    card.appendChild(track);
  }
  return card;
}

container.appendChild(makeCard(
  "OEW Estimat vs. Real (fără cutie)",
  `${oewEstG.toFixed(0)} g  (${(oewEstG / 1000).toFixed(2)} kg)`,
  `OEW real măsurat: ${oewRealG.toFixed(0)} g (${(oewRealG / 1000).toFixed(2)} kg)`,
  null,
  null
));

container.appendChild(makeCard(
  `Buget Consumat (plafon ${BUDGET_LIMIT} €)`,
  `${bugetConsumat.toFixed(2)} € / ${BUDGET_LIMIT} €`,
  overBudget
    ? `DEPĂȘIRE BUGET cu +${Math.abs(bugetRamas).toFixed(2)} €!`
    : `Rezervă disponibilă: ${bugetRamas.toFixed(2)} € (${bugetPct.toFixed(1)}%)`,
  bugetPct,
  budgetColor
));

container.appendChild(makeCard(
  "Maturitate Design (Freeze / Fabricat)",
  `${freezePct}%  (${readySA} / ${totalSA})`,
  "Țintă: 100% în status freeze până la 01/05/2027",
  freezePct,
  freezeColor
));

if (overBudget) {
  const alert = dv.el("div", `⚠️ AVERTISMENT CRITIC: Bugetul estimat (${bugetConsumat.toFixed(2)} €) depășește plafonul regulamentar de ${BUDGET_LIMIT} € cu ${(bugetConsumat - BUDGET_LIMIT).toFixed(2)} €! Reduceți costurile retail înainte de Design Freeze.`);
  alert.style.padding = "10px 14px";
  alert.style.borderRadius = "8px";
  alert.style.background = "rgba(220, 38, 38, 0.14)";
  alert.style.borderLeft = "4px solid #dc2626";
  alert.style.color = "#dc2626";
  alert.style.fontWeight = "700";
  alert.style.marginTop = "6px";
}
```

^kpi-plm

---

## Tabel Sub-ansamble CAD

```dataview
TABLE WITHOUT ID
  file.link AS "Sub-ansamblu",
  responsabil AS "Responsabil",
  status AS "Status",
  masa_estimata_g AS "Masă est. [g]",
  masa_reala_g AS "Masă reală [g]",
  cost_eur AS "Cost [€]",
  choice(inclus_in_buget, "✅ Da", "➖ Nu") AS "În buget",
  choice(length(onshape_url) > 0, "[Deschide](" + onshape_url + ")", "—") AS "Onshape"
FROM "Subansamble"
WHERE tip = "subansamblu-cad"
SORT cod_piesa ASC
```

^tabel-subansamble

---

## Reguli Rapide PLM

> [!tip]- Cum adaugi un sub-ansamblu nou & cum se calculează OEW / Bugetul
> - **Creare fișă nouă:** Creează o notă nouă în `Subansamble/` (ex. `SA-07 - Dispozitiv Incarcare Orez.md`) și aplică `Templates/Template - Subansamblu CAD.md` cu **Templater** (`Alt+E`).
> - **Calcul OEW:** Include automat doar fișele cu `parte_din_aeronava: true` (cutia de transport `NOVA-06` are `parte_din_aeronava: false` și este exclusă automat).
> - **Calcul Buget 450 €:** Include doar fișele cu `inclus_in_buget: true` la **preț retail integral** (vezi [[06 - Structura, Buget si Penalizari#^buget-450|Reguli Buget 450 €]]).
> - **Stadii valide `status`:** `concept` → `cad-in-lucru` → `review` → `freeze` → `fabricat`.

---

## Legături Conexe

- [[00 - Cuprins - XC27 Proiectare CAD|Cuprins CAD (MOC)]] · [[Rezumat CAD - Esential pe Categorii|Rezumat CAD — Esențial pe Categorii]]
- [[01 - Desene Tehnice si Rapoarte#^design-freeze|Design Freeze 01/05/2027]]
- [[06 - Structura, Buget si Penalizari#^buget-450|Reguli Buget 450 € & Piese de Schimb]]
- [[Canvas/Arhitectura_NOVA_XC27.canvas|Tablă Vizuală Arhitectură (Canvas)]]
