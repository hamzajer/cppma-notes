---
title: "CPPMA — Carte du cours"
course: C++ pour les Mathématiques Appliquées
school: ENSIMAG — Grenoble INP / UGA
teacher: Christophe Picard (Ensimag / LJK)
year: 2026-2027
type: moc
tags:
  - ensimag/CPPMA
  - moc
---

# CPPMA — Carte du cours

> [!abstract] Comment utiliser ces notes
> Une note par **CM**, dans `CM/`, à côté du PDF d'origine. Chaque note suit le plan du cours mais explicite ce que les diapositives laissent implicite : pourquoi la construction existe, quel piège elle évite, et ce qui la relie aux autres séances.
> Les `> [!warning]` et `> [!danger]` signalent les pièges qui coûtent cher en TP ou à l'examen.

## Fil conducteur

```
CM1 Introduction ─── outils : g++, cmake, gdb, valgrind, doxygen
      |
      v
CM2 Classes ─── encapsulation, pointeurs/références, ctor/dtor
      |
      v
CM3 Opérateurs ─── surcharge, règle de 3/5, héritage, polymorphisme
      |
      +──────────────── branche GÉNIE LOGICIEL ────────────────+
      |                                                        |
      |                                          CM4 Analyse (UML, besoins)
      |                                                        |
      |                                                        v
      |                                          CM5 Conception (4+1, couches, MVC, GRASP)
      |                                                        |
      |                                                        v
      |                                          CM6 Patrons (GoF)
      |                                                        |
      +──────────────── branche C++ ───────────────────────────+
      |                                                        |
      v                                                        v
CM7 Templates ─── généricité, métaprog, traits, policies  ← Policy = Strategy statique
      |
      v
CM8 RAII + move ─── la réponse au new/delete du CM2
```

## Cours magistraux

| # | Note | Contenu | PDF |
|---|---|---|---|
| 1 | [[CM1-introduction]] | pourquoi C++ en calcul scientifique, chaîne d'outils, `std::string`, fonctions, surcharge | [[CM1-introduction.pdf]] |
| 2 | [[CM2-classe]] | pointeurs vs références, classes, `.hpp`/`.cpp`, `const`, constructeurs/destructeur | [[CM2-classe.pdf]] |
| 3 | [[CM3-operateurs]] | surcharge d'opérateurs, `operator=`, flux, **règle de 3/5**, héritage, `friend` | [[CM3-operateurs.pdf]] |
| 4 | [[CM4-acvl-analyse]] | ACOL — analyse : cas d'utilisation, séquence, états-transitions, classes d'analyse | [[CM4-acvl-analyse.pdf]] |
| 5 | [[CM5-acvl-conception]] | 4+1 vues, couplage/cohésion, couches, MVC, principes GRASP | [[CM5-acvl-conception.pdf]] |
| 6 | [[CM6-acvl-patrons]] | Singleton, Factory, Abstract Factory, Composite, Decorator, Observer, Strategy, Command | [[CM6-acvl-patrons.pdf]] |
| 7 | [[CM7-templates]] | templates de fonctions et de classes, métaprogrammation, traits, policies | [[CM7-templates.pdf]] |
| 8 | [[CM8-gestion-ressources]] | RAII, sémantique de copie et de **déplacement**, tableau de décision règle des 5 | [[CM8-gestion-ressources.pdf]] |

## TP

| Dossier | Sujet | CM correspondant |
|---|---|---|
| `TP/TP1-introduction` | prise en main, chaîne de compilation | [[CM1-introduction]] |
| `TP/TP2-particules` | première classe `Particule` | [[CM2-classe]] |
| `TP/TP3-operateurs` | surcharge d'opérateurs (infra `Lab3-Infra`) | [[CM3-operateurs]] |
| `TP/TP4-decoupage-espace` | découpage de l'espace | [[CM5-acvl-conception]] |
| `TP/TP5-test-visualisation` | tests et sortie VTU | [[CM5-acvl-conception]] |
| `TP/TP6-raffinement-modele` | raffinement du modèle | [[CM6-acvl-patrons]], [[CM7-templates]] |
| `TP/consignes` | instructions de rendu, critères d'évaluation | — |

Les consignes transverses (Doxygen, uncrustify, gardes d'en-tête, valgrind, cas tests externes) sont dans `README.md` et rappelées en [[CM1-introduction#Conventions de rendu (valables toute l'année)]].

## Les fils qui traversent le cours

| Fil | Où il apparaît |
|---|---|
| **gestion de ressources** | `new`/`delete` ([[CM2-classe]]) → règle de 3/5 ([[CM3-operateurs]]) → RAII et move ([[CM8-gestion-ressources]]) |
| **polymorphisme** | dynamique via `virtual` ([[CM3-operateurs]], [[CM6-acvl-patrons]]) → statique via templates et CRTP ([[CM7-templates]]) |
| **éviter les temporaires** | classe `Combinaison` ([[CM3-operateurs]]) → expression templates ([[CM7-templates]]) → move semantics ([[CM8-gestion-ressources]]) |
| **découplage** | couplage faible ([[CM5-acvl-conception]]) → Strategy/Observer ([[CM6-acvl-patrons]]) → policies ([[CM7-templates]]) |
| **projet fil rouge** | particules ([[CM1-introduction]]) puis triangulation de nuages de points ([[CM4-acvl-analyse]]) |

## Examen

`Exams/exam-cppma-2024.pdf` — sujet 2024 donné comme examen type.
Évaluation : TP final + épreuve écrite.

## État de la révision

| Notion | Compris | Sais faire un exo | À revoir |
| --- | --- | --- | --- |
| Chaîne d'outils (cmake, gdb, valgrind) | | | |
| Pointeurs / références / `const` | | | |
| Surcharge d'opérateurs | | | |
| Règle de 3 / de 5 | | | |
| Héritage et polymorphisme | | | |
| UML d'analyse | | | |
| Couplage, cohésion, MVC | | | |
| Design patterns | | | |
| Templates et spécialisation | | | |
| Traits et policies | | | |
| RAII | | | |
| Move semantics | | | |

## Liens

Racine du vault : [[Accueil]] · Détail des ressources et liens externes : `README.md`
