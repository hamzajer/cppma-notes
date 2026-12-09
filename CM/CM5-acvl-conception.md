---
title: "CM5 — ACOL : conception objet (architecture, GRASP)"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 5
pdf: "[[CM5-acvl-conception.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - genie-logiciel/conception
  - genie-logiciel/architecture
  - genie-logiciel/uml
---

# CM5 — ACOL : conception objet

> [!abstract] Le fil du cours
> L'analyse ([[CM4-acvl-analyse]]) a répondu à « QUOI ». Ici on répond à « **COMMENT** » : décrire l'architecture (4+1 vues), la structurer (couches, MVC), la juger (**couplage faible, cohésion forte, protection des variations**), puis répartir les responsabilités entre classes (**Expert, Créateur, Contrôleur**). Le résultat est un diagramme de classes **traduisible en code**.

## Qu'est-ce qu'une architecture logicielle

> [!definition]
> La **structure générale** du système : ses constituants de haut niveau et leurs interactions.
> Analogie : les plans d'un bâtiment — structure porteuse et organisation des espaces, indépendantes de la décoration.

Objectifs : organiser le code, faciliter la maintenance, permettre l'évolution, **répartir les responsabilités**.
Niveau d'abstraction : au-dessus du code — vue globale, décisions structurelles, contraintes et choix techniques.

## Le modèle 4+1 vues de Kruchten

> [!important] Idée clé
> Différentes **parties prenantes** ont besoin de vues différentes du système. Aucune vue unique ne suffit.

```
                 Vue des Cas d'Utilisation
                        (Scénarios)
                             ↓
   Vue Logique  ←──────────────────────→  Vue des Processus
 (classes, objets)                        (threads, synchro)
        ↓                                         ↓
        └────────→  Vue de Réalisation  ←─────────┘
                    (fichiers, libs)
                             ↓
                   Vue de Déploiement
                    (matériel, réseau)
```

| Vue | Contenu | Diagramme UML | Question |
|---|---|---|---|
| **Cas d'utilisation** | scénarios — le « +1 » qui relie les autres | cas d'utilisation | que fait le système ? |
| **Logique** | sous-systèmes, couches, **paquetages**, classes, interfaces | classes, paquetages | comment les fonctionnalités s'organisent ? |
| **Processus** | processus, **threads**, synchronisation (mutex, sémaphores), communication (queues, pipes) | activité | que se passe-t-il en concurrence ? |
| **Réalisation** | fichiers `.cpp`/`.h`, exécutables, bibliothèques `.so`/`.dll`, doc, build | composants | comment c'est rangé sur le disque ? |
| **Déploiement** | serveurs, machines, liens réseau, bases | déploiement | où ça tourne ? |

**Vue de réalisation** — la structure de projet type :

```
projet/
├── src/
│   ├── core/
│   ├── utils/
│   └── main.cpp
├── include/*.h
├── lib/  build/  docs/
└── CMakeLists.txt
```
Gérée avec Git (versions), CMake (build), et une politique de dépendances.

**Vue des processus** — problématiques : **deadlocks**, **race conditions**, performance.
**Vue de déploiement** — concerne performances, tolérance aux pannes, scalabilité, sécurité réseau.

## Les trois principes fondamentaux

> [!important] La question centrale de tout le cours
> **Comment découper le système en modules cohérents et faiblement couplés ?**

### 1. Couplage faible — degré de dépendance entre paquetages

| Couplage **fort** | Couplage **faible** |
|---|---|
| modifications en cascade | indépendance |
| difficile à comprendre isolément | modifications locales |
| difficile à réutiliser | facile à tester |
| sensible aux changements | |

```
✗  PackageA ←→ PackageB        ✓  PackageA ──→ Interface
     ↕            ↕                                ↑
   PackageC ←→ PackageD           PackageB ────────┘
   « tout dépend de tout »        dépendance via interface
```

### 2. Cohésion forte — cohérence des services d'un paquetage

| Cohésion **faible** | Cohésion **forte** |
|---|---|
| fourre-tout | services liés |
| responsabilités floues | objectif clair |
| | facile à comprendre, réutiliser, maintenir |

Contre-exemple cité : `java.util` — collections, événements, date/heure, internationalisation, `StringTokenizer`, `Random`, `BitSet`… sans lien entre eux.
Exemple positif : `PackageGeometrie` = Point, Vecteur, Triangle, Polygone, calculs géométriques. **Tout est lié à la géométrie.**

### 3. Protection des variations — stabiliser ce qui est central

> [!note] Le principe
> Un paquetage **utilisé par beaucoup** doit être **stable**. Un paquetage peu utilisé peut varier.

| Stabiliser rapidement | Laisser varier |
|---|---|
| interfaces publiques | implémentations internes |
| paquetages de base | paquetages périphériques |
| APIs centrales | plugins |

Exemple : la **STL** est très stable ; les classes métier peuvent évoluer.

**Ce que tout ça achète** : *modularité* (développement parallèle, tests unitaires faciles), *évolutivité* (ajouter sans tout casser), *isolation* (limiter la propagation des erreurs, interfaces stables, réutilisation).

## Architecture en couches

> [!definition]
> Le logiciel est organisé en **couches ordonnées**, chacune un ensemble cohérent de classes avec une interface claire. **La couche N n'accède qu'aux couches N-1, N-2…** — le flux de dépendances est **descendant**.
> Variante **couches étanches** : N n'accède **qu'à** N-1. Isolation stricte.

```
┌──────────────────────┐
│ Couche Haute         │  ← Présentation (utilisateur)
├──────────────────────┤
│ Couche Métier        │  ← Domaine (logique)
├──────────────────────┤
│ Couche Basse         │  ← Infrastructure (technique)
└──────────────────────┘
```

**Trois exemples du cours**

| IHM | Base de données | Avionique (Thales) |
|---|---|---|
| Interface Graphique (Qt, GTK, Web) | Présentation (API REST) | Visualisation (cockpit) |
| Application (médiation, contrôleurs) | Application (endpoints) | Application (spécifique à l'avion) |
| Domaine A / Domaine B (métier) | Domaine (classes métier) | Métiers (briques réutilisables : navigation, radar) |
| Infrastructure (fichiers, réseau, BD, logging) | Couche BD (ORM, DAO, PostgreSQL) | Services (filtres, calculs, utilitaires) |

**Avantages**

1. **Maintenance** — modifier une couche n'impacte pas les inférieures ; si l'interface est stable, pas d'impact sur les supérieures.
2. **Réutilisation** — couches domaine communes à plusieurs applications.
3. **Portabilité** — les dépendances OS sont dans les couches basses ; porter = réécrire ces couches.
4. **Tests** — tests par couche, **mocks** pour les couches inférieures, intégration progressive.

> [!warning] Inconvénient
> Trop de couches **étanches** = surcoût d'appels. En calcul scientifique, ce n'est pas anodin.

## Architecture MVC

Introduit dans Smalltalk (1980). Sépare trois responsabilités :

| | Rôle |
|---|---|
| **Modèle** | données et logique métier, règles de gestion — **indépendant** de la Vue et du Contrôleur ; notifie ses changements d'état |
| **Vue** | affichage ; **observe** le Modèle et se met à jour automatiquement |
| **Contrôleur** | traduit les actions utilisateur en commandes sur le Modèle |

**Flux** : utilisateur → Contrôleur (clics, saisies) → Modèle (actions) → Vue (notifications de changement) → utilisateur (mise à jour de l'affichage).

> [!tip] MVC repose sur le patron Observer
> La Vue s'abonne au Modèle ; la mise à jour est automatique. Détaillé en [[CM6-acvl-patrons]].

```cpp
class Catalogue {                              // MODÈLE
    std::vector<Document*> documents;
    std::vector<Observer*> vues;
public:
    void ajouter(Document* doc) {
        documents.push_back(doc);
        notifierVues();                        // notifie le changement d'état
    }
    std::vector<Document*> rechercher(std::string titre);
    void notifierVues() { for (auto v : vues) v->update(); }
};

class VueCatalogue : public Observer {         // VUE
    Catalogue* catalogue;
    void update() override { afficherListe(catalogue->getDocuments()); }
};

class ControleurBiblio {                       // CONTRÔLEUR
    Catalogue* catalogue;
    void onAjouter(Document* d)    { catalogue->ajouter(d); }
    void onRecherche(std::string t){ vue->afficher(catalogue->rechercher(t)); }
};
```

**Ce que ça apporte** : plusieurs vues du même modèle synchronisées automatiquement (liste + statistiques) · modèle indépendant de l'IHM donc portable et réutilisable · **tests facilités** (modèle testable sans IHM, vues mockées, contrôleurs isolés).

**Variante web / 3-tiers** : Vue (frontend) ↔ Contrôleur (backend) ↔ Modèle (BD). Pas d'accès direct Vue ↔ Modèle. En REST : contrôleur = endpoints, modèle = ORM + BD, vue = SPA.

## Conception détaillée : affecter les responsabilités

Le diagramme de classes de **conception** dérive de celui d'analyse mais s'en écarte : ajout de classes **techniques**, d'attributs et méthodes, modification voire suppression d'associations.

**Deux types de responsabilités**

| Connaissances | Comportements |
|---|---|
| données encapsulées | réaliser une action |
| objets connexes | créer des objets |
| éléments calculables | coordonner des activités |

### Principe de l'**Expert**

> [!important]
> **La tâche est effectuée par l'objet qui détient l'information nécessaire.**

```cpp
// Qui calcule les pénalités ? Celui qui a la date.
class Emprunt {
    Date dateRetourPrevue;
public:
    double calculerPenalite() {                     // ← ici, pas dans Utilisateur,
        int jours = Date::now() - dateRetourPrevue; //   pas dans une classe utilitaire
        return std::max(0, jours) * 0.50;
    }
};
```
Bénéfices : encapsulation respectée, couplage faible, code intuitif.

### Principe du **Créateur**

> [!important]
> **B crée A** si B *contient* A, *agrège* A, ou *détient les informations* nécessaires pour créer A.

```cpp
class Utilisateur {
    std::vector<Emprunt*> emprunts;              // contient les emprunts
public:
    void emprunter(Exemplaire* ex) {             // et a l'info pour en créer un
        if (quotaAtteint()) throw QuotaException();
        Date retour = Date::now() + 14;
        emprunts.push_back(new Emprunt(this, ex, retour));
    }
};
```

### Principe du **Contrôleur**

> [!important]
> Les **événements externes** sont routés vers des classes de **contrôle**, pas traités dans la Vue.
> Deux formes : **contrôleur façade** (point d'entrée unique du système) ou **contrôleur de cas d'usage** (un par fonctionnalité).

```cpp
class BoutonSauvegarder {           // VUE : ne fait que déléguer
    void onClick() { controleur.sauvegarder(); }
};

class AppControleur {               // CONTRÔLEUR : la logique est ici
    Document* doc;
    void sauvegarder() {
        if (doc->estValide()) { doc->sauvegarder(); vue->message("OK"); }
    }
};
```

### Couplage faible et cohésion forte, au niveau des classes

```cpp
// ✗ couplage fort : dépend d'implémentations concrètes
class Service { MySQLDatabase* db; FileLogger* log; EmailSender* email; /* +10 */ };

// ✓ couplage faible : dépend d'ABSTRACTIONS
class Service { Database* db; Logger* log; Notifier* notif; };
```

```cpp
// ✗ cohésion faible : fourre-tout
class Utilitaires { void envoyerEmail(); void racineCarree(); void triRapide(); };

// ✓ cohésion forte : un objectif clair
class EmailService { void envoyer(); void valider(); void formater(); };
```

> [!note] Une classe = un objectif clair
> C'est, en avance, le *Single Responsibility Principle* de SOLID.

## Du diagramme d'analyse au diagramme de conception

| Analyse | Conception |
|---|---|
| `Commande` — date, total | `Commande`<br>`- date: Date`<br>`- lignes: vector<Ligne*>`<br>`- client: Client*`<br>`+ ajouterLigne(Produit*, int): void`<br>`+ calculerTotal(): double`<br>`+ valider(): bool`<br>`- verifierStock(): bool` |

Ce qui change : **types précis**, **signatures complètes**, **visibilité** (`+` public, `-` privé, `#` protégé), multiplicités exactes, navigation, dépendances, et l'apparition de classes techniques (`ControleurBiblio`, `VueCatalogue : Observer`, `vector<Document*>`).

### Cas complet : gestion de bibliothèque

**Composants** : Catalogue (livres, revues, thèses) · Utilisateurs (étudiants quota 3, enseignants quota 5) · Emprunts (dates, pénalités) · Interface Qt à vues multiples.
**Fonctionnalités** : recherche (titre, auteur, ISBN) · emprunt/retour · pénalités automatiques 0,50 €/jour · statistiques et historique · gestion du catalogue.
**Contraintes** : PostgreSQL · synchronisation temps réel entre vues · **architecture MVC**.

```mermaid
classDiagram
    class Catalogue { -documents: vector
                      +ajouter(Document*)
                      +rechercher(string) }
    class Utilisateur { -emprunts: vector
                        -quotaMax
                        +emprunter()
                        +calculerPenalites() }
    class Document { #titre, auteur
                     +getInfo() }
    class Emprunt { -utilisateur
                    -exemplaire
                    -dates
                    +calculerPenalite() }
    Catalogue "1" o-- "1..*" Document
    Document <|-- Livre
    Document <|-- Revue
    Utilisateur <|-- Étudiant
    Utilisateur <|-- Enseignant
    Utilisateur "1" --> "*" Emprunt
```

## Checkpoint

| Je sais… | ✔ |
|---|---|
| citer les 4+1 vues et dire à qui chacune sert | |
| expliquer couplage faible / cohésion forte sur un exemple | |
| justifier la protection des variations | |
| dessiner une architecture en couches et dire son inconvénient | |
| répartir Modèle / Vue / Contrôleur sans me tromper | |
| appliquer Expert et Créateur pour placer une méthode | |
| dire ce qui change entre classe d'analyse et classe de conception | |

## Liens

← [[CM4-acvl-analyse]] · Suite → [[CM6-acvl-patrons]] (patrons créationnels, structurels, comportementaux) · Le MVC s'appuie sur Observer · Vue d'ensemble : [[CPPMA — MOC]]
