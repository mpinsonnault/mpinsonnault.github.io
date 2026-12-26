# Site personnel

Essayé avec Hugo 0.173.1, sans thème externe.

## Voir le site sur le Mac

    brew install hugo
    cd hugo-site
    hugo server

Puis ouvrir http://localhost:1313. La page se recharge à chaque enregistrement.

## Où modifier quoi

| Pour changer… | Fichier |
|---|---|
| Accueil | `content/_index.fr.md` et `content/_index.en.md` |
| Recherche | `content/research.fr.md` et `content/research.en.md` |
| Enseignement et supervision | `content/teaching.fr.md` et `content/teaching.en.md` |
| Publications (les deux langues) | `data/publications.yaml` |
| Étudiants (les deux langues) | `data/students.yaml` |
| Collaborateurs (les deux langues) | `data/collaborators.yaml` |
| Exposés (les deux langues) | `data/talks.yaml` |
| Une note | `content/notes/nom.fr.md`, et `nom.en.md` pour la traduction |
| Menus, liens, année du copyright | `hugo.yaml` |
| Photo | `assets/images/portrait.png` |
| Couleurs et mise en page | `assets/css/main.css` |

Deux fichiers qui portent le même nom, avec `.fr` et `.en`, sont automatiquement reliés comme traductions.
Une note sans traduction n'apparaît que dans sa langue.

Le lien Notes est retiré du menu. Pour le remettre : enlever le `#` devant les deux lignes Notes dans `hugo.yaml`.

Une note commence toujours ainsi :

    ---
    title: "Titre de la note"
    date: 2026-12-26
    ---

Hugo n'affiche pas une note dont la date est dans le futur.

## Publier une mise à jour

    cd ~/Sites/hugo-site
    git add -A
    git status
    git commit -m "Ce qui a changé"
    git push

Le site est régénéré par GitHub (`.github/workflows/hugo.yaml`) et mis en ligne après une ou deux minutes.

Le dépôt est public : un fichier en `draft: true` n'apparaît pas sur le site, mais son texte est lisible sur GitHub.
Ce qui doit rester sur le Mac est listé dans `.gitignore`.

Les polices Source Serif 4 et Source Sans 3 (`static/fonts`) sont sous licence SIL Open Font License.
