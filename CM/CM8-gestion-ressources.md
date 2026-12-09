---
title: "CM8 — RAII et sémantique de déplacement"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 8
pdf: "[[CM8-gestion-ressources.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - cpp/raii
  - cpp/move-semantics
  - cpp/regle-de-5
---

# CM8 — RAII et sémantique de déplacement

> [!abstract] Le fil du cours
> C'est la réponse au problème posé depuis le [[CM2-classe|CM2]] : la gestion manuelle de `new`/`delete`. Deux idées, chacune décisive.
> **RAII** — lier la durée de vie d'une ressource à celle d'un objet, ce qui rend le code *exception-safe* gratuitement.
> **Move semantics** (C++11) — au lieu de copier une ressource, la **voler** à un temporaire : $O(1)$ au lieu de $O(n)$.
> Le tout se résume dans la **règle des 5** et son tableau de décision.

---

# RAII

> [!definition] Resource Acquisition Is Initialization
> Lier la **durée de vie d'une ressource** à celle d'un **objet** :
> - la ressource est disponible pendant toute la vie de l'objet ;
> - elle est libérée **à la destruction** de l'objet.
>
> « L'un des concepts les plus importants du C++. »

**Ressources concernées** : mémoire (`new`/`delete`), fichiers (`open`/`close`), mutex (`lock`/`unlock`), connexions réseau/BD, handles système.

## Comment on l'implémente

Encapsuler **chaque** ressource dans une classe dont la **seule responsabilité** est de la gérer.

| Constructeur | Destructeur |
|---|---|
| acquiert la ressource | libère la ressource |
| établit tous les invariants de classe | est appelé automatiquement |
| **lance une exception** si l'acquisition est impossible | **ne doit jamais lancer d'exception** |

```cpp
class Resource {
    Resource(const Resource&)            = delete;   // copie souvent désactivée
    Resource& operator=(const Resource&) = delete;
public:
    Resource(Resource&&) noexcept;                   // déplacement souvent implémenté
    Resource& operator=(Resource&&) noexcept;
};
```

> [!important] Règle d'utilisation
> Une classe RAII s'utilise **uniquement avec une durée de vie automatique**. **Jamais de `new`** sur une classe RAII — c'est le compilateur qui gère la durée de vie.

## L'exemple qui convainc

```cpp
// ✗ SANS RAII
void writeMessage(const std::string& msg) {
    static std::mutex mu;
    mu.lock();                                  // verrouillage manuel
    std::ofstream file("message.txt");
    if (!file.is_open()) {
        return;                                 // ← mu JAMAIS déverrouillé
    }
    file << msg;
    file.close();                               // fermeture manuelle
    mu.unlock();                                // et si une exception passe ici : fuite
}
```

```cpp
// ✓ AVEC RAII
void writeMessage(const std::string& msg) {
    static std::mutex mu;
    std::lock_guard<std::mutex> lock(mu);       // lock ici, unlock à la sortie du scope
    std::ofstream file("message.txt");          // fermeture automatique
    if (!file.is_open()) {
        throw std::runtime_error("Erreur");     // lock détruit → unlock
    }                                           // file détruit → close
    file << msg;
}                                               // sortie : close + unlock, quel que soit le chemin
```

Problèmes éliminés : oubli de `unlock`/`close`, fuite sur exception, **plusieurs points de sortie**.

## RAII dans la STL

| Classe | Ressource gérée |
|---|---|
| `std::unique_ptr` / `std::make_unique` | mémoire, possession **unique** |
| `std::shared_ptr` / `std::make_shared` | mémoire, **comptage de références** |
| `std::lock_guard<std::mutex>` | verrou, libéré en sortie de scope |
| `std::unique_lock<std::mutex>` | verrou, plus flexible (`unlock()` manuel possible, automatique sinon) |
| `std::ifstream` / `std::ofstream` | descripteur de fichier |
| `std::vector`, `std::string` | tampon mémoire |

```cpp
{
    auto p = std::make_unique<int>(42);
    *p = 10;
}                                    // delete automatique

{
    auto doc  = std::make_shared<Document>("livre.pdf");
    auto doc2 = doc;                 // comptage de références
}                                    // delete quand le dernier shared_ptr meurt
```

**Tous** utilisent RAII.

## RAII pour autre chose que la mémoire : la transaction

Le plus bel exemple du cours — un **rollback automatique**.

```cpp
class TransactionEmprunt {
    Utilisateur* utilisateur;
    Exemplaire*  exemplaire;
    bool committed;
public:
    TransactionEmprunt(Utilisateur* u, Exemplaire* e)
        : utilisateur(u), exemplaire(e), committed(false) {
        // ACQUISITION : vérifications, puis réservation temporaire
        if (!utilisateur->peutEmprunter())  throw std::runtime_error("Quota atteint");
        if (!exemplaire->estDisponible())   throw std::runtime_error("Non disponible");
        exemplaire->reserver();
        utilisateur->incrementerQuota();
    }

    void commit() { exemplaire->emprunter(); committed = true; }

    ~TransactionEmprunt() {
        if (!committed) {                   // ROLLBACK automatique
            exemplaire->libererReservation();
            utilisateur->decrementerQuota();
        }
    }

    TransactionEmprunt(const TransactionEmprunt&)            = delete;
    TransactionEmprunt& operator=(const TransactionEmprunt&) = delete;
};

void emprunterDocument(Utilisateur* u, Exemplaire* e) {
    TransactionEmprunt transaction(u, e);
    db.save(u, e);              // si ceci lance une exception…
    transaction.commit();       // …le destructeur annule tout, sans aucun try/catch
}
```

---

# Sémantique de copie

Deux opérations définissent **comment un objet est copié** :

```cpp
class_name(const class_name& other);              // constructeur par copie
class_name& operator=(const class_name& other);   // affectation par copie
```

**Quand elles sont appelées** : passage par valeur · retour par valeur · initialisation d'une variable · affectation entre variables.

```cpp
Point p1(3, 4);
Point p2 = p1;     // constructeur de copie  (objet PAS encore construit)
Point p3(0, 0);
p3 = p1;           // affectation de copie   (objet DÉJÀ existant)
```

## Copie profonde

```cpp
class Vecteur {
    int* data;  size_t size;
public:
    Vecteur(const Vecteur& other) : size(other.size) {
        data = new int[size];                                 // copie PROFONDE
        for (size_t i = 0; i < size; ++i) data[i] = other.data[i];
    }

    Vecteur& operator=(const Vecteur& other) {
        if (this == &other) return *this;                     // 1. auto-affectation
        delete[] data;                                        // 2. libérer l'ancien
        size = other.size;                                    // 3. copier le nouveau
        data = new int[size];
        for (size_t i = 0; i < size; ++i) data[i] = other.data[i];
        return *this;                                         // 4. permet a = b = c
    }
    ~Vecteur() { delete[] data; }
};
```

> [!danger] Copie superficielle : le double `delete`
> ```
> AVANT                          APRÈS copie superficielle
> t1.data ──→ [1,2,3,4,5]        t1.data ─┐
>                                         ├─→ [1,2,3,4,5]
>                                t2.data ─┘
> ```
> ```cpp
> Tableau t1(10);
> Tableau t2 = t1;      // t1.data == t2.data
> // ~t1() : delete[] data
> // ~t2() : delete[] data      ← DOUBLE DELETE
> ```
> Copie **profonde** : chaque objet a sa propre mémoire, destructeurs indépendants.

## Ce que le compilateur génère tout seul

**Constructeur de copie implicite** — déclaré `public` sauf si la classe a un membre non copiable, une base non copiable, ou un destructeur inaccessible.
**Affectation de copie implicite** — déclarée sauf si la classe a un membre `const`, un membre **référence**, un membre ou une base non copiable.

```cpp
struct A { int x; std::string s; };            // copie implicite OK
struct B { const int id; };                    // affectation implicite = delete
struct C { int& ref; };                        // affectation implicite = delete
struct D { std::unique_ptr<int> p; };          // copie implicite = delete
```

**Quand elles sont définies**, elles opèrent **membre par membre**, dans l'**ordre de déclaration** : appel du constructeur de copie pour les membres objets, copie bit à bit pour les scalaires. D'où le problème avec un pointeur brut.

> [!important] Règle des 3 (C++98)
> Si vous définissez l'un de ces trois — **destructeur**, **constructeur de copie**, **affectation de copie** — vous devez probablement définir les trois. Raison : la classe gère une ressource, il faut une copie profonde et éviter fuites et doubles suppressions.

---

# Sémantique de déplacement (C++11)

## Le problème

```cpp
std::vector<int> createVector() {
    std::vector<int> v(1000000);
    return v;                         // copie du temporaire ?
}
auto v = createVector();
```
En C++98 : copie de 1 million d'éléments, allocation inutile. La **RVO** (*Return Value Optimization*) peut l'éliminer — mais **pas toujours**.

> [!important] L'observation clé
> Le vecteur retourné est **temporaire** et **va être détruit**. Ses ressources peuvent être **volées**.

```cpp
// déplacement                         // au lieu de la copie
new_vector.data = old_vector.data;     new_vector.data = new int[size];
old_vector.data = nullptr;             std::copy(old, old + size, new);
old_vector.size = 0;
```

## lvalue et rvalue

| **lvalue** (*left value*) | **rvalue** (*right value*) |
|---|---|
| a une adresse mémoire | pas d'adresse accessible |
| peut être à gauche de `=` | **temporaire** |
| persistant | va être détruit |

```cpp
int x = 42;          // x est lvalue, 42 est rvalue
int* p = &x;         // OK
// int* p = &42;     // ERREUR
x = x + 1;           // x+1 est rvalue
auto v = createVector();   // createVector() renvoie une rvalue
```

**Règles de liaison**

```cpp
int& ref        = 42;   // ERREUR
const int& cref = 42;   // OK — une const& peut lier une rvalue
int&& rref      = 42;   // OK — référence rvalue (C++11)
int&& rref2     = x + 1;
std::vector<int>&& v = createVector();
```

### `std::move` ne déplace rien

```cpp
template <typename T>
remove_reference_t<T>&& move(T&& arg) noexcept {
    return static_cast<remove_reference_t<T>&&>(arg);
}
```

> [!important] C'est un simple `static_cast`
> `std::move` **indique** « cet objet peut être déplacé ». C'est le **constructeur de déplacement** qui fait le travail. `x` reste une lvalue ; il est seulement *traité comme* une rvalue.

## Constructeur et affectation par déplacement

```cpp
class_name(class_name&& other) noexcept;
class_name& operator=(class_name&& other) noexcept;
```

```cpp
class Vecteur {
    int* data;  size_t size;
public:
    Vecteur(Vecteur&& other) noexcept
        : data(other.data), size(other.size) {    // voler les ressources
        other.data = nullptr;                     // laisser la source VALIDE mais vide
        other.size = 0;
    }
    ~Vecteur() { delete[] data; }                 // OK même si data == nullptr

    Vecteur& operator=(Vecteur&& other) noexcept {
        if (this == &other) return *this;         // 1. auto-affectation
        delete[] data;                            // 2. libérer l'existant
        data = other.data;  size = other.size;    // 3. voler
        other.data = nullptr;  other.size = 0;    // 4. mettre à zéro
        return *this;                             // 5.
    }
};
```

```
AVANT                                APRÈS  Vecteur v2 = std::move(v1);
v1 { size:5, data:0x1000 } → [10,20,30,40,50]      v1 { size:0, data:nullptr }
v2 : non initialisé                                v2 { size:5, data:0x1000 } → [10,20,30,40,50]
```

**Résultat** : aucune allocation, aucune copie de données, **$O(1)$ au lieu de $O(n)$**.

## Résolution de surcharge : qui est appelé ?

```cpp
struct A {
    A();
    A(const A&);                 A& operator=(const A&);          // copie
    A(A&&) noexcept;             A& operator=(A&&) noexcept;      // move
};

A a1;
A a2 = a1;              // COPIE (a1 est une lvalue)
A a3 = std::move(a1);   // MOVE  (rvalue)
A a4 = createA();       // MOVE  (rvalue)
a2 = a3;                // COPIE
a2 = std::move(a3);     // MOVE
a2 = createA();         // MOVE
```

## Génération implicite du déplacement

> [!warning] Conditions strictes
> Le constructeur de déplacement implicite n'est déclaré **que si** la classe n'a **ni** constructeur de copie, **ni** affectation de copie, **ni** affectation de déplacement, **ni destructeur déclaré**.
> Il est `= delete` si un membre ou une base n'est pas déplaçable.
> Même logique pour l'affectation de déplacement (qui est en plus supprimée par un membre référence).

Autrement dit : **déclarer un destructeur tue le déplacement implicite** — d'où la règle qui suit.

> [!important] Règle des 5 (C++11)
> Si vous définissez l'un de ces cinq, définissez-les **tous** :
> 1. destructeur
> 2. constructeur de copie
> 3. affectation de copie
> 4. **constructeur de déplacement**
> 5. **affectation de déplacement**

```cpp
struct Point { int x, y; };                    // move implicite OK
Point p2 = std::move(p1);

struct A {
    const int id;
    A(int i) : id(i) {}
    // constructeur de déplacement OK
    // affectation de déplacement = delete (membre const)
};
```

Le déplacement implicite déplace **membre par membre**, dans l'ordre de déclaration (`std::move` pour les objets, copie pour les scalaires).

## Écrire ses opérations de déplacement

- **Les deux ou aucune** : constructeur *et* affectation de déplacement.
- L'affectation doit détecter l'**auto-affectation** (rare, mais possible avec `std::move`).
- **Aucune allocation** : on vole, on n'alloue pas.
- La source doit rester **valide** mais dans un état **indéterminé** — en pratique, « vide ».

```cpp
class Vecteur {
    size_t capacity;
    std::unique_ptr<int[]> data;      // ← le smart pointer fait le gros du travail
public:
    Vecteur(Vecteur&& other) noexcept
        : capacity(other.capacity), data(std::move(other.data)) {
        other.capacity = 0;
    }
    Vecteur& operator=(Vecteur&& other) noexcept {
        if (this != &other) {
            capacity = other.capacity;
            data = std::move(other.data);   // l'ancien data est détruit automatiquement
            other.capacity = 0;
        }
        return *this;
    }
};
```

## Exemple complet — règle des 5 sur `Document`

```cpp
class Document {
    char*  titre;
    char*  contenu;
    size_t tailleContenu;
public:
    Document(const char* t, const char* c) {                         // 1. constructeur
        titre = new char[strlen(t) + 1];  strcpy(titre, t);
        tailleContenu = strlen(c);
        contenu = new char[tailleContenu + 1];  strcpy(contenu, c);
    }

    ~Document() { delete[] titre; delete[] contenu; }                // 2. destructeur

    Document(const Document& o) : tailleContenu(o.tailleContenu) {   // 3. copie
        titre = new char[strlen(o.titre) + 1];  strcpy(titre, o.titre);
        contenu = new char[tailleContenu + 1];  strcpy(contenu, o.contenu);
    }

    Document& operator=(const Document& o) {                         // 4. affectation copie
        if (this != &o) {
            delete[] titre;  delete[] contenu;
            titre = new char[strlen(o.titre) + 1];  strcpy(titre, o.titre);
            tailleContenu = o.tailleContenu;
            contenu = new char[tailleContenu + 1];  strcpy(contenu, o.contenu);
        }
        return *this;
    }

    Document(Document&& o) noexcept                                  // 5. move
        : titre(o.titre), contenu(o.contenu), tailleContenu(o.tailleContenu) {
        o.titre = nullptr;  o.contenu = nullptr;  o.tailleContenu = 0;
    }

    Document& operator=(Document&& o) noexcept {                     // 6. move affectation
        if (this != &o) {
            delete[] titre;  delete[] contenu;
            titre = o.titre;  contenu = o.contenu;  tailleContenu = o.tailleContenu;
            o.titre = nullptr;  o.contenu = nullptr;  o.tailleContenu = 0;
        }
        return *this;
    }
};

Document d1("C++ Primer", "Contenu...");
Document d2 = d1;                 // copie
Document d3 = std::move(d1);      // move
Document d4 = chargerFichier();   // move
```

## Performance

| Opération | Copie | Déplacement |
|---|---|---|
| allocation | oui | **non** |
| copie des données | oui | **non** |
| temps | $O(n)$ | $O(1)$ |
| exemple 1 M éléments | ~10 ms | **< 1 µs** |

```cpp
// C++98 : beaucoup de copies
for (int i = 0; i < 1000; ++i) { std::string s = createString(); v.push_back(s); }

// C++11
for (int i = 0; i < 1000; ++i) {
    v.push_back(createString());    // move
    v.emplace_back(/* args */);     // construction in-place, encore mieux
}
```

Gain : **10× à 100×**, moins d'allocations. Utilisé partout en STL : `push_back` vs `emplace_back`, `insert`, réallocation interne des conteneurs.

## Cinq erreurs courantes

> [!danger] 1. Oubli de `noexcept`
> Sans `noexcept`, la STL **n'utilisera pas** le déplacement : `std::vector` préfère la copie pour garder la garantie forte en cas d'exception. Perte de performance silencieuse.

> [!danger] 2. Utiliser un objet après `std::move`
> ```cpp
> auto v2 = std::move(v1);
> v1.size();        // état indéterminé
> v1.push_back(4);  // danger
> ```
> Après un move, seules les opérations sans précondition sont sûres : `v1.clear();` ou `v1 = {4,5,6};`.

> [!danger] 3. Oubli du test d'auto-affectation dans le move
> ```cpp
> delete[] data;  data = other.data;  other.data = nullptr;
> v = std::move(v);      // data supprimé, puis nullptr assigné → perte de données
> ```

> [!danger] 4. `std::move` sur un objet `const`
> ```cpp
> const std::vector<int> v1 = {1,2,3};
> auto v2 = std::move(v1);      // appelle le constructeur de COPIE !
> ```
> `std::move` sur du `const` donne une `const` rvalue, qui lie sur `const&`.

> [!danger] 5. `return std::move(v)`
> ```cpp
> Vecteur f() { Vecteur v; return std::move(v); }   // ✗ inutile, et EMPÊCHE la RVO
> Vecteur f() { Vecteur v; return v; }              // ✓ RVO, ou move automatique
> ```

## Cas d'usage

```cpp
class Catalogue {
    std::vector<std::shared_ptr<Document>> documents;
    std::map<std::string, size_t> index;
public:
    Catalogue(Catalogue&& other) noexcept
        : documents(std::move(other.documents)), index(std::move(other.index)) {}

    void fusionner(Catalogue&& autre) {
        documents.insert(documents.end(),
                         std::make_move_iterator(autre.documents.begin()),
                         std::make_move_iterator(autre.documents.end()));
        index.merge(std::move(autre.index));
    }
};

cat1.fusionner(std::move(cat2));      // des milliers de documents, aucune copie
```

```cpp
class ResultatRecherche {
    std::vector<Document> documents;
public:
    static ResultatRecherche rechercher(const std::string& critere) {
        ResultatRecherche res;
        for (auto& doc : tousLesDocuments())
            if (doc.correspond(critere)) res.documents.push_back(std::move(doc));
        return res;                    // move automatique — pas de copie du vector
    }
};

auto filtres = ResultatRecherche::rechercher("programmation")
                   .filtrerParAnnee(2020)
                   .trierParPertinence();      // chaînage sans copie
```

---

## Tableau de décision — règle des 5

| Type de classe | Destructeur | Copie | Move | Justification |
|---|---|---|---|---|
| **valeur simple** — `struct Point { int x, y; }` | implicite | implicite | implicite | tout marche par défaut |
| **avec `const`/référence** — `struct A { const int id; }` | implicite | implicite | **`= delete`** | move impossible |
| **RAII (ressource unique)** — `unique_ptr`, `lock_guard` | **obligatoire** | **`= delete`** | **obligatoire** | pas de partage |
| **avec pointeur brut** — `class Vecteur { int* data; }` | **obligatoire** | **obligatoire** (profonde) | **obligatoire** | règle des 5 complète |
| **avec smart pointer** — `class A { unique_ptr<T> p; }` | implicite | selon besoin (souvent `delete`) | implicite | le smart pointer gère tout |
| **polymorphe (base)** — `class Base { virtual ~Base(); }` | **`virtual`** | **`= delete`** | **`= delete`** | éviter le *slicing* |

```cpp
// Cas 1 : valeur simple          // Cas 2 : ressource unique       // Cas 3 : pointeur brut
struct Point { int x, y; };       class File {                      class Buffer {
// rien à faire                       int fd;                           char* data;
                                      ~File() { close(fd); }            ~Buffer();
                                      File(File&&) noexcept;            // tout implémenter
                                      // copie = delete                 // règle des 5
                                  };                                };
```

> [!tip] La conclusion pratique du cours
> **Cas 5 est le meilleur** : mettre un `unique_ptr` comme membre ramène la classe au cas « rien à écrire ». La règle des 5 manuelle (cas 3) ne s'écrit que quand on implémente soi-même une classe RAII.

## Bonnes pratiques

- Utiliser les **smart pointers** plutôt que les pointeurs bruts.
- Appliquer la **règle des 5** dès qu'on gère une ressource.
- Profiter des moves **automatiques** (retour par valeur, temporaires).
- **`noexcept`** sur les opérations de déplacement — sinon la STL les ignore.
- Préférer **`emplace_back`** à `push_back`.

## Checkpoint

| Je sais… | ✔ |
|---|---|
| expliquer RAII et réécrire un `lock`/`unlock` manuel en `lock_guard` | |
| concevoir un objet RAII qui n'est pas de la mémoire (transaction, fichier) | |
| dessiner le double `delete` d'une copie superficielle | |
| distinguer lvalue et rvalue, et dire ce que fait vraiment `std::move` | |
| écrire un move constructeur qui invalide bien la source | |
| énoncer la règle des 5 et savoir quand elle s'applique | |
| citer les 5 erreurs courantes du move | |
| choisir la bonne ligne du tableau de décision pour une classe donnée | |

## Liens

← [[CM7-templates]] · La règle de 3/5 vue en [[CM3-operateurs]] · Le problème posé en [[CM2-classe]] · `valgrind` du [[CM1-introduction]] devient presque inutile quand tout est RAII · Vue d'ensemble : [[CPPMA — MOC]]
