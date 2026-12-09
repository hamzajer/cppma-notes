---
title: "CM1 — Introduction"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 1
pdf: "[[CM1-introduction.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - cpp/outils
  - cpp/bases
---

# CM1 — Introduction

> [!abstract] Ce que raconte ce cours
> Deux choses seulement : **pourquoi** on écrit du calcul scientifique en C++ plutôt qu'en Python, et **avec quoi** on travaille (compilation, cmake, gdb, valgrind, doxygen). Le C++ proprement dit se limite à `main`, `std::cout`, `std::string` et les fonctions — c'est un rappel de 1A.

## Pourquoi C++ pour le calcul scientifique

Le calcul scientifique = **déplacer beaucoup de données entre mémoire et unités de calcul**, les traiter, les redéplacer. C'est la raison d'être de FORTRAN — mais FORTRAN a des capacités génériques réduites.

> [!important] L'argument du cours
> C++ = un langage qui permet de **construire des abstractions et de les combiner**, sans payer le prix habituel de l'abstraction.
> Exemple annoncé : 1 million de particules en temps réel → Python ~45 s, C++ ~0.8 s (×50).

Exemple type : résoudre $\partial_t u = \nabla^2 u$ sur une grille $1000^3$.

| Contrainte | Ce que C++ apporte |
|---|---|
| ~8 Go de données (double) | contrôle fin des allocations |
| ~$10^9$ opérations/itération | vectorisation SIMD |
| accès mémoire | localité spatiale / cache |
| passage à l'échelle | OpenMP, MPI natifs |

> [!warning] Le piège annoncé
> « La programmation orientée objet peut conduire à des **pertes de performances importantes**. »
> Tout le cours consiste à obtenir l'abstraction **sans** ce coût — d'où le CRTP et les templates en fin de parcours ([[CM7-templates]]).

### Compilé vs interprété

| Compilés (C, C++, Fortran) | Interprétés (Python, Matlab, Julia) |
|---|---|
| plus rapides | plus lents |
| cycle de développement plus long | cycle plus rapide |

Le noyau numérique intensif est **toujours** dans un langage compilé ; l'interopérabilité (pilotage Python d'un cœur C++) est la norme dans les projets réels.

## Anatomie d'un code de calcul

```
Processus physique → modèle mathématique → algorithme → logiciel → simulation
```

Trois étages dans le programme lui-même :

1. **Pre-processing** — données d'entrée, préparation, mise en place des structures de données.
2. **Cœur du calcul**.
3. **Post-processing** — analyse, affichage, sortie, visualisation.

> [!note] Propriétés d'un bon logiciel scientifique
> - **Validation** — tests unitaires (Google Test), benchmarks de référence → [[CM5-acvl-conception]]
> - **Efficacité** — vitesse, mémoire, stockage, énergie ; mesurée avec `perf`, `gprof`
> - **Maintenabilité** — documentation (Doxygen), versioning (Git)
> - **Extensibilité** — architecture modulaire, plugins et interfaces → [[CM6-acvl-patrons]]

## Repères historiques

| Année | Événement |
|---|---|
| 1979 | Stroustrup ajoute les classes à C |
| 1983 | renommage en « C++ » |
| 1998 | standardisation ISO/IEC 14882:1998 → **C++98** |
| 2011 | **C++11** — le tournant (move, lambdas, `auto`, smart pointers) |
| 2014 / 2017 | révisions **C++14** / **C++17** |
| 2020 | révision majeure **C++20** (gcc 12) |
| 2023 | **C++23** |

Le cours se pratique en `-std=c++17`.

## Le premier programme

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world!" << std::endl;
    return 0;
}
```

```bash
g++ --std=c++17 hello.cpp -o hello
./hello
```

Ce qu'il faut savoir lire là-dedans :

- Le **préprocesseur** passe en premier : `#include` **recopie tout le fichier** dans l'unité de compilation. `<...>` = chercher dans les répertoires système, `"..."` = à côté du source.
- Il y a **une et une seule** fonction `main` par programme ; compilateur et OS l'identifient comme point d'entrée.
- `std::` est l'**espace de noms** standard : un regroupement d'objets à portée limitée, accédé avec l'opérateur `::`.
- `std::cout` / `std::cin` = sortie / entrée standard ; la bibliothèque standard utilise `<<` pour l'**insertion dans un flux** — c'est déjà une surcharge d'opérateur ([[CM3-operateurs]]).

## La chaîne d'outils

> [!tip] C'est la partie évaluée dès le TP1
> Compilation, cmake, gdb, valgrind, doxygen : ces cinq outils reviennent dans tous les rendus.

### Compilation en deux temps

```bash
# 1. compilation seule (-c) : source.cxx → source.o
g++ -std=c++17 -Wall -Wextra -O3 -c -o source.o source.cxx

# 2. édition de liens : .o + bibliothèques → exécutable
g++ -std=c++17 -Wall -Wextra -O3 -o exe source.o source.a
```

`-Wall -Wextra` (warnings), `-O3` (optimisation), `-g` (symboles de debug, **obligatoire** pour gdb).

### CMake

Génère des Makefile multi-plateformes.

```cmake
cmake_minimum_required(VERSION 3.16.3)
project(Demo CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_FLAGS "-Weverything -Wall")
# Commentaire
add_executable(exe source.cxx)
```

```bash
mkdir build; cd build; cmake ..; make
```

### gdb

Compiler avec `-g`, puis :

| Commande | Effet |
|---|---|
| `gdb ./exe` | lancer le débogueur |
| `run arg1 arg2 > sortie` | exécuter avec arguments et redirection |
| `break factorial` | point d'arrêt sur une fonction |
| `next` | pas à pas |
| `print i j` | afficher des variables |
| `call fonction(arg1, arg2)` | appeler une fonction |
| `set variable name = exp` | modifier une variable |
| `up` / `down` | naviguer dans la pile d'appels |

Exemple du cours — `for(int i = 1; i < n; i++)` donne $4! = 24$ au lieu de $5! = 120$ : le `<` aurait dû être `<=`. On le voit en posant un `break` et en imprimant `i`, `n`, `result`.

### valgrind

```bash
g++ -g memory_leak.cpp -o leak
valgrind --leak-check=full ./leak
```

```cpp
void process_data() {
    int* data = new int[1000];
    // Traitement...
    // Oups, pas de delete[] !          →  definitely lost: 40 000 bytes in 10 blocks
}
```

Options utiles : `--leak-check=yes`, `--show-reachable`, `-v`, `--log-file=fichier`.
Sur macOS l'équivalent est `leaks`.

> [!warning] Consigne de rendu
> Toujours passer valgrind sur un TP **avant** de le rendre. La gestion manuelle de `new`/`delete` est exactement ce que [[CM8-gestion-ressources]] apprend à supprimer (RAII, smart pointers).

### Doxygen

```cpp
/// @brief Calcule la norme d'un vecteur
/// @param x composante x
/// @param y composante y
/// @param z composante z
/// @return norme euclidienne
/// @todo Optimiser avec SIMD
double norm(double x, double y, double z) {
    return sqrt(x*x + y*y + z*z);
}
```

```bash
doxygen -g Doxyfile   # génère la config
doxygen Doxyfile      # génère html/index.html
```

Balises à connaître : `@brief`, `@param`, `@fn`, `@return`, `@todo`, `@bug`.
On obtient une doc navigable : liste des fonctions, paramètres et types, graphes de dépendances, TODO et bugs recensés.

## Types : `std::string`

```cpp
#include <string>

std::string s1 = "Hello", s2 = " World";
std::string s3 = s1 + s2;          // concaténation
size_t len    = s3.length();       // longueur
std::string sub = s3.substr(0, 5); // sous-chaîne
size_t pos    = s3.find("World");  // recherche

int    num = std::stoi("42");      // string → nombre
double d   = std::stod("3.14");
std::string x_str = std::to_string(100);  // nombre → string
```

## Fonctions

Une fonction encapsule un bloc de code réutilisable. Les **paramètres sont des variables locales** initialisées par l'appelant ; `return` renvoie une expression d'un type compatible avec le type de retour.

```cpp
int sum(int a, int b) { return a + b; }

// syntaxe à type de retour différé (trailing return type)
auto sum(int a, int b) -> int { return a + b; }
```

### Progression fonction → pointeur de fonction → lambda

```cpp
// 1. fonction classique
int add(int a, int b) { return a + b; }

// 2. pointeur de fonction : on passe le comportement en argument
int apply(int a, int b, int (*f)(int, int)) { return f(a, b); }
int (*op)(int, int) = add;

// 3. lambda : la fonction devient une valeur, avec capture
auto add2    = [](int a, int b) { return a + b; };
auto compute = [x = 10](int y) { return x + y; };
```

C'est la brique de la [[CM6-acvl-patrons|conception par patrons]] : injecter un comportement plutôt que le coder en dur.

### Surcharge

Plusieurs fonctions de **même nom** mais d'**arguments différents** coexistent. À l'appel, le compilateur regarde les types des arguments et cherche le **meilleur candidat** (fonction standard ou utilisateur) — la résolution est **entièrement à la compilation**, sans coût à l'exécution.

```cpp
int    sum(int a, int b)       { return a + b; }
double sum(double a, double b) { return a + b; }

int    x = sum(3, 4);       // correspondance exacte → sum(int, int)
double y = sum(3.0, 4.0);   // correspondance exacte → sum(double, double)
auto   z = sum(3, 4.0);     // promotion int → double → sum(double, double)
```

> [!warning] Ambiguïté
> Si plusieurs candidats sont **équivalents** après conversions, le compilateur refuse de compiler. Le type de retour ne participe **pas** à la résolution.

## Conventions de rendu (valables toute l'année)

- TP en **binômes** ; archive `zip`/`tar.gz` qui se décompresse en `TPi_nom1_nom2`.
- Rapport en **PDF uniquement**, **sans code** dedans.
- Code : facile à lire, articulé logiquement, déboggable, transmissible.
- Commenter abondamment, précisément, clairement et **immédiatement** ; indenter uniformément ; noms significatifs.

```cpp
// ✗ non maintenable                  // ✓ maintenable
double c(double x) {                  /// @brief Convertit Celsius en Fahrenheit
    return x*1.8+32;                  /// @param celsius température en °C
}                                     /// @return température en °F
                                      double celsius_to_fahrenheit(double celsius) {
double t = 25;                            return celsius * 1.8 + 32.0;
double r = c(t);                      }
```

## Checkpoint

| Je sais… | ✔ |
|---|---|
| compiler et exécuter un programme C++ | |
| utiliser `std::cout` et `std::string` | |
| écrire une fonction simple | |
| expliquer la surcharge et sa résolution | |
| écrire un `CMakeLists.txt` minimal | |
| poser un breakpoint dans gdb | |
| lire un rapport valgrind | |

## Liens

Suite → [[CM2-classe]] · Outils repris en pratique dans `TP/TP1-introduction` · Vue d'ensemble : [[CPPMA — MOC]]
