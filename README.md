# Site de la Fondation Al Mabrouck

Site bilingue (français et anglais) de l’**ASSOCIATION FONDATION AL MABROUCK SAABIR**, nom public **Fondation Al Mabrouck**.
Adresse : https://www.almabrouck.org/

Le site est statique : HTML, CSS et JavaScript, sans installation ni dépendance externe.

## Contenu du dossier

| Élément | Rôle |
| --- | --- |
| `index.html` | Toute la page : textes français, textes anglais, script |
| `style.css` | Toute la mise en forme |
| `assets/images/` | Photos |
| `assets/logo/` | `logo.svg` et `logo.png` : logo complet, à utiliser aussi dans vos documents. `embleme.svg` et `embleme.png` : icône du navigateur et des téléphones |
| `assets/fonts/` | Deux polices libres (licence SIL OFL) : Gentium Book Plus et Radio Canada |
| `404.html` | Renvoie les anciennes adresses (`about.html`, `project.html`, `contact.html`, `carrière.html`) vers la bonne section |
| `CNAME` | Relie GitHub Pages au domaine `www.almabrouck.org`. **Ne pas supprimer.** |
| `.nojekyll` | Demande à GitHub Pages de publier les fichiers tels quels |

## Remplacer l’ancien site sur GitHub

1. Décompressez le ZIP sur votre ordinateur et ouvrez le dossier `fondation-al-mabrouck`.
2. **Gardez une copie de l’ancien site** : sur la page du dépôt, **Code > Download ZIP**.
3. Dans le dépôt, supprimez les anciens fichiers et dossiers (`css`, `img`, `js`, `lib`, `scss`, les pages `.html`, les images `img …`, `package.json`, `package-lock.json`).
   - Le plus simple est **GitHub Desktop** : clonez le dépôt, videz le dossier (sans toucher au dossier caché `.git`), copiez-y les nouveaux fichiers, puis **Commit** et **Push**.
   - Sans logiciel : ouvrez le dépôt, appuyez sur la touche `.` pour ouvrir l’éditeur en ligne, supprimez les anciens fichiers, faites glisser les nouveaux, puis validez dans l’onglet **Source Control**.
4. Placez **le contenu** du dossier à la racine du dépôt : `index.html` doit être visible dès la page d’accueil du dépôt, pas dans un sous-dossier.
5. Vérifiez que `CNAME` et `.nojekyll` sont bien présents. Les fichiers qui commencent par un point sont masqués sur Mac (`Cmd + Maj + .` pour les afficher).

## Activer ou vérifier GitHub Pages

1. **Settings > Pages**.
2. **Source** : *Deploy from a branch*. **Branch** : `main`, dossier `/ (root)`.
3. **Custom domain** : `www.almabrouck.org`. Cochez **Enforce HTTPS**.
4. Attendez une à deux minutes, puis ouvrez https://www.almabrouck.org/ et rechargez avec `Ctrl + F5`.

Pour essayer le site dans un autre dépôt avant de remplacer l’ancien, retirez le fichier `CNAME` de cet essai : un domaine ne peut servir qu’un seul dépôt.

## Modifier un texte

Chaque texte porte une clé.

- **Français** : cherchez la phrase dans `index.html` et modifiez-la. Exemple : `<h4 data-i18n="p2.titre">Culture de maïs</h4>`.
- **Anglais** : cherchez la même clé (`p2.titre`) dans la liste `const EN = {` en bas de `index.html`.

Modifiez toujours les deux langues. Dans la liste anglaise, utilisez l’apostrophe courbe `’` et non `'`.

Lien direct vers la version anglaise : https://www.almabrouck.org/?lang=en

## Changer ou ajouter une photo

Chaque photo existe en deux tailles, au format WebP. L’outil gratuit https://squoosh.app convertit et réduit une image dans le navigateur.

| Photo | `nom.webp` (agrandissement) | `nom-mini.webp` (page) |
| --- | --- | --- |
| Projets | 1400 px de large | 720 px de large |
| Galerie | 1400 px de large | 440 px de haut |

- **Remplacer** une photo : gardez les deux mêmes noms de fichier, puis changez le titre et le texte `alt` dans les deux langues.
- **Ajouter** une photo à la galerie : copiez une ligne `<li>…</li>` de la section `GALERIE`, changez les noms de fichier, et créez une nouvelle clé (`g11`) dans les deux langues. La bande défile toute seule.
- **Remplacer une illustration** (école, numérique, paix) par une vraie photo : dans la section `PROJETS`, remplacez la ligne `<div class="photo photo--fixe">…</div>` par un bloc `<a class="photo">…</a>` copié d’une autre carte, puis changez les noms de fichier.

## Icônes LinkedIn de l’équipe

Dans la section `À PROPOS`, deux icônes mènent à la page LinkedIn de la Fondation, en attendant les profils personnels. Cherchez `Remplacer par le profil LinkedIn personnel` dans `index.html` et changez l’adresse.

## Bouton « Faire un don »

Il ouvre le formulaire de contact avec l’objet « Faire un don ». Pour l’envoyer vers une page de paiement, remplacez `href="#contact" data-objet="don"` par l’adresse de cette page.

## Formulaire de contact

GitHub Pages ne peut pas envoyer d’e-mails. Le formulaire vérifie donc les champs, puis ouvre la messagerie ou WhatsApp du visiteur avec le message déjà rédigé.

Pour recevoir les messages directement depuis le site :

1. Créez un formulaire sur un service comme https://formspree.io avec l’adresse `fondation@almabrouck.org`.
2. Copiez l’adresse fournie (`https://formspree.io/f/…`).
3. Collez-la dans `index.html` : `const FORM_ENDPOINT = 'https://formspree.io/f/…';`

Le bouton « Envoyer par e-mail » enverra alors le message sans quitter la page.
