---
title: "CM4 — ACOL : phase d'analyse (UML)"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 4
pdf: "[[CM4-acvl-analyse.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - genie-logiciel/analyse
  - genie-logiciel/uml
---

# CM4 — ACOL : phase d'analyse (UML)

> [!abstract] Changement de perspective
> Les cours 1 à 3 parlaient **syntaxe** : classes, opérateurs, code. À partir d'ici on recule d'un pas : **analyse des besoins, conception avant codage, diagrammes UML, communication**.
> La thèse du cours : *un bon logiciel commence par une bonne conception, pas par du code.*

## Pourquoi : le constat

| Statistiques citées | Causes d'échec |
|---|---|
| 30 % des projets abandonnés | 1. besoins mal compris — **30 %** |
| 50 % dépassent budget et délais | 2. architecture inadaptée — 25 % |
| 70 % ne respectent pas le cahier des charges | 3. code non maintenable — 20 % |
| correction de bugs : 40–80 % du budget | 4. communication défaillante — 15 % |
| maintenance : 60–90 % du coût total | 5. autres — 10 % |

> [!important] Le chiffre à retenir
> **1/3 des problèmes viennent de besoins mal exprimés ou mal compris.**

Le scénario d'échec type, semaine par semaine : « je veux un système de gestion » (S1) → on code une base de données (S2) → « il me fallait aussi des statistiques » (S4) → refonte (S6) → « et plusieurs utilisateurs » (S8) → architecture incompatible (S10) → abandon (S16).
**Diagnostic : on a codé avant de comprendre et de concevoir.**

## ACOL — Analyse et Conception Objet de Logiciels

| **ANALYSE** — « QUOI faire ? » | **CONCEPTION** — « COMMENT le faire ? » | **IMPLÉMENTATION** — « Réaliser » |
|---|---|---|
| comprendre les besoins | définir l'architecture | écrire le code |
| identifier les acteurs | choisir les patterns | tests unitaires |
| définir les fonctionnalités | concevoir les classes | intégration |
| créer un glossaire | définir les interfaces | documentation |
| lever les ambiguïtés | optimiser la structure | déploiement |

**Ce cours ne traite que de l'ANALYSE.** La conception est en [[CM5-acvl-conception]], les patterns en [[CM6-acvl-patrons]].

## UML

Langage de modélisation **standard**, visuel, compréhensible par les clients comme par les développeurs.

| Diagrammes **statiques** (structure) | Diagrammes **dynamiques** (comportement) |
|---|---|
| classes | cas d'utilisation |
| objets | séquence |
| composants | états-transitions |
| | activités |

Bénéfices : communication claire, documentation vivante, détection précoce d'erreurs, support pour l'implémentation.

## Objectifs de la phase d'analyse

| Comprendre | Clarifier | Produire | Valider |
|---|---|---|---|
| besoins du client | lever les ambiguïtés | cahier des charges précis | avec le client |
| domaine d'application | définir les termes métier | **glossaire** | avec les utilisateurs |
| environnement du système | identifier les limites du système | diagrammes de cas d'utilisation et de séquence | avec l'équipe technique |
| contraintes | prioriser | ébauche du modèle objet | |

### Le langage naturel est ambigu

> « Le système doit permettre de **gérer** les livres. Les **utilisateurs** peuvent **emprunter** des ouvrages. Il faut aussi gérer les **retards**. »

Chaque mot en gras est une question ouverte. Après analyse :

- **Gérer** = ajouter, supprimer, modifier, rechercher.
- **Utilisateurs** = étudiants (3 livres max) **et** enseignants (5 livres max).
- **Durée** = 2 semaines (étudiants), 4 semaines (enseignants).
- **Retards** = 0,50 €/jour pour tous.

→ glossaire créé, ambiguïtés levées.

### Fonctionnel vs non-fonctionnel

| Besoins **fonctionnels** — ce que le système fait | Besoins **non-fonctionnels** — comment il le fait |
|---|---|
| emprunter un livre | performance (< 2 s) |
| rechercher un document | fiabilité (99,9 %) |
| calculer une pénalité | sécurité (authentification) |
| | utilisabilité (ergonomie) |

> [!warning] Piège classique
> Se concentrer sur le fonctionnel et négliger le non-fonctionnel — c'est pourtant lui qui dicte l'architecture (et en calcul scientifique, la performance **est** un besoin).

## Diagramme de cas d'utilisation — « qui fait quoi ? »

> [!definition] Acteur
> Quelqu'un ou quelque chose qui interagit avec le système et lui est **externe** : une personne (Étudiant, Bibliothécaire), un système externe (base de données), un matériel (scanner de code-barres).
> **Principal** = utilise les fonctionnalités principales · **Secondaire** = administration, maintenance.

> [!definition] Cas d'utilisation
> Une fonctionnalité **du point de vue de l'acteur**, avec une **valeur métier**, qui peut réussir ou échouer.
> Se décrit par : nom (**verbe à l'infinitif**), description textuelle, acteur(s), **pré-conditions**, **post-conditions**.

### Exemple fil rouge — bibliothèque universitaire

| Acteurs principaux | Acteurs secondaires | Systèmes externes |
|---|---|---|
| **Étudiant** — emprunte, consulte, réserve | **Bibliothécaire** — catalogue, emprunts/retours, paramétrage | **Système universitaire** — authentification, données étudiants |
| **Enseignant** — mêmes droits, limites différentes, suggère des acquisitions | **Administrateur** — utilisateurs, statistiques, sauvegarde | **Fournisseurs** — catalogues, commandes |

### Fiche d'un cas d'utilisation

**Emprunter un document**

| | |
|---|---|
| Acteur principal | Étudiant / Enseignant |
| Acteur secondaire | Système universitaire |
| Objectif | obtenir un document pour une période déterminée |

**Pré-conditions** — l'utilisateur est authentifié · n'a pas dépassé son quota · le document est disponible · pas de retard > 30 jours.

**Scénario nominal**

1. L'utilisateur présente sa carte
2. Le système vérifie l'identité
3. Le système vérifie le profil
4. L'utilisateur scanne le code-barres du document ; le système vérifie la disponibilité
5. Le système enregistre l'emprunt
6. Le système affiche la date de retour
7. Le système imprime un reçu

**Variantes et exceptions** — numérotées par **lettres** sur le pas concerné :

- 3a. retards → bloquer  ·  3b. quota atteint → refuser
- 4a. indisponible → proposer une réservation  ·  4b. non empruntable → refuser

**Post-conditions** — l'emprunt est enregistré · le document est marqué « emprunté » · le quota est décrémenté.

> [!tip] Pourquoi cette structure numérotée
> Clair et séquentiel, **facile à tester** (chaque variante = un cas de test), et sert de base directe aux diagrammes de séquence.

### `<<include>>` et `<<extend>>`

| `<<include>>` — inclusion **obligatoire** | `<<extend>>` — extension **optionnelle** |
|---|---|
| Emprunter → Authentifier utilisateur | Emprunter → Réserver si indisponible |
| Emprunter → Vérifier disponibilité | Emprunter → Suggérer documents similaires |
| Emprunter → Enregistrer transaction | |
| *chaque emprunt passe par ces étapes* | *ces fonctionnalités sont optionnelles* |

## Diagramme de séquence — « quand et dans quel ordre ? »

| Élément | Notation |
|---|---|
| acteur ou objet | rectangle en haut |
| ligne de vie | ligne verticale pointillée |
| appel synchrone | flèche pleine → |
| retour | flèche pointillée ← |
| activation (traitement en cours) | boîte sur la ligne de vie |

Sert à : documenter un scénario précis, valider la logique avec le client, **identifier les services nécessaires**.

```mermaid
sequenceDiagram
    actor U as Utilisateur
    participant B as Bibliothécaire
    participant S as Système
    U->>B: présente carte + document
    B->>S: scanner carte
    S->>S: vérifier utilisateur (identité, quota)
    S-->>B: profil OK
    B->>S: scanner document
    S->>S: vérifier disponibilité
    S-->>B: disponible
    S->>S: enregistrer l'emprunt
    S-->>B: date de retour : 14 j
    B-->>U: remet document + reçu
```

Points clés du cours sur cet exemple : **vérifications en cascade**, base de données **cachée** dans « Système » (niveau métier), durée 14 jours pour un étudiant.

### Fragments — les structures de contrôle

| Fragment | Sens |
|---|---|
| `alt` / `else` | **alternative** entre branches conditionnelles ; `else` = branche par défaut |
| `opt` | bloc **optionnel** (une seule condition) |
| `loop` | **boucle** (« pour chaque document… ») |
| `par` / `and` | actions **parallèles** (mise à jour BD **et** envoi d'email) |

Scénario alternatif « quota dépassé » : branche `[Quota OK]` → suite normale ; branche `[Quota atteint]` → message d'erreur, consultation des emprunts en cours, information sur la prochaine date de retour, refus.

## Diagramme états-transitions — « quels états possibles ? »

> [!definition]
> Modélise le **cycle de vie d'un objet** : ses **états** (situations stables), les **transitions**, les **événements** déclencheurs et les **actions** effectuées pendant la transition.

Utile pour : objets à comportement complexe, protocoles de communication, interfaces utilisateur, workflows métier.

```mermaid
stateDiagram-v2
    [*] --> Disponible
    Disponible --> Emprunté: emprunter
    Disponible --> Réservé: réserver
    Réservé --> Emprunté: emprunter
    Emprunté --> Disponible: retourner
    Emprunté --> EnRetard: délai dépassé
    EnRetard --> Disponible: retourner + pénalité
```

**États composites** — un emprunt est `EnCours`, qui *contient* `Normal` et `EnRetard`, puis passe à `Terminé`.
Actions automatiques associées : email de rappel à J-3, passage en `EnRetard` à J, calcul de pénalité quotidien, blocage du compte au-delà de 30 jours.

## Diagramme de classes d'analyse — « quels concepts métier ? »

> [!important] C'est un modèle **conceptuel**, pas technique
> Pas encore de code. Pas (ou très peu) de méthodes. Terminologie du **domaine métier**.

### La technique d'identification

1. **Analyser le texte** du cahier des charges :
   - **noms** → classes candidates
   - **adjectifs** → attributs
   - **verbes** → relations ou opérations
2. **Filtrer** : éliminer les synonymes, regrouper les concepts similaires, ne garder que ce qui a un rôle métier.

### Exemple — bibliothèque

| Personnes | Documents | Gestion |
|---|---|---|
| Utilisateur → Étudiant, Enseignant | Document *(abstrait)* → Livre, Revue, Thèse, DVD | Emprunt |
| Bibliothécaire | Exemplaire | Réservation |
| Auteur | | Pénalité, Catalogue |

Justifications : `Utilisateur` a des attributs métier (quota, retards) ; `Document` est l'objet central ; **`Exemplaire`** parce qu'un même livre a plusieurs copies physiques ; `Emprunt` est une transaction avec un cycle de vie ; `Pénalité` porte une règle métier.

### Relations

| Relation | Symbole | Sens | Exemple |
|---|---|---|---|
| Association | ligne | relation simple | Utilisateur — Emprunt |
| **Agrégation** | ◇ | « a un », existence **indépendante** | Bibliothèque ◇— Document |
| **Composition** | ◆ | « est composé de », existence **dépendante** | Document ◆— Page |
| Héritage | △ | « est un » (spécialisation) | Livre → Document |

**Multiplicités** : `1` · `0..1` · `*` ou `0..*` · `1..*` · `n..m`

```mermaid
classDiagram
    class Utilisateur { -numéro
                        -nom, prénom
                        -quotaMax }
    class Document { -ISBN
                     -titre
                     -auteur }
    class Exemplaire { -codeBarres
                       -état }
    class Emprunt { -dateEmprunt
                    -dateRetour
                    -état }
    Utilisateur <|-- Étudiant
    Utilisateur <|-- Enseignant
    Document <|-- Livre
    Document <|-- Revue
    Document "1" o-- "1..*" Exemplaire
    Utilisateur "1" -- "0..*" Emprunt
    Emprunt "*" -- "1" Exemplaire
```

Lecture : un utilisateur a 0 ou plusieurs emprunts · un emprunt porte sur exactement 1 exemplaire · un document a au moins 1 exemplaire.

> [!note] Les contraintes métier se documentent à part
> Étudiant : max 3 emprunts · Enseignant : max 5 · exemplaire abîmé non empruntable · retard > 30 j → compte bloqué. Le diagramme ne les porte pas.

### Attribut ou classe ?

| **Attribut** si… | **Classe** si… |
|---|---|
| type primitif (`int`, `string`, date) | valeur composite |
| valeur simple | opérations associées |
| pas d'opération associée | utilisée par plusieurs classes |
| | a un cycle de vie propre |

Cas d'école : `adresse` — `string` ou classe `Adresse { rue, ville, codePostal }` ? Dès qu'on veut chercher par ville, c'est une classe.

### Erreurs courantes

> [!warning] Trois pièges
> - **Classes trop techniques** — `BaseDeDonnées`, `Connexion`, `Controller`, `Manager` : ce sont des choix d'**implémentation**, pas des concepts métier.
> - **Classes redondantes** — `Livre` *et* `Ouvrage`, `Client` *et* `Utilisateur` : choisir un terme, c'est le rôle du glossaire.
> - **Attribut qui devrait être une classe** — `Livre { auteur: string }` empêche de gérer plusieurs livres du même auteur.
>
> **Bon équilibre : 5–15 classes pour un petit système.** Ni trop granulaire, ni trop gros ; penser « domaine métier ».

## Application : triangulation de nuages de points

Le projet fil rouge du reste du cours, analysé avec les mêmes outils.

**Contexte** : scanner 3D → fichier de points → logiciel qui reconstruit la surface → utilisateur scientifique qui visualise/exporte.

| Acteurs principaux | Acteurs secondaires |
|---|---|
| **Utilisateur scientifique** (chercheur vision 3D, ingénieur rétro-ingénierie, étudiant) — charger des données, lancer la reconstruction, ajuster les paramètres, visualiser, exporter | **Système de fichiers** (fournit les `.pts`, stocke les résultats) · **Développeur/mainteneur** (configure, optimise, débogue) · **Visualiseur 3D** |

**Cas d'utilisation** : charger un nuage `.pts` → calculer la triangulation (avec configuration) → visualiser le résultat 3D → exporter le maillage `.obj`.

**Scénario** : chargement → prévisualisation du nuage → configuration $(\alpha, \sigma, \lambda)$ → calcul (avec **progression affichée**, il peut être long) → visualisation → évaluation par statistiques de qualité → `alt` : qualité OK → export `.obj` ; qualité insuffisante → réajustement des paramètres (**boucle itérative**).

**Classes du domaine**

```
NuageDePoints 1 ──── * Point3D          Maillage 1 ──── * Triangle
- source                - x, y, z        - nbTriangles      - sommets[3]
- nbPoints                               - qualité          - normale
- bornes
                        Paramètres
                        - alpha, sigma, lambda
                        - nbPointsVue
```

> [!important] Le point le plus important du cours
> Le modèle d'**analyse** contient `NuageDePoints` (entrée), `Maillage` (sortie), `Paramètres` (configuration) — **pas** `Delaunay`, `Graphe` ou `Simplexe`. Ce sont des **algorithmes**, ils appartiennent à la phase de conception ([[CM5-acvl-conception]]).
> Ce qui reste volontairement flou après l'analyse : comment calculer Delaunay, quelle structure de données, quel algorithme de flot max.

## Méthodologie en 4 étapes

| 1. COMPRENDRE *(1-2 j)* | 2. CAS D'UTILISATION *(2-3 j)* | 3. MODÉLISER *(2-3 j)* | 4. VALIDER *(1 j)* |
|---|---|---|---|
| lire le CDC | identifier les acteurs | classes métier | présenter au client |
| rencontrer le client | lister les cas d'usage | relations | corriger |
| créer le glossaire | décrire les scénarios | diagrammes | finaliser |

≈ 1 semaine pour un projet de taille moyenne.

## Bonnes pratiques

| ✅ À faire | ❌ À éviter |
|---|---|
| impliquer le client régulièrement | coder avant d'analyser |
| utiliser le vocabulaire **métier** | employer du jargon technique en analyse |
| rester simple et clair | faire des diagrammes trop complexes |
| **itérer** : analyser → valider → corriger | modéliser l'implémentation |
| documenter les décisions | ignorer les retours client |
| créer un glossaire | oublier les exceptions |
| penser aux cas d'erreur | supposer que « c'est évident » |

## Exercice donné

**Système de réservation de salles.** Les enseignants réservent des salles ; les étudiants consultent les disponibilités ; l'administratif gère salles et équipements ; certaines salles ont des équipements spécifiques ; les réservations doivent éviter les conflits horaires.

1. Identifier les acteurs.
2. Lister 5 cas d'utilisation principaux.
3. Dessiner un diagramme de séquence pour « Réserver une salle ».
4. Identifier les classes principales du domaine.

## Checkpoint

| Je sais… | ✔ |
|---|---|
| distinguer analyse (QUOI) et conception (COMMENT) | |
| rédiger une fiche de cas d'utilisation complète | |
| utiliser `<<include>>` vs `<<extend>>` | |
| lire et écrire un diagramme de séquence avec `alt`/`loop` | |
| extraire des classes d'un texte (noms/adjectifs/verbes) | |
| distinguer agrégation ◇ et composition ◆ | |
| dire pourquoi `Manager` n'est pas une classe d'analyse | |

## Liens

← [[CM3-operateurs]] · Suite → [[CM5-acvl-conception]] (architecture, SOLID) puis [[CM6-acvl-patrons]] · Vue d'ensemble : [[CPPMA — MOC]]
