# L-Class: Laufzeit

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Eine `ClassDecl` wird zur Laufzeit in ein `ClassVal` übersetzt und unter ihrem Klassennamen im aktuellen Environment abgelegt.
>
> Der Klassenwert `ClassVal` enthält die Feldtypen und ausführbare Methodenwerte. Methoden werden dabei als ausführbare `FunVal` angelegt und fangen das Environment der Klassendefinition als Closure-Environment ein. Eine Instanz wird durch ein `InstanceVal` mit Verweis auf ihren Klassenwert und einer eigenen Feld-Map repräsentiert.
>
> Bei einer Variablendeklaration ohne Initialisierung erzeugt `defaultFor()` für einen Klassentyp eine neue Instanz und initialisiert ihre Felder mit den jeweiligen Defaultwerten. Die Form `(object ...)` erzeugt zunächst ebenfalls eine solche Instanz und überschreibt anschließend die angegebenen Felder mit den ausgewerteten Initialisierungsausdrücken.
>
> Beim Memberzugriff wird zuerst der Receiver ausgewertet. Ein Feldzugriff liest den Wert aus der Feld-Map der Instanz. Ein Methodenzugriff erzeugt dagegen eine **gebundene Methode**: Ein zusätzliches Environment bindet `this` an die Instanz und wird zum Closure-Environment eines neuen `FunVal`. Dadurch kann die vorhandene Funktionsausführung auch Methoden ausführen.
>
> Da Instanzen veränderliche Feld-Maps besitzen, müssen Übergaben, Initialisierungen, Rückgaben und Zuweisungen entsprechend der festgelegten Call-by-Value-Semantik kopiert werden.
>
> </details>

## Definition von Klassen

``` clojure
(defc Point                             ;; ClassDecl("Point", [x], [m])
    (def x : int)                       ;; VarDecl("x", "int")
    (defn m () : int (return 11)))      ;; FunDecl("m", "int", (), BlockStmt(ReturnStmt(IntLiteral(11))))

(def p : Point)                         ;; VarDecl("p", ClassType("Point"))

(. p x)                                 ;; MemberAccessExpr(VarExpr("p"), "x")
((. p m))                               ;; CallExpr( MemberAccessExpr(VarExpr("p"), "m"), () )
```

Zur Laufzeit müssen wir die `ClassDecl` im AST in einen Laufzeitwert übersetzen und unter dem Namen der Klasse im aktuellen Environment eintragen. Das Vorgehen ist analog zur `FunDecl`, die im Interpreter für L-Fun in ein `FunVal` übersetzt wurde.

Der Name einer Klasse kann uns dann an unterschiedlichen Stellen über den `ClassType` wieder begegnen. Wir dürfen hier nicht einfach mit dem Namen auflösen, da Klassen in Lispy auch in verschachtelten Scopes angelegt werden dürfen oder sogar in einer Funktion. Der Nameresolver hat das aber bereits für uns aufgelöst und zu jedem `ClassType`-Knoten im AST den zugehörigen Deklarations-Knoten im AST gefunden und samt der Suchtiefe im Sidetable `typeDecls` eingetragen. Der Typechecker hatte geprüft, dass dieser lexikalisch aufgelöste Deklarations-Knoten tatsächlich eine `ClassDecl` ist und dass wir diesen Typ korrekt verwenden.

Für Instanzen wie das Objekt `p` brauchen wir aber zur Laufzeit ebenfalls eine geeignete Repräsentation.

## Modellierung von Klassen und Objekten zur Laufzeit

``` java
public interface ClassValue extends Value {
    Map<String, Type> fields();
    Map<String, Callable> methods();
}


public record ClassVal(Map<String, Type> fields, Map<String, Callable> methods)
    implements ClassValue {}
```

Die `ClassDecl` ist ein `ClassDecl(String, [VarDecl], [FunDecl])` im AST - wir haben in L-Class neben dem Klassennamen auch noch je eine Liste mit Feldern und Methoden. (In L-Inherit wird dann noch eine Elternklasse dazu kommen.)

Den Klassennamen brauchen wir zur Laufzeit nicht mehr, und die Listen (Felder/Methoden) sind im Interpreter als Map deutlich praktischer, da wir hier einfach mit dem Membernamen zugreifen können. Wir hatten bereits geprüft, dass es keine doppelten Namen gab.

Für die Felder brauchen wir bei der Objekterzeugung nur den Typ der Felder (für die Defaultwerte), weshalb wir in der Feld-Map nur die Feldtypen festhalten und nicht die komplette `VarDecl` aus der `ClassDecl`. Die Methoden-Map enthält dagegen mit `Callable` bereits ausführbare Werte.

Das `ClassVal` repräsentiert im Interpreter eine Klassendefinition und wird unter dem Namen der Klasse im aktuellen Environment abgelegt.

> [!TIP]
>
> ### Beispiel: Klassendefinition
>
> ``` clojure
> (defc Point                             ;; ClassDecl("Point", [x], [m])
>     (def x : int)                       ;; VarDecl("x", "int")
>     (defn m () : int (return 11)))      ;; FunDecl("m", "int", (), BlockStmt(ReturnStmt(IntLiteral(11))))
> ```
>
> Hier würde ein `ClassVal` mit einer Map `fields` und dem Eintrag `"x"` sowie einer Map `methods` mit dem Eintrag `"m"` erzeugt und unter dem Namen `"Point"` im aktuellen Environment definiert.

Als Vorbereitung für L-Self gibt es ein gemeinsames Interface für Klassen zur Laufzeit: `ClassValue`.

``` java
public interface InstanceValue extends Value {
    ClassValue klass();
    Map<String, Value> fields();
}


public record InstanceVal(ClassValue klass, Map<String, Value> fields)
    implements InstanceValue {}
```

Für eine Instanz brauchen wir einen Verweis auf den Wert der Klasse in der Laufzeit (also das `ClassValue`) und eine Map mit allen Feldern. Jede Instanz soll ja ihre eigenen Werte halten und bei einer Zuweisung o.ä. nicht andere Objekte der gleichen Klasse mit beeinflussen. Die Methoden allerdings brauchen wir nicht in die Instanz kopieren, diese sind ja nicht Objekt-spezifisch.

Das `InstanceVal` repräsentiert im Interpreter ein Objekt (eine Instanz einer Klasse).

> [!TIP]
>
> ### Beispiel: Anlegen eines Objekts
>
> Bei `(def p : Point)` würde im aktuellen Environment ein `InstanceVal` unter dem Namen `p` gespeichert. Das `InstanceVal` hätte dabei eine Referenz auf das `ClassVal` für `Point` sowie eine Map `fields` mit dem Eintrag `"x"` (Feld). Das Feld wird beim Erzeugen mit seinem für den Typ vorgesehenen Defaultwert initialisiert. Die Methoden können über den Verweis auf das `ClassVal` dort abgegriffen werden.

Als Vorbereitung für L-Self gibt es ein gemeinsames Interface für Objekte zur Laufzeit: `InstanceValue`.

> [!TIP]
>
> Der Code im Interpreter wird deutlich lesbarer, wenn man den beiden neuen Record-Klassen noch jeweils einen Convenience-Konstruktor mitgibt:
>
> ``` java
>     // ClassVal
>     public ClassVal() { this(new HashMap<>(), new HashMap<>()); }
>
>     // InstanceVal
>     public InstanceVal(ClassValue klass) { this(klass, new HashMap<>()); }
> ```

## Interpretieren der Klassendefinition

``` java
    // InterpreterLclass, exec(stmt)
    case ClassDecl cls -> {
        ClassValue klass = initClassVal(cls, new ClassVal());
        env.define(cls.name(), klass);
    }
```

Beim Interpretieren einer `ClassDecl` im AST muss der Interpreter ein `ClassVal` anlegen und unter dem Namen der Klasse im aktuellen Environment speichern.

``` java
protected ClassValue initClassVal(ClassDecl cls, ClassValue klass) {
    for (var fd : cls.fields()) klass.fields().put(fd.name(), fd.type());
    for (var md : cls.methods()) {
        FunVal methodFn = new FunVal(md.params(), md.body(), env);
        klass.methods().put(md.name(), methodFn);
    }
    return klass;
}
```

Das Erzeugen eines `ClassVal` ist relativ einfach:

1.  Wir bauen aus der Liste der Felder in der `ClassDecl` eine Map, wo wir für jeden Feldnamen den zugehörigen Typ speichern.
2.  Die Methoden in der `ClassDecl` werden ebenfalls in eine Map im `ClassValue` überführt. Dabei legen wir aber neue `FunVal` an und übernehmen sowohl die Parameterlisten als auch den Methodenkörper. Außerdem "fangen" wir das aktuelle Environment (jenes, wo wir gerade die Klasse definieren) und geben es den neuen `FunVal` als Closure-Environment mit. Dies ist wichtig für die spätere Namensauflösung beim Ausführen der Methoden.

## Anlegen neuer Objekte

Neue Objekte werden in Lispy durch eine entsprechende Variablendeklaration oder die `(object ...)`-Form erzeugt:

``` clojure
(def p : Point)         ;; new Point with defaults

(object Point (x 7))    ;; new Point with init expressions
```

``` java
@Override
protected Value defaultFor(Type type) { return defaultFor(type, 0); }
protected Value defaultFor(Type type, int offset) {
    if (type instanceof ClassType ct) {
        ClassValue klass = retrieveClassValue(ct, offset);
        int effectiveDepth = effectiveDepth(ct, offset);
        return createInstance(klass, effectiveDepth);
    }
    return super.defaultFor(type);
}

protected InstanceValue createInstance(ClassValue klass, int depthToClassDef) {
    return initFields(new InstanceVal(klass), depthToClassDef);
}
protected InstanceValue initFields(InstanceValue instance, int depthToClassDef) {
    for (var entry : instance.klass().fields().entrySet())
        instance.fields().put(entry.getKey(),
                              defaultFor(entry.getValue(), depthToClassDef));
    return instance;
}
```

Bei der Variablendeklarierung `(def p : Point)` laufen wir durch die `VarDecl`-Auswertung (aus L-Var): Da kein Initialisierungsausdruck vorhanden ist, wird `defaultFor()` für den Typ von `p`, also `ClassType("Point")`, aufgerufen. Dabei wird ein `InstanceVal` erzeugt, und die Map für die Felder wird mit den Feldnamen und dem jeweiligen Defaultwert pro Feldtyp gefüllt. Dieses `InstanceVal` wird dann unter dem Namen `p` im Environment abgelegt.

> [!TIP]
>
> Die Maps in Records sind veränderlich: `record` macht hier **nicht** die enthaltenen `HashMaps` unveränderlich, man kann dem Objekt nur keine neue `HashMap` zuweisen. Das ist für `initFields()` gewollt und ausgenutzt.

## Detail: Relative Tiefe

``` java
protected ClassValue retrieveClassValue(ClassType type) {
    return retrieveClassValue(type, 0);
}

protected ClassValue retrieveClassValue(ClassType type, int offset) {
    int effectiveDepth = effectiveDepth(type, offset);
    Value value = env.get(type.name(), effectiveDepth);
    if (!(value instanceof ClassValue klass))
        throw new RuntimeException("(internal) wrong class value");
    return klass;
}

protected int effectiveDepth(ClassType type, int offset) {
    return sema.typeDecls.get(type).depth() + offset;
}
```

Hier kommen uns der Sidetable `typeDecls` zugute: In `typeDecls` haben wir für im Nameresolver für den AST-Knoten `ClassType("Point")` das zugehörige Deklarationsstatement sowie die Suchtiefe abgelegt. Mit der Suchtiefe könnten wir jetzt auf das `ClassVal` im richtigen Environment zugreifen.

Normalerweise ist der Offset `0` - und dann lösen wir wie beschrieben auf.

Aber warum die komplex wirkende Architektur mit dem Offset? Betrachten wir das folgende Beispiel:

## Lispy: Verschachtelte Klassen, Definitionstiefe vs. Initialisierungstiefe

``` clojure
(defc Point
    (def x : int)
    (def y : int))

(defc Shape
    (def origin : Point))                   ;; A: ClassType("Point"): depth=0

(defn makeShape ((x : int)) : Shape
    (def s : Shape)                         ;; B: ClassType("Shape"): depth=2
    (return s))

(def shape : Shape (makeShape 7))           ;; C: ClassType("Shape"): depth=0
```

Das Beispiel sieht auf den ersten Blick harmlos aus: `Shape` hat ein Feld `origin` vom Typ `Point`, und wir erzeugen ein `Shape`-Objekt innerhalb von `makeShape()`.

Wo ist das Problem?

Schauen wir uns an, was der Nameresolver für die drei `ClassType`-Knoten aufzeichnet:

-   Globaler Scope:
    -   Position `A`: `ClassType("Point")` in `(def origin : Point)` steht in der **Klassendeklaration von `Shape`**, die im globalen Scope liegt. Der Nameresolver löst den Feldtyp vor dem Klassenscope auf, also: `Global -> Global`, Tiefe = **0**.
    -   Position `C`: `ClassType("Shape")` in `(def shape : Shape ...)` steht direkt im globalen Scope: `Global -> Global`, Tiefe = **0**.
-   Funktionskörper:
    -   Position `B`: `ClassType("Shape")` in `(def s : Shape)` steht im **Body von `makeShape`**. Der Nameresolver sucht von dort nach oben: `makeShape-Body -> makeShape-Params -> Global`, Tiefe = **2**.

Diese Tiefen sind für sich betrachtet korrekt. Sie beschreiben jeweils die Distanz vom jeweiligen `ClassType`-Knoten zum Ort, wo die Klasse als `ClassVal` im Environment definiert ist.

Jetzt kommt der Interpreter ins Spiel. Wenn `makeShape()` ausgeführt wird (Position `C`), ist unser `env` für die Statements im Funktionskörper wie immer bei Funktionsaufrufen zwei Ebenen unter dem Aufrufer-Level:

    Global-Env
    +-- makeShape-Params-Env (x=7)
        +-- makeShape-Body-Env      <--- wir sind hier bei (def s : Shape (object Shape (origin (object Point ...))))

Beim Auswerten von `(def s : Shape)` an Position `B` ruft der Interpreter `defaultFor()` für den AST-Knoten `ClassType("Shape")` an Position `B` auf. Die in `typeDecls` gespeicherte Tiefe für diesen AST-Knoten ist 2. `env.get("Shape", 2)` geht von `makeShape-Body-Env` zwei Ebenen hoch und landet im `Global-Env` und findet dort wie erwartet die `ClassVal` von `Shape`.

Dann wird `initFields()` aufgerufen, um das Feld `origin` für das neue `Shape`-Objekt zu initialisieren. `origin` selbst ist vom Typ `Point`, und bei der Erzeugung des `ClassVal` für `Shape` wurde für das Feld `origin` als Typ dessen AST-Knoten aus der `ClassDecl` gespeichert: `ClassType("Point")` an Position `A`. Dessen berechnete Tiefe ist **0**, was zum Zeitpunkt der Prüfung der `ClassDecl` von `Shape` und auch zum Zeitpunkt der Erstellung des `ClassVal` sehr gut passte, weil wir da im globalen Scope/Environment waren.

Dummerweise sind wir aber aktuell nicht im globalen Environment, sondern im Body-Environment vom Funktionsaufruf - mit dieser Sprungdistanz 0 würden wir im aktuellen Environment (`makeShape-Body-Env`) suchen - und dort gibt es kein `ClassVal` für `Point`! Das ist das Kernproblem: **Die `typeDecls`-Tiefe passt zum Ort, wo der `ClassType`-Knoten steht. `initFields` läuft aber am Ort, wo das Objekt erzeugt wird.** Das sind zwei verschiedene Environments!

Die Lösung ist der Offset-Parameter. Wir wissen, wie weit wir aktuell vom Definitionsort von `Shape` entfernt sind - das ist die Tiefe, die wir bei der Auflösung von `ClassType("Shape")` an Position `B` berechnet hatten.

Im Beispiel oben war das die Tiefe 2, die wir bei der Auflösung von `ClassType("Shape")` an Position `B` berechnet hatten über den Abruf aus dem `typeDecls`-Sidetable. Das geben wir als Offset-Parameter `depthToClassDef` weiter, und können dann für `Point` in `Shape` dessen Abstand über den `typeDecls`-Sidetable holen. Die Summe beider Abstände ist also die Distanz `effectiveDepth` von der aktuellen Position `B` zum Definitionsort von `Point`. Sie wird als `depthToClassDef`-Parameter durch `createInstance()` und `initFields()` weitergereicht.

Wir addieren ihn einfach zur `typeDecls`-Tiefe von `ClassType("Point")` an Position `A`:

    effectiveDepth = typeDecls.depth() + offset
                   = 0 + 2
                   = 2

`env.get("Point", 2)` geht jetzt korrekt zwei Ebenen hoch und findet das `ClassVal` für `Point` im `Global-Env`.

Die Tiefen in einer Baumstruktur sind **additiv**: Die Distanz vom Erzeugungsort zur Feldklasse ist die Summe aus der Distanz vom Erzeugungsort zur Klassendefinition und der Distanz von der Klassendefinition zur Feldklasse. Genau das addieren wir.

Für primitive Typen (`int`, `bool`) spielt das keine Rolle: `defaultFor` ruft `super.defaultFor(type)` auf und ignoriert den Offset.

> [!IMPORTANT]
>
> ### Designentscheidung: Automatischer parameterloser Defaultkonstruktor
>
> In C++ und anderen Sprachen stellt der Compiler bzw. das Laufzeitsystem automatisch einen parameterlosen Defaultkonstruktor bereit, sofern man nicht selbst für die Klasse einen solchen definiert.
>
> Wir haben für Lispy keine User-definierten Konstruktoren vorgesehen. Durch das Anlegen von Defaultwerten und die Ergänzung von `defaultFor()` für Klassentypen haben wir tatsächlich einen parameterlosen Defaultkonstruktor realisiert, den unser Laufzeitsystem (Interpreter) für alle User-definierten Klassen automatisch aufruft bei der Objekterzeugung.

> [!IMPORTANT]
>
> ### Designentscheidung: Felder nicht vom selben Klassentyp
>
> Wir initialisieren die Felder der Reihe nach mit dem für ihren Typ definierten Defaultwert. Bei Klassen könnten wir hier in eine Endlosschleife geraten:
>
> ``` clojure
> (defc Point
>     (def x : Point))
>
> (def p : Point)
> ```
>
> Dieses einfache Beispiel zeigt deutlich die Problematik: Beim Verarbeiten von `(def p : Point)` wird `defaultFor(ClassType("Point"))` aufgerufen. Das erzeugt ein neues `InstanceVal` und versucht dann, die Felder zu initialisieren. Für das Feld `x` wird der Defaultwert über `defaultFor(field.type())` geholt - da `x` vom Typ `Point` ist, würde hier wieder `defaultFor(ClassType("Point"))` aufgerufen ...
>
> Deshalb wurde in Lispy ausdrücklich formuliert (und geprüft), dass Felder **nicht** den Typ der Klasse, in der sie definiert sind, haben können.
>
> **Hinweis**: Damit haben wir nur unmittelbare Rekursion abgedeckt! Eine Rekursion über gegenseitige Referenz wie in
>
> ``` clojure
> (defc A
>     (def x : B))
>
> (defc B
>     (def x : A))
> ```
>
> ist mit diesem Beispiel aber nicht abgedeckt.
>
> Da wir in Lispy aber für Klassen weder Forwärtsdeklaration noch Hoisting einbauen, kann dieser Fall in der Praxis nicht vorkommen: Wenn die Definition von Klasse `A` verarbeitet/geprüft wird, ist `B` noch nicht bekannt, d.h. das Feld `(def x : B)` in `A` wirft einen Fehler bereits im Nameresolver: Dort werden die Typnamen lexikalisch aufgelöst, und `B` würde noch nicht existieren ...

## Lispy: Auswerten einer Objektinitialisierung

``` java
    // InterpreterLclass, eval(expr)
    case ObjExpr(var klass, var fields) -> {
        InstanceValue instance = (InstanceValue) defaultFor(klass);
        for (FieldInit f : fields) instance.fields().put(
                                            f.fieldName(),
                                            copyValue(eval(f.value())));
        yield instance;
    }
```

Für die `(object ...)`-Form ist der Ablauf relativ ähnlich: Hier rufen wir `defaultFor()` einfach manuell für den Klassentyp auf, um ein vorbelegtes `InstanceVal` zu bekommen. Danach gehen wir die Initialisierungsausdrücke der Reihe nach durch, werten den jeweiligen Init-Ausdruck aus und setzen eine Kopie des Wertes in die Map vom `InstanceVal`. Hier sind wir auf Java-Ebene, da dürfen wir Zuweisen und Werte ändern, auch wenn Lispy das selbst nicht kann.

> [!IMPORTANT]
>
> ### Designentscheidung: Reihenfolge der Initialisierung und Seiteneffekte
>
> Wir werten die Init-Ausdrücke der `(object ...)`-Form **der Reihe nach aus**. Wenn in den Ausdrücken Nebeneffekte versteckt sind, wird dies für die User beobachtbar und wird möglicherweise als "Standard" betrachtet. Spätere Änderungen an der Reihenfolge könnten damit User-Code brechen - am besten fügt man eine "laute und deutliche" Notiz mit dazu.
>
> Dies gilt analog für die Reihenfolge der Feld-Initialisierung über `defaultFor()`.

## Zugriff auf Member

Der Zugriff auf Member erfolgt prinzipiell über den Dot-Operator: `(. obj membername)`. Dabei muss `obj` zu einem passenden `InstanceVal` evaluieren. Innerhalb von Methoden kann für den Zugriff auf Felder und Methoden der eigenen Klasse auch die Form `(. this membername)` eingesetzt werden.

Es gibt verschiedene Einsatzstellen für eine solche `MemberAccessExpr`:

1.  **Lesender Zugriff auf Felder** in einer Expression wie `(+ (. obj fieldname) ...)`. Hier hat man im AST für `(. obj fieldname)` einen Knoten `MemberAccessExpr(VarExpr("obj"), fieldname)`.
2.  **Methodenzugriff**: `(. obj methodname)` - im AST als `MemberAccessExpr(VarExpr("obj"), methodname)`.
3.  **Methodenaufruf**: `((. obj methodname) ...)` - im AST als `CallExpr(MemberAccessExpr(VarExpr("obj"), methodname), ...)`. Letztlich ist das nur ein Methodenzugriff verpackt in einer `CallExpr`.
4.  **Schreibender Zugriff auf Felder**: `obj.x = 7;`, also `AssignStmt(MemberAccessExpr(VarExpr("obj"), "x"), IntLiteral(7))`.

Für ein `(. this membername)` hätten wir entsprechend `MemberAccessExpr(ThisExpr(), membername)`.

``` java
    // InterpreterLclass, eval(expr)
    case ThisExpr e -> {
        int depth = sema.thisDecls.get(e).depth();
        yield env.get("this", depth);
    }

    case MemberAccessExpr mae -> {
        InstanceValue instance = (InstanceValue) eval(mae.receiver());
        yield switch (sema.memberDecls.get(mae)) {
            case VarDecl _ -> instance.fields().get(mae.memberName()); // obj.x
            case FunDecl _ -> createBoundMethod(mae, instance); // obj.m()
            default -> throw new RuntimeException("(internal) unresolved member");
        };
    }
```

Der Typechecker hatte für jede `MemberAccessExpr` geprüft, ob das bezeichnete Feld oder die Methode in der Klasse tatsächlich vorhanden ist und hatte im Sidetable `memberDecls` zu jedem `MemberAccessExpr`-Knoten den Deklarationsknoten im AST zu dem Feld bzw. der Methode gespeichert, also eine `VarDecl` bei Feldern bzw. eine `FunDecl` bei Methoden.

Dies machen wir uns hier zunutze: Wir fragen diese Information ab. Zusätzlich evaluieren wir den Receiver der `MemberAccessExpr`, also den `obj`- oder `this`-Teil und sollten ein `InstanceVal` bekommen. Das haben wir bereits im Typechecker geprüft. (In L-Class wird es tatsächlich immer ein `InstanceVal` sein, in den folgenden Sprachstufen kommen hier noch andere Instanzvalue-Typen hinzu, deshalb verwenden wir hier das gemeinsame Interface `InstanceValue` - bitte nicht verwechseln.)

Wenn unser Member ein Feld ist, rufen wir in der Instanz den dort unter dem Membernamen gespeicherten Wert direkt ab und liefern diesen zurück.

Wenn unser Member eine Methode ist, erzeugen wir eine gebundene Methode (s.u.) und liefern diese zurück. Wenn die `MemberAccessExpr` in einem Call-Kontext steckt, würde diese dann im nächsten Schritt durch den Interpreter wie eine normale Funktion ausgeführt.

Wenn der Receiver der `MemberAccessExpr` ein `this` ist, führt uns `eval(mae.receiver())` direkt zum `case ThisExpr`. Dort rufen wir die im Nameresolver gefundene Suchtiefe in den Scope ab, gehen in das entsprechende Environment und holen den unter `"this"` gespeicherten Wert.

> [!TIP]
>
> ### Schreiben in Felder
>
> Für das **Schreiben in Felder** reicht der gezeigte Mechanismus nicht. In Mini-C++ würde dies beispielsweise so aussehen: `obj.x = 7;`, also würde im AST ein Knoten `AssignStmt(MemberAccessExpr(VarExpr("obj"), "x"), IntLiteral(7))` zu finden sein.
>
> In L-Var wurde für Mini-C++ ein `AssignStmt` eingeführt, welches auf der linken Seite eine `VarExpr` hatte. In L-Class muss man in `exec(stmt)` einen weiteren `case` für `AssignStmt` ergänzen, wo man eine `MemberAccessExpr(Expr receiver, String memberName)` auf der linken Seite erlaubt...
>
> Wie schon in L-Var wertet man zunächst die rechte Seite der Zuweisung zu einem Wert aus. Dann evaluiert man den Receiver der `MemberAccessExpr` und hat damit Zugriff auf das zugehörige `InstanceVal`, welches in den Environments gespeichert ist. Dann kann man auf diesem `InstanceVal` das in der `MemberAccessExpr` bezeichnete Feld `memberName` mit dem zuvor berechneten Wert aktualisieren. Der Wert landet also **nicht** in den Environments, sondern im durch die `MemberAccessExpr` bezeichneten `InstanceVal` (welches selbst als Wert in einem Environment gespeichert ist).

## Aufruf von Methoden: Gebundene Methoden und "self"

Bei `eval(expr)` wurde für `MemberAccessExpr` der Receiver ausgewertet und das dadurch bezeichnete `InstanceVal` aus den Environments geholt. Wenn das dort gefundene Member ein `VarDecl` ist, dann haben wir ein Feld vorliegen (der Fall war oben bereits abschließend modelliert). Wenn das im `InstanceVal` gefundene Member ein `FunDecl` ist, dann haben wir eine Methode. Oben wurde in diesem Fall zurückgeliefert:

``` java
    // InterpreterLclass, eval(expr): case MemberAccessExpr mae
    case FunDecl _ -> createBoundMethod(mae, instance); // obj.m()
```

Dies müssen wir noch genauer anschauen.

``` java
protected Callable createBoundMethod(MemberAccessExpr mae, InstanceValue self) {
    Callable method = lookupMethod(mae, self);
    if (method instanceof FunVal(var params, var body, var closureEnv)) {
        Env methodEnv = new Env(closureEnv);
        methodEnv.define("this", self);
        return new FunVal(params, body, methodEnv);
    }
    throw new RuntimeException("(internal) unsupported method type");
}

protected Callable lookupMethod(MemberAccessExpr mae, InstanceValue self) {
    String name = mae.memberName();
    ClassValue startClass = self.klass();
    return startClass.methods().get(name);
}
```

Eine Methode wird in L-Class wie eine normale Funktion innerhalb einer Klasse behandelt, wir verwenden sogar die `FunDecl` dafür im AST. Im Unterschied zu normalen Funktionen muss eine Methode aber Zugriff auf die Felder eines Objekts (und ggf. andere Methode der Klasse haben).

Im Interpreter hat jedes `FunVal` das zum Definitionszeitpunkt aktuelle Environment "gefangen" als "Closure-Env". Beim Binden einer Methode an ein Objekt legen wir ein neues Kind-Environment des Closure-Env an. Darin wird der Name "this" an das Instanzvalue (also unser Objekt) gebunden. Dann erzeugen wir eine neue Funktion mit der Parameterliste und dem Methodenkörper, nutzen jetzt als Closure-Env aber das eben erzeugte `this`-Environment. Diese neue Funktion geben wir zurück.

Sie kann beispielsweise mit der in L-Fun implementierten Toolchain ausgeführt werden: Dazu wird unter dem Closure-Environment ein neues Environment für die Parameter angelegt, darunter eines für den Funktionskörper, und darin werden die Statements des Körpers ausgeführt. Wenn dort ein Zugriff auf `this` stattfindet, greifen wir automatisch in das `this`-Environment und können so auf die Felder des Objekts und andere Methoden der Klasse zugreifen. Die passende Suchtiefe hatten wir im Nameresolver über eine ähnliche Konstruktion berechnet, d.h. die Strukturen von Nameresolver und Interpreter müssen immer gemeinsam betrachtet werden.

> [!IMPORTANT]
>
> ### Keine Kopie der gebundenen Methode
>
> `createBoundMethod()` bindet `this` an die ausgewertete Instanz. Eine **zusätzliche Kopie beim Binden** würde die **Methode vom ursprünglichen Objekt lösen**.

> [!TIP]
>
> ### Beispiel zu gebundenen Methoden
>
> ``` clojure
> (defc Point
>     (def x : int)
>     (defn f () : int (return (. this x))))
>
> (def p : Point (object Point (x 7)))
> (def foo : (() -> int) (. p f))
>
> (def q : Point (object Point (x 42)))
> (def bar : (() -> int) (. q f))
>
> ;; (foo) == ((. p f)), (bar) == ((. q f))
> (+ (foo) (bar))
> ```
>
>                        +-----------------------------------------+
>                        | Global Environment                      |
>                        | Point -> ClassVal {x} {f}               |
>                        | p     -> InstanceVal P  {x = 7}         |
>                        | q     -> InstanceVal Q  {x = 42}        |
>                        | foo   -> gebundene Methode (f, P)       |
>                        | bar   -> gebundene Methode (f, Q)       |
>                        +-----------------------------------------+
>                               ^                            ^
>                               |                            |
>                 Closure-Env der Methode f        Closure-Env der Methode f
>                               |                            |
>                    +---------------------+      +---------------------+
>                    | foo: This-Scope     |      | bar: This-Scope     |
>                    | this -> P           |      | this -> Q           |
>                    +---------------------+      +---------------------+
>                               ^                            ^
>                               |                            |
>                    +---------------------+      +---------------------+
>                    | Aufruf von (foo)    |      | Aufruf von (bar)    |
>                    | Param Scope         |      | Param Scope         |
>                    | (keine Parameter)   |      | (keine Parameter)   |
>                    +---------------------+      +---------------------+
>                               ^                            ^
>                               |                            |
>                    +---------------------+      +---------------------+
>                    | Body Scope von f    |      | Body Scope von f    |
>                    | (. this x) -> 7     |      | (. this x) -> 42    |
>                    +---------------------+      +---------------------+
>
>                                   (+ 7 42) -> 49
>
> Die Klasse `Point` hat das Feld `x` und die Methode `f()`.
>
> Bei der Erzeugung von `p` wird die Feldliste kopiert und in `p` das `x` mit dem Wert `7` initialisiert. Analog für `q`, hier bekommt das lokale `x` den Wert `42`.
>
> Die Objekte brauchen aber keine Kopie der Methoden! Es reicht, wenn sie ihre Klasse kennen. Für den Methodenzugriff `(. p f)` schaut man in der Klasse von `p`, also `Point`, nach und sucht dort nach der Methode `f()`. Wir kennen seit L-Fun die Interpretation von Funktionen - und Methoden sind zunächst nichts anderes als einfache Funktionen. D.h. wir können die gefundene Methode dann im Wesentlichen so interpretieren, wie wir es in L-Fun gewohnt sind.
>
> Damit dabei aber der Zugriff auf `this` im Methodenkörper klappt, müssen wir zur Laufzeit wissen, was `this` bedeutet: Es bezieht sich ja auf unser Objekt `p` bei `(. p f)` bzw. auf das Objekt `q` bei `(. q f)` ...
>
> Dazu wird nach dem Finden der Methode in der Klasse `Point` ein Kind-Scope von ihrem Closure-Scope angelegt. Darin wird der Name `this` an das jeweilige aufrufende Objekt gebunden. Diesen Kind-Scope nutzt man nun, um eine **neue** Funktion zu definieren: Parameterliste und Liste der Statements im Body werden übernommen, als Closure-Scope wird der Kind-Scope mit dem `this` benutzt. Diese Funktion liefert man zurück und lässt dann die Maschinerie aus L-Fun ihren Job tun.
>
> `(. p f)` erzeugt also eine Funktion, deren Closure-Scope ein `this` enthält, welches auf `p` gebunden ist. Analog ist `(. q f)` eine **andere** Funktion, deren Closure-Scope ein `this` enthält, welches auf `q` gebunden ist. Beide Funktionen nennen wir deshalb "gebundene Methoden", und sie haben die gleiche Parameter- und Statement-Listen der ursprünglichen Methode (als Kopie).
>
> Wenn bei der Ausführung der gebundenen Methoden als normale Funktion das `(. this x)` auftaucht, wird zunächst lokal im Body-Scope, dann im Parameter-Scope und schließlich im neuen Scope darüber (dem `this`-Scope) nach `this` gesucht und dort gefunden. Damit hat man das jeweilige aufrufende Objekt, und kann dort in diesem Objekt das Feld `x` nachschlagen.
>
> Damit kann man die gebundenen Methoden nahezu beliebig in Lispy herumreichen und zu einer späteren Zeit aufrufen. (**In C++ geht das leider nicht.**) Beispielsweise wurden oben zwei Variablen `foo` und `bar` definiert und als Werte wurden die gebundenen Methoden zugewiesen. Damit kann man beide Variablen aufrufen und hat in der Wirkung bei `(foo)` den Methodenzugriff `(. p f)` und bei `(bar)` den Methodenaufruf von `((. q f))`.

> [!TIP]
>
> ### "self" in Python
>
> Das ist sehr ähnlich zum Mechanismus mit "self" in Python!
>
> Zur Erinnerung: In Python haben alle Methoden als ersten Parameter immer eine Referenz auf das Objekt. In der Regel wird dieser Parameter `self` genannt (ist aber prinzipiell frei wählbar). Wenn man eine Methode auf einem Objekt aufruft, gibt man diesen Parameter als User nicht mit - der Interpreter holt die Methode als normalen Funktionswert aus der Klasse und interpretiert sie, indem er als zusätzlichen ersten Parameter das Objekt mit übergibt.
>
> Wir übergeben das Objekt nicht und ersparen uns damit die Verwirrung um diesen "virtuellen" ersten Parameter, den man als User nicht nutzen darf. Stattdessen erzeugen wir aus der Methode eine neue Funktion, indem wir unter das Closure-Environment der Methode ein neues Environment hängen und dort `this` an das Objekt binden. Dieses neue `this`-Environment wird als Closure-Environment für die aus der Methode erzeugte Funktion genutzt. Bei der Interpretation dieser neuen Funktion gehen dann alle Verweise auf `this` in das `this`-Environment und finden dort das gebundene Objekt - die Funktion greift über diesen Weg auf die Felder des Objekts zu ...

## Call-by-Value Semantik

Wir haben für Lispy die Entscheidung getroffen, dass wir analog zu C++ eine Call-by-Value-Semantik haben. Das bedeutet, dass beim Übergeben und Zuweisen von Werten diese stets kopiert werden. Ebenso wird bei Rückgaben kopiert.

Bisher hatten wir nur einfache eingebaute Werte wie `IntVal`, die durch die verwendeten Record-Klassen in Java von sich aus *immutable* sind. Jetzt hantieren wir aber mit Objekten, die über `InstanceVal` repräsentiert sind, und die eigene Felder über eine interne Map besitzen. Deshalb müssen wir noch einmal zurückgehen und in den Interpretern für L-Var, L-Fun und jetzt L-Class die Copy-Semantik mit einbauen.

``` java
// InterpreterLvar
protected Value copyValue(Value value) {
    return value; // primitive values are records, nothing to do here
}
```

``` java
    // InterpreterLvar, exec(stmt)
    case VarDecl(var name, var type, var init) -> {
        Value i = init.map(this::eval).map(this::copyValue).orElseGet(() -> defaultFor(type));
        env.define(name, i);
    }
```

``` java
    // InterpreterLfun, eval(expr)
    case CallExpr(var callee, var args) -> {
        var fn = eval(callee);
        List<Value> as = args.stream().map(this::eval).map(this::copyValue).toList();
        yield switch (fn) {
            case FunVal f -> apply(f, as);
            case NativeFunVal nf -> copyValue(nf.apply(as));
        default -> throw new RuntimeException("(internal) expected function");
    };
```

``` java
    // InterpreterLfun, apply(FunVal fn, List<Value> args)
    // ...
    try {
        exec(fn.body());
    } catch (ReturnSignal ret) {
        return copyValue(ret.value());
    } finally {
        env = previous;
    }
    // ...
```

``` java
// InterpreterLclass
@Override
protected Value copyValue(Value value) {
    if (value instanceof InstanceVal(var klass, var fields))
        return new InstanceVal(klass, copyFields(fields));
    return super.copyValue(value);
}

protected Map<String, Value> copyFields(Map<String, Value> fields) {
    var fieldCopy = new HashMap<>(fields);
    fieldCopy.replaceAll((key, fieldValue) -> copyValue(fieldValue));
    return fieldCopy;
}
```

Kopien werden an jeder Wertgrenze erzeugt:

-   Variableninitialisierung
-   Argumentübergabe
-   `(object ...)`
-   Rückgabe

Wenn in der Sprache eine echte Zuweisung existiert (wie beispielsweise in Mini-C++), muss das entsprechend dort auch nachgezogen werden: Zuweisungen an Variablen und Felder brauchen Kopien des Wertes der rechten Seite.

> [!TIP]
>
> Mit einer Wertsemantik auch bei Rückgabe darf beispielsweise folgendes in Mini-C++ nicht passieren:
>
> ``` cpp
> class Point {
> public:
>     int x;
> };
>
> Point global;
>
> Point getPoint() {
>     return global;
> }
>
> getPoint().x = 9;  // global.x == 9 (!)
> ```

## Wrap-up

-   `ClassVal` hält **Feldtypen** und **Methoden**
-   `InstanceVal` hält **Klassenverweis** und **eigene Feldwerte**

<!-- -->

-   `defaultFor(ClassType)` erzeugt eine Instanz mit typgerechten Feld-Defaultwerten
-   `(object ...)` ersetzt ausgewählte Defaultwerte durch ausgewertete Initialisierungen

<!-- -->

-   Feldzugriffe lesen aus der Instanz
-   Methodenzugriffe liefern ein gebundenes `FunVal`
    -   Ein zusätzliches Closure-Environment bindet `this` an den Receiver

<!-- -->

-   Objektwerte benötigen an den Wertübergängen eine rekursive Kopie ihrer Felder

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
> -   k2: Ich kann den Unterschied zwischen `ClassDecl`, `ClassVal` und `InstanceVal` erklären.
> -   k2: Ich kann erklären, warum eine gebundene Methode ein zusätzliches Environment mit `this` benötigt.
> -   k2: Ich kann beschreiben, wie `defaultFor()` und `(object ...)` Felder initialisieren.
> -   k3: Ich kann für einen gegebenen Memberzugriff bestimmen, ob der Interpreter einen Feldwert oder eine gebundene Methode liefert.
> -   k3: Ich kann für eine kleine Klasse die entstehenden Klassenwerte, Instanzen und Environment-Bindungen skizzieren.
> -   k4: Ich kann anhand eines Programms prüfen, an welchen Wertübergängen eine fehlende Objektkopie beobachtbare Auswirkungen hat.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Zwei Objekte, eine Klasse**
>
> ``` clojure
> (defc Counter
>     (def value : int)
>     (defn get () : int
>         (return (. this value))))
>
> (def a : Counter)
> (def b : Counter)
> ```
>
> Zeichnen Sie das aktuelle Environment sowie den `ClassVal` und die beiden `InstanceVal`-Werte. Markieren Sie, welche Daten `a` und `b` gemeinsam nutzen und welche nicht. Was müsste sich bei einer späteren Änderung von `a.value` ändern - und was ausdrücklich nicht?
>
> Warum werden die Methoden nicht in jede Instanz kopiert?
>
> **Was steckt in der gebundenen Methode?**
>
> Betrachten Sie nach der Definition von `Counter` und `a` (s.o.) den Ausdruck `(. a get)` - ohne die Methode aufzurufen.
>
> Skizzieren Sie die Kette der Environments, die im resultierenden `FunVal` steckt. Tragen Sie ein, wo der Klassenwert, `a` und `this` gebunden sind. Ergänzen Sie anschließend die beim Aufruf neu entstehenden Environments und zeigen Sie, wie `(. this value)` seine Instanz erreicht.
>
> Was ginge schief, wenn `createBoundMethod()` das ursprüngliche Closure-Environment unverändert zurückgäbe?
>
> **Eine fehlende Kopie aufspüren**
>
> Mini-C++ erlaubt Feldzuweisungen und zwei Variablen werden so angelegt:
>
> ``` clojure
> Point a;
> a.x = 7;
> Point b = a;
> b.x = 9;
> ```
>
> Welche Werte sollten `a.x` und `b.x` nach der letzten Zeile gemäß der beabsichtigten Wertsemantik haben? Zeichnen Sie die Feld-Maps einmal mit und einmal ohne `copyValue()` bei der Initialisierung von `b`. Benennen Sie anschließend zwei weitere Stellen der Interpreter-Pipeline, an denen dieselbe Frage nach einer Kopie entsteht.
>
> Warum reicht `new HashMap<>(fields)` allein nicht aus, sobald ein Feld selbst wieder ein Objekt enthält?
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

<blockquote><p><sup><sub><strong>Last modified:</strong> e71cafd 2027-01-02 lclass: add explanation to offset calculation<br></sub></sup></p></blockquote>
