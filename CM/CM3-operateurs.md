---
title: "CM3 — Surcharge d'opérateurs, règle de 3/5, héritage"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 3
pdf: "[[CM3-operateurs.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - cpp/operateurs
  - cpp/regle-de-5
  - cpp/heritage
---

# CM3 — Surcharge d'opérateurs, règle de 3/5, héritage

> [!abstract] Le fil du cours
> On veut écrire `C = 2*A + B` sur ses propres types comme sur des `double`. Ça donne : la **surcharge d'opérateurs** (syntaxe, interne vs externe, flux), la **règle de 3 puis de 5** (ce que toute classe qui possède une ressource doit définir), et une première vue de l'**héritage** et du **polymorphisme**.

## Rappel : constructeur et destructeur

Reprise de [[CM2-classe]]. Le cas canonique, à garder en tête pour tout le reste du cours :

```cpp
class Vecteur {
    double* coord;
    int dimension;
public:
    Vecteur(int dim) : dimension(dim) {
        coord = new double[dimension];
        for (int i = 0; i < dimension; i++) coord[i] = 0.0;
    }
    ~Vecteur() { delete[] coord; }      // nécessaire dès qu'on a fait new
};
```

Formes d'initialisation, avec la recommandation :

```cpp
Point p1;               // défaut
Point p2(10, 20);       // directe
Point p3 = Point(5,5);  // copie (souvent élidée)
Point p4{15, 25};       // liste C++11 — PRÉFÉREZ CELLE-CI
Point p5 = {1, 2};      // liste avec =
```

## Surcharge d'opérateurs

> [!definition] Syntaxe
> ```
> typeRetour operator<symbole>(arguments)
> ```
> Le **nombre d'arguments** dépend de l'opérateur et de la forme choisie :
> - unaire : 0 argument (membre) ou 1 (externe)
> - binaire : 1 argument (membre) ou 2 (externe)

```cpp
class Point {
    double x, y;
public:
    Point(double x = 0, double y = 0) : x(x), y(y) {}
    Point operator+(const Point& a) const { return Point(x + a.x, y + a.y); }
    Point operator*(double s)       const { return Point(x * s, y * s); }
};
```

### Ce qui est surchargeable

| Famille | Opérateurs |
|---|---|
| arithmétiques | `+ - * / % ^ & \| ~` · `+= -= *= /= %= ^= &= \|=` · `++ --` |
| comparaison | `== != < > <= >=` |
| logiques | `&& \|\| !` |
| accès | `[] () -> ->*` |
| flux | `<< >>` · `<<= >>=` |
| autres | `=` · `,` · `new new[] delete delete[]` |

> [!danger] Non surchargeables
> `::` (résolution de portée), `.` (sélection de membre), `.*` (sélection via pointeur sur membre).

## L'opérateur d'affectation, construit pas à pas

C'est l'exemple pédagogique central du cours : quatre versions successives.

**Étape 0 — naïve**

```cpp
void operator=(Point source) { x = source.x; y = source.y; }
```

**Étape 1 — le passage par valeur copie inutilement** la source à chaque affectation.

**Étape 2 — référence constante**

```cpp
void operator=(const Point& source) { x = source.x; y = source.y; }
```
Pas de copie, et `const` garantit que la source n'est pas touchée.

**Étape 3 — retourner `Point&`**

```cpp
Point& operator=(const Point& source) {
    x = source.x; y = source.y;
    return *this;
}
```
Sans ça, `p1 = p2 = p3;` (c.-à-d. `p1 = (p2 = p3)`) est impossible.

**Version finale — avec ressource dynamique**

```cpp
Tableau& operator=(const Tableau& source) {
    if (this == &source) return *this;   // 1. auto-affectation
    delete[] data;                       // 2. libérer l'ancien
    taille = source.taille;              // 3. allouer et copier
    data = new int[taille];
    for (int i = 0; i < taille; i++) data[i] = source.data[i];
    return *this;
}
```

> [!warning] Les trois pièges de `operator=`
> 1. **Auto-affectation** `t = t;` — sans le test, on libère puis on lit de la mémoire détruite.
> 2. **Fuite** si on n'a pas libéré l'ancien bloc.
> 3. **Copie superficielle** si on se contente d'affecter le pointeur.

## Surcharge interne vs externe

**Le problème de la symétrie** : `p * 3` marche en membre, `3 * p` ne peut pas — le premier opérande n'est pas un `Point`.

```cpp
class Point {
    double x, y;
public:
    // membre : Point * double
    Point operator*(double s) const { return Point(x * s, y * s); }
    // externe (friend) : double * Point
    friend Point operator*(double s, const Point& p) { return p * s; }
};

Point p(2, 3);
Point a = p * 5;   // version membre
Point b = 3 * p;   // version friend
```

| Surcharge **interne** (membre) | Surcharge **externe** (friend / libre) |
|---|---|
| l'opération **modifie** l'objet (`+=`, `*=`) | **symétrie** nécessaire (`a*b` et `b*a`) |
| accès aux membres privés nécessaire | le premier argument n'est pas de la classe |
| `operator=` (obligatoirement membre) | meilleure visibilité |

### L'idiome à retenir : composé d'abord, simple ensuite

```cpp
class Point {
    double x, y;
public:
    Point& operator+=(const Point& p) { x += p.x; y += p.y; return *this; }  // 1. la logique ici
    friend Point operator+(Point a, const Point& b) { return a += b; }        // 2. réutilise
};
```

> [!tip] Pourquoi ça marche
> `operator+` prend son premier argument **par valeur** : la copie sert de résultat. Une seule implémentation de la logique, pas de duplication, plus facile à maintenir.

## Surcharge rationnelle

> [!important] Les 5 règles de méthode
> 1. **Sens naturel** — ne jamais donner à un opérateur un sens différent de l'usage commun (`+` qui soustrait : non).
> 2. **Limiter les implémentations** — implémenter `+=`, puis `+` qui l'utilise.
> 3. **Ne pas renvoyer de pointeurs** — si `A+B` renvoie un pointeur, `(A+B)+C` devient impossible.
> 4. **Classes personnelles** : ne surcharger que l'essentiel.
> 5. **Classes générales** (bibliothèque) : viser la **complétude**, prévoir toutes les surcharges.

```cpp
// ✗  qu'est-ce que diviser un point par un point ?
Point operator/(const Point& p);

// ✓  deux conventions d'accès, chacune avec son sens
class Vecteur {
    double data[N];
public:
    double& operator()(int i) { return data[i-1]; }  // notation mathématique, base 1
    double& operator[](int i) { return data[i];   }  // notation C++, base 0
};
v[0] = 42;   // le retour par référence rend l'affectation possible
```

## Opérateurs de conversion

```cpp
class Vecteur3D {
    double x, y, z;
public:
    operator Point2D() const { return Point2D(x, y); }   // conversion implicite
};
Vecteur3D v(1,2,3);
Point2D p = v;      // conversion silencieuse !
```

> [!warning] Préférer le constructeur explicite
> L'opérateur de conversion est utilisé **implicitement** par le compilateur → ambiguïtés et conversions accidentelles.
> ```cpp
> class Point {
> public:
>     explicit Point(const Vecteur& v) : x(v.x), y(v.y) {}
> };
> Point p(v);       // OK, intentionnel
> Point p = v;      // ERREUR grâce à explicit
> ```

## Opérateurs de flux `<<` et `>>`

Réservés aux entrées/sorties. `std::cin` est un `istream`, `std::cout` un `ostream`.

```cpp
class Point {
    double x, y;
public:
    Point(double x = 0, double y = 0) : x(x), y(y) {}

    friend std::ostream& operator<<(std::ostream& os, const Point& p) {
        os << "(" << p.x << ", " << p.y << ")";
        return os;                         // ← le retour rend le chaînage possible
    }
    friend std::istream& operator>>(std::istream& is, Point& p) {
        is >> p.x >> p.y;
        return is;
    }
};

std::cout << "Point: " << p << std::endl;
std::cin  >> p2;
```

> [!note] Pourquoi obligatoirement externes
> Le premier opérande est le **flux**, pas l'objet — on ne peut pas en faire une méthode de `Point`. D'où `friend` (ou une fonction libre + accesseurs). Signature : sortie → `const T&`, entrée → `T&` (il faut pouvoir écrire dedans).

## Optimisation : éviter les temporaires

Calcul `2*A + 4*D - 5*C` sur des matrices.

```cpp
// ✗  naïf : 5 matrices temporaires, 5 copies complètes
Matrice T1 = 5*C;  Matrice T2 = 4*D;  Matrice T3 = T1 - T2;
Matrice T4 = 2*A;  Matrice result = T4 + T3;

// ✓  on ne stocke que la DESCRIPTION de la combinaison
Combinaison C1 = 5*C, C2 = 4*D, C3 = C1 - C2, C4 = 2*A;
Matrice result = C4 + C3;    // le calcul n'a lieu QU'ICI, une seule copie
```

```cpp
class Combinaison {
    std::vector<std::pair<double, const Matrice*>> termes;   // coefficients + adresses
public:
    Combinaison(double coef, const Matrice& m) { termes.push_back({coef, &m}); }
    Combinaison& operator+(const Combinaison& autre) {
        for (const auto& t : autre.termes) termes.push_back(t);
        return *this;
    }
};

Combinaison operator*(double coef, const Matrice& m) { return Combinaison(coef, m); }
Matrice& Matrice::operator=(const Combinaison& comb);   // l'évaluation se fait ici
```

> [!tip] C'est le principe des *expression templates*
> Eigen et Blaze reposent exactement là-dessus, en version générique. On y revient avec le CRTP en [[CM7-templates]].

## Règle de 3 et règle de 5

> [!important] Règle de 3 (C++98)
> Si une classe définit **l'une** de ces trois méthodes, elle doit définir **les trois** :
> 1. destructeur `~T()`
> 2. constructeur par copie `T(const T&)`
> 3. opérateur d'affectation `T& operator=(const T&)`
>
> **Règle de 5 (C++11)** — y ajouter :
> 4. constructeur par déplacement `T(T&&)`
> 5. affectation par déplacement `T& operator=(T&&)`

La raison : ces trois-là traduisent le même fait — *cette classe possède une ressource*. En définir une seule et laisser le compilateur générer les autres donne un mélange incohérent.

### Sémantique de copie (profonde)

```cpp
class Tableau {
    int* data;
    int taille;
public:
    Tableau(int n) : taille(n), data(new int[n]) {}          // 1
    ~Tableau() { delete[] data; }                            // 2
    Tableau(const Tableau& a) : taille(a.taille) {           // 3
        data = new int[taille];
        std::copy(a.data, a.data + taille, data);
    }
    Tableau& operator=(const Tableau& a) {                   // 4
        if (this != &a) { delete[] data; /* réallouer + copier */ }
        return *this;
    }
};
```

### Sémantique de déplacement (C++11)

**Transfert de propriété** au lieu de duplication : on vole le pointeur et on neutralise la source.

```cpp
Tableau(Tableau&& autre) noexcept
    : data(autre.data), taille(autre.taille) {
    autre.data   = nullptr;      // invalider la source — indispensable
    autre.taille = 0;
}

Tableau& operator=(Tableau&& autre) noexcept {
    if (this != &autre) {
        delete[] data;
        data = autre.data;  taille = autre.taille;
        autre.data = nullptr;  autre.taille = 0;
    }
    return *this;
}
```

| Copie | Déplacement |
|---|---|
| `return t;` → allocation + copie de 1 000 000 éléments | `return t;` → transfert d'un pointeur |

**Quand le déplacement intervient :** retour de fonction, insertion dans un conteneur, `std::move()` explicite.

> [!note] `noexcept`
> Les conteneurs de la STL (ex. `std::vector` lors d'une réallocation) n'utilisent le déplacement que s'il est `noexcept` ; sinon ils retombent sur la copie pour garantir la sécurité en cas d'exception.

### `= default` et `= delete`

```cpp
class Point {
public:
    Point() = default;                            // regénère celui que mes autres
    Point(const Point&) = default;                // constructeurs avaient supprimé
    Point& operator=(const Point&) = default;
    ~Point() = default;
};

class Singleton {
public:
    Singleton(const Singleton&) = delete;             // copie interdite
    Singleton& operator=(const Singleton&) = delete;
    Singleton(Singleton&&) = default;                 // déplacement autorisé
};
Singleton s1;
// Singleton s2 = s1;   // ERREUR à la compilation
```

Ce couple `default`/`delete` est la façon moderne d'exprimer la politique de copie d'une classe — voir le [[CM6-acvl-patrons|patron Singleton]].

## Héritage (aperçu)

```cpp
class Forme {
protected:
    std::string couleur;
public:
    Forme(const std::string& c) : couleur(c) {}
    virtual double aire() const = 0;      // virtuelle PURE → classe abstraite
    virtual void afficher() const { std::cout << "Forme de couleur " << couleur << "\n"; }
    virtual ~Forme() {}                   // destructeur virtuel
};

class Cercle : public Forme {
    double rayon;
public:
    Cercle(double r, const std::string& c) : Forme(c), rayon(r) {}   // appel du ctor de base
    double aire() const override { return 3.14159 * rayon * rayon; }
};
```

### Les trois types d'héritage

| | `public Base` | `protected Base` | `private Base` |
|---|---|---|---|
| `public` de Base devient | public | protected | private |
| `protected` de Base devient | protected | protected | private |
| usage | **le standard** — relation « est un » | rare | implémentation cachée (« est implémenté en termes de ») |

> [!tip] Règle générale
> Utiliser l'**héritage public**, sauf cas très spécifique. `class Voiture : public Vehicule` = « une Voiture **est un** Véhicule ».

### Polymorphisme

```cpp
Forme* f1 = new Forme();
Forme* f2 = new Cercle();
f1->dessiner();   // "Forme générique"
f2->dessiner();   // "Cercle"  ← résolution À L'EXÉCUTION
```

Le choix de la méthode se fait sur le type **dynamique** de l'objet, pas sur celui du pointeur. Cela exige `virtual` et un accès **par pointeur ou référence**.

> [!danger] Destructeur virtuel
> `delete f2;` avec `f2` de type statique `Forme*` n'appelle le destructeur de `Cercle` que si `~Forme()` est `virtual`. Sinon : comportement indéfini et fuite. **Toute classe de base polymorphe a un destructeur virtuel.**

### Héritage multiple et diamant

```cpp
class A { protected: int valeur; };
class B : public A {};
class C : public A {};
class D : public B, public C {};   // D contient DEUX copies de 'valeur'
```

Solution — l'**héritage virtuel** :

```cpp
class B : public virtual A {};
class C : public virtual A {};
```

> [!warning] Coût
> L'héritage virtuel a un coût à l'exécution (indirection supplémentaire). À utiliser avec parcimonie.

## Les amis (`friend`)

```cpp
class Point {
    double x, y;
public:
    Point(double x, double y) : x(x), y(y) {}
    friend bool coincident(const Point&, const Point&);   // fonction amie
    friend class Geometrie;                               // classe amie
};

bool coincident(const Point& p1, const Point& p2) {
    return (p1.x == p2.x && p1.y == p2.y);                // accès aux privés
}
```

**Quatre niveaux d'amitié** : une fonction libre · une fonction membre d'une autre classe (`friend void Couleur::colorer(Point&);`) · une fonction amie de plusieurs classes · toutes les fonctions d'une classe (`friend class Geometrie;`).

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| flexibilité de conception | l'amitié n'est **pas héritée** |
| syntaxe parfois plus naturelle (`f(objet)` vs `objet.f()`) | l'amitié n'est **pas transitive** |
| indispensable pour les opérateurs symétriques et les flux | l'amitié n'est **pas réciproque** |
| | ne comprend pas le polymorphisme |
| | **brise l'encapsulation** |

> [!important] Règle d'or
> « Utilisez une fonction **membre** quand vous le **pouvez**, une fonction **amie** quand vous le **devez**. »

## Checkpoint

| Je sais… | ✔ |
|---|---|
| surcharger `+` et `+=` correctement (composé puis simple) | |
| écrire `operator=` avec test d'auto-affectation | |
| dire pourquoi `operator<<` doit être externe | |
| énoncer la règle de 3 et de 5 | |
| distinguer copie et déplacement, et expliquer `noexcept` | |
| utiliser `= default` / `= delete` | |
| dire quand `virtual` est nécessaire (et pourquoi le destructeur) | |

## Exercice donné

```cpp
class Vecteur {
    // données membres
    // règle de 5
    // opérateurs : +, +=, *, <<
    // méthode norme()
};
// puis une classe dérivée Vecteur3D
```
→ `TP/TP3-operateurs` (infrastructure `Lab3-Infra` fournie)

## Liens

← [[CM2-classe]] · Suite → [[CM4-acvl-analyse]] · Approfondissements : [[CM6-acvl-patrons]], [[CM7-templates]], [[CM8-gestion-ressources]] · Vue d'ensemble : [[CPPMA — MOC]]
