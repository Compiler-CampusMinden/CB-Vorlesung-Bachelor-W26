# L-Class: Semantische Analyse

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Mit L-Class kommen Klassendeklarationen, Klassentypen, `this`, Objektausdrücke und Memberzugriffe zur semantischen Analyse hinzu. Der Nameresolver bindet den Klassennamen im umgebenden Scope und löst Klassentypen lexikalisch auf. Ein temporärer Scope dient dazu, doppelte Namen unter Feldern und Methoden zurückzuweisen; er ist nicht für spätere Memberzugriffe bestimmt. Für Methoden legt der Resolver einen zusätzlichen Scope mit `this` an. Dieser Scope muss der späteren Environment-Kette des Interpreters entsprechen, damit die berechneten Namenstiefen stimmen.
>
> Bei `(. obj member)` wird zunächst der Receiver-Ausdruck regulär analysiert. Der Membername wird dagegen nicht lexikalisch gesucht: Der Typechecker bestimmt anhand des statischen Klassentyps des Receivers, welches Feld oder welche Methode gemeint ist. Er hält die gefundene Memberdeklaration in einem Sidetable fest und liefert den Feldtyp beziehungsweise den Funktionstyp der Methode. Klassentypen werden über ihre aufgelöste `ClassDecl` verglichen, nicht über ihre Schreibweise/Namen. Bei `(object ...)` prüft der Typechecker die Feldnamen und die Typen der Initialisierungsausdrücke.
>
> </details>

## Klassen: Von der Eingabe zum AST

``` clojure
(defc Point
    (def x : int)
    (defn m () : int (return 11)))

(def p : Point)
(. p x)
((. p m))
```

Daraus ergibt sich nach dem Parsen dieser AST:

    +-- ClassDecl("Point")
    |   +-- fields
    |   |   +-- VarDecl("x", int)
    |   +-- methods
    |       +-- FunDecl("m", int)
    |       |   +-- params
    |       +-- BlockStmt
    |           +-- ReturnStmt
    |               +-- IntLiteral(11)
    +-- VarDecl("p")
    |   +-- ClassType("Point")
    +-- MemberAccessExpr
    |   +-- VarExpr("p")
    |   +-- "x"
    +-- CallExpr
        +-- MemberAccessExpr
        |   +-- VarExpr("p")
        |   +-- "m"
        +-- args

Wir haben für Klassen die Deklaration und die Instanziierung sowie den Umgang mit den Members gesehen. Diese müssen wir in unsere Pipeline einbauen. Dabei gilt es einige Randbedingungen zu beachten:

-   Neue Knoten im AST:
    -   Klassendeklaration (Statement) als `ClassDecl(String name, List<VarDecl> fields, List<FunDecl> methods)`
    -   `this` (Expression) als `ThisExpr()`
    -   Memberzugriff (Expression) als `MemberAccessExpr(Expr receiver, String memberName)`
    -   `(object ...)`-Form (Expression) erscheint als `ObjExpr(ClassType klass, List<FieldInit> fields)`
    -   Tupel für Name-/Ausdruck-Paare: `FieldInit(String fieldName, Expr value)` (weder Expression noch Statement)

<!-- -->

-   Randbedingungen und Designentscheidungen
    -   Keine expliziten Sichtbarkeiten, alles "`public`"
    -   Objekterzeugung durch Definition einer Variablen `(def var Point)` oder `ObjExpr`
        -   Bereitstellung eines automatischen parameterlosen Defaultkonstruktors (belegt alle Felder mit ihren Defaultwerten für den jeweiligen Typ)
        -   `ObjExpr` erzeugt neues Objekt mit angegebenen Initialisierungen:
            -   Es muss mindestens eine Initialisierung (Name, Ausdruck) angegeben werden
            -   Es darf keine mehrfachen Initialisierungen geben: `(object Point (y 2) (y 4))` wäre ein Fehler
            -   Die verwendeten Namen müssen zu Feldern in der Klasse passen
            -   Die Typen der Initialisierungsausdrücke müssen zu den Feldtypen passen
    -   Membernamen müssen eindeutig sein
        -   Kein Überladen von Methoden
        -   Feldnamen und Methodennamen müssen sich unterscheiden
    -   Keine Initialisierungsausdrücke für Felder
    -   Felder dürfen nicht vom selben Typ wie die Klasse sein
    -   Felder können einen Funktionstyp als Typ haben
    -   Methoden können (wie Funktionen) Defaultparameter haben
    -   Zugriff auf Member
        -   Von außen über den Dot-Operator `(. obj member)`
        -   Dabei kann `obj` ein beliebiger Ausdruck sein, der zu einem Objekt evaluieren muss
        -   Innerhalb von Methoden Memberzugriff nur qualifiziert mit `this`: `(. this member)`
        -   Member werden **nicht lexikalisch aufgelöst**
    -   Lexikalische Auflösung nicht-qualifizierter Namen in Methoden: Methodenbody, Parameterscope, `this`-Scope, Scope zur Definitionszeit der Klasse/Methode
    -   `this` darf nur innerhalb von Methoden vorkommen
    -   `(. p f)` liefert eine gebundene Methode zurück:
        -   Suche nach `f` in der Klasse von `p`
        -   Nach dem Finden der Methode in der Klasse `P` ein Kind-Scope von ihrem Closure-Scope angelegt
        -   Darin wird der Name `this` an das jeweilige aufrufende Objekt gebunden.
        -   Diesen Kindscope nutzt man nun, um eine **neue** Funktion zu definieren:
            -   Parameterliste und Liste der Statements im Body werden übernommen,
            -   als Closure-Scope wird der Kindscope mit dem `this` benutzt.
    -   Übergabe von Objekten an Funktion und Rückgabe stets per **Call-by-Value** (rekursive Kopie -\> Laufzeit, vgl. [L-Class: Laufzeit](./03-runtime.md))
    -   Klassen können verschachtelt definiert werden, beispielsweise in einem lokalen Scope o.ä.

<!-- -->

-   Interessant, aber hier nicht betrachtet:
    -   Weitere Konstruktoren (Copy-Konstruktor, User-defined Ctors, ...)
    -   Referenz- und Pointer-Typen
    -   Speicherverwaltung

## Namensauflösung einer Klassendeklaration

Der wichtigste neue Baustein im AST ist die `ClassDecl(String name, List<VarDecl> fields, List<FunDecl> methods)`. Diesen binden wir im Nameresolver in `resolve(stmt)` als neuen Fall ein:

``` java
    // NameResolverLclass, resolve(stmt)
    case ClassDecl cls -> {
        scope.bind(cls.name(), cls);

        // check for duplicate member names
        beginScope();
        hoistFunctions(cls.methods(), scope); // bind method in dummy scope, avoid duplicates
        cls.fields().forEach(this::resolve);  // bind field in dummy scope, avoid duplicates
        endScope();

        // resolve remaining method structure: params and method body
        beginScope();
        scope.bind("this", cls); // "this" in scope between enclosing and parameter scope
        cls.methods().forEach(this::resolve);
        endScope();
    }
```

Wir binden zunächst den Deklarationsknoten im AST an den Klassennamen im aktuellen Scope. Damit kann dieser Klassenname sowohl für Felder als auch in den Methoden als Typ verwendet werden. Bei Feldern wollen wir dies eigentlich nicht - hier wird der Typchecker eine entsprechende Regel bekommen.

Um die Eindeutigkeit der Membernamen zu prüfen, greifen wir zu einem Trick: Wir verwenden einen "Wegwerf"-Scope und "hoisten" die Methoden darin und lösen anschließend die Felder über die bereits existierende `VarDecl`-Behandlung auf. Dabei werden die Methodennamen und die Feldnamen im aktuellen (Wegwerf-) Scope gebunden. Da Member später nicht lexikalisch aufgelöst werden, sondern immer nur über ihre Klassenstruktur, können wir diesen Scope deshalb entfernen. Aber der Wegwerf-Scope hat seine Pflicht getan: Namen dürfen wie immer nur einmal gebunden werden, d.h. doppelte Namen würden automatisch zu einer Fehlermeldung und zum Abbruch führen. Und für die Felder haben wir über die `VarDecl` dann auch bereits die Typen aufgelöst.

Für das Auflösen der Methodenkörper legen wir einen neuen Kind-Scope unter dem aktuellen Scope (in dem auch die Klasse definiert ist) an: Hier binden wir `this` an die Klasse. Dann lösen wir jede Methode wie eine `FunDecl` auf. Später im Interpreter werden wir ebenso vorgehen, d.h. die jetzt berechneten Suchtiefen (lexikalische Auflösung) passen dann ...

> [!TIP]
>
> Der Wegwerf-Scope bindet alle Membernamen werden in sich - Duplicate werden über das Scope-System zurückgewiesen. Anschließend wird der Wegwerf-Scope wieder entfernt. Für das Auflösen der Methodenkörper wird ein **neuer** Scope erzeugt.
>
> Ein unqualifizierter Zugriff auf ein Feld `x` in einem Methodenkörper taucht als `VarExpr("x")` im AST auf. Er wird bereits beim Auflösen der Methodenkörper bei `super.resolve(e)` als unbekannter Name scheitern, da der Wegwerf-Scope mit der Member-Bindung für `x` nicht mehr existiert. Falls ein äußerer lexikalischer Name `x` existiert, wird dieser aufgelöst - das entspricht den Lispy-Regeln zur lexikalischen Auflösung.
>
> Analog beim unqualifizierten Zugriff auf eine Methode `m()` in einem Methodenkörper: Diese taucht als `CallExpr(VarExpr("m"), ())` im AST auf. Sie wird ebenfalls beim Auflösen der Methodenkörper bei `super.resolve(e)` als unbekannter Name scheitern, da der Wegwerf-Scope mit der Bindung der Methodennamen bereits entfernt wurde.

Da wir kein Hoisting und keine Vorwärtsdeklarationen für Klassen haben, können Lispy-Klassen nur jeweilse bereits vollständig definierte andere Klassen nutzen.

> [!IMPORTANT]
>
> ### Die Auflösung der Member einer Klasse erfolgt **nicht lexikalisch**!
>
> Wir haben den normalen lexikalischen Auflösemechanismus über die Scopes, quasi "nach oben" ("vertikal"). Das gilt für Variablennamen, Funktionsnamen, Klassennamen, ... Bei Klassen haben wir im Methodenkörper ebenfalls diesen "vertikalen" Auflösemechanismus über die Scopes.
>
> Die Member lösen wir aber nicht in den Scopes auf, sondern nur in der Klasse. Sobald wir mit L-Inherit auch Vererbung kennen, müssen wir hier entlang der Vererbungskette auflösen. Dies ist ein zweiter Auflösestrang, der quasi "seitlich" ("horizontal") abläuft und nur die involvierten Klassen betrifft. Letztlich passiert das immer, wenn wir eine `MemberAccessExpr(Expr receiver, String memberName)` haben: Den Receiver lösen wir normal *vertikal* über die Scopes auf, das Member dann über die gefundene Klasse *seitlich*.

> [!IMPORTANT]
>
> ### Der künstliche "this"-Scope muss zur späteren Environment-Kette passen
>
> Die vom Nameresolver berechnete Suchtiefe ist nur dann richtig, wenn der Interpreter zwischen Klassen-Closure und Parameter-Environment ebenfalls denselben zusätzlichen `this`-Scope anlegt (was er tun wird - siehe [L-Class: Laufzeit](./03-runtime.md)).
>
> Beide Systeme (Nameresolver und Interpreter) müssen also **gemeinsam betrachtet werden und eng aufeinander abgestimmt** sein.

## Namensauflösung der neuen Expressions

Wir müssen für die drei neuen Expressions in `resolve(expr)` entsprechende Fälle anlegen:

``` java
    // NameResolverLclass, resolve(expr)
    case ObjExpr(ClassType klass, List<FieldInit> fields) -> {
        resolve(klass);  fields.forEach(f -> resolve(f.value()));
    }

    case ThisExpr e -> sema.thisDecls.put(e, scope.resolve("this"));

    case MemberAccessExpr(Expr rec, String mem) -> resolve(rec);
```

Die `ObjExpr` besteht aus dem Klassentyp sowie einer Liste mit Name-/Initausdruck-Paaren. Wir lösen jedes dieser Elemente auf.

Für jede `ThisExpr` muss lexikalisch gesucht werden. Da wir in den Methoden einen künstlichen Scope mit `this` angelegt hatten, sollten wir innerhalb von Methoden `this` in der passenden Höhe finden. Dies tragen wir analog zur `VarDecl` in einen Sidetable ein: Welche `ClassDecl` haben wir gefunden, und wie viele Schritte mussten wir nach oben gehen?

Bei einer `MemberAccessExpr` haben wir als `Expr` den Ausdruck, der zum Objekt evaluieren muss. Das kann auch `ThisExpr` sein! Diesen Ausdruck lösen wir wie immer lexikalisch auf. Den Membernamen dagegen untersuchen wir nicht lexikalisch - hier muss die Auflösung über die Klassenstruktur erfolgen. Das erledigt der Typechecker.

Wir müssen außerdem `resolve(type)` ergänzen: Der Name im `ClassType` muss lexikalisch aufgelöst werden, auch dieses Resolve-Ergebnis tragen wir in einem neuen Sidetable ein:

``` java
@Override
protected void resolve(Type type) {
    if (type instanceof ClassType ct) sema.typeDecls.put(ct, scope.resolve(ct.name()));
    else super.resolve(type);
}
```

## Sidetable: neue Felder

``` java
public class SemaInfo {

    public Scope globalScope = new Scope();
    public Env globalEnv = new Env();

    public Map<VarExpr, Resolution> varDecls = new IdentityHashMap<>();
    public Map<ThisExpr, Resolution> thisDecls = new IdentityHashMap<>();
    public Map<ClassType, Resolution> typeDecls = new IdentityHashMap<>();

    public Map<MemberAccessExpr, Stmt> memberDecls = new IdentityHashMap<>();

    public Map<ClassDecl, ClassValue> classValues = new IdentityHashMap<>();

    // ...
}
```

Wir hatten bereits für `VarExpr` die Auflösung festgehalten: Welche `VarDecl` gehört dazu, und wie viele Schritte muss man in der Scope-Hierarchie nach oben gehen? Dazu hatten wir die Klasse `Resolution` definiert: `Resolution(Stmt decl, int depth)`.

Nun brauchen wir das auch für `ThisExpr` und `ClassType`. Ein `this` wird innerhalb von Methoden auf die im künstlichen `this`-Scope gebundene `ClassDecl` aufgelöst. Der Name im `ClassType` wird lexikalisch zu der passenden Deklaration aufgelöst.

Für den Typechecker und Interpreter ist es wichtig, für eine `MemberAccessExpr` festhalten zu können, wohin der Member-Name aufgelöst wurde (Deklarationsknoten im AST). Dann muss diese Auflösung nicht immer wieder vorgenommen werden. Dies wird normalerweise die `VarDecl` des Feldes oder die `FunDecl` einer Methode in einer Klasse sein. Der gefundene AST-Knoten reicht; eine Suchtiefe gibt es nicht, weil wir Member nicht lexikalisch auflösen.

Der Interpreter kann in den meisten Fällen über `varDecls`, `thisDecls` und `typeDecls` das korrekte Environment berechnen und dort die gewünschte Information abrufen oder hinterlegen. Es gibt leider einige wenige Fälle, wo dies nicht klappt. Insbesondere brauchen wir eine Zuordnung von (im Interpreter) verarbeiteten `ClassDecl`-Knoten im AST zu den daraus in L-Class neu erzeugten `ClassValue`-Werten im Environment. Dies werden wir noch in [L-Class: Laufzeit](./03-runtime.md) genauer sehen.

Überblick über die Sidetables in Sprachversion L-Class:

| Sidetable | Auflösung | Schreiben | Lesen |
|--------|-----------------------|---------------------|---------------------|
| `varDecls` | `VarExpr` zu `VarDecl` plus Tiefe | `NameResolverLvar` | Typechecker, Interpreter |
| `thisDecls` | `ThisExpr` zu `ClassDecl` plus Tiefe | `NameResolverLclass` | Typechecker, Interpreter |
| `typeDecls` | `ClassType` zu `ClassDecl` plus Tiefe | `NameResolverLclass` | Typechecker, Interpreter |
| `memberDecls` | `MemberAccessExpr` zu `VarDecl` oder `FunDecl` | `TypeCheckerLclass` | `TypeCheckerLclass`, `InterpreterLclass` |
| `classValues` | `ClassDecl` zu `ClassValue` | `InterpreterLclass`, `SemaInfo` (Prelude) | Interpreter |

## Typprüfen der Klassendeklaration

Im Typechecker für L-Class müssen wir nun die Typen für Klassen behandeln und prüfen.

In `check(stmt)` ergänzen wir einen neuen Fall für `ClassDecl`. Für diesen AST-Knoten müssen wir prüfen, ob die Typen der Felder auflösbar sind und ob wir nicht versehentlich als Feldtyp die aktuelle Klasse benutzt haben. Für die Methoden können wir einfach den bereits existierenden `check(FunDecl)` wiederverwenden. Zusätzlich brauchen wir später bei den Expressions die aktuelle Klasse, deshalb legen wir im Typechecker einen kleinen Stack an und pushen die aktuelle ClassDecl am Anfang auf den Stack und am Ende der Behandlung nehmen wir sie wieder herunter:

``` java
protected Deque<ClassDecl> classStack = new ArrayDeque<>();

    // TypeCheckerLclass, check(stmt)
    case ClassDecl cls -> {
        classStack.push(cls); // for ThisExpr
        cls.fields().forEach(this::checkNonRecursiveField);
        cls.methods().forEach(this::check);
        classStack.pop();
    }
```

> [!TIP]
>
> Wenn es ein `AssignStmt` gibt (etwa in Mini-C++), dann muss in `check(stmt)` die bereits seit L-Var existierende Behandlung ergänzt werden: In L-Var kannten wir nur Variablen (also `VarExpr`) als Zuweisungsziel, jetzt kann das auch eine `MemberAccessExpr` sein, die zu einer `VarExpr` auflösen sollte (also ein Feld) - anderenfalls hätten wir beispielsweise eine Methode oder andere ungeeignete Elemente als Zuweisungsziel, was wir hier verhindern müssen.

## Typechecker: Prüfung der Klassentypen

Ein Klassentyp ist eigentlich nur ein Wrapper um einen Namen (`String`). Im Nameresolver haben wir zu diesem Namen einen Deklarationsknoten aufgelöst und im Sidetable `typeDecls` festgehalten. Jetzt müssen wir schauen, dass dieser Deklarationsknoten tatsächlich eine `ClassDecl` ist ...

Zusätzlich müssen wir im Typechecker zwei unterschiedliche `ClassType`-Knoten im AST vergleichen können. Es kann ja vorkommen, dass an unterschiedlichen Stellen im Programm auf dieselbe Klasse verwiesen wird, beispielsweise wenn zwei Variablen der Klasse `C` angelegt werden, gibt es im AST zwei verschiedene `ClassType("C")`-Knoten. Bei der Namenauflösung wurde für beide ein Deklarationsknoten gefunden und im Sidetable `typeDecls` festgehalten - hoffentlich bei beiden dieselbe `ClassDecl` von `C` (das prüfen wir jetzt).

Dazu reicht es nicht, einfach die gekapselten Strings zu vergleichen, sondern wir müssen das zugehörige `ClassDecl` finden und auf Objektgleichheit prüfen. Prinzipiell könnten wir dazu über den Sidetable `typeDecls` gehen und für beide `ClassType`-Knoten jeweils die `ClassDecl` herausfischen und diese dann vergleichen. Das passiert leider relativ oft, sodass es sich lohnt, beim Typprüfen der `ClassType` ein neues `ResolvedClassType`-Objekt anzulegen und dort die `ClassDecl` zu speichern.

``` java
record ResolvedClassType(String name, ClassDecl declaration) implements Type {}
```

``` java
@Override
protected Type check(Type syntaxType) {
    if (syntaxType instanceof ResolvedClassType) return syntaxType;

    if (syntaxType instanceof ClassType ct) {
        Stmt decl = sema.typeDecls.get(ct).decl();
        if (decl instanceof ClassDecl clsDecl)
            return new ResolvedClassType(ct.name(), clsDecl);
        throw new RuntimeException("unresolved class type");
    }

    return super.check(syntaxType);
}

@Override
protected void sameType(Type expected, Type actual) {
    if (expected instanceof ResolvedClassType a && actual instanceof ResolvedClassType b) {
        if (a.declaration() != b.declaration())
            throw new RuntimeException("mismatch in classdecl nodes");
        return;
    }
    if (expected instanceof ClassType || actual instanceof ClassType)
        throw new RuntimeException("(internal) unresolved class type in comparison");
    super.sameType(expected, actual);
}
```

**Anmerkung**: Den `ResolvedClassType` nutzen wir aber nur intern im Typechecker für die Typprüfungen.

## Typprüfen der neuen Expressions

Wir haben drei neue Expressions in L-Class: `ThisExpr`, `ObjExpr` und `MemberAccessExpr`. Die ersten beiden sind relativ einfach in der Typprüfung:

Eine `ThisExpr` kapselt nichts. Aber wir müssen prüfen, ob wir aktuell in einer Klasse und in einer Methode sind - d.h. der neue Klassenstack `classStack` und der in L-Fun angelegte Funktionsstack `funStack` dürfen beide nicht leer sein. Zusätzlich muss die aktuell oben im Klassenstack liegende `ClassDecl` exakt die sein, die der Nameresolver für diesen `ThisExpr`-Knoten im Sidetable `thisDecls` abgelegt hat. (Dies sollte an sich, wenn wir im Nameresolver keinen Fehler gemacht haben, automatisch gelten.)

Eine `ObjExpr(ClassType klass, List<FieldInit> fields)` hat einen `ClassType`. Den lösen wir über `check(klass)` auf und bekommen ein `ResolvedClassType` mit dem zugehörigen `ClassDecl`-Knoten. Darin haben wir die Liste der in der Klasse deklarierten Felder samt ihrer Typen - jetzt müssen wir nur noch die Liste `fields` (die Initialisierungsausdrücke) durchgehen und schauen, (a) dass in `fields` kein Name mehrfach vorkommt, (b) dass die Namen deklarierten Feldern entsprechen, und (c) dass schließlich die Typen der Init-Ausdrücke (per `check()` auswerten) den deklarierten Feldtypen entspricht. (Über den Parser/die Grammatik ist sichergestellt, dass `ObjExpr` mindestens einen Initialisierungsausdruck enthält. Fehlende Felder werden wie gewohnt mit den zum Typ passenden Defaultwerten initialisiert.)

Die `MemberAccessExpr` ist dagegen interessanter:

``` java
    // TypeCheckerLclass, check(expr): MemberAccessExpr(Expr receiver, String memberName)
    case MemberAccessExpr mae -> {
        ClassDecl staticClass = lookupClass(mae.receiver());
        Stmt member = lookupMember(staticClass, mae.memberName());
        sema.memberDecls.put(mae, member);

        yield switch (member) {
            case VarDecl field -> check(field.type()); // obj.x & obj.x=42;
            case FunDecl method -> checkMethodAccess(mae, method, staticClass); // obj.m()
            default -> throw new RuntimeException("(internal) unsupported member");
        };
    }
```

``` java
protected Type checkMethodAccess(MemberAccessExpr mae, FunDecl method, ClassDecl staticClass) {
    return funTypeFor(method);
}
```

Wir haben drei verschiedene Stellen, wo uns eine `MemberAccessExpr` begegnen kann:

(a) lesend in einem Ausdruck,
(b) schreibend als Ziel in einer Zuweisung, und
(c) als Methodenaufruf. Zusätzlich ist der "Receiver" der `MemberAccessExpr` eine Expression, deren Typ sich zu einem Klassentyp auflösen lassen muss: `check(receiver)` liefert den `ResolvedClassType` mit der verpackten `ClassDecl`. Die ist oben im Beispiel in der Methode `lookupClass()` verpackt.

Dann müssen wir das Member mit dem angegebenen Namen in der Klasse suchen. Die `ClassDecl` hat eine `List<VarDecl>` mit Feldern und eine `List<FunDecl>` mit Methoden. Wir hatten bereits geprüft, dass keine Membernamen mehrfach vorkommen, d.h. wir können jetzt einfach nacheinander durch die Liste der Felder und dann durch die Liste der Methoden gehen und nach dem Namen suchen. Das ist in die Methode `lookupMember()` verpackt. Das Ergebnis ist der Deklarationsknoten im AST des gefundenen Members, also eine `VarDecl` bei einem Feld bzw. eine `FunDecl` bei einer Methode. Dieses Ergebnis legen wir im neuen Sidetable `memberDecls` ab, damit wir später diese Auflösung nicht erneut machen müssen.

> [!TIP]
>
> Die drei Methoden `lookupClass()`, `lookupMember()` und `checkMethodAccess()` sind mit Blick auf die nächste Sprachstufe L-Inherit bereits als Hilfsmethoden ausgelagert. Damit ersparen wir uns später das Refactoring - wenn nämlich Vererbung im Spiel ist, ist die Auflösung der Klasse und der Member etwas komplexer als hier in L-Class. Wir können die beiden Methoden in L-Inherit dann einfach überschreiben und haben damit automatisch die neue Funktionalität und müssen den `case` nicht noch einmal wiederholen.

Unsere Member sind entweder ein Feld (`VarDecl`) oder eine Methode (`FunDecl`). Zum Fortsetzen der Typprüfung müssen wir bei einem Feld noch den Typ des Feldes prüfen und zurückgeben, d.h. bei einem `ClassType` prüfen wir, ob der Name tatsächlich zu einer Klasse gehört. Bei einer Methode müssen wir in L-Class die Typen der Methodenparameter sowie den Rückgabetyp prüfen und ein passendes `FunType` als Rückgabe erzeugen. Da eine Methode einfach eine Funktion ist, nutzen wir die bereits in L-Fun definierte Hilfsfunktion:

``` java
protected FunType funTypeFor(FunDecl fn) {
    return new FunType(fn.params().stream()
                                  .map(VarDecl::type)
                                  .map(this::check)
                                  .toList(),
                       check(fn.type()));
}
```

**Anmerkung**: In L-Fun hatten wir diesen Schnipsel direkt in einem `case` im Typechecker drin, für die Wiederverwendung lagern wir es dort in eine Hilfsmethode aus (kleines Refactoring).

Damit haben wir den Typ des Members (für einen Feldzugriff und einen Methodenzugriff) bestimmt und zurückgeliefert.

In Lispy haben wir glücklicherweise keine Zuweisungen. Aber falls es Zuweisungen in der Sprache gäbe, müsste `check(stmt)` der `case` für das `AssignStmt` ergänzt werden und den dann in L-Var implementierten Basisfall (linke Seite der Zuweisung ist eine Variable) ergänzen: Wenn auf der linken Seite der Zuweisung eine `MemberAccessExpr` auftaucht, sollte im Sidetable `memberDecls` zu dieser `MemberAccessExpr` besser ein `VarDecl` gespeichert sein! Sonst würden wir versuchen, einer Methode `m()` etwas zuzuweisen, in C++ etwa so `obj.m = 7;` (autsch!).

## Wrap-Up

-   Klassennamen und `this` werden **lexikalisch** aufgelöst (Scopes)
-   Membernamen werden über den Klassentyp des Receivers aufgelöst

<!-- -->

-   Gebundene Methoden: `this`-Scope/-Environment muss in Resolver und Interpreter an derselben Position liegen

<!-- -->

-   Zwei Klassentypen sind gleich, wenn sie dieselbe `ClassDecl` bezeichnen
-   Memberzugriff hat den Typ des Feldes oder den Funktionstyp der Methode

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> In ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 12 "Classes" nachlesen. Wir handhaben allerdings einige Stellen etwas anders als im Buch.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann erklären, warum Klassennamen lexikalisch, Membernamen aber über den Klassentyp des Receivers aufgelöst werden.
> -   k2: Ich kann erläutern, wozu der temporäre Member-Scope und der zusätzliche `this`-Scope dienen.
> -   k3: Ich kann für einen gegebenen `this`- oder Klassentyp-Ausdruck die lexikalische Auflösung und ihren Sidetable-Eintrag bestimmen.
> -   k3: Ich kann für `(. obj member)` die passende Memberdeklaration und den resultierenden Typ ermitteln.
> -   k3: Ich kann bei einer `(object ...)`-Form doppelte oder unbekannte Feldnamen und unpassende Initialisierungstypen erkennen.
> -   k4: Ich kann bei einer falschen Namenstiefe prüfen, ob der `this`-Scope im Resolver und in der vorgesehenen Environment-Kette übereinstimmt.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Zwei Wege der Namensauflösung**
>
> ``` clojure
> (def x : int 7)
>
> (defc Point
>     (def x : int)
>     (defn getX () : int
>         (return (. this x))))
>
> (def p : Point)
> (. p x)
> ```
>
> 1.  Wie wird das `this` in `getX()` aufgelöst, und wie wird anschließend das Member `x` in `(. this x)` gefunden?
> 2.  Welche Deklaration bezeichnet `x` in `(. p x)`?
> 3.  Welche dieser Auflösungen benötigen eine lexikalische Suchtiefe?
>
> **Gleicher Name, unterschiedlicher Klassentyp**
>
> ``` clojure
> (defc Box
>     (def value : int))
>
> (let ()
>     (defc Box
>         (def value : int))
>     (def inner : Box))
>
> (def outer : Box)
> ```
>
> -   Auf welche `ClassDecl` zeigen die Klassentypen von `inner` und `outer`?
> -   Warum reicht der Vergleich der beiden Strings `"Box"` zur Typgleichheit nicht aus?
> -   Welche Information muss der Resolver für beide `ClassType`-Knoten festhalten?
>
> **Fehler in einem Objektausdruck finden**
>
> Betrachten Sie:
>
> ``` clojure
> (defc Point
>     (def x : int)
>     (def y : int))
>
> (object Point (x 2) (x 3))
> (object Point (z 2))
> (object Point (x true))
> ```
>
> Ordnen Sie jedem Ausdruck die (ggf.) verletzte Regel zu. Skizzieren Sie anschließend für einen gültigen Ausdruck `(object Point (x 2))`, welche Prüfungen der Typechecker durchführt. Halten Sie fest, welchen Defaultwert `y` nach Ihrer festgelegten Sprachregel erhält.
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

<blockquote><p><sup><sub><strong>Last modified:</strong> dda368b 2026-12-31 lecture: add l-class (runtime) (#495)<br></sub></sup></p></blockquote>
