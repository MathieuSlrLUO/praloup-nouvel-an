# Pra Loup · Nouvel An

Le site du séjour : persos, dates, couchages, bouffe, activités, covoit. Les réponses sont stockées dans Firebase Firestore, et tout le monde les voit en direct sans créer de compte.

## 1. Créer la base Firebase (5 min, gratuit)

1. Va sur https://console.firebase.google.com et clique sur **Créer un projet** (nom : `praloup`, tu peux désactiver Google Analytics).
2. Dans le menu de gauche : **Créer > Firestore Database > Créer une base de données**.
   - Emplacement : `eur3 (europe-west)`.
   - Mode : **production** (on met nos règles juste après).
3. Dans Firestore, ouvre l'onglet **Règles**, remplace tout par le contenu du fichier `firestore.rules`, puis clique sur **Publier**.
4. Retourne sur la page d'accueil du projet et clique sur l'icône **Web `</>`** pour ajouter une application web (nom : `site`, sans cocher Hosting).
5. Firebase affiche un bloc `const firebaseConfig = { ... }`. Copie les valeurs dans `config.js` à la place des `COLLE_ICI`.

La clé `apiKey` n'est pas un secret : elle est faite pour être publique dans une page web. Ce sont les règles Firestore qui protègent la base.

## 2. Mettre le site en ligne sur GitHub Pages

1. Crée un repo sur GitHub (par exemple `praloup-nouvel-an`, en public).
2. Envoie tous les fichiers de ce dossier à la racine du repo (`index.html`, `config.js`, `img/`, etc.).
   Tu peux le faire par glisser-déposer avec **Add file > Upload files**.
3. Va dans **Settings > Pages**. Dans **Source**, choisis `Deploy from a branch`, puis la branche `main` et le dossier `/ (root)`, et clique sur **Save**.
4. Au bout d'une minute, le site est en ligne sur `https://TON-PSEUDO.github.io/praloup-nouvel-an/`. C'est ce lien que tu envoies à la bande.

## À savoir

- Toute personne qui a le lien peut remplir le site au nom de n'importe quel perso. Entre potes, ça va, mais ne le poste pas publiquement.
- Le site retient sur chaque téléphone le perso qu'on a choisi.
- Tant que la ligne jaune « Base de données pas encore configurée » s'affiche, c'est que `config.js` n'est pas rempli.
