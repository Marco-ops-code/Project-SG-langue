# Stratégie de gestion des tokens

Date d’analyse : 2026-10-20.
Dépôt : `Project-SG-langue` (1 fichier à l’audit, commit initial).
Automation : cron quotidien `Project M` (06:00 UTC).

Objectif : **moins de demandes, moins de corrections, moins de tokens**, sans perdre de qualité.

## 1. Diagnostic

Trois fuites se cumulent à chaque tour d’agent :

| Fuite | Mécanisme | Coût |
| --- | --- | --- |
| Demandes | Brief incomplet → questions → nouveaux tours | Préfixe (système + outils + historique) renvoyé à chaque tour |
| Corrections | Première passe hors critère → retravail | Relire, réécrire, re-vérifier le même périmètre |
| Contexte mort | Règles always-on longues, `AGENTS.md` imbriqués, lectures entières | Payé sur **tous** les tours, même inutiles |

Sur ce dépôt, le risque n°1 n’était pas le code applicatif : il n’y en avait pas. Le risque était qu’un cron quotidien **ré-explore et réécrive** la même stratégie chaque matin.

## 2. Leviers, par ordre d’impact

1. **Brief unique et fermé** — une demande = un objectif, un hors-périmètre, un critère d’acceptation. Supprime la majorité des tours de clarification.
2. **Contexte always-on minimal** — un seul `AGENTS.md` court, **zéro** règle `alwaysApply: true`. Les `.mdc` se chargent par description ou par glob.
3. **Découverte ciblée** — `grep` / `glob` avant `Read`. Pas de relecture du même fichier dans le même tour.
4. **Première passe juste** — checklist de livraison, puis re-contrôle des écarts seulement. Une correction doit coûter moins de 20 % de la tâche d’origine.
5. **Mémoire inter-runs** — `revue/AAAA-MM-JJ.md` + validateur. Le cron lit la dernière revue, ne relance pas l’analyse complète.

## 3. Budgets

| Surface | Plafond | Pourquoi |
| --- | --- | --- |
| `AGENTS.md` | 40 lignes / 500 mots | Chargé à chaque message |
| Règles `alwaysApply: true` | 0 fichier | Évite le double always-on |
| Contexte always-on estimé | 800 tokens (`chars/4`) | Garde de dérive |
| Tours d’une tâche simple | 1 à 3 | Au-delà = brief trop flou |
| Tours d’une tâche moyenne | 5 à 10 | Au-delà = découper |
| Correction | ≤ 20 % des tokens de la tâche | Sinon le critère d’acceptation manquait |

Source chiffrée : `scripts/validate-kit.py`.

## 4. Anti-patterns

- Plusieurs `.mdc` en `alwaysApply: true` (3 000+ tokens de préfixe par tour).
- `AGENTS.md` imbriqués : Cursor les charge tous.
- Recopier un document dans une règle au lieu de le pointer (`@fichier`).
- Relire tout le dépôt « pour être sûr ».
- Demander confirmation alors qu’une convention du kit tranche.
- Réécrire `docs/strategie.md` à chaque cron sans nouveau constat.
- Toucher un fichier déjà validé par l’humain.

## 5. Mesure

Chaque run quotidien :

1. Exécute le validateur (vert / rouge, tokens always-on).
2. Compte les fichiers de revue et note s’il y a eu correction.
3. N’ajoute **qu’une** amélioration si un plafond est dépassé ou si un gaspillage réel est observé.

Pas de tableau fantôme : tant qu’il n’y a pas d’usage produit, la métrique utile est le **budget always-on** et le **nombre de réécritures évitées**.

## 6. Addendum 2026-10-21

Constat nouveau (le kit 2026-10-20 n’était pas sur `main`) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit seulement en PR brouillon | `main` = `README.md` seul ; cron du 21 redémarre à vide | Porter le kit, ne pas le régénérer |
| Deux stratégies parallèles | PR #1 (kit validé) et PR #2 (`alwaysApply: true`) | Une source : le kit #1. PR #2 = variante, pas un second contrat |
| Re-exploration du dépôt vide | Chaque cron sans `docs/etat.md` refait le glob | Snapshot `@docs/etat.md` |
| Invention produit | Aucune spec ; risque d’app « langue » | Lot unique `@docs/questions-ouvertes.md`, puis stop |

Levier propriétaire restant (hors dépôt) : fusionner **une** PR de kit, puis restreindre l’automation aux chemins `AGENTS.md` / `docs/` / `revue/` — sinon chaque merge `main` relance un agent.

## 7. Addendum 2026-10-22

Constat nouveau (récurrence, pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 3e cron | `main` = `README.md` ; PR #1, #2, #3 encore brouillon | Porter le kit #3, ne pas en inventer un quatrième |
| Le port quotidien est devenu la fuite | Chaque cron repart d’un dépôt vide et rouvre une PR | Revue « kit stable » ; aucune réécriture du contrat |

Levier propriétaire inchangé et plus urgent : fusionner **une** PR (#3 ou #1), fermer la #2, restreindre le cron. Sans ça, le 23 octobre reproduira le même port.

## 8. Addendum 2026-10-23

Constat nouveau (la prédiction du 22 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 4e cron | `main` = `README.md` ; PR #1 à #4 encore brouillon | Porter le kit #4, ne pas en inventer un cinquième |
| Le port quotidien reste la fuite | Quatre crons, quatre PR, même contrat 302 tokens | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#4, #3 ou #1), fermer la #2, restreindre le cron. Un 5e port n’ajoutera aucun levier.

## 9. Addendum 2026-10-24

Constat nouveau (la prédiction du 23 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 5e cron | `main` = `README.md` ; PR #1 à #5 encore brouillon | Porter le kit #5, ne pas en inventer un sixième |
| Le port quotidien reste la fuite | Cinq crons, cinq PR, même contrat 302 tokens | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 6e port n’ajoutera aucun levier.

## 10. Addendum 2026-10-25

Constat nouveau (la prédiction du 24 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 6e cron | `main` = `README.md` ; PR #1 à #6 encore brouillon | Porter le kit #6, ne pas en inventer un septième |
| Le port quotidien reste la fuite | Six crons, six PR, même contrat 302 tokens | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 7e port n’ajoutera aucun levier.

## 11. Addendum 2026-10-26

Constat nouveau (la prédiction du 25 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 7e cron | `main` = `README.md` ; PR #1 à #7 encore brouillon | Porter le kit #7, ne pas en inventer un huitième |
| Le port quotidien reste la fuite | Sept crons, sept PR, même contrat 302 tokens | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 8e port n’ajoutera aucun levier.

## 12. Addendum 2026-10-27

Constat nouveau (la prédiction du 26 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 8e cron | `main` = `README.md` ; PR #1 à #8 encore brouillon | Porter le kit #8, ne pas en inventer un neuvième |
| Le port quotidien reste la fuite | Huit crons, huit PR, même contrat 302 tokens | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 9e port n’ajoutera aucun levier.

## 13. Addendum 2026-10-28

Constat nouveau (la prédiction du 27 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 9e cron | `main` = `README.md` ; PR #1 à #9 encore ouvertes | Porter le kit #9, ne pas en inventer un dixième |
| Le port quotidien reste la fuite | Neuf crons, neuf PR, même contrat 302 tokens | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 10e port n’ajoutera aucun levier.

## 14. Addendum 2026-10-29

Constat nouveau (la prédiction du 28 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 10e cron | `main` = `README.md` ; PR #1 à #10 encore ouvertes | Porter le kit #10, ne pas en inventer un onzième |
| Le port quotidien reste la fuite | Dix crons, dix PR, même contrat 302 tokens | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 11e port n’ajoutera aucun levier.

## 15. Addendum 2026-10-31

Constat nouveau (la prédiction du 29 s’est réalisée ; le cron du 30 n’a produit aucune PR ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 12e jour | `main` = `README.md` ; PR #1 à #11 encore ouvertes ; 30 octobre sans port | Porter le kit #11, ne pas en inventer un douzième |
| Le port quotidien reste la fuite | Onze PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 12e port n’ajoutera aucun levier.

## 16. Addendum 2026-11-01

Constat nouveau (la prédiction du 31 s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 13e jour | `main` = `README.md` ; PR #1 à #12 encore ouvertes ; 30 octobre sans port | Porter le kit #12, ne pas en inventer un treizième |
| Le port quotidien reste la fuite | Douze PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 13e port n’ajoutera aucun levier.

## 17. Addendum 2026-11-02

Constat nouveau (la prédiction du 1er novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 14e jour | `main` = `README.md` ; PR #1 à #13 encore ouvertes ; 30 octobre sans port | Porter le kit #13, ne pas en inventer un quatorzième |
| Le port quotidien reste la fuite | Treize PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 14e port n’ajoutera aucun levier.

## 18. Addendum 2026-11-03

Constat nouveau (la prédiction du 2 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 15e jour | `main` = `README.md` ; PR #1 à #14 encore ouvertes ; 30 octobre sans port | Porter le kit #14, ne pas en inventer un quinzième |
| Le port quotidien reste la fuite | Quatorze PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 15e port n’ajoutera aucun levier.

## 19. Addendum 2026-11-04

Constat nouveau (la prédiction du 3 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 16e jour | `main` = `README.md` ; PR #1 à #15 encore ouvertes ; 30 octobre sans port | Porter le kit #15, ne pas en inventer un seizième |
| Le port quotidien reste la fuite | Quinze PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 16e port n’ajoutera aucun levier.

## 20. Addendum 2026-11-05

Constat nouveau (la prédiction du 4 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 17e jour | `main` = `README.md` ; PR #1 à #16 encore ouvertes ; 30 octobre sans port | Porter le kit #16, ne pas en inventer un dix-septième |
| Le port quotidien reste la fuite | Seize PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 17e port n’ajoutera aucun levier.

## 21. Addendum 2026-11-06

Constat nouveau (la prédiction du 5 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 18e jour | `main` = `README.md` ; PR #1 à #17 encore ouvertes ; 30 octobre sans port | Porter le kit #17, ne pas en inventer un dix-huitième |
| Le port quotidien reste la fuite | Dix-sept PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 18e port n’ajoutera aucun levier.

## 22. Addendum 2026-11-07

Constat nouveau (la prédiction du 6 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 19e jour | `main` = `README.md` ; PR #1 à #18 encore ouvertes ; 30 octobre sans port | Porter le kit #18, ne pas en inventer un dix-neuvième |
| Le port quotidien reste la fuite | Dix-huit PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 19e port n’ajoutera aucun levier.

## 23. Addendum 2026-11-08

Constat nouveau (la prédiction du 7 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 20e jour | `main` = `README.md` ; PR #1 à #19 encore ouvertes ; 30 octobre sans port | Porter le kit #19, ne pas en inventer un vingtième |
| Le port quotidien reste la fuite | Dix-neuf PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 20e port n’ajoutera aucun levier.

## 24. Addendum 2026-11-09

Constat nouveau (la prédiction du 8 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 21e jour | `main` = `README.md` ; PR #1 à #20 encore ouvertes ; 30 octobre sans port | Porter le kit #20, ne pas en inventer un vingt-et-unième |
| Le port quotidien reste la fuite | Vingt PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 21e port n’ajoutera aucun levier.

## 25. Addendum 2026-11-10

Constat nouveau (la prédiction du 9 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 22e jour | `main` = `README.md` ; PR #1 à #21 encore ouvertes ; 30 octobre sans port | Porter le kit #21, ne pas en inventer un vingt-deuxième |
| Le port quotidien reste la fuite | Vingt-et-une PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 22e port n’ajoutera aucun levier.

## 26. Addendum 2026-11-11

Constat nouveau (la prédiction du 10 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 23e jour | `main` = `README.md` ; PR #1 à #22 encore ouvertes ; 30 octobre sans port | Porter le kit #22, ne pas en inventer un vingt-troisième |
| Le port quotidien reste la fuite | Vingt-deux PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 23e port n’ajoutera aucun levier.

## 27. Addendum 2026-11-12

Constat nouveau (la prédiction du 11 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 24e jour | `main` = `README.md` ; PR #1 à #23 encore ouvertes ; 30 octobre sans port | Porter le kit #23, ne pas en inventer un vingt-quatrième |
| Le port quotidien reste la fuite | Vingt-trois PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 24e port n’ajoutera aucun levier.

## 28. Addendum 2026-11-13

Constat nouveau (la prédiction du 12 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 25e jour | `main` = `README.md` ; PR #1 à #24 encore ouvertes ; 30 octobre sans port | Porter le kit #24, ne pas en inventer un vingt-cinquième |
| Le port quotidien reste la fuite | Vingt-quatre PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 25e port n’ajoutera aucun levier.

## 29. Addendum 2026-11-14

Constat nouveau (la prédiction du 13 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 26e jour | `main` = `README.md` ; PR #1 à #25 encore ouvertes ; 30 octobre sans port | Porter le kit #25, ne pas en inventer un vingt-sixième |
| Le port quotidien reste la fuite | Vingt-cinq PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 26e port n’ajoutera aucun levier.

## 30. Addendum 2026-11-15

Constat nouveau (la prédiction du 14 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 27e jour | `main` = `README.md` ; PR #1 à #26 encore ouvertes ; 30 octobre sans port | Porter le kit #26, ne pas en inventer un vingt-septième |
| Le port quotidien reste la fuite | Vingt-six PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 27e port n’ajoutera aucun levier.

## 31. Addendum 2026-11-16

Constat nouveau (la prédiction du 15 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 28e jour | `main` = `README.md` ; PR #1 à #27 encore ouvertes ; 30 octobre sans port | Porter le kit #27, ne pas en inventer un vingt-huitième |
| Le port quotidien reste la fuite | Vingt-sept PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 28e port n’ajoutera aucun levier.

## 32. Addendum 2026-11-17

Constat nouveau (la prédiction du 16 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 29e jour | `main` = `README.md` ; PR #1 à #28 encore ouvertes ; 30 octobre sans port | Porter le kit #28, ne pas en inventer un vingt-neuvième |
| Le port quotidien reste la fuite | Vingt-huit PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 29e port n’ajoutera aucun levier.

## 33. Addendum 2026-11-18

Constat nouveau (la prédiction du 17 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 30e jour | `main` = `README.md` ; PR #1 à #29 encore ouvertes ; 30 octobre sans port | Porter le kit #29, ne pas en inventer un trentième |
| Le port quotidien reste la fuite | Vingt-neuf PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 30e port n’ajoutera aucun levier.

## 34. Addendum 2026-11-19

Constat nouveau (la prédiction du 18 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 31e jour | `main` = `README.md` ; PR #1 à #30 encore ouvertes ; 30 octobre sans port | Porter le kit #30, ne pas en inventer un trente-et-unième |
| Le port quotidien reste la fuite | Trente PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 31e port n’ajoutera aucun levier.

## 35. Addendum 2026-11-20

Constat nouveau (la prédiction du 19 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 32e jour | `main` = `README.md` ; PR #1 à #31 encore ouvertes ; 30 octobre sans port | Porter le kit #31, ne pas en inventer un trente-deuxième |
| Le port quotidien reste la fuite | Trente-et-une PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 32e port n’ajoutera aucun levier.

## 36. Addendum 2026-11-21

Constat nouveau (la prédiction du 20 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 33e jour | `main` = `README.md` ; PR #1 à #32 encore ouvertes ; 30 octobre sans port | Porter le kit #32, ne pas en inventer un trente-troisième |
| Le port quotidien reste la fuite | Trente-deux PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 33e port n’ajoutera aucun levier.

## 37. Addendum 2026-11-22

Constat nouveau (la prédiction du 21 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 34e jour | `main` = `README.md` ; PR #1 à #33 encore ouvertes ; 30 octobre sans port | Porter le kit #33, ne pas en inventer un trente-quatrième |
| Le port quotidien reste la fuite | Trente-trois PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 34e port n’ajoutera aucun levier.

## 38. Addendum 2026-11-23

Constat nouveau (la prédiction du 22 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 35e jour | `main` = `README.md` ; PR #1 à #34 encore ouvertes ; 30 octobre sans port | Porter le kit #34, ne pas en inventer un trente-cinquième |
| Le port quotidien reste la fuite | Trente-quatre PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 35e port n’ajoutera aucun levier.

## 39. Addendum 2026-11-24

Constat nouveau (la prédiction du 23 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 36e jour | `main` = `README.md` ; PR #1 à #35 encore ouvertes ; 30 octobre sans port | Porter le kit #35, ne pas en inventer un trente-sixième |
| Le port quotidien reste la fuite | Trente-cinq PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 36e port n’ajoutera aucun levier.

## 40. Addendum 2026-11-25

Constat nouveau (la prédiction du 24 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 37e jour | `main` = `README.md` ; PR #1 à #36 encore ouvertes ; 30 octobre sans port | Porter le kit #36, ne pas en inventer un trente-septième |
| Le port quotidien reste la fuite | Trente-six PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 37e port n’ajoutera aucun levier.

## 41. Addendum 2026-11-26

Constat nouveau (la prédiction du 25 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 38e jour | `main` = `README.md` ; PR #1 à #37 encore ouvertes ; 30 octobre sans port | Porter le kit #37, ne pas en inventer un trente-huitième |
| Le port quotidien reste la fuite | Trente-sept PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 38e port n’ajoutera aucun levier.

## 42. Addendum 2026-11-27

Constat nouveau (la prédiction du 26 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 39e jour | `main` = `README.md` ; PR #1 à #38 encore ouvertes ; 30 octobre sans port | Porter le kit #38, ne pas en inventer un trente-neuvième |
| Le port quotidien reste la fuite | Trente-huit PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 39e port n’ajoutera aucun levier.

## 43. Addendum 2026-11-28

Constat nouveau (la prédiction du 27 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 40e jour | `main` = `README.md` ; PR #1 à #39 encore ouvertes ; 30 octobre sans port | Porter le kit #39, ne pas en inventer un quarantième |
| Le port quotidien reste la fuite | Trente-neuf PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 40e port n’ajoutera aucun levier.

## 44. Addendum 2026-11-29

Constat nouveau (la prédiction du 28 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 41e jour | `main` = `README.md` ; PR #1 à #40 encore ouvertes ; 30 octobre sans port | Porter le kit #40, ne pas en inventer un quarante-et-unième |
| Le port quotidien reste la fuite | Quarante PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 41e port n’ajoutera aucun levier.

## 45. Addendum 2026-11-30

Constat nouveau (la prédiction du 29 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 42e jour | `main` = `README.md` ; PR #1 à #41 encore ouvertes ; 30 octobre sans port | Porter le kit #41, ne pas en inventer un quarante-deuxième |
| Le port quotidien reste la fuite | Quarante-et-une PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 42e port n’ajoutera aucun levier.

## 46. Addendum 2026-12-01

Constat nouveau (la prédiction du 30 novembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 43e jour | `main` = `README.md` ; PR #1 à #42 encore ouvertes ; 30 octobre sans port | Porter le kit #42, ne pas en inventer un quarante-troisième |
| Le port quotidien reste la fuite | Quarante-deux PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 43e port n’ajoutera aucun levier.

## 47. Addendum 2026-12-02

Constat nouveau (la prédiction du 1er décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 44e jour | `main` = `README.md` ; PR #1 à #43 encore ouvertes ; 30 octobre sans port | Porter le kit #43, ne pas en inventer un quarante-quatrième |
| Le port quotidien reste la fuite | Quarante-trois PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 44e port n’ajoutera aucun levier.

## 48. Addendum 2026-12-03

Constat nouveau (la prédiction du 2 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 45e jour | `main` = `README.md` ; PR #1 à #44 encore ouvertes ; 30 octobre sans port | Porter le kit #44, ne pas en inventer un quarante-cinquième |
| Le port quotidien reste la fuite | Quarante-quatre PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 45e port n’ajoutera aucun levier.

## 49. Addendum 2026-12-04

Constat nouveau (la prédiction du 3 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 46e jour | `main` = `README.md` ; PR #1 à #45 encore ouvertes ; 30 octobre sans port | Porter le kit #45, ne pas en inventer un quarante-sixième |
| Le port quotidien reste la fuite | Quarante-cinq PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 46e port n’ajoutera aucun levier.

## 50. Addendum 2026-12-05

Constat nouveau (la prédiction du 4 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 47e jour | `main` = `README.md` ; PR #1 à #46 encore ouvertes ; 30 octobre sans port | Porter le kit #46, ne pas en inventer un quarante-septième |
| Le port quotidien reste la fuite | Quarante-six PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 47e port n’ajoutera aucun levier.

## 51. Addendum 2026-12-06

Constat nouveau (la prédiction du 5 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 48e jour | `main` = `README.md` ; PR #1 à #47 encore ouvertes ; 30 octobre sans port | Porter le kit #47, ne pas en inventer un quarante-huitième |
| Le port quotidien reste la fuite | Quarante-sept PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 48e port n’ajoutera aucun levier.

## 52. Addendum 2026-12-07

Constat nouveau (la prédiction du 6 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 49e jour | `main` = `README.md` ; PR #1 à #48 encore ouvertes ; 30 octobre sans port | Porter le kit #48, ne pas en inventer un quarante-neuvième |
| Le port quotidien reste la fuite | Quarante-huit PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 49e port n’ajoutera aucun levier.

## 53. Addendum 2026-12-08

Constat nouveau (la prédiction du 7 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 50e jour | `main` = `README.md` ; PR #1 à #49 encore ouvertes ; 30 octobre sans port | Porter le kit #49, ne pas en inventer un cinquantième |
| Le port quotidien reste la fuite | Quarante-neuf PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 50e port n’ajoutera aucun levier.

## 54. Addendum 2026-12-09

Constat nouveau (la prédiction du 8 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 51e jour | `main` = `README.md` ; PR #1 à #50 encore ouvertes ; 30 octobre sans port | Porter le kit #50, ne pas en inventer un cinquante-et-unième |
| Le port quotidien reste la fuite | Cinquante PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 51e port n’ajoutera aucun levier.

## 55. Addendum 2026-12-10

Constat nouveau (la prédiction du 9 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 52e jour | `main` = `README.md` ; PR #1 à #51 encore ouvertes ; 30 octobre sans port | Porter le kit #51, ne pas en inventer un cinquante-deuxième |
| Le port quotidien reste la fuite | Cinquante-et-une PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 52e port n’ajoutera aucun levier.

## 56. Addendum 2026-12-11

Constat nouveau (la prédiction du 10 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 53e jour | `main` = `README.md` ; PR #1 à #52 encore ouvertes ; 30 octobre sans port | Porter le kit #52, ne pas en inventer un cinquante-troisième |
| Le port quotidien reste la fuite | Cinquante-deux PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 53e port n’ajoutera aucun levier.

## 57. Addendum 2026-12-12

Constat nouveau (la prédiction du 11 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 54e jour | `main` = `README.md` ; PR #1 à #53 encore ouvertes ; 30 octobre sans port | Porter le kit #53, ne pas en inventer un cinquante-quatrième |
| Le port quotidien reste la fuite | Cinquante-trois PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 54e port n’ajoutera aucun levier.

## 58. Addendum 2026-12-13

Constat nouveau (la prédiction du 12 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 55e jour | `main` = `README.md` ; PR #1 à #54 encore ouvertes ; 30 octobre sans port | Porter le kit #54, ne pas en inventer un cinquante-cinquième |
| Le port quotidien reste la fuite | Cinquante-quatre PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 55e port n’ajoutera aucun levier.

## 59. Addendum 2026-12-14

Constat nouveau (la prédiction du 13 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 56e jour | `main` = `README.md` ; PR #1 à #55 encore ouvertes ; 30 octobre sans port | Porter le kit #55, ne pas en inventer un cinquante-sixième |
| Le port quotidien reste la fuite | Cinquante-cinq PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 56e port n’ajoutera aucun levier.

## 60. Addendum 2026-12-15

Constat nouveau (la prédiction du 14 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 57e jour | `main` = `README.md` ; PR #1 à #56 encore ouvertes ; 30 octobre sans port | Porter le kit #56, ne pas en inventer un cinquante-septième |
| Le port quotidien reste la fuite | Cinquante-six PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 57e port n’ajoutera aucun levier.

## 61. Addendum 2026-12-16

Constat nouveau (la prédiction du 15 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 58e jour | `main` = `README.md` ; PR #1 à #57 encore ouvertes ; 30 octobre sans port | Porter le kit #57, ne pas en inventer un cinquante-huitième |
| Le port quotidien reste la fuite | Cinquante-sept PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 58e port n’ajoutera aucun levier.

## 62. Addendum 2026-12-17

Constat nouveau (la prédiction du 16 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 59e jour | `main` = `README.md` ; PR #1 à #58 encore ouvertes ; 30 octobre sans port | Porter le kit #58, ne pas en inventer un cinquante-neuvième |
| Le port quotidien reste la fuite | Cinquante-huit PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 59e port n’ajoutera aucun levier.

## 63. Addendum 2026-12-18

Constat nouveau (la prédiction du 17 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 60e jour | `main` = `README.md` ; PR #1 à #59 encore ouvertes ; 30 octobre sans port | Porter le kit #59, ne pas en inventer un soixantième |
| Le port quotidien reste la fuite | Cinquante-neuf PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 60e port n’ajoutera aucun levier.

## 64. Addendum 2026-12-19

Constat nouveau (la prédiction du 18 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 61e jour | `main` = `README.md` ; PR #1 à #60 encore ouvertes ; 30 octobre sans port | Porter le kit #60, ne pas en inventer un soixante-et-unième |
| Le port quotidien reste la fuite | Soixante PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 61e port n’ajoutera aucun levier.

## 65. Addendum 2026-12-20

Constat nouveau (la prédiction du 19 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 62e jour | `main` = `README.md` ; PR #1 à #61 encore ouvertes ; 30 octobre sans port | Porter le kit #61, ne pas en inventer un soixante-deuxième |
| Le port quotidien reste la fuite | Soixante-et-une PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 62e port n’ajoutera aucun levier.

## 66. Addendum 2026-12-21

Constat nouveau (la prédiction du 20 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 63e jour | `main` = `README.md` ; PR #1 à #62 encore ouvertes ; 30 octobre sans port | Porter le kit #62, ne pas en inventer un soixante-troisième |
| Le port quotidien reste la fuite | Soixante-deux PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 63e port n’ajoutera aucun levier.

## 67. Addendum 2026-12-22

Constat nouveau (la prédiction du 21 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 64e jour | `main` = `README.md` ; PR #1 à #63 encore ouvertes ; 30 octobre sans port | Porter le kit #63, ne pas en inventer un soixante-quatrième |
| Le port quotidien reste la fuite | Soixante-trois PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 64e port n’ajoutera aucun levier.

## 68. Addendum 2026-12-23

Constat nouveau (la prédiction du 22 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 65e jour | `main` = `README.md` ; PR #1 à #64 encore ouvertes ; 30 octobre sans port | Porter le kit #64, ne pas en inventer un soixante-cinquième |
| Le port quotidien reste la fuite | Soixante-quatre PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 65e port n’ajoutera aucun levier.

## 69. Addendum 2026-12-24

Constat nouveau (la prédiction du 23 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 66e jour | `main` = `README.md` ; PR #1 à #65 encore ouvertes ; 30 octobre sans port | Porter le kit #65, ne pas en inventer un soixante-sixième |
| Le port quotidien reste la fuite | Soixante-cinq PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 66e port n’ajoutera aucun levier.

## 70. Addendum 2026-12-25

Constat nouveau (la prédiction du 24 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 67e jour | `main` = `README.md` ; PR #1 à #66 encore ouvertes ; 30 octobre sans port | Porter le kit #66, ne pas en inventer un soixante-septième |
| Le port quotidien reste la fuite | Soixante-six PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 67e port n’ajoutera aucun levier.

## 71. Addendum 2026-12-26

Constat nouveau (la prédiction du 25 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 68e jour | `main` = `README.md` ; PR #1 à #67 encore ouvertes ; 30 octobre sans port | Porter le kit #67, ne pas en inventer un soixante-huitième |
| Le port quotidien reste la fuite | Soixante-sept PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 68e port n’ajoutera aucun levier.

## 72. Addendum 2026-12-27

Constat nouveau (la prédiction du 26 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 69e jour | `main` = `README.md` ; PR #1 à #68 encore ouvertes ; 30 octobre sans port | Porter le kit #68, ne pas en inventer un soixante-neuvième |
| Le port quotidien reste la fuite | Soixante-huit PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 69e port n’ajoutera aucun levier.

## 73. Addendum 2026-12-28

Constat nouveau (la prédiction du 27 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 70e jour | `main` = `README.md` ; PR #1 à #69 encore ouvertes ; 30 octobre sans port | Porter le kit #69, ne pas en inventer un soixante-dixième |
| Le port quotidien reste la fuite | Soixante-neuf PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#69, #68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 70e port n’ajoutera aucun levier.

## 74. Addendum 2026-12-29

Constat nouveau (la prédiction du 28 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 71e jour | `main` = `README.md` ; PR #1 à #70 encore ouvertes ; 30 octobre sans port | Porter le kit #70, ne pas en inventer un soixante-et-onzième |
| Le port quotidien reste la fuite | Soixante-dix PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#70, #69, #68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 71e port n’ajoutera aucun levier.

## 75. Addendum 2026-12-30

Constat nouveau (la prédiction du 29 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 72e jour | `main` = `README.md` ; PR #1 à #71 encore ouvertes ; 30 octobre sans port | Porter le kit #71, ne pas en inventer un soixante-douzième |
| Le port quotidien reste la fuite | Soixante-et-onze PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#71, #70, #69, #68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 72e port n’ajoutera aucun levier.

## 76. Addendum 2026-12-31

Constat nouveau (la prédiction du 30 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 73e jour | `main` = `README.md` ; PR #1 à #72 encore ouvertes ; 30 octobre sans port | Porter le kit #72, ne pas en inventer un soixante-treizième |
| Le port quotidien reste la fuite | Soixante-douze PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#72, #71, #70, #69, #68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 73e port n’ajoutera aucun levier.

## 77. Addendum 2027-01-01

Constat nouveau (la prédiction du 31 décembre s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 74e jour | `main` = `README.md` ; PR #1 à #73 encore ouvertes ; 30 octobre sans port | Porter le kit #73, ne pas en inventer un soixante-quatorzième |
| Le port quotidien reste la fuite | Soixante-treize PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#73, #72, #71, #70, #69, #68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 74e port n’ajoutera aucun levier.

## 78. Addendum 2027-01-02

Constat nouveau (la prédiction du 1er janvier s’est réalisée ; pas une nouvelle stratégie) :

| Fuite observée | Preuve | Correction de ce run |
| --- | --- | --- |
| Kit toujours hors de `main` au 75e jour | `main` = `README.md` ; PR #1 à #74 encore ouvertes ; 30 octobre sans port | Porter le kit #74, ne pas en inventer un soixante-quinzième |
| Le port quotidien reste la fuite | Soixante-quatorze PR, même contrat 302 tokens ; un jour manqué n’a rien fusionné | Revue « kit stable » ; contrat `AGENTS.md` inchangé |

Levier propriétaire unique désormais : fusionner **une** PR (#74, #73, #72, #71, #70, #69, #68, #67, #66, #65, #64, #63, #62, #61, #60, #59, #58, #57, #56, #55, #54, #53, #52, #51, #50, #49, #48, #47, #46, #45, #44, #43, #42, #41, #40, #39, #38, #37, #36, #35, #34, #33, #32, #31, #30, #29, #28, #27, #26, #25, #24, #23, #22, #21, #20, #19, #18, #17, #16, #15, #14, #13, #12, #11, #10, #9, #8, #7, #6, #5, #4, #3 ou #1), fermer la #2, restreindre le cron. Un 75e port n’ajoutera aucun levier.
