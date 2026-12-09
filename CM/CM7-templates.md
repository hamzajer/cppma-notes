---
title: "CM7 — Programmation générique : templates"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 7
pdf: "[[CM7-templates.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - cpp/templates
  - cpp/metaprogrammation
  - cpp/stl
---

# CM7 — Programmation générique : templates

> [!abstract] Le fil du cours
> Templates de **fonctions**, puis de **classes**, puis **métaprogrammation** (calcul à la compilation), puis les outils avancés : paramètres par défaut, `typename`, **traits** et **policies**.
> La promesse : la flexibilité des patrons du [[CM6-acvl-patrons|CM6]], mais résolue **à la compilation** — donc sans appel virtuel ni coût à l'exécution.

## Le problème

```cpp
int    min(int a, int b)       { return (a < b) ? a : b; }
double min(double a, double b) { return (a < b) ? a : b; }
string min(string a, string b) { return (a < b) ? a : b; }
// ... pour chaque type !
```
Duplication, maintenance difficile, erreurs à chaque modification.

```cpp
template <typename T>
T min(T a, T b) { return (a < b) ? a : b; }     // un seul code
```

> [!important] Philosophie du cours
> *« Réfléchir plus pour travailler moins »* — abstraire sur les **types**.
> Code unique · vérification **à la compilation** · **aucun coût à l'exécution** · type-safe (contrairement aux macros).

### Syntaxe et paramètres possibles

```cpp
template <typename T1, typename T2, ...>   // moderne — préféré
template <class T>                         // ancien, strictement équivalent
```

| Nature du paramètre | Exemple |
|---|---|
| **types** | `template <typename T>` |
| **valeurs** (entiers, pointeurs) | `template <int N>` |
| mixte | `template <typename T, int N, typename U>` |

### Macro vs surcharge vs template

| Critère | Macro `#define` | Surcharge | **Template** |
|---|---|---|---|
| type-safe | ❌ | ✅ | ✅ |
| vérification | préprocesseur | compilation | compilation |
| message d'erreur | cryptique | clair | moyennement clair |
| débogage | ❌ difficile | ✅ | ✅ |
| évaluation des arguments | ❌ **multiple** | une seule | une seule |
| code généré | expansion textuelle | une version par type | une version par type **instancié** |
| maintenance | ❌ | répétitive | ✅ un seul code |
| performance | inline | inline | inline + optimisations |
| portée | globale ⚠️ | namespace | namespace |
| spécialisation | ❌ | manuelle | ✅ |

> [!danger] Le piège classique de la macro
> ```cpp
> #define min(a, b) ((a < b) ? (a) : (b))
> int x = 5;
> min(x++, 10);        // x incrémenté DEUX fois
> ```

---

## Templates de fonctions

```cpp
template <typename T>
T min(const T& a, const T& b) { return (a < b) ? a : b; }

int    i = min(3, 5);            // T = int      — déduit
double d = min(3.2, 5.1);        // T = double   — déduit
string s = min("abc", "def");    // T = string
```

> [!important] Règle de déduction
> Les types abstraits (`T`) doivent **intervenir dans les paramètres d'entrée** : la déduction se fait à partir des arguments. Un `T` qui n'apparaît qu'au retour ne peut pas être déduit.

**Contraintes implicites** : ici `T` doit supporter `operator<` et être copiable. Rien ne le déclare — c'est vérifié **à l'instanciation**.

### Ambiguïté de déduction

```cpp
int i = 2;  double d = 1.9;
min(i, d);   // ERREUR : conflicting types for parameter T — int ou double ?
```

Trois solutions :

```cpp
min<double>(i, d);        // 1. spécification explicite
min(double(i), d);        // 2. conversion manuelle
```

```cpp
// 3. template à deux paramètres — DÉCONSEILLÉ
template <typename T1, typename T2>
T1 min(const T1& a, const T2& b) { return (a < b) ? a : T1(b); }

min(2.5, 3)   // → 2.5   (T1 = double)
min(3, 2.5)   // → 2     (T1 = int, TRONCATURE !)   ← comportement surprenant
```

### Type de retour non déductible

```cpp
template <typename T> T convert(int& i) { return T(i); }
double x = convert(2);              // ERREUR
```
Pourquoi : le compilateur cherche `convert(int)`, trouve le template, **ne peut pas déduire `T`** (absent des paramètres), conclut « fonction non trouvée ».

```cpp
double x = convert<double>(2);      // OK — spécification explicite

template <typename T1, typename T2>
T1 convert(const T2& x) { return T1(x); }
double d = convert<double, int>(42);
double e = convert<double>(42);     // T2 déduit, seul T1 explicite
```

> [!tip] Ordre des paramètres template
> Mettre les paramètres **non déductibles en premier** : on ne spécifie alors que le strict nécessaire.

### Surcharge de templates

```cpp
template <typename T> T min(const T& a, const T& b);
template <typename T> T min(const T& a, const T& b, const T& c) { return min(min(a,b), c); }

template <typename T, int N>            // N déduit de la taille du tableau
T min(const T (&arr)[N]) {
    T result = arr[0];
    for (int i = 1; i < N; ++i) if (arr[i] < result) result = arr[i];
    return result;
}
```

> [!warning] Le cas `char*`
> ```cpp
> const char* s1 = "abc";  const char* s2 = "def";
> min(s1, s2);      // compare les POINTEURS, pas les chaînes
> ```

### Spécialisation

```cpp
template <typename T>                             // général
T min(const T& a, const T& b) { return (a < b) ? a : b; }

template <>                                       // spécialisation totale pour char*
const char* min(const char*& a, const char*& b) {
    return (strcmp(a, b) < 0) ? a : b;
}

const char* min(const char* a, const char* b) {   // ou une fonction ordinaire — encore mieux
    return (strcmp(a, b) < 0) ? a : b;
}
```

> [!important] Ordre de résolution
> 1. fonction **non-template** à correspondance exacte
> 2. **spécialisation** de template
> 3. template **général**
>
> Conseil du cours : spécialiser quand nécessaire, mais **préférer une fonction non-template** quand c'est possible.

---

## Templates de classes

```cpp
template <typename T>
class Vecteur {
    T*  data;
    int taille;
public:
    Vecteur(int n) : taille(n) { data = new T[n]; }
    ~Vecteur() { delete[] data; }
    T& operator[](int i) { return data[i]; }
    int size() const { return taille; }
};
```

```cpp
Vecteur<int>    v1(10);
Vecteur<double> v2(5);
Vecteur<string> v3(3);
Vecteur<Vecteur<double>> matrice(10);       // types composés
Vecteur<std::pair<int,string>>       v;
Vecteur<std::shared_ptr<Document>>   v3;
```

### Ce que fait le compilateur

1. cherche le type `Vecteur<double>`
2. trouve `template <typename T> class Vecteur`
3. **génère** le code en remplaçant `T` par `double`
4. compile ce code généré
5. met le type en cache pour réutilisation
6. instancie le constructeur `Vecteur<double>(int)`

> [!important] Conséquence fondamentale
> `Vecteur<int>` et `Vecteur<double>` sont **deux types distincts**, avec **deux codes générés** — chacun optimisé séparément. C'est là qu'est la performance, et aussi le gonflement du binaire.

### Contraintes implicites, encore

```cpp
template <typename T>
class Vecteur {
    Vecteur& operator+=(const Vecteur& v) {
        for (int i = 0; i < taille; ++i) data[i] += v.data[i];   // requiert T::operator+=
        return *this;
    }
};

Vecteur<int>    v1, v2;   v1 += v2;   // OK
Vecteur<string> s1, s2;   s1 += s2;   // OK — string a un +=
struct NoOp {};
Vecteur<NoOp>   n1, n2;   n1 += n2;   // ERREUR à la compilation
```

Le contrat n'est écrit nulle part : il est **découvert** au moment de l'instanciation.

### La STL, exemple canonique

```cpp
template <typename T> class vector { T* data; size_t sz, cap; /* ... */ };

template <typename Iterator, typename T>
Iterator find(Iterator first, Iterator last, const T& value);

template <typename Iterator> void sort(Iterator first, Iterator last);

template <typename Iterator, typename Func>
void for_each(Iterator first, Iterator last, Func f);
```

```cpp
std::vector<int> v = {3, 1, 4, 1, 5};
auto it = std::find(v.begin(), v.end(), 4);
std::sort(v.begin(), v.end());
std::for_each(v.begin(), v.end(), [](int x) { std::cout << x << " "; });
```

### Membre template dans une classe template

```cpp
template <typename T>
class Vecteur {
public:
    template <typename U>                            // conversion entre instanciations
    Vecteur(const Vecteur<U>& other) {
        taille = other.size();
        data = new T[taille];
        for (int i = 0; i < taille; ++i) data[i] = T(other[i]);
    }

    template <typename S>                            // scalaire de type quelconque
    Vecteur& operator*=(const S& scalaire) {
        for (int i = 0; i < taille; ++i) data[i] *= scalaire;
        return *this;
    }
};

Vecteur<int> vi(3);
Vecteur<double> vd = vi;      // conversion
Vecteur<double> v(10);
v *= 2;        // S = int
v *= 3.14;     // S = double
```

## Erreurs courantes

| # | Erreur | Message | Solution |
|---|---|---|---|
| 1 | déduction impossible (`T` absent des paramètres) | `couldn't deduce template parameter 'T'` | `convert<double>(42)` |
| 2 | types incompatibles | `deduced conflicting types for parameter 'T' ('int' and 'double')` | `min<double>(i,d)` ou conversion |
| 3 | contrainte implicite non satisfaite | `no match for 'operator+=' … in instantiation of Vecteur<T>::operator+=` | définir l'opérateur sur le type |
| 4 | oubli de `typename` | `need 'typename' before 'T::value_type'` | `typename T::value_type x;` |
| 5 | `>>` collé (C++03) | `'>>' should be '> >'` | C++11 accepte `vector<vector<int>>` |

---

## Quel niveau d'abstraction choisir ?

Le dilemme : `Vecteur<T>::operator+=` interdit `Vecteur<char*>`, puisque `char*` n'a pas d'`operator+=`.

| Option 1 — **restreindre** | Option 2 — **concepts (C++20)** | Option 3 — **SFINAE / `enable_if`** |
|---|---|---|
| template réservé aux types numériques, contraintes documentées, erreurs explicites | contrainte exprimée dans le langage | désactivation conditionnelle, technique avancée |

```cpp
// C++20 — la contrainte devient partie de l'interface
template <typename T>
concept Addable = requires(T a, T b) {
    { a += b } -> std::same_as<T&>;
};

template <Addable T>
class Vecteur { /* ... */ };
```

```cpp
// SFINAE — la version C++11
template <typename, typename = void>
struct is_addable : std::false_type {};

template <typename T>
struct is_addable<T, std::void_t<decltype(std::declval<T&>() += std::declval<T>())>>
    : std::true_type {};

template <typename T>
std::enable_if_t<is_addable<T>::value, T> add(T a, T b) { a += b; return a; }
```

> [!note] Ce que gagnent les concepts
> Le contrat implicite devient **explicite** et **vérifié à l'appel**, donc les messages d'erreur pointent le site d'appel au lieu des entrailles du template.

## Implémentation séparée

> [!warning] Le problème classique
> Un template doit être **disponible à la compilation** de chaque unité qui l'instancie. Séparer `.h` et `.cpp` comme pour une classe ordinaire **ne marche pas** : l'éditeur de liens ne trouve rien à lier.

```cpp
// vecteur.h  — déclaration
template <typename T>
class Vecteur {
    T* data;  int taille;
public:
    Vecteur(int n);
    ~Vecteur();
    T& operator[](int i);
    Vecteur& operator+=(const Vecteur& v);
};

#include "vecteur.txx"      // ← Solution 1

// vecteur.txx  — définitions
template <typename T> Vecteur<T>::Vecteur(int n) : taille(n) { data = new T[n]; }
template <typename T> Vecteur<T>::~Vecteur() { delete[] data; }
template <typename T> T& Vecteur<T>::operator[](int i) { return data[i]; }
```

| Solution 1 — **inclusion dans le header** | Solution 2 — **instanciation explicite** |
|---|---|
| ```#include "vecteur.txx"``` en fin de `.h` | ```template class Vecteur<int>;``` dans un `.cpp` |
| ✅ simplicité, fonctionne toujours | ✅ compilation rapide, code unique |
| ❌ temps de compilation ↑↑, recompilations fréquentes | ❌ liste exhaustive de types, pas flexible |

> [!tip] Recommandation du cours
> **Solution 1** dans la plupart des cas. Solution 2 pour les grandes bibliothèques dont les types sont connus d'avance.

---

## Métaprogrammation : calculer à la compilation

```cpp
template <int N>
struct Factorial {
    static const long value = N * Factorial<N - 1>::value;
};

template <>                                  // spécialisation = cas de base
struct Factorial<0> {
    static const long value = 1;
};

long f5 = Factorial<5>::value;   // 120   — calculé À LA COMPILATION
long f8 = Factorial<8>::value;   // 40320
```

L'expansion : `Factorial<4>` → `4 * Factorial<3>` → `4*3*Factorial<2>` → … → `4*3*2*1*1` = **24**, et le compilateur écrit `long f4 = 24;` dans le binaire.

> [!warning] La limite
> ```cpp
> int n; std::cin >> n;
> long fn = Factorial<n>::value;    // ERREUR : n doit être une CONSTANTE de compilation
> ```

**Puissance, et sa version logarithmique :**

```cpp
template <int Base, int Exp>
struct Power { static const long value = Base * Power<Base, Exp - 1>::value; };
template <int Base>
struct Power<Base, 0> { static const long value = 1; };

// version optimisée : exponentiation rapide, à la compilation
template <int Base, int Exp>
struct PowerOpt {
    static const long value = (Exp % 2 == 0)
        ? PowerOpt<Base * Base, Exp / 2>::value
        : Base * PowerOpt<Base, Exp - 1>::value;
};

const int KB = Power<2, 10>::value;   // 1024
const int MB = Power<2, 20>::value;
```

**Ce qu'on y gagne** : aucun coût à l'exécution · erreurs détectées à la compilation · optimisations impossibles autrement.

---

## Concepts avancés

### Paramètres template par défaut

```cpp
template <typename T = double, std::size_t Dim = 2>
class Point {
    T coords[Dim];
public:
    Point() { for (size_t i = 0; i < Dim; ++i) coords[i] = T(); }
    T& operator[](size_t i) { return coords[i]; }
    size_t dimension() const { return Dim; }
};

Point<>             p1;   // Point<double, 2>
Point<float>        p2;   // Point<float, 2>
Point<double, 3>    p3;
Point<int, 4>       p4;
// Point<> et Point<double,2> sont LE MÊME type
```
Objectif : simplifier l'API — cas commun par défaut, flexibilité préservée.

### `typedef` et `typename`

```cpp
template <typename T, std::size_t N>
class Point {
public:
    typedef T           value_type;      // expose le type utilisé
    typedef std::size_t size_type;
    value_type coords[N];
};

typedef Point<int, 2>::value_type VT;    // VT est int
```

> [!important] La règle `typename`
> `typename` indique qu'un **nom dépendant** est un **type**.
> ```cpp
> struct A { typedef int sign; };   // sign est un TYPE
> struct B { int sign; };           // sign est une VARIABLE
>
> template <typename T>
> class MyClass {
>     // T::sign signe;             // ERREUR : le compilateur ne sait pas si c'est un type
>     typename T::sign signe;       // OK
> };
> MyClass<A> ma;    // OK
> MyClass<B> mb;    // ERREUR : B::sign n'est pas un type
> ```

### Traits — des propriétés **non intrusives**

> [!definition]
> Donner des informations **sur** un type **sans modifier** ce type. Le pattern le plus utilisé de la STL.

```cpp
template <typename T>
struct IsDoublePrecision { static const bool value = false; };

template <>                                       // spécialisation
struct IsDoublePrecision<double> { static const bool value = true; };

template <typename T>
void process(T x) {
    if (IsDoublePrecision<T>::value) { /* code spécifique double */ }
    else                             { /* code générique */ }
}
```

**`iterator_traits` — l'exemple STL**

```cpp
template <typename Iterator>
struct iterator_traits {
    typedef typename Iterator::value_type      value_type;
    typedef typename Iterator::difference_type difference_type;
    typedef typename Iterator::pointer         pointer;
    typedef typename Iterator::reference       reference;
};

template <typename T>                             // spécialisation pour les pointeurs nus
struct iterator_traits<T*> {
    typedef T          value_type;
    typedef ptrdiff_t  difference_type;
    typedef T*         pointer;
    typedef T&         reference;
};
```

C'est ce qui permet au même algorithme de marcher sur `v.begin()` **et** sur `int*` :

```cpp
std::vector<int> v;  algo(v.begin(), v.end());   // Iter = vector<int>::iterator
int arr[10];         algo(arr, arr + 10);        // Iter = int*
```

**`<type_traits>` (C++11)**

```cpp
#include <type_traits>
std::is_integral<int>::value             // true
std::is_floating_point<double>::value    // true
std::is_pointer<int*>::value             // true
std::is_class<std::string>::value        // true
std::is_same<int, int>::value            // true
std::is_convertible<int, double>::value  // true
std::remove_const<const int>::type       // int
std::remove_pointer<int*>::type          // int
std::add_pointer<int>::type              // int*
```

```cpp
// C++17 : if constexpr — la branche non prise n'est même pas compilée
template <typename T>
void process(T value) {
    if constexpr (std::is_integral<T>::value)            std::cout << "Entier: "  << value << "\n";
    else if constexpr (std::is_floating_point<T>::value) std::cout << "Flottant: " << value << "\n";
    else                                                 std::cout << "Autre type\n";
}
```

### Policies — des stratégies résolues à la compilation

> [!definition]
> Paramétrer le **comportement** par une classe passée en paramètre template. **Alternative au polymorphisme dynamique** : la décision est prise à la compilation.

```cpp
struct CartesianDisplay {
    template <typename T, int N>
    static void display(const Point<T, N>& p) {
        std::cout << "(";
        for (int i = 0; i < N; ++i) { std::cout << p[i]; if (i < N-1) std::cout << ", "; }
        std::cout << ")";
    }
};

struct PolarDisplay {
    template <typename T>
    static void display(const Point<T, 2>& p) {
        T r = std::sqrt(p[0]*p[0] + p[1]*p[1]);
        T theta = std::atan2(p[1], p[0]);
        std::cout << "(r=" << r << ", θ=" << theta << ")";
    }
};

template <typename T, int N, typename DisplayPolicy = CartesianDisplay>
class Point {
    T coords[N];
public:
    void display() const { DisplayPolicy::display(*this); }
};

Point<double, 2> p1;                   p1.display();   // (3.0, 4.0)
Point<double, 2, PolarDisplay> p2;     p2.display();   // (r=5.0, θ=0.927)
```

> [!important] Policy vs Strategy
> C'est le patron **Strategy** du [[CM6-acvl-patrons]], mais **statique** : pas de `virtual`, pas d'indirection, **optimisation complète** (le compilateur peut inliner). Contrepartie : le choix est figé dans le type, impossible à changer à l'exécution.

**Second exemple — politique d'allocation** (le principe des *allocators* de la STL) :

```cpp
template <typename T>
struct DefaultAlloc {
    static T* allocate(size_t n)   { return new T[n]; }
    static void deallocate(T* p)   { delete[] p; }
};

template <typename T>
struct PoolAlloc {
    static T* allocate(size_t n)   { /* depuis un pool */ }
    static void deallocate(T* p)   { /* retour au pool */ }
};

template <typename T, typename Alloc = DefaultAlloc<T>>
class Vecteur {
    T* data;  size_t sz;
public:
    Vecteur(size_t n) : sz(n) { data = Alloc::allocate(n); }
    ~Vecteur() { Alloc::deallocate(data); }
};

Vecteur<int> v1(100);                    // new/delete
Vecteur<int, PoolAlloc<int>> v2(100);    // pool
```

### Application : catalogue générique avec prédicat

```cpp
template <typename DocType>
class Catalogue {
    std::vector<std::shared_ptr<DocType>> documents;
public:
    void ajouter(std::shared_ptr<DocType> doc) { documents.push_back(doc); }

    template <typename Predicat>
    std::vector<std::shared_ptr<DocType>> rechercher(Predicat pred) const {
        std::vector<std::shared_ptr<DocType>> results;
        for (const auto& doc : documents) if (pred(doc)) results.push_back(doc);
        return results;
    }
};

Catalogue<Document> cat;
auto livres = cat.rechercher([](auto d) { return d->getType() == "Livre"; });
auto cpp    = cat.rechercher([](auto d) { return d->getTitre().find("C++") != std::string::npos; });
```

C'est la version **template** de Strategy : le prédicat est une lambda, inlinée, sans appel virtuel.

## Résumé

| Templates de fonctions | Templates de classes | Métaprogrammation | Concepts avancés |
|---|---|---|---|
| généricité, déduction automatique, spécialisation | conteneurs génériques, paramètres types **et** valeurs, membres templates | calcul à la compilation, aucun coût runtime | paramètres par défaut, `typedef`/`typename`, **traits**, **policies** |

**Avantages généraux** : type-safe · performance maximale · code réutilisable · expressivité.
**La STL est l'exemple parfait** : conteneurs, algorithmes et itérateurs, entièrement bâtis sur les templates.

## Checkpoint

| Je sais… | ✔ |
|---|---|
| dire pourquoi un template bat une macro et une surcharge | |
| diagnostiquer « couldn't deduce T » et le corriger | |
| écrire une spécialisation et donner l'ordre de résolution | |
| expliquer pourquoi `.h`/`.cpp` ne marche pas pour un template | |
| écrire un calcul récursif à la compilation avec cas de base | |
| dire quand `typename` est obligatoire | |
| écrire un trait et le spécialiser | |
| expliquer Policy = Strategy statique, et son compromis | |

## Liens

← [[CM6-acvl-patrons]] · Suite → [[CM8-gestion-ressources]] · Le CRTP annoncé en [[CM1-introduction]] · Les *expression templates* esquissées en [[CM3-operateurs#Optimisation : éviter les temporaires]] · Vue d'ensemble : [[CPPMA — MOC]]
