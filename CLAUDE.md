# site-pca-finexit — microsite du quiz PCA (pca.finexit.ca)

Page statique unique (`public/index.html`, charte `public/finexit-brand.css`), servie par le service Render statique `site-pca-finexit` (déploiement automatique depuis `main`). **Seul `public/` est publié** (Publish Directory = `public`, réglé le 28 nov.) : les notes du dépôt (`CLAUDE.md`, `DEMANDES.md`, briefs) ne doivent jamais aller dans `public/`. Le quiz (8 questions, réponses 0 à 3, ratio de dépendance pondéré 40/40/20) envoie ses résultats au CRM 9355 : `POST https://offre.9355.ca/pca/lead` (contrat : `crm-9355/docs/facturation/PORTES.md`). Aucun courriel ne part au répondant.

## Séquence dev — week-end du 20 novembre 2026

- Brief d'ancrage : `~/COWORK/Claude Outputs/9355/Sequence-Dev_Brief_v4.md`. Lire la section de ton chantier avant de coder.
- Une fenêtre travaille dans ce dépôt seulement, sur la branche `wk-<chantier>` (ex. `wk-a`). Si un autre dépôt doit changer, l'écrire dans `DEMANDES.md` à la racine de ce dépôt ; la fenêtre propriétaire le traite.
- Le CRM 9355 est au centre. Seul le chantier A modifie `crm-9355` ; les autres utilisent ce qui existe.
- Textes visibles : Eric Levesque, toujours sans accents ; BAIIA ; montants « 2 M$ », « 400 000 $ » ; jamais « cédant », « repreneuriat », « profitabilité » ; aucun chiffre non sourcé ; aucun nom de client ni d'entreprise du parcours d'Eric sans son accord.
- Ne rien supprimer : une version remplacée va dans `_ARCHIVE/`.
- Fin de session : mettre à jour la section « État » du brief d'ancrage.
