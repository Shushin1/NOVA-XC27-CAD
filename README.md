# XtraChallenge 2027 — Vault CAD (Echipa NOVA UPB)

Baza de cunoștințe tehnică și sistemul PLM al departamentului **Design / CAD** (NOVA – Universitatea Politehnica București) pentru competiția **XtraChallenge 2027** (regulament `v1.03`).

## Configurare rapidă pentru colegi (3 pași)

1. **Instalează [Obsidian](https://obsidian.md/)** și **[Git](https://git-scm.com/)** *(sau [GitHub Desktop](https://desktop.github.com/) dacă preferi interfață grafică)*.
2. **Clonează acest repository** într-un folder local (ex. `D:\Vaults\XtraChallenge27`):
   ```bash
   git clone https://github.com/Shushin1/NOVA-XC27-CAD.git
   ```
3. **Deschide în Obsidian:** *Open folder as vault* → selectează folderul clonat → apasă **Trust author and enable plugins**.
   - În *Settings → Community plugins → Git*, activează **Pull updates on startup** și **Auto commit-and-sync interval = 10 min**.

## Puncte de intrare în vault
- **`Rezumat CAD - Esential pe Categorii.md`** — One-pager cu toate regulile esențiale pe 8 categorii.
- **`00 - Cuprins - XC27 Proiectare CAD.md`** — Index principal, termene limită și task-uri urgente.
- **`07 - Dashboard Mase, Buget si Subansamble.md`** — Calcul live OEW, buget (`≤ 450 €`) și progres sub-ansamble.
- **`Attachments/XC_27_TR_V1.03_CAD_Highlighted.pdf`** — Regulamentul oficial cu 88 adnotări colorate pe 4 culori.

## Reguli de colaborare Git
- Editează cu precădere fișa sub-ansamblului tău din `Subansamble/SA-0X` (previne conflictele).
- Nu șterge `.gitignore` (ignoră automat `workspace.json` local).
- Exporturile `.stl`/`.3mf` din `3D_Models/` trebuie să rămână sub `15 MB`.
