# L-Fun: Benutzerdefinierte Funktionen

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Mit L-Fun erhalten Funktionen im AST eine Deklaration, Parameter und einen Funktionskörper; Aufrufe enthalten einen Callee-Ausdruck und eine Liste von Argumentausdrücken.
>
> Der Interpreter repräsentiert benutzerdefinierte Funktionen als `FunVal` mit Parametern, Körper und einer Referenz auf das Environment der Definition. Diese Referenz ermöglicht Closures: Eine Funktion kann später noch auf Namen aus ihrem Definitionskontext zugreifen.
>
> Beim Aufruf werden Callee und Argumente im aufrufenden Kontext evaluiert. Für jeden Aufruf entsteht ein neues Parameter-Environment als Kind des eingefangenen Environments; der Funktionskörper erhält anschließend einen eigenen Kind-Scope. Übergebene Argumente und gegebenenfalls Defaultwerte werden den Parametern zugeordnet. Ein `return` beendet die Ausführung des Körpers durch ein internes `ReturnSignal`, dessen Wert zum Ergebnis des Aufrufs wird.
>
> Der Nameresolver muss die beiden zusätzlichen Scopes spiegeln, damit seine berechneten Namenstiefen zur Environment-Kette passen. Er stellt außerdem sicher, dass `return` nur innerhalb einer Funktion vorkommt. Durch Hoisting werden Funktionsnamen bereits beim Betreten eines Scopes gebunden, sodass auch Aufrufe vor der textuellen Deklaration und gegenseitige Rekursion möglich sind.
>
> Der Typechecker prüft Funktionstyp, Argumentzahl, Argumenttypen und die Typen der Rückgabeausdrücke. Ausgelassene Argumente sind in dieser Modellierung nur bei einem direkt erkennbaren Aufruf einer `FunDecl` zulässig.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/NPKRsyRiwiE)\], \[[HSBI](https://medienportal.hsbi.de/video/cb-l-fun-benutzerdefinierte-funktionen/3f3dd6c214998394c502cb7ff32e82b0)\]
>
> </details>

## Funktionen: Von der Eingabe zum AST

``` clojure
(def a : int 10)

(defn foo ((x:int)) : int
    (+ x x)
    (return (+ x a)))


(foo 1)
```

Daraus ergibt sich nach dem Parsen dieser AST:

    +-- VarDecl("a", int, IntLiteral(10))
    +-- FunDecl("foo", int)
    |   +-- Params
    |   |   +-- VarDecl("x", int)
    |   +-- BlockStmt
    |       +-- ExprStmt
    |       |   +-- AddExpr
    |       |       +-- VarExpr("x")
    |       |       +-- VarExpr("x")
    |       +-- ReturnStmt
    |           +-- AddExpr
    |               +-- VarExpr("x")
    |               +-- VarExpr("a")
    +-- ExprStmt
        +-- CallExpr
            +-- VarExpr("foo")
            +-- Args
                +-- IntLiteral(1)

Wir haben für Funktionen die Deklaration und den Aufruf gesehen. Diese müssen wir in unsere Pipeline einbauen. Dabei gilt es einige Randbedingungen zu beachten:

-   Knoten im AST:
    -   Funktionsdeklaration (Statement) als `FunDecl(String name, Type type, List<VarDecl> params, BlockStmt body)` im AST
    -   `return` (Statement) als `ReturnStmt(Expr returnExpr)` im AST
    -   Funktionsaufruf (Expression) erscheint als `record CallExpr(Expr callee, List<Expr> args)` im AST

<!-- -->

-   Randbedingungen und Designentscheidungen
    -   Parameterliste kann leer sein
    -   Funktionsparameter können Ausdrücke für Defaultwerte haben
    -   Funktionsaufruf mit weniger Argumenten als Parameter: Parameter von links binden, restliche Parameter mit Defaultwerten
    -   `return` darf nicht außerhalb von Funktionen auftreten
    -   Der Wert des Ausdrucks hinter `return` muss zum Funktionsrückgabetyp passen
    -   Mehrfachdefinition im selben Scope nicht erlaubt
    -   Hoisting für Funktionen
    -   Rekursive Funktionen müssen möglich sein
    -   Funktionstyp: Funktionen können Funktionen (Closures) zurückliefern
    -   Closures brauchen Zugriff auf den Definitionskontext
    -   Aufruf über Funktionsvariablen: Defaultparameter wirkungslos
    -   Funktionsdefinition: speichert Definitionskontext
    -   Funktionsaufruf:
        -   Auswertung des *Callee* (erster Ausdruck im `CallExpr`) im aktuellen Kontext
        -   Auswertung der Argumente (Liste mit Ausdrücken im `CallExpr`) im Aufrufkontext
        -   Parameter-Scope für Funktion anlegen, Parent: Definitions-Scope der Funktion
        -   Default-Parameter in Parameter-Scope auswerten und Liste der Argumentwerte ergänzen
        -   Ausgewerteten Argumentwerte den Parametern zuordnen (paarweises Binden im Parameter-Scope)
        -   Funktionskörper-Scope für Body anlegen, Parent: Parameter-Scope
        -   Körper der Funktion im Funktionskörper-Scope auswerten
    -   Native Funktionen wie `print()` sollen unterstützt werden -\> siehe [L-Fun: Eingebaute Funktionen (builtins)](./03-builtins.md)

<!-- -->

-   Interessant, aber hier nicht betrachtet:
    -   Keine benannten Argumente
    -   Ausdrücke für Defaultparameter können sich nicht auf andere Parameter beziehen (Das ist ohnehin kein guter Programmier-Stil!)
    -   Prüfen, dass alle Kontrollflusswege durch eine nicht-`void`-Funktion ein passendes `return` haben
    -   Keine Vorwärtsdeklaration (stattdessen Hoisting, s.o.)
    -   Keine Tail-Call-Optimierung notwendig
    -   Environments dürfen veränderlich sein (auch die "gefangenen" Environments als Definitions-Scope)

## Interpretation einer Funktionsdeklaration

Für die Verarbeitung einer Funktionsdeklaration im Interpreter brauchen wir einen neuen Wert, der die Laufzeitrepräsentation einer Funktion ausdrückt: `FunVal`. Diesen Wert speichern wir unter dem Funktionsnamen im aktuellen Environment, und beim Aufruf müssen wir mit diesem Wert die Funktion ausführen können. Dazu brauchen wir die Liste der Parameter (inkl. ihres ggf. vorhandenen Ausdruck für den Defaultwert) sowie die Statements aus dem Funktionskörper. Außerdem brauchen wir das aktuelle Environment - in der Funktion (und auch den Defaultausdrücken der Parameter) kann es ja Bezüge auf die zum Definitionszeitpunkt sichtbaren Namen geben.

In Vorgriff auf die [*builtin* Funktionen](./03-builtins.md) legen wir ein gemeinsames Interface `Callable` an, welches ein `Value` ist.

Außerdem brauchen wir zur Laufzeit noch einen Wert für den neuen Typ `void`. Auf Sprachebene liefert etwas vom Typ `void` keinen nutzbaren Wert; intern repräsentiert `UnitVal.UNIT` das abgeschlossene Ausführen einer `void`-Funktion.

``` java
public interface Callable extends Value {}
public record FunVal(List<VarDecl> params, BlockStmt body, Env closureEnv)
    implements Callable {}

public enum UnitVal implements Value { UNIT }
```

Nach dieser Vorarbeit ist das Interpretieren der `FunDecl` überraschend einfach: Ein `FunDecl`-AST-Knoten enthält die relevanten Daten wie Funktionsname, Parameterliste und Funktionskörper. (Den Rückgabetyp brauchen wir aktuell nicht im Interpreter.) Daraus erzeugen wir ein neues `FunVal` und halten dort auch die Referenz auf das aktuelle Environment fest - das ist das Definitions-Environment dieser Funktion. Das neue `FunVal` tragen wir unter dem Funktionsnamen im aktuellen Environment ein.

``` java
@Override protected void exec(Stmt stmt) {
    switch (stmt) {
        case FunDecl(String name, Type type, List<VarDecl> params, BlockStmt body) ->
            env.define(name, new FunVal(params, body, env));

        // ...

        default -> super.exec(stmt);
    }
}
```

**Anmerkung**: Für Hoisting werden wir diesen `case` später noch einmal überarbeiten.

## Interpretation eines Funktionsaufrufs: Callee und Argumente

Wir erkennen einen Funktionsaufruf im AST an einem `CallExpr`-Knoten.

Um den Aufruf zu interpretieren, müssen wir zuerst den *Callee* evaluieren, d.h. die erste Expression im aktuellen Kontext (Aufrufkontext) auswerten. Dies sollten ein `Callable` zurückliefern. Im Moment kennen wir nur `FunVal`, aber wir werden für native Funktionen noch ein weiteres `Callable` definieren, das `NativeFunVal`.

Dann müssen wir alle Argumente ebenfalls im Aufrufkontext auswerten und die Liste der Werte festhalten.

Wenn wir die tatsächliche Funktion über das `FunVal` kennen und die Liste der Argumentwerte haben, können wir `apply()` aufrufen. Hier passiert dann die eigentliche Interpretation der Funktion.

``` java
@Override protected Value eval(Expr expr) {
    return switch (expr) {
        case CallExpr(Expr callee, List<Expr> args) -> {
            Value fn = eval(callee);
            List<Value> as = args.stream().map(this::eval).toList();

            yield switch (fn) {
                case FunVal f -> apply(f, as);
                case NativeFunVal nf -> nf.apply(as);
                default -> throw new RuntimeException("function expected");
            };
        }

        default -> super.eval(expr);
    };
}
```

## Interpretation eines Funktionsaufrufs: apply()

Wir haben den Callee zu einer Funktion (einem `FunVal`) evaluiert und wir haben die Liste mit den Werten für die Argumente.

Nun müssen wir die Parameter der Funktion als neue lokale Variablen in einem Parameter-Scope an diese Werte binden, und danach die Statements im Funktionskörper in einem weiteren Kind-Environment ausführen.

Im Funktionskörper kann Bezug auf Namen genommen werden, die zum Zeitpunkt der Definition bekannt werden. Deshalb ist es wichtig, ein neues Environment als Kind-Environment von diesem Definitions-Environment ("Closure Env") der Funktion anzulegen und die restlichen Schritte darin auszuführen. Wir können nicht direkt das Closure Env nutzen, weil wir dann dieses Environment mit den aktuellen Werten verschmutzen würden und beim nächsten Aufruf dann diese Werte wieder vorfinden würden. Deshalb legen wir ein neues Kind-Environment vom Closure Env an.

In diesem neuen Environment binden wir paarweise die Parameter an die übergebenen Werte. Falls wir weniger Werte bekommen als Parameter vorhanden sind, füllen wir die Liste der Werte noch mit den passenden Defaultwerten der (nicht belegten) Parameter auf. Dass diese existieren, stellen wir im vorhergehenden Typechecker-Pass sicher.

Danach interpretieren wir den Funktionskörper. Dies ist ein `BlockStmt`, und wir hatten in L-Var in `exec()` ungefähr diesen Code dafür:

``` java
    case BlockStmt(List<Stmt> s) -> {
        env = new Env(env);
        s.forEach(this::exec);
        env = env.parent();
    }
```

=\> Hier wird also vor der Ausführung des Funktionskörpers erneut ein Environment angelegt, diesmal als Kind des aktuellen Parameter-Environments. Wir haben also die Kette `closure env <- parameter env <- body env`. Das müssen wir im Nameresolver analog implementieren, damit die Tiefeninformationen stimmen.

Zusammengefasst sieht der Code für das Ausführen einer benutzerdefinierten Funktion ungefähr so aus:

``` java
protected Value apply(FunVal fn, List<Value> args) {
    Env previous = env;
    env = new Env(fn.closureEnv());  // parameter scope

    // fill args list with default params (if needed)
    List<Value> as = Stream.concat(args.stream(), fn.params().stream().skip(args.size())
                        .map(VarDecl::init).map(Optional::orElseThrow).map(this::eval)
                     ).toList();

    // bind args to params in current env (parameter scope)
    for (int i = 0; i < as.size(); i++)
        env.define(fn.params().get(i).name(), as.get(i));

    // evaluate body (second scope - function scope)
    exec(fn.body());

    env = previous;
    return UNIT;
}
```

Der Body einer Funktion ist ein `BlockStmt` - die Auswertung ergibt keinen Wert, den wir zurückliefern könnten. Das müssen wir im nächsten Schritt noch ändern.

## Umgang mit Rückgabewerten

Es gibt verschiedene Möglichkeiten, einen Rückgabewert aus einem Funktionsaufruf zurückzugeben. In Lispy haben wir `return` über ein `ReturnStmt` modelliert, also ein Statement, welches im Interpreter mit `exec()` ausgewertet wird und dabei keinen Wert ergibt. Damit können wir nicht einfach den Rückgabewert der Auswertung nutzen (es gibt keinen).

In Anlehnung an die Konzepte in ([Nystrom 2021](#ref-Nystrom2021)) werden wir Exceptions der Hostsprache nutzen. Prinzipiell ist es nicht ratsam, Exceptions für Kontrollfluss zu missbrauchen, aber in diesem Fall führt das zu einer überraschend einfachen Lösung im Interpreter.

Schritt 1: Wir definieren eine neue Exception, die ein `Value` kapseln kann:

``` java
public class ReturnSignal extends RuntimeException {
    public Value value;

    public ReturnSignal(Value v) {
        value = v;
    }

    public Value value() {
        return value;
    }
}
```

Schritt 2: Beim Interpretieren eines `ReturnStmt` lösen wir diese Exception aus und verpacken darin den berechneten Rückgabewert:

``` java
@Override protected void exec(Stmt stmt) {
    switch (stmt) {
        case ReturnStmt(Expr e) -> throw new ReturnSignal(eval(e));
        // ...
        default -> super.exec(stmt);
    }
}
```

Schritt 3: Im `CallExpr` müssen wir diese Exception fangen:

``` java
protected Value apply(FunVal fn, List<Value> args) {
    // ...
    try { exec(fn.body()); }
    catch (ReturnSignal ret) { return ret.value(); }
    finally { env = previous; }
    return UNIT;
}
```

Wenn beim Ausführen des Funktionskörpers die neue `ReturnSignal` geworfen wurde, dann fangen wir sie und geben den darin verpackten Wert als Ergebnis des Funktionsaufrufs zurück. Wenn der Funktionskörper ohne ausgeführtes `return` endet - wie es bei einer void-Funktion vorgesehen ist - liefern wir `UNIT` zurück.

In jedem Fall müssen wir das Environment auf das vor dem Funktionsaufruf geltende zurücksetzen. Das kann man in Java prima mit dem `finally` erledigen.

> [!TIP]
>
> Bei der Interpretation eines `BlockStmt` haben wir eine ähnliche Situation, wo wir ein neues Environment erzeugen, dann die Statements untersuchen bzw. ausführen und schließlich das Environment wieder auf das ursprüngliche Environment zurücksetzen müssen.
>
> Auch hier *könnten* wir sicherheitshalber mit `try`/`finally` arbeiten - aber es ist hier nicht notwendig, da wir das `ReturnSignal` nur bei einem Funktionsaufruf erwarten und dort garantiert das Environment aufräumen.
>
> Wenn im `BlockStmt` eine Exception auftritt, haben wir einen echten Fehler in unserem Interpreter. Da wir aber keine Fehlerbehandlung aufgebaut haben und den kompletten Interpreter im Fehlerfall einfach abbrechen, lohnt sich auch das Aufräumen der Environments nicht und macht nur den Code unübersichtlich.

## Spiegeln der Scope-Kette im Nameresolver

Im Nameresolver berechnen wir für Namen bei der Auflösung die Tiefe in der Scope-Kette. Damit das später zur Tiefe in der Environment-Kette im Interpreter passt, muss man hier das Vorgehen mit den Scopes spiegeln!

``` java
@Override protected void resolve(Stmt stmt) {
    sema.scopes.put(stmt, scope);

    switch (stmt) {
        case FunDecl(var name, var type, var params, var body) -> {
            scope.bind(name, stmt);
            resolve(type);

            beginScope(); // first scope: parameter scope
            params.forEach(this::resolve);

            resolve(body); // produces second scope for body

            endScope();
        }
        default -> super.resolve(stmt);
    }
}
```

## Typechecker: Prüfen von Return nur in Funktionen

Der Typechecker stellt zusätzlich sicher, dass `return` nicht außerhalb von Funktionen auftritt.

> [!TIP]
>
> Dies kann man prinzipiell auch bereits im Nameresolver tun (und im Video wird es auch noch so demonstriert), aber im Typechecker braucht man für die Prüfung des Typs von `ReturnStmt` den Rückgabetyp der aktuellen Funktion und muss damit ohnehin den Trick mit dem lokalen Funktionen-Stack aufbauen. Also bietet es sich an, die Prüfung "*Steht das `return` wirklich innerhalb einer Funktion?*" ebenfalls im Typechecker anzusiedeln. Damit bleibt der Nameresolver schlanker ...

Der Typechecker muss sich dazu merken, ob er gerade eine Funktion verarbeitet. Dies kann man mit einem kleinen Hilfsstack erreichen: Vor dem Verarbeiten des `FunDecl` pusht man den Rückgabetyp der gerade betrachteten Funktion auf den Stack und holt es anschließend wieder herunter:

``` java
    Deque<Type> funStack; // new field in TypeCheckerLfun
```

``` java
    // in check(Stmt stmt), case FunDecl:
    // ...
    funStack.push(type); // NEW: for ReturnStmt
    params.forEach(this::check);  check(body);
    funStack.pop(); // NEW: for ReturnStmt
```

``` java
    // in check(Stmt stmt):
    case ReturnStmt(Expr e) -> {
        if (funStack.isEmpty()) throw new RuntimeException("return outside function");
        checkTypes(funStack.peek(), check(e));
    }
```

Damit prüft der Typechecker den Typ der Expression im `ReturnStmt` und vergleicht diesen mit dem deklarierten Rückgabetyp der Funktion, und außerdem prüft der Typchecker, ob das `ReturnStmt` nur innerhalb von Funktionen auftaucht.

Weitere sinnvolle Prüfungen, etwa dass es auf jedem Pfad durch die Funktion ein `return` gibt oder dass pro Pfad nicht mehrere `return` auftreten, lassen wir in Lispy weg. Die dafür notwendige Kontrollflussanalyse würde den Rahmen unseres Moduls deutlich sprengen.

## Hoisting von Funktionen

Hoisting macht pro Scope die Funktionsdefinitionen vorab bekannt, bevor irgendwelche Namen aufgelöst werden. Auf diese Weise kann man das Problem bei sich gegenseitig aufrufenden Funktionen umgehen, dass mindestens ein Aufruf passiert (und geprüft bzw. ausgeführt werden muss), bevor die Definition verarbeitet wurde.

Im Prinzip müssen wir dazu nur beim Betreten eines Scopes über alle Statements in diesem Scope gehen, und für alle `FunDecl` das `scope.bind()` im Nameresolver bzw. `env.define()` im Interpreter ausführen.

Wir haben in unserer Modellierung zwei solche Stellen: (a) in der Einstiegsmethode, und (b) beim Verarbeiten des `BlockStmt`.

Für den `NameResolverLfun` könnte das so aussehen:

``` java
@Override public SemaInfo resolve(List<Stmt> stmts, SemaInfo semaInfo) {
    hoistFunctions(stmts, semaInfo.globalScope); // pseudo forward declarations
    return super.resolve(stmts, semaInfo);
}
```

``` java
    case FunDecl(var name, var type, var params, var body) -> {
        // scope.bind(name, stmt) already done via hoistFunctions()
        // ... (rest of case FunDecl remains as is)
    }
```

``` java
    case BlockStmt(List<Stmt> s) -> {
        beginScope();
        hoistFunctions(s, scope); // pseudo forward declarations
        s.forEach(this::resolve);
        endScope();
    }
```

``` java
protected void hoistFunctions(List<Stmt> stmts, Scope scope) {
    for (Stmt s : stmts)
        if (s instanceof FunDecl f)
            scope.bind(f.name(), s);
}
```

Im `InterpreterLfun` gehen wir ähnlich vor, nur definieren wir hier das `FunVal` im aktuellen Environment:

``` java
public class InterpreterLfun extends InterpreterLif {
    /** entry point */
    public Value interpret(List<Stmt> stmts, SemaInfo semaInfo) {
        hoistFunctions(stmts, semaInfo.globalEnv); // pseudo forward declarations
        return super.interpret(stmts, semaInfo);
    }

    @Override
    protected void exec(Stmt stmt) {
        switch (stmt) {
            case FunDecl _ -> {
                // env.define(name, new FunVal(params, body, env)) already done via hoistFunctions()
            }

            case BlockStmt(List<Stmt> s) -> {
                env = new Env(env);
                hoistFunctions(s, env); // pseudo forward declarations
                s.forEach(this::exec);
                env = env.parent();
            }

            // ...

            default -> super.exec(stmt);
        }
    }

    protected void hoistFunctions(List<Stmt> stmts, Env env) {
        for (Stmt s : stmts)
            if (s instanceof FunDecl(var name, var type, var params, var body))
                env.define(name, new FunVal(params, body, env));
    }

    // ...
}
```

> [!IMPORTANT]
>
> Hoisting kann verändern, bei welcher Deklaration ein Namenskonflikt auffällt und auf welche Deklaration die Fehlermeldung verweist.
>
> Angenommen, in einem Scope wird zunächst eine Variable `foo` und später eine Funktion `foo` definiert. Ohne Hoisting würde zuerst die Variable gebunden. Beim Verarbeiten der Funktionsdeklaration würde der Resolver dann eine doppelte Belegung feststellen und den Fehler der Funktionsdeklaration zuordnen. Mit Hoisting wird die Funktion bereits beim Betreten des Scopes gebunden. Wenn der Resolver anschließend die Variablendeklaration verarbeitet, erkennt er dort die doppelte Belegung und meldet den Fehler an der Variablendeklaration. Der Konflikt bleibt derselbe; lediglich die Reihenfolge der Bindungen - und damit gegebenenfalls die Zuordnung der Fehlermeldung - ändert sich.

## Typechecker: Details zum Funktionsaufruf, Defaultparameter

Im Typechecker müssen wir `check(Stmt)` um neue Fälle für `FunDecl` und `ReturnStmt` ergänzen. Die konkrete Umsetzung ist nicht weiter schwierig und verbleibt als Übung für die geneigte Leserin.

Dann können wir uns um die Funktionsaufrufe `CallExpr` kümmern. Dort müssen wir zwei Fälle unterscheiden: Aufruf direkt mit dem Funktionsnamen: `(foo 42)`, und Aufruf über eine Expression, die zu einer Funktion evaluiert: `((makeAdder 5) 3)`. Bei der ersten Variante ist der Callee eine `VarExpr`, zu der während der Namensauflösung im Sidetable als Deklarationsknoten die passende `FunDecl` im AST gespeichert wurde. In der zweiten Variante haben wir eine (beliebige) `Expr`, deren Typ sich zu unserem neuen `FunType` auflösen muss.

Wir erweitern zunächst die Prüfung einer `VarExpr` und liefern für Funktionsaufrufe über den Funktionsnamen `(foo 42)` den zur `FunDecl` passenden `FunType` zurück:

``` java
    case VarExpr e -> {
        Stmt decl = sema.decls.get(e).decl();
        yield switch (decl) {
            case FunDecl f -> funType(f); // (foo ...)
            default -> super.check(e);  // normal variables
        };
    }
```

Wir hatten im `TypeCheckerLif` die `VarExpr` geprüft - dort musste im Sidetable zu dem `VarExpr`-Knoten eine `VarDecl` gespeichert sein, aus der wir den Typ der Variablen ablesen konnten.

Der Callee von Funktionsaufrufen kann eine `VarExpr` sein: `(foo ...)` - hier wäre `foo` eine `VarExpr("foo")`. Wenn wir diesen Knoten im Sidetable auflösen und die zugehörige `FunDecl` bekommen, können wir diese in als `FunType` neu verpackt zurückliefern. Anderenfalls delegieren wir wie üblich weiter an die Superklasse.

``` java
protected FunType funType(FunDecl f) {
    List<Type> params = f.params().stream().map(VarDecl::type).toList();
    return new FunType(params, f.type());
}
```

Dann können wir die Prüfung einer `CallExpr` formulieren:

``` java
    case CallExpr(Expr callee, List<Expr> args) -> {
        Type calleeType = check(callee);
        if (!(calleeType instanceof FunType(List<Type> params, Type ft)))
            throw new RuntimeException("call: function expected,");
        if (callee instanceof VarExpr v && sema.decls.get(v).decl() instanceof FunDecl f)
            checkArgsWithDefaults(args, f.params()); // use default params if needed
        else checkFullArguments(args, params); // no default params in closures

        yield ft;
    }
```

Wir lösen als erstes den Callee auf. Da wir in einem Funktionsaufruf sind, muss das einen Funktionstyp (`FunType`) liefern. Anderenfalls würden wir versuchen, beispielsweise eine Integer-Variable wie eine Funktion aufzurufen.

Wenn der Callee eine `VarExpr` ist, haben wir im Sidetable vom Nameresolver her dazu eine `FunDecl` gespeichert. In diesem Fall rufen wir die Funktion direkt über den Namen auf: `(foo 3 4)`. Da wir hier Zugriff auf den `FunDecl`-Knoten mit den Parameterdefinitionen haben, können wir hier bei Bedarf die Defaultparameter nutzen. Die übergebenen Argumente müssen vom Typ her zu den Parametern passen - wir prüfen dies von links her in der Parameterliste.

Anderenfalls rufen wir vermutlich gerade eine Closure auf. Hier kennen wir nur den `FunType` und nicht die `FunDecl` (die war irgendwo in einem lokalen Kind-Scope, den wir hier nicht sehen). In diesem Fall fehlen uns die Informationen zu Defaultparametern, weshalb die Argumentliste exakt so lang sein muss wie die Parameterliste. Zusätzlich müssen die Typen komplett paarweise kompatibel sein (kein Auffüllen fehlender Argumente mit Defaultwerten).

Jetzt brauchen wir nur noch einige kleine Hilfsmethoden, um das Prüfen der Argumente vs. Parameter zu erledigen:

``` java
protected void checkArgsWithDefaults(List<Expr> args, List<VarDecl> params) {
    // #args > #params is an error
    if (args.size() > params.size()) throw new RuntimeException("arguments in funcall exceed params in fundecl");

    // remaining params must have init expression (default value)
    boolean missingInit = params.stream().skip(args.size()).map(VarDecl::init).anyMatch(Optional::isEmpty);
    if (missingInit) throw new RuntimeException("found at least one remaining param w/o init expression");

    // check matching types: args vs. params (from left side of params)
    List<Type> paramTypes = params.stream().limit(args.size()).map(VarDecl::type).toList();
    checkFullArguments(args, paramTypes);
}

protected void checkFullArguments(List<Expr> args, List<Type> params) {
    // #args != #params is an error
    if (args.size() != params.size()) throw new RuntimeException("call to closure: need as many args as params");

    // check matching types: args vs. params
    for (int i = 0; i < args.size(); i++) {
        Type param = check(params.get(i)); // param: check for class types
        Type arg = check(args.get(i)); // arg: type of expr
        checkTypes(param, arg); // compare types: expected=param, actual=arg
    }
}
```

> [!TIP]
>
> Die Operation `skip(n)` in einem Stream überspringt die ersten `n` Elemente. Die weiteren Operationen arbeiten dann nur auf den verbleibenden Elementen (bzw. werden nicht ausgeführt, falls der Stream durch `skip()` leer geworden ist).
>
> Die Operation `limit(n)` betrachtet umgekehrt nur die ersten `n` Elemente im Stream.
>
> In `checkFullArguments()` prüfen wir zunächst, ob die Längen der Parameterliste und der Argumentliste gleich sind. Falls ja, prüfen wir die Typen von Parametern und Argumenten paarweise. Diese Funktion wird beim Prüfen von Closures genutzt, weil hier an der Aufrufstelle nur das `FunType` bekannt ist und Informationen über mögliche Defaultparameter fehlen.
>
> In `checkArgsWithDefaults()` haben wir den Fall, dass wir bei Bedarf Defaultwerte nutzen können. Wir schließen zunächst aus, dass wir mehr Argumente als Funktionsparameter haben. Weniger Argumente als Funktionsparameter sind ok, solange wir für die restlichen Parameter Defaults haben. Wir skippen entsprechend so viele Parameter, wie wir Argumente bekommen haben, und prüfen für die restlichen Parameter, ob der Initialisierungsausdruck gesetzt ist. Wenn das erfüllt ist, müssen wir nun nur noch die vorhanden Argumente mit den dazugehörigen Parametern paarweise prüfen (deshalb das `limit()` auf die Anzahl der Argumente).

## Defaultwerte im Interpreter für Funktionen

Wir haben bisher für unsere Typen passende Defaultwerte im Interpreter definiert; beispielsweise nutzt unser Lispy-Interpreter für nicht initialisierte `int`-Variablen den Wert 0.

Für `void` haben wir oben bereits einen passenden Wert definiert: `UNIT`.

Für den `FunType` wird es spannender. Wir haben im `FunType` die Liste der Parametertypen und den Rückgabetyp der Funktion. Wir müssen nun ein `Value` bauen, welches kompatibel zu `Callable` ist und bei einem Aufruf im Interpreter nichts tut (eine [*NOOP*](https://de.wikipedia.org/wiki/Nulloperation) realisiert). Die Rückgabe können wir aus dem Defaultwert für den Rückgabetyp im `FunType` bestimmen:

``` java
@Override
protected Value defaultFor(Type t) {
    if (t == VOID) return UNIT;
    if (t instanceof FunType ft) return (NativeFunVal) _ -> defaultFor(ft.type());
    return super.defaultFor(t);
}
```

Unabhängig von den übergebenen Argumenten liefert der Lambda-Ausdruck stets den Defaultwert für den Rückgabetyp der Funktion.

Damit sollte dann beispielsweise das Programm

``` clojure
(def x : ((int) -> int))
(x 1)
```

den Default für `int` liefern (eine 0), und

``` clojure
(def x : (() -> void))
(x)
```

sollte `UNIT` liefern (der Default für `void`).

## Wrap-Up

-   Interpretation von Funktionen:
    -   `FunVal`: Wert für Funktionen (Parameter, Körper, Definitions-Environment)
    -   Jeder Aufruf erzeugt eigene Scopes: Closure-Environment -\> Parameter -\> Body
    -   `return`: Ergebniswert per `ReturnSignal` (Exception) (und über `finally` wird das aufrufende Environment wieder hergestellt)

<!-- -->

-   Resolver-Scopes müssen die Environment-Kette des Interpreters spiegeln
-   Hoisting bindet Funktionsnamen vor Verarbeitung der Statements eines Scopes
-   Typechecker prüft Aufrufe und Rückgaben; Defaults nur bei direkt bekannter `FunDecl`

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> In ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 10 "Functions" nachlesen. Auch die Darstellungen in ([Siek 2023](#ref-Siek2023python)) in Kapitel 8 "Functions" und Kapitel 9 "Lexically Scoped Functions" sind sehr hilfreich.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann erklären, warum eine Closure das Environment ihrer Definition und nicht das Environment ihres Aufrufs verwendet.
> -   k2: Ich kann erläutern, weshalb Parameter und Funktionskörper in diesem Entwurf zwei aufeinanderfolgende Scopes bilden.
> -   k3: Ich kann für einen gegebenen Funktionsaufruf die entstehenden Environments und die Bindungen der Parameter skizzieren.
> -   k3: Ich kann für einen direkten Funktionsaufruf prüfen, ob Argumentzahl, Argumenttypen und fehlende Defaultwerte zulässig sind.
> -   k3: Ich kann den Resolver für `FunDecl` und `ReturnStmt` so ergänzen, dass Namenstiefen und die Gültigkeit von `return` korrekt bestimmt werden.
> -   k4: Ich kann bei einem fehlerhaften Aufruf mit Closure oder Rekursion feststellen, ob die Ursache im Hoisting, in der Scope-Tiefe oder in der Wiederverwendung eines Aufruf-Environments liegt.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Closure: Definitions-Environment oder Aufruf-Environment**
>
> Betrachten Sie das folgende Programm:
>
> ``` clojure
> (def x : int 10)
>
> (defn makeReader () : (() -> int)
>     (let ((x : int 20))
>         (defn readX () : int
>             (return x))
>         (return readX)))
>
> (def readX : (() -> int) (makeReader))
>
> (let ((x : int 30))
>     (readX))
> ```
>
> 1.  Zeichnen Sie die relevanten Environments zum Zeitpunkt der Definition und zum Zeitpunkt des Aufrufs von `readX`.
> 2.  Markieren Sie, welches Environment `readX` als Closure speichert.
> 3.  Welchen Wert liefert `(readX)`? Begründen Sie Ihre Antwort anhand der Environment-Kette.
> 4.  Was wäre anders, wenn das Parameter-Environment von `readX` ein Kind des Environments an der Aufrufstelle wäre?
>
> **Defaultwerte: Reihenfolge beim Binden**
>
> Betrachten Sie:
>
> ``` clojure
> (defn addOffset ((x:int) (y:int (+ x 1))) : int
>     (return (+ x y)))
>
> (addOffset 10)
> ```
>
> 1.  Verfolgen Sie den Aufruf `(addOffset 10)` mit dieser Reihenfolge. In welchem Environment wird `(+ x 1)` ausgewertet? Ist `x` zu diesem Zeitpunkt bereits gebunden?
> 2.  Was ergibt die Auswertung, wenn die Parameter stattdessen der Reihe nach gebunden werden?
> 3.  Formulieren Sie den Binde- und Auswertungsablauf als Pseudocode. Verwenden Sie dabei zunächst das Argument für `x` und werten Sie danach den Defaultwert für `y` aus.
>
> **Hoisting, Resolver und Environment-Kette**
>
> Betrachten Sie:
>
> ``` clojure
> (defn even ((n:int)) : bool
>     (if (== n 0)
>         (return true)
>         (else (return (odd (- n 1))))))
>
> (defn odd ((n:int)) : bool
>     (if (== n 0)
>         (return false)
>         (else (return (even (- n 1))))))
>
> (even 4)
> ```
>
> Zusätzlich betrachten Sie diesen fehlerhaften Ausschnitt:
>
> ``` clojure
> (defn outside () : int
>     (return 1))
>
> (return 2)
> ```
>
> 1.  Für `even` und `odd`: Erklären Sie, warum der Aufruf von `odd` innerhalb von `even` auch dann aufgelöst werden kann, wenn `odd` im Programmtext noch nicht verarbeitet wurde.
> 2.  Skizzieren Sie, welche Einträge beim Betreten des globalen Scopes im Resolver und im Interpreter vorab angelegt werden.
> 3.  Erklären Sie, warum der Interpreter die `FunVal`-Werte vor der normalen Ausführung der Statements benötigt.
> 4.  Für den zweiten Ausschnitt: Welche `return`-Anweisung muss der Resolver zurückweisen, und woran erkennt er das?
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

<blockquote><p><sup><sub><strong>Last modified:</strong> cdec7c5 2027-01-02 lecture: use better name for collection of scopes<br></sub></sup></p></blockquote>
