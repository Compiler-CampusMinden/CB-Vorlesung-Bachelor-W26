# L-Class: Überblick, Syntax und AST

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> L-Class erweitert Lispy um Klassen mit Feldern und Methoden. Eine Klasse wird mit `defc` definiert; ihre Felder sind `VarDecl` ohne Initialisierungsausdruck und ihre Methoden verwenden die bereits bekannte Form `defn`. Alle Member sind öffentlich zugänglich, und innerhalb einer Klasse müssen ihre Namen eindeutig sein.
>
> Eine Variablendefinition wie `(def p : Point)` erzeugt eine neue Instanz der Klasse. Dabei erhält jedes Feld den für seinen Typ festgelegten Defaultwert. Mit `(object Point (x 10))` lässt sich ebenfalls eine Instanz erzeugen; angegebene Felder erhalten die Werte ihrer Initialisierungsausdrücke, fehlende Felder ihre Defaultwerte.
>
> Der Ausdruck `(. p x)` liest ein Feld. Der Ausdruck `(. p m)` liefert dagegen einen an `p` gebundenen Methodenwert, den `((. p m))` aufruft. Innerhalb einer Methode erfolgt der Zugriff auf Member ausdrücklich über `this`, etwa mit `(. this x)`; ein bloßes `x` wird wie bisher als lexikalischer Name behandelt.
>
> Die konkrete Syntax erhält Regeln für Klassendefinitionen, Memberzugriffe, Objekterzeugung und Klassentypen. Im AST werden dafür insbesondere `ClassDecl`, `ClassType`, `ObjectExpr`, `ThisExpr` und `MemberAccessExpr` ergänzt. Ein Methodenaufruf benötigt keinen eigenen AST-Knoten: Er kombiniert einen `MemberAccessExpr` mit dem bereits vorhandenen `CallExpr`.
>
> </details>

## L-Class: Definition von Klassen

Mit L-Class erweitern wir unser Lispy um Klassen.

Klassen gruppieren Daten ("Felder" oder "Attribute" genannt) und Funktionen auf diesen Daten ("Methoden" genannt). Felder und Methoden fasst man oft unter dem Namen "Member" zusammen.

> [!TIP]
>
> ### Designentscheidung: Alles "public"
>
> In der Regel kommen noch Sichtbarkeiten hinzu, d.h. Member können beispielsweise "private" (von außerhalb nicht zugreifbar) sein oder "public" (entsprechend gekennzeichnete Member sind von außen zugreifbar).
>
> Bei uns in Lispy (und in Mini-C++) wird **alles "public"** sein, weshalb wir in Lispy auf eine entsprechende Auszeichnung verzichten. In Mini-C++ nutzen wir an einigen Stellen das Keyword `public`, um kompatibel mit dem echten C++ zu bleiben. In beiden Sprachen wird damit in der Toolchain einiges deutlich einfacher.

Mit dem Keyword `defc` können wir Klassen definieren:

``` clojure
(defc Point
    (def x : int)
    (defn m () : int (return 11)))
```

Über die Form `defc` definieren wir Klassen. Eine Klasse hat einen Namen und kann mehrere Felder und Methoden kapseln (muss aber nicht). Felder werden syntaktisch in Lispy über eine `VarDecl` **ohne Initialisierungsausdruck** modelliert. Für Methoden verwenden wir in Lispy die bereits vorhandenen Funktionsdefinitionen `FunDecl` noch einmal. Spezielle Sichtbarkeitsbezeichner gibt es in Lispy nicht, alles ist von außen sichtbar und aufrufbar.

Feldnamen müssen eindeutig sein. Methoden können in Lispy nicht überladen werden, d.h. die Funktionsnamen müssen ebenfalls eindeutig sein. Es wird zwischen Feldern und Methoden unterschieden, dennoch darf derselbe Name nicht sowohl für ein Feld als auch für eine Methode verwendet werden.

Im Beispiel ist `Point` eine Klasse mit einem Feld `x` (Integer) und einer Methode `m()`, die keine Parameter hat und einen Integerwert zurückliefert.

> [!IMPORTANT]
>
> ### Designentscheidung: Eindeutige Membernamen
>
> In Lispy müssen Member eindeutig am Namen erkannt werden können. Es darf also keine doppelten Namen geben, d.h. insbesondere kein Überladen von Methoden, und es kann kein Feld mit dem gleichen Namen wie eine Methode (und umgekehrt) geben.
>
> Das erleichtert das Handling später deutlich ...
>
> ### Designentscheidung: Keine Initialisierung für Felder
>
> In Lispy (und in Mini-C++) verzichten wir auf Initialisierungsausdrücke für Felder.
>
> Dadurch ist die Initialisierung etwas umständlicher, wenn man andere Werte als die Defaultwerte nutzen möchte: In Lispy muss man die `(object ...)`-Form (s.u.) bei der Objekterzeugung nutzen. In Mini-C++ existiert Zuweisung und man kann die Felder nach der Objekterzeugung einzeln nach Wunsch zuweisen.
>
> Aber es erspart auch einiges Kopfzerbrechen, in welchem Scope ein Initialisierungsausdruck nun ausgewertet werden muss. Vor allem später in L-Inherit, wo wir auch Felder der Basisklasse über Vererbung berücksichtigen müssen.
>
> ### Designentscheidung: Felder nicht vom selben Klassentyp
>
> In Lispy (und in Mini-C++) dürfen Felder nicht den Typ der Klasse haben, in der sie definiert werden.
>
> Wir haben nur den (impliziten) Defaultkonstruktor, der für jeden Typ den Defaultwert berechnet. Wenn das für ein Feld mit dem Klassentyp passieren würde, würden wir in eine Endlosschleife geraten:
>
> ``` clojure
> (defc Point
>     (def x : Point))
> ```
>
> Wenn hier für `x` der Defaultwert berechnet wird, muss ein `Point` erzeugt werden. Dazu muss dort ein `x` initialisiert werden, was einen `Point` braucht ...
>
> Deshalb verbieten wir das in unserer Sprache. Der Typchecker muss das später prüfen (dafür sparen wir uns das Hantieren mit der Rekursion).
>
> **Hinweis**: Damit haben wir nur unmittelbare Rekursion abgedeckt. Eine Rekursion über gegenseitige Referenz wie in
>
> ``` clojure
> (defc A
>     (def x : B))
>
> (defc B
>     (def x : A))
> ```
>
> ist mit diesem Beispiel aber nicht abgedeckt. Da wir in Lispy aber für Klassen weder Forwärtsdeklaration noch Hoisting einbauen, kann dieser Fall in der Praxis nicht vorkommen: Wenn die Definition von Klasse `A` verarbeitet/geprüft wird, ist `B` noch nicht bekannt ...

## L-Class: Instanzen von Klassen erzeugen (Konstruktoraufruf)

Klassen sind zunächst nur Strukturen mit Feldern und Methoden. Wir erzeugen Objekte und nutzen die Klassenstruktur als "Schablone", d.h. ein Objekt hat die in der Klasse angegebenen Felder und kennt die in der Klasse definierten Methoden.

``` clojure
(defc Point
    (def x : int)
    (defn m () : int (return 11)))


(def p : Point)     ;; Variable vom Typ Point - Konstruktoraufruf
(. p x)             ;; Zugriff auf das Feld x
((. p m))           ;; Aufruf der Methode m()
```

### Konstruktor: Defaultkonstruktor vom System (Interpreter)

Unsere Beispielklasse `Point` hat ein Feld `x` sowie eine Methode `m()`. Um eine Instanz dieser Klasse zu erzeugen, reicht es, eine Variable mit diesem Typ anzulegen: `p` ist eine Variable vom Typ `Point`. Dabei wird der **parameterlose Defaultkonstruktor** aufgerufen - dieser wird **automatisch** von unserem **Laufzeitsystem (Interpreter) bereitgestellt** und initialisiert jedes Feld mit dem zum Typ passenden Defaultwert.

> [!TIP]
>
> #### So ähnlich funktioniert das im echten C++ auch
>
> ``` cpp
> Point p;
> ```
>
> Dabei wird der parameterlose Konstruktor für `Point` verwendet. Wenn in `Point` kein solcher Konstruktor definiert wurde, wird C++ einen impliziten Defaultkonstruktor verwenden. Dabei werden Felder mit Klassentypen durch den Aufruf ihres parameterlosen Konstruktors initialisiert; für einfache Felder wie `int x` gibt es in C++ keinen definierten Defaultwert, d.h. diese erhalten dadurch bei dieser Form der Deklaration jedoch nicht automatisch den Wert 0.
>
> Lispy legt dagegen für **jeden** Feldtyp einen definierten Defaultwert fest.
>
> Es gibt in C++ noch viele weitere Formen, Konstruktoren zu definieren und aufzurufen. Zur Vereinfachung lassen wir es in Mini-C++ bei dieser einfachen Variante.

> [!TIP]
>
> #### Defaultwert bei Funktionstypen
>
> Da Felder Funktionstypen haben dürfen, kann `(def p : Point)` auch ein Funktionsfeld ohne explizite Initialisierung erzeugen. Welchen Wert bekommt es?
>
> In L-Fun hatten wir definiert:
>
> ``` java
> // InterpreterLfun
> @Override
> protected Value defaultFor(Type t) {
>     if (t == BuiltinType.VOID) return UnitVal.UNIT;
>     if (t instanceof FunType ft) return (NativeFunVal) _ -> defaultFor(ft.type());
>     return super.defaultFor(t);
> }
> ```
>
> Felder mit Funktionstypen bekommen also eine als Lambda-Ausdruck formulierte native Funktion, die alle Parameter "schluckt", nichts tut und den Defaultwert für den Rückgabetyp zurückliefert.

> [!IMPORTANT]
>
> ### Designentscheidung: Kein "new"
>
> In Lispy gibt es kein `new` wie in Java oder anderen objektorientierten Sprachen. Mit `(def p : Point)` wird eine neue Instanz von `Point` angelegt (mit Defaultwerten). Für andere Initialisierungen haben wir in Lispy die `(object ...)`-Form (s.u.).
>
> In C++ gibt es zwar ein `new`, und das ruft auch den jeweiligen Konstruktor auf. Aber es macht noch **mehr**: Es reserviert Speicher auf dem Heap (normalerweise leben die Objekte/Variablen wie `Point p;` auf dem Stack) und legt das neue Objekt dort an. Es kommt dann ein **Pointer** auf das Objekt zurück ... Wer von Java kommt: `new` ist hier ein "*falscher Freund*"!

### Zugriff auf Felder und Methoden

Jedes Objekt übernimmt die Struktur der Klasse. Es bekommt eine Liste mit Feldern, die in der Klasse deklariert sind, und es kennt die Methoden, wie sie in der Klasse deklariert sind.

Für den Zugriff nutzt man den `.`-Operator:

-   `(. p x)` greift auf das Feld `x` im Objekt `p` zu
-   `(. p m)` liefert die parameterlose Methode `m` aus der Klasse `Point` zurück
-   `((. p m))` ruft die parameterlose Methode `m` aus der Klasse `Point` auf dem Objekt `p` auf

Objekte haben also die in der Klasse definierte Struktur (Felder) und API (Methoden). Gleichzeitig bilden sie eine Art Namensraum um die Felder und Methoden herum. Jedes Objekt bekommt seinen eigenen Satz an Feldern, während die Methoden nur einmal pro Klasse existieren müssen.

Über Objekte kann man also komplexere Zustände modellieren.

> [!TIP]
>
> In (Mini-) C++ wären das `p.x` bzw. `p.m()` (Feldzugriff bzw. Methodenaufruf). `(. p m)` lässt sich nicht direkt nachbauen.

## L-Class: Zugriff auf Member in Methoden und äußere Namen

Klassen bilden ihren eigenen Namensraum mit eigenen Regeln für die Namensauflösung. Dies wird insbesondere bei L-Inherit (Vererbung) eine wichtige Rolle spielen.

Deshalb werden **Member nicht lexikalisch** aufgelöst.

``` clojure
(def y : int 9)

(defc Point
    (def x : int)
    (def y : int)
    (defn sum () : int
        (return (+ (. this x) y))))

(def p : Point)
((. p sum))
```

Für den Zugriff auf Member **innerhalb** von Methoden gibt es das Keyword `this`. Damit wird das **eigene Objekt** referenziert, d.h. zum Zugriff auf ein Feld `x` braucht man entsprechend `(. this x)`. Das funktioniert analog auch mit Methoden. Der Name `this` wird im Methodenkörper als besondere Bindung bereitgestellt. Welches Member `(. this x)` bezeichnet, wird dagegen über den Typ beziehungsweise die Klasse des Objekts bestimmt - nicht durch die gewöhnliche lexikalische Suche nach einer Variablen namens `x`.

Den Zugriff über das spezielle Keyword `this` nennt man auch "qualifiziert".

Nicht qualifizierte Namen, etwa das `y` in der Methode `sum()`, wird normal lexikalisch aufgelöst. Hier wird also **nicht** das Feld `y` gefunden, sondern nach einem Namen `y` im umgebenden Scope gesucht.

Die Verwendung von `this` außerhalb von Methoden-Scopes macht keinen Sinn und muss vom Typechecker geprüft werden.

> [!TIP]
>
> ### Designentscheidung: Memberzugriff immer qualifiziert
>
> In Sprachen wie Java und C++ gibt es ebenfalls das `this`, mit unterschiedlicher Syntax: Java hat `this.x`, in C++ wäre es `this->x`. Damit greift man wie in Lispy und Mini-C++ auf die Member der Klasse zu.
>
> Allerdings gibt es komplexere Auflöseregeln: Für unqualifizierte Namen in Methodenkörpern wird oft zunächst lokal im Methodenkörper gesucht, dann in der Klasse und erst dann im Definitionsscope der Klasse (und ggf. weiter aufwärts in der Scope-Hierarchie).
>
> Wir sparen in Lispy und Mini-C++ diese Unterscheidung und machen uns damit das Tooling einfacher: In einer Methode bedeutet
>
> -   `x`: Zugriff auf eine Variable `x`. Diese muss entweder lokal in der Methode oder im Scope, in dem die Klasse definiert wurde (und ggf. aufwärts in der Scope-Hierarchie), sichtbar sein. Kein Zugriff auf Feld gleichen Names (sofern existent).
> -   `(m)`: Aufruf einer Funktion `m()`. Diese muss entweder lokal in der Methode oder im Scope, in dem die Klasse definiert wurde (und ggf. aufwärts in der Scope-Hierarchie), sichtbar sein. Kein Aufruf einer Methode gleichen Names (sofern existent).
> -   `(. this x)`: Zugriff auf das Feld `x` der Klasse
> -   `(. this m)` Zugriff auf die Methode `m()` der Klasse
> -   `((. this m))` Aufruf der Methode `m()` der Klasse

## L-Class: Initialisieren von Objekten

Der Defaultkonstruktor im Interpreter weist jedem Feld einen Defaultwert zu, der für den jeweiligen Typ definiert wurde. Bei `int`-Feldern wäre dies beispielsweise der Wert `0`. Das ist nicht besonders praktisch, weil Lispy keine Zuweisung kennt und man entsprechend Objekte nach ihrer Konstruktion nicht mehr verändern kann.

Hier kommt die `(object ...)`-Form ins Spiel.

``` clojure
(defc Point
    (def x : int)
    (def y : int)
    (defn sum () : int
        (return (+ (. this x) (. this y)))))

(def p : Point (object Point (x 10) (y 2)))
((. p sum))

(+  (. (object Point (y 2))   y)
    (. (object Point (x 10))  y))       ;; 2
```

In Lispy erzeugt die `(object ...)`-Form das angegebene Objekt und initialisiert die angegebenen Felder mit den jeweiligen Ausdrücken. Es müssen nicht alle Felder angegeben werden, die fehlenden Felder werden bei der Objekterzeugung mit ihrem Defaultwert initialisiert. Die `(object ...)`-Form ist eine Expression und kann damit an der Position des Initialisierungsausdrucks bei der Variablendefinition verwendet werden, oder direkt in komplexeren Ausdrücken oder als Defaultwert für Funktionsparameter.

Es gibt folgende Rahmenbedingungen:

-   Es muss mindestens eine Initialisierung (Name, Ausdruck) angegeben werden
-   Es darf keine mehrfachen Initialisierungen geben: `(object Point (y 2) (y 4))` wäre ein Fehler
-   Die verwendeten Namen müssen zu Feldern in der Klasse passen
-   Die Typen der Initialisierungsausdrücke müssen zu den Feldtypen passen

## L-Class: Gebundene Methoden

Eine Klasse definiert die Struktur: Welche Felder werden gruppiert, welche Methoden gibt es? Ein Objekt vom Typ der Klasse bekommt eine Kopie der Felder, damit es seinen eigenen Zustand verwalten kann (Klassen-Felder kennen Lispy und Mini-C++ nicht).

Die Methoden braucht man aber nicht pro Objekt kopieren, es reicht, wenn diese einmal pro Klasse vorhanden sind. Beim Methodenzugriff `(. p f)` wird eine "bound method" (gebundene Methode) erzeugt: Ein Methodenzugriff liefert einen Funktionswert, der das empfangende Objekt als `this` festhält.

``` clojure
(defc Point
    (def x : int)
    (defn f () : int (return (. this x))))

(def p : Point (object Point (x 7)))
(def foo : (() -> int) (. p f))

(def q : Point (object Point (x 42)))
(def bar : (() -> int) (. q f))

;; (foo) == ((. p f)), (bar) == ((. q f))
(+ (foo) (bar))
```

                       +-----------------------------------------+
                       | Global Environment                      |
                       | Point -> ClassVal {x} {f}               |
                       | p     -> InstanceVal P  {x = 7}         |
                       | q     -> InstanceVal Q  {x = 42}        |
                       | foo   -> gebundene Methode (f, P)       |
                       | bar   -> gebundene Methode (f, Q)       |
                       +-----------------------------------------+
                              ^                            ^
                              |                            |
                Closure-Env der Methode f        Closure-Env der Methode f
                              |                            |
                   +---------------------+      +---------------------+
                   | foo: This-Scope     |      | bar: This-Scope     |
                   | this -> P           |      | this -> Q           |
                   +---------------------+      +---------------------+
                              ^                            ^
                              |                            |
                   +---------------------+      +---------------------+
                   | Aufruf von (foo)    |      | Aufruf von (bar)    |
                   | Param Scope         |      | Param Scope         |
                   | (keine Parameter)   |      | (keine Parameter)   |
                   +---------------------+      +---------------------+
                              ^                            ^
                              |                            |
                   +---------------------+      +---------------------+
                   | Body Scope von f    |      | Body Scope von f    |
                   | (. this x) -> 7     |      | (. this x) -> 42    |
                   +---------------------+      +---------------------+

                                  (+ 7 42) -> 49

Die Klasse `Point` hat das Feld `x` und die Methode `f()`.

Bei der Erzeugung von `p` wird die Feldliste kopiert und in `p` das `x` mit dem Wert `7` initialisiert. Analog für `q`, hier bekommt das lokale `x` den Wert `42`.

Die Objekte brauchen aber keine Kopie der Methoden! Es reicht, wenn sie ihre Klasse kennen. Für den Methodenzugriff `(. p f)` schaut man in der Klasse von `p`, also `Point`, nach und sucht dort nach der Methode `f()`. Wir kennen seit L-Fun die Interpretation von Funktionen - und Methoden sind zunächst nichts anderes als einfache Funktionen. D.h. wir können die gefundene Methode dann im Wesentlichen so interpretieren, wie wir es in L-Fun gewohnt sind.

Damit dabei aber der Zugriff auf `this` im Methodenkörper klappt, müssen wir zur Laufzeit wissen, was `this` bedeutet: Es bezieht sich ja auf unser Objekt `p` bei `(. p f)` bzw. auf das Objekt `q` bei `(. q f)` ...

Dazu wird nach dem Finden der Methode in der Klasse `Point` ein Funktionswert erzeugt, der das empfangende Objekt als `this` festhält und diese neue Funktion als "gebundene Methode" zurückgeliefert.

Wenn bei der Ausführung der gebundenen Methoden das `(. this x)` auftaucht, wird es lexikalisch aufgelöst. Damit hat man das jeweilige aufrufende Objekt, und kann dort in diesem Objekt das Feld `x` nachschlagen.

Damit kann man die gebundenen Methoden nahezu beliebig in Lispy herumreichen und zu einer späteren Zeit aufrufen. (**In C++ geht das leider nicht so einfach.**) Beispielsweise wurden oben zwei Variablen `foo` und `bar` definiert und als Werte wurden die gebundenen Methoden zugewiesen. Damit kann man beide Variablen aufrufen und hat in der Wirkung bei `(foo)` den Methodenzugriff `(. p f)` und bei `(bar)` den Methodenaufruf von `((. q f))`.

## L-Class: Kombination von Funktionen und Klassen

Damit lassen sich in Lispy "wilde" Sachen anstellen:

``` clojure
(defc Point
    (def x : (() -> int))
    (defn f () : (() -> int) (return (. this x))))

(defn wuppie () : int
    (return 42))

(def p : Point (object Point (x wuppie)))

;; (. p x)      ;; wuppie
;; (. p f)      ;; bound method
;; ((. p f))    ;; wuppie
;; (((. p f)))  ;; 42


(def foo : (() -> (() -> int)) (. p f))
((foo))  ;; 42
```

Felder können in Lispy auch einen Funktionstyp haben! `x` in `Point` ist vom Typ einer parameterlosen Funktion, die einen Integer zurückliefert. Die Methode `f()` in `Point` liefert eine solche Funktion zurück, indem es per `this` den Wert des Feldes `x` zurückgibt.

Entsprechend kann man in Lispy bei der Objekterzeugung mit `object` auch eine normale Funktion `wuppie()` als Initialisierung für das Feld `x` wählen.

Interessant sind jetzt die unterschiedlichen Zugriffe:

-   `(. p x)` greift auf das Feld `x` im Objekt `p` zu und liefert die Funktion `wuppie()` zurück.
-   `(. p f)` fragt die Methode `f()` auf dem Objekt `p` ab - `(. ...)` ist ja zunächst nur der Memberzugriff. Es kommt eine an `p` gebundene Methode zurück.
-   `((. p f))` ruft die Methode `f()` auf dem Objekt `p` auf und liefert über die gebundene Methode und `this` den Wert von Feld `x` im Objekt `p` zurück (also wieder die Funktion `wuppie()`)
-   `(((. p f)))` entspricht dem Funktionsaufruf von `wuppie()` und liefert die `42`.

Man sieht die gebundene Methode schön an der Signatur der Variablen `foo`: Sie ist vom Typ `(() -> (() -> int))`. `foo` ist also eine parameterlose Funktion, die eine ebenfalls parameterlose Funktion zurückliefert, die ihrerseits einen Integerwert ergibt. Genau das ist `(. p f)`! Wir greifen über `(. ...)` auf das Member `f` in `p` zu, finden die Methode `f()` in der Klasse `Point`, binden diese an `p` und liefern die damit erzeugte neue Funktion ("gebundene Methode") zurück. Diese neue Funktion ist `(. p f)`, also eine parameterlose Funktion, die beim Aufruf eine parameterlose Funktion erzeugt (nämlich die in `x` für das Objekt `p` gespeicherte Funktion zurückliefert), deren Ergebnis wiederum ein Integerwert ist.

## L-Class: Konkrete Syntax

Wie immer ergänzen wir die bisherige konkrete Syntax mit den neuen Regeln:

``` ebnf
eform  ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT    ::= [0-9]+
---
eform  ::= '(' '*' eform eform+ ')' | '(' '/' eform eform+ ')' | '(' '-' eform ')'
---
eform  ::= ID
sform  ::= eform
         | '(' 'def' ID ':' type eform? ')'
         | '(' 'let' '(' ltBdg* ')' sform+ ')'
ltBdg  ::= '(' ID ':' type eform? ')'
type   ::= 'int'
ID     ::= [a-zA-Z][a-zA-Z_0-9]*
---
eform  ::= 'true' | 'false'
eform  ::= '(' '<' eform eform ')' | '(' '>' eform eform ')' | '(' '==' eform eform ')' | '(' '!=' eform eform ')'
sform  ::= '(' 'if' eform sform+ elseb? ')' | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb  ::= '(' 'else' sform+ ')'
type   ::= 'bool'
---
eform  ::= '(' eform eform* ')'
sform  ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
         | '(' 'return' eform ')'
param  ::= '(' ID ':' type eform? ')'
type   ::= 'void' | '(' '(' type* ')' '->' type ')'
---

eform  ::= '(' '.' 'this' ID ')' | '(' '.' eform ID ')'
         | '(' 'object' ID fdInit+ ')'
sform  ::= '(' 'defc' ID member* ')'
member ::= '(' 'def' ID ':' type ')' | '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
fdInit ::= '(' ID eform ')'
type   ::= ID

lclass ::= sform* EOF
```

### Klassendefinition

Eine Klasse hat einen Namen und eine (ggf. leere) Liste mit Members (Felder und Methoden). Die Definition erfolgt mit der `defc`-Form.

Felder haben in Lispy und Mini-C++ nur einen Namen und einen Typ, aber keinen Initialisierungsausdruck.

Methoden sind in Lispy und Mini-C++ syntaktisch zunächst nur Funktionen, die in einer Klasse definiert werden.

Klassendefinitionen sind Statements (`sform`) und können damit überall auftreten, wo `sform` erlaubt ist. Beispielsweise in einer Funktion:

``` clojure
(defn makeValue () : int
    (defc Local
        (def value : int))
    (def p : Local (object Local (value 23)))
    (return (. p value)))

(makeValue)
```

### Klassentyp

Der Name einer Klasse bildet einen neuen Typ, d.h. der Name einer Klasse darf an Stellen auftauchen, wo ein Typ erwartet wird.

### Memberzugriffe

Der Zugriff auf Member erfolgt **innerhalb von Methoden** über `this`: `'(' '.' 'this' ID ')'`. Dabei ist der angegebene Name das gewünschte Member (Feld, Methode) der Klasse.

Für Variablen von einem Klassentyp, etwa `(def p : Point)` erfolgt der Zugriff auf Member ebenfalls über die `(. ...)`-Form: `'(' '.' eform ID ')'`, also beispielsweise `(. p x)`.

Beide Formen sind Expressions, liefern bei der Auswertung also einen Wert.

### Objektinitialisierung

In Lispy können mit der `(object ...)`-Form neue Objekte erzeugt werden. Dazu muss der Klassenname angegeben werden und eine Folge von Name-/Initialisierungsausdruck-Paaren. Auch diese Form ist eine Expression.

## L-Class: Abstrakte Syntax

Wir ergänzen für den AST wie gewohnt die abstrakte Syntax:

``` ebnf
Expr   = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr   = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr   = VarExpr(String)
Stmt   = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type   = IntType
---
Expr   = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr) | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt   = IfStmt(Expr, BlockStmt, BlockStmt) | TimesStmt(Expr, String, BlockStmt)
Type   = BoolType
---
Expr   = CallExpr(Expr, [Expr])
Stmt   = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt)
Type   = VoidType | FunType([Type], Type)
---

Expr   = MemberAccessExpr(Expr, String) | ThisExpr()
Expr   = ObjectExpr(ClassType, [(String, Expr)])  // L-Class only
Stmt   = ClassDecl(String, [VarDecl], [FunDecl])
Type   = ClassType(String)

Lclass = [Stmt]
```

### Klassendefinition

Für die Klassendefinition erzeugen wir uns ein `ClassDecl`-Statement. Dieses kennt den Namen der Klasse.

Die Felder modellieren wir im AST als Liste von `VarDecl`, letztlich sind Felder nur Variablen in einer Klasse. Der Parser prüft über die Grammatik, dass es keine Initialisierungsausdrücke gab.

Die Methoden bilden wir im AST als Liste von Funktionen ab.

### Klassentyp

Der Name einer Klasse bildet einen neuen Typ. Der Parser "weiß", wo in der Eingabe ein Typ erwartet wird. Wenn dies ein Name (`ID`) ist, kann der Parser jetzt den `ClassType`-Knoten im AST einbauen und den Namen festhalten. Für die bisher verwendeten eingebauten Typen wie `int` ändert sich dadurch nichts.

### Memberzugriffe

Wir definieren `this` als eigene Expression, die `ThisExpr`. Damit können wir dann den Memberzugriff uniform als `MemberAccessExpr(Expr, String)` definieren. Die `Expr` ist ein Ausdruck, der dann `this` oder `p` ergeben könnte (also das Objekt), und der String ist der Membername.

Damit können wir auf Felder zugreifen: `(. p x)` ist `MemberAccessExpr(VarExpr("p"), "x")`, `(. this x)` wäre im AST eine `MemberAccessExpr(ThisExpr, "x")`.

Der Zugriff auf Methoden ist prinzipiell damit ebenfalls abgebildet. Bei der Auswertung der `MemberAccessExpr` kommt dann etwas zurück, was **aufgerufen** werden kann. In der Regel hat deshalb man für einen Aufruf einer parameterlosen Methode wie `((. p f))` den Knoten `CallExpr(MemberAccessExpr(VarExpr("p"), "f"), [])` im AST.

> [!TIP]
>
> #### Anmerkung zu "this": konkrete vs. abstrakte Syntax
>
> In der konkreten Syntax haben wir formuliert `eform ::= '(' '.' 'this' ID ')'`. Damit darf syntaktisch ein `this` nur innerhalb einer Dot-Expression vorkommen.
>
> Im AST heben wir mit `Expr = ThisExpr()` das `this` auf die Ebene einer eigenständigen Expression, die auch außerhalb einer Dot-Expression (im AST als `MemberAccessExpr`) vorkommen *könnte*.
>
> Dieser scheinbare Widerspruch birgt aber Vorteile.
>
> Prinzipiell könnten wir auch in der konkreten Syntax `this` als eigenständige Expression formulieren. Dann müssten wir später noch stärker prüfen, wo überall `this` verwendet wurde - es ist ja nur im Methoden-Scope erlaubt und macht auch nur in Dot-Expressions Sinn. Durch die Einschränkung `eform ::= '(' '.' 'this' ID ')'` haben wir bereits im Parser geprüft, dass es `this` zumindest nur in einer Dot-Expression vorkommt - alles andere würde der Parser zurückweisen. Die Verwendung im Methoden-Scope ist über Syntax-Regeln nur schlecht zu beschreiben, weshalb wir diese Prüfung dem Typechecker überlassen.
>
> Damit kann nach dem Parser die scheinbar freie `ThisExpr` eben nicht überall auftauchen, wo `Expr` erlaubt ist, sondern praktisch nur als Receiver in einer `MemberAccessExpr`. Damit ersparen wir uns "Verrenkungen" bei der Definition von `MemberAccessExpr` und können als Receiver einfach `Expr` setzen.

### Objektinitialisierung

Für die `(object ...)`-Form definieren wir die neue `ObjectExpr`. Diese speichert den angegebenen Klassentyp sowie eine Liste mit Name-/Ausdruck-Paaren für die Feldinitialisierung.

## L-Class: Erweiterung der Pipeline für L-Class

-   ANTLR-Grammatik ergänzen
-   `class LispyAstBuilderLclass extends LispyAstBuilderLfun` plus neue AST-Klassen
-   `class NameResolverLclass extends NameResolverLfun`
-   `class TypeCheckerLclass extends TypeCheckerLfun`
-   `class InterpreterLclass extends InterpreterLfun`

## Wrap-up

-   `defc` bündelt Felder und Methoden
-   `(def p : Point)` erzeugt eine Instanz (Defaultwerte)
-   `(object Point (x 10))` erzeugt eine Instanz und setzt angegebene Felder (übrige Felder behalten Defaultwerte)
-   `(. p x)` liest ein Feld
-   `(. p m)` liefert eine an `p` gebundene Methode
-   `((. p m))` ruft gebundene Methode auf
-   innerhalb der Methode bezeichnet `this` das gebundene Objekt
-   AST kombiniert für Methodenaufrufe `MemberAccessExpr` und `CallExpr`.

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> In ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 12 "Classes" nachlesen. Wir werden allerdings einige Stellen etwas anders handhaben als im Buch.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann Klasse, Instanz, Feld und Methode anhand eines Lispy-Beispiels voneinander unterscheiden.
> -   k2: Ich kann erklären, warum `(. p m)` einen Methodenwert liefert, während `((. p m))` die Methode aufruft.
> -   k2: Ich kann erklären, warum `x` und `(. this x)` innerhalb einer Methode unterschiedliche Namen beziehungsweise Member bezeichnen können.
> -   k3: Ich kann für kurze Programme die Feldwerte nach einer Defaultkonstruktion oder einer `(object ...)`-Initialisierung bestimmen.
> -   k3: Ich kann Klassendefinitionen, Objekterzeugungen und Memberzugriffe den vorgesehenen AST-Knoten zuordnen.
> -   k4: Ich kann an einer gegebenen Klassen- und Objekterzeugung prüfen, ob Membernamen und Feldinitialisierungen die Sprachregeln von L-Class erfüllen.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Ein Zeichen mehr - ein anderer Wert**
>
> Gegeben sei:
>
> ``` clojure
> (defc Counter
>     (def n : int)
>     (defn read () : int
>         (return (. this n))))
>
> (def c : Counter (object Counter (n 8)))
> ```
>
> Ordnen Sie `(. c n)`, `(. c read)` und `((. c read))` jeweils zu: Feldwert, gebundener Methodenwert oder Ergebnis eines Methodenaufrufs. Welche der drei Formen hat/haben den Wert `8`? Skizzieren Sie für `((. c read))` die äußersten AST-Knoten.
>
> **Gleichnamig, aber nicht dasselbe**
>
> Gegeben sei:
>
> ``` clojure
> (def x : int 100)
>
> (defc Box
>     (def x : int)
>     (defn value () : int
>         (return (+ x (. this x)))))
>
> (def b : Box (object Box (x 7)))
> ((. b value))
> ```
>
> Welche beiden Werte gehen in die Addition ein, und welches Ergebnis entsteht? Ändern Sie nur den Rückgabeausdruck so, dass ausschließlich das Feld `x` der Instanz zweimal addiert wird. Erklären Sie dabei den Unterschied zwischen dem bloßen Namen `x` und `(. this x)`.
>
> **Konkrete Syntax und AST aufeinander abstimmen**
>
> Die AST-Regeln enthalten `ThisExpr()` und `MemberAccessExpr(Expr, String)`. Die konkrete Grammatik enthält dagegen als Sonderfall `'(' '.' 'this' ID ')'`.
>
> Diskutieren Sie zwei Möglichkeiten: Soll `this` eine eigenständige Expression sein, oder darf es ausschließlich innerhalb dieses Memberzugriffs vorkommen? Welche konkrete Grammatikregel beziehungsweise welche Aufgabe für den AST-Builder folgt aus Ihrer Entscheidung? Zeigen Sie anschließend den AST für `(. this x)`.
>
> </details>

------------------------------------------------------------------------

> [!NOTE]
>
> <details >
> <summary><strong>👀 Quellen</strong></summary>
>
> <div id="refs" class="references csl-bib-body hanging-indent">
>
> <div id="ref-Nystrom2021" class="csl-entry">
>
> Nystrom, R. 2021. *Crafting Interpreters*. Genever Benning. <https://github.com/munificent/craftinginterpreters>.
>
> </div>
>
> </div>
>
> </details>

------------------------------------------------------------------------

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, this work is licensed under CC BY-SA 4.0.

<blockquote><p><sup><sub><strong>Last modified:</strong> 2555962 2026-12-31 lecture: add l-class (intro) (#493)<br></sub></sup></p></blockquote>
