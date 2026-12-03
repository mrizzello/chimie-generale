## Support du cours de chimie générale

Ce dépôt contient le support du cours de chimie générale (niveau gymnasial). Le manuel couvre le programme de la maturité gymnasiale, de l'introduction à la chimie (états de la matière, structure atomique, tableau périodique, liaisons chimiques) jusqu'à la thermodynamique, en passant par la stœchiométrie, les équilibres, les acides-bases et l'électrochimie. Chaque chapitre comprend des exercices corrigés. La version publiée est consultable sur [chimiegenerale.ch](https://chimiegenerale.ch/).

### Licence

Shield: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

Cet ouvrage est placé sous licence Creative Commons
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

### Description technique

Le contenu est rédigé sur la base de [Quarto](https://quarto.org/), un système de publication scientifique open-source. En se basant sur le contenu rédigé au format Markdown/knitr, Quarto permet de générer le manuel dans plusieurs formats de sortie, notamment HTML et LaTeX/PDF.

### Générer un exemplaire

1. Installer [Quarto CLI](https://quarto.org/docs/get-started/) ainsi qu'une distribution TeX Live (`quarto install tinytex`) pour la sortie PDF.
2. Depuis la racine du dépôt, lancer :

   ```sh
   quarto render
   ```

   Les fichiers générés sont placés dans `_book/`.

   Pour prévisualiser le manuel en HTML avec rechargement automatique pendant la rédaction :

   ```sh
   quarto preview
   ```

### Version de TeX Live (local et GitHub Actions)

Le workflow `.github/workflows/renderbook.yml` installe la dernière TinyTeX puis la met à jour depuis CTAN (`tlmgr update --self --all`). Aucune version n'est figée : un snapshot figé finit toujours par être plus ancien que la TinyTeX publiée chaque mois, et `tlmgr` refuse alors de revenir en arrière, ce qui fait échouer le build.

Pour que le rendu local corresponde à celui du serveur, mettre à jour TeX Live en local avant de pousser :

```sh
sudo tlmgr update --self --all
tlmgr info --only-installed texlive-scripts | grep -i revision
```

La révision affichée doit correspondre (à un jour près) à celle imprimée dans le log du step « Update TeX Live to latest (same as local) » du workflow.

### Objectifs des chapitres

Les objectifs d'apprentissage de chaque chapitre sont rédigés dans `objectifs/`, dans un fichier qui porte le même nom que le fichier chapitre (ex. `objectifs/50-atome.qmd` pour `50-atome.qmd`) et qui contient seulement une liste à puces. Le chapitre les insère dans son encadré d'objectifs :

```markdown
::: {.objectives data-latex=""}

{{< include objectifs/50-atome.qmd >}}

:::
```
