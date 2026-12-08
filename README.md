---
title: "Atelier - Scripts Bash 1"
description: "Deux exercices de script Bash : compter des lignes et utiliser les variables spéciales"
show_toc: true
---

## Exercice 1 - Compter des lignes

### Objectif du script

Avoir un script Bash qui affiche le nombre total de lignes de 2 fichiers.

### Contraintes

- Les 2 fichiers se nomment **file1** et **file2**
- Leur nom est stocké dans 2 variables `$file1` et `$file2` données au début du script
- **file1** contient 4 lignes de texte
- **file2** en contient 6
- L'affichage de sortie est :

```
Le nombre total de lignes est <nombre de ligne>
```

### Aide

La commande `wc` permet de compter.

## Exercice 2 - Utiliser des variables spéciales

### Objectif du script

Avoir un script Bash qui affiche les informations suivantes :

- Son nom
- Son nombre d'arguments
- L'ensemble de ses arguments
- Le PID du shell qui l'exécute

### Contraintes

L'affichage de sortie est :

```
Script : <Nom du script>
Nombre d’arguments du script : <Nombre d'arguments>
Liste des arguments : <Liste des arguments>
PID du shell : <Numéro du PID>
```

### Aide

Utiliser les variables spéciales vues dans la ressource [Bash - Introduction](https://simplonco.github.io/infra-bash-introduction/) (section « Paramètres et arguments »).
