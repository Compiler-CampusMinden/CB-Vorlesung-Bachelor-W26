# L-If: Überblick, Syntax und AST

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> L-If erweitert Lispy um boolesche Werte, Vergleiche, Verzweigungen und die Schleife `times`.
>
> Die Literale `true` und `false` sind Ausdrücke des Typs `bool`. Vergleichsausdrücke wie `<`, `>`, `==` und `!=` liefern ebenfalls boolesche Werte.
>
> Die Anweisungen `if` und `times` sind Statements und liefern selbst keinen Wert. Ein `if` kann einen optionalen `else`-Zweig haben; im AST werden beide Zweige als `BlockStmt` repräsentiert, wobei ein fehlender `else`-Zweig zu einem leeren Block wird.
>
> In der gezeigten Interpretersemantik gelten boolesche Werte direkt als wahr oder falsch; Integerwerte gelten genau dann als falsch, wenn sie `0` sind (*Truthiness*). `times` wertet zunächst die Anzahl der Durchläufe aus und bindet in jedem Durchlauf eine neue Zählvariable vom Typ `int`. Jeder Durchlauf erhält ein eigenes lokales Environment für den Schleifenrumpf. Die neuen Sprachkonstrukte erfordern passende Erweiterungen der konkreten und abstrakten Syntax sowie der AST-Klassen. AST-Builder, Nameresolver und Interpreter können von den Implementierungen der vorherigen Sprachstufe erben und um die neuen Fälle ergänzt werden. Ausblick: In der nächsten Einheit wird ein Typechecker als neuer Baustein zwischen Nameresolver und Interpreter zusätzlich prüfen, ob Ausdrücke an den jeweiligen Stellen die erwarteten Typen besitzen.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/_ORE0hlQVlU)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-if-berblick-syntax-und-ast/ce08589a32a9525e749a37459608c7b2)\]
>
> </details>

## L-If: Boolesche Werte und Vergleiche

Bisher kennen wir in Lispy nur einfache arithmetische Ausdrücke und (seit L-Var) Variablen und Scopes. Mit L-If kommen nun weitere nützliche Features hinzu: Wir führen boolesche Werte (`true`, `false`) ein und können Ausdrücke vergleichen. Zusätzlich führen wir Kontrollstrukturen wie Verzweigung mit `if`/`else` und Schleifen mit `times` ein.

``` clojure
(def x : int 10)

(< 4 (+ 2 x))       ;; true
(== 4 (+ 2 x))      ;; false
(== 10 x)           ;; true

(def y : bool true)
y                   ;; true

(== y true)         ;; true
(< y true)          ;; error (Type Checker)
(== y x)            ;; error (Type Checker)
```

Die Vergleiche `<` und `>` sind nur für Integerwerte definiert, während die Operanden `==` und `!=` jeweils zwei Operanden desselben Typs akzeptieren, hier also zwei `int`- oder zwei `bool`-Werte. Das Ergebnis ist jeweils `bool`.

## L-If: Kontrollstrukturen: Verzweigung und Schleifen

Da wir nun boolesche Werte haben, können wir auch Verzweigungen wie `if`/`else` einbauen:

``` clojure
(def x : int 10)

(if (< 1 x) 1 (else 2))     ;; 1

(if x 1 (else 2))           ;; 1
(if 0 1 (else 2))           ;; 2
```

Die Form ist `(if cond ifbranch (else elsebranch))`. Dabei ist der `else`-Zweig optional.

> [!IMPORTANT]
>
> ### Truthiness
>
> Die Bedingung `cond` **kann** in Lispy ein **boolescher Ausdruck** sein. Aber auch andere Werte (wir kennen im Moment nur Integer und Booleans) können wie in der Programmiersprache C als "*truthy*" ausgewertet werden: In C können Integerwerte in booleschen Kontexten verwendet werden; dabei gilt `0` als falsch, jeder andere Wert als wahr. Lispy übernimmt diese Truthiness-Regel für Integerwerte.
>
> Unsere Typregeln erlauben für `if` sowohl `bool`- als auch `int`-Bedingungen. Der Interpreter wertet `bool` direkt aus und behandelt `0` als falsch sowie andere Integerwerte als wahr.

Auch Schleifen sind mit `times` möglich:

``` clojure
(times 3 (i) (print i))     ;; 0 1 2
```

Der Ausdruck hinter `times` gibt an, wie oft die Schleife durchlaufen werden soll. Die Auswertung des Ausdrucks muss entsprechend einen Integerwert ergeben. Danach folgt ein Variablenname, über den man in den nachfolgenden Statements der Schleife auf den Zählindex zugreifen kann. Für die Zählvariable wird kein Typ angegeben; sie hat implizit den Typ `int`.

> [!TIP]
>
> Wenn der Zählerausdruck zu einer negativen Zahl oder 0 evaluiert, dann wird die Schleife nicht vom Interpreter ausgeführt.

> [!TIP]
>
> Im Beispiel wurde zur Demonstration die im Lispy-Interpreter **eingebaute Funktion** `print()` genutzt. Wir werden in L-Fun die Konzepte von Funktionen und eingebauten ("nativen") Funktionen kennenlernen.

> [!IMPORTANT]
>
> Variablen sind in Lispy unveränderlich gebunden, d.h. es gibt keine Zuweisung und der Wert von Variablen kann nicht verändert werden. Damit lassen sich die klassischen Schleifenkonstrukte wie `for` und `while` zwar prinzipiell darstellen, aber so richtig sinnvoll sind sie nicht, da beide Kontrollstrukturen auf veränderbaren Variablen basieren. D.h. unsere `while`-Schleife könnte zwar die Bedingung abfragen, aber da wir die eingesetzte Variable nicht mehr ändern können, würde diese Schleife entweder nie (Bedingung ist falsch) oder "ewig" (Bedingung ist wahr) laufen ...
>
> Wir werden in L-Fun sehen, wie wir klassische `for`- und `while`-Schleifen mit Hilfe rekursiver Funktionen modellieren können.
>
> In **Mini-C++** sind Variablen **mutable**. Hier machen die klassischen `for`- und `while`-Schleifen wieder mehr Sinn, weshalb wir diese dort einbauen. Zudem werden wir `for`-Schleifen nach dem Parsen in `while`-Schleifen im AST umbauen, so dass der Interpreter gar keine `for`-Schleifen kennen muss. Das ist ein Beispiel für **Desugaring** (Auflösen von syntaktischem "Zucker").

## L-If: Konkrete Syntax

Wie immer ergänzen wir die bisherige konkrete Syntax mit den neuen Regeln:

``` ebnf
eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT   ::= [0-9]+
---
eform ::= '(' '*' eform eform+ ')' | '(' '/' eform eform+ ')' | '(' '-' eform ')'
---
eform ::= ID
sform ::= eform
        | '(' 'def' ID ':' type eform? ')'
        | '(' 'let' '(' ltBdg* ')' sform+ ')'
ltBdg ::= '(' ID ':' type eform? ')'
type  ::= 'int'
ID    ::= [a-zA-Z][a-zA-Z_0-9]*
---

eform ::= 'true' | 'false'
eform ::= '(' '<' eform eform ')' | '(' '>' eform eform ')'
        | '(' '==' eform eform ')' | '(' '!=' eform eform ')'
sform ::= '(' 'if' eform sform+ elseb? ')'
        | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb ::= '(' 'else' sform+ ')'
type  ::= 'bool'

lif   ::= sform* EOF
```

Wir führen hier den Typ `bool` ein. Als Werte erlauben wir die Literale `true` und `false`, die für sich bereits Expressions (`eform`) sind. Darüber hinaus gibt es neue Expressions, um zwei Ausdrücke auf größer/kleiner und Gleichheit vergleichen zu können.

Die Schleife mit `times` und die Verzweigung mit `if`/`else` sind in Lispy Statements, d.h. sie ergeben jeweils keinen Wert. Es gibt Sprachen, wo beispielsweise `if` wie eine Expression genutzt werden kann.

> [!TIP]
>
> **Hinweis**: Aus der konkreten Syntax kann man wieder die ANTLR-Grammatik ableiten bzw. ergänzen.

## L-If: Abstrakte Syntax

Wir hatten in der konkreten Syntax für L-If neue Expressions für Vergleiche und die Boolean-Literale sowie zwei neue Statements eingeführt. Diese müssen wir in der abstrakten Syntax berücksichtigen:

``` ebnf
Expr = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr = VarExpr(String)
Stmt = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type = IntType
---

Expr = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr)
     | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt = IfStmt(Expr, BlockStmt([Stmt]), BlockStmt([Stmt]))
     | TimesStmt(Expr, String, BlockStmt([Stmt]))
Type = BoolType

Lif  = [Stmt]
```

> [!TIP]
>
> ### Designentscheidung
>
> Der AST-Knoten für ein `if`-Statement muss drei Dinge repräsentieren: die Bedingung, die Statements für den `then`-Zweig, und die Statements für den `else`-Zweig. Für die beiden Zweige eignet sich jeweils ein `BlockStmt`, da die jeweiligen Statements in einem lokalen Scope ausgeführt werden sollen. Das `BlockStmt` erzeugt im Resolver und Interpreter jeweils einen neuen lokalen Scope beziehungsweise ein neues Environment.
>
> Der `else`-Zweig im `if` ist in der konkreten Grammatik optional.
>
> Wir könnten das entsprechend mit einem `Optional<BlockStmt>` in der API berücksichtigen für den `else`-Zweig. Allerdings zieht das dann in den nachfolgenden Bausteinen eine entsprechende Sonderbehandlung nach sich (vgl. den Umgang mit dem optionalen Initialisierungsausdruck für `VarDecl`).
>
> Wir können einen abwesenden `else`-Zweig aber auch einfach über ein `BlockStmt` mit einer leeren Liste repräsentieren. Wenn der `else`-Zweig vorhanden ist, dann ist die Liste des `BlockStmt` mit den Statements im `else`-Zweig befüllt. Damit brauchen wir keine Sonderbehandlung ...

> [!TIP]
>
> **Hinweis**: Daraus leiten wir wieder Klassen für den AST ab und ergänzen die bisherigen Klassen.

## L-If: AST-Builder ableiten und ergänzen

Der AST-Builder für L-If wird wie gewohnt vom AST-Builder der Vorstufe (hier L-Var) abgeleitet. Damit erben wir alle bisherigen Fähigkeiten und brauchen nur noch die neuen Funktionen ergänzen. Nachfolgend ist ein Teil der `visitXYZ()`-Methoden exemplarisch dargestellt:

``` java
public class LispyAstBuilderLif extends LispyAstBuilderLvar {

    @Override
    public List<Stmt> visitLif(LifContext ctx) {
        return ctx.sform().stream().map(this::visit).map(Stmt.class::cast).toList();
    }

    @Override
    public Expr visitNotEqualsExpr(NotEqualsExprContext ctx) {
        Expr left = asExpr(visit(ctx.eform(0)));
        Expr right = asExpr(visit(ctx.eform(1)));
        return new NotEqualsExpr(left, right);
    }

    @Override
    public Stmt visitIfStmt(IfStmtContext ctx) {
        Expr cond = asExpr(visit(ctx.eform()));

        var thenStmts = ctx.thenBranch().sform().stream().map(this::visit).map(this::asStmt).toList();
        var thenBlock = new BlockStmt(thenStmts);

        var elseBlock = new BlockStmt(List.of());
        if (ctx.elseBranch() != null) {
            var elseStmts = ctx.elseBranch().sform().stream().map(this::visit).map(this::asStmt).toList();
            elseBlock = new BlockStmt(elseStmts);
        }

        return new IfStmt(cond, thenBlock, elseBlock);
    }

    // ...
}
```

Für den Vergleich auf Ungleichheit hatten wir die Regel in der konkreten Syntax:

``` ebnf
'(' '!=' eform eform ')'
```

In der `visitNotEqualsExpr()`-Methode haben wir also über das Kontextobjekt Zugriff auf beide `eform`-Ausdrücke, d.h. der Zugriff über `ctx.eform()` liefert uns eine Liste mit beiden Ausdrücken. Wir müssen jeden Ausdruck einmal besuchen, damit wir aus dem Parsetree hier einen AST bekommen und fügen das dann in unserer neuen `NotEqualsExpr` zusammen.

Für das `if`-Statement hatten wir einen Ausdruck für die Bedingung und immer einen "then-Branch", der `else`-Zweig ist optional. Deshalb besuchen wir den Ausdruck für die Bedingung und ebenso die Statements im "then-Branch". Letztere fassen wir zu einem `BlockStmt`-Knoten im AST zusammen. Falls wir einen `else`-Zweig haben, wiederholen wir das Vorgehen vom "then-Branch"; anderenfalls legen wir einen `BlockStmt`-Knoten mit einer leeren Liste von Statements an. So ersparen wir uns in den nachfolgenden Bausteinen die Sonderbehandlung.

## L-If: Nameresolver ableiten und ergänzen

Wir leiten den Nameresolver von der vorigen Sprachstufe L-Var ab und ergänzen die neuen Fälle (Auswahl):

``` java
public class NameResolverLif extends NameResolverLvar {
    @Override
    protected void resolve(Stmt stmt) {
        sema.symbols.put(stmt, scope);

        switch (stmt) {
            case IfStmt(var cond, var thenbranch, var elsebranch) -> {
                resolve(cond);
                resolve(thenbranch);
                resolve(elsebranch);
            }
            // ...
            default -> super.resolve(stmt);
        }
    }
    @Override
    protected void resolve(Expr expr) {
        switch (expr) {
            case BoolLiteral _ -> {} // nothing to do
            case LessThanExpr(var l, var r) -> List.of(l, r).forEach(this::resolve);
            // ...
            default -> super.resolve(expr);
        }
    }
}
```

Die neuen Statements müssen in `resolve(Stmt)` eingebaut werden, die neuen Expression in `resolve(Expr)`. Im Beispiel oben sind nur einige der neuen Elemente gezeigt.

Im Nameresolver prüfen wir, ob wir Namen kennen (bzw. "sehen können") und berechnen die Sprungtiefe in den Scopes/Environments. Entsprechend müssen wir beispielsweise beim `IfStmt` die Bedingung prüfen und auch für alle Statements in den beiden Branches rekursiv `resolve()` aufrufen. Analog rufen wir bei `LessThanExpr` für beide Kindbäume einmal `resolve()` auf und lösen die gegebenenfalls vorhandenen Namen rekursiv auf.

Für alle anderen Fälle rufen wir einfach das geerbte Verhalten der Superklasse mit `super.resolve()` auf.

## L-If: Interpreter ableiten und ergänzen

Wir haben einen neuen Typ für boolesche Werte eingeführt. Entsprechend muss auch der Interpreter zur Laufzeit ein neues `Value` kennenlernen:

``` java
record BoolVal(boolean v) implements Value {}
```

Den Interpreter leiten wir wie gewohnt vom Baustein der Vorstufe L-Var ab und überschreiben die relevanten Methoden: `exec()` und `eval()`. Für den neuen booleschen Wert brauchen wir auch einen Defaultwert, den wir in `defaultFor()` definieren.

Für jedes neue Statement im AST müssen wir einen weiteren Zweig in `exec()` einbauen, und für jede neue Expression müssen wir einen Fall in `eval()` ergänzen.

``` java
public class InterpreterLif extends InterpreterLvar {
    @Override
    protected void exec(Stmt stmt) {
        switch (stmt) {
            // ...
            default -> super.exec(stmt);
        }
    }
    @Override
    protected Value eval(Expr expr) {
        return switch (expr) {
            // ...
            default -> super.eval(expr);
        };
    }

    @Override
    protected Value defaultFor(Type t) {
        if (t == BOOL) return new BoolVal(false);
        return super.defaultFor(t);
    }
}
```

## L-If: Interpretation der Verzweigung

Das `IfStmt` soll nun im Interpreter ausgeführt werden.

``` java
    case IfStmt(var cond, var thenbranch, var elsebranch) ->
        exec(isTruthy(eval(cond)) ? thenbranch : elsebranch);
```

Dazu werten wir zuerst mit `eval()` die Bedingung aus. Dabei akzeptieren wir alle Werte und müssen sie noch in einen Wahrheitswert umwandeln. In Anlehnung an C gilt:

-   `true` ist wahr
-   `false` ist falsch
-   `0` ist falsch
-   andere Integerwerte als `0` sind wahr

Wir können also die booleschen Werte direkt nutzen, und Integerwerte vergleichen wir einfach auf ungleich `0`.

Alle anderen Werte gelten als "wahr" - noch kennt unsere `Value`-Hierarchie nur `IntVal` und `BoolVal`. In L-Class kommen hier Klassenwerte hinzu, die wir als "wahr" bewerten im booleschen Kontext.

Damit können wir entscheiden, welchen der beiden Zweige wir betreten: Wenn die Bedingung wahr ist, dann den `thenBranch`, sonst den `elseBranch`. Erinnerung: Der `elseBranch` ist selbst ein `BlockStmt`-Knoten im AST, der gegebenenfalls eine leere Liste mit Statements enthält - die Behandlung des optionalen `else` ist auf diesem Weg transparent und ohne Sonderbehandlung möglich.

``` java
protected boolean isTruthy(Value v) {
    return switch (v) {
        case IntVal val -> val.v() != 0;
        case BoolVal val -> val.v();
        default -> true;
    };
}
```

> [!TIP]
>
> Diese Designentscheidung könnte man natürlich auch anders treffen und fordern, dass die Bedingung im `IfStmt` **immer** zu einem booleschen Wert evaluiert. Das müsste dann der Typchecker entsprechend prüfen.

## L-If: Interpretation von Schleifen

``` java
    case TimesStmt(var count, var index, var body) -> {
        int steps = asInt(eval(count));

        for (int i = 0; i < steps; i++) {
            env = new Env(env);
            env.define(index, new IntVal(i));
            exec(body);
            env = env.parent();
        }
    }
```

Schleifen drücken wir in L-If mit `times` aus. Den Ausdruck für den Zähler müssen wir evaluieren, und hier muss der Typechecker prüfen, dass der Ausdruck tatsächlich einen Integerwert ergibt. Wenn der Zähler zu einem Wert kleiner oder gleich `0` evaluiert wird, dann findet kein Schleifendurchlauf statt - das ist die Semantik der verwendeten `for`-Schleife in der Hostsprache.

Da wir keine Zuweisung haben, legen wir in jedem Schritt ein neues lokales Environment an und binden darin eine neue Zählervariable mit dem aktuellen Wert des Zählers, den wir in unserer Hostsprache hochzählen (in Java haben wir natürlich eine Zuweisung). Die Zählervariable ist implizit vom Typ `int`, und der Typechecker hat geprüft, dass die Variable von den Statements in der Schleife auch korrekt benutzt wird.

Dann können wir in dem lokalen Environment alle Statements der Schleife ausführen. Am Ende eines jeden Durchlaufs setzen wir das Environment wieder zurück - in unserer Lispy-Semantik erhält also jeder Durchlauf einen eigenen lokalen Scope. Das entspricht etwa dem Verhalten, das man mit einer Blockdeklaration im Schleifenrumpf von C++ oder Java erreicht.

Damit existiert die Zählvariable nur während der Ausführung des Rumpfs und nur im jeweiligen lokalen Scope.

> [!TIP]
>
> Falls es beim Ausführen der Statements der Schleife zu einer Exception kommt, wird das Environment nicht mehr korrekt zurückgesetzt. Da wir in der gezeigten Implementierung die Exception nicht fangen (weil wir sie hier nicht sinnvoll behandeln können), wird damit letztlich der ganze Interpreter abgebrochen. Entsprechend müssen wir uns hier keine Gedanken um das Zurücksetzen des Environments machen.
>
> Wenn man eine Fehlerbehandlung einbaut, dann sollte das Zurücksetzen der Environments in einem `try`/`finally` passieren:
>
> ``` java
>     for (int i = 0; i < steps; i++) {
>         env = new Env(env);
>         try {
>             env.define(index, new IntVal(i));
>             exec(body);
>         } finally {
>             env = env.parent();
>         }
>     }
> ```

## Wrap-up

-   **Expression**:
    -   `true` und `false` sind Literale vom Typ `bool`
    -   Vergleiche liefern boolesche Werte; die Typregeln legen zulässige Operanden fest

<!-- -->

-   **Statements**:
    -   `if` und `times` sind Statements
    -   Fehlender `else`-Zweig: im AST als leeres `BlockStmt`
    -   `times` bindet pro Durchlauf neue `int`-Zählvariable in lokalem Environment

<!-- -->

-   **AST-Builder, Nameresolver, Interpreter: ableiten und ergänzen**

<!-- -->

-   **Ausblick**: Typechecker prüft Typregeln (Bedingungen, Vergleiche, Schleifenzähler)

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> In ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 9 "Control Flow" nachlesen. Auch die Darstellungen in ([Siek 2023](#ref-Siek2023python)) in Kapitel 5 "Booleans and Conditionals" und Kapitel 6 "Loops and Dataflow Analysis" sind sehr hilfreich.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann erklären, wie boolesche Literale und Vergleichsausdrücke die konkrete und abstrakte Syntax von Lispy erweitern.
> -   k2: Ich kann erläutern, warum `if` und `times` als Statements modelliert werden und wie ihre Zweige beziehungsweise Rümpfe im AST repräsentiert sind.
> -   k2: Ich kann beschreiben, wie `times` mit einer lokalen Zählvariablen und einem eigenen Scope pro Durchlauf interpretiert wird.
> -   k3: Ich kann Lispy-L-If-Ausdrücke und -Statements in passende AST-Knoten übersetzen.
> -   k3: Ich kann die neuen Fälle eines AST-Builders, Nameresolvers oder Interpreters anhand der vorhandenen L-Var-Implementierung ergänzen.
> -   k4: Ich kann eine gegebene Typregel für Vergleiche oder Bedingungen auf kurze Lispy-Ausdrücke anwenden und Typfehler begründen.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Von der Syntax zum AST**
>
> Gegeben sei:
>
> ``` clojure
> (if (== (+ 1 2) 3)
>     (times 2 (i)
>       i)
>     (else
>       42))
> ```
>
> 1.  Markieren Sie im Programm alle Expressions und Statements.
> 2.  Skizzieren Sie einen Parse-Tree-Ausschnitt für den Vergleichsausdruck und das `if`-Statement.
> 3.  Zeichnen Sie den zugehörigen AST-Ausschnitt. Welche Knoten entstehen für die Bedingung, die beiden Zweige und die Schleife?
>
> **Optionaler Zweig, einheitlicher AST**
>
> Betrachten Sie:
>
> ``` clojure
> (if true
>     1)
> ```
>
> 1.  Wie sieht der AST für das `if`-Statement aus, wenn der `else`-Zweig fehlt?
> 2.  Welche Vorteile hat es, den fehlenden Zweig als leeren `BlockStmt` darzustellen?
> 3.  Welche Alternative könnte die AST-API verwenden, und welche Sonderbehandlungen wären dann in späteren Compilerpässen nötig?
>
> **Schleifenrumpf und Scope**
>
> Gegeben sei:
>
> ``` clojure
> (def x : int 7)
>
> (times 3 (i)
>   (+ i x))
> ```
>
> 1.  Skizzieren Sie die AST-Struktur des `times`-Statements.
> 2.  Zeichnen Sie den Scope-Baum und ordnen Sie `i` und `x` ihren jeweiligen Deklarationen zu.
> 3.  Erklären Sie, warum `x` im Schleifenrumpf sichtbar ist und weshalb die Zählvariable `i` nicht außerhalb des Schleifen-Scopes verfügbar sein sollte.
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

<blockquote><p><sup><sub><strong>Last modified:</strong> 9a846da 2026-12-10 lif: fix typo in abstract syntax<br></sub></sup></p></blockquote>
