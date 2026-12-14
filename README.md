# Carte de guerre de territoire

Appli web statique (une seule page, aucun serveur, aucune dépendance) pour placer des avatars sur les 10 zones d’une carte de guerre de territoire, puis télécharger une capture PNG.

## Contenu du dépôt
- `index.html` : l’appli.
- `images/` : **vos images partagées**. Tout fichier png, jpg, webp, gif, svg ou avif déposé ici apparaît dans les listes de l’appli pour tous ceux qui l’ouvrent.

## Publier avec GitHub Pages
1. Créez un dépôt public sur github.com et déposez-y `index.html`, `README.md` et le dossier `images/` (« Add file » puis « Upload files »).
2. « Settings » puis « Pages » : « Deploy from a branch », branche `main`, dossier `/ (root)`, « Save ».
3. L’appli est en ligne au bout d’une minute à `https://VOTRE-PSEUDO.github.io/NOM-DU-DEPOT/`.

## Ajouter ou retirer des images
- Dans le dépôt, ouvrez le dossier `images/`, « Add file » puis « Upload files », « Commit changes ». Attendez environ une minute (publication de Pages) et rechargez l’appli.
- Le **nom du fichier sans l’extension** est le nom affiché (`Executor.png` donne « Executor »).
- Pour retirer une image, supprimez le fichier du dépôt.
- Les noms contenant `Executrix`, `Executor` ou `Home One` sont proposés uniquement dans SHIP 2 et SHIP 1. Les autres images ne le sont que dans les 8 autres zones.
- Ligne 95 pour la liste des ships


## Comment l’appli trouve les images
- Sur une adresse `xxx.github.io`, elle lit le contenu du dossier `images/` avec l’API publique de GitHub (limite de 60 requêtes par heure et par adresse IP, largement suffisante).
- Sinon, ou si l’API est indisponible, elle lit un fichier `images/index.json` qui contient la liste des noms de fichiers, par exemple `["Executor.png","Rey.png"]`. Créez-le à la main si vous utilisez un nom de domaine personnalisé.

## À savoir
- Les choix de placement sont enregistrés dans le navigateur de chaque personne (localStorage) : ils ne sont pas partagés entre appareils. La capture PNG sert à partager le résultat.
- Le bouton « Ajouter des images locales » permet d’essayer une image sans la mettre dans le dépôt ; elle reste alors sur votre appareil.
- Pour tester en local, servez le dossier plutôt que d’ouvrir le fichier directement (sinon la capture est bloquée par le navigateur) : `python3 -m http.server` puis `http://localhost:8000`.
