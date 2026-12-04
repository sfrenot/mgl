# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Nature du dépôt

Ce n'est pas un projet logiciel : c'est le support d'un **cours d'introduction à git** (module MGL), rédigé en **français**. Il n'y a ni build, ni lint, ni tests. Tout le contenu (prose, commentaires, messages de commit d'exemple) est en français — conserver cette langue.

Le dépôt (`github.com:sfrenot/mgl`) sert aussi de **bac à sable pour les étudiants** pendant les séances : ils clonent, commitent et poussent sur `master`. L'historique contient donc beaucoup de commits/merges/reverts d'étudiants (« Ajout titi », « Revert ... ») qui ne sont pas du contenu de cours. Ne pas les « nettoyer » et ne jamais réécrire l'historique partagé (`rebase`, `reset --hard`, `push --force`) sans demande explicite.

## Structure

- `docs/index.html` — **le cours** (page autonome, CSS inline, publiée via GitHub Pages depuis `master` / `/docs` → https://sfrenot.github.io/mgl/). Contenu : principes (code = documentation), outils de base (`diff`/`patch`/`md5`/sha256), modèle Working → Index → Storage, retours en arrière, travail à plusieurs (`clone`/`pull`/`push`), branches/rebase/merge, tags, bisect, stash, git vs GitHub, semver, 12-factor. Les exercices sont dans des encadrés `.box.ex`, les solutions dans des `<details>`.
- `README.md` — courte description du cours + lien vers la page GitHub Pages ; ne pas y remettre le contenu du cours.
- `gitinternal/Readme.md` + `Solutions.md` — TP sur le fonctionnement interne de git (stockage clé/valeur, objets blob/tree/commit, `git cat-file -t|-p`). `Solutions.md` contient les réponses : ne pas les recopier dans les énoncés.
- `examples/` — supports d'exercices référencés depuis la page du cours :
  - `simple.sh` / `simpleNoConflit.sh` / `direct.sh` : créent un dépôt jetable dans `./tmp` (fichier `empty`, branches `main`/`feature`) pour pratiquer rebase + `merge --no-ff`, avec ou sans conflit. La page décrit le `git lola` attendu et la procédure de récupération en cas de rebase oublié — garder scripts et page cohérents.
  - `md5.sh` : boucle pour l'exercice « trouver un hash commençant par 0000 » (utilise `md5` de macOS).
  - `test.diff`, `test.js`, `test2.js`, `page.tex`, `tee.sh` : petits fichiers d'illustration (diff/patch, code source vs compilé).

Lancer un exemple depuis un répertoire de travail scratch (il crée `tmp/` dans le répertoire courant) :
```bash
bash examples/simple.sh
```
Ces scripts supposent une branche par défaut `main` (`git config --global init.defaultBranch main`), alors que ce dépôt lui-même est sur `master`.

## Travail en cours

`Instruction.md` (non suivi) décrit la tâche attendue d'un agent : relire le cours, corriger/préciser ce qui le mérite, et produire **une page Web** déroulant le cours et ses exercices. Consignes : rester simple, donner des exemples d'utilisation simples, et **vérifier que chaque référence/lien existe réellement** avant de le citer.
