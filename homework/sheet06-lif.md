# Blatt 06: L-If und C-If (Bool, If/Else, Schleifen)

## A6.1: L-If: Typen von Programmen bestimmen (\*)

Bestimmen Sie für die folgenden Programme, ob der Typechecker sie akzeptieren muss.

``` clojure
(if 0
  (def x : int 1))

(times (+ 1 2) (i)
  (+ i 4))

(times true (i)
  i)

(if (== 1 true)
  10)

(if (== true false)
  (def x : int 1)
  (else
    (def y : bool false)))
```

## A6.2: C-If: Bool, Schleifen und Verzweigungen (\*\*)

Wir erweitern C-Var aus dem letzten Übungsblatt zu **C-If**. Unterstützt wird die in dieser Aufgabe festgelegte Mini-C++-Teilmenge: Datentyp `bool` und einige Vergleichsoperatoren, Verzweigungen mit `if`/`else` und verschiedene Schleifen.

> [!TIP]
>
> Nutzen Sie Ihre bestehende **ANTLR-Pipeline** aus C-Var als Ausgangspunkt. Erweitern Sie die ANTLR-Grammatik, leiten Sie den AST-Builder und die übrigen Komponenten zu den entsprechenden C-If-Bausteinen ab und ergänzen Sie die neuen Fälle.

> [!IMPORTANT]
>
> ### Waschzettel: In (Mini-) C++ sieht es so aus ...
>
> | Zweck | L-If (Lispy) | C-If (Mini-C++) |
> |:----------------|:-----------------------------|:-------------------------|
> | Wahrheitswerte | `true`, `false` | `true`, `false` |
> | Typ | `bool` | `bool` |
> | Vergleiche | `(< 4 5)`, `(> 5 2)`, `(== true true)`, `(!= true false)` | `4 < 5`, `5 > 2`, `true == true`, `true != false` |
> | Verzweigung (ohne `else`-Teil) | `(if eform sform+)` | `if (cond) { stmt+ }` |
> | Verzweigung (mit `else`-Teil) | `(if eform sform+ (else sform+))` | `if (cond) { stmt+ } else { stmt+ }` |
> | Schleifen | `(times 5 (i) sform+)` | `int i=0; while (i<5) { stmt+; i=i+1; }` |
> | Schleifen (`for`) | n.a. | `for (int i=0 ; i<5 ; i=i+1) { stmt+ }` |
>
> In C++ können Sie in den Blöcken der Verzweigung oder Schleifen auch mehrere Statements ausführen (wie in Lispy auch). Die `for`-Schleife muss nur in der gezeigten Syntax unterstützt werden: `for (vardecl ; condition ; update) { stmt+ }`, wobei bei der Deklaration der Laufvariablen eine Initialisierung notwendig ist. Die Laufvariable ist nur im Inneren der Schleife sichtbar.

### Schritt 1: C-If ausprobieren

Wir wollen die neuen Features zunächst direkt in C++ ausprobieren.

Schreiben Sie ein C++-Programm `if.cpp` mit dem üblichen `main()`-Block und untersuchen Sie aktiv die neuen Features von Mini-C++. Ergänzen Sie an geeigneten Stellen `std::cout`-Ausgaben, sodass die Werte sichtbar werden.

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren Erwartungen entspricht.

### Schritt 2: C-If-Grammatiken und AST ergänzen

1.  Ergänzen Sie die **konkrete Grammatik** um passende Regeln für die neuen Sprachkonstrukte. Orientieren Sie dabei am Vorgehen im Skript.

    Legen Sie Regeln sowohl für `for`- als auch `while`-Schleifen an.

    **Priorität und Assoziativität**: Wie ist der Vorrang der Vergleichsoperatoren in C++ gegenüber den bereits vorhandenen arithmetischen Operatoren? Wie werden beispielsweise `1 < 2 == 11 > 22` und `1 + 2 < 11 * 22` korrekt geklammert?

2.  Leiten Sie aus der konkreten Grammatik die notwendigen Ergänzungen Ihrer **ANTLR-Grammatik** ab. Berücksichtigen Sie dabei die Vorrangregeln für die Vergleichsoperatoren.

3.  Ergänzen Sie die **abstrakte Grammatik** und leiten Sie daraus die neuen Knotentypen für den AST ab.

    Legen Sie dabei **keinen** eigenen Knoten für `for`-Schleifen an!

4.  Leiten Sie den **AST-Builder** für C-If vom C-Var-AST-Builder ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

    Führen Sie in der `visitXYZ()`-Methode für die `for`-Regel ein *Desugaring* durch und stellen Sie eine geparste `for`-Schleife im AST als `while`-Schleife dar. Achten Sie dabei insbesondere auf den Gültigkeitsbereich der in `for` deklarierten Variable!

### Schritt 3: Nameresolver ableiten und ergänzen

Leiten Sie den Nameresolver für C-If von `NameResolverCvar` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

### Schritt 4: Typechecker erstellen

Schreiben Sie einen Typechecker `TypeCheckerCif` und binden Sie diesen in Ihre C-If-Pipeline ein. In C++ gilt wie in Lispy "**Truthiness**" im booleschen Kontext. Orientieren Sie sich am Vorgehen im Skript. Testen Sie Ihren Code.

### Schritt 5: Interpreter ableiten und ergänzen

Leiten Sie den Interpreter für C-If von `InterpreterCvar` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

## A6.3: Vertiefung: Typechecker (\*\*\*)

Formulieren Sie die Typregel für `times`. Nutzen Sie dabei die Notation $\Gamma \vdash e : \tau$ für Ausdrücke und $\Gamma \vdash s : \texttt{ok}$ für typkorrekte Statements. Achten Sie insbesondere darauf, welchen Typ der Zählerausdruck haben muss und welchen Typ die gebundene Zählvariable besitzt.

------------------------------------------------------------------------

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, this work is licensed under CC BY-SA 4.0.

<blockquote><p><sup><sub><strong>Last modified:</strong> 9dab28e 2026-12-12 homework: fix name of demo program<br></sub></sup></p></blockquote>
