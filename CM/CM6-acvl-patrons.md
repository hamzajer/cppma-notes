---
title: "CM6 — Patrons de conception (Design Patterns)"
course: CPPMA — C++ pour les Mathématiques Appliquées
lecture: 6
pdf: "[[CM6-acvl-patrons.pdf]]"
type: cours
status: notes-brutes
tags:
  - ensimag/CPPMA
  - genie-logiciel/design-patterns
  - cpp/heritage
---

# CM6 — Patrons de conception

> [!abstract] Le fil du cours
> Huit patrons du **GoF**, en C++ moderne, tous illustrés sur le même fil rouge (bibliothèque, formes géométriques). Trois familles : **créationnels** (Singleton, Factory Method, Abstract Factory), **structurels** (Composite, Decorator), **comportementaux** (Observer, Strategy, Command).
> Les deux principes qui traversent tout : *programmer pour l'interface, pas l'implémentation* et *favoriser la composition sur l'héritage*.

## Pourquoi des patrons

| Problème | Solution |
|---|---|
| la conception logicielle est difficile et demande de l'expérience | **recueillir** l'expertise |
| comment transmettre cette expérience ? | la **transmettre** pour réutilisation |
| comment éviter de réinventer la roue ? | créer un **vocabulaire commun** |

Bénéfices : solutions testées et éprouvées, communication facilitée entre développeurs, maintenance et évolution simplifiées.

### Historique

| | |
|---|---|
| **1977** — Christopher Alexander | architecte en bâtiment, *A Pattern Language* |
| **1987** — Beck et Cunningham | introduction en conception objet (OOPSLA) |
| **1991** — Erich Gamma | thèse ; plus tard JUnit, Eclipse JDT |
| **1995** — le **« Gang of Four »** | Gamma, Helm, Johnson, Vlissides — *Design Patterns: Elements of Reusable OO Software*, **23 patterns** |

**Bibliographie donnée** : GoF (1995) · *Head First Design Patterns* (Freeman & al., 2011) · *La programmation orientée objet*, Hugues Bersini (2013) · *Object-Oriented Modeling and Design with UML*, Blaha & Rumbaugh (2007).

### Classification

| Créationnels — *création d'objets* | Structurels — *composition d'objets* | Comportementaux — *interactions* |
|---|---|---|
| **Singleton**, **Factory Method**, **Abstract Factory**, Builder, Prototype | Adapter, Bridge, **Composite**, **Decorator**, Facade, Proxy | **Observer**, **Strategy**, **Command**, State, Iterator, Template Method |

(en gras : ceux traités en détail)

---

# Patrons créationnels

## Singleton

> [!definition]
> Garantir qu'une classe n'a **qu'une seule instance** et fournir un **point d'accès global** à celle-ci.

**Cas d'usage** : gestionnaire de configuration, pool de connexions, logger, gestionnaire de ressources partagées.
**Mécanique** : constructeur privé · copie interdite · déplacement interdit · méthode statique `getInstance()`.

```cpp
class Singleton {
    Singleton() {}                                          // constructeur privé
    Singleton(const Singleton&)            = delete;        // copie interdite
    Singleton(Singleton&&)                 = delete;        // déplacement interdit
    Singleton& operator=(const Singleton&) = delete;
public:
    static Singleton& getInstance() {
        static Singleton instance;                          // « Meyers singleton »
        return instance;
    }
};

Singleton& s1 = Singleton::getInstance();
Singleton& s2 = Singleton::getInstance();
assert(&s1 == &s2);
```

> [!tip] Pourquoi cette version depuis C++11
> Le `static` local garantit une initialisation **thread-safe**, **paresseuse** (à la première utilisation) et une destruction automatique en fin de programme. Pas de `new`, pas de verrou à écrire.

> [!warning] Les vrais coûts du Singleton
> - **Ordre de destruction non garanti** entre singletons.
> - **Difficile à tester** : c'est un état global.
> - **Dépendance cachée** : une classe qui appelle `getInstance()` ne l'annonce pas dans sa signature.

Le `= delete` vient de la [[CM3-operateurs|règle de 5]].

## Factory Method

> [!definition]
> Créer des objets **sans spécifier leur classe exacte** ; déléguer la décision de création.
> Le client ne connaît que l'interface ; la classe concrète est choisie à l'exécution ; **pas d'appel direct au constructeur**.

**Le problème concret** — deux constructeurs de `Point` de même signature :

```cpp
Point(float x, float y);       // cartésien
Point(float r, float theta);   // polaire   ← ✗ signature identique, ambiguïté
```

**La solution** — constructeur privé + méthodes de fabrique nommées :

```cpp
enum class PointType { cartesian, polar };

class Point {
    float m_x, m_y;
    PointType m_type;
    Point(float x, float y, PointType t) : m_x{x}, m_y{y}, m_type{t} {}   // privé
public:
    static Point NewCartesian(float x, float y) { return {x, y, PointType::cartesian}; }
    static Point NewPolar(float r, float theta) { return {r * cos(theta), r * sin(theta),
                                                          PointType::polar}; }
};

Point p1 = Point::NewCartesian(3.0, 4.0);
Point p2 = Point::NewPolar(5.0, 0.927);     // aucune ambiguïté
```

Avantages : noms **explicites**, pas de confusion de paramètres, extensible (`NewCylindrical`…).
Variante : sortir les fabriques dans une classe dédiée `PointFactory { static Point cartesian(...); static Point polar(...); }`.

## Abstract Factory

> [!definition]
> Créer des **familles d'objets interdépendants** sans spécifier leurs classes concrètes.
> Le client reçoit une Fabrique (interface) qui produit des objets X et Y **d'une même famille** : X1 va avec Y1, X2 avec Y2.

```cpp
struct Point {
    virtual ~Point() = default;
    virtual std::unique_ptr<Point> create() = 0;    // factory methods virtuelles
    virtual std::unique_ptr<Point> clone()  = 0;
};

struct Point2D : Point {
    std::unique_ptr<Point> create() override { return std::make_unique<Point2D>(); }
    std::unique_ptr<Point> clone()  override { return std::make_unique<Point2D>(*this); }
};
struct Point3D : Point { /* idem avec Point3D */ };

void process(Point* p) {
    auto nouveau = p->create();   // un nouvel objet du MÊME type concret
    auto copie   = p->clone();    // une copie, sans connaître le type
}
```

| ✅ | ❌ |
|---|---|
| changement de famille facile | **ajouter un produit = modifier toutes les fabriques** |
| ajout de famille facile | complexité accrue, plus de classes |
| cohérence garantie entre produits | |
| client découplé des classes concrètes | |

**Quand** : le système doit être indépendant de la création, il y a plusieurs familles, et les produits d'une famille s'utilisent ensemble.

---

# Patrons structurels

## Composite

> [!definition]
> **Composer des objets en arborescences** et traiter **uniformément** un objet simple et un objet composé.
> Trois rôles : interface `Composant`, `Feuille` (élément simple), `Composite` (contient des `Composant`) — d'où la **récursivité naturelle**.

```cpp
class Forme {                                          // COMPOSANT
public:
    virtual ~Forme() = default;
    virtual double aire() const = 0;
    virtual void deplacer(int dx, int dy) = 0;
};

class Cercle : public Forme {                          // FEUILLE
    double rayon;  int x, y;
public:
    double aire() const override { return M_PI * rayon * rayon; }
    void deplacer(int dx, int dy) override { x += dx; y += dy; }
};

class Groupe : public Forme {                          // COMPOSITE
    std::vector<std::shared_ptr<Forme>> formes;
public:
    void ajouter(std::shared_ptr<Forme> f) { formes.push_back(f); }
    double aire() const override {
        double total = 0;
        for (const auto& f : formes) total += f->aire();     // récursion
        return total;
    }
    void deplacer(int dx, int dy) override {
        for (auto& f : formes) f->deplacer(dx, dy);
    }
};
```

| ✅ | ❌ |
|---|---|
| traitement uniforme simple/composé, **pas de test de type** | trop général : difficile de restreindre les composants autorisés (vérifications à l'exécution) |
| ajout facile de nouveaux types | où mettre `ajouter`/`retirer` — dans `Composant` ou seulement dans `Composite` ? |
| compositions arbitraires, réutilisation | |

**Quand** : structure arborescente + traitement uniforme. Exemples : GUI, systèmes de fichiers, **expressions mathématiques**.

## Decorator

> [!definition]
> **Ajouter dynamiquement** des responsabilités à un objet. Alternative flexible à l'héritage.

> [!important] Le problème qu'il résout
> L'héritage provoque une **explosion combinatoire** : Fenêtre + Bordure + Scrollbar → $2^n$ classes pour $n$ options. Le décorateur en demande $n$.

**Mécanique** : le décorateur **enveloppe** un objet, expose la **même interface**, délègue puis ajoute son comportement.

```cpp
void Decorateur::operation() {
    composant->operation();     // délégation
    // + comportement additionnel
}
```

```cpp
class Boisson {
public:
    virtual ~Boisson() = default;
    virtual std::string description() = 0;
    virtual double prix() = 0;
};

class Cafe : public Boisson {
    std::string description() override { return "Café"; }
    double prix() override { return 2.0; }
};

class Decorateur : public Boisson {
protected:
    std::shared_ptr<Boisson> boisson;
public:
    Decorateur(std::shared_ptr<Boisson> b) : boisson(b) {}
};

class Lait : public Decorateur {
    using Decorateur::Decorateur;
    std::string description() override { return boisson->description() + " + Lait"; }
    double prix() override { return boisson->prix() + 0.5; }
};
class Sucre : public Decorateur { /* + 0.2 */ };
```

```cpp
auto b1 = std::make_shared<Cafe>();                                      // Café : 2.0€
auto b2 = std::make_shared<Lait>(std::make_shared<Cafe>());              // Café + Lait : 2.5€
auto b3 = std::make_shared<Sucre>(
              std::make_shared<Lait>(std::make_shared<Cafe>()));         // + Sucre : 2.7€
```

| ✅ | ❌ |
|---|---|
| combinaisons décidées **à l'exécution** | beaucoup de petits objets |
| pas d'explosion de classes (`CafeLait`, `CafeSucre`, `CafeLaitSucre`… → 2 classes) | identité d'objet complexe (le décoré n'est plus le même pointeur) |
| nouveaux décorateurs indépendants — respect **Open/Closed** | |

---

# Patrons comportementaux

## Observer

> [!definition]
> Notifier **automatiquement** des objets des changements d'état d'un autre. Dépendance **1-n**, sans couplage fort.
> Rôles : **Subject** (observé, tient la liste) et **Observer** (interface `update()`).

```cpp
class Observer {
public:
    virtual void update() = 0;
};

class Catalogue {                                      // SUBJECT
    std::vector<Document*> documents;
    std::vector<Observer*> observers;
public:
    void attach(Observer* obs) { observers.push_back(obs); }
    void detach(Observer* obs) {
        auto it = std::find(observers.begin(), observers.end(), obs);
        if (it != observers.end()) observers.erase(it);
    }
    void ajouterDocument(Document* doc) {
        documents.push_back(doc);
        for (auto o : observers) o->update();          // notify
    }
};

class VueListe : public Observer {                     // OBSERVER
    Catalogue* catalogue;
public:
    VueListe(Catalogue* c) : catalogue(c) { catalogue->attach(this); }
    ~VueListe()                          { catalogue->detach(this); }   // ← indispensable
    void update() override { afficherListe(catalogue->getDocuments()); }
};
```

```cpp
Catalogue catalogue;
VueListe        vueListe(&catalogue);
VueStatistiques vueStats(&catalogue);

catalogue.ajouterDocument(new Livre("Design Patterns"));
// VueListe: Mise à jour
// VueStats: Recalcul
```

> [!important] Observer = cœur du MVC
> Le Modèle est le Subject, les Vues sont les Observers. Cf. [[CM5-acvl-conception#Architecture MVC]].

| ✅ | ❌ |
|---|---|
| **couplage abstrait** : le Subject connaît l'interface Observer, pas les observateurs concrets | mises à jour **en cascade** potentiellement coûteuses ; ordre non garanti |
| broadcast à un nombre variable d'observateurs | **fuites mémoire** si on oublie le `detach` → utiliser `weak_ptr` |
| Subject et Observer réutilisables séparément | |

**Quand** : MVC, système d'événements, binding de données.

## Strategy, Command, State — points communs

> [!note] Ce que ces trois patrons partagent
> Associer des objets à des **traitements** · hiérarchie de classes de traitements · accès uniforme · **découplage données/traitement** · séparation entre la hiérarchie de traitement et les classes utilisatrices.

| | Ce qui le distingue |
|---|---|
| **Stratégie** | implémenter **une** opération de plusieurs façons, choisir laquelle à l'exécution |
| **Commande** | associer **la même** commande à plusieurs objets ; gérer séquences et historiques |
| **État** | **plusieurs** opérations associées à un état, et l'état évolue |

## Strategy

> [!definition]
> Encapsuler des **algorithmes** dans des objets et les rendre **interchangeables dynamiquement**. Objectif explicite : **éviter les `if`/`switch` de sélection**.
> Rôles : Contexte (utilise une stratégie), Stratégie (interface), StratégieConcrète.

```cpp
class SearchStrategy {
public:
    virtual ~SearchStrategy() = default;
    virtual std::vector<Document*> search(const std::vector<Document*>& docs,
                                          const std::string& critere) = 0;
};

class SearchByTitle : public SearchStrategy {
    std::vector<Document*> search(const std::vector<Document*>& docs,
                                  const std::string& titre) override {
        std::vector<Document*> res;
        for (auto doc : docs)
            if (doc->getTitre().find(titre) != std::string::npos) res.push_back(doc);
        return res;
    }
};

class Catalogue {                                              // CONTEXTE
    std::vector<Document*> documents;
    std::unique_ptr<SearchStrategy> strategy;
public:
    void setSearchStrategy(std::unique_ptr<SearchStrategy> s) { strategy = std::move(s); }
    std::vector<Document*> rechercher(const std::string& c) {
        return strategy->search(documents, c);
    }
};

cat.setSearchStrategy(std::make_unique<SearchByTitle>());
```

**Second exemple — formatage de liste** (Markdown vs HTML) :

```cpp
struct ListStrategy {
    virtual ~ListStrategy() = default;
    virtual void start(std::ostringstream&) {}
    virtual void end(std::ostringstream&)   {}
    virtual void add_item(std::ostringstream&, std::string&) = 0;
};

struct MarkdownListStrategy : ListStrategy {
    void add_item(std::ostringstream& oss, std::string& item) override {
        oss << " - " << item << std::endl;
    }
};
struct HtmlListStrategy : ListStrategy {
    void start(std::ostringstream& oss) override { oss << "<ul>" << std::endl; }
    void end(std::ostringstream& oss)   override { oss << "</ul>" << std::endl; }
    void add_item(std::ostringstream& oss, std::string& item) override {
        oss << "<li>" << item << "</li>" << std::endl;
    }
};

struct TextProcessor {
    std::ostringstream m_oss;
    std::unique_ptr<ListStrategy> m_strategy;
    void setFormat(Format f) { /* switch → make_unique<...>() */ }
    void appendList(std::vector<std::string>& items) {
        m_strategy->start(m_oss);
        for (auto& item : items) m_strategy->add_item(m_oss, item);
        m_strategy->end(m_oss);
    }
};
```

| ✅ | ❌ |
|---|---|
| élimination des conditionnels | plus d'objets |
| changement dynamique | le client doit connaître les stratégies |
| réutilisation des algorithmes | surcoût d'indirection (appel virtuel) |
| alternatives claires et nommées | |

**Quand** : variantes d'un algorithme, beaucoup de conditionnels, clients qui ne doivent pas connaître les détails.
En calcul scientifique : choix du schéma d'intégration, du préconditionneur, du critère de raffinement.

## Command

> [!definition]
> **Encapsuler une requête comme un objet** — pour paramétrer des clients avec différentes requêtes et supporter l'**annulation**.
> Rôles : `Command` (interface `execute()`/`undo()`), `ConcreteCommand`, `Receiver` (sait effectuer l'action), `Invoker` (demande l'exécution).

**Motivation** : partager une action entre un menu et un bouton, stocker un historique, logger les opérations, faire des transactions.

```cpp
class Command {
public:
    virtual ~Command() = default;
    virtual void execute() = 0;
    virtual void undo()    = 0;
};

class Light {                                          // RECEIVER
public:
    void on()  { std::cout << "Lumière allumée\n"; }
    void off() { std::cout << "Lumière éteinte\n"; }
};

class LightOnCommand : public Command {                // CONCRETE COMMAND
    Light* light;
public:
    LightOnCommand(Light* l) : light(l) {}
    void execute() override { light->on();  }
    void undo()    override { light->off(); }
};

class RemoteControl {                                  // INVOKER
    std::vector<std::unique_ptr<Command>> history;
public:
    void executeCommand(std::unique_ptr<Command> cmd) {
        cmd->execute();
        history.push_back(std::move(cmd));
    }
    void undo() {
        if (!history.empty()) { history.back()->undo(); history.pop_back(); }
    }
};
```

### Macro-commande (Command + Composite)

```cpp
class MacroCommand : public Command {
    std::vector<std::unique_ptr<Command>> commands;
public:
    void add(std::unique_ptr<Command> cmd) { commands.push_back(std::move(cmd)); }
    void execute() override { for (auto& c : commands) c->execute(); }
    void undo() override {
        for (auto it = commands.rbegin(); it != commands.rend(); ++it)  // ORDRE INVERSE
            (*it)->undo();
    }
};
```

> [!tip] Le détail qui compte
> L'annulation d'une macro se fait dans l'**ordre inverse** de l'exécution. C'est le même raisonnement que la destruction des objets sur la pile en C++.

| ✅ | ❌ |
|---|---|
| Invoker indépendant du Receiver | beaucoup de classes — une par commande |
| commandes stockables, transmissibles, composables | l'historique peut être lourd en mémoire |
| Undo/Redo, logging, transactions | |

**Quand** : paramétrer des actions, file d'attente d'opérations, undo/redo, transactions. Exemple type : éditeurs.

---

## Combiner les patrons

| Combinaison | Ce que ça donne |
|---|---|
| **Singleton + Observer** | `Catalogue` unique qui notifie ses vues — c'est le Modèle du MVC |
| **Composite + Decorator** | arborescence de formes, chacune décorable |
| **Factory + Strategy** | `SearchStrategyFactory::create("titre")` → `make_unique<SearchByTitle>()` : la stratégie est choisie par une chaîne de configuration |
| **Command + Composite** | la macro-commande ci-dessus |

## Résumé

| Créationnels | Structurels | Comportementaux |
|---|---|---|
| **Singleton** — une seule instance, accès global | **Composite** — arborescence, traitement uniforme | **Observer** — notifications automatiques, dépendances 1-n |
| **Factory Method** — création sans classe exacte, nommage explicite | **Decorator** — ajout de responsabilités, alternative à l'héritage | **Strategy** — algorithmes interchangeables, choix à l'exécution |
| **Abstract Factory** — familles d'objets, cohérence garantie | | **Command** — requêtes-objets, undo/redo |

> [!important] Les trois principes à retenir
> 1. **Concevoir pour l'interface**, pas pour l'implémentation.
> 2. **Favoriser la composition** sur l'héritage.
> 3. **Programmer pour l'extension** — principe *Open/Closed*.
>
> Et l'avertissement final du cours : *les patterns ne sont pas des recettes magiques, ils sont à adapter au contexte.*

## Checkpoint

| Je sais… | ✔ |
|---|---|
| écrire un Singleton C++11 et citer ses trois défauts | |
| expliquer pourquoi Factory Method résout l'ambiguïté cartésien/polaire | |
| dire ce qu'Abstract Factory ajoute à Factory Method | |
| écrire un Composite récursif | |
| justifier Decorator par l'explosion combinatoire $2^n$ | |
| implémenter Observer avec `attach`/`detach`/`notify` et éviter la fuite | |
| remplacer un `switch` par Strategy | |
| implémenter undo avec Command, dans le bon ordre | |

## Liens

← [[CM5-acvl-conception]] · Suite → [[CM7-templates]] (généricité, la même flexibilité **à la compilation**) · [[CM3-operateurs]] pour `= delete` et `virtual` · [[CM8-gestion-ressources]] pour `unique_ptr`/`shared_ptr`/`weak_ptr` · Vue d'ensemble : [[CPPMA — MOC]]
