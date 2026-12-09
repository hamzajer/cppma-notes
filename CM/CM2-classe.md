---
title: "CM2 — Classes et encapsulation"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 2
pdf: "[[CM2-classe.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - cpp/classes
  - cpp/pointeurs
  - cpp/const
---

# CM2 — Classes et encapsulation

> [!abstract] Le fil du cours
> Trois blocs : **pointeurs vs références**, la **classe** comme type utilisateur (encapsulation, `.hpp`/`.cpp`, `const`), et le couple **constructeur/destructeur**. Tout ce qui ressemble à de la gestion manuelle de mémoire ici sera remplacé par du RAII en [[CM8-gestion-ressources]] — mais il faut d'abord voir le problème pour comprendre la solution.

## Les quatre piliers objet, version C++

C++ est **multi-paradigme** : procédural, objet, événementiel, générique. On peut n'en utiliser qu'un — souvent au détriment de la maintenabilité.

| Pilier | En C++ |
|---|---|
| **Encapsulation** | `public` / `private` / `protected` |
| **Abstraction** | classe de base avec méthode virtuelle pure (`= 0`) |
| **Héritage** | `class Voiture : public Vehicule` → extensibilité, réutilisabilité |
| **Polymorphisme** | **compilation** : surcharge de fonctions et d'opérateurs · **exécution** : fonctions virtuelles |

> [!important] Spécificité C++
> **L'encapsulation est une possibilité, jamais une obligation.** Rien ne force à mettre les données en `private` — c'est une discipline de conception, pas une contrainte du langage.

```cpp
class Forme { virtual double aire() = 0; };            // abstraction
class Cercle : public Forme { double aire() override; };
class Carre  : public Forme { double aire() override; };
```

Le détail de l'héritage et du polymorphisme arrive en [[CM3-operateurs]].

## Pointeurs

> [!definition]
> Un **pointeur** est une variable contenant l'**adresse** d'une autre variable d'un type donné.

```cpp
int valeur = 42;
int* ptr = &valeur;          // & : adresse de
std::cout << ptr;            // l'adresse
std::cout << *ptr;           // * : déréférencement → 42
```

Ce que fait le compilateur : il sait que l'objet est un pointeur, ne lui alloue **pas** de mémoire pour l'objet pointé, et connaît la taille du bloc pointé (d'où l'obligation de typer).

> [!warning] Piège n°1
> **Un pointeur n'est pas initialisé par défaut.** Son contenu est ce qui traînait à cette adresse mémoire ; il peut pointer sur une zone système. Toujours initialiser (`nullptr` au minimum).

### À quoi ça sert

- **Éviter les copies** de données volumineuses lors du passage d'argument.
- **Tableaux dynamiques** — taille connue à l'exécution, ajout d'éléments en cours de route.
- **Structures chaînées** — listes, arbres, graphes :

```cpp
struct Node {
    int data;
    Node* next;              // pointeur vers le nœud suivant
};
```

### Passage par valeur vs par pointeur

```cpp
void increment(int n)  { n = n + 1; }      // modifie la COPIE
void increment(int* n) { *n = *n + 1; }    // modifie l'ORIGINAL

int x = 5;
increment(x);    // x vaut toujours 5
increment(&x);   // x vaut 6
```

## Références

> [!definition]
> Une **référence** est un **alias** : un autre nom pour le même objet. « Un pointeur déguisé », dit le cours.

```cpp
int i = 2;
int& j = i;        // j EST i
i = 5;             // affiche 5 5
```

### Le tableau à retenir

| | Pointeur `int*` | Référence `int&` |
|---|---|---|
| peut être nul | ✔ | ✘ |
| réassignable | ✔ | ✘ |
| non initialisé possible | ✔ | ✘ (init. obligatoire) |
| syntaxe d'usage | `*p`, `p->m` | comme la variable |

Dans une classe, une référence membre s'initialise **dans la liste d'initialisation** du constructeur — c'est la seule fenêtre possible.

```cpp
void swap(int* a, int* b) { int t = *a; *a = *b; *b = t; }   // swap(&x, &y)
void swap(int& a, int& b) { int t =  a;  a =  b;  b = t; }   // swap(x, y)  ← plus simple
```

### `const` et références

Une référence est une **lvalue** : l'objet pointé est modifiable… sauf si on le verrouille.

```cpp
int x = 5;
int& ref = x;         ref = 10;   // OK, x vaut 10
const int& cref = x;  cref = 10;  // ERREUR de compilation
```

> [!tip] L'idiome le plus utile du cours
> ```cpp
> void afficher(const std::string& message);   // pas de copie + garantie de non-modification
> ```
> Passage par référence constante = efficacité du pointeur + sécurité. À utiliser par défaut pour tout objet non trivial en entrée.

### Retourner une référence

```cpp
class Array {
    int data[10];
public:
    int&       at(int i)       { return data[i]; }   // lecture/écriture : arr.at(0) = 42;
    const int& at(int i) const { return data[i]; }   // lecture seule sur objet const
};
```

> [!danger] Règle d'or
> **Ne jamais retourner une référence sur une variable locale** — elle est détruite à la sortie de la fonction, la référence pointe alors sur une zone invalide. g++ émet un avertissement ; il faut l'écouter.
> ```cpp
> int& dangereuse() { int local = 42; return local; }   // DANGER
> ```
> Retourner une référence sur un **membre** est correct : il vit aussi longtemps que l'objet.

### Le pointeur `this`

Contient l'adresse de l'instance courante.

- N'est **pas** compté dans `sizeof` de l'objet.
- N'est **pas** accessible depuis une fonction membre **statique**.
- N'est **pas** modifiable.

```cpp
class Point {
    int x, y;
public:
    Point& setX(int x) {
        this->x = x;      // distingue le membre du paramètre homonyme
        return *this;     // *this = l'objet, this = le pointeur
    }
    Point& setY(int y) { this->y = y; return *this; }
};

Point p;
p.setX(5).setY(10);       // chaînage
```

Le chaînage via `*this` est la base de la surcharge d'opérateurs ([[CM3-operateurs]]).

### Ce que le C++ moderne ajoute

| Outil | Rôle |
|---|---|
| `nullptr` | remplace `NULL` (typé, sans ambiguïté de surcharge) |
| `std::unique_ptr` | possession **unique** |
| `std::shared_ptr` | possession **partagée** |
| `auto` | inférence de type |
| `&&` / `std::move` | sémantique de **déplacement** |

```cpp
#include <memory>
auto ptr    = std::make_unique<int>(42);
auto shared = std::make_shared<int>(10);

auto  x   = 42;    // int
auto& ref = x;     // int&
auto  p   = &x;    // int*
std::string&& rval = std::move(str);
```

Développé en détail dans [[CM8-gestion-ressources]].

## La classe

> [!definition]
> Une classe est une **structure définie par l'utilisateur** qui encapsule des **données**, des **fonctions** et des **types**.
> Le concepteur doit garantir : auto-consistance, robustesse, généricité.

```cpp
class Vecteur3D {
public:
    double x, y, z;
    void afficher() { std::cout << "(" << x << ", " << y << ", " << z << ")\n"; }
    double norme()  { return std::sqrt(x*x + y*y + z*z); }
};

Vecteur3D v;
Vecteur3D* ptr = &v;
v.x    = 10;    // accès direct    : .
ptr->x = 10;    // accès pointeur  : ->
```

### Allocation

À l'instanciation, l'espace des membres est alloué **automatiquement** ; à la destruction il est libéré automatiquement.

```cpp
class Exemple {
    int entier;          // 4 octets
    double tableau[3];   // 3 × 8 octets
};                       // ≈ 28 octets (plus l'alignement)
```

> [!warning] La faille
> La destruction automatique **ne libère pas** ce qu'un pointeur membre a alloué. `new` → il faut un `delete` explicite, donc un **destructeur**.
> ```cpp
> class Dynamique {
>     int* data;
> public:
>     Dynamique()  { data = new int[100]; }
>     ~Dynamique() { delete[] data; }      // NÉCESSAIRE
> };
> ```

### Visibilité

| Mot-clé | Accessible depuis |
|---|---|
| `public` | partout |
| `private` | la classe seule |
| `protected` | la classe **et** ses classes dérivées |

L'intérêt n'est pas le secret mais l'**invariant** : passer par une méthode permet de valider.

```cpp
class Compte {
    double solde;
public:
    Compte(double initial) : solde(initial) {}
    void deposer(double m) { if (m > 0) solde += m; }
    bool retirer(double m) {
        if (m > 0 && m <= solde) { solde -= m; return true; }
        return false;
    }
};
```

### `struct` ou `class` ?

> [!important] La seule différence technique
> `struct` est **public par défaut**, `class` est **private par défaut**. Tout le reste est une question de convention.

| `struct` si… | `class` si… |
|---|---|
| les attributs évoluent indépendamment | il y a un **invariant** à maintenir |
| pas d'invariant | distinction interface / implémentation |
| type simple de données (POD) | un membre est non public |

```cpp
struct Particule {              // POD : pas d'invariant entre x, vx, masse
    double x, y, z;
    double vx, vy, vz;
    double masse;
};
```

## Structuration du code : `.hpp` / `.cpp`

**`point.hpp` — l'interface, déclarations uniquement**

```cpp
#ifndef POINT_HPP
#define POINT_HPP

class Point {
    int x, y;
public:
    Point(int x, int y);
    void   afficher() const;
    double distance(const Point& p) const;
};

#endif
```

**`point.cpp` — l'implémentation**

```cpp
#include "point.hpp"
#include <iostream>
#include <cmath>

Point::Point(int x, int y) : x(x), y(y) {}

void Point::afficher() const { std::cout << "(" << x << ", " << y << ")"; }

double Point::distance(const Point& p) const {
    int dx = x - p.x, dy = y - p.y;
    return std::sqrt(dx*dx + dy*dy);
}
```

- Les **gardes** `#ifndef/#define/#endif` (ou `#pragma once`) évitent les inclusions multiples.
- Une fonction **définie dans l'en-tête** est un `inline` implicite.
- Gains : compilation séparée, masquage de l'implémentation, temps de compilation réduit, maintenance, travail en équipe.

```
projet/
├── include/point.hpp
├── src/point.cpp
└── main.cpp

g++ -c src/point.cpp -Iinclude
g++ -c main.cpp      -Iinclude
g++ point.o main.o -o programme
```

### Déclarations anticipées (*forward declarations*)

```cpp
class Couleur;             // déclaration anticipée
class NuageDePoints;

class Point {
    NuageDePoints& membre;        // OK — référence
    void colore(Couleur& c);      // OK — référence en paramètre
    // Couleur c;                 // ERREUR — type incomplet
};
```

| Utilité | Règle |
|---|---|
| casser les dépendances circulaires | type **incomplet** : défini plus tard |
| réduire le temps de compilation | utilisable pour **références et pointeurs** |
| limiter les inclusions transitives | **pas** pour un membre par valeur ni pour l'héritage |

Le `#include` complet va alors dans le `.cpp`, là où l'implémentation a besoin de la définition.

## `const`

### Sur les pointeurs — lire de droite à gauche

```cpp
const double* p1;             // pointeur vers un double constant   (l'objet est figé)
double* const p2 = &x;        // pointeur constant vers un double   (le pointeur est figé)
const double* const p3 = &x;  // les deux
```

### Portée fichier

En C++, un objet de portée fichier non déclaré `extern` n'est visible que dans ce fichier :
`const int MAX = 100;` ≡ `static const int MAX = 100;`

### Surcharge sur la constance

`const` fait partie de la signature : deux versions d'une méthode peuvent coexister.

```cpp
class Point {
    int a;
public:
    int getA()       { return 1; }
    int getA() const { return 2; }
    int getB() const { return getA(); }   // dans un contexte const → getA() const → 2
    int getC()       { return getA(); }   // contexte non-const     → getA()       → 1
};

Point p;  const Point cp;
p.getA();    // 1
cp.getA();   // 2  — seule la version const est appelable
```

> [!note] Règle
> Objet **non const** → méthode non-const de préférence. Objet **const** → méthode const **uniquement** (sinon erreur de compilation).

### Qualificateur de référence (`&` / `&&`)

On peut aussi surcharger selon que l'objet est **nommé** (lvalue) ou **temporaire** (rvalue) :

```cpp
struct Point {
    std::string nom;
    Point(std::string n = "anonyme") : nom{n} {}
    void afficher() &  { std::cout << nom << " - Instance normale\n"; }
    void afficher() && { std::cout << nom << " - Temporaire\n"; }
};

p.afficher();          // lvalue → version &
Point{}.afficher();    // rvalue → version &&
```

> [!warning] Contamination
> Dès qu'une surcharge porte un qualificateur de référence, **toutes** les surcharges de ce nom doivent en porter un.

## Constructeurs

> [!definition]
> Porte le **nom de la classe**, n'a **pas de type de retour**, est généralement `public`. La **liste d'initialisation** `: x(x_init), y(y_init)` est recommandée (elle initialise, au lieu d'affecter après coup — et c'est la seule voie pour les membres `const` et les références).

```cpp
class Point {
    int x, y;
public:
    Point() : x(0), y(0) {}
    Point(int x, int y) : x(x), y(y) {}
};
```

Les constructeurs se **surchargent** comme des fonctions ordinaires :

```cpp
Vecteur() : x(0), y(0), z(0) {}
Vecteur(double val) : x(val), y(val), z(val) {}
Vecteur(double x, double y, double z) : x(x), y(y), z(z) {}
```

### Formes d'initialisation

```cpp
Point p1;                   // par défaut
Point p2(10, 20);           // directe
Point p3 = Point(5, 5);     // par copie (souvent élidée)
Point p4{15, 25};           // liste (C++11)
Point* p5 = new Point(1,2); // dynamique
delete p5;
```

> [!tip] C++ moderne
> Préférer l'initialisation par liste `{}` : elle interdit les conversions implicites avec perte (*narrowing*).

### Constructeur par copie

Il est généré **implicitement** et copie les membres **bit à bit**. Avec un pointeur membre, c'est un désastre :

```cpp
class Tableau {
    int* data;
    int taille;
public:
    Tableau(int n) : taille(n) { data = new int[n]; }
    // copie implicite : recopie le POINTEUR, pas les données
};

Tableau t1(10);
Tableau t2 = t1;    // copie superficielle : t1 et t2 partagent data
                    // → double delete[] à la destruction
```

La version correcte (copie **profonde**) :

```cpp
Tableau(const Tableau& autre) : taille(autre.taille) {
    data = new int[taille];
    std::copy(autre.data, autre.data + taille, data);
}
```

**Quand est-il appelé ?**

1. Initialisation par copie — `Point p2 = p1;` `Point p3(p1);`
2. Passage **par valeur** — `void f(Point p); f(p1);`
3. Retour **par valeur** — `return p;`

> [!note] Élision
> Le compilateur a le droit de supprimer la copie au retour (RVO/copy elision). Ne jamais compter sur un effet de bord du constructeur de copie.

## Destructeur

```cpp
class Tableau {
    int* data;
    int taille;
public:
    Tableau(int n) : taille(n) { data = new int[n]; }
    ~Tableau() { delete[] data; }
};
```

| Propriété | |
|---|---|
| nom | `~ClassName` |
| arguments | **jamais** |
| visibilité | généralement `public` |
| nombre | **un seul** par classe |
| appel | **automatique** |

**Quand :** fin de portée pour un objet local (`}`), `delete` pour un objet dynamique, fin de programme pour les globales.

> [!important] La règle du cours
> Si la classe alloue de la mémoire dynamiquement, elle **doit** avoir un destructeur qui la libère.
> Corollaire découvert plus tard : si on a besoin d'un destructeur, on a aussi besoin d'un constructeur de copie et d'un opérateur d'affectation — c'est la **règle de trois** ([[CM8-gestion-ressources]]).

## Checkpoint

| Je sais… | ✔ |
|---|---|
| expliquer pointeur vs référence sans hésiter | |
| dire pourquoi `const T&` est le passage par défaut | |
| repérer un retour de référence sur variable locale | |
| séparer une classe en `.hpp` / `.cpp` avec gardes | |
| utiliser une forward declaration à bon escient | |
| écrire une liste d'initialisation | |
| expliquer pourquoi la copie par défaut casse avec un `int*` | |
| dire quand le destructeur est appelé | |

## En TP

```cpp
class Particule {
    // position et vitesse
    // constructeurs
    // méthodes de mise à jour
    // destructeur si nécessaire
};
```

→ `TP/TP2-particules`

## Liens

← [[CM1-introduction]] · Suite → [[CM3-operateurs]] (surcharge d'opérateurs et héritage) · [[CM8-gestion-ressources]] · Vue d'ensemble : [[CPPMA — MOC]]
