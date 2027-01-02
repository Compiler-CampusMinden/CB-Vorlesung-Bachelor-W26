# L-If: Typen und Typechecker

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Der Typechecker ist ein zentraler Bestandteil der semantischen Analyse und prüft die Typkorrektheit eines Programms **vor der Ausführung**. Während die Syntaxanalyse (Lexer/Parser) sicherstellt, dass ein Programm syntaktisch korrekt ist, überprüft der Typechecker, ob es auch semantisch sinnvoll ist - etwa ob Variablen vor ihrer Nutzung deklariert sind, ob Operationen auf den richtigen Typen angewendet werden oder ob Bedingungen gültige Typen haben.
>
> Dazu nutzt der Typechecker **Symboltabellen**, die vom Nameresolver vorbereitet wurden, um Bezeichner an ihre Deklarationen zu binden. Diese Tabellen sind hierarchisch organisiert, um verschachtelte Scopes (z.B. Blöcke oder Funktionen) abzubilden. Der Typechecker traversiert den AST und prüft jeden Ausdruck und jedes Statement auf Typkonsistenz, indem er Regeln wie "Addition erwartet zwei Integer" oder "Vergleiche erwarten Integer" anwendet.
>
> Ein zentrales Konzept ist die algorithmische Umsetzung von Typurteilen (z.B. $\Gamma \vdash e : \tau$), die der Typechecker in Java als Funktion `check(Expr)` implementiert. Dabei wird für jeden Ausdruck der Typ berechnet und im Sidetable (`sema.types`) gespeichert, um ihn später im Interpreter zu nutzen. Besonders wichtig ist die Entscheidung für "Truthiness" bei Bedingungen: Statt strikt `bool` zu verlangen, akzeptiert der Typechecker jeden Typ und überlässt die Interpretation dem Interpreter - ähnlich wie in C, wo `0` als `false` und alle anderen Werte als `true` gelten.
>
> Der Typechecker arbeitet als zusätzlicher AST-Pass zwischen Nameresolver und Interpreter und stellt sicher, dass nur typkorrekte Programme weiterverarbeitet werden. Er prüft nicht nur Ausdrücke (z.B. Literale, Variablen, arithmetische Operationen), sondern auch Statements wie `if` oder `VarDecl`. Für letztere wird etwa geprüft, ob der Initialisierungsausdruck zum deklarierten Typ passt. Fehler werden sofort gemeldet, sodass der Interpreter keine Laufzeitfehler mehr verarbeiten muss.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/7IkHLaZO6vU)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-if-typen-und-typechecker/9c3ba92b8939de14b015e7181b1b9979)\]
>
> </details>

## Vom Laufzeitfehler zur statischen Prüfung

<div data-align="center">

Was passiert bei `true + 1`?

</div>

Bis L-Var war jeder Ausdruck ganzzahlig. Mit L-If kommen Booleans hinzu. Damit entstehen neue mögliche Fehler:

``` clojure
(+ true 1)      ;; Addition erwartet Zahlen
(< 1 false)     ;; Vergleich erwartet Zahlen
(== 1 true)     ;; Gleichheit erlaubt keine gemischten Typen
```

Der Interpreter könnte diese Fehler beim Ausführen entdecken, also zur **Laufzeit** einen Fehler werfen. Ein Typechecker soll sie **vor der Ausführung** melden.

Der Typechecker ergänzt den Interpreter um eine **statische Typprüfung**. Er führt (wie der Nameresolver) das Programm nicht aus, sondern untersucht seine Struktur und die Typen seiner Ausdrücke.

## Typen von Ausdrücken berechnen

Der Typechecker ist eine Funktion zum Prüfen von Ausdrücken:

$$\Gamma \vdash e : \tau
\qquad
\qquad
\text{check}(e) = \tau$$

$\text{check}(e)$ ermittelt den Typ $\tau$ des Ausdrucks $e$ und liefert ihn zurück.

Beispiel: Wenn `x` im aktuellen Kontext als `int` deklariert ist, liefert `check(x)` den Typ `int`.

Das entspricht dem Ergebnis dem "Typisierungsurteil" $\Gamma \vdash x : \texttt{int}$: Unter den Annahmen im Kontext $\Gamma$ hat der Ausdruck $x$ den Typ $\texttt{int}$.

Dabei steht $\Gamma$ für den Kontext, in dem `x` deklariert ist. Unser Typechecker nutzt dafür die vom Nameresolver gespeicherte Auflösung von `x` auf seine `VarDecl` und liest daraus den deklarierten Typ.

Die Funktion `check()` ist also die **algorithmische Umsetzung der Ableitung**: Sie prüft, ob sich das Urteil herleiten lässt, und gibt den ermittelten Typ zurück. Falls nicht, wirft sie einen Fehler.

> [!TIP]
>
> Wir führen ein analoges Typisierungsurteil auch für Statements ein:
>
> $$\Gamma \vdash s : \text{ok}$$
>
> "Unter den Annahmen im Kontext $\Gamma$ ist die Anweisung $s$ korrekt (valide) typisiert."
>
> Statements haben keinen Typ, aber wir können prüfen, ob die Elemente im Statement korrekt und zueinander passend typisiert sind.

Damit lassen sich typische Regeln in Lispy formulieren (Auswahl):

$$\frac{
\Gamma \vdash e_1 : \texttt{int}
\qquad
\Gamma \vdash e_2 : \texttt{int}
}{
\Gamma \vdash (+\ e_1\ e_2) : \texttt{int}
}
\qquad
\frac{
\Gamma \vdash e_1 : \texttt{int}
\qquad
\Gamma \vdash e_2 : \texttt{int}
}{
\Gamma \vdash (-\ e_1\ e_2) : \texttt{int}
}$$

Addition und Subtraktion sind (wie auch Multiplikation und Division, hier nicht gezeigt) für Integer-Ausdrücke zugelassen und liefern einen Integerwert zurück.

$$\frac{
\Gamma \vdash e_1 : \texttt{int}
\qquad
\Gamma \vdash e_2 : \texttt{int}
}{
\Gamma \vdash (<\ e_1\ e_2) : \texttt{bool}
}
\qquad
\frac{
\Gamma \vdash e_1 : \texttt{int}
\qquad
\Gamma \vdash e_2 : \texttt{int}
}{
\Gamma \vdash (>\ e_1\ e_2) : \texttt{bool}
}$$

Die Vergleichsoperatoren können auf Integer-Ausdrücke angewendet werden und liefern einen booleschen Wert.

$$\frac{
\Gamma \vdash e_1 : \tau
\qquad
\Gamma \vdash e_2 : \tau
}{
\Gamma \vdash (==\ e_1\ e_2) : \texttt{bool}
}
\qquad
\frac{
\Gamma \vdash e_1 : \tau
\qquad
\Gamma \vdash e_2 : \tau
}{
\Gamma \vdash (!=\ e_1\ e_2) : \texttt{bool}
}$$

Die Operatoren `==` und `!=` können angewendet werden, wenn beide Operanden denselben Typ haben. Das Ergebnis ist immer `bool`.

Für Variablen könnte man schreiben:

$$\frac{
x : \tau \in \Gamma
}{
\Gamma \vdash x : \tau
}$$

Der Kontext $\Gamma$ entspricht hier konzeptionell den Informationen über Bindungen, die unser Nameresolver bereitstellt. Der Typechecker wird auf genau diese Information in `sema.decls` zugreifen.

Und für die Verzweigung mit `if`/`else`:

$$\frac{
\Gamma \vdash e : \texttt{bool}
\qquad
\Gamma \vdash s_1 : \text{ok}
\qquad
\Gamma \vdash s_2 : \text{ok}
}{
\Gamma \vdash \texttt{(if } e\;\; s_1 \texttt{ (else } s_2 \texttt{))} : \text{ok}
}$$

Damit würden wir fordern: Die Bedingung muss vom Typ `bool` sein, und beide Zweige des `if` müssen zu validen Typen evaluieren. Eigentlich könnte man hier noch strenger sein und fordern, dass beide denselben Typ ergeben müssen - das würde vor allem dann eine Rolle spielen, wenn man `if` als Expression betrachten würde. Wir behandeln es als Statement, also haben wir kein Ergebnis und wir können etwas entspannter sein ... Wir werden weiter unten sogar noch sehen, dass wir der Tradition der Programmiersprache C folgen und auch für die Bedingung entspannter sind: **Bei uns in Lispy muss sie einfach nur valide sein, der Interpreter entscheidet später dann über dem konkreten Wert die "*Truthiness*" des Werts**. D.h. es gilt für Lispy:

$$\frac{
\Gamma \vdash e : \text{ok}
\qquad
\Gamma \vdash s_1 : \text{ok}
\qquad
\Gamma \vdash s_2 : \text{ok}
}{
\Gamma \vdash \texttt{(if } e\;\; s_1 \texttt{ (else } s_2 \texttt{))} : \text{ok}
}$$

> [!IMPORTANT]
>
> ### Ableitung aus dem Kontext $\Gamma$ und die Methode `check()`
>
> Die Funktion `check()` in unserem Typechecker bringt den Kontext $\Gamma$ quasi mit, bzw. genauer: Sie holt sich den Kontext (Symboltabellen, Scopes, Deklarationen) aus dem Sidetable. Gleichzeitig führt sie das Typurteil und die Ableitung aus bzw. wirft einen Fehler.
>
> Statt
>
> $$\Gamma \vdash e : \tau$$
>
> könnte man also in unserem Fall auch direkt
>
> $$\text{check}(e) = \tau$$
>
> schreiben ...
>
> Die Ableitung steht "unter dem Strich": Wenn die Teile über dem Strich gelten, dann kann man das Urteil unter dem Strich ableiten, d.h. diese Aussage gilt dann ebenfalls. Wenn über dem Strich nichts steht, dann gilt die Ableitung immer.
>
> Die Bestandteile einer Typisierungsregel kann man benennen:
>
> -   **Typisierungsurteil**: $\Gamma \vdash e : \tau$ und $\Gamma \vdash s : \text{ok}$
> -   **Prämisse**: der Teil über dem Strich (Voraussetzung)
> -   **Konklusion**: der Teil unter dem Strich (Schlussfolgerung)
> -   **Inferenzregel**: gesamte Typisierungsregel

> [!TIP]
>
> ### Closed-World-Assumption
>
> Wir haben hier eine deklarative Definition eines Typsystems. Die Regeln legen fest, welche Urteile ableitbar sein. Das ist im Prinzip so ähnlich wie die Closed-World-Assumption in der klassischen Logik und in der Typtheorie: Was nicht explizit aufgeschrieben ist bzw. sich nicht aus den Fakten und Regeln ableiten lässt, gilt nicht. In der Typtheorie würde man es eher so formulieren: Ein Ausdruck ist typisierbar, wenn sich sein Typ nach den Regeln des Typsystems herleiten lässt.
>
> Wenn wir also für einen Ausdruck keinen Typ ableiten können, haben wir einen Fehler im geprüften Code gefunden.

> [!TIP]
>
> ### Truthiness
>
> In C gilt: Bei Bedingungen oder allgemein in booleschen Kontexten ist zunächst jeder Typ zulässig. Der Interpreter entscheidet zur Laufzeit über "wahr" oder "falsch". In C wird beispielsweise der Integerwert `0` als `false` interpretiert, alle anderen Integerwerte als `true`.
>
> Analog wird in vielen Sprachen der leere String oder die leere Liste/Map als `false` interpretiert, sonst `true`.
>
> Und natürlich ist `true` selbst "truthy", d.h. wird als "wahr" interpretiert (und `false` als "falsch").

## Vom Typ eines Ausdrucks zur Gültigkeit eines Programms

Nicht jede Stelle verlangt denselben Typ. Bei der Initialisierung von Variablen (in Lispy und Mini-C++) und in der Zuweisung in Mini-C++ müssen linker und rechter Typ zusammenpassen:

``` clojure
(def x : int true)      ;; Fehler (Lispy)
```

``` cpp
int x = true;           // Fehler (C++)
x = false;              // Fehler (C++)
```

Unter bestimmten Bedingungen können wir aber auch andere Typen als `bool` in einem booleschen Kontext akzeptieren, so lange wir daraus sogenannte "*truthy*/*falsy*"-Werte bestimmen können:

``` cpp
if (0) { ... }          // Truthiness in C++
while (x) { ... }       // Truthiness in C++
```

bzw. in unserem Lispy:

``` clojure
(if 0 ...)              ;; Truthiness in Lispy
```

Das ist eine wichtige Sprachdesign-Entscheidung:

-   Strikte boolesche Bedingungen: `if`/`while` verlangen `bool`, vs.
-   Truthiness wie in C: Jede Bedingung ist zulässig; der Interpreter entscheidet zur Laufzeit über "wahr" oder "falsch".

In Lispy (und auch Mini-C++) implementieren wir die zweite Variante: `check(cond)` prüft den Ausdruck, aber nicht, ob sein Typ `bool` ist.

## Der Typechecker als weiterer AST-Pass

Der Typechecker ist ein weiterer AST-Pass und fügt sich zwischen dem Nameresolver und dem Interpreter ein:

    Quelltext
      -> Parser
      -> AST
      -> NameResolver
      -> Typechecker
      -> Interpreter

Der Typechecker traversiert wie Nameresolver und Interpreter den AST, aber mit einem anderen Ziel:

-   Der Nameresolver ordnet Variablenausdrücken Deklarationen zu.
-   Der Typechecker ermittelt und prüft Typen.
-   Der Interpreter berechnet zur Laufzeit Werte.

Der Typechecker arbeitet dabei auf drei Ebenen:

1.  `check(Stmt)`: prüft Statements, etwa Deklarationen und Zuweisungen.
2.  `check(Expr)`: berechnet den Typ eines Ausdrucks und liefert ihn zurück.
3.  `check(Type)`: prüft den Typ (eingebaute Typen, Klassentypen) und liefert ihn zurück.

``` java
public class TypeCheckerLif {
    protected SemaInfo sema;
    protected Scope scope;

    public SemaInfo check(List<Stmt> stmts, SemaInfo semaInfo) {
        sema = semaInfo;
        stmts.forEach(this::check);
        return sema;
    }

    // protected void check(Stmt stmt)
    // protected Type check(Expr expr)
    // protected Type check(Type type)
}
```

Das sieht unspektakulär aus und erinnert nicht zufällig an den Nameresolver ...

Auch hier bekommen wir ein Sidetable-Objekt und merken es uns. Auch hier haben wir einen aktuellen Scope, nur dass wir diesen hier nicht selbst auf- und abbauen, sondern die vom Nameresolver berechneten Symboltabellen gezielt abfragen und in `scope` einsetzen. ... Und dann laufen wir über alle Statements und prüfen diese und liefern das Sidetable-Objekt angereichert mit neuen Informationen wieder zurück.

## Prüfen von Ausdrücken (Ausschnitt)

Nachfolgend ist `check(Expr)` in Ausschnitten dargestellt. Aus Gründen der Übersichtlichkeit sind einige Expressions nicht gezeigt. Für einen funktionierenden Typechecker müssen diese natürlich noch ergänzt werden, was als kleine Übung bleibt (Challenge/Hausaufgabe).

``` java
protected Type check(Expr expr) {
    Type type = switch (expr) {
            case IntLiteral _ -> INT;
            case AddExpr(var l, var r) -> {
                Type t1 = check(l);  Type t2 = check(r);
                if (t1 == INT && t2 == INT) yield INT;
                throw new RuntimeException("unexpected type");
            }
            case VarExpr e -> {
                Stmt d = sema.decls.get(e).decl();
                if (d instanceof VarDecl v) yield v.type();
                throw new RuntimeException("variable expected");
            }
            default -> throw new RuntimeException("unexpected expression");
        };
    sema.types.put(expr, type);
    return type;
}
```

### Prüfen einer Addition

Für die Addition hatten wir definiert:

$$\frac{
\Gamma \vdash e_1 : \texttt{int}
\qquad
\Gamma \vdash e_2 : \texttt{int}
}{
\Gamma \vdash (+\ e_1\ e_2) : \texttt{int}
}$$

Entsprechend prüfen wir in `check()` für die `AddExpr` beide Operanden: Beide müssen vom Typ `int` sein. Das Ergebnis der Addition ist dann selbst vom Typ `int`.

### Prüfen einer Variablen

Beim Typprüfen einer Variablen muss der Typechecker wissen, **welche Deklaration** gemeint ist. Der Nameresolver hatte für jede `VarExpr` in `sema.decls` die passende Deklaration gespeichert (den AST-Knoten der Deklaration).

Der Typechecker liest diese Zuordnung aus und liefert den dort deklarierten Typ zurück.

Wir müssen also die Namensauflösung nicht wiederholen! Und wir speichern für jeden AST-Knoten einer Expression den berechneten Typ im Sidetable `sema.types` - auf diese Weise können wir später einfach wieder darauf zugreifen.

**Der Side-Table ist in unserem Fall das gemeinsame Gedächtnis der Compiler-Pässe.**

### Ergänzung des Sidetables

Wir speichern für jede Expression den berechneten Typ im Sidetable. Dazu müssen wir unsere Klasse `SemaInfo` ein wenig anpassen:

``` java
public class SemaInfo {
    public Map<Stmt, Scope> scopes = new IdentityHashMap<>();
    public Map<Expr, Resolution> decls = new IdentityHashMap<>();

    public Map<Expr, Type> types = new IdentityHashMap<>(); // NEU

    public Scope globalScope = new Scope();
    public Env globalEnv = new Env();
}
```

## Prüfen der Statements (Ausschnitt)

Nachfolgend ist `check(Stmt)` teilweise dargestellt. Aus Gründen der Übersichtlichkeit sind einige Statements nicht gezeigt. Für einen funktionierenden Typechecker müssen diese natürlich noch ergänzt werden, was als kleine Übung bleibt (Challenge/Hausaufgabe).

``` java
protected void check(Stmt stmt) {
    scope = sema.scopes.get(stmt);

    switch (stmt) {
        case ExprStmt(var e) -> check(e);

        case BlockStmt(var s) -> s.forEach(this::check);

        case IfStmt(var cond, var thenbranch, var elsebranch) -> {
            check(cond); // truthy like in c
            check(thenbranch);
            check(elsebranch);
        }

        default -> throw new RuntimeException("unexpected statement");
    }
}
```

Wir werden später in L-Fun und L-Class für jedes Statement den Scope wissen wollen, in dem dieses gilt. Wir holen deshalb im Dispatch über die Statements zuerst den jeweiligen Scope aus dem Sidetable und setzen in im Feld `scope` ein. Diese Information hatte der Nameresolver berechnet, wir rufen sie hier nur ab.

Jedes Statement und jede Expression muss geprüft werden, entsprechend rufen wir die Methode `check()` für alle relevanten Bestandteile der `Stmt`-Knoten auf.

> [!TIP]
>
> ### Truth vs. Truthiness
>
> Die Bedingung im `if` ist üblicherweise von Typ `bool`.
>
> Wir könnten entsprechend hier im Typechecker darauf bestehen, dass hier bei `check(cond)` ein `BuiltinType.BOOL` zurück kommt.
>
> In C und einigen anderen Sprachen reicht die sogenannte "*Truthiness*": Es reicht, wenn wir einen Wert von einem bekannten Typ bekommen. Wir entscheiden zur Laufzeit, ob dieser Wert als "*truthy*" zu lesen ist. Beispielsweise können in C Integerwert ungleich `0` im booleschen Kontext als `true` interpretiert werden (und der Wert `0` wird als `false` interpretiert). Ähnliches findet man in vielen Sprachen in Bezug auf Listen oder Strings: Der leere String oder die leere Liste wird als `false` interpretiert, sonst `true`.
>
> Wir werden in Lispy (und in Mini-C++) diesen Weg gehen. Deshalb prüfen wir die Bedingung im `if` oder `while` nicht auf den konkreten Typ, sondern nur auf das Vorhandensein eines Typs, und überlassen dem Interpreter die Entscheidung über "wahr" und "falsch".

## Prüfen des Typs

Wir haben noch die Funktion zum Prüfen eines Typs an sich:

``` java
protected Type check(Type type) {
    return type; // nothing to do here
}
```

In L-If brauchen wir noch nichts tun. Wir kennen nur die eingebauten einfachen (manchmal auch "primitiv" genannten) Typen `int` und `bool`:

``` java
public enum BuiltinType implements Type {
    INT,
    BOOL
}
```

**Spoiler**: Später werden wir in L-Class Klassen in Lispy definieren können. Diese bilden Typen - die aus der Gastsprache kommen. Dann müssen wir schauen, ob der verwendete Name tatsächlich bekannt ist und einer Klasse entspricht ...

## Was müssen wir noch alles prüfen?

-   Zuweisungen (Mini-C++): Der Typ des rechten Ausdrucks muss zum deklarierten Typ der Variablen passen.
-   Initialisierungen: Der Initialisierungsausdruck einer `VarDecl` muss zum deklarierten Typ passen.
-   Schleifenvariable von `times`: Unser Nameresolver bindet sie als `int`. Der Typechecker prüft den Zähl-Ausdruck als numerisch. Das ist ein gutes Beispiel dafür, dass Schleifen eine eigene Typregel haben.
-   Bedingungen (`if`, `while`, `for`): Wir folgen dem großen Vorbild C und begnügen uns mit "Truthiness". Das muss bewusst entschieden werden!
-   Arithmethische Operationen: Für Addition, Subtraktion, Multiplikation und Division sind nur `int` für beide Operanden erlaubt. Das Ergebnis ist wieder vom Typ `int`.
-   Gleichheit: Beide Operanden müssen den selben Typ haben. Für L-If sind das derzeit `int` und `bool`; später wird diese Regel für weitere Typen präzisiert. Das Ergebnis ist aber immer vom Typ `bool`.
-   Vergleichsoperatoren: Die Vergleichsoperatoren müssen vom Typ `int` sein, das Ergebnis ist `bool`.

## Wrap-Up

-   **Semantische Analyse**: Prüft **Typkonsistenz**, Scopes und Namensauflösung vor der Ausführung
    -   Typechecker als AST-Pass zwischen Nameresolver und Interpreter

<!-- -->

-   **Typurteile** $\Gamma \vdash e : \tau$: Algorithmisch umgesetzt in `check(Expr)` - berechnet Typ oder wirft Fehler
-   **Truthiness**: Bedingungen müssen nicht `bool` sein; Interpretation zur Laufzeit

<!-- -->

-   **Typregeln** für L-If:
    -   Arithmetik: Nur `int` erlaubt, Ergebnis `int`
    -   Vergleiche: Operanden `int`, Ergebnis `bool`
    -   Gleichheit: Operanden müssen gleichen Typ haben, Ergebnis `bool`
    -   `if`: Bedingung typisierbar (Truthiness), Zweige werden geprüft

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Zum Thema Typechecking in L-If kann man in ([Siek 2023](#ref-Siek2023python)) in Kapitel 5.2 "Type Checking L-If Programs" nachlesen. Dabei behandelt Siek ([2023](#ref-Siek2023python)) die Verbindung zwischen Nameresolver und Typechecker technisch anders als wir, aber das Grundprinzip der statischen Typprüfung ist ähnlich wie hier gezeigt.
>
> Zur Vertiefung sei ([Parr 2010](#ref-Parr2010)) Kapitel 8 "Enforcing Static Typing Rules" empfohlen. Hier wird gezeigt, wie man die Regeln für die Typprüfungen in Tabellen ablegt und auch Coercion mit berücksichtigt.
>
> Zum Thema Typen kann ([Pierce 2002](#ref-Pierce2002)) empfohlen werden.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen **Syntaxanalyse** und **semantischer Analyse** erklären und typische Aufgaben der semantischen Analyse (z.B. Typprüfung, Namensauflösung) benennen.
> -   k2: Ich kann Typurteile ($\Gamma \vdash e : \tau$) erklären und in eigene Worte fassen, was sie über ein Programm aussagen.
> -   k3: Ich kann für einen gegebenen Ausdruck in L-If den **erwarteten Typ** ableiten und prüfen, ob der Ausdruck typkorrekt ist (z.B. `(+ true 1)` als Fehler identifizieren).
> -   k3: Ich kann einen einfachen **Typechecker für Ausdrücke** in Java implementieren, der Typregeln anwendet (z.B. `check(AddExpr)` prüft, ob beide Operanden `int` sind).
> -   k3: Ich kann erklären, was **Truthiness** bedeutet, und an Beispielen demonstrieren, wie Bedingungen in L-If interpretiert werden (z.B. `(if 0 ...)`).
> -   k4: Ich kann für ein gegebenes L-If-Programm `Fehler in der Typprüfung` finden (z.B. falsche Typen in Vergleichen oder arithmetischen Operationen) und korrigieren.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Typprüfung für fehlende Expressions und Statements**
>
> Wir haben im Skript die Typprüfung nur für ausgewählte Expressions und Statements gesehen.
>
> Skizzieren Sie die fehlenden Prüfungen für `SubExpr`, `MulExpr`, `DivExpr`, `BoolLiteral`, `LessThanExpr`, `GreaterThanExpr`, `EqualsExpr`, `NotEqualsExpr` (alles `Expr`) sowie `VarDecl`, `AssignStmt` (nur Mini-C++), `TimesStmt`, `WhileStmt` (nur Mini-C++) (alles `Stmt`).
>
> **Truthiness in Bedingungen**
>
> Diskutieren Sie in Kleingruppen, wie Bedingungen in L-If interpretiert werden sollen. Soll der Typechecker strikt `bool` verlangen oder "Truthiness" wie in C zulassen?
>
> Fragen zur Diskussion:
>
> -   Welche Vor- und Nachteile hat die strikt boolesche Bedingung?
> -   Wie würde sich die Implementierung des Interpreters ändern, wenn der Typechecker nur `bool` zulassen würde?
> -   Geben Sie Beispiele für Sprachen, die Truthiness nutzen (z.B. Python, JavaScript) und solche, die strikt boolesche Bedingungen verlangen (z.B. Java).
>
> Ziel: Reflexion über Sprachdesign-Entscheidungen und deren Auswirkungen auf Implementierung und User.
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
> <div id="ref-Parr2010" class="csl-entry">
>
> Parr, T. 2010. *Language Implementation Patterns*. Pragmatic Bookshelf. <https://learning.oreilly.com/library/view/language-implementation-patterns/9781680500097/>.
>
> </div>
>
> <div id="ref-Pierce2002" class="csl-entry">
>
> Pierce, B. C. 2002. *Types and Programming Languages*. MIT Press.
>
> </div>
>
> <div id="ref-Siek2023python" class="csl-entry">
>
> Siek, J. G. 2023. *Essentials of Compilation: An Incremental Approach in Python*. The MIT Press. <https://github.com/IUCompilerCourse/Essentials-of-Compilation>.
>
> </div>
>
> </div>
>
> </details>

------------------------------------------------------------------------

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, this work is licensed under CC BY-SA 4.0.

<blockquote><p><sup><sub><strong>Last modified:</strong> cdec7c5 2027-01-02 lecture: use better name for collection of scopes<br></sub></sup></p></blockquote>
