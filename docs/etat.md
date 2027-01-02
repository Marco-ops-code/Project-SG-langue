# État du projet

Dernière mise à jour : 2027-01-02
Source : `main` (`ad878df`) + kit porté (PR #74) + revue du jour.

## Snapshot

| Clé | Valeur |
| --- | --- |
| Dépôt | `Marco-ops-code/Project-SG-langue` |
| Produit | **Non défini** — ne pas inventer |
| Stack | **Non défini** |
| Code applicatif | Aucun |
| Always-on | `AGENTS.md` seul (zéro `alwaysApply: true`) |
| Kit | Présent sur cette branche ; **absent de `main` depuis 75 jours calendaires** (cron du 30 oct. sans PR) |
| PR kit déjà ouvertes | #1 (canonique), #2 (variante, `alwaysApply: true` — ne pas suivre), #3 (port 21), #4 (port 22), #5 (port 23), #6 (port 24), #7 (port 25), #8 (port 26), #9 (port 27 + revue), #10 (port 28 + revue), #11 (port 29 + revue), #12 (port 31 + revue), #13 (port 1er nov. + revue), #14 (port 2 nov. + revue), #15 (port 3 nov. + revue), #16 (port 4 nov. + revue), #17 (port 5 nov. + revue), #18 (port 6 nov. + revue), #19 (port 7 nov. + revue), #20 (port 8 nov. + revue), #21 (port 9 nov. + revue), #22 (port 10 nov. + revue), #23 (port 11 nov. + revue), #24 (port 12 nov. + revue), #25 (port 13 nov. + revue), #26 (port 14 nov. + revue), #27 (port 15 nov. + revue), #28 (port 16 nov. + revue), #29 (port 17 nov. + revue), #30 (port 18 nov. + revue), #31 (port 19 nov. + revue), #32 (port 20 nov. + revue), #33 (port 21 nov. + revue), #34 (port 22 nov. + revue), #35 (port 23 nov. + revue), #36 (port 24 nov. + revue), #37 (port 25 nov. + revue), #38 (port 26 nov. + revue), #39 (port 27 nov. + revue), #40 (port 28 nov. + revue), #41 (port 29 nov. + revue), #42 (port 30 nov. + revue), #43 (port 1er déc. + revue), #44 (port 2 déc. + revue), #45 (port 3 déc. + revue), #46 (port 4 déc. + revue), #47 (port 5 déc. + revue), #48 (port 6 déc. + revue), #49 (port 7 déc. + revue), #50 (port 8 déc. + revue), #51 (port 9 déc. + revue), #52 (port 10 déc. + revue), #53 (port 11 déc. + revue), #54 (port 12 déc. + revue), #55 (port 13 déc. + revue), #56 (port 14 déc. + revue), #57 (port 15 déc. + revue), #58 (port 16 déc. + revue), #59 (port 17 déc. + revue), #60 (port 18 déc. + revue), #61 (port 19 déc. + revue), #62 (port 20 déc. + revue), #63 (port 21 déc. + revue), #64 (port 22 déc. + revue), #65 (port 23 déc. + revue), #66 (port 24 déc. + revue), #67 (port 25 déc. + revue), #68 (port 26 déc. + revue), #69 (port 27 déc. + revue), #70 (port 28 déc. + revue), #71 (port 29 déc. + revue), #72 (port 30 déc. + revue), #73 (port 31 déc. + revue), #74 (port 1er janv. + revue) |

## Arborescence utile

- `README.md` — titre d’origine conservé (`# Project-SG-langue`)
- `AGENTS.md` — seul contexte always-on
- `docs/strategie.md` — leviers (lire seulement pour le process)
- `docs/playbook.md` — méthode point par point
- `docs/questions-ouvertes.md` — à trancher **en un lot**
- `revue/` — dernier fichier seulement
- `scripts/validate-kit.py` — plafonds chiffrés

## Ce qu’il ne faut pas refaire

- Re-globber tout le dépôt alors que ce fichier existe.
- Générer une app langue / un stack par défaut.
- Réécrire la stratégie ou ouvrir une soixante-quinzième variante du kit.
- Activer `alwaysApply: true` (la PR #2 le faisait : double always-on).
- Fusionner plusieurs PR kit en parallèle (une seule suffit).
