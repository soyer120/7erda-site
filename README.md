# Site vitrine 7erda

Site statique (HTML + CSS, aucun build). Pages : accueil, téléchargement, contact, conditions d'utilisation, confidentialité, suppression de compte, 404.

## Remplacer les textes entre crochets avant publication

| Marqueur | Remplacer par |
|---|---|
| `[NOM_SOCIETE]` | nom juridique de l'éditeur |
| `[ADRESSE_SOCIETE]` | adresse de l'éditeur |
| `[EMAIL_CONTACT]` | adresse email de contact (ex. contact@ton-domaine) |
| `[LIEN_APK]` | lien direct vers le fichier APK (hébergé, ex. sur Render ou GitHub Releases) |
| `[LIEN_PLAY_STORE]` | lien Google Play, une fois l'application publiée |
| `[TAILLE_APK]` | taille de l'APK en Mo |
| `[DATE_MAJ]` | date de dernière mise à jour |
| `[À VÉRIFIER …]`, `[À PRÉCISER …]` | points juridiques à faire valider |

Les pages légales (conditions, confidentialité) sont des versions de travail : un juriste doit les relire avant publication officielle.

## Publier sur Render (gratuit, sans mise en veille)

1. Sur Render : **New > Static Site**, relie le dépôt GitHub.
2. Root Directory : `site`
3. Build Command : laisser vide
4. Publish Directory : `.`
5. Ajoute ton domaine dans **Settings > Custom Domains** si tu en as un.

Le site s'actualise à chaque push sur la branche principale.
