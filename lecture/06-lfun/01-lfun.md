# L-Fun: Überblick, Syntax und AST

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> L-Fun erweitert Lispy um benutzerdefinierte Funktionen, Funktionsaufrufe und `return`. Eine Funktionsdefinition mit `defn` legt einen Namen, Parameter mit Typen, einen Rückgabetyp und einen Funktionskörper fest. Parameter bezeichnen lokale Bindungen der Funktion; Argumente sind die beim Aufruf übergebenen Ausdrücke. Funktionen können auch den Rückgabetyp `void` haben und am Ende ihres Körpers ohne Rückgabewert enden.
>
> Ein Funktionsaufruf ist ein Ausdruck: Sein erster Teilausdruck muss einen Funktionswert ergeben, die übrigen ausgewerteten Teilausdrücke liefern die Argumente. Deshalb können sowohl benannte Funktionen als auch zurückgegebene Funktionen aufgerufen werden. Bei jedem Aufruf entstehen neue lokale Bindungen für Parameter und Funktionskörper. Namen werden lexikalisch aufgelöst; eine Funktion behält für spätere Aufrufe den Bezug zu ihrem Definitionskontext. So können lokale Funktionen als Closures auf Werte aus einem umgebenden Aufruf zugreifen, auch nachdem dieser Aufruf beendet ist.
>
> Parameter können Defaultausdrücke besitzen; fehlende Argumente werden nur für entsprechend belegte Parameter ersetzt. Durch Hoisting können Funktionen im jeweiligen Scope auch vor ihrer textuellen Definition bekannt sein, etwa bei wechselseitiger Rekursion. Eingebaute Funktionen wie `print()` werden in Java implementiert, können in Lispy aber wie andere Funktionen aufgerufen werden. Konkrete Syntax und AST erhalten dafür Regeln für Definition, Aufruf, Rückgabe und Funktionstypen.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/8rKPTqos7ME)\], \[[HSBI](https://medienportal.hsbi.de/video/cb-l-fun-berblick-syntax-und-ast/5d9ebc34e9efecd9979b716795a9d908)\]
>
> </details>

## L-Fun: Funktionsdefinition, Rückgabe und Aufruf

Mit L-Fun erweitern wir unser Lispy um Funktionen.

Wir unterscheiden zwei Arten von Funktionen: **Benutzerdefinierte Funktionen** werden in Lispy formuliert und müssen entsprechend in unserer Interpreter-Pipeline verarbeitet werden (Parsen, Prüfen, Interpretieren). Die **eingebauten Funktionen** (auch "*native*" oder "*builtin*" Funktionen genannt) werden dagegen in der Hostsprache des Interpreters (bei uns ist das Java) implementiert und stehen den Usern von Lispy zur Verfügung und können dort wie benutzerdefinierte Funktionen aufgerufen werden.

Mit dem Keyword `defn` können wir Funktionen definieren.

``` clojure
(def a : int 10)

(defn foo ((x:int)) : int
    (+ x x)
    (return (+ x a)))


(foo 1)
```

Über die Form `defn` definieren wir Funktionen. Diese haben einen Namen, eine Liste mit Parametern (ggf. leer) und einen Rückgabetyp, gefolgt von einer (nichtleeren) Folge von Statements. Mit der `return`-Form können wir ein Ergebnis zurückliefern. Dabei muss der Typ des Ausdrucks hinter `return` zum Rückgabetyp der Funktion passen. Ein `return` darf nur innerhalb einer Funktion vorkommen.

Für den Aufruf verwenden wir die in Lisp übliche Semantik: Das erste Symbol in einer Liste wird als Funktion (oder Operator) interpretiert. D.h. `(foo 1)` ruft die Funktion `foo` mit dem Argument `1` auf.

Funktionen können auch gar keine oder mehrere Parameter haben:

``` clojure
(defn bar () : int
    (return 42))

(defn foo ((x:int) (y:int)) : int
    (return (+ x y)))

(bar)
(foo 1 2)
```

Funktionen müssen auch nichts zurückliefern:

``` clojure
(defn wuppie ((x:int)) : void
    42)

(wuppie 1)
```

Die `42` ist eine `eform` (Expression), die als `ExprStmt` im AST auftaucht und damit das letzte (und zufällig einzige) Statement in der Funktion `wuppie()` ist. Danach endet die Funktion.

> [!IMPORTANT]
>
> ### Designentscheidung: Return und Rückgabetyp von Funktionen
>
> In Lispy wird geprüft, dass der Typ des Ausdrucks hinter dem `return` dem Rückgabetyp der Funktion entspricht.
>
> Bei Funktionen mit `void`-Rückgabetyp ist der Einsatz von `return` zwar möglich, ist aber eingeschränkt: Es muss ein Ausdruck angegeben werden, und dieser muss den Typ `void` haben. `void`-Funktionen sollten deshalb auf `return` verzichten und regulär mit dem Ende des Funktionskörpers enden.
>
> Genau betrachtet müsste der Typechecker für nicht-`void`-Funktionen noch mehr prüfen: Hier müsste prinzipiell für alle Kontrollflusswege durch die Funktion sichergestellt sein, dass diese irgendwann mit einem `return` enden. Diese Prüfung ist etwas komplexer, weshalb wir auf diese Prüfung in unserem Typechecker verzichten.

> [!TIP]
>
> ### Begriffe: Parameter vs. Argumente
>
> Die Begriffe "Parameter" und "Argument" werden häufig synonym verwendet.
>
> Streng genommen bezeichnet ein Parameter eine lokale Variable im Kopf einer Funktion: in `(defn foo ((x:int)) : int ...)` ist `x` ein **Parameter**. Beim Aufruf werden dagegen Argumente übergeben: In `(foo 1)` ist der Ausdruck `1` ein **Argument**.
>
> (Wir werden noch sehen, dass beim Aufruf die Argumente ausgewertet und an die Parameter gebunden werden.)

## L-Fun: Eingebaute (native) Funktionen

Wir können unseren Usern im Interpreter vordefinierte Funktionen bereitstellen. In Lispy gibt es beispielsweise die Möglichkeit, einen Integer über `print()` auf der Konsole auszugeben:

``` clojure
(print 42)      ;; print : int -> void
```

Die Funktion `print : int -> void` ist eine im Interpreter eingebaute Funktion. Wir können diese in Lispy direkt nutzen.

## L-Fun: Funktionen und Scopes

Funktionskörper bilden einen eigenen lokalen Scope:

``` clojure
(def x : int 10)

(defn foo () : int
    (return (+ x 1)))               ;; global x


(defn bar () : int
    (def x : int 100)
    (return (+ x 1)))               ;; local x (shadowing global x)


(defn wuppie ((x:int)) : int        ;; parameter x (shadowing global x)
    (def x : int 100)
    (return (+ x 1)))               ;; local x (shadowing local x)

(wuppie 3)                          ;; 101
```

Wie bereits in L-Var beim `let`-Statement kann man Funktionen als lokalen Scope betrachten: Der Funktionskörper bildet einen neuen lokalen Scope, in dem die Anweisungen der Funktion ausgeführt werden. Wir können also aus dem Funktionskörper heraus die Variablen im umgebenden Scope "sehen" und auch mit neuen lokalen Variablen verdecken. Der Eltern-Scope bei der Ausführung einer Funktion ist aber nicht der aktuelle Scope, sondern der Scope, in dem die Funktion definiert wurde ("Definitions-Scope"). Diesen muss man entsprechend bei der Definition einer Funktion speichern.

Zwischen dem umgebenden Scope und dem Scope für den Funktionskörper verbirgt sich in Lispy noch ein weiterer lokaler Scope, in dem die Parameter einer Funktion gebunden werden. Wir haben also bei der Ausführung `definition scope <- parameter scope <- function body scope`.

Im Fall von `wuppie()` haben wir dreimal `x` definiert: einmal im globalen Scope, einmal als Funktionsparameter, und ein drittes Mal als lokale Variable im Funktionskörper. Durch die Konstruktion der Scopes (globaler Scope, darunter Parameter-Scope, darunter Body-Scope der Funktion) ist das in Lispy erlaubt; der Parameter-Name `x` verdeckt die Variable `x` im globalen Scope und die lokale Definition von `x` im Body-Scope verdeckt den Parameter `x` im umgebenden Parameter-Scope.

**Vorsicht**: Eine echte Mehrfachdefinition ist aber immer noch nicht erlaubt: `x` dürfte weder im globalen Scope erneut definiert werden, noch dürfte ein zweiter Parameter diesen Namen tragen, noch dürfte es im Funktions-Scope eine weitere Definition von `x` geben. (Eine weitere Verschachtelung mit `let` und darin neuen lokalen `x` wäre natürlich erlaubt.)

> [!TIP]
>
> ### Unterscheidung Scope vs. Environment (vs. Symboltabelle)
>
> Ein *Scope* bezeichnet in Programmiersprachen einen **Sichtbarkeitsbereich**.
>
> Wir unterscheiden zwischen der **statischen Analyse** (in der semantischen Analyse: Nameresolver, Typechecker) und der **dynamischen Analyse** (in der Runtime: Interpreter).
>
> In der semantischen Analyse wollen wir Namen auflösen und Typen prüfen, und wir laufen nur einmal über den Programmtext und interessieren uns nicht für Werte oder Verzweigungen. Wir haben die Beziehung zwischen Namen und ihrer Definition und den Sichtbarkeitsbereichen mit verschachtelten **Symboltabellen** modelliert und dazu die Klasse `Scope` benutzt.
>
> Im Interpreter gehen wir unter Umständen immer wieder über verschiedene Stellen im Programmtext (etwa bei Schleifen), und wir führen bei einem `if`/`else` nur noch die Zweige aus, die durch den Wert der Bedingung bezeichnet werden. Wir haben immer noch das Konzept der Sichtbarkeitsbereiche (Scopes), aber wir interessieren uns hier für die Werte, die einem Namen zugeordnet sind. Hierzu haben wir die verschachtelten Scopes als **Environment** mit der Klasse `Env` modelliert.
>
> Beide Strukturen bilden dieselbe lexikalische Verschachtelung ab, haben aber unterschiedliche Lebensdauern. Beispielsweise legen wir in der semantischen Analyse die Scopes für Parameter und Funktionskörper nur einmal an pro Funktion, während das im Interpreter für jeden Aufruf immer wieder neu passiert.
>
> Wir werden dem allgemeinen Sprachgebrauch folgen und hier die Begriffe "Scope" und "Environment" synonym verwenden, so lange eindeutig ist, was gemeint ist (vgl. die Diskussion in [L-Var: Environments](../04-lvar/03-environments.md)).

## L-Fun: Rekursive Funktion

Funktionen können sich rekursiv aufrufen:

``` clojure
(defn fact ((n : int)) : int
    (if (== n 0)
        (return 1)
        (else (return (* n (fact (- n 1)))))))


(fact 3)
```

Für lexikalisches Scoping und Closures muss der Parameter-Scope eines Aufrufs am gespeicherten Definitions-Environment der aufgerufenen Funktion hängen. Die Aufrufe bilden zwar eine zeitliche Aufrufkette, aber nicht notwendigerweise eine entsprechende Kette von Eltern-Environments. Das gilt auch für `fact`: Jeder rekursive Aufruf erhält eigene lokale Environments, deren äußerer Bezug auf das Definitions-Environment von `fact` zurückgeht.

Für jeden Aufruf werden die lokalen Scopes (Environments) für die Parameter und den Funktionskörper neu angelegt, sie werden Kind-Scopes des zum Zeitpunkt der Definition der Funktion gültigen Scopes. Für `fact()` wäre dies das globale Environment, d.h. für den Aufruf wird das globale Environment der Eltern-Scope für das neue lokale Environment zum Binden der Parameter. Dann wird ein weiteres lokales Environment für den Funktionskörper angelegt, dessen Eltern-Environment der Parameter-Scope ist.

Erst bei Abschluss der Rekursion bauen sich diese Environments wieder ab - entsprechend muss man hier auf eine wirksame Abbruchbedingung achten.

> [!TIP]
>
> Für den Aufruf `(fact 3)` kann man sich die Aufrufe so vorstellen:
>
>     Aufrufkette: zeitliche Verschachtelung
>
>     +-------------------------+
>     | fact(3)                 |
>     | Parameter: n = 3        |
>     | wartet auf fact(2)      |
>     +-------------------------+
>                 |
>                 v
>     +-------------------------+
>     | fact(2)                 |
>     | Parameter: n = 2        |
>     | wartet auf fact(1)      |
>     +-------------------------+
>                 |
>                 v
>     +-------------------------+
>     | fact(1)                 |
>     | Parameter: n = 1        |
>     | wartet auf fact(0)      |
>     +-------------------------+
>                 |
>                 v
>     +-------------------------+
>     | fact(0)                 |
>     | Parameter: n = 0        |
>     | liefert 1 zurück        |
>     +-------------------------+
>
> Die Aufrufe entstehen nacheinander. Sobald `fact(0)` zurückkehrt, werden die vorherigen Aufrufe der Reihe nach fortgesetzt.
>
>     fact(0)  ->  1
>        |
>        v
>     fact(1)  ->  1 * 1
>        |
>        v
>     fact(2)  ->  2 * 1
>        |
>        v
>     fact(3)  ->  3 * 2 = 6
>
> Bei den Environment-Referenzen haben wir eine lexikalische Verschachtelung:
>
>                        +----------------------------------+
>                        | Global Environment               |
>                        | fact -> Funktionswert            |
>                        +----------------------------------+
>                           ^        ^        ^          ^
>                           |        |        |          |
>                          definiert in allen fact-Aufrufen
>                           |        |        |           \
>                    +------+        |        +-----+      +-----------+
>                    |               |              |                  |
>            +-------------+   +-------------+   +-------------+   +-------------+
>            | fact(3)     |   | fact(2)     |   | fact(1)     |   | fact(0)     |
>            | Param Scope |   | Param Scope |   | Param Scope |   | Param Scope |
>            | n = 3       |   | n = 2       |   | n = 1       |   | n = 0       |
>            +-------------+   +-------------+   +-------------+   +-------------+
>                    ^               ^                 ^                 ^
>                    |               |                 |                 |
>              +-----------+    +-----------+    +-----------+     +-----------+
>              | Body      |    | Body      |    | Body      |     | Body      |
>              | Scope     |    | Scope     |    | Scope     |     | Scope     |
>              +-----------+    +-----------+    +-----------+     +-----------+
>
> Jeder Parameter-Scope verweist auf das **Definitions-Environment der Funktion**, hier also auf das globale Environment. Der jeweilige Funktionskörper-Scope ist ein Kind des zugehörigen Parameter-Scopes. Die zeitliche Aufrufkette erzeugt daher keine entsprechende Kette von Eltern-Environments.

> [!TIP]
>
> ### Exkurs: Tail Recursion (Endrekursion)
>
> Ein rekursiver Aufruf steht in einer **Endposition** (*tail position*), wenn die Funktion nach der Rückkehr aus diesem Aufruf nichts mehr berechnen muss, sondern dessen Ergebnis direkt zurückgibt. Betrachten wir beispielsweise die Fakultät weiter oben: In `(* n (fact (- n 1)))` müssen wir nach dem rekursiven Aufruf noch mit `n` multiplizieren. Dieser Aufruf steht also **nicht** in Endposition.
>
> Anders ist es bei `sumto()`: Im rekursiven Zweig wird das bisherige Teilergebnis zuerst berechnet und als Argument an den nächsten Aufruf übergeben. Dessen Ergebnis geben wir mit `(return (sumto ...))` direkt zurück. Der rekursive Aufruf steht damit in Endposition; die Funktion ist **endrekursiv** (*tail-recursive*).
>
> Warum ist das interessant? Normalerweise braucht jeder Funktionsaufruf einen eigenen Aufrufkontext. Bei einer endrekursiven Funktion könnte eine passende Implementierung stattdessen den aktuellen Aufrufkontext für den nächsten Aufruf wiederverwenden: Aus der Rekursion wird dann intern gewissermaßen eine Schleife. Das nennt man **Endrekursionsoptimierung** (*tail-call optimization*). Auch dabei müssen die Bindungen der Parameter für den nächsten Aufruf natürlich die neuen Werte erhalten. Ohne Tail-Call-Optimierung würden Java-Aufrufstack und Interpreter-Ausführungskontext mit jeder Rekursion weiter wachsen.
>
> Endrekursion ist zunächst nur eine Eigenschaft des Programms; daraus folgt noch nicht, dass unser Interpreter diese Optimierung tatsächlich durchführt. Java garantiert keine Tail-Call-Optimierung, und unser in Java implementierter Interpreter nutzt für die Ausführung weiterhin normale Funktionsaufrufe. Wir könnten eine Endrekursionsoptimierung selbst einbauen, werden das in diesem Semester aber nicht tun, um den Scope nicht zu sprengen.

## L-Fun: Beispiel While-Schleife mit rekursiven Funktionen

Wir haben in Lispy keine Zuweisung. Entsprechend hatten wir auch keine klassischen Schleifen modelliert, da wir hier eine in irgendeiner Form modifizierbare Bedingung (beispielsweise eine schreibbare Variable oder Nebeneffekte) brauchen, und wir hatten uns mit dem `times`-Konzept beholfen. Dort hat der Interpreter einen angegebenen Namen pro Durchlauf an den vom Interpreter verwalteten Zähler gebunden.

Mit rekursiven Funktionen können wir nun die Funktionalität einer `while`-Schleife modellieren:

``` clojure
(defn countdown ((n:int)) : void
    (if (< n 1)
        (print 42)
        (else
            (print n)
            (countdown (- n 1)))))

(countdown 5)
```

``` clojure
(defn sumto ((n:int) (acc:int)) : int
    (if (< n 1)
        (return acc)
        (else
            (return (sumto (- n 1) (+ acc n))))))

(sumto 5 0)
```

### Einfacher rekursiver Aufruf

In `countdown()` rufen wir uns mit dem dekrementierten Argument neu auf, bis das Argument den Wert 0 erreicht. Bei einem Aufruf mit dem Wert 5 entspricht das ungefähr der folgenden `while`-Schleife in C++:

``` cpp
int i = 5;
while (i > 0) {
    print(i);
    i = i - 1;
}
print(42);
```

Die direkte `while`-Schleife sieht einfacher aus - die Funktion kann dagegen immer wieder verwendet werden. Welche der beiden Versionen ist effizienter zur Laufzeit gegeben unsere Modellierung des Interpreters? (vgl. Challenges)

### Aufruf mit Akkumulator

In `countdown()` haben wir ohne Rückgabewert gearbeitet. Wenn die Funktion einen Rückgabewert (und entsprechende `return`-Formen) hätte und man mit dem Rückgabewert tatsächlich noch etwas berechnen wollte, dann würde das jeweils **nach** dem rekursiven Aufruf passieren. In Sprachen, die Tail Recursion unterstützen, wäre das schlecht: Durch die Berechnung nach dem rekursiven Aufruf hätten wir eben keine Tail Recursion mehr und müssten auf die Vorteile verzichten.

Man kann sich hier mit einem "Akkumulator" behelfen: Das Ergebnis der Berechnung auf einer Rekursionsstufe wird als Argument in den rekursiven Aufruf mit übergeben. Dieser Parameter wird oft als "Akkumulator" bezeichnet, weil hier das Ergebnis akkumuliert wird. Dadurch ist der rekursive Aufruf wieder in einer *tail position* - nach dem letzten Aufruf steht das Ergebnis fest und es ist nichts mehr zu berechnen: `(return acc)`.

Dies wird in `sumto()` demonstriert. Das Ergebnis wird im zweiten Parameter mitgeführt (`acc`) und initial mit 0 gestartet. In jedem Schritt der Rekursion wird eine Berechnung durchgeführt und das Teilergebnis dem nächsten rekursiven Aufruf übergeben (`(+ acc n)`). Im letzten Aufruf können wir deshalb das Gesamtergebnis direkt zurückgeben mit `(return acc)`. Wenn wir Tail Recursion unterstützen würden, könnten wir an der Stelle auf das Aufrollen der Rekursion und das schrittweise Abbauen der Environments verzichten und direkt zum Aufrufer zurückspringen.

## L-Fun: Defaultparameter

Die Parameter unserer Lispy-Funktionen können Defaultwerte haben. Dabei spielt die Position der Parameter mit Defaultwert in der Parameterliste keine Rolle:

``` clojure
(def x : int 1)

(defn f ((x:int) (y:int 42)) : int
    (return (+ y x)))


(f 2 3)         ;; 2 + 3
(f 2)           ;; 2 + 42
(f)             ;; error
```

Bei jedem Aufruf werden die Parameter von *links her* an die übergebenen Werte gebunden.

Wenn weniger Argumente übergeben werden als Parameter vorhanden sind, werden die restlichen Parameter mit ihren Defaultwerten belegt. Diese werden dazu bei Bedarf in jedem Aufruf neu evaluiert. Wenn dabei ein Parameter keinen Default hat, ist dies ein Fehler und muss vom Typechecker zurückgewiesen werden.

Bei `(defn f ((x:int 10) (y:int)) ...)` wäre `(f 2)` ein Fehler! Das Argument `2` bindet an `x` (das passt), während für `y` das Argument im Aufruf fehlt. Da `y` aber auch keinen Defaultwert deklariert hat, kann `y` nicht gebunden werden - Fehler.

Die Ausdrücke für die Defaultwerte werden (falls nötig) im Parameter-Scope des Aufrufs und von links nach rechts in der Parameterliste ausgewertet. Der Parameter-Scope ist ein Kind des Definitions-Environments der Funktion. Entsprechend könnten Ausdrücke auf Namen im Definitions-Scope verweisen.

> [!IMPORTANT]
>
> **Wichtig**: Während der Ausdruck für die **Funktion** (oft einfach die `VarExpr` mit dem Funktionsnamen) und die **Argumente** im **aktuellen Environment** ausgewertet werden, müssen die Werte für die **Defaultparameter im Parameter-Scope** (neues lokales Environment mit dem Definitions-Environment der Funktion als Parent-Environment) ausgewertet werden.

Benannte Argumente kennt Lispy nicht.

## L-Fun: Hoisting vs. Vorwärtsdeklaration

Gelegentlich hat man die Situation, dass eine Funktion aufgerufen werden muss, bevor sie im Code definiert werden kann.

Im folgenden Beispiel wird dies an `foo()` und `bar()` demonstriert. Beide Funktionen rufen sich gegenseitig auf, wodurch eine der beiden Funktionen erst nach dem Aufruf definiert werden kann:

``` clojure
(defn foo ((n : int)) : int
  (if (== n 0)
    (return 0)
    (else (return (bar (- n 1))))))

(defn bar ((n : int)) : int
  (if (== n 0)
    (return 1)
    (else (return (foo (- n 1))))))


(foo 4)         ;; (bar 3) -> (foo 2) -> (bar 1) -> (foo 0) -> 0
```

Da sich die Funktionen gegenseitig aufrufen, gibt es ein Problem beim Auflösen der Namen und auch beim Evaluieren der Aufrufe: In `foo()` ist `bar()` noch nicht bekannt! Für dieses Henne-Ei-Problem gibt es mehrere Lösungsansätze, beispielsweise über Vorwärtsdeklaration von Funktionen oder Hoisting.

### Forward Declaration

In Sprachen wie C oder C++ begegnet man diesem Problem mit der **Forward Declaration** (Vorwärtsdeklaration). Dabei gibt man nur die Signatur der Funktion an und kann sie dann benutzen (aufrufen). Irgendwann muss in dem Scope dann aber auch genau eine Definition der Funktion (also mit Funktionskörper) kommen ... (siehe Übungsblatt).

``` cpp
int bar(int);               // forward declaration

int foo(int n) {
    if (n == 0) {
        return 0;
    } else {
        return bar(n-1);
    }
}

int bar(int n) {
    if (n == 0) {
        return 1;
    } else {
        return foo(n-1);
    }
}
```

In `foo()` rufen wir `bar()` auf. Damit der Compiler prüfen kann, ob dieser Aufruf korrekt ist, braucht er in C/C++ mindestens die Signatur, die vorher über eine "Forward Declaration" bekannt gemacht werden kann. Diese Vorwärtsdeklaration kann im Gegensatz zur eigentlichen Definition beliebig oft wiederholt werden.

Für `foo()` brauchen wir im obigen Beispiel keine Vorwärtsdeklaration - diese Funktion wird erst in `bar()` aufgerufen und wurde vorher definiert.

### Hoisting von Funktionen

In Sprachen wie JavaScript werden die Funktionsdefinitionen virtuell nach oben in ihrem jeweiligen Block/Scope gezogen.

Man macht einen zusätzlichen Pass über den AST und baut die Scopes auf/ab und behandelt zunächst nur alle Funktionsdefinitionen und bindet ihre Namen an die Definition (`FunDecl`-Knoten im AST) im aktuellen Scope. Dabei kann man bereits Fehler wie Mehrfachdefinition von Funktionen im selben Scope finden. Im zweiten Pass macht man dann das übliche Nameresolving und im dritten Pass das Typechecking - dadurch sind dann die Funktionsnamen bereits bekannt und wir können bei Funktionsaufrufen prüfen, ob diese sichtbar sind und korrekt verwendet werden: Anzahl und Typen der Parameter vs. übergebene Argumente, Typ des Return-Ausdrucks vs. Funktionsrückgabetyp, keine Zuweisung an Funktionen, ...

> [!IMPORTANT]
>
> **Wichtig**: Wenn man das macht, dann muss man das auch für den Interpreter analog implementieren. Auch hier muss ja beim Aufruf das entsprechende Funktionswert `FunVal` der Funktion (analog zur Definition `FunDecl` der Funktion in der semantischen Analyse) vorhanden sein, weil man sonst ja gar nicht weiß, was man da ausführen/evaluieren soll. D.h. man muss auch im Interpreter beim Betreten eines Scopes dann zunächst alle `FunDecl`-Knoten in diesem Scope einmal als `FunVal` in dem Environment definieren (vgl. [L-Fun: Benutzerdefinierte Funktionen](./02-functions.md).

In **Lispy** werden wir **Hoisting für Funktionen** (und später in L-Class für Methoden) anwenden.

Merkregel für Lispy: **Beim Betreten eines Scopes werden die Funktionsdefinitionen dieses Scopes vorab gebunden**. Das gilt auch für lokale Scopes, wie sie beispielsweise durch ein `let` oder `times` oder in den Zweigen des `if`/`else` aufgespannt werden. Bei `if`/`else` kann ein interessanter Sonderfall auftreten: Eine Funktion könnte im `if`-Zweig definiert, aber im `else`-Zweig aufgerufen werden. Da beide Zweige unabhängige Scopes darstellen, wäre dies trotz Hoisting ein Fehler.

> [!TIP]
>
> Trotz Hoisting bleibt die mehrfache Definition von Funktionen im selben Scope nicht erlaubt.

## L-Fun: Funktionswerte und Closures

In Lispy können wir Funktionen auch in lokalen Scopes und insbesondere auch innerhalb anderer Funktionen definieren. Wir können diese "internen" Funktionen auch zurückgeben und später aufrufen:

``` clojure
(defn makeAdder ((n:int)) : ((int) -> int)
    (defn add ((x:int)) : int
        (return (+ n x)))
    (return add))


(def addFive : ((int) -> int) (makeAdder 5))

(addFive 3)


(makeAdder 5)
((makeAdder 5) 3)
```

Dabei "schließen" die lokalen Funktionen wie `add()` den lokalen Kontext beim Erzeugen "in sich ein": Das `n` in `add()` hängt direkt vom konkreten Aufruf von `makeAdder()` ab und muss in `add()` "gefangen" werden. Das nennt man auch **Closure**.

Eine Closure speichert eine Referenz auf das Definitions-Environment. Sie kopiert in Lispy nicht die dort vorhandenen Werte.

Wenn man die zurückgelieferte Funktion `add()` später aufruft, kann man immer noch auf den lokalen Kontext zum Zeitpunkt der Erzeugung zugreifen, auch wenn dieser Kontext eigentlich längst nicht mehr existieren sollte, da die äußere Funktion `makeAdder()` bereits beendet ist.

Hier kommt uns die Modellierung unserer Environments zugute: Wir hatten auf den einfachen Stack verzichtet und die Environments als verschachtelte Struktur mit einem internen Verweis auf das umgebende Environment modelliert. Dadurch können wir die Environments geeignet speichern und später noch einmal verwenden und auch das frühere Eltern-Environment abfragen. Bei einem Stack hätten wir diese Elternbeziehung nach dem Entfernen vom Stack nicht mehr ...

Da Lispy statisch typisiert ist, brauchen wir noch eine Möglichkeit, den Typ einer Funktion anzugeben. Beispielsweise ist `add()` eine Funktion `int -> int`, d.h. sie bildet einen Integer auf einen Integer ab. Die Funktion `makeAdder()` liefert eine solche Funktion zurück, was in ihrer Signatur als `((int) -> int)` ausgedrückt wird. Entsprechend hat auch die Variable `addFive` diesen Typ - wir initialisieren sie mit dem Ergebnis eines `makeAdder()`-Aufrufs ...

> [!TIP]
>
> ### Funktionen als *First-Class Citizen*
>
> In Lispy sind Funktionen Werte erster Klasse ("first-class citizens").
>
> Das bedeutet: Eine Funktion kann wie eine Zahl oder eine Zeichenkette in einer Variablen gespeichert, als Argument an eine andere Funktion übergeben und als Ergebnis zurückgegeben werden. Eine zurückgegebene lokale Funktion bildet dabei eine Closure und kann weiterhin auf Variablen aus ihrer Definitionsumgebung zugreifen.
>
> So lassen sich beispielsweise Funktionen schreiben, die neue Funktionen erzeugen. Anders als in C, wo dafür meist Funktionszeiger verwendet werden, oder in Java und C++, wo spezielle Sprachmittel wie Lambdas und funktionale Interfaces beziehungsweise Funktionsobjekte zum Einsatz kommen, behandelt Lispy **Funktionen unmittelbar als reguläre Werte**.
>
> **Einschränkung**: Unsere Implementierung hat allerdings eine bewusste Einschränkung: Wird eine lokale Funktion mit Defaultparametern als Closure zurückgegeben, können diese Defaults beim späteren Aufruf nicht verwendet werden. In diesem Fall müssen alle Parameter explizit angegeben werden. Das ändert nichts daran, dass die Funktion als Wert behandelt wird; es schränkt lediglich die möglichen Aufrufe ein.

> [!TIP]
>
> ### Exkurs: Veränderliche Environments vs. persistente Environments als Closure
>
> Wer genau hinschaut, stellt fest, dass die Lispy-Closures recht großzügig sind. Sie schließen immer den **gesamten** lokalen Kontext mit ein - auch Namen, die erst später in diesem Kontext hinzugefügt werden (oder geändert würden, wenn wir eine Zuweisung hätten), würden mit eingeschlossen.
>
> Man kann das Konzept der Closure auch strikter fassen und nur die Elemente und deren Zustand zum Zeitpunkt der Erzeugung der Closure einschließen. Dies wird beispielsweise über "persistent Environments" realisiert. In ([Nystrom 2021](#ref-Nystrom2021)) (Kapitel 11 "Resolving and Binding") findet sich eine sehr anschauliche Diskussion zu diesem Thema.

## L-Fun: Konkrete Syntax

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
eform ::= '(' '<' eform eform ')' | '(' '>' eform eform ')' | '(' '==' eform eform ')' | '(' '!=' eform eform ')'
sform ::= '(' 'if' eform sform+ elseb? ')' | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb ::= '(' 'else' sform+ ')'
type  ::= 'bool'
---

eform ::= '(' eform eform* ')'
sform ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
        | '(' 'return' eform ')'
param ::= '(' ID ':' type eform? ')'
type  ::= 'void' | '(' '(' type* ')' '->' type ')'

lfun  ::= sform* EOF
```

### Funktionsdefinition

Eine Funktion hat einen Namen, eine (ggf. leere) Parameterliste, einen Rückgabetyp und einen nichtleeren Funktionskörper (Liste von Statements).

Die Parameter haben jeweils einen Namen und einen Typ und optional einen Defaultwert. Die Position von Parameter mit und ohne Defaultwert ist beliebig.

Es steht ein `return` zur Verfügung, um aus einer Funktion einen Wert zurückgeben zu können. Diese `return`-Form darf nur innerhalb von Funktionen stehen - außerhalb von Funktionen ergibt sie keinen Sinn. Es ist mit CFG syntaktisch aber schwierig zu prüfen, ob ein `return` innerhalb einer Funktion auftaucht. Wir werden diese Prüfung deshalb späteren Bausteinen überlassen: Ob `return` innerhalb einer Funktion steht, prüft der Nameresolver. Ob der Rückgabewert zum Funktionstyp passt, prüft der Typechecker.

> [!TIP]
>
> **Anmerkung**: Ein `return` braucht in unserer konkreten Syntax immer einen Ausdruck. Damit kann man in einer `void`-Funktion nicht vorzeitig mit `(return)` (also ohne Ausdruck hinter dem `return`) abbrechen. `void`-Funktion enden deshalb üblicherweise ohne Rückgabewert am Ende des Funktionskörpers.

Die Funktionsdefinition ist ein Statement, die Ausführung der Definition ändert den Zustand in den Interpreter-Environments und ergibt keinen Wert.

### Funktionsaufrufe

Ein Funktionsaufruf ist ein Ausdruck, den der Interpreter auswerten kann. Dabei wird ein Wert vom deklarierten Rückgabetyp erzeugt und zurückgegeben. In Lisp-Tradition wird das erste Symbol oder der erste Ausdruck in einer Liste als Funktionsaufruf betrachtet. Oft nutzen wir dabei direkt den Funktionsnamen, etwa in `(foo 1 2 3)`. Das wäre dann eine `ID` in der konkreten Syntax bzw. eine `VarExpr` in der abstrakten Syntax. Für den Aufruf von Closures kann an der ersten Position aber auch ein allgemeiner Ausdruck stehen, der sich nur zu einer Funktion evaluieren lassen muss: `((makeAdder 5) 3)` - hier ist `(makeAdder 5)` ein Ausdruck, der zu einer Funktion evaluiert. In L-Class werden wir analog den Zugriff auf Member einer Klasse modellieren. Deshalb formulieren wir einen Funktionsaufruf als `'(' eform eform* ')'` und prüfen im Nameresolver und Typechecker, was genau diese erste `eform` ist.

> [!TIP]
>
> ### Designentscheidung: Aufruf von Funktionen vs. Operatoren
>
> Mit der Form `'(' eform eform* ')'` hat der Funktionsaufruf dieselbe Form wie beispielsweise eine Addition `(+ 1 2)` - der Parser beziehungsweise AST-Builder muss die vorgesehenen Operatorformen als solche erkennen.
>
> Oft sieht man in Lisp-Dialekten auf der Syntaxebene *keine* Unterscheidung zwischen Funktionsaufrufen und Operatoranwendungen. D.h. `(+ 1 2)` wäre dann ein normaler Funktionsaufruf der Funktion `+`. Das macht die Grammatik extrem einfach und übersichtlich und sorgt für eine uniforme Behandlung von Funktionen und Operatoren, verlagert aber einen großen Teil der bereits im Parser möglichen Prüfungen auf eine spätere Phase im Interpreter/Compiler. Andererseits könnte man in Verbindung mit dem Konzept von eingebauten Funktionen mit einem sehr kleinen Sprachkern flexibel unterschiedliche Dialekte aufbauen.
>
> In Lispy trennen wir Operatoraufrufe von normalen Funktionsaufrufen bereits in der Grammatik bzw. im Parser. Dadurch wird das Handling in den späteren Stufen einfacher.

### Funktionstyp

Funktionen müssen nichts zurückgeben. Das wird über den neuen eingebauten Typ `void` ausgedrückt.

Damit wir Funktionen zurückgeben können und an Variablen binden können, müssen wir die Signatur der Funktion als Typ formulieren können. Dies wird über die syntaktische Struktur `'(' '(' type* ')' '->' type ')'` gemacht, die gut lesbar ist. In Klammern werden die Typen der Funktionsparameter angegeben, ein leeres Klammerpaar repräsentiert eine Funktion ohne Parameter. Der Rückgabetyp folgt hinter dem `->`.

## L-Fun: Abstrakte Syntax

Wir berücksichtigen die neue Expression für den Funktionsaufruf sowie die neuen Statements für die Funktionsdefinition und das `return` über zusätzliche neue Regeln in unserer abstrakten Syntax:

``` ebnf
Expr  = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr  = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr  = VarExpr(String)
Stmt  = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type  = IntType
---
Expr  = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr)
      | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt  = IfStmt(Expr, BlockStmt([Stmt]), BlockStmt([Stmt]))
      | TimesStmt(Expr, String, BlockStmt([Stmt]))
Type  = BoolType
---

Expr  = CallExpr(Expr, [Expr])
Stmt  = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt([Stmt]))
Type  = VoidType | FunType([Type], Type)

Lfun  = [Stmt]
```

### Funktionsdefinition

Die `FunDecl` bildet die Regel aus der konkreten Syntax ab.

Die Parameter haben jeweils einen Namen und einen Typ und optional einen Defaultwert. Das erinnert von der Form her nicht zufällig an die Definition von Variablen in der `def`-Form bzw. an das Binden lokaler Variablen in der `let`-Form. Wir werden noch sehen, dass Funktionsparameter in einem neuen lokalen Scope gebunden werden. Deshalb behandeln wir die Parameter wie (lokale) Variablen und nutzen `VarDecl` für die Modellierung der Parameter.

Der Körper der Funktion bildet einen neuen lokalen Scope, in dem die Statements der Funktion ausgeführt werden sollen. In Sprachen wie Java oder C++ sieht man das schön: In Java und C++ bilden die geschweiften Klammern eines Funktionskörpers einen Block. Damit wir das uniform behandeln und uns Sonderfälle ersparen können, nutzen wir hier das bereits bekannte `BlockStmt([Stmt])` mit einer Liste von Statements.

### Funktionsaufrufe

Die `CallExpr` entspricht direkt der Regel in der konkreten Syntax. Wir haben einen "Callee", also einen Ausdruck, der ausgewertet eine Funktion ergeben muss. Zusätzlich haben wir eine Liste mit Ausdrücken, deren Werte an die jeweiligen Funktionsparameter gebunden werden müssen. Diese Liste kann leer sein. Benannte Argumente kennt Lispy nicht.

### Funktionstyp

Wir ergänzen einen `VoidType`, den wir intern über die Möglichkeiten der Hostsprache (Java) realisieren. Für den Funktionstyp kapseln wir die Liste der Typen der Funktionsparameter (kann leer sein) und den Rückgabetyp der Funktion.

Der `VoidType` ist vor allem für die Rückgabetypen von Funktionen gedacht. Als Parametertyp oder als Typ für Variablen macht dieser Typ nicht viel Sinn (wäre aber erlaubt).

> [!IMPORTANT]
>
> ### Designentscheidung: Defaultparameter für Closures
>
> `FunType([Type], Type)` hält Parametertypen und Rückgabetyp fest, aber nicht, welche Parameter Defaults haben! Das ist eine wichtige Designentscheidung.
>
> Die Defaults liegen in den `VarDecl`-Knoten der Definition. Die zulässige (minimale) Argumentanzahl lässt sich deshalb nicht allein aus diesem `FunType` ablesen.
>
> Bei Closures und allgemein Aufrufen über Funktionsvariablen prüfen wir anhand des `FunType` - selbst wenn eine Closure Defaultparameter haben sollte, könnten wir diese in Lispy nicht nutzen:
>
> ``` clojure
> (defn makeAdder ((n:int)) : ((int) -> int)
>     (defn add ((x:int 1000)) : int
>         (return (+ n x)))
>     (return add))
>
> (def addFive : ((int) -> int) (makeAdder 5))
>
> (addFive 3)         ;; ok -> 8
> (addFive)           ;; error -> call to closure: need as many args as params
>
> ((makeAdder 5) 3)   ;; ok -> 8
> ((makeAdder 5))     ;; error -> call to closure: need as many args as params
> ```
>
> Tipp: Innerhalb von `makeAdder()` könnte man dagegen `(add)` aufrufen, da die Funktion hier aus Aufrufersicht nicht über `FunType` verarbeitet wird. Bei einem direkten Aufruf über den Namen `add` kann der Typechecker die Defaultangaben aus der Funktionsdefinition berücksichtigen. Bei einem Aufruf über eine Funktionsvariable kennt er dagegen nur deren `FunType`.

## L-Fun: Erweiterung der Pipeline für L-Fun

-   `class LispyAstBuilderLfun extends LispyAstBuilderLif`
-   `class NameResolverLfun extends NameResolverLif`
-   `class TypeCheckerLfun extends TypeCheckerLif`
-   `class InterpreterLfun extends InterpreterLif`

<!-- -->

-   Ergänzen von:
    -   Funktionsdeklaration `FunDecl`
    -   Return `ReturnStmt`
    -   Funktionsaufruf `CallExpr`

Die Erweiterung des AST-Builders ist diesmal einfach und bleibt als Fingerübung. Auf die Ergänzungen im Nameresolver, Typechecker und Interpreter gehen wir in der Folgelektion [L-Fun: Benutzerdefinierte Funktionen](./02-functions.md) näher ein. Die für native Funktionen notwendigen Änderungen schauen wir uns in der Lektion [L-Fun: Eingebaute Funktionen (builtins)](./03-builtins.md) genauer an.

## Wrap-up

-   `defn`: Funktion mit Parametern, Rückgabetyp und Body
-   `return` beendet Funktionsaufruf, liefert Wert zurück
-   Aufruf: `(f a)` -\> `f` ist ein Ausdruck, dessen Wert eine Funktion sein muss; `a` ist das übergebene Argument

<!-- -->

-   Aufruf erzeugt neue lokale Parameter- und Body-Bindungen
-   Closure behält den Bezug zum lexikalischen Definitionskontext
-   **Hoisting** macht Funktionsnamen im jeweiligen Scope vor ihrer Textstelle bekannt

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
> -   k2: Ich kann Parameter und Argumente sowie Funktionsdefinition und Funktionsaufruf voneinander unterscheiden.
> -   k2: Ich kann erklären, warum eine Closure auf den lexikalischen Definitionskontext ihrer Funktion verweist.
> -   k2: Ich kann erläutern, wie Hoisting wechselseitige Funktionsaufrufe ermöglicht.
> -   k3: Ich kann Funktionsdefinitionen, Rückgaben und Aufrufe in Lispy den passenden AST-Knoten zuordnen.
> -   k3: Ich kann für kurze Funktionsaufrufe die Bindung von Argumenten und Defaultparametern bestimmen.
> -   k4: Ich kann bei einem Beispiel mit verschachtelten Funktionen zwischen Aufrufreihenfolge und lexikalischer Sichtbarkeit unterscheiden.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Aufruf oder Definition?**
>
> Gegeben sei:
>
> ``` clojure
> (defn twice ((x:int)) : int
>     (return (+ x x)))
>
> (def f : ((int) -> int) twice)
> (f 3)
> ```
>
> 1.  Welche Formen sind Statements, welche sind Expressions?
> 2.  Skizzieren Sie die AST-Knoten für die Definition von `twice`, die Definition von `f` und den Aufruf `(f 3)`.
> 3.  Warum enthält `CallExpr` als *Callee* einen Ausdruck und nicht nur einen Funktionsnamen?
>
> **Defaultparameter: Welche Aufrufe passen?**
>
> Betrachten Sie:
>
> ``` clojure
> (defn combine ((x:int 10) (y:int)) : int
>     (return (+ x y)))
> ```
>
> Beurteilen Sie `(combine 2 3)`, `(combine 2)` und `(combine)`. Ordnen Sie bei jedem Aufruf vorhandene Argumente von links nach rechts den Parametern zu und markieren Sie anschließend fehlende Werte.
>
> **Funktionswert und Closure lesen**
>
> Gegeben sei:
>
> ``` clojure
> (defn makeAdder ((n:int)) : ((int) -> int)
>     (defn add ((x:int)) : int
>         (return (+ n x)))
>     (return add))
>
> (def addFive : ((int) -> int) (makeAdder 5))
> (addFive 3)
> ((makeAdder 5) 3)
> ```
>
> 1.  Welche Ausdrücke ergeben einen Integer, welche einen Funktionswert?
> 2.  Woher stammen beim Aufruf von `addFive` die Werte für `n` und `x`?
> 3.  Zeichnen Sie die AST-Struktur des letzten Ausdrucks: Welche `CallExpr` ist *Callee* der äußeren `CallExpr`?
>
> **Schleife vs. rekursive Funktion**
>
> Im Skript wurde gezeigt, wie man mit einer rekursiven Funktion die Funktionalität einer `while`-Schleife modellieren kann.
>
> Diskutieren Sie: Welche der beiden Varianten hat welche Auswirkungen auf unsere Pipeline?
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

<blockquote><p><sup><sub><strong>Last modified:</strong> 030dc6b 2026-12-13 lfun: add new screencast (intro)<br></sub></sup></p></blockquote>
