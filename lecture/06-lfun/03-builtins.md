# L-Fun: Eingebaute Funktionen (builtins)

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Builtin-Funktionen wie `print` können in Lispy aufgerufen werden, obwohl ihre Definition nicht im Quelltext und damit nicht im AST steht. Trotzdem benötigen Nameresolver und Typechecker einen sichtbaren Namen und eine Funktionssignatur. Der Interpreter benötigt dagegen einen ausführbaren Funktionswert.
>
> Eine `BuiltinFunDef` hält Namen, Parametertypen, Rückgabetyp und die in Java geschriebene Implementierung zusammen. Für die statische Analyse erzeugen wir daraus eine künstliche `FunDecl` und binden sie vor der Namensauflösung im globalen Scope. Sie dient als Signatur für Aufrufe; ihr leerer Funktionskörper wird nicht wie eine normale Funktionsdefinition analysiert. Für die Laufzeit legen wir die Implementierung als `NativeFunVal` im globalen Environment ab. Dadurch kann der Interpreter den Wert mit der vom Nameresolver ermittelten Tiefe erreichen.
>
> Beim Aufruf wertet der Interpreter zuerst den Callee und die Argumente aus. Ein `FunVal` wird wie bisher mit Funktions-Environments und Lispy-Statements ausgeführt; bei einem `NativeFunVal` ruft er unmittelbar dessen Java-Methode `apply()` auf. Das Prelude richtet beide Einträge vor Analyse und Ausführung ein. In der gezeigten einfachen Variante haben Builtins keine Defaultparameter. Die deklarierte Signatur ist ein Vertrag, den die native Implementierung einhalten muss.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/oExiTkfcnKo)\], \[\[HSBI\](https://medienportal.hsbi.de/video/cb-l-fun-eingebaute-funktionen-builtins/a774236d2ce774d680037c634f15d8d9\]
>
> </details>

## Im Interpreter eingebaute Funktionen

Wir haben bereits eine im Interpreter eingebaute Funktion gesehen:

``` clojure
(print 42)
```

Diese Funktion kann man in Lispy einfach so aufrufen, ohne sie vorher definieren zu müssen.

Signatur: `print : int -> void`

**PROBLEM**:

-   Die **Definition** einer eingebauten Funktion steht **nicht im Quelltext** (und damit **nicht** im AST).
-   Der Aufruf erscheint als `CallExpr(VarExpr("print"), ...)` im AST.

Trotzdem muss sie

-   bei der **statischen Analyse** einen **Namen** und eine **Signatur** haben

    Wir sehen die Aufrufe als `CallExpr(VarExpr("print"), ...)` im AST. Der Nameresolver muss den Funktionsnamen auflösen (ist er sichtbar?), der Typechecker muss den Funktionstyp prüfen (passen die Parameter, passt der Rückgabetyp im Aufrufkontext?)

-   zur **Laufzeit** eine **ausführbare Implementierung** besitzen

    Wir sehen die Aufrufe als `CallExpr(VarExpr("print"), ...)` im AST. Der Interpreter liest anhand der gespeicherten Auflösung den Funktionswert aus dem passenden Environment, baut die Environment auf und ab, bindet die Parameter und evaluiert den Funktionskörper.

## Modellierung von Builtins

Für eingebaute Funktionen (auch "native Funktionen" oder "builtin Funktionen" oder kurz "Builtins" genannt) brauchen wir:

-   Name
-   Liste mit Parametertypen
-   Rückgabetyp
-   Implementierung in Hostsprache (Lambda, Methodenreferenz, ...)

``` java
public record BuiltinFunDef(String name,
                            Type type,
                            List<Type> params,
                            NativeFunVal impl) {}
```

``` java
public interface NativeFunVal extends Callable {
    Value apply(List<Value> args);
}
```

> [!TIP]
>
> ### Exkurs für Interessierte
>
> #### Erinnerung: Funktionales Interface
>
> Das `NativeFunVal` ist ein **funktionales Interface**. Wir können also beispielsweise einen passenden Lambda-Ausdruck oder eine geeignete Methodenreferenz einsetzen an den Stellen, wo wir ein `NativeFunVal` erwarten.
>
> Beispiel:
>
> ``` java
> // Definition des Lambda-Ausdrucks
> NativeFunVal foo = (List<Value> argsList) -> {
>                         argsList.forEach(IO::println);
>                         return UNIT; // Rückgabewert, da apply() Value zurückgeben muss
>                     };
>
> // Erstellen einer Liste von Value-Objekten
> List<Value> v = List.of(new IntVal(1), new IntVal(2), new IntVal(3));
>
> // Aufruf der apply-Methode
> Value result = foo.apply(v);
> IO.println("Result: " + result);
> ```
>
> #### Designentscheidung: Eigenes Interface oder JDK-Interface?
>
> Das `NativeFunVal` braucht eigentlich nicht unbedingt ein eigenes Interface. Wir könnten auch einfach das bereits in Java vorhandene `Function<T, R>: R apply(T t)` einsetzen.
>
> Durch unser selbst definiertes Interface können wir diesen Typ zu einem `Callable`, also einem `Value`, machen und die Integration in den Interpreter wird lesbarer.
>
> Letztlich ist das eine Designentscheidung, die hier zugunsten des selbstdefinierten Typs gefallen ist.

## Beispiel: Implementierung der 'print()'-Funktion

Damit kann man die obige `print()`-Funktion in unserer Hostsprache Java so darstellen:

``` java
public static BuiltinFunDef PRINT =
    new BuiltinFunDef(
        "print",
        BuiltinType.VOID,
        List.of(BuiltinType.INT),
        args -> {
            int x = asInt(args.getFirst());
            IO.println(x);
            return UNIT;
        });
```

## Semantische Analyse: Wir brauchen einen künstlichen AST-Knoten

Für die Builtins finden wir nur die Funktionsaufrufe im AST.

Der Nameresolver muss für die `CallExpr` prüfen, ob der Callee (hier unsere eingebaute Funktion) in diesem Scope sichtbar ist.

Der Typechecker muss für die `CallExpr` prüfen:

-   hat der Callee einen Funktionstyp
-   haben die Argumentausdrücke die passenden Typen
-   passt der deklarierte Rückgabetyp zum Aufrufkontext - welcher Typ wird an der Aufrufstelle erwartet

Sowohl Nameresolver als auch Typechecker führen diese Prüfungen bei den nutzerdefinierten Funktionen anhand der Funktionsdefinition, also anhand des in den Scopes gebundenen `FunDecl`-AST-Knotens durch.

**Lösung**: Wir müssen für unsere Builtins eigentlich nur einen künstlichen AST-Knoten erzeugen und diesen im globalen Scope registrieren.

``` java
// in BuiltinFunDef:
public FunDecl toFuncDecl() {
    List<VarDecl> p = params.stream().map(t -> new VarDecl("", t)).toList();
    BlockStmt b = new BlockStmt(List.of());
    return new FunDecl(name, type, p, b);
}
```

Für die Prüfungen in Nameresolver und Typechecker brauchen wir den Namen der Funktion, den Rückgabetyp und die Liste der Parameter als `List<VarDecl>`.

Den Namen können wir direkt aus unserer Definition übernehmen. Den Rückgabetyp ebenso.

Für die Liste der Parameter erzeugen wir Dummy-Parameter ohne Namen und ohne Initialisierungsausdruck, aber mit dem in der Builtin-Definition vermerkten Typen. Der Typechecker interessiert sich bei der Prüfung des `CallExpr` nicht für die Parameternamen, deshalb reicht das so aus.

**Wichtig**: In diesem einfachen Prelude haben Builtins keine Defaultparameter!

Eine normale `FunDecl` hat dann noch die Liste der Statements im Funktionskörper, verpackt als `BlockStmt` im AST. Unsere eingebaute Funktion hat *keine* Statements, sondern nur die Implementierung in der Hostsprache. Entsprechend erzeugen wir einfach ein `BlockStmt` mit einer leeren Liste. Da dieses künstliche `FunDecl`-Objekt nicht im AST auftaucht und also weder von Nameresolver noch Typechecker als `FunDecl` verarbeitet wird, passt das so. Das künstliche `FunDecl`-Objekt dient nur als manueller Eintrag im globalen Scope für die Verarbeitung der `CallExpr`.

Dann brauchen wir nur noch eine Möglichkeit, diesen Dummy-`FunDecl`-Knoten in den globalen Scope zu binden. Die builtin-Funktion soll ja überall sichtbar sein, also kommt nur der globale Scope in Betracht.

An dieser Stelle kommt uns unser Sidetable zunutze, der u.a. den globalen Scope festhält. Hier können wir unsere Builtin-Funktion registrieren, **bevor** wir das `SemaInfo`-Objekt an den Nameresolver und Typechecker weiterreichen:

``` java
public void bind(SemaInfo sema, BuiltinFunDef builtin) {
    FunDecl decl = builtin.toFuncDecl();
    sema.globalScope.bind(builtin.name(), decl);
}
```

Das ist nur eine Skizze. Wir werden weiter unten das Binden im `SemaInfo` verallgemeinern.

Das Binden der Builtins muss **vor** dem Verarbeiten des AST erfolgen. Bei Namenskollisionen, etwa einer nutzerdefinierten Funktion `print()` würde es wie gewohnt einen Fehler geben.

## Laufzeit: Wir brauchen ein künstliches Callable

Für die Builtins finden wir nur die Funktionsaufrufe im AST.

Der Interpreter muss für eine `CallExpr` ausführen:

-   Callee aus dem richtigen Environment holen -\> damit haben wir ein `Callable` (bisher entweder `FunVal` oder gerade neu `NativeFunVal`)
-   Argumentausdrücke im Aufrufkontext auswerten -\> Liste der Argumentwerte
-   Bei benutzerdefinierten Funktionen:
    -   Parameter-Scope als Kind des Closure-Scopes anlegen
    -   Parameter binden
    -   Funktionskörper-Scope als Kind des Parameter-Scopes anlegen
    -   Statements im Funktionskörper im Funktionskörper-Scope ausführen
    -   Aufrufer-Scope wieder einsetzen und ggf. ein `return` ausführen

Unser Builtin hat aber keine richtigen Lispy-Parameternamen, wir hatten nur die Typen (keine Parameternamen). Außerdem haben wir gar keine Statements (keinen Lispy-Funktionskörper), sondern eine in der Hostsprache geschriebene ausführbare Funktion über `NativeFunVal`!

**Idee**: Wir erzeugen ein künstliches `Callable`, welches aber einen anderen Typ hat als die normalen Funktionen: `NativeFunVal` statt `FunVal`. Und wir ändern unseren Aufrufmodus ein wenig, abhängig vom konkreten Typ des `Callable`.

``` java
// in BuiltinFunDef:
public Callable toCallable() {
    return impl();
}
```

Zur Erinnerung: In `BuiltinFunDef` liegt im Feld `impl` bereits eine ausführbare Funktion mit der Signatur `Value apply(List<Value>)`:

``` java
public record BuiltinFunDef(String name, Type type, List<Type> params, NativeFunVal impl) {}
public interface NativeFunVal extends Callable { Value apply(List<Value> args); }
```

Die Arbeit ist hier also einfach - wir müssen einfach nur das Feld `impl` zurückgeben.

Dann brauchen wir nur noch eine Möglichkeit, diesen `NativeFunVal`-Wert im globalen Environment zu definieren.

**Scope und Environment müssen hinsichtlich der Tiefe zusammenpassen.**

Da wir den künstlichen `FunDecl`-Knoten im globalen Scope eingebunden hatten, hat der Nameresolver für alle Aufrufe die Tiefe hoch zum globalen Scope berechnet. Das muss jetzt in unseren Environments entsprechend abgebildet sein - deshalb definieren wir den `NativeFunVal`-Wert direkt im globalen Environment.

Auch hier können wir das Feld im Sidetable nutzen, **bevor** wir das `SemaInfo`-Objekt an den Interpreter weiterreichen:

``` java
public void define(SemaInfo sema, BuiltinFunDef builtin) {
    Callable value = builtin.toCallable();
    sema.globalEnv.define(builtin.name(), value);
}
```

Das ist nur eine Skizze. Wir werden weiter unten das Definieren im `SemaInfo` verallgemeinern.

Das Definieren der Builtins muss **vor** dem Verarbeiten des AST erfolgen.

## Interpreter: Anpassen des Funktionsaufrufs

Wir haben jetzt zwei verschiedene `Callable`: `FunVal` und `NativeFunVal`, d.h. der Callee kann aktuell zu einem der beiden Typen auflösen. Für `FunVal` haben wir bereits eine Behandlung in `apply()` definiert, für `NativeFunVal` müssen wir das noch ergänzen:

``` java
// InterpreterLfun, in Value eval(Expr expr):
    case CallExpr(Expr callee, List<Expr> args) -> {
        Value fn = eval(callee);

        List<Value> as = args.stream().map(this::eval).toList();

        yield switch (fn) {
            case FunVal f -> apply(f, as);
            case NativeFunVal nf -> nf.apply(as); // NEU
            default -> throw new RuntimeException("function expected");
        };
    }
```

Den Fall `case NativeFunVal nf -> nf.apply(as);` hatten wir bereits in [L-Fun: Benutzerdefinierte Funktionen](./02-functions.md) gesehen, aber erstmal ignoriert. Jetzt nutzen wir diesen Zweig.

Das `NativeFunVal nf` hat ja die Signatur `Value apply(List<Value>)`. Wir rufen hier also einfach nur die in `nf` gespeicherte Implementierung über `apply()` auf und übergeben die Liste der bereits ausgewerteten Argumente.

Da die Implementierung in der Hostsprache erfolgt (Lambda-Ausdruck, Methodenreferenz, ...) und direkt auf den übergebenen Werten in der Java-VM läuft, brauchen wir im Interpreter keine Environments auf- und abbauen und Parameter binden und Statements (wir haben gar keine) ausführen ...

> [!TIP]
>
> ### Designentscheidung
>
> Im ([Nystrom 2021](#ref-Nystrom2021)) wird das etwas anders gemacht: Dort wird ein gemeinsames Interface für benutzerdefinierte Funktionen und Builtins mit einer `apply()`-Methode definiert. Der Interpreter macht selbst keine aktive Fallunterscheidung. Diese passiert in den implementierenden Klassen für das `FunVal`. Allerdings müssen diese dann auch die Environments auf- und abbauen und die Parameter binden - d.h. hier muss der **Interpreter als Argument** mitgegeben werden und **Kernfunktionalität des Interpreters** (Felder: aktuelles Environment `env`, Methoden `exec()`, `eval()`, ...) müssen **von außen sichtbar** sein. Das erscheint aus SWE-Sicht irgendwie nicht besonders attraktiv.
>
> Deshalb hier der Weg andersherum: Der Interpreter unterscheidet, ob benutzerdefinierte Funktion oder Builtin. Benutzerdefinierte Funktionen werden vom Interpreter ausgeführt. Native Funktionen führen ihre Implementierung selbst aus.
>
> So muss der Interpreter nicht als Argument an jede native Funktion weitergereicht werden. Dafür unterscheidet der Interpreter beim Aufruf explizit die beiden Funktionsarten.

## Ein BuiltinFunDef - zwei Zeitpunkte, zwei Repräsentationen

-   Statische Analyse: künstlicher AST-Knoten `print : int -> void`
-   Laufzeit: ein nativer Funktionswert, der einen Integer ausgibt

Über ein "Prelude" stellen wir beide Repräsentationen bereit.

| Phase | Benötigte Information | Repräsentation | Eintrag |
|---------------------|---------------------|-------------|------------------|
| Nameresolver, Typechecker | Name und Signatur | `FunDecl` | globaler Scope |
| Interpreter | Name und Implementierung | `NativeFunVal` | globales Environment |

Das Prelude wird vor der Analyse beziehungsweise vor der Ausführung in die jeweiligen Strukturen (globaler Scope, globales Environment) eingetragen. Die Einträge stammen aus derselben Definition `BuiltinFunDef`. Die Angaben stehen so an einer zentralen Stelle; die Implementierung muss den deklarierten Vertrag dennoch selbst einhalten.

``` java
public class SemaInfo {
    // === Side Table ===
    public Map<Stmt, Scope> scopes = new IdentityHashMap<>();
    public Map<Expr, Resolution> decls = new IdentityHashMap<>();
    public Map<Expr, Type> types = new IdentityHashMap<>();
    public Scope globalScope = new Scope();
    public Env globalEnv = new Env();

    // === Prelude ===
    public SemaInfo preloadFun(BuiltinFunDef function) {
        globalScope.bind(function.name(), function.toFuncDecl());
        globalEnv.define(function.name(), function.toCallable());
        return this;
    }
}
```

## Einbindung in die Pipeline: Funktionsdeklaration und Funktionsaufruf

### Semantische Analyse:

-   `FunDecl`:
    -   Name plus AST-Knoten wird im Scope gebunden;
    -   Namen und Typen werden geprüft: Die Signatur wird geprüft, die Parameter werden für den Funktionskörper gebunden und der Funktionskörper wird analysiert.
-   `CallExpr`:
    -   Der Nameresolver löst den Namen auf: `FunDecl`-AST-Knoten gefunden plus Tiefeninformation.
    -   Der Typechecker prüft den Typ des Aufrufausdrucks sowie Anzahl und Typen der Argumente.

### Runtime:

-   `FunDecl`: Eine Funktionsdeklaration erzeugt einen Funktionswert im Environment -\> Name plus `FunVal` wird im Environment definiert.
-   `CallExpr`: Ein Aufruf wertet die aufrufbare Funktion und die Argumente aus und führt die passende Implementierung aus -\> Name wird im Environment gesucht, Argumente werden evaluiert
    -   `FunVal` gefunden: Parameter werden als Namen plus Wert im Kind-Environment definiert, Statements im Funktionskörper werden ausgeführt
    -   `NativeFunVal` gefunden: Aufruf der Methode `appy()` mit den evaluierten Argumentwerten

### Builtin-Funktionen: Funktionsdeklaration `FunDecl` und Funktionsaufruf `CallExpr`

-   Semantische Analyse:
    -   Vor der Namensauflösung wird die Signatur als künstliches `FunDecl` im globalen Scope eingetragen.
    -   Ein Funktionsaufruf wird anschließend wie ein normaler Funktionsaufruf geprüft.
-   Runtime:
    -   Vor der Ausführung wird der native Funktionswert als `NativeFunVal` im globalen Environment eingetragen.
    -   Zur Laufzeit unterscheidet der Interpreter zwischen benutzerdefinierten und nativen Funktionswerten.

### Resultierende Pipeline für L-Fun

``` java
    var input = CharStreams.fromString(source);
    var lexer = new LispyLexer(input);
    var tokens = new CommonTokenStream(lexer);
    var parser = new LispyParser(tokens);
    var tree = parser.lfun();

    var astBuilder = new LispyAstBuilderLfun();
    var ast = astBuilder.visitLfun(tree);

    var sema = new SemaInfo().preloadFun(PRINT);

    new NameResolverLfun().resolve(ast, sema);
    new TypeCheckerLfun().check(ast, sema);

    var value = new InterpreterLfun().interpret(ast, sema);
```

## Wrap-up

-   **Repräsentation** über `BuiltinFunDef`

<!-- -->

-   **Builtin-Aufruf im AST**: `CallExpr(VarExpr("print"), ...)` (ohne Funktionsdefinition im Quelltext!)

<!-- -->

-   **Statische Analyse**: Künstliche `FunDecl` macht Name und Signatur im globalen Scope bekannt
-   **Laufzeit**: `NativeFunVal` stellt Java-Implementierung im globalen Environment bereit
    -   `FunVal` führt Lispy-Code aus
    -   `NativeFunVal` verarbeitet ausgewertete Argumentwerte direkt

<!-- -->

-   **Prelude:** Beide globale Einträge **vor Analyse und Ausführung** aus selber `BuiltinFunDef`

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
> -   k2: Ich kann erklären, warum ein Builtin sowohl einen Eintrag im globalen Scope als auch einen Wert im globalen Environment benötigt.
> -   k2: Ich kann die Aufgaben von `BuiltinFunDef`, künstlicher `FunDecl` und `NativeFunVal` voneinander abgrenzen.
> -   k3: Ich kann aus Name, Parametertypen und Rückgabetyp einer Builtin-Funktion eine passende künstliche `FunDecl` ableiten.
> -   k3: Ich kann eine Builtin-Funktion im Prelude für semantische Analyse und Ausführung registrieren.
> -   k3: Ich kann für einen gegebenen `CallExpr` beschreiben, ob der Interpreter `FunVal` oder `NativeFunVal` ausführt und welche Argumentwerte übergeben werden.
> -   k4: Ich kann bei einer fehlerhaften Prelude-Einbindung prüfen, ob Signatur, Laufzeitwert und globale Bindungen zusammenpassen.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Wo fehlt `print()`?**
>
> Betrachten Sie die folgenden drei Varianten der oben gezeigten L-Fun-Pipeline:
>
> 1.  `print()` wird nur im globalen Scope gebunden.
> 2.  `print()` wird nur im globalen Environment definiert.
> 3.  `print()` wird in beiden Strukturen eingetragen.
>
> Notieren Sie für `(print 42)`, welche Variante funktioniert und an welcher Stelle die anderen scheitern: Namensauflösung, Typprüfung oder Ausführung.
>
> **Ein zweites Builtin entwerfen**
>
> Skizzieren Sie eine `BuiltinFunDef` `SQUARE` mit der Signatur `square : int -> int`, die das Quadrat ihres Arguments zurückgibt.
>
> Stellen Sie die beiden Einträge, die `preloadFun(SQUARE)` erzeugt, dar. Was sollte der Typechecker bei `(square 3)` und `(square (print 3))` feststellen?
>
> **Doppelte Bedeutung von print()**
>
> Betrachten Sie das folgende Lispy-L-Fun-Programm:
>
> ``` clojure
> (defn print ((x:int)) : int
>   (return x))
> (print 42)
> ```
>
> Was passiert bei der Verarbeitung in unserer L-Fun-Pipeline und warum und wann?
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
