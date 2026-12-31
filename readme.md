# IFM 3.1: Compilerbau (Winter 2026/27)

## Syllabus

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/admin/images/architektur_cb_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/admin/images/architektur_cb.png" width="80%" /></picture></p>

### Kursbeschreibung

Der Compiler ist das wichtigste Werkzeug in der Informatik. In der Königsdisziplin der Informatik schließt sich der Kreis, hier kommen die unterschiedlichen Algorithmen und Datenstrukturen und Programmiersprachenkonzepte zur Anwendung.

In diesem Modul geht es um ein grundlegendes Verständnis für die wichtigsten Konzepte im Compilerbau. Wir schauen uns dazu relevante aktuelle Tools und Frameworks an und setzen diese bei der Erstellung eines kleinen Compiler-Frontends für C++ ein.

### Überblick Modulinhalte

1.  Lexikalische Analyse: Scanner/Lexer
    -   Reguläre Sprachen
    -   Generierung mit ANTLR
2.  Syntaxanalyse: Parser
    -   Kontextfreie Grammatiken (CFG)
    -   LL-Parser (Recursive-Descent-Parser)
    -   Generierung mit ANTLR
3.  Semantische Analyse: Symboltabellen, Name-Resolving, Type-Checking
    -   Namen und Scopes
    -   Typen, Klassen, Polymorphie
4.  Interpreter: AST-Traversierung
5.  C++ als zu verarbeitende Programmiersprache

### Team

-   [BC George](https://www.hsbi.de/minden/ueber-uns/personenverzeichnis/birgit-christina-george)
-   [Carsten Gips](https://www.hsbi.de/minden/ueber-uns/personenverzeichnis/carsten-gips) (Sprechstunde nach Vereinbarung)
-   Alesia Herbertz, Vivien Traue, Jonathan Hauer (Tutor:innen)

### Kursformat

| Vorlesung (2 SWS)            | Praktikum (2 SWS)                       |
|:-----------------------------|:----------------------------------------|
| Mo, 15:45 - 17:15 Uhr (Zoom) | G1: Mi, 11:30 - 13:00 Uhr (Zoom)        |
|                              | G2: Mi, 14:00 - 15:30 Uhr (Zoom)        |
|                              | G3: Mi, 11:30 - 13:00 Uhr (Präsenz H11) |
|                              | G4: Mi, 14:00 - 15:30 Uhr (Präsenz H11) |

Durchführung der Vorlesung als *Flipped Classroom* (Carsten) bzw. als *reguläre Vorlesung* (BC). **Zugangsdaten Zoom siehe [ILIAS](https://www.hsbi.de/elearning/goto.php/crs/1702066)**.

> [!IMPORTANT]
>
> ### Tutorium
>
> -   Montag, 14:00 Uhr (online)
> -   Freitag, 09:45 Uhr (A80)
> -   Freitag, 11:30 Uhr (A80)

### Fahrplan

[Live-Snippets](https://github.com/Compiler-CampusMinden/W26-Live-Coding.git) aus der Vorlesung. Der Code ist nicht weiter aufbereitet und möglicherweise unvollständig oder sogar kaputt - Benutzung auf eigene Gefahr :) (Das Skript ist die Referenz.)

| Monat | Woche vom | Vorlesung (Mo) | Praktikum (Mi) | Edmonton/Minden-Meetings |
|:--|:--|:--------------------------------------|:--------------|:------------|
| Oktober | 12.10 | Orga \|\| [Überblick](lecture/00-intro/overview.md) \| [Sprachen](lecture/00-intro/languages.md) \| [Anwendungen](lecture/00-intro/applications.md) | \- |  |
|  | 19.10. | [Reguläre Sprachen 1](lecture/01-theory/regular1.md) | [B01](homework/sheet01.md) |  |
|  | 26.10. | [Reguläre Sprachen 2](lecture/01-theory/regular2.md) \|\| [CFG](lecture/01-theory/cfg.md) | [B02](homework/sheet02.md) |  |
| November | 02.11. | [LL-Parser (Theorie)](lecture/01-theory/ll-parser.md) | \- (**Extra Sprechstunde 04.11., 13-14 Uhr, online**) | **Di, 03.11., 17:00 - 18:00 Uhr (online): ANTLR + Live-Coding** |
|  | 09.11. | L-Int (Teil 1): [Intro L-Int](lecture/02-lint/01-lint.md) \| [Grammatik](lecture/02-lint/02-grammar.md) \| [Interpreter](lecture/02-lint/03-interpreter.md) | **Station 1** |  |
|  | 16.11. | L-Int (Teil 2): [Lexer](lecture/02-lint/04-lexer.md) \| [RD-Parser](lecture/02-lint/05-rdparser.md) | [B03: C-Int](homework/sheet03-lint.md) |  |
|  | 23.11. | L-Expr: [Intro L-Expr](lecture/03-lexpr/01-lexpr.md) \| [Vorrang](lecture/03-lexpr/02-precedence.md) \| [ANTLR Grammatik](lecture/03-lexpr/03-antlr-grammar.md) \| [ANTLR Visitor](lecture/03-lexpr/04-antlr-visitor.md) | [B04: C-Expr](homework/sheet04-lexpr.md) |  |
| Dezember | 30.11. | L-Var: [Intro L-Var](lecture/04-lvar/01-lvar.md) \| [Nameresolver](lecture/04-lvar/02-resolver.md) \| [Environments und Interpreter](lecture/04-lvar/03-environments.md) \| [Gesamtbild](lecture/04-lvar/04-integration.md) | **Station 2** | **Mo, 30.11., 17:00 - 18:00 Uhr (online): Minden Presentations** |
|  | 07.12. | L-If: [Intro L-If](lecture/05-lif/01-lif.md) \| [Typechecker](lecture/05-lif/02-typechecker.md) | [B05: C-Var](homework/sheet05-lvar.md), [B06: C-If](homework/sheet06-lif.md) | **Mo, 07.12., 17:00 - 18:00 Uhr (online): Edmonton Presentations** |
|  | 14.12. | L-Fun: [Intro L-Fun](lecture/06-lfun/01-lfun.md) \| [Userdefined Funktionen](lecture/06-lfun/02-functions.md) \| [Builtin-Funktionen](lecture/06-lfun/03-builtins.md) | [B06: C-If](homework/sheet06-lif.md), [B07: C-Fun](homework/sheet07-lfun.md) |  |
|  | *21.12.* | **Weihnachtspause** | \- |  |
|  | *28.12.* | **Weihnachtspause** | \- |  |
| Januar | 04.01. | L-Class: [Intro L-Class](lecture/07-lclass/01-class.md) \| [Semantische Analyse](lecture/07-lclass/02-semantics.md) \| [Runtime](lecture/07-lclass/03-runtime.md) | **Station 3** |  |
|  | 11.01. | [L-Inherit](lecture/08-linherit/readme.md) | C-Class, C-Inherit |  |
|  | 18.01. | [L-Self](lecture/09-lself/readme.md) | C-Self, Snake |  |
|  | 25.01. | Rückblick | **Projektvorstellung** (Video) |  |

### Prüfungsform, Note und Credits

**Parcoursprüfung plus Studienleistung (Portfolio)**, 5 ECTS

#### **Studienleistung**: "Portfolio"

Die Studienleistung ist eine unbenotete Leistung und setzt sich aus mehreren Komponenten zusammen:

1.  Pro Person: Teilnahme an **mind. zwei Edmonton/Minden-Terminen** mit aktiver Beteiligung und Abgabe eines ausreichenden **Post Mortems** (pro Meeting, je Person)
    -   Termin 1: Dienstag, 03.11., 17:00 - 18:00 Uhr (online)
    -   Termin 2: Montag, 30.11., 17:00 - 18:00 Uhr (online)
    -   Termin 3: Montag, 07.12., 17:00 - 18:00 Uhr (online)
    -   Abgabe der Post Mortems (s.u.) zu den Edmonton-Meetings jeweils bis Montag 09:00 Uhr in der Folgewoche im [ILIAS](https://www.hsbi.de/elearning/goto.php/exc/1737956)
2.  Pro Team: **Abschluss-Video-Vortrag** zum erfolgreich bearbeiteten **Snake-Mini-Projekt** (letztes Blatt) am Semesterende
    -   Termin: Mittwoch, 27.01., in Praktikumszeit (*Slots werden noch bekannt gegeben*)
    -   Video: 10 Minuten Dauer (pro Team)
    -   Anschließend kurzes Q&A (Fragen zum Snake-Mini-Projekt, pro Team)
    -   Vorführung des Videos und die Q&A findet pro Team statt, Anwesenheit erforderlich
    -   Abgabe des Videos und der Lösung zum Snake-Mini-Projekt bis Montag, 25.01., 09:00 Uhr im [ILIAS](https://www.hsbi.de/elearning/goto.php/exc/1737956)
    -   Teilleistung jeder Person im Team muss erkennbar sein

#### **Gesamtnote**: Parcoursprüfung

Die Modul-Note ergibt sich aus der Leistung in der Parcoursprüfung.

Sie können die Prüfung in der ersten oder in der zweiten Prüfungsphase ablegen. Die Stationen der Parcoursprüfung sind je nach Prüfungsphase unterschiedlich gestaltet und in sich geschlossen (kein Übertrag):

-   **Prüfungsphase I**: **Vier Stationen** (digitale E-Assessments im B40 mit je 30 Minuten Dauer), **beste drei Ergebnisse ergeben die Note**

    -   Station 1: Mittwoch, 11.11., in Praktikumszeit (12:30-13:00, 13:15-13:45, 14:00-14:30)
    -   Station 2: Mittwoch, 02.12., in Praktikumszeit (12:30-13:00, 13:15-13:45, 14:00-14:30)
    -   Station 3: Mittwoch, 06.01., in Praktikumszeit (12:30-13:00, 13:15-13:45)
    -   Station 4: Im ersten Prüfungszeitraum (*Termin wird vom Prüfungsamt bekanntgegeben*)

    [**Überblick Punktestand** (nur erste Prüfungsphase)](https://www.hsbi.de/elearning/goto.php/exc/1767359)

-   **Prüfungsphase II**: **Digitale Klausur** im B40, Dauer 120 Minuten (*Termin wird vom Prüfungsamt bekanntgegeben*), **Klausurergebnis bestimmt die Note**

[**Fragetypen-Demo** im ILIAS](https://www.hsbi.de/elearning/goto.php/tst/1352273)

#### Hinweise

-   Die Parcoursprüfung und die Studienleistung sind zwei unabhängige Prüfungsleistungen und werden separat im CAT angemeldet. Die Studienleistung schaltet die Credits für das Modul frei, die Parcoursprüfung ergibt die Modulnote. Die Studienleistung ist **keine** Vorleistung für die Parcoursprüfung.
-   Die Bearbeitung der Aufgaben erfolgt im Team.
-   Ein Team umfasst 3 Personen.
-   Im Praktikum beginnen wir gemeinsam mit der Bearbeitung der Übungsblätter, diskutieren über Lösungsansätze und erarbeiten Abnahmekriterien. Die Lösung soll anschließend teamweise fertiggestellt werden und kann auf Wunsch im nächsten Praktikum von Ihnen vorgestellt werden.
-   Wir bauen schrittweise über die Übungsblätter hinweg einen Interpreter für einen Mini-C++-Dialekt auf. Sie benötigen diese schrittweise erarbeiteten Bausteine für das erfolgreiche Bearbeiten des Snake-Mini-Projekts (letztes Blatt) und damit das Bestehen der Studienleistung.
-   "Erfolgreiche Bearbeitung" umfasst die Bearbeitung aller Aufgaben im Zusammenhang des Snake-Mini-Projekts. Die intensive Beschäftigung mit den Aufgaben muss erkennbar sein.
-   Die Teilnahme am Praktikum ist freiwillig, wird aber deutlich empfohlen.
-   Eine Bewertung einzelner Übungsblätter findet nicht statt.
-   Die Post Mortems sind pro Edmonton-Meeting und individuell zu erstellen und abzugeben.
-   Das Video zum Snake-Mini-Projekt ist pro Team zu erstellen und einmal abzugeben unter Angabe der Teammitglieder.
-   "Aktive Beteiligung" umfasst Anwesenheit und sachbezogene Beiträge; Anwesenheit/Beteiligung werden dokumentiert.

<!-- -->

-   **Post Mortem**: Jede Person beschreibt individuell(!) die Teilnahme an den Edmonton/Minden-Meetings zurückblickend mit mind. 150 bis max. 400 Wörtern (Nutzlast! Überschriften und Links zählen nicht mit). Gehen Sie dabei aussagekräftig und nachvollziehbar auf folgende Punkte ein:

    1.  **Zusammenfassung**: Was wurde auf dem Meeting besprochen?
    2.  **Details**: Kurze Beschreibung besonders interessanter Aspekte.
    3.  **Reflexion**: Was war der schwierigste Teil? Wie haben Sie dieses Problem gelöst?
    4.  **Reflexion**: Was haben Sie gelernt oder (besser) verstanden?

    Die Post Mortems geben Sie bitte pro Person bis spätestens zur jeweiligen Deadline im [ILIAS](https://www.hsbi.de/elearning/goto.php/exc/1737956) ab.

### Materialien

1.  ["**Crafting Interpreters**"](https://github.com/munificent/craftinginterpreters). Nystrom, R., Genever Benning, 2021. ISBN [978-0-9905829-3-9](https://fhb-bielefeld.digibib.net/openurl?isbn=978-0-9905829-3-9). [Online](https://www.craftinginterpreters.com/).
2.  ["**Introduction to Compiler Design**"](https://doi.org/10.1007/978-3-031-46460-7). Mogensen, T.A., Springer International, 2024. ISBN [978-3-031-46460-7](https://fhb-bielefeld.digibib.net/openurl?isbn=978-3-031-46460-7).

### Förderungen und Kooperationen

#### Kooperation mit University of Alberta, Edmonton (Kanada)

Über das Projekt ["We CAN virtuOWL"](https://www.uni-bielefeld.de/international/profil/netzwerk/alberta-owl/we-can-virtuowl/) der Fachhochschule Bielefeld ist im Frühjahr 2021 eine Kooperation mit der [University of Alberta](https://www.hsbi.de/en/international-office/alberta-owl-cooperation) (Edmonton/Alberta, Kanada) im Modul "Compilerbau" gestartet.

Wir freuen uns, auch in diesem Semester wieder drei gemeinsame Sitzungen für beide Hochschulen anbieten zu können. (Diese Termine werden in englischer Sprache durchgeführt.)

------------------------------------------------------------------------

### LICENSE

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, [this work](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor) by [BC George](https://github.com/bcg7), [Carsten Gips](https://github.com/cagix) and [contributors](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/graphs/contributors) is licensed under [CC BY-SA 4.0](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/blob/master/LICENSE.md). See the [credits](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/blob/master/CREDITS.md) for a detailed list of contributing projects.

<blockquote><p><sup><sub><strong>Last modified:</strong> dda368b 2026-12-31 lecture: add l-class (runtime) (#495)<br></sub></sup></p></blockquote>
