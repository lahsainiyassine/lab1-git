# Lab 1 Git : Commits atomiques, Historique, Synchronisation GitHub et Merge

Dépôt : `https://github.com/lahsainiyassine/lab1-git`

Implémentation complète du Lab 1 DevOps : dépôt local `sandwich/` (commits atomiques, `git diff` vs `--cached`, `reset`, `checkout --`, detached HEAD), dépôt distribué `TP_GiT/` (`push`/`pull`/restauration), et gestion des branches (`fr-main` → `master` avec `Test.java`).

## Commandes principales

```bash
git init && git add . && git commit -m "Ajout burger.txt"
git diff && git diff --cached
git reset <file> && git checkout -- <file>
git branch fr-main && git checkout fr-main && git merge --no-ff fr-main
```

## Captures d'écran d'exécution

### 1. Dépôt `sandwich` : 6 commits atomiques et `git log --graph`
![Dépôt `sandwich` : 6 commits atomiques et `git log --graph`](screenshots/01-sandwich-commits-atomiques.png)

### 2. `git diff` vs `--cached`, `git reset` et `git checkout --`
![`git diff` vs `--cached`, `git reset` et `git checkout --`](screenshots/02-diff-reset-checkout.png)

### 3. Navigation temporelle (`detached HEAD`) et retour sur `master`
![Navigation temporelle (`detached HEAD`) et retour sur `master`](screenshots/03-voyage-temps-detached-head.png)

### 4. Synchronisation `TP_GiT` (`push`, `pull`, restauration de fichier)
![Synchronisation `TP_GiT` (`push`, `pull`, restauration de fichier)](screenshots/04-tp-git-push-pull-restauration.png)

### 5. Branche `fr-main`, exécution `Test.java` et fusion sur `master`
![Branche `fr-main`, exécution `Test.java` et fusion sur `master`](screenshots/05-branches-fr-main-et-merge.png)
