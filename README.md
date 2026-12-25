# TP1 — Git pour l’ingénierie logicielle

Copie de consultation du [projet publié](https://github.com/KOSYSH/TP1_Git). Les captures proviennent de la démonstration de ce projet.

## Étape 1 — Configuration de Git

**Figure 01 — Version et configuration de Git.** Le terminal montre la version de Git, `user.name` et `user.email`.

![Version et configuration de Git](captures/Screenshot_20261130_082142.png)

## Étape 2 — Création du dépôt `sandwich`

**Figure 02 — Initialisation du dépôt sandwich.** `git init` crée le dépôt local `sandwich`.

![Initialisation du dépôt sandwich](captures/Screenshot_20261130_082346.png)

## Étape 3 — Création de `burger.txt`

**Figure 03 — Burger.txt apparaît comme fichier non suivi.** `git status` indique que `burger.txt` est non suivi.

![Burger.txt apparaît comme fichier non suivi](captures/Screenshot_20261130_082654.png)

## Étape 4 — Index et premier commit

**Figure 04 — Diff de l’index et premier commit.** `git diff --cached` affiche les cinq lignes mises en index. `git commit` les enregistre et `git status` indique un dossier de travail propre.

![Diff de l’index et premier commit](captures/Screenshot_20261130_082914.png)

## Étape 5 — Comparaison des modifications

**Figure 05 — Modification locale avant la mise en index.** `git diff` montre l’ajout d’`oignon` avant la mise en index.

![Modification locale avant la mise en index](captures/Screenshot_20261130_083318.png)

**Figure 06 — Modification préparée dans l’index.** Après `git add`, `git diff --cached` montre la ligne prête à être committée.

![Modification préparée dans l’index](captures/Screenshot_20261130_083325.png)

## Étapes 6 et 7 — Commits atomiques et historique

**Figure 07 — Dossier de travail propre et commande du graphe.** `git status` confirme que le dossier de travail est propre avant l’affichage du graphe.

![Dossier de travail propre et commande du graphe](captures/Screenshot_20261130_083909.png)

**Figure 08 — Graphe des six commits de sandwich.** Le graphe permet de repérer six commits, dont cinq après le commit initial, avec un seul fichier par commit. Le dernier est `553befe`.

![Graphe des six commits de sandwich](captures/Screenshot_20261130_083903.png)

## Étape 8 — Retrait de l’index et restauration du fichier

**Figure 09 — Modification de burger.txt préparée.** `git add` place la modification temporaire de `burger.txt` dans l’index.

![Modification de burger.txt préparée](captures/Screenshot_20261130_084123.png)

**Figure 10 — Modification retirée de l’index.** `git reset burger.txt` retire la modification de l’index et garde `pickles` dans le fichier.

![Modification retirée de l’index](captures/Screenshot_20261130_084141.png)

**Figure 11 — Dossier de travail propre après restauration.** `git checkout -- burger.txt` restaure le fichier depuis l’index. Le dossier de travail redevient propre.

![Dossier de travail propre après restauration](captures/Screenshot_20261130_084203.png)

## Étapes 9 et 10 — Ancien commit et retour sur `main`

**Figure 12 — HEAD détachée et affichage de tout l’historique.** En mode détaché, `HEAD` pointe vers `3600d28`. `git log --oneline --all` affiche toujours les six commits.

![HEAD détachée et affichage de tout l’historique](captures/Screenshot_20261130_091229.png)

Le reflog confirme le retour sur `main`, au commit `553befe`.

## Étape 11 — Clonage de `TP_GiT`

**Figure 13 — Clonage de TP_GiT et vérification du dépôt distant.** Le dépôt GitHub vide est cloné en SSH. `git remote -v` affiche son adresse.

![Clonage de TP_GiT et vérification du dépôt distant](captures/Screenshot_20261130_093305.png)

## Étape 12 — Premier commit dans `TP_GiT`

**Figure 14 — Premier commit de description.txt.** Le premier commit ajoute `description.txt`. Son message est saisi dans l’éditeur ouvert par `git commit`.

![Premier commit de description.txt](captures/Screenshot_20261130_093754.png)

## Étapes 13 à 15 — Deuxième commit, envoi et seconde copie

**Figure 15 — Premier envoi de main vers GitHub.** Le deuxième commit complète `description.txt`. `git push origin main` publie les deux commits.

![Premier envoi de main vers GitHub](captures/Screenshot_20261130_094336.png)

**Figure 16 — Seconde copie et les deux commits de TP_GiT.** La copie `tmp/TP_GiT` affiche les mêmes deux commits, dont `b8d0008` (`deuxième revision`).

![Seconde copie et les deux commits de TP_GiT](captures/Screenshot_20261130_094544.png)

## Étape 16 — Synchronisation et récupération du fichier

**Figure 17 — Mise à jour et restauration de description.txt.** `git pull` confirme que la copie est à jour. Après la suppression de `description.txt`, `git checkout -- description.txt` le restaure.

![Mise à jour et restauration de description.txt](captures/Screenshot_20261130_094715.png)

## Étape 17 — Clonage du dépôt `cc`

**Figure 18 — Clonage de cc et consultation de son historique.** Le clone de `lachgar/cc` affiche l’adresse d’`origin` et les quatre commits de `master` au moment du clonage.

![Clonage de cc et consultation de son historique](captures/Screenshot_20261130_094938.png)

## Étapes 18.1 à 18.3 — Création et sélection de `fr-main`

**Figure 19 — Création de fr-main depuis master.** `git branch fr-main` crée la branche et laisse `master` active.

![Création de fr-main depuis master](captures/Screenshot_20261130_095404.png)

**Figure 20 — Sélection de fr-main.** Après `git checkout fr-main`, l’astérisque indique que `fr-main` est la branche active.

![Sélection de fr-main](captures/Screenshot_20261130_095517.png)

## Étape 18.4 — Quatre commits dans `Test.java`

**Figure 21 — Quatre commits distincts sur fr-main.** Depuis la classe vide du commit `153eaee`, quatre commits ajoutent la méthode `main`, puis les trois `println` un par un.

![Quatre commits distincts sur fr-main](captures/Screenshot_20261130_101143.png)

## Étape 18.5 — Compilation et lancement de `Test`

**Figure 22 — Compilation et affichage des nombres 1, 2 et 3.** Après la compilation, `java -cp .. test.Test` affiche `1`, `2` et `3` sur trois lignes.

![Compilation et affichage des nombres 1, 2 et 3](captures/Screenshot_20261130_101407.png)

## Étapes 18.6 et 18.7 — Retour sur `master` et fusion

**Figure 23 — Retour sur master et fusion de fr-main.** Le `master` cloné contenait déjà les trois affichages. Après le retour sur `master`, `git merge fr-main` intègre les quatre commits de l’exercice.

![Retour sur master et fusion de fr-main](captures/Screenshot_20261130_101454.png)

**Figure 24 — Graphe final montrant le commit de fusion.** Le graphe permet de repérer les deux lignes d’historique qui se rejoignent au commit de fusion `61d77c8`, sur `master`.

![Graphe final montrant le commit de fusion](captures/Screenshot_20261130_101641.png)

## Exercices (Q1 à Q29)

**Q1 — Les trois zones de Git.** Le dossier de travail contient les fichiers qu’on modifie (`git diff`). L’index contient les changements préparés pour le prochain commit (`git add`). Le dépôt local conserve les commits (`git log`).

**Q2 — Le fichier `burger.txt` est non suivi.** Le fichier vient d’être créé. Git commence à le suivre lorsqu’on l’ajoute à l’index avec `git add burger.txt`.

**Q3 — Les deux commandes `diff`.** `git diff` compare le dossier de travail à l’index. `git diff --cached` compare l’index au dernier commit. Si on veut committer seulement `burger.txt`, `--cached` permet de repérer un autre fichier ajouté à l’index par erreur.

**Q4 — Entrée dans l’historique.** Une modification préparée dans l’index entre dans l’historique au moment de `git commit`.

**Q5 — Un commit atomique.** Le TP demande de créer ou de modifier un seul fichier par commit. Cela facilite la lecture de l’historique et permet d’annuler une action séparément.

**Q6 — Création et commit de `hot_dog.txt`.**

```bash
cat > hot_dog.txt << 'EOF'
saucisse
pain
moutarde
EOF
git add hot_dog.txt
git commit -m "Ajout hot_dog.txt"
git log --oneline
```

**Q7 — Un fichier préparé et un autre modifié.** La modification du premier fichier est prête pour le prochain commit. Celle du second est encore dans le dossier de travail, en attente d’un `git add`.

**Q8 — Vérification avant `git add`.** `git diff` permet de relire les changements locaux et de repérer une modification involontaire avant de l’ajouter à l’index.

**Q9 — Lecture du graphe.** `git log --graph --pretty=short` affiche un historique simplifié avec des traits pour suivre les branches et repérer les fusions.

**Q10 — Effet de `git reset burger.txt`.** La commande remet la version du dernier commit dans l’index. La modification reste dans `burger.txt` sur le disque.

**Q11 — Effet et risque de `git checkout -- burger.txt`.** La commande remplace le fichier de travail par sa version dans l’index. Elle peut donc effacer une modification locale qui n’a pas été mise en index.

**Q12 — Retirer une modification de l’index.** Après avoir modifié `burger.txt`, on le prépare avec `git add burger.txt`, puis on le retire de l’index avec `git reset burger.txt`. `git status` montre alors le fichier comme modifié et non préparé.

**Q13 — Annuler une modification locale.** Si la modification est dans l’index, on la retire d’abord avec `git reset burger.txt`. Puis `git checkout -- burger.txt` restaure la version du dernier commit.

**Q14 — Consultation d’un ancien commit.** `git checkout <COMMIT_ID>` remet les fichiers dans l’état de ce commit et place `HEAD` directement dessus. `git log` part de ce commit et affiche ses ancêtres, ce qui explique pourquoi les commits plus récents de `main` disparaissent de cet affichage.

**Q15 — Retrouver les autres commits.** `git log --all` inclut l’historique des branches. Dans le TP, il permet de voir les six commits de `main` depuis l’ancien commit.

**Q16 — `HEAD` détachée.** `HEAD` pointe directement vers un commit. Les nouveaux commits faits dans cet état peuvent devenir difficiles à retrouver après un changement de branche. Créer une branche permet de les garder accessibles.

**Q17 — Retour à l’état récent.** Dans `sandwich`, `git checkout main` revient sur la branche `main` et restaure ses fichiers. `git status` confirme la branche active.

**Q18 — Dépôt distant après le clonage.** `git clone` enregistre l’adresse du dépôt cloné sous le nom `origin`. `git remote -v` affiche cette adresse.

**Q19 — Commit local et GitHub.** `git commit` enregistre le changement dans le dépôt local. `git push` envoie le commit à GitHub, où le fichier devient visible sur la branche publiée.

**Q20 — Envoi de `master`.** `git push origin master` envoie les commits de la branche locale `master` à la branche `master` d’`origin`. Dans `TP_GiT`, la branche s’appelle `main`, donc la commande utilisée est `git push origin main`.

**Q21 — Mise à jour de la seconde copie.** Dans `tmp/TP_GiT`, `git pull` récupère les nouveaux commits de la branche distante et les intègre à la branche locale. Git indique `Already up to date` si la copie est déjà à jour.

**Q22 — Récupération de `description.txt`.** Après une suppression locale, `git checkout -- description.txt` ou `git restore description.txt` remet le fichier de l’index dans le dossier de travail.

**Q23 — Copie clonée avant le push.** Le clone récupère les commits présents sur GitHub au moment du clonage. Une fois les nouveaux commits envoyés sur GitHub, `git pull` met la copie à jour.

**Q24 — Branche active dans `cc`.** `git branch` place un astérisque devant la branche active, par exemple `* master`. `git status` indique aussi son nom.

**Q25 — Création de `fr-main`.** `git branch fr-main` crée la branche au commit courant. Pour l’activer, on utilise `git checkout fr-main`.

**Q26 — Changement de branche.** `git checkout fr-main` rend `fr-main` active et affiche ses fichiers. Avec l’identifiant d’un ancien commit, `git checkout` affiche l’état de ce commit et place `HEAD` directement dessus.

**Q27 — Un commit par `println`.** Les trois commits permettent de suivre et d’annuler chaque ajout séparément. Les messages peuvent être `Affiche 1`, `Affiche 2` et `Affiche 3`.

**Q28 — Sens de la fusion.** Sur `master`, `git merge fr-main` intègre `fr-main` dans `master`. Sur `fr-main`, `git merge master` intègre `master` dans `fr-main`. La branche active reçoit la fusion.

**Q29 — Commit de fusion.** Il a au moins deux parents. Dans `git log --graph --pretty=short`, on le repère là où les lignes du graphe se rejoignent. Dans le TP, c’est le commit `61d77c8`.
