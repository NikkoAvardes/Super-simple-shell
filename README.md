# 🐚 Super Simple Shell

## 📋 Description

Un shell Unix simple implémenté en C, créé dans le cadre du programme Holberton School. Ce projet reproduit les fonctionnalités de base d'un interpréteur de commandes système.

## 🎯 Fonctionnalités

- Exécution de commandes système de base
- Gestion des arguments de ligne de commande
- Affichage d'un prompt interactif
- Gestion des chemins d'exécution (PATH)
- Traitement des erreurs
- Support du mode interactif et non-interactif

## 🛠️ Technologies Utilisées

- **Langage C** - Programmation système
- **System Calls Unix** - fork, execve, wait
- **Gestion de processus** - Création et manipulation de processus enfants

## 📦 Compilation

```bash
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 *.c -o simple_shell
```

## 🚀 Utilisation

### Mode interactif :
```bash
./simple_shell
$ ls -l
$ pwd
$ exit
```

### Mode non-interactif :
```bash
echo "ls -l" | ./simple_shell
```

## 📚 Commandes Supportées

- Commandes système de base (ls, pwd, echo, etc.)
- Commandes avec arguments
- Commandes avec chemins absolus et relatifs

## 🏗️ Structure du Projet

- Parsing des entrées utilisateur
- Tokenisation des commandes
- Recherche dans le PATH
- Exécution via fork/exec
- Gestion des erreurs et codes de sortie

## 👨‍💻 Auteur

**Nicolai C.** - Étudiant Holberton School

## 📝 Contexte Académique

Projet réalisé dans le cadre du cursus Holberton School pour comprendre :
- Le fonctionnement interne des shells Unix
- La gestion des processus sous Linux
- Les appels système (system calls)
- La manipulation de chaînes en C

---

*Projet éducatif - Holberton School*