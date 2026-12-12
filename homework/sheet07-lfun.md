# Blatt 07: L-Fun und C-Fun (Funktionen)

## A7.1: L-Fun: Ablauf von Funktionen und Scopes/Closures (\*)

Betrachten Sie das folgende Lispy-Programm:

``` clojure
(defn makeAdder ((x : int)) : ((int) -> int)
    (defn addN ((n : int)) : int
        (return (+ n x)))
    (return addN))

(def addFive : ((int) -> int) (makeAdder 5))
(def addTen  : ((int) -> int) (makeAdder 10))

(+ (addFive 3) (addTen 3))
```

Welchen Wert hat der letzte Ausdruck, und welche Umgebung wird jeweils von `addN` eingefangen?

Erklären Sie die Abläufe im Nameresolver, Typechecker und Interpreter anhand der Implementierungsskizze im Skript. Unterscheiden Sie ausdrücklich zwischen den einmalig aufgebauten Symboltabellen (Resolver-Scopes) und den bei jedem Funktionsaufruf neu erzeugten Interpreter-Environments.

## A7.2: L-Fun: Definition von Builtin-Funktionen (\*\*)

Im Skript wurde `print : int -> void` als native Funktion in die Lispy-Pipeline eingebunden.

Entwerfen Sie eine Funktion mit **mindestens zwei Parametern** und einem **nicht-`void`-Rückgabetyp**. Geben Sie ihre Definition mittels `BuiltinFunDef` an.

Funktioniert Ihr Builtin unmittelbar mit dem im Skript gezeigten Tooling? Unterscheiden Sie dabei zwischen der **Typprüfung des Aufrufs** und der **Java-Implementierung**, die die ausgewerteten `Value`-Objekte verarbeitet. Welche Annahmen muss diese Implementierung über Anzahl und Typen der Argumente machen?

## A7.3: C-Fun: Funktionen in Mini-C++ (\*\*)

Wir erweitern C-If aus dem letzten Übungsblatt zu **C-Fun**. Ausgangspunkt ist Ihre bestehende ANTLR-Pipeline aus C-If.

> [!IMPORTANT]
>
> ### Waschzettel: In (Mini-) C++ sieht es so aus ...
>
> | Zweck | L-Fun (Lispy) | C-Fun (Mini-C++) |
> |:--------------|:-----------------------------|:---------------------------|
> | Funktionsdefinition | `(defn foo ((x:int)) : int  ...)` | `int foo(int x) { ... }` |
> | Rückgabe mit Wert | `(return (+ x 1))` | `return x+1;` |
> | Aufruf als Ausdruck | `(foo 1)` | `foo(1)` |
> | Aufruf als Statement | `(foo 1)` | `foo(1);` |
> | Aufruf über Ausdruck | `((makeAdder 5) 3)` | n.a. |
> | Funktion ohne Rückgabewert | `: void` | `void` |
> | Funktionen und Scopes | `definition scope <- parameter scope <- function body scope` | `global scope <- parameter scope <- function body scope` |
> | Defaultparameter | `(defn f ((x:int 42) (y:int)) : int  ...)` | n.a. |
> | Hoisting | für Funktionen, pro Scope | **für Funktionen, globaler Scope** |
> | Funktionswerte und Closures | `(def a : ((int) -> int) foo)  (a 3)` | n.a. |
> | Rekursive Funktionen | `(defn bar (()) : void  (bar))` | `void bar() { bar(); }` |
> | Native Funktion (Ausgabe) | `(print 42)` | `print_int(42);` |
>
> Für C-Fun gelten in Anlehnung an echtes C++ folgende Festlegungen; Abweichungen von C++ sind unten erläutert:
>
> -   **Funktionsdefinitionen** stehen ausschließlich auf **oberster Programmebene**.
> -   Funktionen haben null oder mehr Parameter der bereits unterstützten Typen.
> -   **Aufrufe** erfolgen ausschließlich über einen **Funktionsnamen**.
> -   C-Fun unterstützt **weder Defaultargumente noch Closures oder Lambdas**.
> -   C-Fun kennt **keine Funktionswerte** - Aufrufe können nicht über eine Variable mit Funktionswert und nicht über einen beliebigen Callee-Ausdruck erfolgen.
> -   **Funktionsdefinitionen** werden auf **oberster Ebene gehoistet**. Deshalb sind gegenseitige Aufrufe ohne Vorwärtsdeklaration in C-Fun zulässig.
> -   `return` mit Ausdruck ist in Funktionen mit Rückgabewert zulässig. Eine `void`-Funktion endet am Ende ihres Körpers.
> -   `print_int : int -> void` steht als native Funktion zur Ausgabe von Integern auf der Konsole zur Verfügung.
>
> **Abgrenzung zu echtem C++**:
>
> C++ unterstützt Defaultargumente. Beim Aufruf können nur Argumente **am Ende der Argumentliste** weggelassen werden, sofern für diese Defaults verfügbar sind. C-Fun/Mini-C++ verzichtet zur Vereinfachung darauf.
>
> In C++ werden Closures über spezielle Sprachmittel wie Lambdas oder Funktionsobjekte realisiert. Zur Vereinfachung lassen wir dieses Feature in C-Fun/Mini-C++ weg.
>
> Eine `void`-Funktion endet durch Erreichen des Körperendes; `return;` (ohne Ausdruck) wird in C-Fun nicht unterstützt.
>
> **Wichtig**: **In echtem C++ gibt es *kein* Hoisting!** C++ unterscheidet zwischen Deklaration und Definition. Eine Funktion muss vor ihrer Verwendung mindestens deklariert sein; ihre Definition darf später folgen. Dafür kann man eine "Vorwärtsdeklaration" (*forward declaration*) verwenden. Beispiel mit der Vorwärtsdeklarierung der Funktion `bar()`, die vor ihrer Definition durch `foo()` aufgerufen wird:
>
> ``` cpp
> int bar(int);               // forward declaration for bar()
>
> int foo(int n) {
>     if (n == 0) {
>         return 0;
>     } else {
>         return bar(n-1);
>     }
> }
>
> int bar(int n) {
>     if (n == 0) {
>         return 1;
>     } else {
>         return foo(n-1);
>     }
> }
> ```
>
> Damit unsere Mini-C++-Toolchain nicht zu komplex wird, werden wir **abweichend** vom echten C++ **Hoisting für Funktionen im globalen Scope** benutzen. Damit entfällt in Mini-C++ der Bedarf für Vorwärtsdeklarationen - gleichzeitig ist nicht mehr jedes Programm in Mini-C++ kompatibel mit dem echten C++.
>
> Unser Mini-C++ bekommt eine native Funktion `print_int : int -> void` analog zum Beispiel im Skript.

### Schritt 1: C-Fun ausprobieren

Wir wollen die neuen Features zunächst direkt in C++ ausprobieren.

Schreiben Sie ein C++-Programm `fun.cpp` mit dem üblichen `main()`-Block und untersuchen Sie aktiv die neuen Features von Mini-C++. Ergänzen Sie an geeigneten Stellen `std::cout`-Ausgaben, sodass die Werte sichtbar werden.

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren Erwartungen entspricht.

### Schritt 2: C-Fun-Grammatiken und AST ergänzen

1.  Ergänzen Sie die **konkrete Grammatik** um passende Regeln für die neuen Sprachkonstrukte. Orientieren Sie sich dabei am Vorgehen im Skript.

2.  Leiten Sie aus der konkreten Grammatik die notwendigen Ergänzungen Ihrer **ANTLR-Grammatik** ab.

3.  Ergänzen Sie die **abstrakte Grammatik** und leiten Sie daraus die neuen Knotentypen für den AST ab.

4.  Leiten Sie den **AST-Builder** für C-Fun vom C-If-AST-Builder ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

### Schritt 3: Nameresolver ableiten und ergänzen

Leiten Sie den Nameresolver für C-Fun von `NameResolverCif` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

### Schritt 4: Typechecker ableiten und ergänzen

Leiten Sie den Typechecker für C-Fun von `TypeCheckerCif` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

### Schritt 5: Interpreter ableiten und ergänzen

Leiten Sie den Interpreter für C-Fun von `InterpreterCif` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

## A7.4: Vertiefung: Funktionen als Argumente (\*\*\*)

In L-Fun sind Funktionen Werte. Im Skript wurde gezeigt, wie man Funktionen an Variablen bindet und aus einer Funktion zurückgibt. Untersuchen Sie nun, wie eine Funktion **als Argument** an eine andere Funktion übergeben wird.

1.  Schreiben Sie ein kurzes L-Fun-Programm mit einer Funktion `applyTwice()`, die eine Funktion vom Typ `((int) -> int)` und einen Integer entgegennimmt. Sie soll die übergebene Funktion zweimal hintereinander anwenden und das Ergebnis zurückgeben.
2.  Übergeben Sie `applyTwice()` einmal eine benannte Funktion und einmal eine Closure. Geben Sie für beide Aufrufe das erwartete Ergebnis an.
3.  Skizzieren Sie für diese Aufrufe den relevanten AST, die Typprüfung des Funktionsparameters und die Environment-Kette beim Ausführen.
4.  Erläutern Sie, warum der Typechecker in unserer Lispy-Implementierung beim Aufruf über den Parameter keine Defaultparameter der übergebenen Funktion nutzen kann.

## A7.5: Vertiefung: Eine REPL für den Interpreter bauen (\*\*\*)

Eine REPL (Read-Eval-Print-Loop) ist ein Interpreter, der einen Prompt ausgibt, eine Eingabe einliest, diese parst, prüft und interpretiert, anschließend das Ergebnis ausgibt und danach wieder einen Prompt ausgibt.

Schreiben Sie nun für Ihren C-Fun-Interpreter eine einfache REPL.

<details>

Sie können einen Prompt ausgeben und die Eingabe als String einlesen mit `String line = IO.readln("> ");`. Diesen String sollten Sie um etwaige Leerzeichen am Anfang und Ende bereinigen (Methoden in der Klasse `String`). Dann können Sie diese Eingabe in Ihre C-Fun-Pipeline stecken (Lexer/Parser/AST/Nameresolver/Typechecker/Interpreter) und das Ergebnis mit `IO.println()` wieder ausgeben.

Da der Interpreter ein `Value` liefert, bietet es sich an, eine Art Pretty-Printing für `Value` zu definieren. Dies kann beispielsweise eine Hilfsmethode an geeigneter Stelle sein:

``` java
private static String pretty(Value v) {
    return switch (v) {
        case IntVal(var val) -> String.valueOf(val);
        case BoolVal(var val) -> String.valueOf(val);
        case UnitVal _ -> "void";
        // ...
        default -> v.toString();
    };
}
```

Wenn Sie eng dem Code im Skript gefolgt sind, wirft Ihre Pipeline bei Problemen sofort eine Exception. Damit die REPL dabei nicht beendet wird, sollten Sie um den Aufruf der Pipeline ein `try`/`catch` legen und bei Fehlern diese ausgeben und dann einfach weiter in der Schleife auf die nächste Eingabe warten.

Sorgen Sie dafür, dass Ihr Sidetable-Objekt zu Beginn einmal mit dem Prelude initialisiert wird. Danach landen alle ohne Fehler verarbeiteten Eingaben in den passenden Scopes und Environments. Überlegen Sie, was nach einem Fehler mit bereits vorgenommenen Änderungen am globalen Zustand geschieht/geschehen soll. Letztlich "sitzen" Sie am Prompt immer im globalen Scope, das sollte für Mini-C++ gut passen (nur im globalen Scope werden in Mini-C++/C-Fun Funktionen definiert).

Eine interessante Stelle ist: Wie erkennen Sie, dass eine Eingabe vollständig ist? Insbesondere bei mehrzeiligen Eingaben (Kontrollfluss, Funktionsdefinitionen) kommt `IO.readln()` nach jedem `Enter` zurück mit der eingelesenen Zeile. Wenn die Eingabe noch nicht fertig ist, sollten Sie einen Hilfsprompt ausgeben (damit der User erkennt, dass es weitergeht) und die nächsten Eingaben mit dazu nehmen. Zum Sammeln der Zeilen können Sie einen `StringBuilder` gut nutzen. Erst, wenn die Eingabe abgeschlossen ist, wandeln Sie den Inhalt des `StringBuilder` in einen `String` um und übergeben ihn der Pipeline. In Lispy ist es relativ einfach, das Ende der Eingabe zu erkennen: Zu jeder öffnenden Klammer muss es auch eine schließende Klammer geben, d.h. im einfachsten Fall zählt man die Klammern im Eingabestring mit und interpretiert die Eingabe, wenn die Differenz zwischen öffnenden Klammern und schließenden Klammern verschwindet. Im Mini-C++ ist das etwas anspruchsvoller. Schauen Sie sich dazu Ihre konkrete Syntax einmal genauer an: An welchen Stellen können Sie erkennen, dass ein Statement vollständig sein muss? Woran erkennen Sie komplexere Gebilde, die als gesamtes Konstrukt verarbeitet werden müssen? Das bloße Zählen von `;` und Klammern wird in Mini-C++ nicht immer genügen; gleichzeitig wollen Sie noch nicht die Arbeit des Parsers übernehmen. Überlegen Sie sich eine geeignete Heuristik, damit Sie auch Funktionsdefinitionen "unfallfrei" einlesen können.

Und definieren Sie sich eine spezielle Eingabe wie `:wq` o.ä., mit der sich Ihre REPL sauber verabschiedet.

</details>

------------------------------------------------------------------------

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, this work is licensed under CC BY-SA 4.0.

<blockquote><p><sup><sub><strong>Last modified:</strong> 91b8826 2026-12-12 lfun: its repl time (sheet07)<br></sub></sup></p></blockquote>
