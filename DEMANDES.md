# Demandes aux autres dépôts

Besoins du chantier E (microsite PCA) adressés à d'autres dépôts (Sequence-Dev_Brief_v4, section 2). La fenêtre
propriétaire de chaque dépôt les traite. Contexte : `~/COWORK/Claude Outputs/Finexit/Finexit-PCA-Microsite_Brief_v2.md`.

## Décisions d'Eric (28 nov. 2026)

- Le seul produit est le **Sprint Continuité des affaires** d'ericlevesque.com. Le « PCA complet » Finexit (3 000 $)
  n'existe plus ; tout ce qui touche le PCA mène au Sprint.
- Le test de continuité vit sur **ericlevesque.com/test-continuite.html**, **avec courriel (aimant)** vers le CRM.
- **Le vouvoiement tombe** : le test garde le tutoiement d'ericlevesque.com.
- **Entité au CRM : 9355** (qui vend le Sprint), plus Finexit.
- **finexit.ca** : le lien « Test de continuité » pointe vers ericlevesque.com.
- **pca.finexit.ca** : l'offre 3 000 $ est remplacée par un lien vers le Sprint (branche `wk-e2` de ce dépôt), puis
  le domaine redirigera vers le test d'ericlevesque.com quand l'aimant y sera en ligne.

Ordre : A (n° 1) d'abord, puis C (n° 2), puis E redirige pca.finexit.ca, puis D (n° 3) à tout moment.

## 1. Au chantier A (`crm-9355`) : recevoir les leads du test d'ericlevesque.com, entité 9355

**Statut** : ouverte

- Accepter l'origine `https://ericlevesque.com` pour les leads du test de continuité.
- **Entité 9355**, pas FINEXIT. La porte `POST /pca/lead` actuelle écrit dans FINEXIT (`pca.ENTITE`) : il faut une
  porte pour 9355 (par exemple `POST /continuite/lead`) ou une entité choisie selon l'origine. Au choix de A.
- Même charge que `/pca/lead` : `email`, `scoreRaw` (0 à 24), `scorePct` (= ratio pondéré), `ratio`, `zone`
  (Solide, Vulnérable, Critique), `breakdown` (8 lignes `{dimension, score 0 à 3}`), `source`, champ piège `site_web`.
  Ajouter si possible un champ facultatif `infolettre` (booléen) : case « m'inscrire à l'infolettre » (voir n° 2).
- Même traitement : demande, consentement de 6 mois, tâche « rappeler », avis à Eric ; **aucun courriel au
  répondant**. La tâche peut nommer la suite : « proposer le Sprint Continuité des affaires ».
- Garder `/pca/lead` (FINEXIT) ouverte tant que pca.finexit.ca n'est pas redirigé ; elle pourra fermer ensuite.
- Indiquer à C l'adresse finale de la porte et la forme des réponses (201 `{"ok": true}`, 400/403/429 comme
  `/pca/lead`).

## 2. Au chantier C (`site-ericlevesque-astro`) : étape du courriel dans le test de continuité

**Statut** : ouverte, après le n° 1

- Test 1 seulement (`/test-continuite.html`) ; les tests 2 à 4 restent sans courriel. `quiz.js` est partagé : une
  option par test.
- Après la dernière question : afficher la zone tout de suite ; « Laisse ton courriel pour voir le détail » (3 axes,
  point le plus faible, prochaine étape) ; case facultative « M'inscrire à l'infolettre » (Brevo), décochée.
- Envoi à la porte du n° 1 ; le détail s'affiche seulement après le 201. Erreur : message clair sous le bouton, nouvel
  essai possible, lien de contact. Modèle déjà en ligne : `submitEmail()` de `site-pca-finexit/index.html` (commit
  07d26d7).
- Aucune promesse de courriel ou de rapport : rien n'est envoyé au répondant.
- Prochaine étape : `/sprint.html?sujet=pca&source=test-continuite` (déjà en place) et la rencontre.
- Mettre à jour le texte qui dit « rien n'est envoyé ni gardé » (`<noscript>` de la page) et la page de
  confidentialité (courriel et résultat gardés au CRM, consentement de 6 mois).
- Le choix du 14 nov. (« sans courriel ») est renversé pour ce test, sur décision d'Eric du 28 nov.

## 3. Au chantier D (`site-finexit-astro`) : lien du test vers ericlevesque.com

**Statut** : ouverte

- `src/lib/site.ts`, `testPca` : `https://pca.finexit.ca/` → `https://ericlevesque.com/test-continuite.html`
  (utilisé par le pied de page, « Test de continuité (PCA) » : retirer « (PCA) »).
- `src/content/pages/continuite-des-affaires.md`, bouton « Faire le test de continuité » : même adresse.
- Le reste de la page Continuité des affaires reste au vouvoiement (ton Finexit) ; seul le test change de site.
