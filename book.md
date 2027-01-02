# IFM 3.1: Compilerbau (Winter 2026/27)

<a id="id-da39a3ee5e6b4b0d3255bfef95601890afd80709"></a>

## Syllabus

### Syllabus

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/admin/images/architektur_cb_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/admin/images/architektur_cb.png" width="80%" /></picture></p>

#### Kursbeschreibung

Der Compiler ist das wichtigste Werkzeug in der Informatik. In der Königsdisziplin der Informatik schließt sich der Kreis, hier kommen die unterschiedlichen Algorithmen und Datenstrukturen und Programmiersprachenkonzepte zur Anwendung.

In diesem Modul geht es um ein grundlegendes Verständnis für die wichtigsten Konzepte im Compilerbau. Wir schauen uns dazu relevante aktuelle Tools und Frameworks an und setzen diese bei der Erstellung eines kleinen Compiler-Frontends für C++ ein.

#### Überblick Modulinhalte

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

#### Team

-   [BC George](https://www.hsbi.de/minden/ueber-uns/personenverzeichnis/birgit-christina-george)
-   [Carsten Gips](https://www.hsbi.de/minden/ueber-uns/personenverzeichnis/carsten-gips) (Sprechstunde nach Vereinbarung)
-   Alesia Herbertz, Vivien Traue, Jonathan Hauer (Tutor:innen)

#### Kursformat

| Vorlesung (2 SWS)            | Praktikum (2 SWS)                       |
|:-----------------------------|:----------------------------------------|
| Mo, 15:45 - 17:15 Uhr (Zoom) | G1: Mi, 11:30 - 13:00 Uhr (Zoom)        |
|                              | G2: Mi, 14:00 - 15:30 Uhr (Zoom)        |
|                              | G3: Mi, 11:30 - 13:00 Uhr (Präsenz H11) |
|                              | G4: Mi, 14:00 - 15:30 Uhr (Präsenz H11) |

Durchführung der Vorlesung als *Flipped Classroom* (Carsten) bzw. als *reguläre Vorlesung* (BC). **Zugangsdaten Zoom siehe [ILIAS](https://www.hsbi.de/elearning/goto.php/crs/1702066)**.

> [!IMPORTANT]
>
> #### Tutorium
>
> -   Montag, 14:00 Uhr (online)
> -   Freitag, 09:45 Uhr (A80)
> -   Freitag, 11:30 Uhr (A80)

#### Fahrplan

[Live-Snippets](https://github.com/Compiler-CampusMinden/W26-Live-Coding.git) aus der Vorlesung. Der Code ist nicht weiter aufbereitet und möglicherweise unvollständig oder sogar kaputt - Benutzung auf eigene Gefahr :) (Das Skript ist die Referenz.)

| Monat | Woche vom | Vorlesung (Mo) | Praktikum (Mi) | Edmonton/Minden-Meetings |
|:---|:---|:------------------------------------|:--------------|:------------|
| Oktober | 12.10 | Orga \|\| [Überblick](#id-1df70a478502c95d7f7d1fa78f328a16640b3907) \| [Sprachen](#id-55cceb8d95eb4d3a67a6a18eb0e778b5695106a3) \| [Anwendungen](#id-315c4a6ad46ecd3cdd06bff39540497383b62904) | \- |  |
|  | 19.10. | [Reguläre Sprachen 1](#id-cb0be27b07154b726b38212279070d854085a4f8) | [B01](#id-6f673c2e093cdfc53b1f78baef11fd06cc8aa415) |  |
|  | 26.10. | [Reguläre Sprachen 2](#id-e6527ca4572a4752c431b91119c87d78fa032789) \|\| [CFG](#id-7c0e930dad216729eeb1545678306ab9f0d6a57b) | [B02](#id-0db349230022c35e045dc3b052a4faea50fe5f40) |  |
| November | 02.11. | [LL-Parser (Theorie)](#id-9aa1932181298bc40b56bb55a0bf53edf1c3aa88) | \- (**Extra Sprechstunde 04.11., 13-14 Uhr, online**) | **Di, 03.11., 17:00 - 18:00 Uhr (online): ANTLR + Live-Coding** |
|  | 09.11. | L-Int (Teil 1): [Intro L-Int](#id-92efa03f813e51c04582d54092121544fac6d2f6) \| [Grammatik](#id-5b9897e3373f2ab9cb2db150c803f2e2f79b5bc5) \| [Interpreter](#id-d8a55d89d69aa672b84f607d0f4d791de1cb29a3) | **Station 1** |  |
|  | 16.11. | L-Int (Teil 2): [Lexer](#id-ace9fbbfab20407167957763e345b4cb8130dc1b) \| [RD-Parser](#id-ebe1e096694731fb5532fdd9572b900a699e7eaf) | [B03: C-Int](#id-c6885788e4bb28c92d66417730e18408254766a3) |  |
|  | 23.11. | L-Expr: [Intro L-Expr](#id-9fb6f7eb249b8f4638db93995fb9ed91174500e2) \| [Vorrang](#id-3b77e4be5a2314d1b8ca4913379e49498c040ad0) \| [ANTLR Grammatik](#id-2e5ecf5bc552fd7f2cdf3903747b45e30328286a) \| [ANTLR Visitor](#id-f47140a0e1424b798887e57fe5e33325a47a4010) | [B04: C-Expr](#id-0f8d2eb5b0660d6fee0e550d3ec7fd7710efc45f) |  |
| Dezember | 30.11. | L-Var: [Intro L-Var](#id-8007b683876fb3de06cd40faef7a5473c054bd93) \| [Nameresolver](#id-9654002d37c46a4a096ab46b015056812e7cdfd4) \| [Environments und Interpreter](#id-6fbe930997449265a9d599ec2ac6a27c02d3a9d8) \| [Gesamtbild](#id-66f5b6de521db28f066c73c170b61741af8a0710) | **Station 2** | **Mo, 30.11., 17:00 - 18:00 Uhr (online): Minden Presentations** |
|  | 07.12. | L-If: [Intro L-If](#id-9eafa3f505cf41b64d23b75ef71eef7e2494b651) \| [Typechecker](#id-07438d629c3bc124985685b869a1bcab14bfac3d) | [B05: C-Var](#id-98118cc81d6a530ca49ad4f799cdefcae735a708), [B06: C-If](#id-a5500f88117058f00686dab12ad71c93a04aec4a) | **Mo, 07.12., 17:00 - 18:00 Uhr (online): Edmonton Presentations** |
|  | 14.12. | L-Fun: [Intro L-Fun](#id-2efe2ca50af3059d94304cd3b016e24e7872253a) \| [Userdefined Funktionen](#id-f35bd010b261e482dccf005b4e13b6ada89e6460) \| [Builtin-Funktionen](#id-d43ede5eb113949b2708f90d8eb0058561ddb19c) | [B06: C-If](#id-a5500f88117058f00686dab12ad71c93a04aec4a), [B07: C-Fun](#id-b865d67651b916d9b6ac96b25d4af778e48bef50) |  |
|  | *21.12.* | **Weihnachtspause** | \- |  |
|  | *28.12.* | **Weihnachtspause** | \- |  |
| Januar | 04.01. | L-Class: [Intro L-Class](#id-9af2bf218266c671f8fa2a9dc963204fb10ddc42) \| [Semantische Analyse](#id-bf0a1c0d3dcb0ca49b13664e2ead35681c78ceb3) \| [Runtime](#id-e3a17e6c4a52e14da1b31f4e72cf2f08b8fdb65d) | **Station 3** |  |
|  | 11.01. | [L-Inherit](#id-19c98c0c74958c63b88445f7d53a44f314a603cd) | C-Class, C-Inherit |  |
|  | 18.01. | [L-Self](#id-6d845692d09d49d96e2c03493d4e812a0d48d712) | C-Self, Snake |  |
|  | 25.01. | Rückblick | **Projektvorstellung** (Video) |  |

#### Prüfungsform, Note und Credits

**Parcoursprüfung plus Studienleistung (Portfolio)**, 5 ECTS

##### **Studienleistung**: "Portfolio"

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

##### **Gesamtnote**: Parcoursprüfung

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

##### Hinweise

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

#### Materialien

1.  ["**Crafting Interpreters**"](https://github.com/munificent/craftinginterpreters). Nystrom, R., Genever Benning, 2021. ISBN [978-0-9905829-3-9](https://fhb-bielefeld.digibib.net/openurl?isbn=978-0-9905829-3-9). [Online](https://www.craftinginterpreters.com/).
2.  ["**Introduction to Compiler Design**"](https://doi.org/10.1007/978-3-031-46460-7). Mogensen, T.A., Springer International, 2024. ISBN [978-3-031-46460-7](https://fhb-bielefeld.digibib.net/openurl?isbn=978-3-031-46460-7).

#### Förderungen und Kooperationen

##### Kooperation mit University of Alberta, Edmonton (Kanada)

Über das Projekt ["We CAN virtuOWL"](https://www.uni-bielefeld.de/international/profil/netzwerk/alberta-owl/we-can-virtuowl/) der Fachhochschule Bielefeld ist im Frühjahr 2021 eine Kooperation mit der [University of Alberta](https://www.hsbi.de/en/international-office/alberta-owl-cooperation) (Edmonton/Alberta, Kanada) im Modul "Compilerbau" gestartet.

Wir freuen uns, auch in diesem Semester wieder drei gemeinsame Sitzungen für beide Hochschulen anbieten zu können. (Diese Termine werden in englischer Sprache durchgeführt.)

------------------------------------------------------------------------

#### LICENSE

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, [this work](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor) by [BC George](https://github.com/bcg7), [Carsten Gips](https://github.com/cagix) and [contributors](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/graphs/contributors) is licensed under [CC BY-SA 4.0](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/blob/master/LICENSE.md). See the [credits](https://github.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/blob/master/CREDITS.md) for a detailed list of contributing projects.

<a id="id-af09e2fcaf4589921086150d991647b7b52abd03"></a>

## Vorlesungsunterlagen

<a id="id-352b1e776856b1ada7109fc42e5a89b3d7f98605"></a>

### Überblick

Was ist ein Compiler? Welche Bausteine lassen sich identifizieren, welche Aufgaben haben diese?

<a id="id-1df70a478502c95d7f7d1fa78f328a16640b3907"></a>

#### Struktur eines Compilers

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Compiler übersetzen (formalen) Text in ein anderes Format.
>
> Typischerweise kann man diesen Prozess in verschiedene Stufen/Phasen einteilen. Dabei verarbeitet jede Phase den Output der vorangegangenen Phase und erzeugt ein (kompakteres) Ergebnis, welches an die nächste Phase weitergereicht wird. Dabei nimmt die Abstraktion von Stufe zu Stufe zu: Der ursprüngliche Input ist ein Strom von Zeichen, daraus wird ein Strom von Wörtern (Token), daraus ein Baum (Parse Tree), Zwischencode (IC), ...
>
> <p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/architektur_cb_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/architektur_cb.png"  /></picture></p>
>
> Die gezeigten Phasen werden traditionell unterschieden. Je nach Aufgabe können verschiedene Stufen zusammengefasst werden oder sogar gar nicht auftreten.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/Fubh-W3uN48)\], \[[HSBI](https://www.hsbi.de/medienportal/album/video/cb-struktur-eines-compilers/457e730cef493e2ecc643113be3c4f91/253)\]
>
> </details>

##### Sprachen verstehen, Texte transformieren

> The cat runs quickly.

=\> Struktur? Bedeutung?

Wir können hier (mit steigender Abstraktionsstufe) unterscheiden:

-   Sequenz von Zeichen

-   Wörter: Zeichenketten mit bestimmten Buchstaben, getrennt durch bestimmte andere Zeichen; Wörter könnten im Wörterbuch nachgeschlagen werden

-   Sätze: Anordnung von Wörtern nach einer bestimmten Grammatik, Grenze: Satzzeichen

    Hier (vereinfacht): Ein Satz besteht aus Subjekt und Prädikat. Das Subjekt besteht aus einem oder keinen Artikel und einem Substantiv. Das Prädikat besteht aus einem Verb und einem oder keinem Adverb.

-   Sprache: Die Menge der in einer Grammatik erlaubten Sätze

##### Compiler: Big Picture

<p align="center"><img src="https://raw.githubusercontent.com/munificent/craftinginterpreters/refs/heads/main/site/image/a-map-of-the-territory/mountain.png" width="80%" /></p>

Quelle: [A Map of the Territory (mountain.png)](https://github.com/munificent/craftinginterpreters/blob/master/site/image/a-map-of-the-territory/mountain.png) by [Bob Nystrom](https://github.com/munificent) on Github.com ([MIT](https://github.com/munificent/craftinginterpreters/blob/master/LICENSE))

**Begriffe und Phasen**

Die obige Bergsteige-Metapher kann man in ein nüchternes Ablaufdiagramm mit verschiedenen Stufen und den zwischen den Stufen ausgetauschten Artefakten übersetzen:

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/architektur_cb_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/architektur_cb.png" width="70%" /></picture></p>

###### Frontend, Analyse

Die ersten Stufen eines Compilers, die mit der **Analyse** des Inputs beschäftigt sind. Dies sind in der Regel der Scanner, der Parser und die semantische Analyse.

-   Scanner, Lexer, Tokenizer, Lexikalische Analyse

    Zerteilt den Zeichenstrom in eine Folge von Wörtern. Mit regulären Ausdrücken kann definiert werden, was Klassen gültiger Wörter ("Token") sind. Ein Token hat i.d.R. einen Namen und einen Wert.

-   Parser, Syntaxanalyse

    Der Parser erhält als Eingabe die Folge der Token und versucht mit Hilfe einer Grammatik zu bestimmen, ob es sich bei der Tokensequenz um gültige Sätze im Sinne der Grammatik handelt. Hier gibt es viele Algorithmen, die im Wesentlichen in die Klassen "top-down" und "bottom-up" fallen.

-   Semantische Analyse, Kontexthandling

    In den vorigen Stufen wurde eher lokal gearbeitet. Hier wird über den gesamten Baum und die Symboltabelle hinweg geprüft, ob beispielsweise Typen korrekt verwendet wurden, in welchen Scope ein Name gehört etc. Mit diesen Informationen wird der AST angereichert.

-   Symboltabellen

    Datenstrukturen, um Namen, Werte, Scopes und weitere Informationen zu speichern. Die Symboltabellen werden vor allem beim Parsen befüllt und bei der semantischen Analyse gelesen, aber auch der Lexer benötigt u.U. diese Informationen.

###### Backend, Synthese

Die hinteren Stufen eines Compilers, die mit der **Synthese** der Ausgabe beschäftigt sind. Dies sind in der Regel verschiedene Optimierungen und letztlich die Code-Generierung

-   Codegenerierung

    Erzeugung des Zielprogramms aus der (optimierten) Zwischendarstellung. Dies ist oft Maschinencode, kann aber auch C-Code oder eine andere Ziel-Sprache sein.

-   Optimierung

    Diverse Maßnahmen, um den resultierenden Code kleiner und/oder schneller zu gestalten.

-   Symboltabellen

    Datenstrukturen, um Namen, Werte, Scopes und weitere Informationen zu speichern. Die Symboltabellen werden vor allem beim Parsen befüllt und bei der semantischen Analyse gelesen, aber auch der Lexer benötigt u.U. diese Informationen.

###### Weitere Begriffe

-   Parse Tree, Concrete Syntax Tree

    Repräsentiert die Struktur eines Satzes, wobei jeder Knoten dem Namen einer Regel der Grammatik entspricht. Die Blätter bestehen aus den Token samt ihren Werten.

-   AST, (Abstract) Syntax Tree

    Vereinfachte Form des Parse Tree, wobei der Bezug auf die Element der Grammatik (mehr oder weniger) weggelassen wird.

-   Annotierter AST

    Anmerkungen am AST, die für spätere Verarbeitungsstufen interessant sein könnten: Typ-Informationen, Optimierungsinformationen, ...

-   Zwischen-Code, IC

    Zwischensprache, die abstrakter ist als die dem AST zugrunde liegenden Konstrukte der Ausgangssprache. Beispielsweise könnten `while`-Schleifen durch entsprechende Label und Sprünge ersetzt werden. Wie genau dieser Zwischen-Code aussieht, muss der Compilerdesigner entscheiden. Oft findet man den Assembler-ähnlichen "3-Adressen-Code".

-   Sprache

    Eine Sprache ist eine Menge gültiger Sätze. Die Sätze werden aus Wörtern gebildet, diese wiederum aus Zeichenfolgen.

-   Grammatik

    Eine Grammatik beschreibt formal die Syntaxregeln für eine Sprache. Jede Regel in der Grammatik beschreibt dabei die Struktur eines Satzes oder einer Phrase.

##### Lexikalische Analyse: Wörter ("*Token*") erkennen

Die lexikalische Analyse (auch *Scanner* oder *Lexer* oder *Tokenizer* genannt) zerteilt den Zeichenstrom in eine Folge von Wörtern ("*Token*"). Die geschieht i.d.R. mit Hilfe von *regulären Ausdrücken*.

Dabei müssen unsinnige/nicht erlaubte Wörter erkannt werden.

Überflüssige Zeichen (etwa Leerzeichen) werden i.d.R. entfernt.

    sp = 100;

    <ID, sp>, <OP, =>, <INT, 100>, <SEM>

*Anmerkung*: In der obigen Darstellung werden die Werte der Token ("*Lexeme*") zusammen mit den Token "gespeichert". Alternativ können die Werte der Token auch direkt in der Symboltabelle gespeichert werden und in den Token nur der Verweis auf den jeweiligen Eintrag in der Tabelle.

##### Syntaxanalyse: Sätze erkennen

In der Syntaxanalyse (auch *Parser* genannt) wird die Tokensequenz in gültige Sätze unterteilt. Dazu werden in der Regel *kontextfreie Grammatiken* und unterschiedliche Parsing-Methoden (*top-down*, *bottom-up*) genutzt.

Dabei müssen nicht erlaubte Sätze erkannt werden.

    <ID, sp>, <OP, =>, <INT, 100>, <SEM>

``` lex
statement : assign SEM ;
assign : ID OP INT ;
```

                       statement                  =
                       /       \                 / \
                   assign      SEM             sp  100
                 /   |   \      |
               ID    OP  INT    ;
               |     |    |
               sp    =   100

Mit Hilfe der Produktionsregeln der Grammatik wird versucht, die Tokensequenz zu erzeugen. Wenn dies gelingt, ist der Satz (also die Tokensequenz) ein gültiger Satz im Sinne der Grammatik. Dabei sind die Token aus der lexikalischen Analyse die hier betrachteten Wörter!

Dabei entsteht ein sogenannter *Parse-Tree* (oder auch "*Syntax Tree*"; in der obigen Darstellung der linke Baum). In diesen Bäumen spiegeln sich die Regeln der Grammatik wider, d.h. zu einem Satz kann es durchaus verschiedene Parse-Trees geben.

Beim *AST* ("*Abstract Syntax Tree*") werden die Knoten um alle später nicht mehr benötigten Informationen bereinigt (in der obigen Darstellung der rechte Baum).

*Anmerkung*: Die Begriffe werden oft nicht eindeutig verwendet. Je nach Anwendung ist das Ergebnis des Parsers ein AST oder ein Parse-Tree.

*Anmerkung*: Man könnte statt `OP` auch etwa ein `ASSIGN` nutzen und müsste dann das "`=`" nicht extra als Inhalt speichern, d.h. man würde die Information im Token-Typ kodieren.

##### Vorschau: Parser implementieren

``` lex
stat : assign | ifstat | ... ;
assign : ID '=' expr ';' ;
```

``` java
void stat() {
    switch (<<current token>>) {
        case ID : assign(); break;
        case IF : ifstat(); break;
        ...
        default : <<raise exception>>
    }
}
void assign() {
    match(ID);
    match('=');
    expr();
    match(';');
}
```

Der gezeigte Parser ist ein sogenannter "LL(1)"-Parser und geht von oben nach unten vor, d.h. ist ein Top-Down-Parser.

Nach dem Betrachten des aktuellen Tokens wird entschieden, welche Alternative vorliegt und in die jeweilige Methode gesprungen.

Die `match()`-Methode entspricht dabei dem Erzeugen von Blättern, d.h. hier werden letztlich die Token der Grammatik erkannt.

##### Semantische Analyse: Bedeutung erkennen

In der semantischen Analyse (auch *Context Handling* genannt) wird der AST zusammen mit der Symboltabelle geprüft. Dabei spielen Probleme wie Scopes, Namen und Typen eine wichtige Rolle.

Die semantische Analyse ist direkt vom Programmierparadigma der zu übersetzenden Sprache abhängig, d.h. müssen wir beispielsweise das Konzept von Klassen verstehen?

Als Ergebnis dieser Phase entsteht typischerweise ein *annotierter AST*.

``` c
{
    int x = 42;
    {
        int x = 7;
        x += 3;    // ???
    }
}
```

                                                  = {type: real, loc: tmp1}
    sp = 100;                                    / \
                                                /   \
                                              sp     inttofloat
                                      {type: real,       |
                                       loc: var b}      100

##### Zwischencode generieren

Aus dem annotierten AST wird in der Regel ein Zwischencode ("*Intermediate Code*", auch "IC") generiert. oft findet man hier den Assembler-ähnlichen "3-Adressen-Code", in manchen Compilern wird als IC aber auch der AST selbst genutzt.

                     = {type: real, loc: tmp1}
                    / \
                   /   \
                 sp     inttofloat
         {type: real,       |
          loc: var b}      100

=\> `t1 = inttofloat(100)`

##### Code optimieren

An dieser Stelle verlassen wir das Compiler-Frontend und begeben uns in das sogenannte *Backend*. Die Optimierung des Codes kann sehr unterschiedlich ausfallen, beispielsweise kann man den Zwischencode selbst optimieren, dann nach sogenanntem "Targetcode" übersetzen und diesen weiter optimieren, bevor das Ergebnis im letzten Schritt in Maschinencode übersetzt wird.

Die Optimierungsphase ist sehr stark abhängig von der Zielhardware. Hier kommen fortgeschrittene Mengen- und Graphalgorithmen zur Anwendung. Die Optimierung stellt den wichtigsten Teil aktueller Compiler dar.

Aus zeitlichen und didaktischen Gründen werden wir in dieser Veranstaltung den Fokus auf die Frontend-Phasen legen und die Optimierung nur grob streifen.

`t1 = inttofloat(100)` =\> `t1 = 100.0`

`x = y*0;` =\> `x = 0;`

##### Code generieren

-   Maschinencode:

    ``` gnuassembler
    STD  t1, 100.0
    ```

<!-- -->

-   Andere Sprache:
    -   Bytecode
    -   C
    -   ...

##### Probleme

    5*4+3

**AST**?

Problem: Vorrang von Operatoren

-   Variante 1: `+(*(5, 4), 3)`
-   Variante 2: `*(5, +(4, 3))`

``` lex
stat : expr ';'
     | ID '(' ')' ';'
     ;
expr : ID '(' ')'
     | INT
     ;
```

##### Wrap-Up

-   Compiler übersetzen Text in ein anderes Format

<!-- -->

-   Typische Phasen:
    1.  Lexikalische Analyse
    2.  Syntaxanalyse
    3.  Semantische Analyse
    4.  Generierung von Zwischencode
    5.  Optimierung des (Zwischen-) Codes
    6.  Codegenerierung

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> -   Aho u. a. ([2023](#ref-Aho2023)): Kapitel 1 Introduction
> -   Grune u. a. ([2012](#ref-Grune2012)): Kapitel 1 Introduction
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann die Struktur eines Compilers und die verschiedenen Phasen und deren Aufgaben erklären
>
> </details>

<a id="id-55cceb8d95eb4d3a67a6a18eb0e778b5695106a3"></a>

#### Bandbreite der Programmiersprachen

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Am Beispiel des Abzählreims "99 Bottles of Beer" werden (ganz kurz) verschiedene Programmiersprachen betrachtet. Jede der Sprachen hat ihr eigenes Sprachkonzept (Programmierparadigma) und auch ein eigenes Typ-System sowie ihre eigene Strategie zur Speicherverwaltung und Abarbeitung.
>
> Auch wenn die Darstellung längst nicht vollständig ist, macht sie doch deutlich, dass Compiler teilweise sehr unterschiedliche Konzepte "verstehen" müssen.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/cluS9modzDk)\], \[[HSBI](https://www.hsbi.de/medienportal/album/video/cb-bandbreite-der-programmiersprachen/b355504c34965b385cd2348611418e55/253)\]
>
> </details>

##### 99 Bottles of Beer

> 99 bottles of beer on the wall, 99 bottles of beer. Take one down and pass it around, 98 bottles of beer on the wall.
>
> 98 bottles of beer on the wall, 98 bottles of beer. Take one down and pass it around, 97 bottles of beer on the wall.
>
> \[...\]
>
> 2 bottles of beer on the wall, 2 bottles of beer. Take one down and pass it around, 1 bottle of beer on the wall.
>
> 1 bottle of beer on the wall, 1 bottle of beer. Take one down and pass it around, no more bottles of beer on the wall.
>
> No more bottles of beer on the wall, no more bottles of beer. Go to the store and buy some more, 99 bottles of beer on the wall.

Quelle: Abzählreim "99 Bottles of Beer" nach ["Lyrics of the song 99 Bottles of Beer"](https://www.99-bottles-of-beer.net/lyrics.html) on 99-bottles-of-beer.net

##### Imperativ, Hardwarenah: C

``` {.c size="footnotesize"}
 #define MAXBEER (99)
 void chug(int beers);
 main() {
    register beers;
    for(beers = MAXBEER; beers; chug(beers--))  puts("");
    puts("\nTime to buy more beer!\n");
 }
 void chug(register beers) {
    char howmany[8], *s;
    s = beers != 1 ? "s" : "";
    printf("%d bottle%s of beer on the wall,\n", beers, s);
    printf("%d bottle%s of beeeeer . . . ,\n", beers, s);
    printf("Take one down, pass it around,\n");
    if(--beers) sprintf(howmany, "%d", beers); else strcpy(howmany, "No more");
    s = beers != 1 ? "s" : "";
    printf("%s bottle%s of beer on the wall.\n", howmany, s);
 }
```

Quelle: ["Language C"](https://www.99-bottles-of-beer.net/language-c-116.html) by Bill Wein on 99-bottles-of-beer.net

-   Imperativ

-   Procedural

-   Statisches Typsystem

-   Resourcenschonend, aber "unsicher": Programmierer muss wissen, was er tut

-   Relativ hardwarenah

-   Einsatz: Betriebssysteme, Systemprogrammierung

##### Imperativ, Objektorientiert: Java

``` java
class bottles {
    public static void main(String args[]) {
        String s = "s";
        for (int beers=99; beers>-1;) {
            System.out.print(beers + " bottle" + s + " of beer on the wall, ");
            System.out.println(beers + " bottle" + s + " of beer, ");
            if (beers==0) {
                System.out.print("Go to the store, buy some more, ");
                System.out.println("99 bottles of beer on the wall.\n");
                System.exit(0);
            } else
                System.out.print("Take one down, pass it around, ");
            s = (--beers == 1)?"":"s";
            System.out.println(beers + " bottle" + s + " of beer on the wall.\n");
        }
    }
}
```

Quelle: ["Language Java"](https://www.99-bottles-of-beer.net/language-java-4.html) by Sean Russell on 99-bottles-of-beer.net

-   Imperativ

-   Objektorientiert

-   Multi-Threading

-   Basiert auf C/C++

-   Statisches Typsystem

-   Automatische Garbage Collection

-   "Sichere" Architektur: Laufzeitumgebung fängt viele Probleme ab

-   Architekturneutral: Nutzt Bytecode und eine JVM

-   Einsatz: High-Level All-Purpose Language

##### Logisch: Prolog

``` prolog
bottles :-
    bottles(99).

bottles(1) :-
    write('1 bottle of beer on the wall, 1 bottle of beer,'), nl,
    write('Take one down, and pass it around,'), nl,
    write('Now they are all gone.'), nl,!.
bottles(X) :-
    write(X), write(' bottles of beer on the wall,'), nl,
    write(X), write(' bottles of beer,'), nl,
    write('Take one down and pass it around,'), nl,
    NX is X - 1,
    write(NX), write(' bottles of beer on the wall.'), nl, nl,
    bottles(NX).
```

Quelle: ["Language Prolog"](https://www.99-bottles-of-beer.net/language-prolog-965.html) by M@ on 99-bottles-of-beer.net

-   Deklarativ

-   Logisch: Definition von Fakten und Regeln; eingebautes Beweissystem

-   Einsatz: Theorem-Beweisen, Natural Language Programming (NLP), Expertensysteme, ...

##### Funktional: Haskell

``` haskell
bottles 0 = "no more bottles"
bottles 1 = "1 bottle"
bottles n = show n ++ " bottles"

verse 0   = "No more bottles of beer on the wall, no more bottles of beer.\n"
         ++ "Go to the store and buy some more, 99 bottles of beer on the wall."

verse n   = bottles n ++ " of beer on the wall, " ++ bottles n ++ " of beer.\n"
         ++ "Take one down and pass it around, " ++ bottles (n-1)
                                                 ++ " of beer on the wall.\n"

main      = mapM (putStrLn . verse) [99,98..0]
```

Quelle: ["Language Haskell"](https://www.99-bottles-of-beer.net/language-haskell-1070.html) by Iavor on 99-bottles-of-beer.net

-   Deklarativ

-   Funktional

-   Lazy, pure

-   Statisches Typsystem

-   Typinferenz

-   Algebraische Datentypen, Patternmatching

-   Einsatz: Compiler, DSL, Forschung

##### Brainfuck

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/screenshot_brainfuck_99bottles_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/screenshot_brainfuck_99bottles.png" width="15%" /></picture></p>

Quelle: Screenshot of ["Language Brainfuck"](https://99-bottles-of-beer.net/language-brainfuck-2542.html) by Michal Wojciech Tarnowski on 99-bottles-of-beer.net

-   Imperativ

-   Feldbasiert (analog zum Band der Turingmaschine)

-   8 Befehle: Zeiger und Zellen inkrementieren/dekrementieren, Aus- und Eingabe, Sprungbefehle

##### Programmiersprache Lox

    fun fib(x) {
        if (x == 0) {
            return 0;
        } else {
            if (x == 1) {
                return 1;
            } else {
                fib(x - 1) + fib(x - 2);
            }
        }
    }

    var wuppie = fib;
    wuppie(4);

-   Die Sprache "Lox" finden Sie hier: [craftinginterpreters.com/the-lox-language.html](https://www.craftinginterpreters.com/the-lox-language.html)

-   C-ähnliche Syntax

-   Imperativ, objektorientiert, Funktionen als *First Class Citizens*, Closures

-   Dynamisch typisiert

-   Garbage Collector

-   Statements und Expressions

-   (Kleine) Standardbibliothek eingebaut

Die Sprache ähnelt stark anderen modernen Sprachen und ist gut geeignet, um an ihrem Beispiel Themen wie Scanner/Parser/AST, Interpreter, Object Code und VM zu studieren :)

##### Wrap-Up

-   Compiler übersetzen formalen Text in ein anderes Format

<!-- -->

-   Berücksichtigung von unterschiedlichen
    -   Sprachkonzepten (Programmierparadigmen)
    -   Typ-Systemen
    -   Speicherverwaltungsstrategien
    -   Abarbeitungsstrategien

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> -   Aho u. a. ([2023](#ref-Aho2023)): Kapitel 1 Introduction
> -   Grune u. a. ([2012](#ref-Grune2012)): Kapitel 1 Introduction
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kenne verschiedene Beispiele für verschiedene Programmiersprachen und Paradigmen
>
> </details>

<a id="id-315c4a6ad46ecd3cdd06bff39540497383b62904"></a>

#### Anwendungen

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Es gibt verschiedene Anwendungsmöglichkeiten für Compiler. Je nach Bedarf wird dabei die komplette Toolchain durchlaufen oder es werden Stufen ausgelassen. Häufig genutzte Varianten sind dabei:
>
> -   "Echte" Compiler: Übersetzen Sourcecode nach ausführbarem Maschinencode
> -   Interpreter: Interaktive Ausführung von Sourcecode
> -   Virtuelle Maschinen als Zwischending zwischen Compiler und Interpreter
> -   Transpiler: Übersetzen formalen Text nach formalem Text
> -   Analysetools: Parsen den Sourcecode, werten die Strukturen aus
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/JJ2H3fZnbTc)\], \[[HSBI](https://www.hsbi.de/medienportal/album/video/cb-anwendungen-compiler/d4e98c05a03cb5cfbbe5e1fadf6c67cc/253)\]
>
> </details>

##### Anwendung: Compiler

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/compiler_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/compiler.png"  /></picture></p>

Wie oben diskutiert: Der Sourcecode durchläuft alle Phasen des Compilers, am Ende fällt ein ausführbares Programm heraus. Dieses kann man starten und ggf. mit Inputdaten versehen und erhält den entsprechenden Output. Das erzeugte Programm läuft i.d.R. nur auf einer bestimmten Plattform.

Beispiele: gcc, clang, ...

##### Anwendung: Interpreter

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/interpreter_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/interpreter.png"  /></picture></p>

Beim Interpreter durchläuft der Sourcecode nur das Frontend, also die Analyse. Es wird kein Code erzeugt, stattdessen führt der Interpreter die Anweisungen im AST bzw. IC aus. Dazu muss der Interpreter mit den Eingabedaten beschickt werden. Typischerweise hat man hier eine "Read-Eval-Print-Loop" (*REPL*).

Beispiele: Python

##### Anwendung: Virtuelle Maschinen

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/virtualmachine_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/virtualmachine.png"  /></picture></p>

Hier liegt eine Art Mischform aus Compiler und Interpreter vor: Der Compiler übersetzt den Quellcode in ein maschinenunabhängiges Zwischenformat ("Byte-Code"). Dieser wird von der virtuellen Maschine ("VM") gelesen und ausgeführt. Die VM kann also als Interpreter für Byte-Code betrachtet werden.

Beispiel: Java mit seiner JVM

##### Anwendung: C-Toolchain

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/c-toolchain_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/c-toolchain.png" width="70%" /></picture></p>

Erinnern Sie sich an die LV "Systemprogrammierung" im dritten Semester :-)

Auch wenn es so aussieht, als würde der C-Compiler aus dem Quelltext direkt das ausführbare Programm erzeugen, finden hier dennoch verschiedene Stufen statt. Zuerst läuft ein Präprozessor über den Quelltext und ersetzt alle `#include` und `#define` etc., danach arbeitet der C-Compiler, dessen Ausgabe wiederum durch einen Assembler zu ausführbarem Maschinencode transformiert wird.

Beispiele: gcc, clang, ...

##### Anwendung: C++-Compiler

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/cpp-toolchain_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/cpp-toolchain.png" width="60%" /></picture></p>

C++ hat meist keinen eigenen (vollständigen) Compiler :-)

In der Regel werden die C++-Konstrukte durch `cfront` nach C übersetzt, so dass man anschließend auf die etablierten Tools zurückgreifen kann.

Dieses Vorgehen werden Sie relativ häufig finden. Vielleicht sogar in Ihrem Projekt ...

Beispiel: g++

##### Anwendung: Bugfinder

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/findbugs_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/00-intro/images/findbugs.png" width="60%" /></picture></p>

Tools wie FindBugs analysieren den (Java-) Quellcode und suchen nach bekannten Fehlermustern. Dazu benötigen sie nur den Analyse-Teil eines Compilers!

Auf dem AST kann dann nach vorab definierten Fehlermustern gesucht werden (Stichwort "Graphmatching"). Dazu fällt die semantische Analyse entsprechend umfangreicher aus als normal.

Zusätzlich wird noch eine Reporting-Komponente benötigt, da die normalen durch die Analysekette erzeugten Fehlermeldungen nicht helfen (bzw. sofern der Quellcode wohlgeformter Code ist, würden ja keine Fehlermeldungen durch die Analyseeinheit generiert).

Beispiele: SpotBugs, Checkstyle, ESLint, ...

##### Anwendung: Pandoc

[Pandoc](https://pandoc.org/) ist ein universeller und modular aufgebauter Textkonverter, der mit Hilfe verschiedener *Reader* unterschiedliche Textformate einlesen und in ein Zwischenformat (hier JSON) transformieren kann. Über verschiedene *Writer* können aus dem Zwischenformat dann Dokumente in den gewünschten Zielformaten erzeugt werden.

Die Reader entsprechen der Analyse-Phase und die Writer der Synthese-Phase eines Compilers. Anstelle eines ausführbaren Programms (Maschinencode) wird ein anderes Textformat erstellt/ausgegeben.

Beispielsweise wird aus diesem Markdown-Schnipsel ...

    Dies ist ein Satz mit
    *  einem Stichpunkt, und
    *  einem zweiten Stichpunkt.

... dieses Zwischenformat erzeugt, ...

``` json
{"blocks":[{"t":"Para","c":[{"t":"Str","c":"Dies"},{"t":"Space"},
           {"t":"Str","c":"ist"},{"t":"Space"},{"t":"Str","c":"ein"},
           {"t":"Space"},{"t":"Str","c":"Satz"},{"t":"Space"},
           {"t":"Str","c":"mit"}]},
           {"t":"BulletList","c":[[{"t":"Plain","c":[{"t":"Str","c":"einem"},{"t":"Space"},{"t":"Str","c":"Stichpunkt,"},{"t":"Space"},{"t":"Str","c":"und"}]}],[{"t":"Plain","c":[{"t":"Str","c":"einem"},{"t":"Space"},{"t":"Str","c":"zweiten"},{"t":"Space"},{"t":"Str","c":"Stichpunkt."}]}]]}],"pandoc-api-version":[1,17,0,4],"meta":{}}
```

... und daraus schließlich dieser TeX-Code.

``` latex
Dies ist ein Satz mit
\begin{itemize}
\tightlist
\item einem Stichpunkt, und
\item einem zweiten Stichpunkt.
\end{itemize}
```

Im Prinzip ist Pandoc damit ein Beispiel für Compiler, die aus einem formalen Text nicht ein ausführbares Programm erzeugen (Maschinencode), sondern einen anderen formalen Text. Dieser werden häufig auch "Transpiler" genannt.

Weitere Beispiele:

-   Lexer-/Parser-Generatoren: ANTLR, Flex, Bison, ...: formale Grammatik nach Sourcecode
-   CoffeeScript: CoffeeScript (eine Art "JavaScript light") nach JavaScript
-   Emscripten: C/C++ nach LLVM nach WebAssembly (tatsächlich kann LLVM-IR auch direkt als Input verwendet werden)
-   Fitnesse: Word/Wiki nach ausführbare Unit-Tests

##### Was bringt mir das?

<div data-align="center">

**Beschäftigung mit dem schönsten Thema in der Informatik ;-)**

</div>

###### Auswahl einiger Gründe für den Besuch des Moduls "Compilerbau"

-   Erstellung eigener kleiner Interpreter/Compiler
    -   Einlesen von komplexen Daten
    -   DSL als Brücke zwischen Stakeholdern
    -   DSL zum schnelleren Programmieren (denken Sie etwa an [CoffeeScript](http://coffeescript.org/) ...)
-   Wie funktionieren FindBugs, Lint und ähnliche Tools?
    -   Statische Codeanalyse: Dead code elimination
-   Language-theoretic Security: [LangSec](http://langsec.org/)
-   Verständnis für bestimmte Sprachkonstrukte und -konzepte (etwa `virtual` in C++)
-   Vertiefung durch Besuch "echter" Compilerbau-Veranstaltungen an Uni möglich :-)
-   Wie funktioniert:
    -   ein Python-Interpreter?
    -   das Syntaxhighlighting in einem Editor oder in Doxygen?
    -   ein Hardwarecompiler (etwa VHDL)?
    -   ein Text-Formatierer (TeX, LaTeX, ...)?
    -   CoffeeScript oder Emscripten?
-   Wie kann man einen eigenen Compiler/Interpreter basteln, etwa für
    -   MiniJava (mit C-Backend)
    -   Brainfuck
    -   Übersetzung von JSON nach XML
-   Um eine profundes Kenntnis von Programmiersprachen zu erlangen, ist eine Beschäftigung mit ihrer Implementierung unerlässlich.
-   Viele Grundtechniken der Informatik und elementare Datenstrukturen wie Keller, Listen, Abbildungen, Bäume, Graphen, Automaten etc. finden im Compilerbau Anwendung. Dadurch schließt sich in gewisser Weise der Kreis in der Informatikausbildung ...
-   Aufgrund seiner Reife gibt es hervorragende Beispiele von formaler Spezifikation im Compilerbau.
-   Mit dem Gebiet der formalen Sprachen berührt der Compilerbau interessante Aspekte moderner Linguistik. Damit ergibt sich letztlich eine Verbindung zur KI ...
-   Die Unterscheidung von Syntax und Semantik ist eine grundlegende Technik in fast allen formalen Systeme.

###### Parser-Generatoren (Auswahl)

Diese Tools könnte man beispielsweise nutzen, um seine eigene Sprache zu basteln.

-   ANTLR (ANother Tool for Language Recognition) is a powerful parser generator for reading, processing, executing, or translating structured text or binary files: [github.com/antlr/antlr4](https://github.com/antlr/antlr4)
-   Grammars written for ANTLR v4; expectation that the grammars are free of actions: [github.com/antlr/grammars-v4](https://github.com/antlr/grammars-v4)
-   An incremental parsing system for programmings tools: [github.com/tree-sitter/tree-sitter](https://github.com/tree-sitter/tree-sitter)
-   Flex, the Fast Lexical Analyzer - scanner generator for lexing in C and C++: [github.com/westes/flex](https://github.com/westes/flex)
-   Bison is a general-purpose parser generator that converts an annotated context-free grammar into a deterministic LR or generalized LR (GLR) parser employing LALR(1) parser tables: [gnu.org/software/bison](https://www.gnu.org/software/bison/)
-   Parser combinators for binary formats, in C: [github.com/UpstandingHackers/hammer](https://github.com/UpstandingHackers/hammer)
-   Eclipse Xtext is a language development framework: [github.com/eclipse/xtext](https://github.com/eclipse/xtext)

###### Statische Analyse, Type-Checking und Linter

Als Startpunkt für eigene Ideen. Oder Verbessern/Erweitern der Projekte ...

-   Pluggable type-checking for Java: [github.com/typetools/checker-framework](https://github.com/typetools/checker-framework)
-   SpotBugs is FindBugs' successor. A tool for static analysis to look for bugs in Java code: [github.com/spotbugs/spotbugs](https://github.com/spotbugs/spotbugs)
-   An extensible cross-language static code analyzer: [github.com/pmd/pmd](https://github.com/pmd/pmd)
-   Checkstyle is a development tool to help programmers write Java code that adheres to a coding standard: [github.com/checkstyle/checkstyle](https://github.com/checkstyle/checkstyle)
-   JaCoCo - Java Code Coverage Library: [github.com/jacoco/jacoco](https://github.com/jacoco/jacoco)
-   Sanitizers: memory error detector: [github.com/google/sanitizers](https://github.com/google/sanitizers)
-   JSHint is a tool that helps to detect errors and potential problems in your JavaScript code: [github.com/jshint/jshint](https://github.com/jshint/jshint)
-   Haskell source code suggestions: [github.com/ndmitchell/hlint](https://github.com/ndmitchell/hlint)
-   Syntax checking hacks for vim: [github.com/vim-syntastic/syntastic](https://github.com/vim-syntastic/syntastic)

###### DSL (Domain Specific Language)

-   NVIDIA Material Definition Language SDK: [github.com/NVIDIA/MDL-SDK](https://github.com/NVIDIA/MDL-SDK)
-   FitNesse -- The Acceptance Test Wiki: [github.com/unclebob/fitnesse](https://github.com/unclebob/fitnesse)

Hier noch ein Framework, welches auf das Erstellen von DSL spezialisiert ist:

-   Eclipse Xtext is a language development framework: [github.com/eclipse/xtext](https://github.com/eclipse/xtext)

###### Konverter von X nach Y

-   Emscripten: An LLVM-to-JavaScript Compiler: [github.com/kripken/emscripten](https://github.com/kripken/emscripten)
-   "Unfancy JavaScript": [github.com/jashkenas/coffeescript](https://github.com/jashkenas/coffeescript)
-   Universal markup converter: [github.com/jgm/pandoc](https://github.com/jgm/pandoc)
-   Übersetzung von JSON nach XML

###### Odds and Ends

-   How to write your own compiler: [staff.polito.it/silvano.rivoira/HowToWriteYourOwnCompiler.htm](http://staff.polito.it/silvano.rivoira/HowToWriteYourOwnCompiler.htm)
-   Building a modern functional compiler from first principles: [github.com/sdiehl/write-you-a-haskell](https://github.com/sdiehl/write-you-a-haskell)
-   Language-theoretic Security: [LangSec](http://langsec.org/)
-   Generierung von automatisierten Tests mit [Esprima](http://esprima.org/): [heise.de/-4129726](https://www.heise.de/developer/artikel/Generierung-von-automatisierten-Tests-mit-Esprima-4129726.html?view=print)
-   Eigener kleiner Compiler/Interpreter, etwa für
    -   MiniJava mit C-Backend oder sogar [LLVM](http://llvm.org/)-Backend
    -   Brainfuck

###### Als weitere Anregung: Themen der Mini-Projekte im W17

-   Java2UMLet
-   JavaDoc-to-Markdown
-   Validierung und Übersetzung von Google Protocol Buffers v3 nach JSON
-   svg2tikz
-   SwaggerLang -- Schreiben wie im Tagebuch
-   Markdown zu LaTeX
-   JavaDocToLaTeX
-   MySQL2REDIS-Parser

##### Wrap-Up

-   Compiler übersetzen formalen Text in ein anderes Format

<!-- -->

-   Nicht alle Stufen kommen immer vor =\> unterschiedliche Anwendungen
    -   "Echte" Compiler: Sourcecode nach Maschinencode
    -   Interpreter: Interaktive Ausführung
    -   Virtuelle Maschinen als Zwischending zwischen Compiler und Interpreter
    -   Transpiler: formaler Text nach formalem Text
    -   Analysetools: Parsen den Sourcecode, werten die Strukturen aus

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> -   Aho u. a. ([2023](#ref-Aho2023)): Kapitel 1 Introduction
> -   Grune u. a. ([2012](#ref-Grune2012)): Kapitel 1 Introduction
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kenne verschiedene Anwendungen für Compiler durch Einsatz bestimmter Stufen der Compiler-Pipeline
>
> </details>

<a id="id-523b0fd61bf6b4cfea500aa11ae765e78dcb00cc"></a>

### Reguläre Sprachen, kontextfreie Grammatiken und Sprachen, lexikalische und syntaktische Analyse

In der lexikalischen Analyse soll ein Lexer (auch "Scanner") den Zeichenstrom in eine Folge von Token zerlegen. Zur Spezifikation der Token werden in der Regel reguläre Ausdrücke verwendet.

In der syntaktischen Analyse arbeitet ein Parser mit dem Tokenstrom, der vom Lexer kommt. Mit Hilfe einer Grammatik wird geprüft, ob gültige Sätze im Sinne der Sprache/Grammatik gebildet wurden. Der Parser erzeugt dabei den Parse-Tree. Man kann verschiedene Parser unterscheiden, beispielsweise die LL- und die LR-Parser.

<a id="id-cb0be27b07154b726b38212279070d854085a4f8"></a>

#### Reguläre Sprachen, Ausdrucksstärke (Teil 1)

> [!TIP]
>
> <details open>
> <summary><strong>🖇 Weitere Unterlagen</strong></summary>
>
> -   [Annotierte Folien: Reguläre Sprachen, Ausdrucksstärke (Teil 1)](https://github.com/Compiler-CampusMinden/AnnotatedSlides/blob/master/lexing_regular1.ann.ba.pdf)
>
> </details>

##### Motivation

###### Was muss ein Compiler wohl als erstes tun?

Hier entsteht ein Tafelbild.

###### Themen für heute

-   Lexer
-   Endliche Automaten
-   Reguläre Sprachen

##### Endliche Automaten

###### Alphabete

**Def.:** Ein **Alphabet** $\Sigma$ ist eine endliche, nicht-leere Menge von Symbolen. Die Symbole eines Alphabets heißen *Buchstaben*.

**Def.:** Ein **Wort** $w$ *über einem Alphabet* $\Sigma$ ist eine endliche Folge von Symbolen aus $\Sigma$. $\epsilon$ ist das leere Wort. Die *Länge* $\vert w \vert$ eines Wortes $w$ ist die Anzahl von Buchstaben, die es enthält (Kardinalität).

**Def.:** Eine **Sprache** $L$ *über einem Alphabet* $\Sigma$ ist eine Menge von Wörtern über diesem Alphabet. Sprachen können endlich oder unendlich viele Wörter enthalten.

###### State machine

Hier entsteht ein Tafelbild.

###### Deterministische endliche Automaten

Bestimmte State machines:

-   Eingaben bestimmen Zustandsübergänge

-   Zustandsübergänge sind eindeutig

-   Es gibt Anfang(szustand) und End(zuständ)e

###### Wie definieren wir das formal?

Hier entsteht ein Tafelbild.

###### Def.: Deterministischer endlicher Automat

**Def.:** Ein **deterministischer endlicher Automat** (DFA) ist ein 5-Tupel $A = (Q, \Sigma, \delta, q_0, F)$ mit

-   $Q$ : endliche Menge von **Zuständen**

-   $\Sigma$ : Alphabet von **Eingabesymbolen**

-   $\delta$ : die (eventuell partielle) **Übergangsfunktion** $(Q \times \Sigma) \rightarrow Q$, $\delta$ kann partiell sein

-   $q_0 \in Q$ : der **Startzustand**

-   $F \subseteq Q$ : die Menge der **Endzustände**

###### Beispiel

Hier entsteht ein Tafelbild.

###### Eingabewörter statt Buchstaben

**Def.:** Wir definieren $\delta^{\ast}: (Q \times \Sigma^{\ast}) \rightarrow Q$: induktiv wie folgt:

-   Basis: $\delta^{\ast}(q, \epsilon) = q\ \forall q \in Q$

-   Induktion: $\delta^{\ast}(q, a_1, \ldots, a_n) = \delta(\delta^{\ast}(q, a_1, \ldots , a_{n-1}), a_n)$

**Def.:** Ein DFA akzeptiert ein Wort $w \in \Sigma^{\ast}$ genau dann, wenn $\delta^{\ast}(q_0, w) \in F.$

###### Beispiel

Hier entsteht ein Tafelbild.

###### Nichtdeterministische endliche Automaten

Hier entsteht ein Tafelbild.

###### Def.: Nichtdeterministischer Automat

**Def.:** Ein **nichtdeterministischer endlicher Automat** (NFA) ist ein 5-Tupel $A = (Q, \Sigma, \delta, q_0, F)$ mit

-   $Q$ : endliche Menge von **Zuständen**

-   $\Sigma$ : Alphabet von **Eingabesymbolen**

-   $\delta$ : die (eventuell partielle) **Übergangsfunktion** $(Q \times \Sigma) \rightarrow Q$

-   $q_0 \in Q$ : der **Startzustand**

-   $F \subseteq Q$ : die Menge der **Endzustände**

###### Akzeptierte Sprachen

**Def.:** Sei A ein DFA oder ein NFA. Dann ist **L(A)** die von A akzeptierte Sprache, d. h.

$L(A) = \lbrace \text{Wörter}\ w\ |\ \delta^*(q_0, w) \in F \rbrace$

###### Wozu NFAs im Compilerbau?

Pattern Matching (Erkennung von Schlüsselwörtern, Bezeichnern, ...) geht mit NFAs.

NFAs sind so nicht zu programmieren, aber:

**Satz:** Eine Sprache $L$ wird von einem NFA akzeptiert $\Leftrightarrow L$ wird von einem DFA akzeptiert.

D. h. es existieren Algorithmen zur

-   Umwandlung von NFAs in DFAS
-   Minimierung von DFAs

##### Reguläre Sprachen

###### Reguläre Ausdrücke definieren Sprachen

**Def.:** Induktive Definition von **regulären Ausdrücken** (regex) und der von ihnen repräsentierten Sprache **L**:

-   Basis:

    -   $\epsilon$ und $\emptyset$ sind reguläre Ausdrücke mit $L(\epsilon) =
          \lbrace \epsilon\rbrace$, $L(\emptyset)=\emptyset$
    -   Sei $a$ ein Symbol $\Rightarrow a$ ist ein regex mit $L(a) = \lbrace a\rbrace$

-   Induktion: Seien $E,\ F$ reguläre Ausdrücke. Dann gilt:

    -   $E+F$ ist ein regex und bezeichnet die Vereinigung $L(E + F) = L(E)\cup L(F)$
    -   $EF$ ist ein regex und bezeichnet die Konkatenation $L(EF) = L(E)L(F)$
    -   $E^{\ast}$ ist ein regex und bezeichnet die Kleene-Hülle $L(E^{\ast})=(L(E))^{\ast}$
    -   $(E)$ ist ein regex mit $L((E)) = L(E)$

Vorrangregeln der Operatoren für reguläre Ausdrücke: \*, Konkatenation, +

###### Beispiel

Hier entsteht ein Tafelbild.

###### Wichtige Identitäten

**Satz:** Sei $A$ ein DFA $\Rightarrow \exists$ regex $R$ mit $L(A) = L(R)$.

**Satz:** Sei $E$ ein regex $\Rightarrow \exists$ DFA $A$ mit $L(E) = L(A)$.

###### Formale Grammatiken

Hier entsteht ein Tafelbild.

###### Formale Definition formaler Grammatiken

**Def.:** Eine *formale Grammatik* ist ein 4-Tupel $G=(N,T,P,S)$ aus

-   $N$: endliche Menge von **Nichtterminalen**

-   $T$: endliche Menge von **Terminalen**, $N \cap T = \emptyset$

-   $S \in N$: **Startsymbol**

-   $P$: endliche Menge von **Produktionen** der Form

$\qquad X \rightarrow Y$ mit $X \in (N \cup T)^{\ast} N  (N \cup T)^{\ast}, Y \in (N \cup T)^{\ast}$

###### Ableitungen

**Def.:** Sei $G = (N, T, P, S)$ eine Grammatik, sei $\alpha A \beta$ eine Zeichenkette über $(N \cup T)^{\ast}$ und sei $A \rightarrow \gamma$ eine Produktion von $G$.

Wir schreiben: $\alpha A \beta \Rightarrow \alpha \gamma \beta$ ($\alpha A \beta$ leitet $\alpha \gamma \beta$ ab).

**Def.:** Wir definieren die Relation $\overset{\ast}{\Rightarrow}$ induktiv wie folgt:

-   Basis: $\forall \alpha \in (N \cup T)^{\ast} \alpha \overset{\ast}{\Rightarrow} \alpha$ (Jede Zeichenkette leitet sich selbst ab.)

-   Induktion: Wenn $\alpha \overset{\ast}{\Rightarrow} \beta$ und $\beta\Rightarrow \gamma$ dann $\alpha \overset{\ast}{\Rightarrow} \gamma$

**Def.:** Sei $G = (N, T ,P, S)$ eine formale Grammatik. Dann ist $L(G) = \lbrace \text{Wörter}\ w\ \text{über}\ T \mid S \overset{\ast}{\Rightarrow} w\rbrace$ die von $G$ erzeugte Sprache.

###### Beispiel

Hier entsteht ein Tafelbild.

###### Reguläre Grammatiken

**Def.:** Eine **reguläre (oder type-3-) Grammatik** ist eine formale Grammatik mit den folgenden Einschränkungen:

-   Alle Produktionen sind entweder von der Form

    -   $X \to aY$ mit $X \in N, a \in T, Y \in N$ (*rechtsreguläre* Grammatik) oder
    -   $X \to Ya$ mit $X \in N, a \in T, Y \in N$ (*linksreguläre* Grammatik)

-   $X\rightarrow\epsilon$ ist erlaubt

###### Beispiel

Hier entsteht ein Tafelbild.

###### Reguläre Sprachen

**Satz:** Die von endlichen Automaten akzeptiert Sprachklasse, die von regulären Ausdrücken beschriebene Sprachklasse und die von regulären Grammatiken erzeugte Sprachklasse sind identisch und heißen **reguläre Sprachen**.

##### Wrap-Up

###### Wrap-Up

-   Definition und Aufgaben von Lexern
-   DFAs und NFAs
-   Reguläre Ausdrücke
-   Reguläre Grammatiken
-   Zusammenhänge zwischen diesen Mechanismen und Lexern, bzw. Lexergeneratoren

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> -   Aho u. a. ([2023](#ref-Aho2023)): Abschnitt 2.6 und Kapitel 3
> -   Torczon und Cooper ([2012](#ref-Torczon2012)): Kapitel 2
> -   Parr ([2014](#ref-Parr2014))
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kenne DFAs
> -   k1: Ich kenne reguläre Ausdrücke
> -   k1: Ich kenne reguläre Grammatiken
> -   k2: Ich kann die Zusammenhänge und Gesetzmäßigkeiten bzgl. der oben genannten Konstrukte an einem Beispiel erklären
> -   k3: Ich kann für eine Fragestellung DFAs, reguläre Ausdrücke, reguläre Grammatiken entwickeln
> -   k3: Ich kann einen DFA entwickeln, der alle Schlüsselwörter, Namen und weitere Symbole einer Programmiersprache akzeptiert
>
> </details>

<a id="id-e6527ca4572a4752c431b91119c87d78fa032789"></a>

#### Reguläre Sprachen, Ausdrucksstärke (Teil 2)

> [!TIP]
>
> <details open>
> <summary><strong>🖇 Weitere Unterlagen</strong></summary>
>
> -   [Annotierte Folien: Reguläre Sprachen, Ausdrucksstärke (Teil 2)](https://github.com/Compiler-CampusMinden/AnnotatedSlides/blob/master/lexing_regular2.ann.ba.pdf)
>
> </details>

##### Wiederholung

###### Endliche Automaten, reguläre Ausdrücke, reguläre Grammatiken, reguläre Sprachen

-   Wie sind DFAs und NFAs definiert?
-   Was sind reguläre Ausdrücke?
-   Was sind formale und reguläre Grammatiken?
-   In welchem Zusammenhang stehen all diese Begriffe?

##### Motivation

###### Was haben reguläre Sprachen mit Compilern zu tun?

Hier entsteht ein Tafelbild.

###### Themen für heute

-   Reguläre Sprachen
-   Lexer
-   Grenzen regulärer Sprachen

###### Wozu reguläre Sprachen im Compilerbau?

Reguläre Ausdrücke

-   definieren Schlüsselwörter und alle weiteren Symbole einer Programmiersprache, z. B. den Aufbau von Gleitkommazahlen
-   werden (oft von einem Generator) in DFAs umgewandelt
-   sind die Basis des *Scanners* oder *Lexers*

##### Lexer

###### Ein Lexer ist mehr als ein DFA

Ein **Lexer**

-   kann aus regulären Ausdrücken automatisch generiert werden

-   wandelt mittels DFAs aus regulären Ausdrücken die Folge von Zeichen der Quelldatei in eine Folge von sog. Token um

-   bekommt als Input eine Liste von Paaren aus regulären Ausdrücken und Tokennamen, z. B. ("while", WHILE)

-   Kommentare und Strings müssen richtig erkannt werden. (Schachtelungen)

-   liefert Paare von Token und deren Werte, sofern benötigt, z. B. (WHILE, \_), oder (IDENTIFIER, "radius") oder (INTEGERZAHL, "334")

###### Wofür reichen reguläre Sprachen nicht?

Für z. B. alle Sprachen, in deren Wörtern Zeichen über eine Konstante hinaus gezählt werden müssen. Diese Sprachen lassen sich oft mit Variablen im Exponenten beschreiben, die unendlich viele Werte annehmen können.

-   $a^ib^{2*i}$ ist nicht regulär
-   $a^ib^{2*i}$ für $0 \leq i \leq 3$ ist regulär

<!-- -->

-   Wo finden sich die oben genannten Variablen bei einem DFA wieder?
-   Warum ist die erste Sprache oben nicht regulär, die zweite aber?

###### Wie geht es weiter?

Ein **Parser**

-   führt mit Hilfe des Tokenstreams vom Lexer die Syntaxanalyse durch

-   basiert auf einer sog. kontextfreien Grammatik, deren Terminale die Token sind

-   liefert die syntaktische Struktur in Form eines Ableitungsbaums (**syntax tree**, **parse tree**), bzw. einen **AST** (abstract syntax tree) ohne redundante Informationen im Ableitungsbaum (z. B. Semikolons)

-   liefert evtl. Fehlermeldungen

##### Wrap-Up

###### Wrap-Up

-   Definition und Aufgaben von Lexern
-   Zusammenhänge zwischen diesen Mechanismen und Lexern, bzw. Lexergeneratoren
-   Grenzen regulärer Sprachen

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> -   Aho u. a. ([2023](#ref-Aho2023)): Abschnitt 2.6 und Kapitel 3
> -   Torczon und Cooper ([2012](#ref-Torczon2012)): Kapitel 2
> -   Parr ([2014](#ref-Parr2014))
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kenne die Aufgaben eines Lexers
> -   k1: Ich kenne die Zusammenhänge zwischen DFAs, regulären Ausdrücken, regulären Grammatiken und Lexern
> -   k2: Ich kann für eine Beispielsprache begründen, warum sie nicht mit einem der oben genannten Mechanismen beschrieben werden kann
>
> </details>

<a id="id-7c0e930dad216729eeb1545678306ab9f0d6a57b"></a>

#### CFG

> [!TIP]
>
> <details open>
> <summary><strong>🖇 Weitere Unterlagen</strong></summary>
>
> -   [Annotierte Folien: CFG](https://github.com/Compiler-CampusMinden/AnnotatedSlides/blob/master/frontend_parsing_cfg.ann.ba.pdf)
>
> </details>

##### Wiederholung

###### Endliche Automaten, reguläre Ausdrücke, reguläre Grammatiken, reguläre Sprachen

-   Was ist ein Lexer?
-   In welchem Zusammenhang stehen Lexer und reguläre Sprachen?
-   Was können Lexer nicht?

##### Motivation

###### Was brauchen wir jetzt?

###### Themen für heute

-   PDAs: mächtiger als DFAs, NFAs
-   kontextfreie Grammatiken und Sprachen: mächtiger als reguläre Grammatiken und Sprachen
-   DPDAs und deterministisch kontextfreie Grammatiken: die Grundlage der Syntaxanalyse im Compilerbau
-   Syntaxanalyse

###### Einordnung: Erweiterung der Automatenklasse DFA, um komplexere Sprachen als die regulären akzeptieren zu können

Wir spendieren den DFAs einen möglichst einfachen, aber beliebig großen, Speicher, um zählen und matchen zu können. Wir suchen dabei konzeptionell die "kleinstmögliche" Erweiterung, die die akzeptierte Sprachklasse gegenüber DFAs vergrößert.

-   Der konzeptionell einfachste Speicher ist ein Stack. Wir haben keinen wahlfreien Zugriff auf die gespeicherten Werte.

-   Es soll eine deterministische und eine indeterministische Variante der neuen Automatenklasse geben.

-   In diesem Zusammenhang wird der Stack auch Keller genannt.

###### Kellerautomaten (Push-Down-Automata, PDAs)

**Def.:** Ein Kellerautomat (PDA) $P = (Q,\ \Sigma,\ \Gamma,\  \delta,\ q_0,\ \perp,\ F)$ ist ein Septupel mit:

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/Def_PDA_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/Def_PDA.png" width="60%" /></picture></p><p align="center">Definition eines PDAs</p>

Ein PDA ist per Definition nichtdeterministisch und kann spontane Zustandsübergänge durchführen.

###### Was kann man damit akzeptieren?

Strukturen mit paarweise zu matchenden Symbolen.

Bei jedem Zustandsübergang wird ein Zeichen (oder $\epsilon$) aus der Eingabe gelesen, ein Symbol von Keller genommen. Diese und das Eingabezeichen bestimmen den Folgezustand und eine Zeichenfolge, die auf den Stack gepackt wird. Dabei wird ein Symbol, (z. B. eines, das später mit einem Eingabesymbol zu matchen ist,) auf den Stack gepackt. Soll das automatisch vom Stack genommene Symbol auf dem Stack bleiben, muss es wieder gepusht werden.

###### Beispiel

Ein PDA für $L=\lbrace ww^{R}\mid w\in \lbrace a,b\rbrace^{\ast}\rbrace$:

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/pda2_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/pda2.png" width="45%" /></picture></p>

###### Noch ein Beispiel

Hier entsteht ein Tafelbild.

###### Deterministische PDAs

**Def.** Ein PDA $P = (Q, \Sigma, \Gamma, \delta, q_0, \perp, F)$ ist *deterministisch* $: \Leftrightarrow$

-   $\delta(q, a, X)$ hat höchstens ein Element für jedes $q \in Q, a \in\Sigma$ oder $(a = \epsilon$ und $X \in \Gamma)$.

-   Wenn $\delta (q, a, x)$ nicht leer ist für ein $a \in \Sigma$, dann muss $\delta (q, \epsilon, x)$ leer sein.

Deterministische PDAs werden auch *DPDAs* genannt.

###### Der kleine Unterschied

**Satz:** Die von DPDAs akzeptierten Sprachen sind eine echte Teilmenge der von PDAs akzeptierten Sprachen.

Die regulären Sprachen sind eine echte Teilmenge der von DPDAs akzeptierten Sprachen.

##### Kontextfreie Grammatiken und Sprachen

###### Kontextfreie Grammatiken

**Def.** Eine *kontextfreie (cf-)* Grammatik ist ein 4-Tupel $G = (N, T, P, S)$ mit $N, T, S$ wie in (formalen) Grammatiken und $P$ ist eine endliche Menge von Produktionen der Form:

$X \rightarrow Y$ mit $X \in N, Y \in {(N \cup T)}^{\ast}$.

$\Rightarrow, \overset{\ast}{\Rightarrow}$ sind definiert wie bei regulären Sprachen. Bei cf-Grammatiken nennt man die Ableitungsbäume oft *Parse trees*.

###### Beispiel

Hier entsteht ein Tafelbild.

###### Was ist hier los?

$S \rightarrow a \mid S\ +\  S\ |\  S \ast S$

Ableitungsbäume für $a + a \ast a$:

Hier entsteht ein Tafelbild.

###### Nicht jede kontextfreie Grammatik ist eindeutig

**Def.:** Gibt es in einer von einer kontextfreien Grammatik erzeugten Sprache ein Wort, für das mehr als ein Ableitungsbaum existiert, so heißt diese Grammatik *mehrdeutig*. Anderenfalls heißt sie *eindeutig*.

**Satz:** Es ist nicht entscheidbar, ob eine gegebene kontextfreie Grammatik eindeutig ist.

**Satz:** Es gibt kontextfreie Sprachen, für die keine eindeutige Grammatik existiert.

###### Kontextfreie Grammatiken und PDAs

**Satz:** Die kontextfreien Sprachen und die Sprachen, die von PDAs akzeptiert werden, sind dieselbe Sprachklasse.

**Satz:** Eine von einem DPDA akzeptierte Sprache hat eine eindeutige Grammatik.

Vorgehensweise im Compilerbau: Eine (cf) Grammatik für die gewünschte Sprache definieren und schauen, ob sich daraus ein DPDA generieren lässt (automatisch).

##### Syntaxanalyse

###### Syntax

Wir verstehen unter Syntax eine Menge von Regeln, die die Struktur von Daten (z. B. Programmen) bestimmen.

###### Ziele der Syntaxanalyse

-   Bestimmung der syntaktischen Struktur eines Programms

-   aussagekräftige Fehlermeldungen, wenn ein Eingabeprogramm syntaktisch nicht korrekt ist

-   Erstellung des AST (abstrakter Syntaxbaum): Der Parse Tree ohne Symbole, die nach der Syntaxanalyse inhaltlich irrelevant sind (z. B. Semikolons, manche Schlüsselwörter)

-   die Symboltabelle(n) mit Informationen bzgl. Bezeichner (Variable, Funktionen und Methoden, Klassen, benutzerdefinierte Typen, Parameter, ...), aber auch die Gültigkeitsbereiche

###### Was brauchen wir für die Syntaxanalyse von Programmen?

-   einen Grammatiktypen, aus dem sich manuell oder automatisiert ein Programm zur deterministischen Syntaxanalyse (= Parser) erstellen lässt

-   einen Algorithmus zum Parsen von Programmen mit Hilfe einer solchen Grammatik

##### Wrap-Up

###### Das sollen Sie mitnehmen

-   Die Struktur von gängigen Programmiersprachen lässt sich nicht mit regulären Ausdrücken beschreiben und damit nicht mit DFAs akzeptieren.
-   Das Automatenmodell der DFAs wird um einen endlosen Stack erweitert, das ergibt PDAs.
-   Kontextfreie Grammatiken (CFGs) erweitern die regulären Grammatiken.
-   PDAs akzeptieren kontextfreie Sprachen.
-   Deterministisch parsbare Sprachen haben eine eindeutige kontextfreie Grammatik, aber nicht für jede eindeutige kontextfreie Grammatik lässt sich ein deterministischer PDA finden.
-   Es ist nicht entscheidbar, ob eine gegebene kontextfreie Grammatik eindeutig ist.
-   Syntaxanalyse wird mit (möglichst deterministisch) kontextfreien Grammatiken durchgeführt.
-   In der Praxis werden aus kontextfreien Grammatiken Parser automatisch generiert.

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> -   Aho u. a. ([2023](#ref-Aho2023))
> -   Hopcroft u. a. ([2003](#ref-hopcroft2003))
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kenne PDAs
> -   k1: Ich kenne deterministische PDAs
> -   k1: Ich kenne kontextfreie Grammatiken
> -   k1: Ich kenne deterministisch kontextfreie Grammatiken
> -   k2: Ich kann den Zusammenhang zwischen PDAs und kontextfreien Grammatiken an einem Beispiel erklären
> -   k2: Ich kann PDAs entwickeln
> -   k2: Ich kann kontextfreie Grammatiken entwickeln
>
> </details>

<a id="id-9aa1932181298bc40b56bb55a0bf53edf1c3aa88"></a>

#### LL-Parser

> [!TIP]
>
> <details open>
> <summary><strong>🖇 Weitere Unterlagen</strong></summary>
>
> -   [Annotierte Folien: LL-Parser](https://github.com/Compiler-CampusMinden/AnnotatedSlides/blob/master/ll-parser.ann.ba.pdf)
>
> </details>

##### Wiederholung

###### PDAs und kontextfreie Grammatiken

-   Warum reichen uns DFAs nicht zum Matchen von Eingabezeichen?
-   Wie könnnen wir sie minimal erweitern?
-   Sind PDAs deterministisch?
-   Wie sind kontextfreie Grammatiken definiert?
-   Sind kontextfreie Grammatiken eindeutig?

##### Motivation

###### Was brauchen wir für die Syntaxanalyse von Programmen?

-   einen Grammatiktypen, aus dem sich manuell oder automatisiert ein Programm zur deterministischen Syntaxanalyse (=Parser) erstellen lässt
-   einen Algorithmus zum Parsen von Programmen mit Hilfe einer solchen Grammatik

###### Themen für heute

-   Automatische Generierung von Top-Down-Parsern aus LL-Grammatiken

##### Syntaxanalyse

###### Syntax

Wir verstehen unter Syntax eine Menge von Regeln, die die Struktur von Daten (z. B. Programmen) bestimmen.

Syntaxanalyse ist die Bestimmung, ob Eingabedaten einer vorgegebenen Syntax entsprechen.

Diese vorgegebene Syntax wird im Compilerbau mit einer kontextfreien Grammatik beschrieben und mit einem sogenannten **Parser** analysiert.

Wir beshäftigen uns heute mit LL-Parsing, mit dem man eine Teilmenge der eindeutigen kontextfreien Grammatiken syntaktich analysieren kann.

Der Ableitungsbaumwird von oben nach unten aufgebaut.

###### Ziele der Syntaxanalyse

-   aussagekräftige Fehlermeldungen, wenn ein Eingabeprogramm syntaktisch nicht korrekt ist
-   evtl. Fehlerkorrektur
-   Bestimmung der syntaktischen Struktur eines Programms
-   Erstellung des AST (abstrakter Syntaxbaum): Der Parse Tree ohne Symbole, die nach der Syntaxanalyse inhaltlich irrelevant sind (z. B. Semikolons, manche Schlüsselwörter)
-   die Symboltablelle(n) mit Informationen bzgl. Bezeichner (Variable, Funktionen und Methoden, Klassen, benutzerdefinierte Typen, Parameter, ...), aber auch die Gültigkeitsbereiche.

##### LL(k)-Grammatiken

###### First-Mengen

$S \rightarrow A \ \vert \ B \ \vert \ C$

Welche Produktion nehmen?

Wir brauchen die "terminalen k-Anfänge" von Ableitungen von Nichtterminalen, um eindeutig die nächste zu benutzende Produktion festzulegen. $k$ ist dabei die Anzahl der Vorschautoken.

**Def.:** Wir definieren $First$ - Mengen einer Grammatik wie folgt:

-   $a \in T^\ast, |a| \leq k: {First}_k (a) = \lbrace a\rbrace$
-   $a \in T^\ast, |a| > k: {First}_k (a) = \lbrace v \in T^\ast \mid a = vw, |v| = k\rbrace$
-   $\alpha \in (N \cup T)^\ast \backslash T^\ast: {First}_k (\alpha) = \lbrace v \in T^\ast \mid  \alpha \overset{\ast}{\Rightarrow} w,\text{mit}\ w \in T^\ast, First_k(w) = \lbrace v \rbrace \rbrace$

###### Linksableitungen

**Def.:** Bei einer kontextfreien Grammatik $G$ ist die *Linksableitung* von $\alpha \in (N \cup T)^{\ast}$ die Ableitung, die man erhält, wenn in jedem Schritt das am weitesten links stehende Nichtterminal in $\alpha$ abgeleitet wird.

Man schreibt $\alpha \overset{\ast}{\Rightarrow}_l \beta.$

###### LL(k)-Grammatiken

**Def.:** Eine kontextfreie Grammatik *G = (N, T, P, S)* ist genau dann eine *LL(k)*-Grammatik, wenn für alle Linksableitungen der Form:

$S \overset{\ast}{\Rightarrow}_l\ wA \gamma\ {\Rightarrow}_l\ w\alpha\gamma \overset{\ast}{\Rightarrow}_l wx$

und

$S \overset{\ast}{\Rightarrow}_l wA \gamma {\Rightarrow}_l w\beta\gamma \overset{\ast}{\Rightarrow}_l wy$

mit $(w, x, y \in T^\ast, \alpha, \beta, \gamma \in (N \cup T)^\ast, A \in N)$ und $First_k(x) = First_k(y)$ gilt:

$\alpha = \beta$

###### LL(1)-Grammatiken

Hier entsteht ein Tafelbild.

###### LL(k)-Sprachen

Die von *LL(k)*-Grammatiken erzeugten Sprachen sind eine echte Teilmenge der deterministisch parsbaren Sprachen.

Die von *LL(k)*-Grammatiken erzeugten Sprachen sind eine echte Teilmenge der von *LL(k+1)*-Grammatiken erzeugten Sprachen.

Für eine kontextfreie Grammatik *G* ist nicht entscheidbar, ob es eine *LL(1)* - Grammatik *G'* gibt mit $L(G) = L(G')$.

In der Praxis reichen $LL(1)$ - Grammatiken oft. Hier gibt es effiziente Parsergeneratoren (hier: ANTLR), deren Eingabe eine LL(k)- (meist LL(1)-) Grammatik ist, und die als Ausgabe den Quellcode eines (effizienten) tabellengesteuerten Parsers generieren.

###### Algorithmus: Konstruktion einer LL-Parsertabelle

**Eingabe:** Eine Grammatik G = (N, T, P, S)

**Ausgabe:** Eine Parsertabelle *P*

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/LL-Parsertabelle_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/LL-Parsertabelle.png" width="60%" /></picture></p><p align="center">Algorithmus zur Generierung einer LL-Parsertabelle</p>

Hier ist $\perp$ das Endezeichen des Inputs. Statt $First_1(\alpha)$ wird oft nur $First(\alpha)$ geschrieben.

###### LL-Parsertabellen

Hier entsteht ein Tafelbild.

###### LL-Parsertabellen

Rekursive Programmierung bedeutet, dass das Laufzeitsystem einen Stack benutzt. Diesen Stack kann man auch "selbst programmieren", d. h. einen PDA implementieren. Dabei wird ebenfalls die oben genannte Tabelle zur Bestimmung der nächsten anzuwendenden Produktion benutzt. Der Stack enthält die zu erwartenden Eingabezeichen, wenn immer eine Linksableitung gebildet wird. Diese Zeichen im Stack werden mit dem Input gematcht.

###### Algorithmus: Tabellengesteuertes LL-Parsen mit einem PDA

**Eingabe:** Eine Grammatik G = (N, T, P, S), eine Parsertabelle *P* mit "$w\perp$" als initialem Kellerinhalt

**Ausgabe:** Wenn $w \in L(G)$, eine Linksableitung von $w$, Fehler sonst

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/LL-Parser_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/01-theory/images/LL-Parser.png" width="49%" /></picture></p><p align="center">Algorithmus zum tabellengesteuerten LL-Parsen</p>

###### Ergebnisse der Syntaxanalyse

-   eventuelle Syntaxfehler mit Angabe der Fehlerart und des -Ortes
-   Fehlerkorrektur
-   Format für die Weiterverarbeitung:
    -   Ableitungsbaum oder Syntaxbaum oder Parse Tree
    -   abstrakter Syntaxbaum (AST): Der Parse Tree ohne Symbole, die nach der Syntaxanalyse inhaltlich irrelevant sind (z. B. ;, Klammern, manche Schlüsselwörter, $\ldots$)
-   Symboltabelle

##### Wrap-Up

###### Wrap-Up

-   Syntaxanalyse wird mit deterministisch kontextfreien Grammatiken durchgeführt.
-   Eine Teilmenge der dazu gehörigen Sprachen lässt sich top-down parsen.
-   Ein effizienter LL(k)-Parser realisiert einen DPDA und kann automatisch aus einer LL(k)-Grammatik generiert werden.
-   Der Parser liefert in der Regel einen abstrakten Syntaxbaum.

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> -   Aho u. a. ([2023](#ref-Aho2023))
> -   Hopcroft u. a. ([2003](#ref-hopcroft2003))
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kenne die Top-Down-Analyse
> -   k1: Ich kenne LL-Parser
> -   k2: Ich kann den algorithmischen Ablauf von LL-Parsern an einem Beispiel erklären
>
> </details>

<a id="id-1367160fc9ac7c83938c632f3adee2171857a427"></a>

### Sprache L-Int: Integer, Addition, Subtraktion

##### Teil 1:

-   Einführung Lispy (Sprachstufe L-Int)
-   konkrete Syntax (Grammatik), abstrakte Syntax (AST)
-   AST, Values, InterpreterLint

##### Teil 2:

-   Handgeschriebener Lexer, RD-Parser

<a id="id-92efa03f813e51c04582d54092121544fac6d2f6"></a>

#### L-Int: Die Sprache Lispy

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Lispy ist eine für diese Lehrveranstaltung frei erfundene Lisp-ähnliche Programmiersprache. Ihre Ausdrücke werden als S-Expressions in einer Klammer- und Präfixnotation geschrieben.
>
> L-Int ist dabei die Grundstufe von Lipsy und umfasst lediglich Integer-Literale sowie Addition und Subtraktion. Ein Integer-Literal ist bereits ein minimaler Ausdruck, während eine Liste wie `(+ 1 2)` einen Operator und seine Operanden enthält.
>
> Die Syntax legt fest, welche Ausdrücke gültig sind; die Semantik legt fest, welchen Wert ein gültiger Ausdruck ergibt.
>
> Mehrere Operanden können bei der Addition oder Subtraktion als "syntaktischer Zucker" für verschachtelte binäre Ausdrücke behandelt werden.
>
> Kommentare beginnen mit `;;` und reichen bis zum Ende der Zeile. L-Int bildet die Grundlage, um schrittweise Grammatik, Lexer, Parser, Syntaxbaum, AST und Interpreter zu entwickeln.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/JoIQmSkYEtY)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-int-die-sprache-lispy/89fc83ce0ac6e37fde393da526dd2f3a)\]
>
> </details>

##### Problem: Wie verstehen wir `1 + 2 * 3`?

-   Eingabe: Text wie `1 + 2 * 3`
-   Ziel: Ergebnis berechnen
-   Frage:
    -   Wie modellieren wir die Struktur solcher Ausdrücke?
    -   Wie bringen wir den Rechner dazu, "richtig" zu rechnen?

Starten wir mit einem bewusst einfachen Beispiel: `1 + 2 * 3`. Das kennen alle, aber wir tun jetzt so, als wüssten wir noch nicht, wie ein Rechner das versteht. Die beiden Kernfragen sind: Wie sieht die Struktur dieses Ausdrucks aus? Und wie können wir die Bedeutung so modellieren, dass wir sie programmatisch auswerten können?

Das wird uns durch die gesamte Veranstaltung begleiten: **Vom Text (Eingabe) über Struktur (Syntax) hin zur Bedeutung (Semantik)**.

> [!IMPORTANT]
>
> ###### Lehrkonzept
>
> Wir werden im Laufe der Veranstaltung **inkrementell** vorgehen und mit einer minimalen Sprache L-Int (nur Integer, Addition und Subtraktion) starten. Für diese Sprache werden wir die Syntax in Form von Grammatiken festlegen, Lexer und Parser bauen und aus einer Eingabe einen Syntax-Tree (Parse-Tree) und daraus einen abstrakten Syntax-Tree (AST) erzeugen und diesen schließlich mit einem Interpreter evaluieren. (Ein konkreter Syntaxbaum beziehungsweise Parse-Tree bildet die Struktur der konkreten Grammatik ab; der AST lässt syntaktische Details weg, die für die weitere Verarbeitung nicht benötigt werden.) In den Folgewochen erweitern wir L-Int schrittweise um weitere Konzepte. Wir leiten die Java-Implementierung einer Sprachstufe von der vorherigen ab und überschreiben die Methoden, deren Verhalten sich ändert. Mit `super.xyz()` rufen wir die Implementierung der Oberklasse auf, d.h. rufen so das Verhalten der Vorgängerversion ab ohne es erneut zu implementieren.
>
> Wir orientieren uns damit grob an dem inkrementellen Vorgehen in ([Siek 2023](#ref-Siek2023python)). Konzeptionell/didaktisch lassen wir uns bei der Modellierung der Bausteine in vielen Fällen ungefähr von der Darstellung in ([Nystrom 2021](#ref-Nystrom2021)) inspirieren. Es werden sich also immer wieder Hinweise auf diese beiden Werke als Vertiefung finden.

##### S-Expressions als syntaktische Grundform

Ein Programm in L-Int besteht aus einem **Ausdruck** (*Expression*). Die Ausdrücke haben eine spezielle Form: Sie sind sogenannte [**S-Expressions**](https://en.wikipedia.org/wiki/S-expression).

Eine S-Expression ist:

-   ein Atom der Form `x`, oder
-   ein Ausdruck der Form `(. x y)` (mit `x` u. `y` S-Expressions, `.` eine Operation oder Funktion oder ein Keyword).

> [!TIP]
>
> ###### Variadische S-Expressions
>
> Die Anzahl der S-Expressions in einem Klammer-Ausdruck ist nicht näher definiert - `x` und `y` sind nur Beispiele. Es könnten auch mehr oder weniger S-Expressions nach der Operation/Funktion/Keyword auftauchen (vgl. nachfolgende Sprachdefinition).

> [!IMPORTANT]
>
> ###### Syntax vs. Semantik
>
> Die Syntax legt fest, welche Ausdrücke gültig sind; die Semantik legt fest, welchen Wert ein gültiger Ausdruck ergibt.
>
> Wir werden zur Beschreibung der Syntax verschiedene Grammatiken entwickeln. Die Auswertung wird über eine semantische Analyse und einen Interpreter erfolgen.

In der *Vorlesung* werden wir für unsere aufeinander aufbauenden Sprachfamilien **S-Expressions** nutzen in Anlehnung an Clojure und Lisp. Das vereinfacht das Parsing deutlich und lässt die Konzepte im Skript und den Folien deutlicher hervortreten. Im Praktikum werden wir diese Konzepte auf einen Subdialekt von C++ anwenden und über das Semester hinweg in modernem Java einen Interpreter für dieses Mini-C++ schreiben.

Lisp ist eine alte Sprachfamilie, die aus dem KI-Umfeld stammt, und ist eine Abkürzung für "*list processing*". In vielen Lisp-Dialekten werden Programme und viele Daten in einer gemeinsamen listenartigen Form ([S-Expressions](https://en.wikipedia.org/wiki/S-expression)) dargestellt ("Homoikonizität", "*code as data*") - einfach zu merken und gleichzeitig sehr mächtig.

Clojure ist ein moderner Lisp-Dialekt und läuft auf der Java-VM. Der Legende nach stammt der Name "Clojure" von "*closure*" (Programmierkonzept) sowie von "C" für C bzw. C#, "L" für Lisp und "J" für Java (Sprachen, bei denen Konzepte entlehnt wurden). (Quelle: [Hickey, Rich (2009-01-05). "meaning and pronunciation of Clojure"](https://groups.google.com/g/clojure/c/4uDxeOS8pwY/m/UHiYp7p1a3YJ))

Clojure und Lisp nutzen die "*prefix notation*": `(. x y z)`

<div data-align="center">

<p align="center"><img src="https://clojure.org/images/content/guides/learn/syntax/structure-and-semantics.png" width="50%" /></p>

Quelle: [Clojure.org: Learn Clojure](https://clojure.org/guides/learn/syntax#_structure_vs_semantics)

</div>

In grüner Beschriftung ist die Syntax markiert, also die Datenstruktur, die nach dem Einlesen des Codeschnipsels entsteht. Eine S-Expression ist also einfach eine Liste mit einem Symbol und hier im Beispiel zwei Zahlen.

In blauer Schrift ist die Semantik markiert, also das, was die Clojure Runtime dann ausführt. Dabei wird die Liste als Funktionsaufruf interpretiert, das Symbol zu einer Funktion aufgelöst und die beiden Zahlen werden als Argumente übergeben.

Die Verwendung von S-Expressions spielt direkt eine Rolle, warum Lisp und die modernen Varianten wie Clojure und Racket so beliebt sind.

S-Expressions werden in Clojure und Lisp oft auch "*form*" genannt.

> [!TIP]
>
> Wir ignorieren die Aspekte "Liste" und "Funktion" vorerst und stellen das für später zurück. Ein `(+ 1 2)` ist für uns einfach eine andere Schreibweise für `1 + 2`.

##### Lispy: Erste Sprachstufe L-Int

Die Sprache L-Int ist bewusst sehr eingeschränkt, damit wir schnell die Interpreter-Pipeline aufbauen können. Wir werden dann schrittweise weitere Sprachinkremente darauf aufbauen.

In L-Int haben wir:

-   Nichtnegative Ganzzahlen (z.B. `0`, `42`, `1337`)
-   Arithmetische Operatoren: `+`, `-`
-   Klammern: `(`, `)`
-   Zeilen-Kommentar: `;;`

Beispiele:

``` clojure
1                       ;; 1 (Integer)
(+ 1 2)                 ;; 1 + 2
(+ 1 2 3 4)             ;; 1 + 2 + 3 + 4
(- 10 (+ 3 5))          ;; 10 - (3 + 5)
(- (+ 1 2) (- 3 4))     ;; (1 + 2) - (3 + 4)
```

L-Int ist unsere minimalistische Basissprache für die folgenden Sitzungen. Sie enthält nur das Nötigste: Integer-Literale, Addition und Subtraktion, sowie Klammern. Das ist bewusst klein gehalten, damit wir uns auf die Architektur konzentrieren können: Grammatik, AST, Interpreter. Alles, was wir hier aufbauen, lässt sich (und wird) später systematisch erweitern.

Die einfachste Form sind Integer-Literale mit konkreten Werten.

In der listenartigen Form ist der erste Eintrag der Liste immer eine Operation (oder ein Funktionsname), danach kommen je nach Operation/Funktion (die Arität muss passen!) entsprechende Einträge, die als Parameter für die Operation oder Funktion zu verstehen sind.

Der Ausdruck `(+ 1 1)` ist eine S-Expression, gebildet aus den atomaren Ausdrücken `+` und `1`. Bei der Evaluierung wird das `+`-Symbol zu einer Additionsfunktion evaluiert, und die `1` steht für sich, also für eine Integerzahl mit dem Wert 1. Bei der Evaluierung der Liste wird die Additionsfunktion mit den beiden Integerzahlen als Argumente aufrufen.

Über `;;` wird ein Kommentar eingeleitet, der bis zum Ende der Zeile geht.

> [!TIP]
>
> ###### Syntactic Sugar
>
> Die Ausdrücke sind implizit von links nach rechts geklammert, d.h. der Ausdruck `(+ 1 2 3 4)` ist [*syntactic sugar*](https://en.wikipedia.org/wiki/Syntactic_sugar) für `(+ (+ (+ 1 2) 3) 4)`.

> [!TIP]
>
> ###### Statements vs. Expressions
>
> In vielen Sprachen unterscheidet man zwischen **Statements** und **Expressions** (Anweisungen und Ausdrücke). Dabei haben Statements üblicherweise keinen (Rückgabe-) Wert und verändern den Zustand des laufenden Programms (*state*), während Expressions immer einen Wert ergeben.
>
> In unserem L-Int ist zunächst alles eine Expression, d.h. Ausdrücke ergeben bei der Auswertung immer einen Wert. In späteren Sprachstufen werden wir komplexere Ausdrücke und auch Statements über die Listenform bilden.

##### Wrap-up

-   L-Int besteht aus S-Expressions
-   Formen:
    -   Integer-Literal als Atom
    -   S-Expressions mit `+` und `-` als Operatoren

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Einen schönen Überblick über das, was uns in diesem Semester erwartet, gibt Nystrom ([2021](#ref-Nystrom2021)) in Kapitel 2 "A Map of the Territory".
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen Syntax und Semantik an einem L-Int-Ausdruck erklären.
> -   k2: Ich kann erklären, wie Integer-Literale und Operatorlisten als S-Expressions dargestellt werden.
> -   k3: Ich kann einfache L-Int-Ausdrücke entsprechend der festgelegten Auswertungsregeln auswerten.
> -   k3: Ich kann einen mehrstelligen Additionsausdruck in eine äquivalente Folge binärer Ausdrücke umformen.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Form und Bedeutung**
>
> Betrachten Sie den Ausdruck:
>
> ``` clojure
> (- 10 (+ 3 5))
> ```
>
> 1.  Beschreiben Sie seine Struktur in eigenen Worten: Welche Operation steht außen, und welche Operanden hat sie?
> 2.  Berechnen Sie den Wert.
> 3.  Erklären Sie, welche Ihrer Aussagen zur Syntax und welche zur Semantik gehören.
>
> **Mehrstellige Subtraktion als syntaktischer Zucker**
>
> Der Ausdruck
>
> ``` clojure
> (- 20 5 3)
> ```
>
> wird laut Skript von links nach rechts geklammert.
>
> 1.  Schreiben Sie ihn als verschachtelten Ausdruck mit jeweils zwei Operanden um.
> 2.  Berechnen Sie den Wert.
> 3.  Berechnen Sie zum Vergleich auch die rechts geklammerte Variante. Sind die Ergebnisse gleich?
>
> **Negative Zahl: Literal oder Ergebnis**
>
> Vergleichen Sie diese Schreibweisen:
>
> ``` clojure
> -3
> (- 0 3)
> (+ 0 (- 5 8))
> ```
>
> Welche davon sind nach der Beschreibung von L-Int als Eingabeausdrücke vorgesehen? Welche Werte ergeben die Ausdrücke, die Sie auswerten können? Erklären Sie den Unterschied zwischen einem **Integer-Literal** und einem **Auswertungsergebnis**.
>
> </details>

<a id="id-5b9897e3373f2ab9cb2db150c803f2e2f79b5bc5"></a>

#### L-Int: Konkrete und abstrakte Syntax

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Die **konkrete Grammatik** beschreibt, welche Texte gültige L-Int-Programme sind und welche Struktur ihr **Parse-Tree** hat. Ein L-Int-Ausdruck ist entweder ein Integer-Literal oder eine Addition beziehungsweise Subtraktion mit mindestens zwei Operanden.
>
> Die konkrete Syntax enthält Details wie Klammern und Hilfsregeln, die für die spätere Verarbeitung teilweise nicht mehr benötigt werden. Die **abstrakte Grammatik** beschreibt stattdessen die wesentlichen Ausdrucksformen als `IntLiteral`, `AddExpr` und `SubExpr`. Daraus entsteht ein **AST** (*abstract syntax tree*), in dem beispielsweise Klammern nicht als eigene Knoten vorkommen.
>
> Die AST-Knoten lassen sich in Java durch ein gemeinsames `Expr`-Interface und Records modellieren. Da der AST Addition und Subtraktion binär darstellt, muss festgelegt werden, wie Ausdrücke mit mehr als zwei Operanden in binäre Knoten übersetzt werden - eine einfache Form von "Desugaring".
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/XvJVwqA4i7Y)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-int-konkrete-und-abstrakte-syntax/521ec26e001d2f96fd2d1ec087036448)\]
>
> </details>

##### Erinnerung Lispy in der Sprachstufe L-Int

``` clojure
1                       ;; 1 (Integer)
(+ 1 2)                 ;; 1 + 2
(+ 1 2 3 4)             ;; 1 + 2 + 3 + 4
(- 10 (+ 3 5))          ;; 10 - (3 + 5)
(- (+ 1 2) (- 3 4))     ;; (1 + 2) - (3 + 4)
```

Lispy wird aus S-Expressions aufgebaut, die die folgende Form haben:

-   ein Atom der Form `x`, oder
-   ein Ausdruck der Form `(. x y)` (mit `x` u. `y` S-Expressions, `.` eine Operation oder Funktion oder ein Keyword; dabei dürfen beliebig viele S-Expressions als Operanden vorkommen - hier im Beispiel sind nur zwei angedeutet).

In der Sprachstufe L-Int haben wir als Atom nur Integer-Literale, und als Operatoren kennen wir nur `+` und `-`.

**Frage**: Wie können wir das formal definieren?

##### Konkrete Grammatik für L-Int

``` ebnf
eform ::= '(' '+' eform eform+ ')'
        | '(' '-' eform eform+ ')'
        | INT
INT   ::= [0-9]+

lint  ::= eform EOF
```

Diese konkrete Grammatik beschreibt die Struktur (Syntax) der Zeichenketten, die zulässige Ausdrücke in L-Int sind.

Ein Programm in L-Int besteht aus einer S-Expression `eform` ("e" wie "Expression" - diese `eform` sind Ausdrücke und evaluieren zu einem Wert), auf die ein `EOF`-Token folgt. Weitere Eingaben sind nicht zulässig.

Ein `eform` besteht aus drei Alternativen:

-   eine S-Expression mit einem `'+'` als Operator (Addition),
-   eine S-Expression mit einem `'-'` als Operator (Subtraktion),
-   ein Integer-Literal.

Das Integer-Literal ist ein Terminal-Symbol (Token) und wird über den regulären Ausdruck `[0-9]+` beschrieben. Es besteht aus mindestens einer oder beliebig vielen Ziffern. In der Definition von S-Expressions ist das ein "Atom".

> [!TIP]
>
> *Anmerkung*: Man kann hier zwischen der Tokenart (`INT`) und dem Lexem (konkrete Ziffernfolge, die im Lexer durch den regulären Ausdruck gematcht wird) unterscheiden. Das gilt auch für die "impliziten Token", die in der Grammatik direkt als Literal dargestellt werden, beispielsweise `'('`: Dies ist die Tokenart `LPAREN` mit dem Lexem "(".

Die beiden Ausdrücke für Addition und Subtraktion haben die Klammern und den Operator als Terminal-Symbol (Token), und bestehen dann aus mindestens zwei weiteren `eform`-Ausdrücken - das sind die Operanden. Über das `eform+` erlauben wir auch mehr als zwei `eform` als Operanden, das `+` ist hierbei ein Wiederholungsoperator der Grammatik (ein- oder mehrfach). Ein `*` würde "kein- oder mehrfach" bedeuten, das `?` entsprechend "ein- oder keinmal". Bitte nicht mit dem `'+'` verwechseln: Dies ist ein "implizites" Token, also ein Token, dessen Lexem hier statt der Tokenart verwendet wird.

Das nennt sich "konkrete Grammatik", weil wir hier ausdrücken, was gültige konkrete Programme sind.

> [!TIP]
>
> ###### Schreibweise konkrete Grammatik
>
> Wir orientieren uns an einer Mischung aus ANTLR-Grammatik und der Notation in ([Siek 2023](#ref-Siek2023python)).
>
> -   klein geschrieben: Nichtterminale (Produktionsregeln) der konkreten Syntax, etwa `eform`
> -   GROSS geschrieben: Terminal-Symbole (Token) des Lexers, etwa `INT` oder `EOF`
> -   in einfachen 'Anführungszeichen': unbenannte Terminale als konkrete Zeichenketten (implizite Token), etwa `'+'` oder `'('` - für diese gibt es ebenfalls Token im Lexer (`PLUS`, `LPAREN`)
> -   Wiederholungsoperatoren: beziehen sich auf den Ausdruck davor (ggf. klammern!)
>     -   `?`: "ein- oder keinmal"
>     -   `*`: "kein- oder mehrfach"
>     -   `+`: "ein- oder mehrfach"

> [!TIP]
>
> ###### Implizite Token
>
> Wir verwenden in der Grammatik an einigen Stellen aus Gründen der Lesbarkeit "implizite" Token. Das bedeutet, dass wir statt der Tokenart das dazugehörige Lexem angeben. Das kann man immer dann machen, wenn das Lexem fest ist: Für das Token `LPAREN` gibt es nur ein Lexem, nämlich "(".
>
> Beispiel: Wir haben die Form `'(' '+' eform eform+ ')'`. Statt der impliziten Token könnten wir hier auch wie üblich die Tokenart nutzen: `LPAREN PLUS eform eform+ RPAREN`.
>
> Bitte die impliziten Token nicht mit den Wiederholungsoperatoren der Grammatik verwechseln.

> [!IMPORTANT]
>
> Die Grammatik zeigt die Token und wie der Lexer `INT`, `'+'`, `'('` und `')'` erkennt: Für `INT` wurde ein regulärer Ausdruck definiert, der zum Erkennen von `INT` angewendet wird. Die "impliziten" Token wie `'('` werden direkt mit der angegebenen Zeichenfolge (hier "(") erkannt.
>
> Whitespace (Leerzeichen, Tabs, Zeilenumbrüche) werden vom Lexer ignoriert. Kommentare `;; ...` (bis zum Zeilenende) werden ebenfalls vom Lexer ignoriert. Dies muss man für Tools wie ANTLR explizit formulieren; in der Darstellung der konkreten Syntax in den Vorlesungsunterlagen sparen wir uns dies zugunsten einer besseren Lesbarkeit.
>
> `EOF` ist kein Zeichen in der Eingabe, es markiert lediglich das Ende der Eingabe und wird vom Lexer als End-of-Input-Token produziert.

##### Beispiel konkrete Syntax

Schauen wir uns an, wie der Ausdruck `(- (+ 1 2) 3)` als **Parse-Tree** aussieht.

**Text**: `(- (+ 1 2) 3)`

**Parse-Tree**:

                                   lint
                                  /    \
                             eform      EOF
                        _____/ | \ \______________
                       /       |  \      \        \
                     "("      "-"  eform  eform   ")"
                                   /         |
                            / | | \ \        |
                          "(" "+" ... ")"   INT
                               ...           |
                                            "3"

Wir starten mit der Startregel `lint`. Diese fordert ein `eform` und ein `EOF`, beide bilden die zweite Ebene. Das "(" gefolgt von einem "-" passt zur zweiten Alternative in der Regel `eform`, die beiden Token werden als Kinder des `eform`-Knotens eingetragen. Dann erwarten wir eine `eform eform+` und die schließende rechte Klammer ")". Der Teilausdruck "(+ 1 2)" passt auf `eform` (hier nur teilweise als Skizze dargestellt). Die "3" passt zu `eform+`, da hier mindestens eine oder beliebig viele `eform`-Ausdrücke erwartet werden und "3" zu der Alternative `INT` in `eform` passt.

> [!TIP]
>
> **Beobachtung**: Der Parse-Tree spiegelt die Strukturen der Grammatik wider und wird selbst bei unserer einfachen L-Int-Grammatik und der kleinen Eingabe bereits relativ komplex.

##### Konkrete Grammatik - Eigenschaften

-   Die konkrete Grammatik legt fest:
    -   Welche Eingabe-Strings **syntaktisch** gültige Programme sind
    -   Struktur des **Parse-Trees**

<!-- -->

-   Aber:
    -   Parse-Tree enthält **"technische" Details**:
        -   Klammern, `EOF`, ...
        -   Hilfs-Nonterminale (`eform`)
    -   Nicht optimal als interne Repräsentation für die Weiterverarbeitung

Die konkrete Grammatik ist gut, um zu entscheiden: Gehört ein String zur Sprache, ja oder nein? Und sie ermöglicht es uns, einen Recursive-Descent-Parser aus der Grammatik abzuleiten. Sie liefert für eine Eingabe eines syntaktisch korrekt formulierten Programms einen dazu passenden Parse-Tree, der strukturell entsprechend den Regeln in der Grammatik aufgebaut ist.

Aber sie enthält viele technische Hilfskonstrukte, z.B. `eform` oder explizite Klammern, die wir im weiteren Verlauf für die Semantik nicht zwingend brauchen. Für die weitere Verarbeitung ist es oft besser, eine aufgeräumtere und abstraktere Sicht auf das eingegebene Programm zu haben.

##### Konkrete vs. abstrakte Grammatik

-   **Konkrete Grammatik**:
    -   Wie der Code "auf dem Papier" (in der Eingabe) aussieht
    -   Enthält Syntaxdetails (Klammern, Keywords, Vorrangregeln)

<!-- -->

-   **Abstrakte Grammatik**:
    -   Wie wir den Code **im Compiler** modellieren
    -   Fokus auf Bedeutungsträger (z.B. `AddExpr`, `SubExpr`, `IntLiteral`)

Wir orientieren uns an der Darstellung in ([Siek 2023](#ref-Siek2023python)) und unterscheiden sehr bewusst zwischen **konkreter** und **abstrakter Grammatik**.

Die konkrete Grammatik beschreibt das, was der Parser sieht: der tatsächliche Text, inklusive aller Klammern und syntaktischen Konstrukte.

Die abstrakte Grammatik hingegen ist das Modell, das wir intern verwenden, um die Semantik zu definieren. Sie reduziert die Sprache auf die wesentlichen Knoten, die Bedeutung tragen.

##### Abstrakte Grammatik für L-Int

``` ebnf
Expr = IntLiteral(Int)
     | AddExpr(Expr, Expr)
     | SubExpr(Expr, Expr)

Lint = Expr
```

-   Keine `eform`-Regel mehr
-   Klammern, `EOF`, ... werden **nicht** als Knoten repräsentiert

Hier ist die abstrakte Grammatik von L-Int. Sie ist sehr kompakt: Ein Ausdruck ist entweder eine Ganzzahl, eine Addition oder eine Subtraktion. Wir geben dabei auch die Typen der Parameter vor: Die Argumente von `AddExpr` und `SubExpr` sind ihrerseits wieder `Expr`, und das `IntLiteral` wird über einem Integerwert gebildet. Klammern kommen hier nicht mehr vor - sie beeinflussen nur, wie wir beim Parsen den Baum bauen, nicht den Typ der Knoten. Diese abstrakte Grammatik bildet direkt ab, welche Bestandteile der Struktur des Programms wir für die semantische Auswertung unterscheiden wollen.

Mit der abstrakten Grammatik beschreiben wir den *abstract syntax tree* (**AST**).

> [!TIP]
>
> ###### Schreibweise abstrakte Grammatik
>
> Die abstrakte Grammatik entspricht der Definition von algebraischen Datentypen (**ADT**). Da wir das in die Implementierungssprache Java übertragen, nutzen wir hier die Konventionen aus Java und schreiben alle Datentypen (spätere Interfaces und Records/Klassen) in UpperCamelCase.
>
> Mit `Int` ist ein Integer-Datentyp gemeint, d.h. wir könnten das in Java entweder als `int` oder als `Integer` schreiben.
>
> Wir werden später Listen benötigen. Diese werden mit `[]` ausgedrückt, d.h. `[Int]` würde eine Liste mit Integerwerten bedeuten.

##### Beispiel abstrakte Syntax (AST)

Schauen wir uns nun an, wie der Ausdruck `(- (+ 1 2) 3)` als **AST** aussieht.

**Text**: `(- (+ 1 2) 3)`

**AST**:

                                    SubExpr
                                   /       \
                              AddExpr    IntLiteral
                              /     \         |
                       IntLiteral IntLiteral  3
                           |          |
                           1          2

Wir starten mit einer Subtraktion (`SubExpr`). Der linke Operand ist eine Addition (`AddExpr`). Alle Integer werden über `IntLiteral` repräsentiert.

> [!IMPORTANT]
>
> ###### Desugaring
>
> Wir haben für den AST nur *binäre* Knoten modelliert, während der Parse-Tree variadisch ist und mehr als zwei Operanden beispielsweise in der Addition erlaubt. Dies muss an einer geeigneten Stelle entsprechend umgeformt werden, beispielsweise noch direkt im Parser oder in einem nachgelagerten Lauf ("*Pass*") über den AST.
>
> Beispiel: Wenn wir den Ausdruck `(+ 1 2 3)` betrachten, würde der Parse-Tree hier einen `eform`-Knoten mit drei Operanden beinhalten. Dies können wir nicht direkt im AST repräsentieren. Dazu müssen wir beim Erzeugen des AST den Ausdruck geeignet klammern (typisch wäre hier eine Klammerung von links nach rechts): `(+ (+ 1 2) 3)` und dazu den passenden AST erzeugen:
>
>     AddExpr(
>         AddExpr(
>             IntLiteral(1),
>             IntLiteral(2)
>         ),
>         IntLiteral(3)
>     )
>
> `(+ 1 2 3)` ist also nur "**syntaktischer Zucker**" für `(+ (+ 1 2) 3)`. Die gezeigte Vereinfachung ist eine besonders einfache Form der Vereinfachung/Umformung (auch "**Desugaring**" genannt).

##### AST in Java: Definition

Die abstrakte Grammatik übersetzen wir jetzt direkt in Java-Klassen. Wir modellieren jedes Element der abstrakten Grammatik mit passenden Java-Typen:

``` java
public interface Expr {}

public record AddExpr(Expr left, Expr right) implements Expr {}
public record SubExpr(Expr left, Expr right) implements Expr {}
public record IntLiteral(int value) implements Expr {}
```

Die Regel `Expr` in der abstrakten Grammatik kann aus verschiedenen Alternativen bestehen. Wir modellieren `Expr` als Interface, von dem die Alternativen ableiten. Jede dieser Alternativen *ist* eine `Expr`.

Für die Alternativen brauchen wir Datentypen, die ihrerseits Felder speichern können: `AddExpr(Expr, Expr)` muss zwei `Expr` als Kind-Ausdrücke speichern. Jede dieser Formen wird als `record` definiert, was uns Konstruktor, Zugriffsmethoden und `toString` automatisch mitliefert. So bekommen wir eine sehr knappe, typsichere AST-Repräsentation, die gut mit Pattern Matching zusammenspielt. (Wir könnten hier auch normale Klassen nutzen, müssten aber den ganzen Boilerplate-Code selbst schreiben.)

Diese Struktur bildet unseren AST in L-Int und wird in späteren Sprachstufen erweitert.

Die Startregel `Lint = Expr` soll vor allem ausdrücken, dass alle L-Int-Programme aus *einem* `Expr`-Ausdruck bestehen. Diese wird deshalb nicht in den AST-Typen umgesetzt, sondern findet später im Parser und Interpreter Beachtung.

> [!TIP]
>
> ###### Sealed Interfaces
>
> Normalerweise würde man das gemeinsame Interface als `sealed` Interface modellieren:
>
> ``` java
> public sealed interface Expr permits AddExpr, SubExpr, IntLiteral {}
>
> public record AddExpr(Expr left, Expr right) implements Expr {}
> public record SubExpr(Expr left, Expr right) implements Expr {}
> public record IntLiteral(int value) implements Expr {}
> ```
>
> Das hat den Vorteil, dass wir später in den `switch`-Expressions keinen `default`-Zweig brauchen und der Compiler automatisch darauf achtet, dass wir immer alle Fälle abgedeckt haben.
>
> Da wir unsere Sprachstufen aber inkrementell aufeinander aufbauen, werden wir im Laufe der Zeit immer weitere AST-Knoten hinzufügen. Wenn unser gemeinsames Interface `Expr` nun `sealed` wäre, würden wir im alten Code entsprechende Fehler bekommen, weil wir dort ja noch nicht die neuen Fälle kennen (und auch nicht kennen wollen). D.h. wir müssten dann doch wieder mit `default` arbeiten - und damit ist `sealed` nur noch halb so nützlich (schützt nur noch vor unbeabsichtigten Ableitungen).

##### AST in Java: Beispielkonstruktion

**Text**: `(- (+ 1 2) 3)`

**AST**:

                                    SubExpr
                                   /       \
                              AddExpr    IntLiteral
                              /     \         |
                       IntLiteral IntLiteral  3
                           |          |
                           1          2

**AST direkt in Java**:

``` java
    Expr e = new SubExpr(
        new AddExpr(
            new IntLiteral(1),
            new IntLiteral(2)
        ),
        new IntLiteral(3)
    );
```

Hier konstruieren wir den AST für `(- (+ 1 2) 3)` von Hand in Java. Das ist wichtig, um die Struktur zu verinnerlichen. Später wird der Parser genau solche Bäume für uns erzeugen. Wir können hier gut sehen, wie der abstrakte Syntaxbaum eins zu eins im Code auftaucht. Um die Tests beispielsweise für den Interpreter vom Parser zu entkoppeln, dienen uns genau solche manuell erstellten AST als direkte Eingabe.

##### Wrap-up

-   Zwei Sichtweisen auf L-Int:
    -   Konkrete Grammatik: Syntax der Eingabe-Strings
    -   Abstrakte Grammatik: AST-Struktur

<!-- -->

-   Konkrete Grammatik:
    -   Regeln und Terminale
    -   Akzeptiert eine Eingabe
    -   Erzeugt dabei einen Parse-Tree
    -   Erlaubt das Ableiten eines Parsers
-   Abstrakte Grammatik:
    -   Modellierung als algebraische Datentypen
    -   Umsetzung in Java: Interfaces und Klassen/Records

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Zum Thema konkrete vs. abstrakte Syntax findet sich eine schöne Darstellung in ([Siek 2023](#ref-Siek2023python)): Kapitel 1 "Preliminaries". In ([Nystrom 2021](#ref-Nystrom2021)) kann man zum Thema Grammatik und AST in Kapitel 5 "Representing Code" nachlesen.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen konkreter und abstrakter Syntax erklären.
> -   k2: Ich kann Parse-Tree und AST unterscheiden und erläutern, welche Syntaxdetails im AST weggelassen werden.
> -   k3: Ich kann für einen gegebenen L-Int-Ausdruck den passenden Parse-Tree beziehungsweise AST skizzieren.
> -   k3: Ich kann einen L-Int-AST mit den passenden Java-Records konstruieren.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Was ist ein gültiger L-Int-Ausdruck?**
>
> Ordnen Sie die folgenden Eingaben in zwei Gruppen: nach der konkreten Grammatik gültig und nicht gültig. Begründen Sie Ihre Entscheidung jeweils mit Bezug auf die Grammatik.
>
> ``` clojure
> (+ 1 2)
> (+ 1)
> (- 1 2 3)
> (+ 1 (- 2 3))
> (+ 1 2) 3
> ```
>
> Zusatzfrage: Welche Rolle spielt `EOF` bei der Entscheidung?
>
> **Vom Parse-Tree zum AST**
>
> Betrachten Sie den Ausdruck:
>
> ``` clojure
> (- (+ 1 2 3) 4)
> ```
>
> 1.  Skizzieren Sie den **Parse-Tree**. Achten Sie darauf, welche Klammern, Operatoren und `eform`-Knoten in der konkreten Grammatik vorkommen.
> 2.  Erzeugen Sie den **AST** mit der in der Vorlesung gewählten links-nach-rechts-Klammerung für mehr als zwei Operanden.
> 3.  Markieren Sie, welche Teile der konkreten Syntax im AST nicht als eigene Knoten auftauchen.
>
> **Mehrere Operanden, binärer AST**
>
> Die konkrete Grammatik erlaubt den Ausdruck:
>
> ``` clojure
> (- 10 3 2)
> ```
>
> Der AST kann `SubExpr` aber nur mit zwei Operanden darstellen.
>
> 1.  Schreiben Sie die Klammerung auf, die sich aus der links-nach-rechts-Konvention ergibt.
> 2.  Erstellen Sie den passenden AST mit den Java-Records.
> 3.  Vergleichen Sie ihn mit der alternativen Klammerung von rechts nach links. Sind die beiden ASTs strukturell gleich?
>
> </details>

<a id="id-d8a55d89d69aa672b84f607d0f4d791de1cb29a3"></a>

#### L-Int: Von Ausdrücken zum Interpreter

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Ein AST-basierter Interpreter besteht oft aus einem "Dispatch": Man traversiert mit einer `eval()`-Funktion den AST und ruft je nach Knotentyp die passende Funktion auf. Dabei werden bei Ausdrücken (*Expressions*) Werte berechnet und zurückgegeben ("eval" von "evaluieren" - "auswerten"), d.h. hier hat man einen Rückgabewert und ein entsprechendes `return` im `switch`/`case`, während man bei Anweisungen (*Statements*) keinen Rückgabewert hat.
>
> Der Dispatch (Aufruf der zum Knotentyp passenden Funktion) kann wahlweise per Visitor-Pattern oder manueller Traversierung mit `switch`/`case` erfolgen.
>
> Der Wert von Literalen ergibt sich direkt durch die Übersetzung des jeweiligen Werts in den passenden Typ der Implementierungssprache. Bei komplexeren Ausdrücken interpretiert man zunächst die Teilausdrücke durch den rekursiven Aufruf von `eval()` für die jeweiligen AST-Kindknoten und berechnet daraus das gewünschte Ergebnis.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/aFEBQbNgTXs)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-int-von-ausdrcken-zum-interpreter/e98d1ff213e01714a919f975dc8179e2)\]
>
> </details>

##### Von AST zu Werten: Idee

-   Gegeben: Lexer/Parser haben einen AST aufgebaut
-   Gesucht: `eval(expr)` berechnet einen **Wert**

<!-- -->

-   Beispiele:
    -   `eval( IntLiteral(1) )` $\to$ `1`
    -   `eval( AddExpr(IntLiteral(1), IntLiteral(2)) )` $\to$ `3`

<!-- -->

-   Frage:
    -   Wie repräsentieren wir solche Werte sauber im Code?

Der nächste Schritt: Aus dem AST wollen wir konkrete Ergebnisse berechnen. Dazu definieren wir eine Funktion wie `eval()`, die einen `Expr`-Knoten nimmt und einen Wert zurückgibt. Bei L-Int sind das Integerwerte, aber wir wollen die Architektur so wählen, dass wir später problemlos weitere Typen hinzufügen können. Daher abstrahieren wir Werte ebenfalls in einer kleinen Hierarchie.

##### Value-Hierarchie: Motivation

Erinnerung: Unsere konkrete Syntax für L-Int sah so aus:

``` ebnf
Expr = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
Lint = Expr
```

-   L-Int: Nur ganze Zahlen
-   Später:
    -   Booleans
    -   Funktionen
    -   Objekte

$\to$ `Value` als gemeinsamer Basistyp für Laufzeitwerte

Aktuell könnten wir streng genommen einfach `int` als Rückgabetyp verwenden. Aber wir planen ja schon die nächsten Sprachstufen: Booleans, Funktionen, Objekte, Klassen. Deshalb lohnt es sich, von Anfang an eine `Value`-Abstraktion einzuführen. So müssen wir den Interpreter später nicht grundlegend umbauen, sondern können die Value-Hierarchie einfach erweitern.

##### Value-Hierarchie in Java

``` java
public interface Value {}

public record IntVal(int v) implements Value {}
```

-   Klar getrennt von `Expr` (Syntax vs. Laufzeitwerte)

Wir müssen die Typen der Zielsprache (hier Lispy) auf unsere Implementierungssprache mappen (hier Java). D.h. die in der Zielsprache verwendeten (primitiven) Typen müssen auf passende Typen der Sprache, in der der Interpreter selbst implementiert ist, abgebildet werden.

`Value` wird unser Basistyp für Laufzeitwerte, von dem die verschiedenen Typen für Werte ableiten werden. Aktuell betrachten wir nur Integer, die wir über den Subtyp `IntVal` modellieren. Später werden weitere Typen hinzukommen.

> [!IMPORTANT]
>
> **Wichtig**: `Expr` beschreibt die abstrakte Syntax, also die Struktur des Programms, und `Value` beschreibt die Ergebnisse der Auswertung zur Laufzeit. Diese Trennung hilft uns später auch bei Typprüfung und Fehlerbehandlung.

##### Tree-Walking-Interpreter: Grundidee

-   Funktion: `Value eval(Expr expr)`

<!-- -->

-   Idee:
    -   Rekursiv über den AST laufen
    -   Pro Knotentyp die passende Operation ausführen:
        -   Literal (Integer): Als Integerwert zurückgeben
        -   Ausdruck (Addition, Subtraktion): linke und rechte Seite zu Integerwerten evaluieren, die Operation ausführen, Ergebnis als Integerwert zurückgeben

Der Tree-Walking-Interpreter ist im Kern eine rekursive Funktion über dem AST. Für jeden Knotentyp - Literal, Addition, Subtraktion - definieren wir, wie er auszuwerten ist. Das ist eine direkte Implementierung der operationalen Semantik unserer Sprache: Wir sagen dem Rechner Schritt für Schritt, wie die Auswertung funktioniert.

##### Interpreter für L-Int-Expressions in Java (Pattern Matching)

``` java
public class InterpreterLint {

    public Value eval(Expr expr) {
        return switch (expr) {
            case IntLiteral(var v) -> new IntVal(v);

            case AddExpr(var l, var r) -> {
                int a = asInt(eval(l));
                int b = asInt(eval(r));
                yield new IntVal(a + b);
            }

            // TODO: SubExpr

            default -> throw new RuntimeException("unexpected expression: " + expr);
        };
    }
}
```

Hier sehen wir die (teilweise) Implementierung unseres L-Int-Interpreters.

Die `eval()`-Methode bildet das Kernstück des (AST-traversierenden) Interpreters für Ausdrücke. Hier wird passend zum aktuellen AST-Knoten die passende Methode des Interpreters aufgerufen.

Wir nutzen Pattern Matching in einer `switch`-Expression über dem AST-Typ `Expr`. Wir könnten hier auch das Visitor-Pattern nutzen - wichtig ist nur, dass der Baum rekursiv traversiert wird und für jeden Knoten die richtige Aktion durchgeführt wird.

###### Hilfsmethode

Die Hilfsmethode `asInt()` in `InterpreterLint` könnte so aussehen:

``` java
protected int asInt(Value v) {
    if (v instanceof IntVal(int val)) return val;
    throw new RuntimeException("number expected");
}
```

###### Literale auswerten

Das ist der einfachste Teil ... Die primitiven Typen der Zielsprache Lispy müssen als Datentyp der Interpreter-Programmiersprache Java ausgewertet werden.

In der abstrakten Grammatik hatten wir definiert:

``` ebnf
Expr  = IntLiteral(Int)
```

Im AST werden also Knoten vom Typ `IntLiteral` angelegt, um die Integer-Literale zu repräsentieren.

Für jedes `IntLiteral` erzeugen wir nun im L-Int-Interpreter ein `IntVal`.

###### Ausdrücke auswerten

Für Ausdrücke hatten wir in der abstrakten Grammatik für L-Int definiert:

``` ebnf
Expr  = AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
```

Wir bekommen im AST also Knoten vom Typ `AddExpr` für eine Addition bzw. vom Typ `SubExpr` für eine Subtraktion. Beide Knoten haben jeweils ein linkes und ein rechtes Kind vom Typ `Expr`.

Für `AddExpr` und `SubExpr` werten wir zunächst die beiden Operanden rekursiv aus und kombinieren die Ergebnisse passend. Das entspricht genau der mathematischen Intuition von Addition und Subtraktion, nur eben explizit im Code ausgedrückt.

**Wichtig**: Die Subtraktion (Auswertung von `SubExpr`) fehlt hier und dient als kleine Übung.

> [!IMPORTANT]
>
> ###### Fehlerbehandlung und Fehlermeldungen
>
> Die meisten möglichen Fehlerzustände sind bereits durch den Lexer und Parser (und in späteren Sprachstufen während der semantischen Analyse) abgefangen worden. Falls zur Laufzeit die Auswertung der beiden Summanden keine Zahl ergibt, würde eine Java-Exception geworfen, die der Aufrufer an geeigneter Stelle fangen und behandeln muss. Der Interpreter soll sich ja nicht mit einem Stack-Trace verabschieden, sondern soll eine Fehlermeldung präsentieren und danach normal weiter machen ...
>
> Die hier gezeigte Fehlerbehandlung ist nur sehr rudimentär, um nicht zu sehr von den Kernkonzepten für unsere Veranstaltung abzulenken. In der Praxis würde man hier deutlich komplexere Fehlerbehandlung machen, beispielsweise auf die Zeile und Spalte in der Eingabe hinweisen. Gute Fehlerbehandlung ist eine Wissenschaft für sich. Vergleichen Sie einmal die Fehler, die Python ausgibt, und die Meldungen beispielsweise von Rust.

> [!TIP]
>
> ###### REPL: Read-Eval-Print-Loop
>
> In den Beispielen in dieser Veranstaltung wird immer davon ausgegangen, dass ein komplettes Programm eingelesen, geparst, vorverarbeitet und dann interpretiert wird.
>
> Für einen interaktiven Interpreter würde man in einer Schleife die Eingaben lesen, parsen und vorverarbeiten und dann interpretieren. Dabei würden jeweils der AST und die Symboltabelle und das Environment *ergänzt*, damit die neuen Eingaben auf frühere verarbeitete Eingaben zurückgreifen können. Durch die Form der Schleife "Einlesen - Verarbeiten - Auswerten" hat sich auch der Name "*Read-Eval-Loop*" bzw. "*Read-Eval-Print-Loop*" (**REPL**) eingebürgert.

> [!TIP]
>
> ###### Exkurs Expressions (Ausdrücke) vs. Statements (Anweisungen)
>
> In Programmiersprachen unterscheiden wir häufig **Expressions** (*Ausdrücke*) und **Statements** (*Anweisungen*).
>
> Expressions sind dabei syntaktische Konstrukte einer Programmiersprache, die (in einem gegebenen Kontext) zu einem Wert **evaluiert** werden können. Typische Expressions sind beispielsweise Ausdrücke wie `(+ 2 3)` oder `(foo 42)` ... In manchen Sprachen sind beispielsweise auch Zuweisungen Expressions: `v = 42 + 7;` würde in C der Variablen `v` den Wert 49 zuweisen, dies ist gleichzeitig auch der Wert des gesamten Ausdrucks. Man könnte in C also Dinge formulieren wie `if (v = 42 + 7) ...` (wobei das Interpretieren eines Integers in einem bool'schen Kontext nochmal ein anderes Problem ist).
>
> Statements sind syntaktische Konstrukte in Programmiersprachen, die **ausgeführt** werden können und dabei in der Regel einen Zustand im Programm verändern, also einen Seiteneffekt haben. Die Ausführung eines Statements hat normalerweise keinen Wert an sich. Typische Beispiele sind Zuweisungen `v = 7`, Kontrollfluss `if (...) then {...} else {...}`, Schleifen `for x in foo: ...`, `switch/case`-Statements. (Es gibt aber auch Programmiersprachen, wo ein `if/then/else`-Konstrukt eine Expression ist, also bei der Ausführung einen Wert ergibt.) Expressions können in den meisten Programmiersprachen Teile von Statements bilden: In `v = 42 + 7` ist die gesamte Zuweisung eine Anweisung (Seiteneffekt: die Variable `v` hat danach einen anderen Zustand), und der Teil `42 + 7` ist ein Ausdruck, der ausgewertet werden kann und üblicherweise den Wert 49 ergibt (außer man beauftragt ein LLM mit der Auswertung). In C-ähnlichen Sprachen kann durch Hinzufügen eines Semikolons aus dem Ausdruck `42 +7` eine Anweisung gemacht werden ...
>
> Vergleiche auch ([Nystrom 2021](#ref-Nystrom2021)), Kapitel 6 "Parsing Expressions", Kapitel 7 "Evaluating Expressions" und Kapitel 8 "Statements and State", aber auch [Wikipedia: Expression](https://en.wikipedia.org/wiki/Expression_(computer_science)) und [Wikipedia: Statement](https://en.wikipedia.org/wiki/Statement_(computer_science)). Wir werden uns an späterer Stelle noch darum kümmern.

##### Interpreter in Aktion

Beispiel:

``` java
    // (- (+ 1 2) 3)
    Expr expr =
        new SubExpr(
            new AddExpr(new IntLiteral(1), new IntLiteral(2)),
            new IntLiteral(3)
        );

    var interp = new InterpreterLint();
    Value result = interp.eval(expr);
    // result: IntVal(0)
```

Wenn wir den eben gezeigten Ausdruck `(1 + 2) - 3` mit unserem Interpreter auswerten, erhalten wir erwartungsgemäß `0`, verpackt als `IntVal`.

An der Stelle müssen wir den AST noch manuell konstruieren. In Zukunft bekommt der Interpreter diesen AST aber vom Lexer und Parser, und oft werden wir noch weitere Verarbeitungsschritte haben ("Semantische Analyse"), bevor der AST schließlich zum Interpreter gelangt und ausgewertet wird.

##### Wrap-up

-   Interpreter simulieren die Programmausführung
    -   Code ausführen: Read-Eval-Loop (REPL)
-   Tree-Walking-Interpreter traversieren den AST
-   Auswertung der (Expression-) Knoten mit `eval(Expr e)`

Wir haben heute den semantischen Kern von L-Int gebaut. Wir haben eine Value-Hierarchie in Java implementiert und einen Interpreter, der ASTs für L-Int auswertet. In der nächsten Sitzung geht es darum, wie wir diese ASTs automatisch aus Quelltext erzeugen: mit einem handgeschriebenen Lexer und einem Recursive-Descent-Parser.

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Zum Thema Auswertung von Ausdrücken im AST findet sich eine schöne Darstellung in ([Nystrom 2021](#ref-Nystrom2021)) in Kapitel 7 "Evaluating Expressions". Siek ([2023](#ref-Siek2023python)) beschäftigt sich mit der Interpretation von einfachen Ausdrücken in Kapitel 1 "Preliminaries".
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k3: Ich kann die Traversierung von ASTs implementieren: Pattern Matching mit `switch`-Expresssion oder Visitor-Pattern
> -   k3: Ich kann bei der Traversierung des AST die dort abgelegten Ausdrücke auswerten
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Den Interpreter beim Arbeiten beobachten**
>
> Gegeben ist folgender AST:
>
> ``` java
>     Expr expr =
>         new SubExpr(
>             new AddExpr(new IntLiteral(4), new IntLiteral(2)),
>             new AddExpr(new IntLiteral(1), new IntLiteral(3))
>         );
> ```
>
> Verfolgen Sie den Aufruf von `eval(expr)` Schritt für Schritt:
>
> 1.  In welcher Reihenfolge werden die AST-Knoten ausgewertet?
> 2.  Welcher Wert wird jeweils zurückgegeben?
> 3.  Welchen endgültigen Wert liefert der Interpreter?
>
> Notieren Sie das Ergebnis beispielsweise als **Tabelle** mit den Spalten **Knoten**, **ausgewertete Kinder** und **Rückgabewert**.
>
> **Den fehlenden Fall ergänzen**
>
> Die im Skript gezeigte `eval()`-Methode behandelt `IntLiteral` und `AddExpr`, aber noch nicht `SubExpr`.
>
> Ergänzen Sie den passenden `case`-Zweig. Entwickeln Sie anschließend zwei kleine Tests, die zeigen, dass Ihre Implementierung korrekt ist. Einer der Tests soll insbesondere aufdecken, ob versehentlich die Operanden vertauscht wurden.
>
> **Woher kann ein Laufzeitfehler kommen?**
>
> In den arithmetischen Fällen wird `Value.asInt(...)` aufgerufen. Diese Methode wirft eine `Exception`, wenn der übergebene Wert kein `IntVal` ist.
>
> Diskutieren Sie:
>
> -   Kann `Value.asInt(...)` bei einem AST, der nur aus den aktuell definierten L-Int-Knoten besteht, tatsächlich fehlschlagen?
> -   Warum könnte die Methode trotzdem einen Laufzeitfehler prüfen und nicht einfach einen Cast verwenden?
> -   Was ist der Unterschied zwischen einem `Expr`-Knoten und einem `Value`?
>
> </details>

<a id="id-ace9fbbfab20407167957763e345b4cb8130dc1b"></a>

#### L-Int: Lexer - Handcodierte Implementierung

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Der Lexer (auch "Scanner") soll den Zeichenstrom in eine Folge von Token zerlegen. Zur Spezifikation der Token werden reguläre Ausdrücke verwendet.
>
> Von Hand implementierte Lexer arbeiten üblicherweise iterativ und durchlaufen die Eingabe schrittweise von links nach rechts. Dabei verarbeiten wir immer das aktuelle Zeichen im Eingabestrom.
>
> Lexer sollten möglichst effizient sein, da sie noch direkt auf der niedrigsten Abstraktionsstufe arbeiten und u.U. oft durchlaufen werden.
>
> Die Palette an Fehlerbehandlungsstrategien im Lexer reicht von "aufgeben" über den "Panic Mode" ("gobbeln" von Zeichen, bis wieder eines passt) und Ein-Schritt-Transformationen bis hin zu speziellen Lexer-Regeln, die beispielsweise besonders häufige Typos abfangen.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/IuDKnPiWD94)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-int-lexer-handcodierte-implementierung/9116abd700f5a4580cf929349c34f44a)\]
>
> </details>

##### Lexer: Erzeugen eines Token-Stroms aus einem Zeichenstrom

Aus dem Eingabe(-quell-)text

``` clojure
;; demo
(+ 1 222 )
```

erstellt der Lexer (oder auch Scanner genannt) eine Sequenz von Token:

    <LPAREN, "(">   <PLUS, "+">   <INT, "1">   <INT, "222">   <RPAREN, ")">

Wir wollen den Eingabetext (Zeichenstrom) in *abstraktere Einheiten* aufsplitten: die **Token**.

Jedes Token hat einen **Typ** und speichert ein **Lexem** - das ist der Teil der Eingabe, der zu dem Token gematcht wurde.

Der Lexer versucht anhand von Regeln (reguläre Ausdrücke) zu erkennen, welche Token in der Eingabe vorkommen. In der Regel geht man zeichenweise von links nach rechts durch die Eingabe und versucht anhand des aktuellen Zeichens zu erkennen, welches Token hier beginnt. Bei Mehrdeutigkeiten muss man entsprechend noch weitere folgende Zeichen mit einbeziehen.

> [!IMPORTANT]
>
> ###### Definition wichtiger Begriffe
>
> -   **Token**: Tupel `(Tokenname, optional: Wert)`
>
>     Der Tokenname ist ein abstraktes Symbol, welches eine lexikalische Einheit repräsentiert (Kategorie). Die Tokennamen sind die Eingabesymbole für den Parser.
>
>     Token werden i.d.R. einfach über ihren Namen referenziert. Token werden häufig zur Unterscheidung von anderen Symbolen in der Grammatik in Fettschrift oder mit großen Anfangsbuchstaben geschrieben.
>
>     Ein Token kann einen Wert haben, etwa eine Zahl oder einen Bezeichner, der auf das zum Token gehörende Pattern gematcht hatte (also das Lexem). Wenn der Wert des Tokens eindeutig über den Namen bestimmt ist (im Beispiel oben beim Komma oder den Klammern), dann wird häufig auf den Wert verzichtet.
>
> -   **Lexeme**: Sequenz von Zeichen im Eingabestrom, die auf ein Tokenpattern matcht und vom Lexer als Instanz dieses Tokens identifiziert wird.
>
> -   **Pattern**: Beschreibung der Form eines Lexems
>
>     Bei Schlüsselwörtern oder Klammern etc. sind dies die Schlüsselwörter oder Klammern selbst. Bei Zahlen oder Bezeichnern (Namen) werden i.d.R. reguläre Ausdrücke zur Beschreibung der Form des Lexems formuliert.
>
> -   **Lexer**: zerteilt Zeichenstrom (Eingabe) in eine Folge von Wörtern (Token)
>
> -   **Parse Tree**: repräsentiert die Struktur der Sätze, wobei jeder Knoten dem Namen einer Regel der Grammatik entspricht. Die Blätter bestehen aus den Token samt ihren Werten.
>
> -   **Grammatik**: Regeln für den Aufbau der betrachteten Sprache (formale Beschreibung der Wörter und Sätze)

##### Modellierung der Token

``` ebnf
eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT   ::= [0-9]+
```

``` java
public enum TokenKind {
    PLUS, MINUS, LPAREN, RPAREN, SEMI,
    INT,  // [0-9]+
    EOF
}

public record Token(TokenKind kind, String lexeme) {}
```

> [!TIP]
>
> ###### Design-Diskussion: Modellierung Token
>
> Es gibt verschiedene Möglichkeiten, Token zu modellieren.
>
> Aus der C-Welt stammt die gezeigte Modellierung: Man nutzt ein Enum, um die Tokenarten zu modellieren. (Wir werden dieses Enum im Laufe des Semesters noch deutlich ergänzen.) Für die Repräsentation der Token nutzt man dann eine gemeinsame Daten-Klasse, die einfach die Tokenart und das Lexem kombiniert. Das ist übersichtlich, allerdings muss man für Token wie `PLUS` das Lexem "+" dann unnötigerweise nochmal explizit mit speichern.

> [!IMPORTANT]
>
> ###### Weitere Token und Eigenschaften
>
> Token enthalten oft auch Positionen oder Quelltextbereiche (Zeile, Spalte, Start- und Endindex). Das erleichtert anständige Fehlermeldungen erheblich.
>
> `EOF` ist ein synthetisches Token und hat kein Lexem aus dem Quelltext. Das hier verwendete "`<EOF>`" ist eine mögliche Debug-Darstellung, aber kein tatsächliches Lexem.

##### Grundstruktur eines Lexers

``` java
public class LispyLexerLint {
    protected String source;
    protected int current;

    public List<Token> scan(String input) {
        source = input;  current = 0;
        List<Token> tokens = new ArrayList<>();

        do tokens.add(nextToken());
        while (tokens.getLast().kind() != EOF);

        return tokens;
    }

    // Arbeitsmethode: nextToken()
    // Hilfsmethoden:  isAtEnd(), peek(), advance() ...
}
```

Der Lexer läuft über den Eingabestring und erzeugt eine vollständige Liste mit Token. Irrelevante Zeichen wie Whitespace und Kommentare werden dabei immer wieder entfernt (s.u.).

Die Einsprungsfunktion `scan()` stützt sich dabei auf der zentralen Hilfsmethode `nextToken()` ab, die das nächste Token an der aktuellen Eingabeposition bildet. Die Implementierung ist algorithmisch einfach: Wir schauen uns das aktuelle Zeichen an, entscheiden, um welchen Token-Typ es sich handelt, und rücken den Positionszeiger entsprechend vor. Falls nötig, ziehen wir weitere Zeichen in diese Entscheidung mit ein.

**Anmerkung**: In Lispy werden Whitespaces und Kommentare in späteren Verarbeitungsstufen nicht mehr benötigt und deshalb entfernt. In Sprachen wie Python spielen Whitespaces aber eine wichtige syntaktische Rolle und werden deshalb geeignet als Token erfasst und an den Parser weitergegeben.

> [!TIP]
>
> ###### Design-Diskussion: Schnittstelle Lexer
>
> In der gezeigten Variante verarbeitet der Lexer den *kompletten* Input und erzeugt (falls möglich) eine *vollständige Liste* mit den zur Eingabe gehörenden Token. Der nachfolgende Parser kann damit vom Lexer entkoppelt werden und bekommt als Input einfach eine Liste mit Token und arbeitet auf dieser Liste - die Parserimplementierung muss nicht wissen, dass es eine Klasse `Lexer` gibt und wie diese aussieht. Der Preis ist dabei möglicher Mehrbedarf an Speicher und möglicherweise schlechtere Fehlermeldungen.

##### Partielle Beispielimplementierung Lexer für L-Int

``` java
protected Token nextToken() {
    skipIrrelevant();

    if (!isAtEnd()) {
        char c = advance();

        if (Character.isDigit(c)) {
            String lexeme = c + readWhile(Character::isDigit);
            return Token.from(INT, lexeme);
        }
        return switch (c) {
            case '(' -> Token.from(LPAREN);
            case '+' -> Token.from(PLUS);
            default -> throw new RuntimeException("unexpected character");
        };
    }
    return Token.from(EOF);
}
```

Hier wird eine typische Implementierung von `nextToken()` gezeigt.

Irrelevante Zeichen wie Whitespace und Kommentare werden zu Beginn entfernt (übersprungen). Falls wir danach nicht am Ende der Eingabe sind, können wir das aktuelle Zeichen lesen und entscheiden, welches Token hier vorliegt (oder beginnt). Gelesene Zeichen werden aus der Eingabe "entfernt": Beim Aufruf von `advance()` wird der Index `current` inkrementiert (falls möglich).

Wenn das aktuelle Zeichen eine Ziffer ist, lesen wir so lange weiter, bis keine Ziffer mehr folgt, und erzeugen ein `INT`-Token. Andernfalls unterscheiden wir anhand des Zeichens die Operatoren und Klammern. Unbekannte Zeichen führen zu einem Fehler. Das ist im Kern das, was auch generierte Lexer tun.

Falls wir am Ende der Eingabe angelangt sind, erzeugen wir das synthetische Token `EOF` für den Parser.

**Wichtig**: Die Subtraktion und die Behandlung der schließenden Klammer fehlen hier und dienen als kleine Übung.

*Anmerkung*: Häufig findet man im Lexer keinen "schönen" objektorientierten Ansatz. Das hat häufig Performancegründe ...

> [!TIP]
>
> ###### Nützliche Hilfsmethoden für Token
>
> Um beim Erzeugen der Token nicht immer wieder `new` schreiben zu müssen, und um nicht bei Token mit festem Lexem dieses immer wieder extra angeben zu müssen, kann man sich einige statische `from()`-Hilfsmethoden im Enum `Token` definieren, die aus dem Tokentyp das passende Token erzeugen (vgl. Challenge).

##### Hilfsfunktionen im Lexer: Zeichenhandling

``` java
protected boolean isAtEnd() { return current >= source.length(); }

protected char peek() { return peek(0); }
protected char peek(int la) {
    if (la < 0 || current + la >= source.length()) return '\0';
    return source.charAt(current + la);
}

protected char advance() { return isAtEnd() ? '\0' : source.charAt(current++); }

protected boolean skipIrrelevant() {}  // Homework

protected String readWhile(Predicate<Character> pred) {
    StringBuilder sb = new StringBuilder();
    while (!isAtEnd() && pred.test(peek())) sb.append(advance());
    return sb.toString();
}
```

Um nicht immer wieder manuell mit dem Index `current` und der Eingabe `source` hantieren zu müssen (das hat sich als sehr fehlerträchtig herausgestellt), definiert man sich typischerweise einige Hilfsmethoden. Die hier gezeigten Namen sind tatsächlich relativ verbreitet, aber man findet beispielsweise auch oft `consume()` statt `advance()`.

Wir müssen im Lexer immer wieder erkennen, ob bereits alle Zeichen im Input abgearbeitet sind. Um nicht immer wieder den Index `current` mit der Länge des Inputs `source` vergleichen zu müssen, kapselt man dies in der Hilfsmethode `isAtEnd()`. Diese liefert `true`, sobald wir alle Zeichen im Input-String `source` bearbeitet haben.

In der Hauptschleife `nextToken()` müssen wir auf das aktuelle Zeichen schauen. Auch hier bietet es sich an, dies nicht immer wieder manuell über `source.charAt(current)` zu tun, sondern dies über eine Hilfsmethode `peek()` zu kapseln. Im obigen Beispiel ist auch gleich eine Implementierung für ein `peek()` mit Lookahead gezeigt - wir werden später auch das nächste und übernächste Zeichen nach dem aktuellen Zeichen benötigen.

Für das Weiterschalten gibt es die Methode `advance()`. Diese gibt das aktuelle Zeichen zurück und schaltet auf das nächste Zeichen, d.h. ein nachfolgendes `peek()` liefert dann das nächste Zeichen. Damit wir nicht über den Input-String hinaus laufen, wird die Weiterschaltung nur gemacht, wenn wir noch nicht am Ende des Inputs sind. Anderenfalls liefern wir ein Null-Zeichen (`\0`) zurück.

Der Aufruf von `skipIrrelevant()` "entfernt" vom aktuellen Zeichen an alle nicht benötigten Zeichen wie Whitespace und Kommentare und stoppt, sobald ein benötigtes Zeichen auftaucht. Dabei muss die Funktion selbst prüfen, ob überhaupt noch gelesen werden darf, oder ob bereits das Ende des Inputs erreicht ist. Falls Zeichen entfernt wurden, wird `true` zurückgegeben. (In unserer Implementierung springt der Index `current` weiter, es werden keine Zeichen physisch entfernt.) **Wichtig**: Die Implementierung von `skipIrrelevant()` dient als kleine Hausaufgabe (Übungsblatt).

Die Funktion `readWhile()` bekommt einen Test `pred` als Argument und liest so lange, wie das aktuelle Zeichen diesen Test erfüllt und das Ende der Eingabe nicht erreicht ist. Jedes gelesene Zeichen wird an einen StringBuilder angehängt und am Ende als String zurückgeliefert. Diese Funktion ist sehr praktisch, wenn man beispielsweise aufeinander folgende Ziffern einlesen will: `String lexeme = readWhile(Character::isDigit);` liest so lange, wie Ziffern in der Eingabe vorkommen und liefert diese zunächst als String zurück.

**Anmerkung**: Der gezeigte Lexer verändert den Eingabestring nicht: Er verschiebt lediglich den Index `current`. "Zeichen werden aus der Eingabe entfernt" bedeutet hier also, dass der Index `current` inkrementiert wird.

> [!TIP]
>
> ###### Erkennen von Keywords: Alternative mit Look-up in einer Map oder switch/case
>
> Wenn im Lexer viele überlappende Schlüsselwörter unterschieden werden müssen, könnte man zunächst einfach nur einen String einlesen und diesen hinterher mit einer vordefinierten `Map<String, TokenKind>` vergleichen (hier nicht gezeigt) oder in einem `switch`/`case` prüfen (siehe nachfolgende Skizze) und damit die Keywords von den IDs unterscheiden und die passenden Token generieren:
>
> ``` java
> ...
>     if (isIdentStart(c))
>         yield keywordOrIdentifier(c + readWhile(LispyLexerLint::isIdentPart));
> ...
>
>
> private Token keywordOrIdentifier(String lexeme) {
>     return switch (lexeme) {
>         case "int" -> Token.from(INT, lexeme);
>
>         case "if" -> Token.from(KW_IF);
>         case "else" -> Token.from(KW_ELSE);
>
>         default -> Token.from(ID, lexeme);
>     };
> }
> ```
>
> Die Funktionen `isIdentStart()` und `isIdentPart()` sind zwei Hilfsfunktionen, die für das übergebene Zeichen prüfen, ob dieses am Anfang bzw. innerhalb eines Identifier vorkommen darf. Da sich in vielen Sprachen Identifier und Keywords überlappen, kann man so zunächst einen String einlesen. Beim Vergleich mit vordefinierten Strings in einer Map bzw. (wie hier gezeigt) mit einem `switch`/`case` kann dann das korrekte Token gebaut werden.
>
> Das funktioniert nur, wenn die Identifier auch die Keywords enthalten. Dann ist es aber deutlich einfacher, als im Haupt-`switch` in `nextToken()` zeichenweise zu erraten, was hier vorliegt.

> [!TIP]
>
> ###### Design-Diskussion: Index-Handling und Robustheit
>
> Das Hantieren mit dem Index und dem Weiterschalten muss gut aufeinander abgestimmt sein - der Lexer sollte hier nicht in einen ungültigen Zustand geraten können.
>
> Grundsätzlich könnte man es den Usern überlassen, die Aufrufe immer korrekt zu machen und damit nie über das Ende des Inputs hinaus zu lesen. In der Praxis lohnt es sich aber, etwas mehr Robustheit einzubauen.
>
> Im obigen Beispiel habe ich die Rückgabe eines besonderen Null-Zeichens gewählt, dies stammt aus der C-Welt und bedeutet dort "wir sind am Ende des Strings angekommen".
>
> Alternativ könnte man auch eine Exception auslösen beim Versuch, am Ende der Eingabe noch ein weiteres `advance()` zu machen. Dies zieht aber schnell eine relativ umständliche Fehlerbehandlung nach sich ...

##### Typische Muster für die Definition von Token

1.  Schlüsselwörter

    -   Ein eigenes Token (RE) für jedes Schlüsselwort, oder
    -   Erkennung als Name (`ID`) und nachträglich Vergleich mit Wörterbuch sowie Korrektur des Tokentyps

    Wenn Schlüsselwörter über je ein eigenes Token abgebildet werden, benötigt man für jedes Schlüsselwort einen eigenen RE bzw. DFA. Die Erkennung als Bezeichner und das Nachschlagen in einem Wörterbuch (geeignete Hashtabelle) sowie die entsprechende nachträgliche Korrektur des Tokentyps kann die Anzahl der Zustände im Lexer signifikant reduzieren! Wir werden dies später in der Sprachvariante L-Var sehen.

2.  Operatoren

    -   Ein eigenes Token für jeden Operator, oder
    -   Gemeinsames Token für jede Operatoren-Klasse

3.  Bezeichner: Ein gemeinsames Token für alle Namen

4.  Zahlen: Ein gemeinsames Token für alle numerischen Konstanten (ggf. Integer und Float unterscheiden)

    Für Zahlen führt man oft ein Token "`NUM`" oder "`INT`"ein. Als Attribut speichert man das Lexem als String. Alternativ kann man das Lexem bereits in eine Zahl konvertieren und als (zusätzliches) Attribut speichern. Dies kann in späteren Stufen viel Arbeit sparen.

5.  String-Literale: Ein gemeinsames Token

6.  Komma, Semikolon, Klammern, ...: Je ein eigenes Token

7.  Regeln für Whitespace und Kommentare etc. ...

    Normalerweise benötigt man Kommentare und Whitespaces in den folgenden Stufen nicht und entfernt diese deshalb aus dem Eingabestrom. Dabei könnte man etwa Whitespaces in den Pattern der restlichen Token berücksichtigen, was die Pattern aber sehr komplex macht. Die Alternative sind zusätzliche Pattern, die auf die Whitespace und anderen nicht benötigten Inhalt matchen und diesen "geräuschlos" entfernen. Mit diesen Pattern werden keine Token erzeugt, d.h. der Parser und die anderen Stufen bemerken nichts von diesem Inhalt.

    Gelegentlich benötigt man aber auch Informationen über Whitespaces, beispielsweise in Python. Dann müssen diese Token wie normale Token an den Parser weitergereicht werden.

> [!TIP]
>
> ###### Anmerkung: Längster Match
>
> Wenn es mehrere matchende Tokenregeln gibt, wird in der Regel das längste Lexem bevorzugt.
>
> Wenn es mehrere gleich lange Alternativen gibt, muss man mit Vorrangregeln bzgl. der Token arbeiten. Bei ANTLR wäre das die Reihenfolge, in der die Token definiert wurden.
>
> Bei einem handgeschriebenen Lexer muss die Implementierung dieses Verhalten selbst festlegen.

##### Fehler bei der lexikalischen Analyse

Problem: Eingabestrom sieht so aus: `(fi (== a 42) ...)`

Der Lexer kann nicht erkennen, ob es sich bei `fi` um ein vertipptes Schlüsselwort handelt oder um einen Bezeichner: Es könnte sich um einen Funktionsaufruf der Funktion `fi()` handeln ... Dieses Problem kann erst in der nächsten Stufe (Parser) sinnvoll erkannt und behoben werden.

=\> Was tun, wenn keines der Pattern auf den Anfang des Eingabestroms passt?

Optionen:

-   Aufgeben ...

    Eventuell vielleicht sogar die beste und einfachste Variante :-)

<!-- -->

-   "Panic Mode": Entferne so lange Zeichen, bis ein Pattern passt.

    Das verwirrt u.U. den Parser, kann aber insbesondere in interaktiven Umgebungen hilfreich sein. Ggf. kann man dem Parser auch signalisieren, dass hier ein Problem vorlag.

<!-- -->

-   Ein-Schritt-Transformationen:
    -   Füge fehlendes Zeichen in Eingabestrom ein.
    -   Entferne ein Zeichen aus Eingabestrom.
    -   Vertausche ein Zeichen:
        -   Ersetze ein Zeichen durch ein anderes.
        -   Vertausche zwei benachbarte Zeichen.

    Diese Transformationen versuchen, den Input in einem Schritt zu reparieren. Das ist durchaus sinnvoll, da in der Praxis die meisten Fehler in dieser Stufe durch ein einzelnes Zeichen hervorgerufen werden: Es fehlt ein Zeichen oder es ist eines zu viel im Input. Es liegt ein falsches Zeichen vor (Tippfehler) oder zwei benachbarte Zeichen wurden verdreht ...

    Allerdings muss man sich in Erinnerung rufen, dass gerade in dieser ersten Phase eines Compilers die Geschwindigkeit stark im Fokus steht und eine ausgefeilte Fehlerkorrekturstrategie die vielen kleinen Optimierungen schnell wieder zunichte machen kann. Obendrein kann der Lexer ohne weiteren syntaktischen oder semantischen Kontext oft nicht zuverlässig entscheiden, was gemeint war.

<!-- -->

-   Fehler-Regeln: Matche typische Typos (Fehler-Token)

    Gelegentlich findet man in den Grammatiken für den Lexer extra Regeln, die häufige bzw. typische Typos matchen und dann passend darauf reagieren.

##### Wrap-up

-   Lexer zerlegt den Quelltext von links nach rechts in Token
    -   Token: hat Tokenart und Lexem
    -   Reguläre Ausdrücke beschreiben die Formen der Token
    -   Whitespace und Kommentare überspringen (sofern nicht für spätere Verarbeitungsstufen benötigt)

<!-- -->

-   Implementierungsansatz: Zeichenweise Iteration durch die Eingabe
    -   Entscheidung für ein Token am aktuellen Zeichen (plus ggf. weitere folgende Zeichen ("Lookahead"))
    -   Ggf. Lookahead notwendig, z.B. bei "==" vs. "="
    -   Bevorzugung des längsten Matches
    -   Ende der Eingabe: Künstliches `EOF`-Token

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Zum Thema Lexing findet sich eine schöne Darstellung in ([Nystrom 2021](#ref-Nystrom2021)) in Kapitel 4 "Scanning".
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kenne die Aufgaben eines Lexers
> -   k2: Ich kann typische Fehler und Lösungsansätze in der lexikalischen Analyse erklären
> -   k3: Ich kann für ein Problem eine typische Einteilung von Token vornehmen
> -   k3: Ich kann einen Top-Down-Lexer mit Read-Ahead implementieren
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Design-Diskussion**
>
> 1.  Modellierung Token
>
>     Welche Möglichkeiten, Token zu modellieren, gibt es noch? Welche Vor- und Nachteile haben die Varianten?
>
> 2.  Schnittstelle Lexer
>
>     Eine häufige Variante der Lexer-Schnittstelle ist die Methode `nextToken()` als Einsprungmethode in den Lexer: `public Token nextToken()`. Der Parser bekommt dann ein Lexer-Objekt und ruft selbst immer wieder bei Bedarf `nextToken()` auf. Was könnten Vor- und Nachteile zur oben im Skript gezeigten Variante sein?
>
> **Token-Strom vorhersagen: Wo endet das Lexem?**
>
> Bestimmen Sie für jede Eingabe den Token-Strom, den der Lexer erzeugen sollte. Geben Sie jeweils Tokenart und Lexem an; das synthetische `EOF`-Token können Sie dazuschreiben.
>
> ``` clojure
> (+ 12 345)
> (- 7 8)
> (+12 3)
> (+ 12a 3)
> ```
>
> Diskussionsfragen:
>
> -   Gehört ein Vorzeichen zum Integer-Literal oder ist es ein eigenes Token? Begründen Sie Ihre Entscheidung anhand der Tokenregeln für L-Int.
> -   Was passiert bei der letzten Eingabe: Erkennt der Lexer "12a" als ein fehlerhaftes Integer-Literal, oder liest er zunächst "12" als `INT`?
>
> **Hilfsfunktionen für Token**
>
> Jedes Token hat üblicherweise ein Attribut, in dem das Lexem gespeichert wird. Bei eindeutigen Token (etwa bei eigenen Token je Schlüsselwort oder bei den Interpunktions-Token) kann man sich das Attribut auch sparen, da das Lexem durch die Tokenart eindeutig rekonstruierbar ist.
>
> Bei unserer Implementierung in Java müsste man dann entweder zwei verschiedene Klassen zur Modellierung der Token nutzen (was eher umständlich ist), oder man spendiert der `Token`-Klasse statische **Hilfsfunktionen**, die ein Token bauen: einmal vollständig (mit Token-Typ und Lexem) und einmal nur mit dem Token-Typ und daraus abgeleitetem festen Lexem.
>
> Wir haben oben zwei Verwendungsmöglichkeiten gesehen:
>
> ``` java
> Token.from(INT, lexeme)
> Token.from(LPAREN)
> ```
>
> Implementieren Sie diese Hilfsmethoden. Wie sehen die Signaturen aus? Was wird in `TokenKind` zusätzlich noch benötigt, damit das funktioniert?
>
> **`nextToken()` für L-Int vervollständigen**
>
> Die Beispielimplementierung erkennt "(", "+" und Integer-Literale. Ergänzen Sie sie so, dass sie auch "-" und ")" als Token erkennt.
>
> Skizzieren Sie Ihren Code. Prüfen Sie anschließend gemeinsam, ob Ihr Lexer bei dieser Eingabe alle Zeichen genau einmal verarbeitet:
>
> ``` clojure
> (- 12 (+ 3 45))
> ```
>
> Diskussionsfragen:
>
> -   Welche Aufgabe übernimmt `advance()` in den einzelnen Fällen?
> -   Warum wird bei einem Integer-Literal nicht nur ein Zeichen gelesen?
>
> **Read-Ahead: Unterscheiden von "=" und "=="**
>
> Angenommen, wir müssen die Token `EQEQ` (Lexem "==") und `EQUAL` (Lexem "=") erkennen und voneinander unterscheiden. Beide fangen mit "=" an. Wie könnte man das in der `switch`-Expression in `nextToken()` formulieren?
>
> **Fehlerfall mit einer klaren Regel behandeln**
>
> Der gezeigte Lexer bricht bei einem unbekannten Zeichen mit einer Exception ab. Überlegen Sie sich für L-Int eine einfache alternative Strategie: Der Lexer soll beim ersten unbekannten Zeichen eine verständliche Fehlermeldung erzeugen und anschließend entweder abbrechen oder weiter nach dem nächsten erkennbaren Token suchen.
>
> Verwenden Sie beispielsweise diese Eingabe:
>
> ``` clojure
> (+ 12 @ 3)
> ```
>
> Legen Sie fest, wie sich der Lexer verhalten soll, und beschreiben Sie die resultierenden Token beziehungsweise die Fehlermeldung.
>
> **Wichtig**: Falls Ihr Lexer nach einem Fehler weiterläuft: Formulieren Sie eine Regel, die sicherstellt, dass er dabei nicht an derselben Eingabeposition hängen bleibt.
>
> </details>

<a id="id-ebe1e096694731fb5532fdd9572b900a699e7eaf"></a>

#### L-Int: LL-Parser mit Recursive Descent

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Ein LL-Parser mit rekursivem Abstieg (*recursive descent*, auch *RD-Parser*) verarbeitet den Tokenstrom von links nach rechts und wählt Alternativen anhand eines begrenzten Lookaheads:
>
> -   Für Nichtterminale werden Parsermethoden aufgerufen; Terminale werden mit `match()` geprüft und "konsumiert".
> -   Alternativen werden anhand ihrer möglichen Anfangstokens ausgewählt. Optionale Teile und Wiederholungen werden typischerweise mit `if` und `while` umgesetzt.
> -   Die Grammatik muss eine eindeutige Vorhersage erlauben; bei leeren Alternativen sind dafür auch FOLLOW-Mengen relevant.
>
> Zur Implementierung eines RD-Parsers kann man so vorgehen:
>
> -   Zu jeder Produktionsregel erstellt man eine gleichnamige Funktion.
> -   Wenn in der Produktionsregel andere Regeln "aufgerufen" werden, erfolgt in der Funktion an dieser Stelle der entsprechende Funktionsaufruf.
> -   Bei Terminalsymbolen wird das erwartete Token mit `match()` geprüft.
>
> Dabei findet man wie bereits im Lexer die Funktionen `match()` und `advance()`, die sich hier aber auf den Tokenstrom beziehen. LL(1)-Parser schauen dabei immer nur das nächste Token an, LL(k) haben ein entsprechendes Lookahead von bis zu $k$ Token.
>
> RD-Parser haben ein Problem mit Linksrekursion in der Grammatik, da hier rekursiv Methoden aufgerufen werden und keine Token entfernt werden; eventuell auftretende Linksrekursion muss zunächst beseitigt werden.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/Ih9jIdrbA24)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-int-ll-parser-mit-recursive-descent/acd5bddb81eba4b7f90f7bfaa57d120a)\]
>
> </details>

##### LL-Parser mit Recursive Descent: Ziel

-   Aus Tokens einen AST bauen:

    ``` java
    Expr parse(List<Token> tokens);
    ```

<!-- -->

-   Basis konkrete Syntax (Grammatik):

    ``` ebnf
    eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
    INT   ::= [0-9]+
    ```

-   Zielformat AST (abstrakte Syntax):

    ``` ebnf
    Expr  = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
    ```

Mit dem Lexer können wir jetzt eine Tokenliste erzeugen. Der nächste Schritt ist der Parser, den wir als Recursive-Descent-Parser implementieren. Wir verwenden dafür eine leicht umgeformte Grammatik ohne Linksrekursion. Die Methode `parse()` wird unser Einstiegspunkt sein und am Ende einen `Expr`-AST liefern, den wir mit unserem Interpreter auswerten können.

Wir haben in der Vorlesung LL-Parser kennengelernt, die den Parse-Tree von oben nach unten (*top-down*) aufbauen. Es gibt auch die Welt der LR-Parser, die den Baum von unten nach oben (*bottom-up*) aufbauen - diese betrachten wir hier nicht. Bei den LL-Parsern haben wir die Varianten "Recursive Descent" und "Tabellenbasiert" kennengelernt. Heute betrachten wir den Recursive-Descent-Parser (**RD-Parser**) genauer.

> [!TIP]
>
> In unserem RD-Parser übergeben wir die Liste aller Token. Das passt zu unserer Modellierung des Lexers und entkoppelt softwaretechnisch beide Bausteine. Der Nachteil ist, dass der Lexer zunächst die komplette Eingabe bearbeitet, auch wenn der Parser vielleicht gleich beim ersten Token einen Fehler finden würde. Außerdem sieht man erst (schrittweise) alle Lexerfehler, bevor man dann (schrittweise) alle Parserfehler findet.
>
> Die traditionelle Formulierung ist, dem RD-Parser einen Lexer zu übergeben. Der Parser muss dann selbst immer wieder `nextToken()` auf diesem Lexer aufrufen. Das sorgt einerseits für eine enge Kopplung zwischen den Bausteinen, hat aber andererseits potentiell leichte Effizienzvorteile und die Fehlermeldungen zwischen Lexer und Parser sind synchron.

> [!TIP]
>
> Ein Parser erzeugt zunächst prinzipiell einen **Parse-Tree**. Diesen transformiert man in einem weiteren Schritt in einen **AST** ("AST-Builder").
>
> Wenn man den Parser selbst schreibt, kann man diesen zweiten Schritt auch direkt mit dem Parsing zusammenfassen. Wir werden das tun und in unserem RD-Parser statt einem Parse-Tree direkt den AST ausgeben.
>
> Wenn wir später ANTLR betrachten, werden wir von ANTLR einen Parse-Tree bekommen und müssen diesen noch mit einem AST-Builder in einen AST transformieren.

##### Grundidee LL-Parser mit Recursive Descent

Die Grammatik (konkrete Syntax) besteht aus einer Menge von Produktionsregeln:

``` ebnf
r ::= X s
```

Diese Produktionen werden jeweils in eine dazu passende Funktion überführt:

``` java
Expr parseR() {
    match(X);
    return parseS();
}
```

-   Für jedes Nonterminal in der Grammatik wird eine Methode/Funktion mit diesem Namen definiert
-   Referenzen auf ein Terminal (Token) `T` werden durch den Aufruf der Methode `match(T)` aufgelöst
    -   `match(T)` "konsumiert" das aktuelle Token, falls dieses mit `T` übereinstimmt
    -   Anderenfalls löst `match()` eine Exception aus
-   Referenzen auf Nichtterminale (Regeln) `s` werden durch Methodenaufrufe `parseS()` aufgelöst

> [!TIP]
>
> Wenn die Parserfunktionen ohne Rückgabewert arbeiten, dann prüft der Parser nur, ob die Eingabestruktur passt. Es wird dann kein Parse-Tree o.ä. aufgebaut.
>
> In unserem Fall wollen wir einen Parse-Tree bzw. sogar einen AST erzeugen. Das ist oben noch ziemlich versteckt in dem `return parseS();`. Wir werden später sehen, wie wir den Baum aufbauen können.

##### Alternative Subregeln

Alternativen in einer Regel:

``` ebnf
    a | b | c
```

Auflösen durch Unterscheidung am aktuellen Token (und falls nötig weiterem Lookahead):

``` java
    return switch (peek()) {
        case PredictingA -> parseA();
        case PredictingB -> parseB();
        case PredictingC -> parseC();
        default -> throw new RuntimeException("expected expression");
    };
```

Anhand des aktuellen Tokens (`peek()`) wird entschieden, welche Alternative vorliegt und welche der `parseXYZ()`-Methoden entsprechend aufgerufen werden soll.

`PredictingA` soll andeuten, dass man mit dem aktuellen Token eine Vorhersage für die Regel `a` versucht (hier kommen die FIRST- und FOLLOW-Mengen ins Spiel ...). Wenn das der Fall ist, springt man entsprechend in die Funktion bzw. Methode `a()`. Formal berechnet man die Lookahead-Mengen mit `FIRST` und `FOLLOW`, um eine Entscheidung für die nächste Regel zu treffen. Praktisch betrachtet kann man sich fragen, welche(s) Token eine Phrase in der aktuellen Alternative starten können.

Für LL(1)-Parser betrachtet man immer das **aktuelle** Token (**genau *EIN* Lookahead-Token**), um eine Entscheidung zu treffen. Bei LL(k) nutzt man einen Lookahead von insgesamt bis zu $k$ Token.

> [!TIP]
>
> ###### Exkurs LL(k)
>
> Die folgende Regel ist für einen LL(1)-Parser nicht deterministisch behandelbar, da die Alternativen mit dem gleichen Token beginnen (die Lookahead-Mengen überlappen sich).
>
> ``` ebnf
> expr ::= ID '++' | ID '--'
> ```
>
> Hier benötigt man entweder **zwei Lookahead-Tokens**, also einen LL(2)-Parser, oder man muss die Regel in eine äquivalente LL(1)-Grammatik umschreiben ($\to$ **Linksfaktorisierung**, s.u.):
>
> ``` ebnf
> expr ::= ID ('++' | '--')
> ```

##### Grundstruktur eines RD-Parsers

``` java
public class LispyParserLint {
    protected List<Token> tokens;
    protected int current;

    public Expr parse(List<Token> tokenList) {
        tokens = tokenList;  current = 0;

        Expr expr = parseEform();
        match(EOF);

        return expr;
    }

    // Arbeitsmethoden: parseEform(), parseAtom(), parseAddExpr(), parseSubExpr()
    // Hilfsmethoden:   isAtEnd(), peek(), advance(), match(), check() ...
}
```

Der Parser sieht strukturell dem Lexer ähnlich: Er hat eine Eingabefolge - hier die Token-Liste `tokens` - und einen Positionszeiger (aktueller Index `current`).

Den Einstieg in den Parser bildet die Methode `parse()`, die den gesamten Eingabestrom gemäß der Grammatik verarbeitet. Diese Methode bildet die Startregel `lint ::= eform EOF` der konkreten Grammatik ab.

Die einzelnen Regeln der (von direkter Linksrekursion befreiten) konkreten Grammatik bilden wir auf die Arbeitsmethoden `parseEform()`, `parseAtom()`, `parseAddExpr()`, `parseSubExpr()` ab.

Intern werden wir Hilfsmethoden wie `peek()`, `advance()` und `match()` verwenden, um die Tokens bequemer zu handhaben.

##### Partielle Beispielimplementierung RD-Parser für L-Int

Wir betrachten folgende konkrete Syntax in L-Int:

``` ebnf
eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT   ::= [0-9]+

lint  ::= eform EOF
```

Der Einstieg ist die Regel `lint`, die eine `eform` erwartet und ein anschließendes `EOF`-Token. Mehr ist in der Sprachstufe L-Int nicht erlaubt und wurde bereits in der Einstiegsmethode `parse()` umgesetzt.

Eine `eform` kann entweder eine Addition, eine Subtraktion oder einfach nur ein Integer-Literal sein. Letzteres ist ein Terminal, d.h. hier können wir einfach mit `match()` das entsprechende Token abfragen.

Die Alternativen für Addition und Subtraktion rufen jeweils die Regel für `eform` rekursiv auf.

Der Parser muss entlang dieser Regeln aufgebaut werden und die Token der Reihe nach über diese Regeln ableiten ("erklären"). Nur wenn dies vollständig gelingt, haben wir eine syntaktisch korrekte Eingabe. Ein Parser kann einen Parse-Tree oder - wie in unserem Beispiel - direkt einen AST erzeugen. Der gezeigte Code erzeugt den AST gemäß der folgenden abstrakten Syntax:

``` ebnf
Expr  = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
```

Wir haben hier also konkret eine Daten-Klasse `IntLiteral` für die Repräsentation von Integer-Literalen, die jeweils die gefundene Zahl speichern.

Analog für Addition und Subtraktion. Hier ist interessant, dass die vorgesehenen Knoten im AST nur binäre Knoten sind, in der konkreten Syntax aber jeweils zwei oder mehr Argumente für Addition und Subtraktion erlaubt sind. Ein reiner Parse-Tree würde diese Grammatik-Struktur im Baum widerspiegeln (siehe Challenge). Wir wollen hier einen abstrakteren Baum (AST) erzeugen und müssen entsprechend bereits beim Erzeugen des AST die Zielstruktur berücksichtigen.

``` java
protected Expr parseEform() {
    if (check(LPAREN)) {
        return switch (peek(1).kind()) {
            case PLUS -> parseAddExpr();
            default -> throw new RuntimeException("unexpected token");
        };
    }

    return parseAtom();
}


protected Expr parseAtom() {
    Token t = match(INT);
    return new IntLiteral(Integer.parseInt(t.lexeme()));
}
```

Für die Regel `eform` wird eine `parseEform()` angelegt, die direkt der Grammatikregel entspricht.

> [!TIP]
>
> Die Sichtbarkeit ist `public` für die Einstiegsmethode `parse()` - diese Methode soll später zum Starten des Parsers genutzt werden. Die anderen (internen) Methoden bekommen die Sichtbarkeit `protected`, damit wir sie bei Bedarf in ableitenden Parser-Klassen überschreiben können. Wenn wir uns ganz sicher sind, dass wir eine interne Methode nie überschreiben wollen, können wir natürlich auch wie immer auf `private` gehen.

Wir unterscheiden in `parseEform()` anhand des aktuellen Tokens, ob es sich um die Alternativen für Addition (und Subtraktion, nicht gezeigt) handeln könnte (beide starten mit `'('`). Ansonsten muss es sich um die letzte Alternative `INT` handeln:

-   Liegt ein `LPAREN` vor, entfällt die letzte Alternative. Es kann sich nur noch um eine Addition oder Subtraktion handeln.

    Da diese Alternativen beide mit `'('` beginnen, schauen wir nun auf das nächste Token:

    -   Finden wir ein `ADD`- oder `SUB`-Token, rufen wir entsprechend die Regeln `parseAddExpr()` bzw. `parseSubExpr()` (nicht gezeigt) auf.
    -   Anderenfalls melden wir einen Fehler, weil wir `LPAREN` gesehen haben, aber nichts, was laut unserer Grammatik darauf folgen müsste.

-   Liegt *kein* `LPAREN` vor, kann es sich nur um die letzte Alternative `INT` handeln.

    Hier handelt es sich um ein Terminal-Symbol, welches wir in `parseAtom()` mit `match(INT)` überprüfen und gleichzeitig aus dem Tokenstrom "entfernen". Wenn das aktuelle Token dabei nicht `INT` ist, würde `match(INT)` einen Fehler auslösen.

**Wichtig**: Die Subtraktion fehlt hier und dient als kleine Übung.

**Wichtig**: Wir haben damit in `parseEform()` effektiv ***zwei* Tokens Lookahead** verwendet! Vgl. auch die nachfolgende Diskussion zur Linksfaktorisierung.

Die Methode `parseAtom()` entspricht genau dem weiter oben gezeigten Muster. Wir erwarten ein `INT`-Token, also rufen wir die Hilfsmethode `match()` mit diesem Parameter auf. `match()` prüft, ob das aktuelle Token wirklich diesen Typ hat und "entfernt" es aus dem Tokenstrom (inkrementiert den `current`-Index) und liefert es zurück. Anderenfalls würde `match()` eine entsprechende Exception werfen.

Das Lexem nutzen wir und konvertieren es in einen Java-Integer und erzeugen einen neuen AST-Knoten vom Typ `IntLiteral` - da dieser Typ vom Interface `Expr` ableitet, haben wir hier also den einfachsten möglichen AST gebildet.

> [!TIP]
>
> ###### Exkurs Linksfaktorisierung
>
> Wir haben in `parseEform()` *implizit* **Linksfaktorisierung** angewendet: Wenn mehrere Alternativen einer Regel den gleichen Anfang haben, kann man diesen "heraus klammern":
>
> ``` ebnf
> ruleA ::= a b1 | ... | a bm
> ```
>
> Hier könnte man den gemeinsamen Start `a` "ausklammern":
>
> ``` ebnf
> ruleA ::= a ruleB
> ruleB ::= b1 | ... | bm
> ```
>
> Bei uns im Beispiel war der gemeinsame Start für mehrere Alternativen die Klammer `'('`. Statt die Grammatik umzubauen, hatten wir das über das `if` und das nachfolgende extra Lookahead `peek(1)` gelöst. Mit der Umformung hätten wir eine weitere Hilfsfunktion im Parser, würden dann aber wieder mit `peek()` bzw. `peek(0)` und damit einem Token Lookahead auskommen (statt jetzt zwei).

##### Details Parser für L-Int: `parseAddExpr()`

Erinnerung an den Teil der Additionsregel in der konkreten Grammatik:

``` ebnf
'(' '+' eform eform+ ')'
```

``` java
protected Expr parseAddExpr() {
    match(LPAREN);
    match(PLUS);

    List<Expr> ops = new ArrayList<>();
    ops.add(parseEform()); // first op
    ops.add(parseEform()); // second op
    while (!check(RPAREN)) ops.add(parseEform()); // optional ops

    match(RPAREN);

    return ops.stream().reduce(AddExpr::new).orElseThrow();
}
```

Auch hier sehen wir wieder das eingangs skizzierte Muster: Für jedes Terminal wird `match()` mit dem gesuchten Token-Typ aufgerufen. Danach müssen wir die Operanden parsen: Solange nicht ein `')'`-Token auftaucht, rufen wir rekursiv die Regel `parseEform()` auf. Jeder Operand muss ja selbst eine `eform` sein. Anschließend matchen wir noch die schließende rechte Klammer, und die Addition ist im Prinzip fertig geparst.

Nun müssen wir aber noch den Baum mit binären `AddExpr`-Knoten bauen. Dazu laufen wir über die Liste der geparsten Operanden und reduzieren den Stream. Dabei würde `(+ 1 2 3)` von links nach rechts geklammert: `(+ (+ 1 2) 3)`.

**Wichtig**: Challenge (s.u.) beachten!

> [!TIP]
>
> ###### Alternative Vorgehensweise
>
> Für `parseAddExpr()` oben wurde eine Liste mit den zusätzlichen (optionalen) Operanden aufgebaut und dann am Ende über `reduce()` zusammengefasst.
>
> Dies entspricht dem folgenden Aufbau mit wiederholten Zuweisungen an eine Variable:
>
> ``` java
> protected Expr parseAddExpr() {
>     match(LPAREN);
>     match(PLUS);
>
>     Expr result = parseEform(); // first op
>     result = new AddExpr(result, parseEform()); // second op
>     while (!check(RPAREN)) result = new AddExpr(result, parseEform()); // optional ops
>
>     match(RPAREN);
>
>     return result;
> }
> ```
>
> Man benötigt hier keine Liste, überschreibt aber die Ergebnisvariable wiederholt.

> [!TIP]
>
> ###### Exkurs Desugaring
>
> Diese Auflösung ist ein einfaches Beispiel für ***Desugaring*** - hier wird aus einer komplexeren Operation mit potentiell beliebig vielen Operanden eine Folge von einfacheren binären Operationen gemacht. Wir werden noch komplexere Beispiele sehen, wenn wir in L-If über Kontrollstrukturen sprechen.

##### Hilfsfunktionen im Parser: Tokenhandling

``` java
protected boolean isAtEnd() { return peek().kind() == EOF; }

protected Token peek() { return peek(0); }
protected Token peek(int la) {
    if (la < 0 || current + la >= tokens.size()) return tokens.getLast();  // EOF
    return tokens.get(current + la);
}

protected Token advance() {
    return isAtEnd() ? tokens.getLast() : tokens.get(current++);
}

protected boolean check(TokenKind... expected) {
    return Arrays.stream(expected).anyMatch(e -> e == peek().kind());
}
protected Token match(TokenKind... expected) {
    if (check(expected)) return advance();
    throw new RuntimeException("unexpected token: " + peek());
}
```

Man definiert sich gern eine Handvoll von Hilfsfunktionen im Parser, die das Handling mit den Token erleichtern. Im Prinzip können diese Funktionen relativ symmetrisch zu den Pendants im Lexer implementiert werden - allerdings arbeitet man hier im Parser mit Token statt mit Zeichen.

Der auffälligste Unterschied zum Lexer: Wir verlassen uns nicht auf die Länge der Tokenliste, sondern behandeln das `EOF`-Token als Sentinel. Sobald wir dieses Token erreicht haben, brechen wir den weiteren Fortschritt mit `advance()` o.ä. ab.

Zusätzlich zu `isAtEnd()`, `peek()` und `advance()` haben wir noch zwei weitere Hilfsmethoden, die `peek()` und `advance()` unterschiedlich kombinieren. Wir werden in Zukunft häufig wissen wollen, ob das aktuelle Token in einer Menge von erlaubten Token vorkommt, weshalb `check()` und `match()` mit variadischen Parametern realisiert sind: Hier kann man einfach ein oder mehrere Tokentypen übergeben, ohne die Funktionen umständlich überladen zu müssen oder vorher Listen bilden zu müssen. `check()` prüft dabei nur, ob das aktuelle Token vom Typ her in der `expected` ist und liefert einen Boolean zurück, während `match()` im Fall des Zutreffens das aktuelle Token "konsumiert" und anderenfalls einen Fehler wirft.

##### Auflösen von (links-) rekursiven Grammatiken

Wir wollen die folgenden Ausdrucksvarianten erlauben:

`1`, `1 + 2`, `1 + 2 + 3`, ...

Nun definieren wir eine einfache Grammatik, die diese Ausdrücke akzeptiert:

``` ebnf
expr ::= expr '+' expr | INT
```

Diese intuitiv erscheinende Grammatik erlaubt zwar die gewünschten Ausdrücke, hat aber zwei Probleme!

###### Problem 1: Mehrdeutigkeit

**Diese Grammatik ist mehrdeutig!**

`1 + 2 + 3` kann mit der Grammatik sowohl als `(1 + 2) + 3` (*linksassoziativ*) als auch als `1 + (2 + 3)` (*rechtsassoziativ*) geparst werden. So etwas wollen wir im Compiler generell vermeiden, auch wenn das hier konkret keine Probleme verursachen würde.

Die folgende umgeformte Grammatik akzeptiert die gleiche Sprache und ist nicht mehr mehrdeutig:

``` ebnf
expr ::= expr '+' INT | INT
```

Hier erzwingen wir die übliche **Klammerung von links** her (**linksassoziativ**): `1 + 2 + 3` kann nur noch als `(1 + 2) + 3` geparst werden.

###### Problem 2: Linksrekursion

Die umgeformte Grammatik ist immer noch **linksrekursiv**: Zu Beginn einer Regel rufen wir die Regel selbst wieder auf und gelangen so in eine Endlosrekursion, da kein Token konsumiert wird.

Das folgende Beispiel versucht die Umsetzung der Grammatik mit Hilfe von Backtracking (teste die erste Alternative, wenn das nicht klappt - einen Fehler wirft - versuche die zweite Alternative). `position()` soll den aktuellen Index holen bzw. wieder zurücksetzen. Dieses Beispiel soll nur das Problem bzgl. der Endlosrekursion verdeutlichen - es funktioniert nicht!

``` java
Expr parseExpr() {
    int start = position();

    try {
        // first alternative: expr ::= expr '+' INT
        Expr left = parseExpr();  // Waily waily!!!
        match(PLUS);
        Expr right = parseInt();
        return new AddExpr(left, right);

    } catch (ParseException e) {
        // second alternative: expr ::= INT
        position(start);  // roll back token stream
        return parseInt();
    }
}

Expr parseInt() {
    Token t = match(INT);
    return new IntLiteral(t.lexeme());
}
```

Man kann zwischen **direkter** und **indirekter** Linksrekursion unterscheiden:

-   Wenn die Regel sofort beim Start einer Alternative aufgerufen wird, handelt es sich um direkte Linksrekursion (wie im Beispiel).
-   Indirekte Linksrekursion hätte man, wenn das erste Symbol einer Regel eine andere Regel ist, die wiederum die erste Regel aufruft: `ruleA ::= ruleB ...` und `ruleB ::= ruleA ...`.

Wenn man eine *direkt* linksrekursive Regel der Form hat:

``` ebnf
ruleA ::= ruleA a1 | ... | ruleA am | b1 | ... | bn
```

(Dabei dürfen die `bi` nicht mit `ruleA` beginnen.)

Dann kann *direkte* Linksrekursion mit folgender Regel behoben werden:

``` ebnf
ruleA  ::= b1 ruleAA | ... | bn ruleAA
ruleAA ::= a1 ruleAA | ... | am ruleAA | eps
```

(Mit `eps` als das leere Wort $\epsilon$.)

Damit können wir unsere Grammatik umschreiben:

``` ebnf
expr  ::= INT expr'
expr' ::= '+' INT expr' | eps
```

Dies können wir hier noch weiter abkürzen zu:

``` ebnf
expr  ::= INT ('+' INT)*
```

Mit dieser umgeformten Regel können wir jetzt unseren RD-Parser wie gewohnt aufbauen. Es gibt keine direkte Linksrekursion mehr, mit der der Parser in eine Endlosschleife geraten könnte.

``` java
Expr parseExpr() {
    Expr e = parseInt();
    while (check(PLUS)) {
        advance();
        e = new AddExpr(e, parseInt());
    }
    return e;
}

Expr parseInt() {
    Token t = match(INT);
    return new IntLiteral(t.lexeme());
}
```

*Anmerkung*: Normalerweise würden wir für ein Nichtterminal direkt `match()` aufrufen - damit der Code lesbarer bleibt, wurde das `match(INT)` und das Erzeugen des neuen `IntLiteral` in eine Hilfsmethode ausgelagert.

##### Lispy-Pipeline komplett

``` java
    String source = "(- (+ 1 2) 3)";

    List<Token> tokens = new LispyLexerLint().scan(source);
    Expr ast = new LispyParserLint().parse(tokens);

    Value result = new InterpreterLint().eval(ast);
    // result: IntVal(0)
```

##### Wrap-up

Implementierung als RD-Parser:

-   Regeln (Nichtterminale) werden zu Parsermethoden
-   Token (Terminals) mit `match()` prüfen (und "konsumieren")
-   Auswahl Alternativen über nächste(s) Token(s) (Lookahead)
-   Beachtung und Auflösung von Linksrekursion

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Zum Thema Lexing findet sich eine schöne Darstellung in ([Nystrom 2021](#ref-Nystrom2021)) in Kapitel 6 "Parsing Expressions".
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den prinzipiellen Aufbau von *recursive-descent* LL-Parsern am Beispiel erklären
> -   k3: Ich kann LL(1)- und LL(k)-Parser implementieren
> -   k3: Ich kann mit Linksrekursion umgehen und diese ggf. auflösen
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Quizzfragen**:
>
> -   Wie kann man aus einer LL(1)-Grammatik einen LL(1)-Parser mit rekursivem Abstieg implementieren? Wie "übersetzt" man dabei Token und Regeln?
> -   Wie geht man mit Alternativen um? Wie mit optionalen Subregeln?
> -   Warum ist Linksrekursion i.A. bei LL-Parsern nicht erlaubt? Wie kann man Linksrekursion beseitigen?
> -   Wann braucht man mehr als ein Token Lookahead? Geben Sie ein Beispiel an.
>
> **Optionale Subregeln**
>
> Wie werden optionale Subregeln in RD-Parsern implementiert?
>
> -   "Eins oder keins":
>
>     ``` ebnf
>         (T)?
>     ```
>
> -   "Mindestens eins"
>
>     ``` ebnf
>         (T)+
>     ```
>
> **Desugaring**
>
> Bei der Parserregel `parseAddExpr()` haben wir folgenden Code gesehen:
>
> ``` java
> protected Expr parseAddExpr() {
>     match(LPAREN);
>     match(PLUS);
>
>     List<Expr> ops = new ArrayList<>();
>     ops.add(parseEform());
>     ops.add(parseEform());
>     while (!check(RPAREN)) ops.add(parseEform());
>
>     match(RPAREN);
>
>     return ops.stream().reduce(AddExpr::new).orElseThrow();
> }
> ```
>
> 1.  Was passiert in den Randfällen?
>
>     -   Ist `(+ 1)` erlaubt? Falls ja, was produziert der Parser?
>     -   Ist `(+)` erlaubt? Falls ja, was produziert der Parser?
>
> 2.  Wird damit der Teil der Regel `eform ::= '(' '+' eform eform+ ')'` korrekt umgesetzt? Warum (nicht)? Falls "nein", wie müsste der Code korrigiert werden?
>
> **Parser-Ablauf nachvollziehen**
>
> Verfolgen Sie den Aufruf von `parseEform()` für die Eingabe:
>
> ``` clojure
> (+ 1 (+ 2 3))
> ```
>
> Erstellen Sie dazu eine Tabelle/Liste mit diesen Spalten: Schritt, Aufgerufene Methode, Aktuelles Token, Aktion. Tragen Sie insbesondere ein, wann `parseEform()` rekursiv aufgerufen wird und welche Methode die einzelnen Tokens konsumiert. Sie müssen noch nicht den vollständigen AST ausrechnen.
>
> **Subtraktion ergänzen**
>
> Ergänzen Sie den im Skript gezeigten Parser so, dass auch Subtraktionen geparst werden. Skizzieren Sie die nötigen Änderungen in `parseEform()` und eine passende Methode `parseSubExpr()`.
>
> Prüfen Sie Ihren Entwurf gedanklich an diesen Eingaben:
>
> ``` clojure
> (- 8 3)
> (- 8 (+ 2 1) 1)
> ```
>
> Welche AST-Knoten sollten jeweils entstehen?
>
> **Den gemeinsamen Anfang ausklammern**
>
> Die Alternativen für Addition und Subtraktion beginnen beide mit `'('`. Formulieren Sie die Grammatik mit einer zusätzlichen Regel für den Operator so um, dass die Auswahl zwischen den äußeren Alternativen von `eform` nur **ein** Lookahead-Token benötigt.
>
> Skizzieren Sie anschließend, wie die Parsermethoden zu dieser umgeformten Grammatik aussehen könnten. Die akzeptierte Sprache und die AST-Knoten sollen gleich bleiben.
>
> </details>

<a id="id-ccf6f8b1f448baca9328a5b307f43c54f46003d2"></a>

### Sprache L-Expr: erweiterte Ausdrücke, Vorrangregeln

##### Inhalte

-   Lispy: Sprachstufe L-Expr \<: L-Int
-   konkrete Syntax (Grammatik), abstrakte Syntax (AST)
-   InterpreterLexpr
-   Vorrangregeln und Assoziativität für Infix-Notation
-   ANTLR: Grammatik, Vorrang mit gestuften Regeln vs. ANTLR4-Precedence
-   ANTLR: Visitor mit Rückgabe (zustandslos)

<a id="id-9fb6f7eb249b8f4638db93995fb9ed91174500e2"></a>

#### L-Expr: Multiplikation/Division und unäres Minus

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Wir erweitern die Sprachstufe L-Int zu L-Expr, indem wir Multiplikation, Division und ein unäres Minus hinzufügen. In der Lispy-Notation bedeutet das vor allem, dass wir der konkreten Grammatik neue Operatorformen `(* e e)`, `(/ e e)` und `(- e)` hinzufügen.
>
> Die abstrakte Syntax (AST) wird um zwei neue Knotentypen `MulExpr` und `DivExpr` erweitert; unäres Minus wird nicht als eigener Knotentyp modelliert, sondern beim AST-Bau auf vorhandene Knoten desugart.
>
> Jede neue Sprachstufe baut auf der vorherigen auf: L-Expr *erweitert* L-Int. Entsprechend leiten in der Implementierung die Bausteine der neuen Stufe von den Bausteinen der alten ab, überschreiben bei Bedarf Methoden und rufen für das bisherige Verhalten `super.XYZ()` auf (z.B. `class InterpreterLexpr extends InterpreterLint`).
>
> Wir verwenden für Division in allen Sprachstufen dieselbe Semantik wie in Java: ganzzahlige Division von `int`-Werten, bei der der Rest verworfen wird.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/Xyunf8pCivU)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-expr-multiplikationdivision-und-unres-minus/f6ba6f791b656e011994eb73abaef5ce)\]
>
> </details>

##### Rückblick: L-Int

-   Konkrete Syntax:

    ``` ebnf
    eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
    INT   ::= [0-9]+
    lint  ::= eform EOF
    ```

-   Abstrakte Syntax:

    ``` ebnf
    Expr = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
    Lint = Expr
    ```

-   AST:

    ``` java
    public interface Expr {}
    public record AddExpr(Expr left, Expr right) implements Expr {}
    public record SubExpr(Expr left, Expr right) implements Expr {}
    public record IntLiteral(int value) implements Expr {}
    ```

##### Erweiterung zu L-Expr: Multiplikation und Division

Wir bleiben bei **Integer-Ausdrücken**, fügen aber Multiplikation und Division hinzu.

-   Beispiel:

        (* 2 (+ 3 4))

<!-- -->

-   **Neue konkrete Syntax in Lispy (Stufe L-Expr)**:

    ``` ebnf
    eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
    INT   ::= [0-9]+
    ---

    eform ::= '(' '*' eform eform+ ')'
            | '(' '/' eform eform+ ')'
            | '(' '-' eform ')'

    lexpr ::= eform EOF
    ```

Die Grundidee in Lispy ist: Wir fügen einfach zwei weitere Alternativen für die `eform`-Regel mit neuen Operatoren hinzu. Semantisch bleiben wir bei Integerwerten und mehrstelligen Operationen.

> [!IMPORTANT]
>
> ###### Hinweis zum Lesen der Regeln
>
> In dem obigen Beispiel wurden über den `---` die bisherigen Regeln aus L-Int übernommen. Unter dem `---` sehen wir die neuen Regeln, die in L-Expr hinzukommen. Dies soll zum einen die Features der neuen Sprachstufe hervorheben. Zum anderen soll es auch deutlich machen, dass L-Expr tatsächlich L-Int plus ein paar neue Fähigkeiten ist.
>
> Für eine formale Grammatik wären normalerweise zwei Regeln mit dem selben Namen nicht erlaubt. Man muss also die beiden `eform`-Regeln (eine aus L-Int, eine neu in L-Expr) **gedanklich mergen**:
>
> ``` ebnf
> eform ::= '(' '+' eform eform+ ')'
>         | '(' '-' eform eform+ ')'
>         | '(' '*' eform eform+ ')'
>         | '(' '/' eform eform+ ')'
>         | '(' '-' eform ')'
>         | INT
>
> INT   ::= [0-9]+
>
> lexpr ::= eform EOF
> ```
>
> **Dieses Prinzip werden wir ab L-Expr für die konkreten und abstrakten Grammatiken anwenden.**
>
> Aus Platzgründen werden wir aber irgendwann darauf verzichten, alle bisherigen Regeln erneut über den `---` aufzuschreiben.

##### Abstrakte Syntax für L-Expr

``` ebnf
Expr  = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---

Expr  = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)

Lexpr = Expr
```

``` java
public interface Expr {}
```

Zusätzlich zu den Klassen aus L-Int

``` java
public record AddExpr(Expr left, Expr right) implements Expr {}
public record SubExpr(Expr left, Expr right) implements Expr {}
public record IntLiteral(int value) implements Expr {}
```

bekommen wir durch/in L-Expr:

``` java
public record MulExpr(Expr left, Expr right) implements Expr {}
public record DivExpr(Expr left, Expr right) implements Expr {}
```

> [!IMPORTANT]
>
> ###### Hinweis zu den AST-Klassen
>
> Jede Sprachstufe wird auf der Vorgängersprachstufe aufbauen, d.h. jede Stufe übernimmt die Regeln und fügt neue hinzu. Wir haben also eine Art Vererbungsbeziehung: Die aktuelle Stufe erbt von der Vorgängerstufe und fügt neue Features hinzu.
>
> Bei den AST-Klassen bedeutet das, dass wir weitere Klassen ergänzen, um die neuen Features im Baum repräsentieren zu können. D.h. wir bleiben zunächst bei `Expr` als Obertyp für die AST-Knoten und fügen nur die neu benötigten Knoten `MulExpr` und `DivExpr` hinzu.

##### Interpreter: Erinnerung an L-Int

``` java
public class InterpreterLint {

    public Value eval(Expr expr) {
        return switch (expr) {
            case IntLiteral(var v) -> new IntVal(v);

            case AddExpr(var l, var r) -> {
                int a = asInt(eval(l));
                int b = asInt(eval(r));
                yield new IntVal(a + b);
            }

            // TODO: SubExpr

            default -> throw new RuntimeException("unexpected expression: " + expr);
        };
    }
}
```

> [!TIP]
>
> **Erinnerung**: Die Subtraktion war Teil des L-Int-Übungsblattes und ist hier nicht gezeigt.

##### Interpreter L-Expr: Erben von L-Int und Ergänzen der neuen Funktionalität

``` java
public class InterpreterLexpr extends InterpreterLint {

    @Override
    public Value eval(Expr expr) {
        return switch (expr) {
            case MulExpr(var l, var r) -> {
                int a = asInt(eval(l));
                int b = asInt(eval(r));
                yield new IntVal(a * b);
            }

            // TODO: DivExpr

            default -> super.eval(expr);
        };
    }
}
```

> [!IMPORTANT]
>
> ###### Hinweis zur Vererbung der Bausteine
>
> L-Expr *ist* L-Int plus Multiplikation, Division und ein unäres Minus.
>
> Unser Interpreter für L-Expr braucht also die Fähigkeiten des L-Int-Interpreters und muss Multiplikation und Division \*ergänzen. Dies können wir in objektorientierten Sprachen wie Java leicht erreichen, indem der L-Expr-Interpreter vom L-Int-Interpreter ableitet: `class InterpreterLexpr extends InterpreterLint`. In der Methode `eval()` wollen wir die neuen Fälle ergänzen, deshalb überschreiben wir die geerbte Methode und fügen die neuen Fälle hinzu. Damit die alten Fälle weiterhin funktionieren, rufen wir im `default`-Zweig einfach `super.eval(expr);` auf und bekommen damit das in `InterpreterLint` implementierte bisherige Verhalten.
>
> **Das werden wir von nun an in allen Bausteinen unserer Interpreter-Pipeline so machen!** Wir nutzen analog zu ([Siek 2023](#ref-Siek2023python)) Vererbung als einfachen Mechanismus zur Wiederverwendung von Verhalten.
>
> Jede neue Sprachstufe "erbt" von der Vorgängersprachstufe:
>
> -   In den Grammatiken nutzen wir die alten Regeln weiter und ergänzen neue Regeln/Alternativen (unter dem `---`)
> -   Bei den Java-Bausteinen (Klassen, Interfaces) leiten die Klassen der aktuellen Sprachstufe jeweils von den Klassen der Vorgängersprachstufe ab und erweitern das Verhalten durch Überschreiben und `super.XYZ()` für das bisherige Verhalten
> -   Die JUnit-Tests leiten ebenfalls von den Tests der Vorgängerstufe ab, um das bisherige Verhalten immer mitzutesten

###### Unäres Minus

Das unäre Minus taucht **nicht** im AST auf!

Das ist eine Design-Entscheidung, um die Anzahl der AST-Typen möglichst klein und die notwendigen Transformationen möglichst einfach zu halten.

Beim Parsen oder beim Erzeugen des AST aus dem Parse-Tree kann man ein unäres Minus auf den bereits vorhandenen Subtraktionsknoten `SubExpr` "reduzieren". ... Ein weiterer Fall von *Desugaring* ...

> [!TIP]
>
> **Hinweis**: Das Einbauen des unären Minus bzw. des *Desugaring* ist Teil der Challenges und/oder des L-Expr-Übungsblattes und ist hier nicht gezeigt.

###### Semantik der Division: Integer-Division wie in Java

Wir bleiben in allen Sprachstufen bei **Ganzzahlen** und nutzen überall dieselbe Divisions-Semantik wie in Java:

-   Operanden: `int`
-   Ergebnis: `int`
-   Rest wird **abgeschnitten** (Division mit Abrunden Richtung 0)

Beispiele:

    (/ 7 3)         ;; => 2
    (/ (-7) 3)      ;; => -2
    (/ 7 (-3))      ;; => -2
    (/ (-7) (-3))   ;; => 2

**Wichtig:**

-   In Lispy-Formen (`(/ 7 3)`) und in Java-ähnlichen Ausdrücken (`7 / 3`) verwenden wir dieselbe Integer-basierte Semantik wie in Java.
-   Division durch 0 führt zu einem **Laufzeitfehler** (in Java `ArithmeticException`). Wir behandeln diesen Fall nicht besonders in der Sprache.

> [!TIP]
>
> **Hinweis**: Das Einbauen der Division ist Teil der Challenges und/oder des L-Expr-Übungsblattes und ist hier nicht gezeigt.

##### Wrap-up

-   L-Expr = L-Int + Multiplikation, Division und unäres Minus (nur Integer-Ausdrücke)

<!-- -->

-   Konkrete Syntax: neue Lispy-Formen `(* e1 e2 ...)`, `(/ e1 e2 ...)`, `(- e)`
-   Abstrakte Syntax: neue AST-Knoten `MulExpr` und `DivExpr` für binäre Operationen
-   Unäres Minus wird beim AST-Bau auf vorhandene Knoten desugart

<!-- -->

-   Sprachstufen bauen schrittweise aufeinander auf:
    -   Grammatiken übernehmen alte Regeln und ergänzen neue Alternativen
    -   Java-Klassen leiten von Vorgängerstufe ab, überschreiben Methoden und nutzen `super.XYZ()` für bestehendes Verhalten

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> In ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 6 "Parsing Expressions" und Kapitel 7 "Evaluation Expressions" nachlesen.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen konkreter und abstrakter Syntax am Beispiel von L-Int und L-Expr erklären.
> -   k2: Ich kann beschreiben, wie L-Expr die Sprachstufe L-Int um Multiplikation, Division und unäres Minus erweitert.
> -   k3: Ich kann die konkrete Lispy-Grammatik von L-Int so erweitern, dass Multiplikation, Division und unäres Minus korrekt erkannt werden.
> -   k3: Ich kann die abstrakte Syntax (AST) von L-Int um neue Knotentypen für Multiplikation und Division ergänzen und den Interpreter entsprechend anpassen.
> -   k3: Ich kann unäres Minus beim AST-Bau auf vorhandene AST-Knoten desugaren und die Auswirkungen dieser Design-Entscheidung erläutern.
> -   k4: Ich kann erklären und am Beispiel zeigen, wie Vererbung zwischen Interpreter-Klassen (z.B. `InterpreterLexpr extends InterpreterLint`) die Wiederverwendung von Implementierungen zwischen Sprachstufen ermöglicht.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Unäres Minus als Desugaring modellieren**
>
> Wir haben in L-Expr eine neue konkrete Form `(- e)` für unäres Minus eingeführt.
>
> 1.  Skizzieren Sie eine Regel, wie `(- e)` beim AST-Bau in einen vorhandenen AST-Knoten übersetzt werden kann (z.B. in einen `SubExpr`). Schreiben Sie diese Regel textuell oder in einer Art Pseudocode auf.
> 2.  Diskutieren Sie in der Gruppe: Welche Vor- und Nachteile hat es, kein eigenes `UnaryMinusExpr` einzuführen, sondern unäres Minus auf bestehende AST-Knoten zu desugaren?
>
> **Mehrstellige Operatoren im AST**
>
> In Lispy können Sie `(+ 1 2 3 4)` oder `(* 2 3 4)` schreiben, also Operatoren mit mehr als zwei Operanden. Unsere abstrakte Syntax für `AddExpr`, `MulExpr` usw. ist aber binär (jeweils genau zwei Operanden).
>
> 1.  Skizzieren Sie, wie der AST für `(+ 1 2 3 4)` mit nur binären `AddExpr`-Knoten aussehen könnte (zeichnen Sie den Baum oder schreiben Sie die verschachtelte Struktur auf).
> 2.  Überlegen Sie, ob Sie diesen Baum eher links-assoziativ `((((1 + 2) + 3) + 4))` oder rechts-assoziativ `((1 + (2 + (3 + 4))))` bauen würden. Diskutieren Sie kurz, ob das hier (bei Addition/Multiplikation) semantisch einen Unterschied macht und in welchen Fällen Assoziativität wichtig werden könnte.
>
> **Design der Interpreter-Hierarchie**
>
> Die Interpreter-Klassen sind so aufgebaut, dass jede neue Sprachstufe von der vorherigen erbt, z.B. `InterpreterLexpr extends InterpreterLint`.
>
> 1.  Skizzieren Sie in einem Mini-Klassendiagramm, wie die Interpreter-Hierarchie in den ersten beiden Sprachstufen aussieht (nur Klassenname und `eval`-Methode).
> 2.  Diskutieren Sie in der Gruppe:
>     -   Was sind Vorteile dieser Vererbungsstrategie, wenn wir viele aufeinander aufbauende Sprachstufen haben?
>     -   Welche Schwierigkeiten könnten auftreten, wenn eine spätere Sprachstufe ein Verhalten der Basisstufe ändern statt nur erweitern möchte?
>
> </details>

<a id="id-3b77e4be5a2314d1b8ca4913379e49498c040ad0"></a>

#### L-Expr: Vorrang und Assoziativität

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> In Lispy mit Präfix-Notation und vielen Klammern gibt es keine Mehrdeutigkeit: Die Struktur des Ausdrucks ist durch die Klammerung eindeutig vorgegeben.
>
> In einer Java- oder C++-ähnlichen Infix-Notation dagegen brauchen wir **Vorrangregeln** und **Assoziativität**, damit Ausdrücke wie `1+2*3` eindeutig interpretiert werden. Multiplikation und Division sollen stärker binden als Addition und Subtraktion, und alle diese Operatoren verhalten sich in unseren Beispielen **linksassoziativ** (also `1-2-3 = (1-2)-3`).
>
> Diese Informationen kodieren wir nicht "irgendwo im Parser", sondern **direkt in der konkreten Grammatik**. Dazu verwenden wir eine **gestufte Grammatik** mit mehreren Ebenen wie `expr`, `term` und `atom`, wobei `expr` die Operatoren mit der niedrigsten Priorität und `atom` die mit der höchsten Priorität beschreibt. Die Wiederholung `(...)*` in diesen Regeln erzeugt dabei automatisch **linksassoziative** Parse-Bäume. So erreichen wir, dass z.B. `1+2*3` immer als `1+(2*3)` und nicht als `(1+2)*3` geparst wird.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/JWP8-QvDufQ)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-expr-vorrang-und-assoziativitt/7035167b1e93fd407e8d9948b7b9c421)\]
>
> </details>

##### Java-artige Infix-Syntax: Vorrangregeln

In Lispy gibt es durch die Präfix-Notation und die Klammern **keine Vorrangprobleme**:

-   `(* (+ 1 2) 3)` ist immer eindeutig

In Java-ähnlicher Infix-Syntax:

-   `1+2*3   ==   1+(2*3)   !=   (1+2)*3`

<!-- -->

-   Multiplikation/Division binden **stärker** als Addition/Subtraktion.

Die Eingabe `1+2*3` muss als `1+(2*3)` interpretiert werden, da `*` Vorrang vor `+` hat.

##### Assoziativität (Klammerung)

Nicht nur der **Vorrang** (Multiplikation/Division vor Addition/Subtraktion) ist wichtig, sondern auch die **Assoziativität** der Operatoren.

Für unsere Infix-Ausdrücke gilt:

`+`, `-`, `*`, `/` sind **linksassoziativ**: (werden von **links** geklammert)

    1 - 2 - 3   =   (1 - 2) - 3
    8 / 4 / 2   =   (8 / 4) / 2
    1 + 2 + 3   =   (1 + 2) + 3

##### Vorrang und Assoziativität: Gestufte Grammatik-Regeln

Um Vorrang und Assoziativität zu berücksichtigen, formuliert man traditionell in der konkreten Grammatik "gestufte" Regeln. Dabei tauchen die Operatoren mit der kleinsten Priorität ganz oben auf, und die Operatoren mit höherer Priorität folgen in den tieferen Stufen, und ganz unten kommen die Operatoren mit der höchsten Priorität. Diese letzte Regel nennt man oft `atom` oder `primary` oder auch `factor`.

``` ebnf
expr  ::= term ('+' term)*
term  ::= atom ('*' atom)*
atom  ::= '-' atom
        | INT
```

> [!TIP]
>
> **Hinweis**: Das Einbauen von Subtraktion und Division sind aus Gründen der Übersichtlichkeit hier nicht gezeigt. Wir betrachten das als Teil der Challenges und/oder des L-Expr-Übungsblattes.

> [!TIP]
>
> **Hinweis**: Geklammerte Ausdrücke haben ebenfalls wie das unäre Minus die höchste Priorität. Wir werden das als Teil der Challenges und/oder des L-Expr-Übungsblattes einbauen.

<p align="right">Beispiel Parsen “1+2*3” und “1+2+3”</p>

Diese etwas komplex anmutende Struktur ist ein Standardmuster, das Sie in vielen Parsern wiederfinden werden, und soll sicherstellen, dass die Vorrangregeln für Addition und Multiplikation korrekt beachtet werden, d.h. dass `2+3*4` als `2+(3*4)` geparst wird und nicht fälschlicherweise als `(2+3)*4` erkannt wird.

Zusätzlich muss bei LL-Parsern Links-Rekursion vermieden werden: Die Parser-Regeln werden in Funktionsaufrufe übersetzt, d.h. bei einer Links-Rekursion würde man dieselbe Regel immer wieder aufrufen, ohne ein Token aus dem Token-Strom zu entnehmen.

Eigenschaften:

-   Vorrang über die **Struktur**:

    -   `expr` = schwächste Ebene (`+`, `-`)
    -   `term` = mittlere Ebene (`*`, `/`)
    -   `atom` = stärkste Ebene (`INT`, unäres Minus)

-   Assoziativität über das `(...)*`: Wiederholung nach rechts $\to$ linksassoziative Bäume. Jede Wiederholung von rechts hängt einen neuen Operator rechts an den bereits aufgebauten Teilausdruck - dadurch landen die früheren Operatoren weiter oben im Baum, und der Baum wird links-astig: `((1+2)+3)`.

##### Wrap-up

-   In Infix-Notation brauchen wir:
    -   **Vorrang**: `*` und `/` binden stärker als `+` und `-`
    -   **Assoziativität**: `+`, `-`, `*`, `/` sind linksassoziativ, z.B. `1-2-3 = (1-2)-3`

<!-- -->

-   **Gestufte konkrete Grammatik** (`expr -> term -> atom`) modelliert Vorrang:
    -   `expr`: Ebene mit `+` und `-`
    -   `term`: Ebene mit `*` und `/`
    -   `atom`: Ebene mit Literalen, Klammern und unärem Minus

<!-- -->

-   Muster `X ::= Y (op Y)*` erzeugt **linksassoziative** Bäume

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Im ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 6 "Parsing Expressions" und Kapitel 7 "Evaluation Expressions" nachlesen.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann erklären, warum Infix-Notation ohne Vorrangregeln und Assoziativität mehrdeutig ist.
> -   k2: Ich kann beschreiben, wie eine gestufte Grammatik (`expr`/`term`/`atom`) Operatorvorrang modelliert.
> -   k3: Ich kann eine gegebene flache Grammatik für arithmetische Ausdrücke so umschreiben, dass Vorrang und Linksassoziativität korrekt berücksichtigt werden.
> -   k3: Ich kann zu einem Ausdruck wie `1+2*3-4` anhand der Grammatik die zugehörige Klammerung und den Parse-Tree konstruieren.
> -   k2: Ich kann erläutern, wie das Wiederholungsmuster `(...)*` in Grammatikregeln zu linksassoziativen Parse-Bäumen führt.
> -   k4: Ich kann verschiedene Varianten einer Expression-Grammatik vergleichen und begründen, ob sie mehrdeutig sind oder nicht.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Ambiguität der "flachen" Grammatik**
>
> Gegeben sei:
>
> ``` ebnf
> expr ::= expr '+' expr
>        | expr '*' expr
>        | INT
> ```
>
> 1.  Zeigen Sie, dass diese Grammatik für den Ausdruck `1+2*3` mehrdeutig ist.
> 2.  Zeichnen Sie zwei verschiedene Parse-Trees für `1+2*3`, die aus dieser Grammatik entstehen können.
> 3.  Welche der beiden Klammerungen entspricht der gewünschten Interpretation in Java/C++? Welche nicht?
> 4.  Formulieren Sie in Worten, welches Problem hier auftritt und wie eine gestufte Grammatik dieses Problem löst.
>
> **Assoziativität sichtbar machen**
>
> Betrachten Sie die Grammatik aus dem Beispiel im Skript:
>
> ``` ebnf
> expr  ::= term ('+' term)*
> term  ::= atom ('*' atom)*
> atom  ::= '-' atom
>         | INT
> ```
>
> 1.  Zeichnen Sie die Parse-Trees für die folgenden Eingaben nach dieser Grammatik:
>     -   `1 + 2 + 3`
>     -   `2 * 3 * 4`
>     -   `1 + 2 * 3`
>     -   `4 * 5 + 6`
>     -   `-3 * 4`
> 2.  Schreiben Sie zu jedem Parse-Tree die explizite Klammerung des Ausdrucks dazu, z.B. `(1 + 2) + 3`.
> 3.  Diskutieren Sie in der Gruppe:
>     -   Warum sind die Bäume links-astig?
>     -   Wie würde eine Grammatik aussehen, die `+` (oder `*`) **rechtsassoziativ** parst?
>
> </details>

<a id="id-2e5ecf5bc552fd7f2cdf3903747b45e30328286a"></a>

#### L-Expr: ANTLR-Grammatik und Vorrangregeln

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> ANTLR ist ein Parser‑Generator, der aus einer Grammatik einen Lexer, einen LL(\*)‑Parser und Hilfsklassen für die Traversierung des Parse-Trees in verschiedenen Zielsprachen (Java, Python, C++, ...) generiert.
>
> In einer ANTLR-Grammatik werden **Lexer-Regeln** mit **Großbuchstaben** geschrieben. Jede Lexer-Regel definiert einen regulären Ausdruck und liefert einen Token-Typ zurück, dessen Name der Regelname ist. Der Lexer wählt immer den **längsten Match**; bei Gleichstand gewinnt die **zuerst definierte** Regel.
>
> **Parser-Regeln** beginnen mit einem **Kleinbuchstaben** und bestehen aus einem Regelnamen (linke Seite) und einer Produktion (rechte Seite). Auf der rechten Seite können Token-Typen (Lexer-Regeln oder implizite Tokens in `'...'`) und andere Parser-Regeln in beliebiger Reihenfolge kombiniert werden. Parser-Regeln werden in Methoden des generierten Parsers übersetzt (vergleichbar zu einem rekursiv‑absteigenden Parser).
>
> Parser-Regeln können mehrere **Alternativen** haben, getrennt durch `|`. Bei Mehrdeutigkeiten entscheidet ANTLR zugunsten der **ersten passenden Alternative**. Mit `?`, `*` und `+` lassen sich optionale, beliebig oft oder mindestens einmal wiederholte Teile formulieren.
>
> ANTLR4 erlaubt im Gegensatz zu vielen klassischen LL(1)- bzw. handgeschriebenen rekursiv‑absteigenden Parsern auch **direkte Linksrekursion** in Parser-Regeln und nutzt diese u.a. zur automatischen Behandlung von **Operatorpräzedenz** und **Assoziativität**.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/ksoiGliDBZs)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-expr-antlr-grammatik-und-vorrangregeln/b66afbfbf3a1c9c9f25fb2c8f051ce13)\]
>
> </details>

##### Von klassischer CFG zur ANTLR‑Grammatik

Erinnerung an "Programmieren 2":

-   ANTLR ist eine Java-Bibliothek
-   Generiert aus einer Grammatik einen Lexer und LL(\*)-Parser
-   Eingabe-String plus Lexer/Parser $\to$ Parse-Tree mit Kontextklassen
-   Zusätzlich: Klassen für Visitor-Pattern

In [Prog2](https://github.com/Programmiermethoden-CampusMinden/Prog2-Lecture-S26/blob/master/lecture/tooling/antlr.md) haben wir bereits ANTLR als Java-Bibliothek kennengelernt. Wir haben uns dort angeschaut, wie wir das Tool in einem Java-Projekt über Gradle einbinden können, wie wir die generierten Lexer und Parser aufrufen, und wir haben sogar die zu den Grammatik-Regeln generierten Kontextklassen betrachtet und das Visitor-Pattern zum Ablaufen der Parse-Trees benutzt.

Wir benutzen hier ANTLR in der Version **4**, manchmal auch als "ANTLR4" geschrieben.

Jetzt wollen wir auf die ANTLR-Grammatik schauen.

##### Erinnerung: Konkrete Syntax für L-Expr

``` ebnf
eform ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT   ::= [0-9]+
---

eform ::= '(' '*' eform eform+ ')' | '(' '/' eform eform+ ')' | '(' '-' eform ')'

lexpr ::= eform EOF
```

Im Prinzip sieht unsere konkrete Grammatik bereits der ANTLR-Grammatik recht ähnlich. Wir müssen zunächst die `::=` durch einen einfachen Doppelpunkt `:` ersetzen. Zusätzlich muss jede Regel mit einem Semikolon `;` abgeschlossen werden.

Darüber hinaus kommen noch Namenskonventionen, die die Art der Regel erkennen lassen: Kleingeschriebene Regeln gelten für den Parser, großgeschriebene Regeln sind Lexer-Regeln. Die Reihenfolge der Regeln ist u.a. für Prioritäten bei Mehrdeutigkeiten relevant.

##### ANTLR-Grammatik für L-Expr (Parser-Teil)

``` antlr
grammar Lispy;

lexpr       : eform EOF ;

eform       : atom                              #atomExpr
            | '(' '-' eform ')'                 #unaryMinusExpr
            | '(' '+' eform eform+ ')'          #addExpr
            | '(' '-' eform eform+ ')'          #subExpr
            | '(' '*' eform eform+ ')'          #mulExpr
            | '(' '/' eform eform+ ')'          #divExpr
            ;

atom        : INT ;
```

-   `lexpr` ist der Einstiegspunkt
-   `eform` entspricht unseren Ausdrücken

Hier sehen Sie den Parser-Teil einer ANTLR-Grammatik für L-Expr.

Als erste Zeile findet man immer die **Deklaration** `grammar <NAME>;`, wobei der Name `<NAME>` auch der Dateiname ist (`NAME.g4`) und später den Präfix für die generierten Lexer-/Parser-/Visitor-Klassen bildet. Unsere Grammatik würde also in der Datei `Lispy.g4` erwartet.

**Parser-Regeln** beginnen in ANTLR mit einem **Kleinbuchstaben** und können andere Parser-Regeln "aufrufen" und auch Lexer-Regeln beinhalten. Jede Regel endet mit einem Semikolon.

Wir haben eine Parser-Regel `lexpr` als **Einstiegspunkt** (erste Regel), die genau eine `eform` gefolgt vom Token `EOF` erwartet.

Die `eform`-Regel entspricht ziemlich direkt unserer konkreten EBNF-Grammatik. ANTLR4 kommt mit (direkter) Linksrekursion zurecht, weshalb wir die Grammatik relativ intuitiv formulieren können. Eine `eform` kann also entweder ein `atom` sein, oder eine `'(' '-' eform ')'` usw.

Nach den Parser-Regeln folgen üblicherweise die Lexer-Regeln (siehe nächste Folie).

###### Formen der Subregeln

####### Standardregeln

Jede Regel hat einen Kopf (Regelname) und nach dem ":" den Regelkörper. Darin können Token wie `ID` oder Literale (implizite Token) `'='` und `';'` gematcht werden und andere Regeln "aufgerufen" werden wie `expr`. Jede Regel wird mit einem Semikolon abgeschlossen.

``` antlr
stmt  : ID '=' expr ';' ;
```

Um die Regel `stmt` anwenden zu können, müssen alle Elemente auf der rechten Seite der Regel erfüllt werden. Dabei müssen die Token wie `ID`, `'='` und `';'` in angegebenen Reihenfolge matchen und die Subregel `expr` muss erfüllt werden können.

Das abschließende Semikolon am Ende einer ANTLR-Regel markiert für ANTLR das Ende der Regel und dient als Hilfe beim Parsen der Grammatik und bezieht sich nicht auf den Input.

####### Alternativen

Wie auch im RD-Parser können wir in ANTLR-Grammatiken Alternativen ausdrücken:

``` antlr
stmt  : ID '=' expr ';' | expr ';' ;
```

**Alternativen** werden durch ein `|` getrennt. Hier muss genau eine Alternative erfüllt werden. Falls nötig, trennt man die Alternativen durch Einschließung in runden Klammern vom Rest der Regel ab (Gruppierung): `r : a (b | c) d ;`.

####### Wiederholungen (Multiplizitäten)

Teile der Regeln können wiederholt werden. Die Parser-Regeln nutzen die aus regulären Ausdrücken bekannten Operatoren `+` (einmal oder öfter) und `*` (beliebig oft) bzw. `?` (einmal oder keinmal: "optional").

``` antlr
expr  : term ('+' term)* ;
```

Der durch den `*` gekennzeichnete Teil kann beliebig oft vorkommen oder auch fehlen. Entsprechend würde eine `expr` dann erfüllt sein, wenn ein `term` vorliegt, oder auch wenn ein `term` und ein `'+'` und ein weiterer `term` gematcht wurde, oder auch mit mehrfachen Wiederholungen von `'+' term`.

Bei einem `+` müsste der Teil mind. einmal vorkommen, und bei einem `?` entsprechend einmal oder gar nicht.

(vgl. [github.com/antlr/antlr4/blob/master/doc/parser-rules.md](https://github.com/antlr/antlr4/blob/master/doc/parser-rules.md#subrules))

###### Reihenfolge in Grammatik definiert Priorität

Falls mehr als eine Parser-Regel (oder Alternative) die selbe Input-Sequenz matcht, löst ANTLR diese Mehrdeutigkeit auf, indem es die erste Regel/Alternative nimmt, die an der Entscheidung beteiligt ist.

``` antlr
start : stmt ;

stmt  : expr | ID  ;
expr  : ID   | NUM ;
```

Bei der Eingabe "foo" würde die Alternative `ID` in der Regel `expr` "gewinnen", weil sie in der Grammatik vor der Alternative `ID` in der Regel `stmt` kommt und damit Vorrang hat.

###### Benannte Alternativen (Label)

Man kann Alternativen in einer Produktionsregel auch individuell benennen über "`#...`". Das `#` leitet dabei die Benennung ein, gefolgt vom Label: `#foo` wäre also das Label `foo` für eine Alternative. Wenn man das nutzt, müssen immer **alle** Alternativen einer Regel benannt werden.

Benannte Alternativen sind später recht praktisch, da ANTLR benannte Alternativen im generierten Visitor wie normale Regeln behandelt und eigene `visitXYZ`-Methoden für die Label generiert.

Man kann die Label aber nicht in der Grammatik wie andere Regeln verwenden.

##### ANTLR-Grammatik für L-Expr (Lexer-Teil)

``` antlr
...


INT         : [0-9]+ ;

COMMENT     : ';;' ~[\r\n]* -> skip ;
WS          : [ \t\r\n,]+ -> skip ;
```

-   Token-Typen: `INT`, `'('`, `'-'`, ...
-   Whitespace und Kommentare werden ignoriert

Der Lexer-Teil der Grammatik definiert, wie ANTLR den Eingabetext in Tokens aufteilt. Üblicherweise findet man diese Regeln nach den Parser-Regeln (siehe vorige Folie).

**Lexer-Regeln** beginnen mit einem **Grossbuchstaben** und definieren einen regulären Ausdruck, der auf den Eingabetext angewendet wird.

``` antlr
INT : [0-9]+ ;
WS  : [ \t\n]+ -> skip ;
```

Jede Lexer-Regel entspricht einem (benannten) **Token**. Im Beispiel gibt es die Regel `INT`, die den regulären Ausdruck `[0-9]+` anwendet. Damit matcht das Token `INT` auf alle Zeichenfolgen, die aus einer oder mehreren Ziffern bestehen.

Die Whitespace-Token (`WS`) werden im Beispiel zwar gematcht, aber danach **verworfen** (`-> skip`) - wir müssen diese zwar erkennen und aus der Eingabe entfernen, brauchen sie aber nicht für die weitere Prüfung der Strukturen.

Zusätzlich gibt es auch nicht benannte Token ("**implizite Token**", s.u.), das sind die in `'` eingeschlossenen Zeichenketten, beispielsweise `'='` oder `';'`.

Das Ergebnis ist ein Strom von Tokens, auf dem der Parser aufbaut.

###### Implizite Token

Statt `PLUS` kann man in Parser-Regeln auch direkt `'+'` schreiben, d.h. das Lexem direkt ausschreiben und in **einfache** Anführungszeichen einschließen. ANTLR erzeugt dann automatisch ein unbenanntes Token (deshalb auch "implizites Token" genannt).

Die Länge der Zeichenkette spielt dabei keine Rolle, es werden hier immer einfache Anführungszeichen verwendet.

###### To EOF not to EOF?

Startregeln müssen nicht unbedingt den gesamten Input "konsumieren". Sie müssen per Default nur eine der Alternativen in der Startregel erfüllen.

####### Ohne EOF: Es darf ein Rest vom Input übrig bleiben

Betrachten wir noch einmal einen leicht modifizierten Ausschnitt aus der obigen Grammatik:

``` antlr
start : stmt ;
```

Die Startregel wurde so geändert, dass sie nur noch genau ein Statement akzeptieren soll.

In diesem Fall würde die Startregel bei der Eingabe "aa bb" nur den ersten Teil "aa" konsumieren (als Token `ID`) und das folgende "bb" ignorieren. **Das wäre in diesem Fall aber auch kein Fehler.**

####### Mit EOF: Der gesamte Input muss passen

Wenn der **gesamte Eingabestrom** durch die Startregel erklärt werden soll, dann muss das vordefinierte Token `EOF` am Ende der Startregel eingesetzt werden:

``` antlr
start : stmt EOF;
```

Hier würde die Eingabe "aa bb" zu einem Fehler führen, da nur der Teil "aa" durch die Startregel abgedeckt ist (Token `ID`), und der Rest "bb" zwar sogar ein gültiges Token wäre (ebenfalls `ID`), aber eben nicht mehr von der Startregel akzeptiert. Durch das `EOF` soll die Startregel aber den gesamten Input konsumieren und erklären, was hier nicht geht und entsprechend zum Fehler führt.

(vgl. [github.com/antlr/antlr4/blob/master/doc/parser-rules.md](https://github.com/antlr/antlr4/blob/master/doc/parser-rules.md#start-rules-and-eof))

> [!TIP]
>
> ###### Reservierte Schlüsselwörter
>
> Die folgenden Strings stellen reservierte Schlüsselwörter von ANTLR dar und dürfen nicht als Token, Regel oder Label genutzt werden:
>
>     import, fragment, lexer, parser, grammar, returns, locals, throws, catch, finally, mode, options, tokens
>
> `rule` ist zwar kein Schlüsselwort, wird aber als Methodenname bei der Codegenerierung verwendet. =\> Wie ein Schlüsselwort behandeln!
>
> (vgl. [github.com/antlr/antlr4/blob/master/doc/lexicon.md](https://github.com/antlr/antlr4/blob/master/doc/lexicon.md))

##### Arbeitsweise von ANTLR

-   ANTLR generiert aus der Grammatik: Lexer, Parser, Visitor, ...
-   Lexer konsumiert Input und erzeugt Tokenstrom
-   Parser konsumiert Tokenstrom und erzeugt Parse-Tree

``` java
    var source = "(+ 1 2)";

    var input = CharStreams.fromString(source);
    var lexer = new LispyLexer(input);
    var tokens = new CommonTokenStream(lexer);

    var parser = new LispyParser(tokens);
    var tree = parser.lexpr();
```

<p align="right"><a href="http://lab.antlr.org/">Web: Lispy (Grammatik und Regeln, Eingabe und Parse-Tree)</a></p>

##### Verhalten des Lexers

1.  **Längster Match**

    Primäres Ziel: Erkennen der längsten Zeichenkette

    ``` antlr
    INT  : [0-9]+ ;
    ID   : [a-zA-Z][a-zA-Z0-9]* ;
    ```

    Eingabe "foo42": Token `ID` (nicht `ID`, `INT`)

    Die Regel, die den längsten Match für die aktuelle Eingabesequenz produziert, "gewinnt".

<!-- -->

2.  **Reihenfolge** in Grammatik definiert Priorität

    ``` antlr
    FOR : 'for' ;
    ID  : [a-z][a-zA-Z]* ;
    ```

    Eingabe "for": Token `FOR`

    Falls mehr als eine Lexer-Regel die selbe Inputsequenz matcht, dann hat die in der Grammatik zuerst genannte Regel Priorität.

<!-- -->

3.  **Implizite Token**: haben höchste Priorität

    ``` antlr
    foo  : '0' | NUM EOF ;

    NUM  : [0-9]+ ;
    WS   : [ \t\r\n]+ -> skip ;
    ```

    Eingabe "0": Token `'0'` (nicht `NUM`)

    Implizite Tokens (`'...'`) werden intern **vor** expliziten Lexer‑Regeln einsortiert und bekommen dadurch eine noch höhere Priorität.

##### Berücksichtigung von Präzedenz im Parser

Wir können die gestufte konkrete Grammatik, die die Operator-Präzedenz berücksichtigt, direkt nach ANTLR übersetzen:

-   **konkrete Grammatik** (gestuft):

    ``` ebnf
    expr  ::= term ('+' term)*
    term  ::= atom ('*' atom)*
    atom  ::= '-' atom
            | INT
    ```

<!-- -->

-   **ANTLR**-Grammatik:

    ``` antlr
    expr  : term ('+' term)* ;
    term  : atom ('*' atom)* ;
    atom  : '-' atom
          | INT
          ;
    ```

Die Präzedenz wird dabei durch die Struktur berücksichtigt: `expr` über `term` über `atom`.

Die gewünschte Linksassoziativität für die Operatoren `+`und `*` wird durch die Formulierung `(...)*` berücksichtigt.

##### Direkte Linksrekursion und ANTLR4 - automatische Präzedenz

ANTLR4 kann **direkte Linksrekursion** automatisch auflösen. Die Regel `r : r T U | V ;` kann also in ANTLR4 verarbeitet werden.

ANTLR nutzt beim Auflösen der direkten Linksrekursion die Strategie des ["*precedence climbing*"](https://www.antlr.org/papers/Clarke-expr-parsing-1986.pdf) und löst nach der **Reihenfolge der linksrekursiven Alternativen** in einer Regel auf. Dies kann man ausnutzen, um über die Reihenfolge der linksrekursiven Alternativen die Operator-Präzedenz abzubilden:

Aus der Grammatik mit gestuften Regeln zur Berücksichtigung von Präzedenz und (Links-) Assoziativität ...

``` antlr
expr  : term ('+' term)* ;
term  : atom ('*' atom)* ;
atom  : '-' atom
      | INT
      ;
```

... wird eine Grammatik mit linksrekursiven Alternativen, wo sich der Vorrang über die Reihenfolge der linksrekursiven Alternativen bestimmt (von oben nach unten):

``` antlr
expr  : expr '*' expr
      | expr '+' expr
      | '-' atom
      | INT
      ;
```

Unter den beiden linksrekursiven Alternativen `expr '*' expr` und `expr '+' expr` hat die erste Alternative die höhere Priorität und würde beim Parsen wie gewünscht weiter unten im Baum landen.

Beide Varianten sind machbar. Entscheiden Sie selbst, was (für Sie) lesbarer ist.

> [!CAUTION]
>
> ###### Indirekte Linksrekursion nicht erlaubt
>
> Mit **indirekter** Linksrekursion kann ANTLR (v4) **nicht** umgehen:
>
> ``` antlr
> expr : expM | ... ;
> expM : expr '*' expr ;
> ```
>
> Hier würden sich die Regeln `expM` und `expr` gegenseitig aufrufen und kein Token aus dem Tokenstrom entfernen, so dass der generierte LL-Parser hier in einer Endlosschleife stecken bleiben würde. Mit indirekter Linksrekursion kann ANTLR nicht umgehen.
>
> **Indirekte Linksrekursion ist nicht erlaubt!**

###### Assoziativität

Per Default werden Operatoren wie `+` von ANTLR automatisch als **linksassoziativ** behandelt, da bei Mehrdeutigkeiten in der Grammatik stets die erste passende Regel/Alternative genommen wird. Dadurch wird die übliche Klammerung von `+` und `*` berücksichtigt, d.h. `1+2+3` wird mit der gezeigten Grammatik wie erwartet als `(1+2)+3` geparst.

Die Eingabe `2^3^4` sollte aber als `2^(3^4)` geparst werden. Analog sollte `a=b=c` in C/C++ als `a=(b=c)` verstanden werden. Für *rechts-assoziative* Operatoren muss man ANTLR dies explizit mit `<assoc=right>` in der Grammatik mitteilen:

``` antlr
expr : <assoc=right> expr '^' expr
     | INT
     ;
```

##### Ausblick

Damit haben wir die sprichwörtliche "Spitze des Eisbergs" gesehen. Mit ANTLR sind noch viele weitere Dinge möglich. Bitte nutzen Sie aktiv die Dokumentation auf [github.com/antlr/antlr4](https://github.com/antlr/antlr4).

##### Wrap-up

-   Lexer-Regeln beginnen mit **Großbuchstaben**
    -   Längster Match gewinnt, bei Gleichstand: zuerst definierte Regel
    -   Implizite Tokens (`'...'`) haben Vorrang vor expliziten Lexer-Regeln

<!-- -->

-   Parser-Regeln beginnen mit **Kleinbuchstaben**
    -   Regeln können Token-Typen (Lexer-Regeln oder `'...'`) und andere Parser-Regeln kombinieren
    -   Regeln können Alternativen haben (`|`) sowie optionale/mehrfache Teile (`?`, `*`, `+`)
    -   Bei Mehrdeutigkeit: Vorrang für die erste passende Alternative
    -   Startregel + `EOF` erzwingt, dass der **gesamte** Input konsumiert wird
    -   ANTLR4 erlaubt **direkte** Linksrekursion (indirekte nicht)

<!-- -->

-   Vorrang und Assoziativität für Ausdrücke in ANTLR:
    -   Gestufte Grammatik-Regeln (`expr` / `term` / `atom`) kodieren Präzedenz strukturell
    -   Linksrekursive Regel mit geordneter Alternativenliste (Reihenfolge der linksrekursiven Alternativen steuert den Vorrang der Operatoren)
    -   Linksassoziativität ist Standard; Rechtsassoziativität kann mit `<assoc=right>` deklariert werden

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Sie finden auf der [ANTLR-Homepage](https://www.antlr.org) Links zur Dokumentation und auch zum [ANTLR-Projekt](https://github.com/antlr/antlr4) auf GitHub.
>
> Eine ältere, aber dennoch interessante Quelle vom "Kopf" hinter ANTLR (Terence Parr) ist ([Parr 2014](#ref-Parr2014)), die auch online verfügbar ist.
>
> Die [ANTLR-Dokumentation](https://github.com/antlr/antlr4/blob/master/doc/index.md) und die [ANTLR-FAQ](https://github.com/antlr/antlr4/blob/master/doc/faq/index.md) bieten ebenfalls interessante Einstiegspunkte zur Vertiefung für Fortgeschrittene.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den grundsätzlichen Aufbau einer ANTLR-Grammatik (Lexer-Teil, Parser-Teil, Startregel) erklären.
> -   k2: Ich kann das Verhalten des ANTLR-Lexers bzgl. längstem Match, Regelreihenfolge und impliziten Tokens beschreiben.
> -   k3: Ich kann eine gegebene EBNF-Grammatik für arithmetische Ausdrücke in eine äquivalente ANTLR-Grammatik übersetzen.
> -   k3: Ich kann in ANTLR Parser-Regeln mit Alternativen sowie optionalen und wiederholten Teilen formulieren.
> -   k3: Ich kann Operatorpräzedenz und Linksassoziativität entweder über gestufte Regeln (`expr`/`term`/`atom`) oder über eine linksrekursive `expr`-Regel in einer ANTLR-Grammatik umsetzen.
> -   k4: Ich kann für eine gegebene ANTLR-Grammatik begründen, wie eine konkrete Eingabe (z.B. `2+3*4`) geparst wird, und den entstehenden Parse-Tree grob skizzieren.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Von EBNF zu ANTLR mit impliziten Tokens**
>
> Gegeben sei die folgende EBNF-Grammatik für einfache logische Ausdrücke mit C‑ähnlicher Präzedenz (`not` bindet am stärksten):
>
> ``` ebnf
> expr   ::= disj
> disj   ::= conj ('or' conj)*
> conj   ::= atom ('and' atom)*
> atom   ::= 'not' atom
>          | '(' expr ')'
>          | ID
> ```
>
> Dabei soll eine `ID` mit einem kleinen Buchstaben beginnen und danach beliebig viele kleine/große Buchstaben und Ziffern beinhalten. Eine ID besteht dabei aus mindestens einem Zeichen.
>
> Übersetzen Sie diese Grammatik in eine ANTLR-Grammatik (`Logic.g4`) mit:
>
> -   einer Startregel `expr`
> -   impliziten Tokens für die Schlüsselwörter und Klammern
> -   einer expliziten Lexer-Regel für `ID`,
> -   einer Lexer-Regel für Whitespace; dieser soll verworfen werden
>
> **Präzedenzfehler finden und korrigieren**
>
> Betrachten Sie die folgende ANTLR-Grammatik für arithmetische Ausdrücke:
>
> ``` antlr
> grammar ArithWrong;
>
> expr : term (('+' | '-') term)* ;
> term : atom (('*' | '/') atom)* ;
> atom : '-' expr
>      | INT
>      | '(' expr ')'
>      ;
> ```
>
> mit `INT` ein oder mehrere Ziffern (wie üblich).
>
> 1.  Überlegen Sie, wie der Ausdruck `-1*2` mit dieser Grammatik geparst wird. Skizzieren Sie grob den Parse-Tree (nur mit den Regeln `expr`, `term`, `atom`).
> 2.  Diskutieren Sie: Entspricht das der üblichen Bedeutung von `-1*2` in C/Java?
> 3.  Ändern Sie nur die Definition von `atom` so, dass das unäre Minus mit höherer Präzedenz als `*` und `/` behandelt wird (und der Rest weiterhin funktioniert).
>
> **Implizite Tokens und Lexer-Priorität**
>
> Gegeben sei ein Ausschnitt einer ANTLR-Grammatik:
>
> ``` antlr
> grammar Mini;
>
> start : 'if' '(' ID ')' EOF ;
> ```
>
> Dabei soll eine `ID` mit einem kleinen Buchstaben beginnen und danach beliebig viele kleine/große Buchstaben und Ziffern beinhalten. Eine ID besteht dabei aus mindestens einem Zeichen.
>
> 1.  Welche Tokenfolge erzeugt der Lexer für die Eingabe `if(x)`?
>
> 2.  Diskutieren Sie: Was würde passieren, wenn Sie statt `'if'` in der Startregel eine explizite Lexer-Regel `IF : 'if' ;` und die Startregel als `start : IF '(' ID ')' EOF ;` schreiben würden?
>
> 3.  Variieren Sie nun die Reihenfolge der Lexer-Regeln:
>
>     ``` antlr
>     ID : [a-z][a-zA-Z0-9]* ;
>     IF : 'if' ;
>     ```
>
>     Diskutieren Sie:
>
>     -   Welche Tokenfolge erzeugt der Lexer nun für die Eingabe `if(x)`?
>     -   Warum macht es aus Sicht der ANTLR-Spezifikation trotzdem einen Unterschied, ob Sie `'if'` als implizites Token oder als explizite Lexer-Regel schreiben?
>
> **Linksrekursion und Vorrang**
>
> Betrachten Sie die folgende typische ANTLR-Grammatik für Expressions:
>
> ``` antlr
> program : expr EOF ;
>
> expr
>   : expr ('*'|'/') expr
>   | expr ('+'|'-') expr
>   | INT
>   ;
> ```
>
> In der gezeigten Schreibweise wird implizit ein Vorrang unter den Alternativen dieser direkt links-rekursiven Regel `expr` definiert und die Eingabe `2+3*4` würde korrekt als `2+(3*4)` geparst.
>
> Was passiert, wenn man nun versucht, die Operatoren auszuklammern und in eine eigene Regel zu verlagern?
>
> Betrachten Sie die folgende leicht geänderte Grammatik:
>
> ``` antlr
> program : expr_ EOF ;
>
> expr_
>   : expr_ operator expr_
>   | INT
>   ;
> operator
>   : ('*'|'/')
>   | ('+'|'-')
>   ;
> ```
>
> Was passiert hier bei der Eingabe von `2+3*4`?
>
> </details>

<a id="id-f47140a0e1424b798887e57fe5e33325a47a4010"></a>

#### L-Expr: ANTLR-Visitoren und Rückgabewerte

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> ANTLR erzeugt aus der Eingabe auf Basis der Grammatik einen Parse-Tree: Token sind die Blätter, jede angewendete Parser-Regel liefert einen inneren Knoten. Dieser Parse-Tree ist noch kein AST, eignet sich aber als Grundlage, um daraus einen AST zu konstruieren.
>
> Für die Verarbeitung des Parse-Tree stellt ANTLR generierte Visitor-Klassen bereit. Die Traversierung steuern wir beim Visitor selbst: Die geerbte Methode `visit()` übernimmt nur den Dispatch und ruft je nach Knotentyp die passende `visitRegelName()`-Methode auf. Dort müssen wir explizit entscheiden, welche Kindknoten besucht werden und wie aus deren Ergebnissen ein AST-Knoten aufgebaut wird.
>
> ANTLR übergibt an jede `visitRegelName()`-Methode ein Kontextobjekt `RegelNameContext`, das den Zugriff auf die Bestandteile der jeweiligen Regel erlaubt (z.B. weitere Kontexte oder Token über Methoden wie `ctx.eform()` oder `ctx.INT()`). Benannte Alternativen (`#label`) und Regel-Elemente mit Namen (`x=expr`) sind hilfreich, weil sie zu eigenen Kontextklassen `LabelContext` bzw. Zugriffsmethoden `visitLabel()` führen und so den Visitor-Code übersichtlicher machen.
>
> Der generische Parameter `<T>` der Visitor-Klassen legt den Rückgabetyp aller `visitXYZ()`-Methoden fest (z.B. `Expr` für einen AST-Builder oder `Object` für flexibel erweiterbare Builder-Hierarchien). Die Default-Implementierung in `BaseVisitor` ruft die vordefinierte Methode `visitChildren(ctx)` auf, das alle Kinder besucht und typischerweise das Ergebnis des letzten Kindes zurückgibt.
>
> Für Regeln mit eigener Semantik (Operatoren, Kontrollstrukturen, Klammern entfernen, ...) müssen wir `visitXYZ()` überschreiben und selbst festlegen, wie die Ergebnisse der Kindknoten kombiniert werden. Nur bei reinen Durchleitungsregeln reicht meist die Default-Implementierung.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/Ek4yxTOeQHQ)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-expr-antlr-visitoren-und-rckgabewerte/ed313fae1fc86df97b00c26fe4c31b76)\]
>
> </details>

##### Erinnerung: ANTLR-Toolchain: Von String zum Parse-Tree

``` java
    var source = "(+ 1 2)";

    var input = CharStreams.fromString(source);
    var lexer = new LispyLexer(input);
    var tokens = new CommonTokenStream(lexer);

    var parser = new LispyParser(tokens);
    var tree = parser.lexpr();
```

Ergebnis: ein **Parse-Tree**, noch kein AST

##### ANTLR: Generierte Klassen

-   Grammatik: `Lispy.g4`
    -   mit Regel `eform : '(' '+' eform eform+ ')'   #addExpr ;`

<!-- -->

-   ANTLR generiert:
    -   `LispyLexer`, `LispyParser`

    -   `LispyBaseVisitor<T>` mit

        ``` java
        T visitAddExpr(LispyParser.AddExprContext ctx) {
            return visitChildren(ctx);
        }
        ```

Wir haben bereits in Prog2 darüber gesprochen: [Einführung in ANTLR](https://github.com/Programmiermethoden-CampusMinden/Prog2-Lecture-S26/blob/master/lecture/tooling/antlr.md)

Hier nur kurz zur Erinnerung: ANTLR generiert uns aus der Grammatik `Lispy.g4` einen Visitor `LispyVisitor<T>` mit einer "leeren" Basisimplementierung `LispyBaseVisitor<T>`. Für jede Regel und benannte Alternative finden wir da eine `visitName()`-Methode, die in der Basisimplementierung einfach nur die Kinder der Kontextklasse (also die Bestandteile der Grammatikregel) rekursiv besucht. Dabei wird das letzte Ergebnis dann zurückgegeben.

Wenn wir unseren AST-Builder schreiben wollen, können wir genau hier ansetzen. Wir leiten von `LispyBaseVisitor<T>` ab und überschreiben alle relevanten `visitName()`-Methoden. Für jede Regel im Parser, die für unsere abstrakte Grammatik relevant ist, überschreiben wir die passende `visit()`-Methode und konstruieren dort den entsprechenden AST-Knoten.

Der generische Parameter `T` sollte dem gewünschten Rückgabetyp der `visitName()`-Methoden entsprechen. In unserem Fall auf der Sprachstufe L-Expr wäre das ein `Expr`. In den nächsten Sprachstufen wollen wir von unserem AST-Builder aber später erneut ableiten und die neuen Regeln überschreiben und wir werden dann andere/weitere Rückgabetypen benötigen. Deshalb ist `Object` die passende Wahl (auch wenn wir dann explizit casten müssen).

##### AST-Builder: Beispiel Int-Literal und Addition

``` java
public class LispyAstBuilderLexpr extends LispyBaseVisitor<Object> {

    @Override
    public Expr visitLexpr(LexprContext ctx) { return asExpr(visit(ctx.eform())); }

    @Override
    public Expr visitIntLit(IntLitContext ctx) {
        int value = Integer.parseInt(ctx.INT().getText());
        return new IntLiteral(value);
    }

    @Override
    public Expr visitAddExpr(AddExprContext ctx) {
        List<Expr> ops = ctx.eform().stream()
                            .map(this::visit)
                            .map(this::asExpr).toList();
        return ops.stream().reduce(AddExpr::new).orElseThrow();
    }
}
```

Wir leiten von `LispyBaseVisitor` ab und setzen den generischen Typ-Parameter auf `Object`. Wie oben diskutiert, wäre für L-Expr der Typ `Expr` die bessere Wahl - aber wir wollen später von diesem AST-Builder weiter ableiten (`class LispyAstBuilderLvar extends LispyAstBuilderLexpr`) und brauchen noch weitere Rückgabetypen. Deshalb nehmen wir in Kauf, dass wir entsprechend casten müssen. Im obigen Beispiel wurde dazu eine Hilfsmethode `Expr asExpr(Object o)` definiert und eingesetzt. (**Hinweis**: Implementierung von `asExpr()` siehe Challenges.)

Für jede Regel und für jedes Label haben wir eine `visitName()`-Methode in `LispyBaseVisitor`. Wir überschreiben die für uns relevanten Methoden, um den AST zu bauen.

Zu jeder Regel und jedem Label wird ein passendes Kontextobjekt generiert, mit dem man die Bestandteile der Regel abfragen kann. Zur Regel `s : expr ;` würde also ein `SContext`-Objekt erzeugt bzw. der `visitS()`-Methode übergeben, und man könnte darauf über `expr()` den `ExprContext` abfragen. Ein `eform : '(' '+' eform eform+ ')' #addExpr ;` generiert analog zum Label `addExpr` eine `visitAddExpr()`-Methode und eine Klasse `AddExprContext`.

Wir betrachten im Folgenden exemplarisch das Behandeln der Startregel, der Addition und der Regel für Integer-Literale.

###### Start: visitLexpr

Wir hatten die Startregel `lexpr : eform EOF ;`. In der zugehörigen Methode `visitLexpr()` bekommen wir den Kontext dieser Regel `LexprContext`. Auf das Element `eform` können wir hier mit `ctx.eform()` zugreifen.

Um die rekursive Traversierung anzustoßen, rufen wir die geerbte Methode `visit()` auf dieser `eform` auf und liefern das Ergebnis als `Expr` zurück. Die geerbte Methode `visit()` erledigt den Dispatch für die Parse-Tree-Knoten und sorgt dafür, dass jeweils die richtige `visitXYZ()`-Methode aufgerufen wird.

> [!TIP]
>
> ###### Stilfrage: Kovariante Rückgabetypen
>
> Eigentlich ist wg. `LispyBaseVisitor<Object>` der Rückgabetyp aller `visitXYZ()`-Methoden ebenfalls `Object`. Wir liefern hier in der ableitenden Klasse `LispyAstBuilderLexpr` mit `Expr` einen spezialisierteren Typ (`Expr` leitet implizit von `Object` ab) zurück, und Java erlaubt uns, dies auch in der Signatur der Methode kenntlich zu machen. Das nennt man auch "**kovariante Rückgabetypen**".
>
> **Hinweis**: Wir könnten andersherum natürlich auch eine gemeinsame Oberklasse für alle (auch zukünftige) AST-Knoten definieren und diese hier statt `Object` als generischen Typparameter und damit für die Rückgabetypen nutzen. Letztlich müssten wir dann aber ebenfalls immer wieder nach dem dynamischen Typ prüfen ...

###### Blätter: Int-Literale

In `visitIntLit` bekommen wir ein `IntLitContext` für die Regel `atom : INT #intLit ;` (also für das Label).

Das einzige Kind in dieser Regel ist das Token `INT`, welches wir über `ctx.INT()` abfragen und das Lexem mit `getText()` holen. Dann müssen wir nur noch einen Java-Integer daraus machen, um ein neues `IntLiteral` für unseren AST erzeugen zu können.

Eine weitere Traversierung ist hier nicht notwendig, die Int-Literale bilden die Blätter im Parse-Tree.

###### Zwischenknoten: Addition

Für die Addition überschreiben wir die Methode `visitAddExpr`. Die Regel war `eform : '(' '+' eform eform+ ')' #addExpr ;`, weshalb im `AddExprContext` die Zugriffsmethode `eform()` vorhanden ist - allerdings haben wir mehrere `eform`-Kinder in dieser Regel, entsprechend liefert `eform()` eine `List<EformContext>`.

Was müssen wir nun tun? Wir wollen für immer zwei Summanden ein neues `AddExpr` als AST-Knoten erzeugen (d.h. von links klammern). Entsprechend machen wir eine Schleife über alle `eform`-Kinder der Regel/des Parse-Tree-Knotens, stoßen für diese jeweils die rekursive Verarbeitung mit `visit()` an und bekommen so für jedes Kind einen AST, der in der Ergebnisliste `List<Expr>` gesammelt wird. In einem zweiten Schritt iterieren wir über diese Liste und erzeugen von links her immer aus dem letzten `AddExpr` und dem aktuellen Eintrag ein neues `AddExpr` (dabei ruft `AddExpr::new` den Konstruktor `AddExpr(Expr left, Expr right)` auf) - dies entspricht in der funktionalen Programmierung einer `reduce`-Operation. Im ersten Schritt haben wir noch kein voriges `AddExpr` und würden entsprechend die ersten beiden Listeneinträge in ein `AddExpr` verpacken. Falls es keine Kinder gegeben haben sollte, würden wir hier eine Exception auslösen.

> [!CAUTION]
>
> ###### `visit()` vs. `visitChildren()` vs. `visitXYZ()`
>
> Innerhalb unserer überschriebenen `visitXYZ()`-Methoden sollten wir für das Traversieren von Kindknoten in der Regel **immer `visit(...)` verwenden**.
>
> -   `visit(node)` ist der zentrale Einstiegspunkt des Visitor-Patterns: Es führt den dynamischen Dispatch aus und ruft je nach tatsächlichem Knotentyp automatisch die passende `visitXYZ()`-Methode für das Argument `node` auf.
> -   `visitChildren(ctx)` ist eine **fertige Default-Strategie**: Sie besucht *alle* **Kinder** des Knotens nacheinander und kombiniert deren Rückgabewerte (in der Standardimplementierung meist: "nimm das letzte Ergebnis"). Diese Methode ist dafür gedacht, in der Basisklasse als Default zu dienen - nicht als allgemeiner Ersatz für gezielte Kind-Verarbeitung in unseren eigenen `visitXYZ()`-Methoden.
> -   Ein **direkter Aufruf** von konkreten Methoden wie `visitAddExpr(ctx)` innerhalb anderer `visitXYZ()`-Methoden ist unflexibel: Er umgeht den normalen Dispatch-Mechanismus und koppelt den Code unnötig eng an konkrete Kontextklassen. Spätere Erweiterungen oder Umbenennungen der Grammatik werden so schwerer.
>
> **Faustregel**: Für rekursive Aufrufe auf Kindknoten immer **`visit(node)`** benutzen.

> [!TIP]
>
> Wer sich an das klassische Visitor-Pattern erinnert, fragt sich vermutlich, warum wir **`visit(node)`** aufrufen und nicht `node.accept(this)` ...
>
> Es stellt sich heraus, dass die von ANTLR bereitgestellte `visit()`-Methode genau das (für uns) tut!
>
> **`visit(node)`** ist also nur eine Convenience-Methode, um nicht ständig das schlechter lesbare `node.accept(this)` schreiben/lesen zu müssen.

##### ANTLR-Pipeline komplett

``` java
    var source = "(+ 1 2)";

    var input = CharStreams.fromString(source);
    var lexer = new LispyLexer(input);
    var tokens = new CommonTokenStream(lexer);

    var parser = new LispyParser(tokens);
    var tree = parser.lexpr();

    var builder = new LispyAstBuilderLexpr();
    var ast = builder.visitLexpr(tree);
```

Ab hier sind wir jetzt synchron zu unserem AST, den wir manuell über den handgeschriebenen Lexer und unseren RD-Parser erzeugt haben! D.h. wir können uns spontan aussuchen, welche dieser beiden Varianten wir nutzen möchten ...

Für die Exploration von Sprachen und schrittweise wachsende Grammatiken ist das Arbeiten mit ANTLR sehr angenehm, weil man nur die Grammatik und den AST-Builder anpassen muss.

Sobald die Sprache allerdings fix ist, gehen viele Projekte dazu über, ihre Lexer und Parser selbst zu implementieren.

##### Default-Implementierung: Wann reichen die Default-`visitXYZ()`-Methoden?

Default in `LispyBaseVisitor<T>`:

``` java
T visitAddExpr(AddExprContext ctx) { return visitChildren(ctx); }
```

Wie sieht nun dieses `visitChildren()` aus?

**Hinweis**: Die nachfolgend dargestellte Skizze von `visitChildren()` ist eigener Code, der die in ANTLR enthaltene/generierte Methode `visitChildren()` in der Wirkung zusammenfassen soll. Der gezeigte Code ist stark vereinfacht, die tatsächliche ANTLR-Implementierung ist generischer und arbeitet u.a. mit `defaultResult()` und `aggregateResult()`.

``` java
public T visitChildren(RuleNode node) {
    return node.childs().stream()
            .map(c -> c.accept(this))
            .reduce((left, right) -> right).orElse(null);
}
```

Die Methode `visitChildren()` wird in der Defaultimplementierung in `LispyBaseVisitor` für alle `visitXYZ()`-Methoden aufgerufen. Sie geht über alle Kinder des Knotens (Bestandteile der Grammatik-Regel), stößt jeweils die rekursive Verarbeitung an und liefert das **letzte** Ergebnis (bzw. `null`) zurück.

Das ist einerseits sehr angenehm: Wir müssen nur noch diejenigen `visitXYZ()`-Methoden überschreiben, wo wir Dinge aktiv bearbeiten wollen. Sobald uns die rekursive Traversierung und das Ergebnis des letzten Kindes reicht, müssen wir diese `visitXYZ()`-Methode nicht überschreiben.

Andererseits ist dies auch gefährlich. Das letzte Kind kann ein Token sein. Die "Traversierung" eines Tokens liefert oft nur `null` - und das wäre dann das Gesamtergebnis für den jeweiligen Knoten.

Konsequenz:

-   **Überschreiben**, wenn:

    -   Semantik / Auswertung benötigt: Beispiel `visitAddExpr()`

        ``` java
        @Override
        public Expr visitAddExpr(AddExprContext ctx) {
            List<Expr> ops = ctx.eform().stream().map(this::visit).map(this::asExpr).toList();
            return ops.stream().reduce(AddExpr::new).orElseThrow();
        }
        ```

    -   Standardlogik falsch: `parens : '(' expr ')' ;`

        ``` java
        @Override
        public T visitParens(ParensContext ctx) {
            return visit(ctx.expr());  // ignore parenthesis
        }
        ```

-   **Defaultverhalten** reicht, wenn

    -   die Regel nur "durchgereicht" werden soll

        ``` antlr
        expr    : addExpr ;
        addExpr : multExpr (('+' | '-') multExpr)* ;
        ```

        Wenn wir hier `visitMultExpr()` und `visitAddExpr()` implementiert haben, reicht für `visitExpr()` das Defaultverhalten.

        Das gilt auch, wenn eine Regel wie `expr` einfach nur mehrere Alternativen auflistet: `expr : foo | bar | wuppie | fluppie ;` und wir im Visitor einfach nur die passende Sub-Regel besuchen wollen, ohne für `expr` noch zusätzliche Verarbeitung zu benötigen.

##### Wrap-up

-   ANTLR-Visitoren sind generisch: `<T>` $\to$ Rückgabetyp aller `visitXYZ()`
-   `BaseVisitor` implementiert `visitChildren()` als Default: Besuch aller Kinder, meist Rückgabe des letzten Kind-Ergebnisses
-   Kontextobjekte (`...Context`) kapseln Bestandteile einer Grammatikregel
-   Benannte Alternativen (`#label`) erzeugen eigene Kontextklassen bzw. Zugriffsmethoden

<!-- -->

-   Faustregel:
    -   Für **semantisch relevante** Regeln `visitXYZ()` überschreiben (Operatoren, Kontrollstrukturen, unäres Minus, ...)
    -   Für reine **Durchleitungs-/Klammer-Regeln** kann der Default genügen

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Sie finden auf der [ANTLR-Homepage](https://www.antlr.org) Links zur Dokumentation und auch zum [ANTLR-Projekt](https://github.com/antlr/antlr4) auf GitHub.
>
> Eine ältere, aber dennoch interessante Quelle vom "Kopf" hinter ANTLR (Terence Parr) ist ([Parr 2014](#ref-Parr2014)), die auch online verfügbar ist.
>
> Die [ANTLR-Dokumentation](https://github.com/antlr/antlr4/blob/4.6/doc/index.md) und die [ANTLR-FAQ](https://github.com/antlr/antlr4/blob/master/doc/faq/index.md) bieten ebenfalls interessante Einstiegspunkte zur Vertiefung für Fortgeschrittene.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen Parse-Tree und AST in eigenen Worten erklären.
> -   k2: Ich kann erläutern, wie ANTLR-Kontextobjekte (`...Context`) aus Parser-Regeln entstehen und wie ich damit auf Regelbestandteile zugreife.
> -   k2: Ich kann erklären, wie der generische Rückgabetyp `<T>` der ANTLR-Visitoren die Signatur der `visitXYZ()`-Methoden bestimmt.
> -   k3: Ich kann für eine gegebene ANTLR-Grammatik geeignete benannte Alternativen und Regel-Elemente definieren, um den späteren Visitor-Code zu vereinfachen.
> -   k3: Ich kann einen AST-Builder als ANTLR-Visitor implementieren, der aus einem Parse-Tree einen typisierten AST erzeugt.
> -   k3: Ich kann entscheiden, für welche Regeln die Default-Implementierung `visitChildren()` ausreicht und für welche Regeln ich `visitXYZ()` überschreiben muss, und dies am Beispiel begründen.
> -   k4: Ich kann eine gegebene Visitor-Implementierung kritisch analysieren und Verbesserungsvorschläge bezüglich Struktur, Wiederverwendung und Typisierung machen.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Casten im AST-Builder**
>
> Im Beispiel in der Vorlesung wurde die Hilfsmethode `Expr asExpr(Object o)` definiert, um nicht manuell casten zu müssen. Wie sieht die passende Implementierung in Java dazu aus?
>
> **Kontextobjekte und benannte Alternativen nutzen**
>
> Betrachten Sie die beiden Varianten der Grammatik für `eform`:
>
> -   Variante A:
>
>     ``` antlr
>     eform
>       : '(' '+' eform eform+ ')'
>       | '(' '*' eform eform+ ')'
>       | INT
>       ;
>     ```
>
> -   Variante B:
>
>     ``` antlr
>     eform
>       : '(' '+' eform eform+ ')'  #addExpr
>       | '(' '*' eform eform+ ')'  #mulExpr
>       | INT                       #intLit
>       ;
>     ```
>
> 1.  Überlegen Sie, welche Kontextklassen und `visitXYZ()`-Methoden ANTLR bei Variante A bzw. B generiert (nur qualitativ, keine exakte Namensliste nötig).
> 2.  Skizzieren Sie, wie sich der AST-Builder für L-Expr in Variante A vs. Variante B unterscheidet:
>     -   Wo wird der Code einfacher / übersichtlicher?
>     -   Wo müssten Sie in Variante A zusätzliche `instanceof`-Checks oder `if`/`switch`-Logik einbauen?
> 3.  Formulieren Sie eine kurze "Daumenregel", wann sich benannte Alternativen in einer Grammatik lohnen.
>
> **Wann reicht `visitChildren()`?**
>
> Gegeben sei der folgende Ausschnitt einer (vereinfachten) Grammatik für arithmetische Ausdrücke:
>
> ``` antlr
> expr     : addExpr ;
> addExpr  : multExpr (('+' | '-') multExpr)* ;
> multExpr : atom (('*' | '/') atom)* ;
> atom     : INT                                   #int
>          | '(' expr ')'                          #parens
>          ;
> ```
>
> 1.  Markieren Sie für jede Regel (`expr`, `addExpr`, `multExpr`, `atom`, `parens`), ob die Default-Implementierung `visitChildren()` für einen AST-Builder ausreicht oder ob Sie `visitXYZ()` überschreiben würden.
> 2.  Begründen Sie Ihre Entscheidungen jeweils in ein bis zwei Sätzen.
> 3.  Diskutieren Sie in der Gruppe, welche typischen Fehler entstehen, wenn man sich zu sehr auf `visitChildren()` verlässt.
>
> **Rückgabetyp wählen: `Expr` vs. `Object`**
>
> Sie implementieren einen AST-Builder für L-Expr als ANTLR-Visitor:
>
> ``` java
> public class LispyAstBuilderLexpr extends LispyBaseVisitor<Object> {
>     // ...
> }
> ```
>
> 1.  Diskutieren Sie in der Gruppe die Vor- und Nachteile der Wahl von `Object` als generischem Visitor-Typ gegenüber einem spezifischen Typ wie `Expr`.
> 2.  Überlegen Sie, wie sich Ihre Entscheidung auf folgende Szenarien auswirkt:
>     -   Sie wollen in der nächsten Sprachstufe L-Var neue AST-Knotentypen einführen und den Builder vererben.
>     -   Sie möchten zusätzlich zu Ausdrücken auch ganze Programme oder Funktionsdeklarationen als AST-Knoten zurückgeben.
>
> **Lexer und Parser mit ANTLR**
>
> Betrachten Sie den folgenden Programmschnipsel:
>
>     result99 = acc_2*ACC_2 + spillover7 + bonus_1*3 + inc_0;
>     calc_42 = __9 * zZ_1 + 5 + FooBar_42 * bar_7 + q0;
>     _ExprLine + A_1 * bB_2 + cc3 * 7 +      11;
>
> Erstellen Sie für diese fiktive Sprache einen Lexer+Parser mit ANTLR. Implementieren Sie mit Hilfe des Parse-Trees und der Visitoren einen einfachen Pretty-Printer.
>
> </details>

<a id="id-087c4c3ae00f192d7609dfe6432bd8d23512b621"></a>

### Sprache L-Var: Variablen, Statments, nested Scopes

##### Inhalt

-   konkrete Syntax (Grammatik), abstrakte Syntax (AST)
-   Nested Scopes, Resolving
-   ResolverLVar, InterpreterLVar

<a id="id-8007b683876fb3de06cd40faef7a5473c054bd93"></a>

#### L-Var: Überblick, Syntax und AST

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> In L-Var erweitern wir Lispy um Variablen und führen damit erstmals **Zustand** in unsere Programme ein.
>
> Neben den bereits aus L-Int und L-Expr bekannten **Ausdrücken** (*Expressions*), die einen Wert liefern, führen wir nun **Anweisungen** (*Statements*) ein, die typischerweise keinen Wert, aber einen Seiteneffekt haben.
>
> L-Var kennt Variablen und Scopes: Variablen haben einen Namen, einen Typ und einen Wert und müssen in Lispy bei der Definition mit `def` initialisiert werden. Mit `let` können wir neue lokale Variablen einführen und damit **lokale Scopes** aufspannen. Scopes bestimmen, welche Namen an welcher Programmposition sichtbar sind; äußere Variablen sind in inneren Scopes sichtbar, umgekehrt aber nicht.
>
> Die konkrete Syntax von L-Var ergänzt L-Int/L-Expr um Variablennamen, `def`-, `let`- und Block-Formen sowie einen einfachen Typ `int`. In der abstrakten Syntax unterscheiden wir jetzt zwischen `Expr` und `Stmt` und führen neue AST-Knoten wie `VarExpr`, `ExprStmt`, `VarDecl` und `BlockStmt` ein. Unsere ANTLR-Grammatik für Lispy wird modular erweitert, ohne die bisherigen Regeln zu zerstören, sodass alte Tools (z.B. der AST-Builder für L-Expr) weiter funktionieren. Ein spezialisierter AST-Builder für L-Var (`LispyAstBuilderLvar`) leitet vom L-Expr-Builder ab und erzeugt aus den neuen Parse-Bäumen die erweiterten AST-Klassen. Diese AST-Struktur bildet die Grundlage, um in den nächsten Schritten Namensauflösung mit Scopes und einen Interpreter mit Environments und Statements zu implementieren.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/1zlA1D3KH9U)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-var-berblick-syntax-und-ast/1df2a787768cc9923eaf878886334369)\]
>
> </details>

##### Erinnerung L-Int / L-Expr: Nur Ausdrücke

``` clojure
(+ 1 (* 2 3))
(/ (- 10 4) 2)
```

Bisher hatten wir in L-Int und darauf aufbauend in L-Expr nur Integerwerte und arithmetische Operationen betrachtet. Wir können damit prima Taschenrechner spielen, aber für ernsthafte Programme fehlen uns noch Variablen und Blöcke (L-Var), Kontrollstrukturen (L-If) und Funktionen (L-Fun) ...

##### L-Var: Variablen definieren

``` clojure
(def x : int 10)
(+ x 5)

(def y : int)  ;; Defaultwert!
```

Variablen haben einen **Namen**, einen **Typ** und einen **Wert**. Variablen sind nach ihrer Definition über ihren Namen zugreifbar (sofern "sichtbar", vgl. Scope-Diskussion weiter unten). In Lispy *können* Variablen bereits bei der **Definition initialisiert** werden.

Die `def`-Form definiert Variablen in Lispy.

Variablen führen **Zustand** im Programm ein. In L-Int und L-Expr waren wir zustandslos, wir mussten uns nichts merken und einfach nur den aktuellen arithmetischen Ausdruck auswerten. Mit Variablen haben wir Zustand: Wir definieren die Variable an einer (beliebigen) Stelle im Programm, und können später (unter bestimmten Bedingungen - "Sichtbarkeit", "Scopes") wieder darauf zugreifen.

Zur Laufzeit müssen Variablen deshalb geeignet im Speicher abgelegt werden. Der Name der Variablen ist für den Compiler eine Art "Adresse" für den Zugriff auf den korrekten Speicherort. Wir werden darüber im Interpreter noch einmal sprechen und "Environments" anlegen.

Im Beispiel definieren wir in unserem Lispy-Dialekt L-Var eine Variable `x` vom Typ `int` und initialisieren sie mit dem Wert `5`. Dabei bedeutet der Typ `int` in L-Var offensichtlich Integerwerte. Wenn wir später auf diese Variable lesend zugreifen, können wir diesen Wert abrufen. Die Variable `y` wird nicht explizit initialisiert und bekommt zur Laufzeit (im Interpreter) einen **Defaultwert** passend zu ihrem Typ.

> [!TIP]
>
> ###### Exkurs: Statische vs. dynamische Typisierung
>
> Nicht in allen Sprachen ist der Typ direkt in der konkreten Syntax sichtbar.
>
> In vielen **statisch typisierten** Sprachen muss man ihn explizit angeben, etwa in Java. Es gibt aber auch statisch typisierte Sprachen, die sehr elegante Programme erlauben fast ohne explizite Typangaben, beispielsweise Haskell. Dies funktioniert dort über mächtige Typ-Inferenz-Systeme. (Wir werden uns später im Semester die Typ-Prüfung (*type checking*) ansehen, quasi der kleine Bruder oder die einfache Vorstufe für echte Typ-Inferenz (*type inference*).) "Statisch typisiert" bedeutet dabei, dass der Typ eines Names im Laufe des Programms fest ist.
>
> In **dynamisch typisierten** Sprachen kann der Typ eines Bezeichners im Laufe des Programms wechseln (deshalb "dynamisch"). Hier sieht man den Typ in der konkreten Syntax in der Regel nicht, vgl. Python oder Ruby oder PHP.
>
> Unser Lispy in der Vorlesung ist wie das (Mini-) C++ in der Übung statisch typisiert.

> [!IMPORTANT]
>
> ###### Exkurs: Variablendefinition als Statement
>
> Bisher hatten wir nur **Ausdrücke** (*expressions*) betrachtet. Alles in L-Int und L-Expr ergab einen Wert, d.h. alle Programme in L-Int und L-Expr wurden durch Ausdrücke gebildet.
>
> **Welchen Wert hat eine Variablendefinition?**
>
> In Lispy wie in vielen anderen Sprachen ergibt die Variablendefinition bei der Auswertung keinen Wert. Zudem verändert sie den Zustand des Programms, weshalb man eine Variablendefinition auch **Anweisung** (*statement*) nennt.
>
> Wir führen also in L-Var nun Statements zu den Expressions von L-Int und L-Expr hinzu.

##### L-Var: KEINE Zuweisung an Variablen

In Lispy (im Gegensatz zu C++) können Variablen **NICHT** verändert werden.

> [!TIP]
>
> ###### Exkurs: Mutable vs. immutable Bezeichner
>
> Nicht in allen Sprachen ist der Wert und damit der Zustand von Variablen veränderbar.
>
> Viele Sprachen arbeiten mit **veränderbaren Variablen**, auch *mutable variables* genannt. Java, Python und viele andere fallen in diese Kategorie. Das Arbeiten mit einem veränderlichen Zustand fühlt sich oft angenehm an, kann aber bei komplexeren Programmen schnell zu Problemen führen. Insbesondere bei paralleler Programmierung läuft man sehr schnell in komplexe Synchronisationsaufgaben.
>
> In der **funktionalen Programmierung** arbeitet man häufig mit *immutable state*. Variablen können in Haskell (wie auch in der Mathematik) nicht mehr verändert werden, wenn sie einmal gesetzt wurden. Dies erlaubt klare und elegante Formulierungen, die an mathematische Notation erinnern können.
>
> In C++ führt die dynamische Speicherverwaltung in Kombination mit veränderlichen Variablen schnell zu interessanten Problemen. Moderne Sprachen wie Rust versuchen dies zu lösen, indem sie per Default Variablen als *immutable* betrachten (wenn man veränderliche Variablen möchte, muss man dies explizit deklarieren). Zusätzlich gibt es komplexe Modelle, um die Ownership einer Variablen exakt zu bestimmen (*borrow checker*).
>
> **In unserem (Mini-) C++ in der Übung werden wir Pointer und dynamische Speicherverwaltung nicht betrachten.**

> [!IMPORTANT]
>
> ###### Exkurs: Zuweisungen als Expression
>
> Es gibt Sprachen wie C oder C++, wo eine Zuweisung als Expression behandelt wird. Damit erschließt sich eine komplett neue und faszinierende Welt von potentiellen Fehlern:
>
> ``` c
> int i;
> if (i=0) {...}
> ```
>
> wäre ein gültiges Programm in C/C++! Beim Auswerten der Bedingung im `if` wird eine Zuweisung durchgeführt, das Ergebnis in C/C++ ist der zugewiesene Wert. Da in C/C++ zudem Integer im booleschen Kontext ausgewertet werden dürfen (`0` wirkt wie `false`), würde der Bedingungsteil dieses `if` nie ausgeführt und `i` zudem auf `0` gesetzt. ... Fehler dieser Art findet man in der Regel nur sehr schlecht!
>
> **Wir werden in unserem Mini-C++ davon abweichen: Wir werden (a) Zuweisungen erlauben, und (b) Zuweisungen abweichend von C++ als Statements behandeln.**

##### L-Var: "let" mit Scopes

``` clojure
(def x : int 1)
(let ((a : int 2)
      (b : int 3))
  (+ a b)
  (+ x b))
```

    +----------------------+
    |     GLOBAL SCOPE     |
    +----------------------+
    | symbols = [x : int]  |
    +----------------------+
               ^
               |
               |
    +----------------------+
    |     LOCAL SCOPE      |
    +----------------------+
    | symbols = [a : int,  |
    |            b : int]  |
    +----------------------+

Die `let`-Form führt neue **lokale Variablen** ein und spannt gleichzeitig einen neuen **Block (Scope)** auf. Scopes sind Sichtbarkeitsbereiche für Bezeichner.

Die Namen im **lokalen Scope** sind vom umgebenden (hier globalen) Scope aus nicht sichtbar. Andersherum sind die Namen aus dem umgebenden Scope im lokalen Scope sichtbar (rekursiv bis hoch zum globalen Scope).

> [!IMPORTANT]
>
> ###### Exkurs: Scopes und Name Spaces
>
> **Def.:** Unter dem *Gültigkeitsbereich* (Sichtbarkeitsbereich, Scope) eines Bezeichners versteht man den Programmabschnitt, in dem der Bezeichner sichtbar und nutzbar ist. Das ist oft der kleinste umgebende Block, außer darin enthaltene Scopes, die ein eigenes Element dieses Namens benutzen.
>
> Scopes sind fast immer hierarchisch angeordnet.
>
> **Def.:** Unter einem *Namensraum* (name space) versteht man die Menge der zu einem Zeitpunkt sichtbaren Bezeichner.
>
> Es gibt Sprachen, in denen man eigene Namensräume explizit definieren kann (z.B. C++).
>
> Vorsicht: Diese Begriffe werden nicht immer gleich definiert und auch gerne verwechselt.

Im obigen Beispiel ist `x` eine **globale** Variable, die im gesamten Programm sichtbar ist. Dagegen sind `a` und `b` **lokale** Variablen, deren Gültigkeitsbereich sich auf den Körper der `let`-Form beschränkt. D.h. im Inneren der `let`-Form ist `(+ a b)` erlaubt - außerhalb nicht, weil dort `a` und `b` nicht existieren. `x` ist dagegen auch in dem durch die `let`-Form aufgespannten Scope sichtbar: Wir finden `x` nicht direkt im **lokalen Scope** der `let`-Form, aber im umgebenden Scope (hier der **globale Scope**).

In Java würde das Snippet ungefähr so aussehen:

``` java
int x = 1;
{
    int a = 2;
    int b = 3;
    a + b;
    x + b;
}
```

Auf diesem Wege könnte man auch **Shadowing** erzeugen: Man könnte im globalen Scope eine Variable `x` definieren, und dann im lokalen Scope erneut eine Variable `x` anlegen. Wenn man im lokalen Scope ist, verdeckt diese lokale Variable `x` die globale Variable `x`:

``` clojure
(def x : int 1)
(let ((x : int 2))
  (let ((x : int 3))
    (+ x 2)))
```

Hier sollte das globale `x` in der Addition im innersten Block nicht genutzt werden, d.h. Ergebnis sollte nicht vom globalen `x` abhängen. Im ersten `let`-Block wird ein lokales `x` eingeführt und mit `2` initialisiert, und dann wird im zweiten `let`-Block noch einmal eine neue (überdeckende) lokale Variable `x` mit dem Wert `3` eingeführt. Für das Ergebnis sollte diese letzte (innere) Definition genutzt werden, da die Addition in diesem Scope stattfindet.

Scopes können nahezu beliebig ineinander verschachtelt werden.

##### L-Var: Konkrete Grammatik

Wir bauen auf L-Int und L-Expr auf und ergänzen L-Var. Im Stil von ([Siek 2023](#ref-Siek2023python)) sind über den Trennern `---` die bisherigen Regeln für die konkrete Syntax (L-Int, L-Expr) angegeben. Danach folgen die neuen Regeln für L-Var:

``` ebnf
eform  ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT    ::= [0-9]+
---
eform  ::= '(' '*' eform eform+ ')' | '(' '/' eform eform+ ')' | '(' '-' eform ')'
---

eform  ::= ID
sform  ::= eform
         | '(' 'def' ID ':' type eform? ')'
         | '(' 'let' '(' ltBdg* ')' sform+ ')'
ltBdg  ::= '(' ID ':' type eform? ')
type   ::= 'int'
ID     ::= [a-zA-Z][a-zA-Z_0-9]*

lvar   ::= sform* EOF
```

Mit L-Var ergänzen wir eine neue Expression in der `eform`: lesender Zugriff auf eine Variable. D.h. ein Variablenname (hier als `ID`) stellt für sich eine Expression dar.

Zusätzlich haben wir aber nun auch Statements: Variablendefinition und `let` mit lokalen Bindungen und einem lokalen Scope.

Außerdem taucht zum ersten Mal ein expliziter Typ auf: Integerwerte werden mit dem Typnamen `int` bezeichnet.

Unser Programm besteht ab jetzt aus einer Menge von Statements, d.h. wir betrachten Listen von `sform`, also *Sequenzen von Statements*. Expressions (`eform`) sind i.d.R. **Teile** von Statements (`sform`).

Diese Definition wird uns zur Laufzeit im Interpreter noch etwas Kopfzerbrechen bereiten: Was genau liefert ein Programm zurück?

##### L-Var: Abstrakte Syntax (AST)

Im Stil von ([Siek 2023](#ref-Siek2023python)) sind über den Trennern `---` die bisherigen Regeln für die abstrakte Syntax (L-Int, L-Expr) angegeben. Danach folgen die neuen Regeln für L-Var:

``` ebnf
Expr = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---

Expr = VarExpr(String)
Stmt = ExprStmt(Expr)
     | VarDecl(String, Type, Expr?)
     | BlockStmt([Stmt])
Type = IntType

Lvar = [Stmt]
```

Die Expressions bekommen eine neue `VarExpr` für den lesenden Zugriff auf Variablennamen.

Die Statements sind komplett neu und modellieren die Variablendeklaration und das `BlockStmt` für die `let`-Form mit Scopes sowie der "Cast" einer Expression in ein Statement.

Das lässt sich wie bereits bei L-Int und L-Expr in die entsprechenden AST-Klassen übersetzen:

``` java
public interface Expr {}
public interface Stmt {}
```

Wir haben einen neuen Obertyp `Stmt` zur Repräsentation von Statements: `interface Stmt`.

Die bisherigen Klassen aus L-Int und L-Expr gelten weiterhin:

``` java
public record IntLiteral(int value) implements Expr {}
public record AddExpr(Expr left, Expr right) implements Expr {}
public record SubExpr(Expr left, Expr right) implements Expr {}

public record MulExpr(Expr left, Expr right) implements Expr {}
public record DivExpr(Expr left, Expr right) implements Expr {}
```

Dazu kommen nun die neuen Klassen für L-Var:

``` java
public record VarExpr(String name) implements Expr {}

public record VarDecl(String name, Type type, Optional<Expr> init) implements Stmt {}
public record ExprStmt(Expr expr) implements Stmt {}
public record BlockStmt(List<Stmt> stmts) implements Stmt {}
```

Zur Repräsentation der Typen brauchen wir noch ein Interface `Type` und ein initiales Enum `BuiltinType` o.ä. zur Repräsentation der eingebauten Typen, etwa so:

``` java
public interface Type { String name(); }
enum BuiltinType implements Type { INT }
```

Damit lassen sich dann die neuen Features aus L-Var im AST modellieren:

-   `VarExpr` - Lesen einer Variable
-   `VarDecl` - Einführung/Binden einer Variable
-   `BlockStmt` - Scope für mehrere Statements (aus der `let`-mit-Scopes-Form)

> [!TIP]
>
> ###### Exkurs: Definitionen und Deklarationen von Bezeichnern
>
> In der Literatur wird teilweise zwischen **Deklaration** und **Definition** unterschieden.
>
> **Def.:** Die **Definition** eines (bisher nicht existenten) Bezeichners in einem Programm generiert einen neuen Bezeichner und legt für ihn seinem Typ entsprechend Speicherplatz an.
>
> **Def.:** Unter der **Deklaration** eines (bereits existierenden) Bezeichners verstehen wir seine Bekanntmachung, damit er benutzt werden kann. Er ist oft in einem anderen Scope definiert und bekommt dort Speicherplatz zugeteilt.
>
> Insbesondere werden Typen *deklariert*. Hier gibt es in der Regel gar keine Speicherplatzzuweisung.
>
> Ein Bezeichner kann in C/C++ beliebig oft deklariert werden, während er in einem Programm nur einmal definiert werden kann. Oft wird bei der Deklarationen eines Elements sein Namensraum mit angegeben. Wir werden in unserem Mini-C++ zur Vereinfachung diese Feinheit nicht ausnutzen.
>
> **Vorsicht**: Die Begriffe werden oft auch anders verwendet, beispielsweise findet sich in der Java-Literatur der Begriff *Deklaration* anstelle von *Definition*.
>
> **Wir folgen in Lispy diesem unscharfen Sprachgebrauch: `def` in der konkreten Syntax kommt von "Definieren einer Variablen", in der abstrakten Syntax nutzen wir dafür dann aber `VarDecl` von "Deklarieren einer Variablen".**

##### Implementierungsdetails: ANTLR-Grammatik L-Var

Konkrete ANTLR-Grammatik (Ausschnitte):

``` antlr
grammar Lispy;

lvar        : sform* EOF ;
lexpr       : eform EOF ;

sform       : exprStmt | varDecl | letStmt ;
eform       : ...

exprStmt    : eform ;
varDecl     : '(' 'def' ID ':' type eform? ')' ;
letStmt     : ...
...

type        : 'int' ;
...
```

Hier ist ein Teil der ANTLR-Grammatik für L-Var, resultierend aus der konkreten Grammatik, gezeigt.

Wir verwenden für L-Var die bereits für L-Expr erstellte Grammatik `Lispy.g4` weiter und ergänzen nur die neuen Regeln.

Per Konvention ist die erste Regel die Startregel, hier wäre das `lvar : sform* EOF ;`. Aber man kann auf dem von ANTLR generierten Parser auch andere Regeln aufrufen. Deshalb bleibt die alte Startregel aus L-Expr `lexpr : eform EOF ;` mit drin, wodurch unser Tooling auf L-Expr-Ebene weiterhin funktioniert (insbesondere der AST-Builder).

Wie in der konkreten Grammatik bereits angemerkt, besteht ein L-Var-Programm aus einer Liste von `sform`-Forms, also einer Sequenz von Statements. Die `eform`-Formen sind Teil von `sform`-Formen, insbesondere gibt es in Lispy die Regel `exprStmt : eform ;` - eine Expression kann überall verwendet werden, wo ein Statement erwartet wird. Dies ist nicht in allen Sprachen so, insbesondere ist in C++ eine Expression erst dann ein Statement, wenn sie von einem Semikolon abgeschlossen wird.

Ansonsten werden wie gewohnt die Regeln aus der konkreten Syntax in die ANTLR-Grammatik übersetzt. Dabei ist es hilfreich, für die Regeln und die Labels auf "sprechende" Namen zu achten. Dies unterstützt die Lesbarkeit der Grammatik, und da zu jeder Regel und jedem Label eine `visitXYZ()`-Methode generiert wird, erleichtert uns das auch das Zurechtfinden im AST-Builder.

##### Implementierungsdetails: AST-Builder L-Var

Wir hatten für `Lispy.g4` auf dem L-Expr-Level bereits einen Visitor zum Bauen des AST aus dem ANTLR-Parse-Tree definiert: `class LispyAstBuilderLexpr extends LispyBaseVisitor<Object>`.

Wir ergänzen diese Grammatik nun mit einer neuen Startregel und den für Lispy L-Var notwendigen neuen Regeln für die konkrete Syntax. Damit funktioniert der `LispyAstBuilderLexpr` immer noch (so lange wir nicht benutzte Regeln umbenennen oder relevante Elemente in den L-Expr-Regeln ändern o.ä.).

In L-Var generiert ANTLR nun für die neuen Regeln und Labels entsprechende zusätzliche `visitXYZ()`-Methoden und bietet in `LispyBaseVisitor` die Defaultimplementierung an. Das nutzen wir aus und leiten den Visitor für L-Var einfach vom Visitor für L-Expr ab und ergänzen die notwendigen Implementierungen beispielsweise für `exprStmt`, `varDecl`, `letStmt`:

``` java
public class LispyAstBuilderLvar extends LispyAstBuilderLexpr {
    @Override
    public List<Stmt> visitLvar(LvarContext ctx) {
        return ctx.sform().stream().map(this::visit).map(this::asStmt).toList();
    }
    @Override
    public Expr visitVarExpr(VarExprContext ctx) {
        return new VarExpr(ctx.ID().getText());
    }
    @Override
    public Stmt visitExprStmt(ExprStmtContext ctx) {
        Expr expr = asExpr(visit(ctx.eform()));
        return new ExprStmt(expr);
    }
    @Override
    public Type visitType(TypeContext ctx) {
        if (ctx.getText().equals("int")) return BuiltinType.INT;
        throw new RuntimeException("'int' type expected");
    }
...
}
```

Die Hilfsmethode `Stmt asStmt(Object o)` (nicht gezeigt) ist analog zur Hilfsmethode `Expr asExpr(Object o)` in L-Expr aufgebaut. Sie prüft, ob das übergebene Objekt ein `Stmt` ist und casted es dann zu diesem Typ um. Anderenfalls wird eine Exception geworfen.

##### Wrap-up

-   L-Var: Variablen, Scopes und **Zustand**
    -   **Expressions** (liefern Wert)
    -   **Statements** (ändern Zustand, liefern keinen Wert)

<!-- -->

-   Scopes bestimmen die **Sichtbarkeit** von Variablen
    -   innere Scopes sehen äußere Variablen, umgekehrt nicht

<!-- -->

-   Sprachfeatures in L-Var:
    -   `def`: definiert neue Variablen mit Typ und Initialwert
    -   `let`: neue **lokale Variablen** mit eigenem lokalem Scope

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> In ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 8 "Statements and State" nachlesen. Auch die Darstellung im ([Siek 2023](#ref-Siek2023python)) in Kapitel 2 "Integers and Variables" ist sehr hilfreich.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k1: Ich kann die Begriffe *Expression*, *Statement*, *Scope* und *Variable* definieren.
> -   k2: Ich kann erläutern, wie Scopes die Sichtbarkeit von Variablen beeinflussen und wie globale und lokale Variablen sich unterscheiden.
> -   k3: Ich kann Lispy-L-Var-Programme in *konkrete* und *abstrakte* Syntax (AST-Bäume mit `Expr`- und `Stmt`-Knoten) übersetzen.
> -   k3: Ich kann eine bestehende ANTLR-Grammatik (L-Expr) um Variablen, Statements und Scopes zu L-Var erweitern und den AST-Builder entsprechend anpassen.
> -   k4: Ich kann für ein gegebenes L-Var-Programm den Scope-Baum bestimmen und jede Variablenreferenz (`VarExpr`) der zugehörigen Deklaration (`VarDecl`) zuordnen.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Statements vs. Expressions**
>
> 1.  Geben Sie für den folgenden Lispy-Code in **L-Var**-Syntax eine AST-Struktur an:
>
>     ``` clojure
>     (def x : int 10)
>     (let ((y : int 1)
>           (z : int 2))
>       (+ x y)
>       (+ y z))
>     ```
>
>     -   Welche `Stmt`-Knoten entstehen?
>     -   Welche `Expr`-Knoten entstehen?
>
> 2.  Zeichnen Sie den **Scope-Baum**:
>
>     -   Welcher Scope enthält welche Variablen?
>     -   Welche Referenz (`VarExpr`) bezieht sich auf welche Deklaration (`VarDecl`)?
>
> **Konkrete vs. abstrakte Syntax für `let`-mit-Scope**
>
> Gegeben ist folgender Lispy-L-Var-Code:
>
> ``` clojure
> (def x : int 1)
> (def y : int 2)
> (let ((x : int 3)
>       (z : int 4))
>   (+ x y)
>   (+ x z))
> (+ x y)
> ```
>
> 1.  Schreiben Sie die konkrete Grammatikableitung (Parse-Tree) für die `let`-Form auf.
> 2.  Geben Sie den zugehörigen abstrakten Syntaxbaum (AST) für das `let`-Statement an:
>     -   Welche `Stmt`-Knoten entstehen?
>     -   Welche `Expr`-Knoten entstehen?
>     -   Markieren Sie im AST, welche `VarExpr`-Knoten sich auf das innere `x` und welche sich auf das äußere `y` beziehen.
> 3.  Wo wäre Shadowing möglich, und warum ist das im AST allein noch nicht aufgelöst?
>
> **Statements aus Expressions bauen**
>
> Betrachten Sie die folgenden Lispy-Fragmente (L-Var):
>
> ``` clojure
> (+ 1 2)
> (def a : int (+ 1 2))
> (let (+ a 1))
> (let ((b : int 10))
>   (+ b 1)
>   (+ b (+ b 2)))
> ```
>
> 1.  Ordnen Sie jede Zeile bzw. jeden Block ein als:
>     -   reine Expression,
>     -   Statement,
>     -   Block mit mehreren Statements.
> 2.  Bestimmen Sie für jede Zeile/jeden Block:
>     -   Welche `Stmt`-Knoten entstehen?
>     -   Welche `Expr`-Knoten entstehen?
> 3.  Diskutieren Sie kurz:
>     -   Warum ist `(+ 1 2)` in L-Var alleine als Zeile ein Statement, obwohl es syntaktisch wie eine Expression aussieht?
>     -   Welche Sprache(n), die Sie kennen, erlauben ebenfalls "nackte" Expressions als Statements?
>
> </details>

<a id="id-9654002d37c46a4a096ab46b015056812e7cdfd4"></a>

#### L-Var: Scopes, Nameresolver und Symboltabellen

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> Auf die lexikalische Analyse und die Syntaxanalyse folgt die **semantische Analyse**. Nach dem Parsen steht fest, dass ein Programm *syntaktisch korrekt* ist. Nun muss geprüft werden, ob es auch *semantisch korrekt* ist. Dazu gehören insbesondere die Identifikation und Sammlung von Bezeichnern, die Zuordnung zu den richtigen **Sichtbarkeitsbereichen** (**Scopes**) und das Validieren der Nutzung dieser Bezeichner.
>
> Je nach Sprache müssen z.B. Variablen und Funktionen vor ihrer Benutzung deklariert sein; Mehrfachdefinitionen im selben Scope sind oft verboten und Funktionen dürfen nicht wie Variablen verwendet werden (und umgekehrt).
>
> Als Werkzeug verwendet man (hierarchische) Tabellen, sogenannte **Symboltabellen**, um alle Symbole und Zusatzinformationen über sie zu verwalten. Wenn die Sprache Nested Scopes kennt, spiegelt sich dies in den Symboltabellen wider: Sie sind entsprechend hierarchisch organisiert, typischerweise als verkettete Tabellenstruktur.
>
> Eine zentrale Aufgabe ist das **Binden** von Bezeichnern an den Scope, in dem sie definiert werden: `bind()`, sowie das spätere **Auflösen** von Bezeichnern aus dem aktuellen oder einem umgebenden Scope: `resolve()`.
>
> Diese **lexikalische Namensauflösung** ist die Grundlage für weitere semantische Prüfungen, Typprüfung und letztlich Interpretation oder Codegenerierung.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/q6YLEXyQA74)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-var-scopes-name-resolver-und-symboltabellen/af95127e4eac32d315b557dadfa286d5)\]
>
> </details>

##### Was passiert nach der Syntaxanalyse?

``` clojure
(def x : int 1)
(def a : int 2)
(let ((b : int 3)
      (x : int 42))
  (+ a x))
```

    [Stmt]
      |- VarDecl "x" : INT = IntLiteral(1)
      |- VarDecl "a" : INT = IntLiteral(2)
      \- BlockStmt
         |- VarDecl "b" : INT = IntLiteral(3)
         |- VarDecl "x" : INT = IntLiteral(42)
         |- ExprStmt
              \- AddExpr
                  |- VarExpr "a"
                  \- VarExpr "x"

**Welches `x` sprechen wir in `(+ a x)` an?**

Nach der Syntaxanalyse sammelt und prüft der Compiler in der **semantischen Analyse** (Phase, die sich der Syntaxanalyse oft direkt anschließt) **Informationen über Bezeichner**, z.B.

-   Welcher Bezeichner ist gemeint?
-   Welchen Typ hat ein Bezeichner?

Auf dem Weg zum Interpreter/Compiler müssen die Symbole im AST korrekt zugeordnet werden. Dies geschieht über **Symboltabellen**. Im Folgenden werden wir verschiedene Aspekte von Symboltabellen betrachten und eine mögliche Implementierung erarbeiten, bevor wir uns in einer anderen Sitzung um die Auswertung (Interpretation) des AST kümmern können.

##### Syntax und Semantik

-   **Syntaxregeln**: Formaler Aufbau eines Programms

<!-- -->

-   **Semantik**: Bedeutung eines (syntaktisch korrekten) Programms

=\> Keine Codegenerierung/Interpretation für syntaktisch/semantisch inkorrekte Programme!

Zur Erinnerung: Die **Syntaxregeln** einer Programmiersprache bestimmen den *formalen Aufbau* eines zu übersetzenden Programms. Die **Semantik** gibt die *Bedeutung* eines syntaktisch korrekten Programms an.

Lexikalische und syntaktische Analyse können formalisiert mit regulären Ausdrücken und endlichen Automaten (umgesetzt als Lexer/Scanner), sowie mit CFG und Parsern durchgeführt werden.

Die Durchführung der semantischen Analyse ist stark von den Eigenschaften der zu übersetzenden Sprache (sowie der Zielsprache) abhängig und kann hier nur beispielhaft für einige Eigenschaften betrachtet werden.

Es darf kein lauffähiges Programm erstellt werden, das nicht syntaktisch und semantisch korrekt ist. Ein lauffähiges Programm muss syntaktisch und semantisch korrekt sein!

##### Aufgaben der semantischen Analyse

-   Identifikation und Sammlung der Bezeichner
-   Zuordnung zur richtigen Ebene (Scopes)

<!-- -->

-   Validieren der Nutzung von Symbolen
    -   Vermeidung von Mehrfachdefinition
    -   Kein Zugriff auf nicht definierte Bezeichner
    -   (Lesender) Zugriff auf nicht initialisierte Bezeichner
    -   Funktionen werden nicht als Variablen genutzt
    -   ...

<!-- -->

-   Typkonsistenz (Ausdrücke, Funktionsaufrufe, ...)
-   Typinferenz

Die semantische Analyse überprüft die Gültigkeit eines syntaktisch korrekten Programms bzgl. statischer semantischer Eigenschaften und liefert die Grundlage für die (Zwischen-) Codeerzeugung und -optimierung. Insbesondere wird hier die **Typkonsistenz** (in Ausdrücken, von Parametern, ...) überprüft, und implizite Typumwandlungen werden vorgenommen. Oft müssen Typen automatisch bestimmt werden (z.B. bei Polymorphie, **Typinferenz**). Damit Typen bestimmt oder angepasst werden können, müssen Bezeichner zunächst identifiziert werden, d.h. bei namensgleichen Bezeichnern der richtige Bezug bestimmt werden.

=\> Ein wichtiges Hilfsmittel dazu sind **Symboltabellen**

###### Identifizierung von Objekten

Beim Compiliervorgang müssen Namen immer wieder den dazugehörigen Definitionen zugeordnet, ihre Eigenschaften gesammelt und geprüft und darauf zugegriffen werden. Symboltabellen werden im Compiler fast überall gebraucht.

Welche Informationen zu einem Bezeichner gespeichert und ermittelt werden, ist dann abhängig von der Art des Bezeichners.

###### Validieren der Nutzung von Symbolen

Hier sind viele Möglichkeiten denkbar. Dies reicht von den unten aufgeführten Basisprüfungen bis hin zum Prüfen der Typkompatibilität bei arithmetischen Operationen. Dabei müssen für alle Ausdrücke die Ergebnistypen berechnet werden und ggf. automatische Konvertierungen vorgenommen werden, etwa bei `3+4.1` ...

-   Zugriff auf Variablen: Müssen sichtbar sein (und definiert sein)
-   Zugriff auf Funktionen: Vorwärtsreferenzen sind OK
-   Variablen werden nicht als Funktionen genutzt
-   Funktionen werden nicht als Variablen genutzt

Vorgriff auf L-Fun: Da Funktionen oft bereits vor dem Bekanntmachen der Definition aufgerufen werden dürfen, bietet sich ein **zweimaliger Durchlauf** (zwei *passes* über den AST) an: Beim ersten Traversieren des AST werden alle Definitionen in der Symboltabelle gesammelt. Beim zweiten Durchlauf werden dann die Referenzen aufgelöst.

###### Das Mittel der Wahl: Tabellen für die Symbole (= Bezeichner)

**Def.:** **Symboltabellen** sind die zentrale Datenstruktur zur Identifizierung und Verwaltung von bezeichneten Elementen.

Die Organisation der Symboltabellen ist stark anwendungsabhängig. Je nach Sprachkonzept gibt es eine oder mehrere Symboltabellen, deren Einträge vom Lexer oder Parser oder während der semantischen Analyse angelegt werden. Die jeweiligen Inhalte der Einträge kommen aus den verschiedenen Phasen der Compilierung. Symboltabellen werden oft als Hashtables oder auch als Bäume implementiert, manchmal als verkettete Listen. In seltenen Fällen kommt man auch mit einem Stack aus.

Eine Symboltabelle enthält benutzerdefinierte Bezeichner (oder Verweise in eine Hashtable mit allen vorkommenden Namen), manchmal auch die Schlüsselwörter der Programmiersprache. Die einzelnen Felder eines Eintrags variieren stark, abhängig vom Typ des Bezeichners (= Bezeichnerklasse).

Manchmal gibt es für Datentypen eine Extra-Tabelle, ebenso eine für die Werte von Konstanten.

Manchmal werden die Namen selbst in eine (Hash-) Tabelle geschrieben. Die Symboltabelle enthält dann statt der Namen Verweise in diese (Hash-) Tabelle.

##### Symbole und (nested) Scopes

``` clojure
(def x : int 1)
(def a : int 2)
(let ((b : int 3)
      (x : int 42))
  (+ a x))
```

        +-------------------------------+
        |         GLOBAL SCOPE          |
        +-------------------------------+
        | symbols = [x : int, a : int]  |
        +-------------------------------+
                        ^
                        |
        +-------------------------------+
        |          LOCAL SCOPE          |
        +-------------------------------+
        | symbols = [b : int, x : int]  |
        +-------------------------------+

**Aufgaben**:

-   `bind()`: Symbole im Scope definieren
-   `resolve()`: Symbole aus Scope oder Eltern-Scope abrufen

Scopes können ineinander verschachtelt sein. Die Spezifikation der zu übersetzenden Sprache legt fest, in welcher Reihenfolge Scopes zu durchsuchen sind, wenn auf einen Bezeichner Bezug genommen wird, der nicht im aktuellen Scope definiert ist.

Insgesamt bilden die Scopes oft eine Baumstruktur, wobei jeder Knoten einen Scope repräsentiert und seine Kinder die direkt in ihm enthaltenen Scopes sind. Dabei ist es in der Regel so, dass Scopes sich entweder vollständig überlappen oder gar nicht. Wenn ein Bezeichner nicht im aktuellen Scope vorhanden ist, muss er in der Regel entlang der Verkettung nach "oben" zum "Elternscope" gesucht werden.

Im Beispiel würden wir im innersten Scope für `(+ a x)` die Namen `x` und `a` auflösen müssen. Das `x` finden wir direkt im aktuellen (innersten) Scope, während das `a` hier nicht zu finden ist. Deshalb muss hier auf der Suche nach diesem Namen zum umschließenden Elternscope gewechselt werden und dort gesucht werden. Dies wiederholt sich bei Bedarf rekursiv bis zur Wurzel, also bis zum globalen Scope. Wenn der Bezeichner dann immer noch nicht gefunden werden kann, ist dies ein Fehler (Zugriff auf ein nicht definiertes Symbol).

Dieses Verhalten nennt man auch **lexikalische Namensauflösung**.

##### Symboltabelle für Nested Scopes

``` java
public record Scope(Scope parent, Map<String, Stmt> symbols) {

    public void bind(String name, Stmt symbol) {
        if (symbols.containsKey(name)) throw new RuntimeException("name already defined");
        symbols.put(name, symbol);
    }

    public Resolution resolve(String name) { return resolve(name, 0); }
    private Resolution resolve(String name, int depth) {
        if (symbols.containsKey(name)) return new Resolution(symbols.get(name), depth);
        if (parent != null) return parent.resolve(name, depth + 1);
        throw new RuntimeException("undefined name");
    }
}

public record Resolution(Stmt decl, int depth) {}
```

###### Implementierung mit hierarchischen (verketteten) Tabellen

Pro Scope wird eine **Symboltabelle `Scope`** angelegt, dabei enthält jede Symboltabelle zusätzlich einen Verweis auf ihre Vorgängersymboltabelle für den umgebenden Scope. Die globale Symboltabelle hat keinen Vorgänger, hier kann man `null` als `parent` nutzen.

> [!TIP]
>
> Streng genommen ist die Klasse `Scope` eine Modellierung für den Scope, und das Feld `Map<String, Stmt> symbols` ist die eigentliche Symboltabelle.
>
> "Scope" ist streng genommen ein logischer Sichtbarkeitsbereich für Namen, und eine Symboltabelle ist einem Scope zugeordnet und speichert Namen und die zugehörige Definition.
>
> Wir werden die beiden Begriffe "Scope" und "Symboltabelle" synonym verwenden, solange die Bedeutung eindeutig ist.

> [!TIP]
>
> Es gibt Modellierungen wie beispielsweise ([Parr 2010](#ref-Parr2010), p. 142), die für die zu speichernden Elemente mit einem Namen (Variablen, Funktionen, Klassen, ...) eine elaborierte Klassenstruktur vorsehen. Wir werden stattdessen ausgewählte AST-Knoten zu einem Namen speichern. Das wird später in L-Class etwas umständlicher, dafür müssen wir nicht wie bei ([Parr 2010](#ref-Parr2010)) eine ausgeprägte zusätzliche Klassenhierarchie pflegen.

> [!TIP]
>
> Die gezeigte Implementierung von `Scope` ist eine Record-Klasse in Java. Damit man beim Erzeugen eines neuen Objektes nicht immer alle Parameter mitgeben muss, empfiehlt es sich, noch zwei Hilfskonstruktoren zu definieren:
>
> ``` java
> public record Scope(Scope parent, Map<String, Stmt> symbols) {
>
>     public Scope() { this(null); }
>     public Scope(Scope enclosing) { this(enclosing, new HashMap<>()); }
>
>     // ...
> }
> ```

###### Speichern von Symbolen

**Welche AST-Knoten wollen/müssen wir speichern?**

Es geht eigentlich nur darum, für jeden **Namen** (Bezeichner) denjenigen **Scope** festzuhalten, in dem dieser **Name definiert** wird. Entsprechend wollen wir gar nicht *alle* AST-Knoten festhalten, sondern nur die Klassen im AST, die einen Namen deklarieren.

In L-Var betrifft das nur die `VarDecl`! (Später werden wir in L-Fun für Funktionsdefinitionen und in L-Class für Klassendefinitionen noch die `FunDecl` und die `ClassDecl` einführen.)

> [!TIP]
>
> In größeren Compilerprojekten würde man dies oft ein wenig typsicherer gestalten und ein Marker-Interface `Decl` einführen, mit dem die relevanten AST-Klassen zusätzlich markiert werden. Dann könnte man hingehen und nur noch diese Typen in der Symboltabelle `Scope` zulassen: `Map<String, Decl> symbols` (statt wie bei uns etwas großzügiger/unsicherer `Map<String, Stmt> symbols`).
>
> Der Vorteil ist für unseren kleinen Lispy-Interpreter aber nicht so stark, deshalb verzichten wir zugunsten der Übersicht auf dieses Marker-Interface.

###### Vorgehen bei der Namensauflösung

####### Auf- und Abbauen der Scopes

Wir legen für die Namensauflösung initial einen globalen Scope an, und starten die Traversierung des AST an dessen Wurzel. Sobald wir dabei einen neuen Scope betreten, legen wir einen neuen Kindscope an und setzen diesen Scope als den aktuellen (Arbeits-) Scope - wir haben also einen lokalen Scope betreten. Das kann in L-Var nur bei `let`-mit-Scopes passieren (also beim Betreten eines `BlockStmt`-AST-Knotens). Später werden wir noch weitere Sprachfeatures kennenlernen, die einen neuen Scope öffnen.

Beim Verlassen eines `BlockStmt`-AST-Knotens nach oben im Baum (alle Kinder des `BlockStmt`-Knotens wurden also besucht) wird der aktuelle Scope auf den Elternscope des bisherigen aktuellen Scopes zurückgesetzt - wir verlassen den lokalen Scope und befinden uns wieder im umgebenden Elternscope.

####### Binden von Namen

Wann immer beim Traversieren des AST ein `VarDecl`-Knoten besucht wird, tragen wir dessen Namen (also den Namen der Variablen) und den AST-Knoten (die Definition dieser Variablen, also ihre `VarDecl`) mit `bind()` in die aktuelle Symboltabelle (in den aktuellen Scope) ein.

> [!TIP]
>
> Ein **mehrfaches Eintragen** im selben Scope bedeutet in Lispy einen **semantischen Fehler**. Es gibt andere Sprachen, die eine wiederholte Definition im selben Scope erlauben. Beispiele: JavaScript, Python, ...

####### Auflösen von Namen

Wenn wir umgedreht einen Namen suchen, etwa beim Abarbeiten eines `VarExpr`-Knotens im AST, suchen wir diesen Namen mit `resolve()` im aktuellen Scope. Wenn wir den Namen hier finden, ist diese Variablen in diesem Scope definiert und wir können mit der Abarbeitung fortfahren. Anderenfalls versuchen wir den Namen rekursiv über die Elternscopes aufzulösen. Erst, wenn wir den Namen nicht finden können, liegt in Lispy ein Fehler vor.

> [!TIP]
>
> Es gibt Sprachen wie (klassisches) JavaScript, die Probleme beim Auflösen von Namen nicht als Fehler betrachten und dann on-the-fly diesen Namen einfach neu definieren.

> [!IMPORTANT]
>
> Wir haben die `resolve()`-Methode vorsorglich bereits mit einer Datenklasse `Resolution` für den Rückgabewert versehen: Hierin können wir die gefundene Deklaration (den AST-Knoten) und auch die Suchtiefe (also Anzahl der Schritte, die vom aktuellen Scope aus nach "oben" gegangen werden musste) gemeinsam speichern und zurückliefern. Das spart uns später im Interpreter das erneute Suchen der Namen ...

> [!IMPORTANT]
>
> ###### Lexikalische Namensauflösung
>
> Wir betrachten hier ausschließlich **lexikalische (statische) Namensauflösung**; dynamische Scopes (wie etwa in Lisp) behandeln wir nicht.
>
> Wir führen in der **Namensauflösung** keine Schleifen oder Funktionsaufrufe im verarbeiteten Programm durch - wir **prüfen lediglich für jeden Namen im AST, zu welcher Definition dieser gehört**.
>
> Es gibt **bei der Namensauflösung keine Seiteneffekte und keinen Kontrollfluss**: Wenn wir ein Statement anschauen, führen wir dieses nicht aus! Wenn wir eine Schleife im AST sehen, besuchen wir deren Körper genau einmal, um Namen darin aufzulösen - unabhängig davon, wie oft sie später zur Laufzeit ausgeführt wird. Bei einer `if`-Anweisung besuchen wir während der Namensauflösung immer beide Branches, weil wir rein strukturell prüfen, ob alle Namen auflösbar sind - unabhängig davon, ob der Branch zur Laufzeit überhaupt erreicht wird.
>
> Es lohnt sich, diesen Prozess als eigenständigen Pass über den AST durchzuführen und vor dem Interpreter laufen zu lassen. Der Interpreter muss später die Schleifen durchlaufen und die Funktionsaufrufe ausführen - und wir müssten die Namensauflösung dann in jedem einzelnen Schleifendurchlauf oder Funktionsaufruf immer wieder durchführen!

##### Nameresolver - lexikalische Auflösung von Namen

###### Aufgaben vom Nameresolver

Wir wollen mit dem `NameResolverLvar` prüfen, ob alle Namen (in L-Var nur Variablen) korrekt verwendet wurden.

Insbesondere dürfen in L-Var Variablen in einem Scope nicht mehrfach definiert werden (`VarDecl`). Eine Definition in einem lokalen Scope darf aber die Definition einer Variable in einem der Elternscopes überdecken (*shadowing*).

Beim lesenden Zugriff auf eine Variable per `VarExpr` müssen wir sicherstellen, dass diese Variable von dem aktuellen Scope aus sichtbar ist. Sie kann also entweder im selben Scope definiert sein, oder in einem der von diesem Scope aus erreichbaren Elternscopes.

Jeder Block (`BlockStmt`) öffnet einen neuen lokalen Scope, wobei der bisherige Scope der Elternscope wird. Am Ende des Blockes müssen wir unseren aktuellen Scope dann wieder zurücksetzen.

``` java
public class NameResolverLvar {
    public Scope scope = new Scope();  // current scope (initially global)
    public Map<Stmt, Scope> scopes = new IdentityHashMap<>();
    public Map<Expr, Resolution> decls = new IdentityHashMap<>();

    public void resolve(List<Stmt> stmts) {
        stmts.forEach(this::resolve);
    }

    // protected void resolve(Stmt stmt) ...
    // protected void resolve(Expr expr) ...
}
```

###### Hilfsvariablen / Felder

Der Nameresolver braucht eine Hilfsvariable `Scope scope`, um sich bei der Traversierung den aktuellen Scope zu merken. Beim Start initialisieren wir diesen einmal, d.h. initial ist `scope` der globale Scope.

Beim Auflösen von Namen berechnen wir jeweils, wo wir diesen Namen in Bezug zum aktuellen Scope gefunden haben, d.h. wir berechnen die Anzahl der Schritte vom aktuellen Scope zu den Elternscopes hoch. Eine "0" bedeutet, dass wir den Namen im aktuellen Scope gefunden haben, "1" wäre dann der direkte Elternscope, usw. Diese Information wollen wir für den Interpreter speichern. Dazu legen wir das Feld `Map<Expr, Resolution> decls` an.

> [!IMPORTANT]
>
> In der `Map<Expr, Resolution> decls` speichern wir für jeden besuchten `VarExpr`-Knoten (also für jeden Variablenzugriff) die Suchtiefe in der Scope-Hierarchie und den aufgelösten Deklarationsknoten aus dem AST. Andere `Expr`-Knoten erhalten in unserer Implementierung in L-Var keinen Eintrag (wir werden später noch weitere Einträge haben ...).
>
> Unsere Modellierung nutzt für `VarExpr` die Record-Klassen aus Java, d.h. hier wird vom Compiler/Laufzeitsystem automatisch eine `equals()`- und `hashCode()`-Implementierung bereitgestellt. Wenn wir eine einfache `HashMap` nehmen würden, würden zwei unterschiedliche `VarExpr`-Objekte mit dem selben Inhalt als gleich betrachtet und entsprechend in der Map zusammenfallen.
>
> Wir können aber im AST in unterschiedlichen Scopes Referenzen auf dieselbe Variable haben bzw. sogar mit demselben Namen auf unterschiedliche Variablen in unterschiedlichen Scopes verweisen (*shadowing*). D.h. wir haben deshalb unterschiedliche `VarExpr`-Objekte im AST, die aber über die automatische `equals()`- und `hashCode()`-Implementierung für die Record-Klassen bei gleichem Variablennamen in einer normalen `HashMap` als gleich betrachtet würden. Damit wir die konkreten `VarExpr`-Objekte in der Map unterscheiden können (wir wollen ja zu jeder konkreten Verwendung einer Variablen die entsprechend dort gültige Suchtiefe speichern), nutzen wir als Implementierung eine `IdentityHashMap`, die auf die Objekt-ID schaut.
>
> Analog gilt für `Map<Stmt, Scope> scopes`: Wir wollen wirklich pro konkretem AST-Knoten (Identität) den Scope speichern, nicht pro semantisch gleichem Statement (Wertgleichheit). Das dürfte bei Statements zwar i.d.R. zusammenfallen, sicherheitshalber nutzen wir hier aber auch eine `IdentityHashMap` ...

Wir bauen bei der Traversierung des AST die Symboltabellenstruktur auf. Jeder lokale Scope kennt seinen Elternscope, d.h. die Verzeigerung geht im Baum von unten nach oben. Sobald wir einen lokalen Scope nach oben verlassen, würden wir deshalb nicht mehr auf diesen Scope zugreifen können. Das ist im Nameresolver nicht weiter relevant, aber wir werden später noch weitere Passes über den AST aufbauen, die den Zugriff auf den korrekten Scope bzw. die in einem Scope geltende Symboltabelle benötigen. Damit wir dann die Symboltabellenstruktur nicht erneut aufbauen müssen, speichern wir für jedes Statement einfach den Scope (bzw. die Symboltabelle), die zu dem Zeitpunkt des Besuchs dieses Statements galt. Dafür nutzen wir das Feld `Map<Stmt, Scope> scopes`.

> [!TIP]
>
> Wer genau hinschaut, wundert sich über die Sichtbarkeit der Felder im `NameResolverLvar`: Diese steht auf `public`, was in der objektorientierten Programmierung unüblich ist. Der Hintergrund dafür ist, dass wir auf diese drei Felder später Zugriff brauchen - aber wir können in der Einstiegsmethode `resolve(List<Stmt> stmts)` leider nur ein Ergebnis zurückliefern und nicht alle drei ... Wir werden das Problem weiter unten über eine **Sidetable** lösen und dafür den "Kopf" der Klasse `NameResolverLvar` noch einmal anpassen.

###### Ablauf

Wir starten mit dem globalen Scope und laufen den AST in Form der als Parameter übergebenen Liste der Statements ab. Für jedes Statement müssen wir den Auflösevorgang anstoßen, d.h. für jedes `Stmt` im übergebenen AST wird `resolve(stmt)` aufgerufen.

Hier müssen wir die einzelnen Statement-Typen unterscheiden und entsprechend agieren (s.u.). Expressions tauchen nicht als eigenständiges Element in L-Var-Programmen auf, sondern nur als Teile von Statements. Beim Besuchen der Statements müssen wir entsprechend jeweils auch das Auflösen per `resolve(expr)` anstoßen (s.u.).

##### Nameresolver - Traversierung für Statements (Ausschnitt)

Der Nameresolver iteriert in der Einstiegsmethode über alle übergebenen Statements und ruft für jedes Statement `resolve(stmt)` auf.

Nun müssen wir unterscheiden, um welchen `Stmt`-Knoten im AST es sich jeweils handelt und die weitere Traversierung anstoßen. Dies könnten wir über das Visitor-Pattern machen - da wir unseren AST mit Record-Klassen modelliert haben, können wir hier auch komfortabel die Traversierung über `switch`-Expressions und Pattern Matching erledigen und gleich auch die Dekonstruktion der Felder praktisch nutzen.

Erinnerung an die abstrakte Syntax in L-Var (nur der Teile der `Stmt`-Regel gezeigt):

``` ebnf
Stmt = VarDecl(String, Type, Expr?) | BlockStmt([Stmt]) | ...
```

``` java
protected void resolve(Stmt stmt) {
    scopes.put(stmt, scope);

    switch (stmt) {
        case VarDecl(var name, var type, var init) -> {
            init.ifPresent(this::resolve);  resolve(type);
            scope.bind(name, stmt);
        }
        case BlockStmt(var s) -> {
            scope = new Scope(scope);
            s.forEach(this::resolve);
            scope = scope.parent();
        }
        default -> throw new RuntimeException("unexpected statement");
    }
}
```

**Wichtig**: In der Skizze oben ist nur ein Ausschnitt gezeigt - die Verarbeitung von `ExprStmt` bleibt als Challenge oder Hausaufgabe.

###### Variablen-Definition

Ein `VarDecl`-Statement besteht aus einem Variablennamen (Typ `String`), einem Typ in unserer Lispy-Sprache (Typ `Type`) und einer Expression für die Initialisierung (Typ `Expr`).

Wir müssen im Nameresolver prüfen, ob es diesen Typ wirklich gibt und dieser vom aktuellen Scope aus sichtbar ist, d.h. wir rufen `resolve(type)` auf.

> [!TIP]
>
> In L-Var gibt es zunächst nur den "eingebauten" Typ `int` in Lispy. Hier müssen wir nichts prüfen bei der Namensauflösung:
>
> ``` java
> protected void resolve(Type type) {} // nothing to do here
> ```
>
> Wir werden aber später kennenlernen, wie man in Lispy Klassen definiert (Sprachstufe L-Class). Diese nutzerdefinierten Klassen sind eigene Typen, die dynamisch im AST auftauchen. Dann müssen wir entsprechend prüfen, ob der Typname in der `VarDecl` tatsächlich sichtbar ist und ein Klassentyp ist - deshalb legen wir uns hier vorausschauend eine **Hook-Methode** `resolve(Type type)` an. Da wir in L-Var nichts tun müssen, bleibt diese Hook-Methode zunächst leer - später in L-Class werden wir diese geeignet überschreiben.

Die Initialisierung der Variablen ist eine Expression, d.h. dort können Verweise auf andere Variablen vorkommen. Entsprechend rufen wir hier `init.ifPresent(this::resolve)` auf - wenn es keine Initialisierung gab, ist auch nichts zu prüfen.

Danach können wir dann die neue Variable **binden**: Wir legen für den Variablennamen im aktuellen Scope eine Referenz auf den aktuellen `VarDecl`-Knoten an. Das `bind()` prüft dabei, ob es für diesen Namen noch keinen Eintrag gibt. Damit wissen wir, dass die Variable korrekt definiert wurde: Sie wurde bisher noch nicht in diesem Scope definiert, und der angegebene Typ ist sichtbar (später, in L-Class) und in der Initialisierungs-Expression sind alle Variablennamen vom aktuellen Scope aus sichtbar. Wenn wir später auf diesen Variablennamen verweisen (etwa in einer `VarExpr`), dann können wir ihn rekursiv über die Scopes hier im aktuellen Scope finden (sofern die Kette passt).

> [!IMPORTANT]
>
> Es spielt eine große Rolle, in welcher Reihenfolge man den Initialisierungsausdruck und die neue Variable bearbeitet!
>
> Was würde passieren, wenn man zuerst die Variable bindet und danach die Initialisierung auswertet? (siehe Challenge)

###### BlockStmt

Ein `BlockStmt` wurde in L-Var für ein `let`-Statement angelegt. Es öffnet einen neuen lokalen Scope, in dem die im `BlockStmt` gespeicherten Statements ausgewertet werden sollen.

Entsprechend legen wir einen neuen Scope an und nutzen als Elternscope den aktuellen Scope. Der neue Scope wird der aktuelle Scope. Dann iterieren wir über die Statements des `BlockStmt` und führen hier die Namensauflösung durch. Am Ende setzen wir den aktuellen Scope wieder auf den vorigen Scope zurück.

###### Besonderheiten

Wir haben damit alle in L-Var bekannten AST-Knoten vom Typ `Stmt` besucht (`ExprStmt` sei noch hinzugefügt). Wenn wir hier über einen anderen `Stmt`-Knoten laufen würden, wäre das ein Fehler - das wäre ein unbehandeltes Statement aus einer späteren Sprachstufe!

Der Nameresolver baut die Scope-Strukturen und damit die Symboltabellen während der AST-Traversierung auf und wieder ab. Wir werden später in L-If einen Typechecker hinzufügen, der als zweiter Pass nach dem Nameresolver noch einmal über den AST läuft und die Typen prüft. Hier brauchen wir für jedes Statement erneut den Scope bzw. die Symboltabelle, die für dieses Statement relevant ist. Damit wir die Symboltabellen dann nicht erneut aufbauen müssen, speichern wir einfach diese Information am Anfang von `resolve(stmt)` im Feld `scopes`.

##### Nameresolver - Traversierung für Expressions (Ausschnitt)

In Lispy können Expressions als Teil von Statements vorkommen. In `resolve(stmt)` haben wir beispielsweise die `VarDecl` bearbeitet und für die Initialisierungs-Expression `resolve(expr)` aufgerufen.

Erinnerung an die abstrakte Syntax in L-Var (nur ein kleiner Teil der `Expr`-Hierarchie gezeigt):

``` ebnf
Expr = IntLiteral(Int) | AddExpr(Expr, Expr) | VarExpr(String) | ...
```

``` java
protected void resolve(Expr expr) {
    switch (expr) {
        case IntLiteral _ -> {} // nothing to do

        case AddExpr(var l, var r) -> List.of(l, r).forEach(this::resolve);

        case VarExpr e -> {
            var res = scope.resolve(e.name());
            decls.put(e, res);
        }

        default -> throw new RuntimeException("unexpected expression");
    }
}
```

**Wichtig**: In der Skizze oben ist nur ein Ausschnitt gezeigt - die Verarbeitung von `SubExpr`, `MulExpr` und `DivExpr` bleiben als Challenge oder Hausaufgabe.

###### Integer-Literal

In einem `IntLiteral` speichern wir nur einen Integerwert, keine weiteren Namen. Dieser Knoten stellt ein Blatt im AST dar. Deshalb brauchen wir hier nichts tun.

###### Addition

Ein `AddExpr`-Knoten hat zwei Kinder, die wiederum Expressions sind. Für beide Kinder stoßen wir die rekursive Namensauflösung an. Mehr ist hier nicht zu tun.

###### Lesender Variablenzugriff

Eine `VarExpr` ist ein Verweis auf einen Variablennamen in einer Expression, beispielsweise `x` in `(+ x 2)`. Dies sind lesende Zugriffe, d.h. der Variablenname muss vom aktuellen Scope aus sichtbar sein.

Wir rufen entsprechend auf dem aktuellen Scope ein `resolve()` für den Namen auf. Wenn die Variable in diesem Scope oder in einem der darüber erreichbaren Elternscopes gebunden wurde, bekommen wir als Ergebnis den definierenden AST-Knoten (eine `VarDecl`) sowie die Tiefe (Anzahl der Schritte vom aktuellen Scope aus) zurück - anderenfalls wirft `Scope#resolve()` einen Fehler. Diese Informationen speichern wir für den Interpreter in unserem Feld `decls`.

###### Besonderheiten

Wie bei `resolve(stmt)` haben wir damit alle in L-Var bekannten AST-Knoten vom Typ `Expr` besucht (`SubExpr`, `MulExpr` und `DivExpr` seien noch hinzugefügt). Wenn wir hier über einen anderen `Expr`-Knoten laufen würden, wäre das ein Fehler - das wäre eine unbehandelte Expression aus einer späteren Sprachstufe!

##### Implementierungsdetail: Sammeln der Daten in einer Sidetable

Wir haben im `NameResolverLvar` einige auf `public` gestellte Felder gesehen: `Scope scope`, `Map<Stmt, Scope> scopes` und `Map<Expr, Resolution> decls`. Hier werden bei der Traversierung des AST im Nameresolver Daten gesammelt, die in späteren AST-Passes (Typechecker, Interpreter) relevant sind.

Wir werden in späteren Sprachstufen noch weitere Daten sammeln, beispielsweise Typ-Informationen oder Informationen für die statische Namensauflösung.

Im `NameResolverLvar` haben wir diese Felder selbst initialisiert. Dies ist einerseits aus SWE-Sicht ungünstig (schlechte Testbarkeit), andererseits werden wir später den Bedarf haben, "vordefinierte" Namen im globalen Scope anzulegen, bevor der Resolver oder irgendein anderer Pass die Arbeit aufnimmt.

Deshalb bietet es sich an, diese Daten in ein gemeinsames Objekt zu kapseln, die sogenannte **Sidetable**. Dieses Objekt wird extern initialisiert und an jeden Pass als Input gegeben. Die Passes können die relevanten Informationen aus dem Sidetable benutzen und ergänzen und am Ende des Durchlaufs die aktualisierte Sidetable zurückgeben.

Wir definieren als Sidetable hier die Klasse `SemaInfo`:

``` java
public class SemaInfo {
    public Scope globalScope = new Scope();
    public Map<Stmt, Scope> scopes = new IdentityHashMap<>();
    public Map<Expr, Resolution> decls = new IdentityHashMap<>();
}
```

`SemaInfo` sammelt alle derzeit relevanten Ergebnisse der semantischen Analyse. In späteren Sprachstufen werden wir noch weitere Felder hinzufügen.

Die `SemaInfo` ist eine reine "Datenklasse" - wir haben hier nur eine Aggregierung von Feldern und kein Verhalten, weshalb die Felder der Einfachheit alle `public` sind.

Damit können wir unseren `NameResolverLvar` anpassen:

``` java
public class NameResolverLvar {
    protected SemaInfo sema;
    protected Scope scope; // current scope

    public SemaInfo resolve(List<Stmt> stmts, SemaInfo semaInfo) {
        sema = semaInfo;  scope = sema.globalScope;
        stmts.forEach(this::resolve);
        return sema;
    }
    // protected void resolve(Stmt stmt) ...
    // protected void resolve(Expr expr) ...
}
```

Wir behalten das lokale Feld `scope` - das ist der aktuelle Scope beim Traversieren, das hat nichts mit dem Sidetable zu tun. Die anderen beiden Felder `scopes` und `depth` wandern in den Sidetable, den wir als neues Feld `SemaInfo sema` festhalten.

Entsprechend sind im obigen Code in den `resolve()`-Methoden noch zwei weitere Änderungen notwendig:

1.  In `resolve(Stmt stmt)` würden wir dann entsprechend `sema.scopes.put(stmt, scope);` ausführen (statt wie oben `scopes.put(stmt, scope);`).
2.  Zusätzlich müssten wir in `resolve(Expr expr)` noch `sema.decls.put(e, res);` (statt `decls.put(e, res);` in `case VarExpr e`) benutzen.

##### Wrap-Up

-   **Semantische Analyse**: Traversierung des AST (oft mehrere Passes über den AST notwendig)
    -   Identifikation und Sammlung der Bezeichner (in L-Var Variablen, später Funktionen/Klassen)
    -   Zuordnung zur richtigen Ebene (Scopes)
    -   Validieren der Nutzung von Symbolen (Mehrfachdefinition, Nutzung undefinierter Namen)
    -   Später (L-If, ...): Typkonsistenz

<!-- -->

-   **Symboltabellen**: Verwaltung von Symbolen (und Informationen über Bezeichner)
    -   Blöcke: Nested Scopes =\> hierarchische Organisation (Scopes sind zu einer Kette (bzw. einem Baum) verlinkt)
    -   **Binden** von Bezeichnern an ihren jeweiligen Scope =\> `bind()`
    -   **Abrufen** von Bezeichnern aus dem aktuellen Scope oder den Elternscopes =\> `resolve()`

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Zur Namensauflösung kann man in ([Nystrom 2021](#ref-Nystrom2021)) in Kapitel 11 "Resolving and Binding" nachlesen. Dabei behandelt Nystrom ([2021](#ref-Nystrom2021)) die Verbindung zwischen Nameresolver und Interpreter technisch anders als wir, aber das Grundprinzip der Namensauflösung ist ähnlich wie hier gezeigt.
>
> Wir haben für unsere Symboltabellen die bereits vorhandenen AST-Knoten benutzt, um die Anzahl der Klassen möglichst übersichtlich zu halten. In ([Parr 2010](#ref-Parr2010)) (Kapitel 6, 7 und 8) wird eine "ordentliche" Symbols-Klassenstruktur entwickelt und für die Namensauflösung eingesetzt. Die Grundprinzipien sind wie in diesem Skript gezeigt, aber die separate Klassenstruktur bringt gewisse Vorteile mit sich.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen Syntaxanalyse und semantischer Analyse erklären und typische Aufgaben der semantischen Analyse benennen.
> -   k2: Ich kann erklären, was Scopes und lexikalische Namensauflösung sind und wie sie das Verhalten von Programmen beeinflussen.
> -   k3: Ich kann eine Symboltabellen-Struktur für Nested Scopes in Java implementieren (inkl. `bind()` und `resolve()`) und auf einen gegebenen AST anwenden.
> -   k3: Ich kann einen einfachen Nameresolver entwerfen und implementieren, der beim Traversieren des AST Scopes anlegt, Namen bindet und Referenzen auflöst.
> -   k3: Ich kann mit Hilfe einer Sidetable (z.B. `SemaInfo`) Informationen wie Scopes und Suchtiefen zwischen verschiedenen Compiler-Pässen (Nameresolver, Interpreter) austauschen.
> -   k4: Ich kann an einem gegebenen L-Var-Programm begründen, ob die Namensauflösung korrekt ist, und Fehlerfälle (z.B. Mehrfachdefinition, Zugriff auf undefinierte Namen) analysieren.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Lexikalisches Auflösen von Namen und Shadowing**
>
> Betrachten Sie dieses L-Var-Programm:
>
> ``` clojure
> (def x : int 1)
> (def y : int 2)
> (let ((x : int 10))
>   (let ((y : int 20)
>         (z : int (+ x y)))
>     (+ x z)))
> ```
>
> -   Zeichnen Sie den Scope-Baum.
> -   Ordnen Sie jede `VarDecl` einem Scope zu.
> -   Ordnen Sie jede `VarExpr` (`x`, `y`, `z`) derjenigen `VarDecl` zu, die tatsächlich verwendet wird.
> -   Notieren Sie für jede `VarExpr`, welchen `depth`-Wert der gezeigte `Scope#resolve(name, depth)`-Mechanismus liefern würde.
>
> **Fehlerfälle der Namensauflösung klassifizieren**
>
> Sie sehen drei Varianten eines L-Var-Programms (hypothetische Beispiele):
>
> ``` clojure
> (def x : int 1)
> (def x : int 2)
> ```
>
> ``` clojure
> (+ x 1)
> ```
>
> ``` clojure
> (let ((x : int (+ x 1)))
>   x)
> ```
>
> Diskutieren Sie in der Gruppe:
>
> -   Welche dieser Programme sind **semantisch** fehlerhaft in Lispy/L-Var und warum?
> -   An welcher Stelle in Ihrem Nameresolver würde der Fehler jeweils erkannt? (Beim `bind()`? Beim `resolve()`? In welcher Traversierungsreihenfolge?)
> -   Wie würden Sie die Fehlermeldung formulieren, damit man den Fehler möglichst schnell finden kann?
>
> **Reihenfolge bei `VarDecl` - zwei Varianten vergleichen**
>
> Betrachten Sie zwei alternative Implementierungen des `VarDecl`-Falls im Nameresolver (Pseudocode):
>
> ``` java
> case VarDecl(var name, var type, var init) -> {
>     init.ifPresent(this::resolve);
>     resolve(type);
>     scope.bind(name, stmt);
> }
> ```
>
> ``` java
> case VarDecl(var name, var type, var init) -> {
>     scope.bind(name, stmt);
>     init.ifPresent(this::resolve);
>     resolve(type);
> }
> ```
>
> -   Überlegen Sie sich ein L-Var-Programm, bei dem sich die beiden Varianten unterschiedlich verhalten.
> -   Beschreiben Sie, was jeweils passiert:
>     -   Wann wird ein Fehler geworfen?
>     -   Welcher Programmzustand (Scope-Inhalt) liegt zu diesem Zeitpunkt vor?
> -   Diskutieren Sie, welche Variante in Lispy gewünscht ist und warum.
>
> **Grenzen der semantischen Analyse**
>
> Welche semantischen Eigenschaften einer Sprache kann die semantische Analyse nicht überprüfen?
>
> -   Wer ist dann dafür verantwortlich?
> -   Wie äußert sich das im Fehlerfall?
>
> </details>

<a id="id-6fbe930997449265a9d599ec2ac6a27c02d3a9d8"></a>

#### L-Var: Interpreter mit Environments und Statements

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> In L-Var erweitern wir den Interpreter um Anweisungen (Statements) und modellieren dazu den Laufzeitzustand mit sogenannten Environments. Ein solches `Env` steht für einen lexikalischen Scope zur Laufzeit und enthält eine Zuordnung von Namen zu Werten sowie einen Zeiger auf das Eltern-Environment. Beim Betreten eines neuen Blocks (`BlockStmt`) erzeugen wir ein neues `Env` mit dem bisherigen Environment als Eltern, beim Verlassen setzen wir `env` wieder auf das vorherige Environment zurück.
>
> Variablen werden über `VarDecl` im aktuellen Environment definiert: Wir werten die Initialisierungsausdrücke aus und speichern den resultierenden Wert unter dem Variablennamen im aktuellen Environment. Lesezugriffe auf Variablen benutzen nicht mehr eine rekursive Suche durch die Environment-Struktur nach "oben", sondern greifen mithilfe der im Nameresolver vorberechneten Tiefe gezielt auf das passende Environment zu. Der Nameresolver hat bereits geprüft, ob Namen definiert und sichtbar sind und ob es keine Mehrfachdefinitionen gibt, sodass der Interpreter hier keine aufwändige Fehlerprüfung mehr benötigt.
>
> Expressions werten wir weiterhin mit `eval(expr)` aus, Statements mit einer neuen Methode `exec(stmt)`. Ein Programm in L-Var ist eine Liste von Statements; beim Interpretieren durchlaufen wir alle Statements und merken uns den Wert der jeweils letzten ausgewerteten Expression (`ExprStmt`). Damit trennen wir klar zwischen statischer Namensauflösung mit `Scope` und dynamischer Ausführung mit `Env`, obwohl beide Strukturen äußerlich ähnlich aussehen.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/vlSmdEm3yBw)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-var-interpreter-mit-environments-und-statements/9767a14ce4cf46a239a95246a432a3f3)\]
>
> </details>

##### Erinnerung: Interpreter für L-Expr

``` java
public class InterpreterLexpr extends InterpreterLint {

    @Override
    public Value eval(Expr expr) {
        return switch (expr) {
            case MulExpr(var l, var r) -> {
                int a = asInt(eval(l));
                int b = asInt(eval(r));
                yield new IntVal(a * b);
            }

            default -> super.eval(expr);
        };
    }
}
```

Wir hatten eine Methode `Value eval(Expr expr)` zum Auswerten von Ausdrücken (Expressions) definiert. Da der `InterpreterLexpr` von `InterpreterLint` ableitet, überschreiben wir diese Methode. Wir müssen nur die neuen Auswertungen ergänzen, und für die bisherigen Fälle rufen wir einfach `super.eval(expr)` auf.

Diese werden wir in L-Var wie gewohnt mit weiteren Ausdrücken ergänzen.

Aber wir haben in L-Var zusätzlich noch Anweisungen (Statements), die bei der Auswertung keinen Wert liefern. Die Statements können wir ähnlich auswerten wie die Expressions, aber wir brauchen noch ein Konzept, wie wir mit dem Zustand umgehen ...

##### Zustände: Auswerten von Anweisungen

``` clojure
(def x : int 1)
(def a : int 2)
(let ((b : int 3)
      (x : int 42))
  (+ a x))
```

    +--------------------+
    |     GLOBAL ENV     |
    +--------------------+
    | values = [x : 1,   |
    |           a : 2]   |
    +--------------------+
               ^
               |
               |
    +--------------------+
    |     LOCAL ENV      |
    +--------------------+
    | values = [b : 3,   |
    |           x : 42]  |
    +--------------------+

Das erinnert nicht nur zufällig an den Aufbau der Symboltabellen ...

Und so lange es nur um Variablen ginge, könnte man die Symboltabellen (`Scope`) erweitern und für das Speichern der Werte nutzen. Allerdings müssen wir noch Funktionen und Klassen realisieren, und spätestens dann funktioniert diese Idee nicht mehr! (vgl. Challenge)

Also lohnt es sich, eigenständige Strukturen für das Halten von Variablen und Werten aufzubauen: "Environments".

##### Environments - Laufzeit-Sicht auf Scopes

Wir benötigen analog zu `Scope` eine Datenstruktur, die einen Verweis auf das Eltern-Environment hat und die zu einem Namen Werte (also `Value` statt `Stmt` wie in `Scope`) speichert. Nachfolgend die Kernfunktionalität (unvollständig):

``` java
public record Env(Env parent, Map<String, Value> values) {

    public void define(String name, Value value) { values.put(name, value); }

    public Value get(String name, int depth) {
        Env env = envAtDepth(depth);
        return env.values.get(name);
    }

    private Env envAtDepth(int depth) {
        return (depth == 0) ? this : parent.envAtDepth(depth - 1);
    }
}
```

-   `Env` bildet **lexikalische Scopes zur *Laufzeit*** ab:
    -   `parent` zeigt auf das "umgebende" Environment ("Eltern-Environment")
    -   `values` speichert zu einem Namen den Wert für den aktuellen Scope
-   Zugriffsmöglichkeiten:
    -   Definieren von Namen mit `define()`
    -   Abfrage von Werten mit `get()`

Hier modellieren wir die Semantik von Lispy mit. Ein Name (Variable, ...) kann nur genau einmal pro Scope definiert werden - Mehrfachdefinitionen stellen einen Fehler dar. Das haben wir bereits in einem früheren Pass (Nameresolver) geprüft, deshalb können wir hier das Definieren eines Namens in `define()` einfach halten. Das Definieren eines Namens (hier einer Variablen) passiert immer im aktuellen Scope/Environment.

Für den Abruf eines Wertes zu einem Namen mit `get()` nutzen wir die im früheren Pass (Nameresolver) berechnete Tiefeninformation: Dort hatten wir bereits für jeden Namen (a) geprüft, ob dieser vom aktuellen Scope aus sichtbar ist, und (b) berechnet, wie viele Schritte (Scopes) man nach "oben" gehen muss. Eine `depth = 0` bedeutet dabei das aktuelle Environment, `depth = 1` das direkte Eltern-Environment usw. - genau mit dieser Konvention hat der Nameresolver die Tiefen berechnet. Diese Information nutzen wir jetzt: Wir suchen uns nicht mehr rekursiv durch die Environments nach "oben" (wie in `Scope#resolve()`), sondern lassen uns gezielt das passende (Eltern-) Environment geben und rufen dort in der Hashmap `values` den gespeicherten Wert ab. Dass der Name vorhanden ist und in dieser "Tiefe", hatten wir bereits im Nameresolver geprüft und müssen das hier nicht wiederholen.

Wir haben eine *immutable* Semantik in Lispy, d.h. Variablen können im Laufe ihres Lebens **keine** neuen Werte zugewiesen werden. Deshalb müssen wir in `Env` keine Möglichkeit zum Ändern bereits gebundener Werte implementieren.

> [!TIP]
>
> ###### (Mini-) C++ kennt Zuweisungen
>
> Wenn es wie in (Mini-) C++ Zuweisungen in der Sprache gibt, dann braucht man eine Möglichkeit, um Namen in einem `Env` einen neuen Wert zuzuweisen. Für diese Neuzuweisung von Namen kann man sich eine Methode `void assign(String name, Value value, int depth)` in der Klasse `Env` definieren, die analog zu `get()` das Elternenvironment in der Tiefe `depth` aufsucht und dort dem Namen `name` den neuen Wert `value` zuweist. (siehe Challenge/Hausaufgabe)

> [!IMPORTANT]
>
> ###### Zusammenspiel semantische Analyse und Interpretation
>
> Die Prüfung der aufgezählten Fehlerzustände ist bereits im Nameresolver (`NameResolverLvar` in Verbindung mit `Scope`) erfolgt! Dort haben wir bereits geprüft:
>
> -   ob ein Name doppelt definiert (gebunden) werden soll: bei der Behandlung von `VarDecl` mit `Scope#bind()`
> -   ob ein Name vom aktuellen Scope/Environment aus sichtbar ist: bei der Behandlung von `VarExpr` mit `Scope#resolve()`
>
> Für jedes `define()` und `get()` hier im Interpreter bzw. Environment haben wir (wenn wir alles richtig gemacht haben) bereits **vorher** im Nameresolver und Symboltabelle ein entsprechendes `bind()` und `resolve()` geprüft.
>
> **Deshalb braucht der Code für `Env` für diese Punkte keine extra Fehlerprüfungen!**
>
> Wer sich damit unwohl fühlt, kann gern hier zusätzliche Prüfungen mit einbauen. Dann bitte aber in der Fehlermeldung auf einen **internen Fehler** hinweisen - diese Inkonsistenzen hätten nämlich bereits in der semantischen Analyse auffallen müssen!

> [!TIP]
>
> ###### Implementierungsdetail `Env`
>
> Es lohnt sich, der Klasse `Env` wieder zwei extra Hilfskonstruktoren mitzugeben:
>
> ``` java
> public record Env(Env parent, Map<String, Value> values) {
>
>     public Env() { this(null); }
>     public Env(Env parent) { this(parent, new HashMap<>()); }
>
>     // ...
> }
> ```
>
> Das erleichtert später das Anlegen neuer Environments.

> [!TIP]
>
> ###### Exkurs: Nested Environments vs. Stack von Environments
>
> Unsere Environments sind analog zu den Scopes aufgebaut und haben einen Verweis auf das Eltern-Environment. Damit kann man einen Namen rekursiv vom aktuellen Environment aus nach "oben" bis zur Wurzel (globales Environment) suchen.
>
> In vielen Fällen könnte man auf diese Verzeigerung verzichten und im Interpreter einfach einen Stack von einfachen Environments pflegen - jeder neue Scope legt ein neues Environment oben auf den Stack, jedes Verlassen eines Scopes entfernt den obersten Eintrag. Das funktioniert sogar für Funktionsaufrufe!
>
> Es gibt aber Szenarien, wo dies nicht ausreicht. Wir werden möglicherweise für unser Lispy so ein Szenario sehen. Können Sie sich selbst ein Szenario überlegen, wo ein `Stack<Env>` im Interpreter nicht reicht und wir wissen müssen, was das Eltern-Environment `Env parent` ist? (vgl. Challenges)

> [!IMPORTANT]
>
> ###### Unterscheidung Symboltabellen (`Scope`) und Environments (`Env`)
>
> `Scope` beantwortet "Wo ist ein Name definiert?", `Env` beantwortet "Welchen Wert hat dieser Name gerade in diesem Aufrufkontext?".
>
> Beide Strukturen (`Scope` für die Symboltabellen und `Env` für die Environments) sind strukturell ähnlich aufgebaut. Beide haben einen Verweis auf den Eltern-Scope bzw. das Eltern-Environment. Beide speichern zu einem Namen eine Information. Beide haben eine Art Auflösemechanismus, um die Information zu einem Namen abzurufen. Beide dienen ähnlichen Zwecken: Ein `Scope`-Objekt spiegelt wie ein `Env`-Objekt einen Sichtbarkeitsbereich (Scope) in unserem zu verarbeitenden Programm.
>
> Der Unterschied liegt in der Benutzung:
>
> -   `Scope` ist eine **statische** Sicht auf die Sichtbarkeitsbereiche, d.h. sie hängt **nur von der Quelltextstruktur** ab, nicht vom tatsächlichen Programmverlauf.
>
>     In einem `Scope`-Objekt ordnen wir während der semantischen Analyse jedem im Scope sichtbaren Namen genau seinen Deklarationsknoten (`Stmt`) im AST zu. Wir bauen mit `Scope` die Symboltabellenstruktur im Nameresolver auf. Dabei betreten wir jeden Scope im Quelltext (AST), beispielsweise das `let`-with-Scopes (oder später in L-Fun den Funktionskörper) und prüfen, ob wir semantischen Regeln der Sprache Lispy eingehalten wurden: Sind alle Namen sichtbar (ggf. über die Eltern-Beziehung bis zum globalen Scope hoch), werden keine Namen im selben Scope mehrfach definiert, ist der Name bei einem Lesevorgang bereits vorher definiert worden? Entsprechend speichern wir zu einem Namen die Information der Definition, also den `Stmt`-Knoten des AST, der zu diesem Namen gehört. Wir werden später in L-Fun sehen, dass wir zwar die lokalen Variablen im Funktionskörper ganz normal auflösen, aber keine Funktionsaufrufe verfolgen! **Wir interpretieren in der semantischen Analyse keine Anweisungen oder Ausdrücke, sondern prüfen nur die Sichtbarkeiten.**
>
> -   `Env` ist die **dynamische** Sicht auf die Sichtbarkeitsbereiche.
>
>     Wir speichern bei der Interpretation zu jedem Namen den zugehörigen Wert in der `Env`. **Wir interpretieren nun die Ausdrücke und Anweisungen**, d.h. wir berechnen Werte und erzeugen Nebeneffekte. Jedes Env-Objekt entspricht einem **konkreten Aktivierungskontext eines Scopes** im Programm (z.B. einem Funktionsaufruf). Derselbe Funktionskörper kann also zur Laufzeit viele verschiedene `Env`-Objekte haben - eine `Env` pro Aufruf. Die Environment-Struktur baut sich dynamisch während der Verarbeitung auf und ab, und im Unterschied zur semantischen Analyse verfolgen wir später in L-Fun dann (natürlich) auch die Funktionsaufrufe - jeder Funktionsaufruf legt einen neuen "Scope" an, in dem die lokalen Variablen im Funktionskörper für diesen Aufruf definiert sind. Dies nennt man auch oft "Call Frame" oder "Stack Frame" - unsere `Env`-Objekte modellieren genau diese Call-Frames. In vielen Implementierungen wird dafür intern tatsächlich ein Stack von Frames verwendet, aber manche Dinge gehen leider nur über die Struktur mit dem Eltern-Zeiger - siehe Challenges. Unsere Eltern-Zeiger-Struktur bildet dasselbe Konzept explizit im Heap nach. Wir führen hier im Gegensatz zur Namensauflösung alle Schleifen und Funktionsaufrufe im verarbeiteten Programm aus und erzeugen dabei die gewünschten Seiteneffekte. Wir haben jetzt Kontrollfluss und interpretieren beispielsweise Fallunterscheidungen - je nachdem, wie die Auswertung der Bedingung ausfällt, betrachten wir jetzt nur noch einen der Branches ...
>
> **Merksatz**:
>
> -   `Scope` (semantische Analyse/Namensauflösung):
>     -   Name $\to$ Deklaration (`*Decl`-Knoten im AST)
>     -   statisch, ein oder mehrere Passes über den AST
>     -   kein Kontrollfluss, keine Ausführung
> -   `Env` (Interpreter):
>     -   Name $\to$ Wert zur Laufzeit
>     -   dynamisch, verändert sich während der Ausführung
>     -   führt Kontrollfluss, Schleifen, Funktionsaufrufe tatsächlich aus

##### Interpreter für L-Var - Überblick

###### Vorüberlegungen

Der Interpreter für L-Var wird wie üblich vom Interpreter der Vorstufe ableiten, d.h. wir haben `class InterpreterLvar extends InterpreterLexpr`.

In L-Var haben wir eine zusätzliche Expression: `VarExpr`. Wir überschreiben entsprechend die geerbte Methode `eval(expr)` und fügen einen neuen Fall hinzu.

Zusätzlich haben wir in L-Var jetzt Statements. Da Statements "ausgeführt" werden und dabei Nebeneffekte erzeugen, werden wir analog zu den Expressions eine Methode `exec(stmt)` einführen, um die Statements zu verarbeiten.

Außerdem besteht ein L-Var-Programm aus einer Liste von Statements: `Lvar = [Stmt]`. Wir benötigen entsprechend eine neue Einstiegsmethode und Felder, um den Zustand zu speichern. Wir bekommen zusätzlich aus der semantischen Analyse die Symboltabellen und die Sprunginformationen (gekapselt in einen Sidetable).

Wenn unser Interpreter nun eine Liste von Statements abarbeitet - was soll er dann zurückliefern? Eine Expression evaluiert ja zu einem Wert, aber Statements nicht. Trotzdem wäre es schön, wenn wir den zuletzt erzeugten Wert speichern und zurückgeben könnten: Wir haben ja das `ExprStmt`, welches eine Expression ist - den Wert dieser Expression könnten wir zurückgeben, so in unserem Programm überhaupt ein `ExprStmt` vorkommt. Wenn es mehrere davon gibt, interessiert uns das zuletzt ausgewertete `ExprStmt`.

###### Start des Interpreters

``` java
public class InterpreterLvar extends InterpreterLexpr {
    protected SemaInfo sema;
    protected Env env;  // current environment
    protected Value last;

    public Value interpret(List<Stmt> stmts, SemaInfo semaInfo) {
        sema = semaInfo;  env = sema.globalEnv;  last = null;

        stmts.forEach(this::exec);

        return last;
    }

    // protected void exec(Stmt stmt) ...
    // protected Value eval(Expr expr) ...
}
```

Damit haben wir den Kern des Interpreters für L-Var aufgebaut.

Wir benötigen ein Start-Environment, welches wir über den Sidetable `semaInfo` holen. Dazu ergänzen wir diese Klasse wie folgt:

``` java
public class SemaInfo {
    public Scope globalScope = new Scope();
    public Map<Stmt, Scope> scopes = new IdentityHashMap<>();
    public Map<Expr, Resolution> decls = new IdentityHashMap<>();

    public Env globalEnv = new Env();  // NEU
}
```

Da wir das `semaInfo`-Objekt außerhalb des Interpreters anlegen, haben wir so die Gelegenheit, bei Bedarf das globale Environment mit Defaults vorzubefüllen. Das werden wir später in L-Fun tun.

Im Feld `env` merkt sich der Interpreter, in welchem Environment wir uns aktuell befinden. Zu Beginn ist dies das globale Environment. Wann immer wir einen Scope öffnen, erzeugen wir ein neues Kind-Environment (Eltern-Environment ist `env`) und halten es in `env` fest. Wenn wir einen Block verlassen, setzen wir das `env` wieder zurück. Wenn wir alles richtig machen, sollte am Ende der Ausführung des Programms `env` wieder auf dem globalen Environment stehen.

Ansonsten iterieren wir über die Liste der Statements und führen jedes einzelne aus. Die Ergebnisse von `ExprStmt` merken wir uns in `last`, dieses liefern wir am Ende zurück.

##### Statements: Ausführen einer Variablendeklaration und eines 'let'-with-Scope

``` ebnf
Stmt = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
```

Wie oben angeteasert haben wir einige neue Statements in L-Var:

-   `ExprStmt`: "Cast" einer Expression als Statement
-   `VarDecl`: Definiert eine neue Variable (samt potentieller Initialisierung)
-   `BlockStmt`: Öffnet einen neuen lokalen Scope für die Ausführung der enthaltenen Statements

Für diese Statements definieren wir nun die Methode `exec(stmt)` in `InterpreterLvar`:

``` java
protected void exec(Stmt stmt) {
    switch (stmt) {
        case ExprStmt(var expr) -> last = eval(expr);
        case VarDecl(var name, var type, var init) -> {
            Value i = init.map(this::eval).orElseGet(() -> defaultFor(type));
            env.define(name, i);
        }
        case BlockStmt(var s) -> {
            env = new Env(env);
            s.forEach(this::exec);
            env = env.parent();
        }
        default -> throw new RuntimeException("unexpected statement");
    }
}
```

> [!TIP]
>
> **Hinweis**: `exec(stmt)` hat keinen Rückgabewert, ist also `void`! Statements werden ausgeführt, und dabei ergibt sich kein Wert.
>
> Im Unterschied dazu ergeben Expressions bei der Auswertung einen Wert:
>
> ``` java
> void exec(Stmt stmt);
> Value eval(Expr expr);
> ```

###### Auswertung von Expression-Statements

In L-Var können keine Expressions mehr direkt in der obersten Sprachebene vorkommen - jede Expression wird in ein `ExprStmt` verpackt.

Um diese auszuwerten, wird einfach die `eval()`-Methode mit der Expression aufgerufen. Dabei entsteht ein Wert, und diesen merken wir uns im Feld `last` des `InterpreterLvar`. Falls wir später noch einmal ein `ExprStmt` verarbeiten, würden wir das Feld entsprechend überschreiben. Damit merken wir uns in diesem Feld den jeweils letzten Wert ...

###### Auswertung einer Variablendefinition

Eine Variablendefinition (`VarDecl`) besteht aus drei Teilen: einem Namen, dem Typ und der potentiellen Initialisierung.

Die Initialisierung ist eine Expression - diese werten wir wie gewohnt mit `eval()` aus. Da es sich hier um ein `Optional<Expr>` handelt, müssen wir im Fall des Nichtvorhandenseins einen Defaultwert für den Typ der Variablen bestimmen. Das könnte in L-Var etwa so aussehen:

``` java
protected Value defaultFor(Type t) {
    if (t == BuiltinType.INT) return new IntVal(0);
    throw new RuntimeException("(internal error) unsupported type");
}
```

Als Typ kann in L-Var nur ein `int` vorkommen, mehr erlaubt die Grammatik nicht. Später werden wir noch weitere Typen ergänzen und in einem weiteren AST-Pass vor dem Interpreter prüfen - das ist der sogenannte "Typechecker". Für den Interpreter spielt der Typ an sich aber keine weitere Rolle - wir werten die Initialisierungsexpression aus oder nutzen alternativ einen typabhängigen Defaultwert, und der dabei entstehende Wert passt zum Typ der Variablen, anderenfalls hätte der Typechecker einen Fehler gemeldet.

> [!TIP]
>
> Die Entscheidung für einen Wert als Defaultwert ist eine wichtige Entscheidung für die Semantik der Sprache! In C/C++ beispielsweise wird in vielen Fällen **keine** automatische Initialisierung vorgenommen, was zwar eine höhere Effizienz zur Laufzeit bewirkt, aber eben auch in meiner Erfahrung eine häufige Quelle für Fehler darstellt.
>
> Wir werden in unserem Mini-C++ deshalb abweichend vom echten C++ **Variablen immer automatisch mit einem Defaultwert initialisieren**, wenn es keinen Initialisierungsausdruck gibt.

Da eine `VarDecl` einen neuen Namen (die Variable) im aktuellen Scope einführt, definieren wir den Namen im aktuellen Environment und speichern den Wert aus der Initialisierungsexpression.

###### Auswerten eines `let`

Ein `let`-Statement kapselt Statements, die in einem neuen lokalen Scope ausgeführt werden sollen und bindet ggf. noch lokale Variablen. Im AST finden wir das als `BlockStmt`-Knoten.

Wir legen ein neues Environment an, wobei das bisherige Environment das Eltern-Environment wird, und halten es in `env` fest. Dann iterieren wir über alle Statements im `BlockStmt` und rufen jeweils `exec()` auf. Am Ende setzen wir das Environment wieder auf das alte Environment zurück.

##### Expressions: Lese-Zugriff auf Variablen

``` ebnf
Expr = VarExpr(String)
```

In L-Var haben wir eine neue Expression: den lesenden Zugriff auf Variablen, d.h. `VarExpr`. Diese bauen wir wie gewohnt ein, indem wir die `eval()`-Methode überschreiben und passend ergänzen:

``` java
@Override
protected Value eval(Expr expr) {
    return switch (expr) {
        case VarExpr v -> {
            int depth = sema.decls.get(v).depth();
            yield env.get(v.name(), depth);
        }

        default -> super.eval(expr);
    };
}
```

Wenn wir eine Variable lesen wollen, beispielsweise in `(+ a b)`, dann taucht das als `VarExpr` im AST auf. Jede `VarExpr` kapselt dabei den Namen der Variablen (`a`, `b`).

Wir haben vor dem Interpreter den Nameresolver laufen lassen. Der hat (a) geprüft, ob im aktuellen Scope dieser Name sichtbar ist, und (b) berechnet, wie viele Schritte (Scopes) man nach "oben" gehen muss.

Im Interpreter können wir diese Tiefeninformation aus dem Sidetable abrufen, und dann vom aktuellen Environment entsprechend viele Schritte nach "oben" gehen und dort auf die Variable zugreifen und den dort gespeicherten Wert zurückliefern.

> [!IMPORTANT]
>
> ###### Zusammenspiel semantische Analyse und Interpretation
>
> Auch hier gilt: Die notwendigen Prüfungen sind bereits im Nameresolver (`NameResolverLvar` in Verbindung mit `Scope`) erfolgt! Wenn es dabei einen Fehler gegeben hätte, wären wir nicht im Interpreter angekommen. Beispielsweise wenn die referenzierte Variable nicht sichtbar wäre vom aktuellen Scope aus, dann hätte das der Nameresolver bereits vorher festgestellt.
>
> **Deshalb brauchen wir hier keine extra Fehlerprüfungen!**
>
> Wer sich damit unwohl fühlt, kann gern hier zusätzliche Prüfungen mit einbauen. Dann bitte aber in der Fehlermeldung auf einen **internen Fehler** hinweisen - diese Fehler hätten nämlich bereits in der semantischen Analyse auffallen müssen!

##### Wrap-up

-   Laufzeitzustand: verkettete `Env`-Objekte (Name $\to$ Wert)

<!-- -->

-   `exec(stmt)`:
    -   führt Statements aus (Zustand, Nebeneffekte)
    -   zuletzt ausgewertetes `ExprStmt` ist Rückgabewert des Interpreters

<!-- -->

-   Block-Ausführung:
    -   beim `BlockStmt` neues `Env(env)` anlegen
    -   nach dem Block `env` auf `parent` zurücksetzen
-   `VarDecl`: Initialisierung evaluieren, Name und Wert im aktuellen `Env` mit `define(name, value)` eintragen
-   `VarExpr`:
    -   über vom Nameresolver berechnete Tiefe das passende `Env` finden, und
    -   Wert mit `get(name, depth)` lesen

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> Zur Interpretation von Statements kann man in ([Nystrom 2021](#ref-Nystrom2021)) in Kapitel 8 "Statements and State" nachlesen, dort noch ohne Tiefeninformation. In Kapitel 11 "Resolving and Binding" wird dann die Namensauflösung und Berechnung der Tiefeninformation eingeführt. Dabei behandelt Nystrom ([2021](#ref-Nystrom2021)) die Verbindung zwischen Nameresolver und Interpreter technisch anders als wir, aber das Grundprinzip der Namensauflösung ist ähnlich wie hier gezeigt.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen Symboltabellen (`Scope`) und Environments (`Env`) erklären
> -   k2: Ich kann beschreiben, wie lexikalische Scopes zur Laufzeit durch verschachtelte Environments modelliert werden
> -   k3: Ich kann eine `Env`-Struktur in Java implementieren, die Namen und Werte mit Eltern-Environments verwaltet
> -   k3: Ich kann einen bestehenden Ausdrucksinterpreter um die Ausführung von Statements mit `exec(Stmt)` erweitern
> -   k3: Ich kann Variablenzugriffe (`VarExpr`) so implementieren, dass die vom Nameresolver berechnete Tiefe zur Auswahl des richtigen Environments verwendet wird
> -   k4: Ich kann anhand eines gegebenen Programms den Zustand des Environments zu ausgewählten Programmpunkten analysieren und begründen
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Nested Scopes**
>
> Betrachten Sie folgendes Lispy-Programm in der Sprachstufe L-Var:
>
> ``` clojure
> (def x : int 10)
> (def y : int 100)
>
> (let ((x : int 1))
>   (+ x y)
>   (let ((y : int 2))
>     (+ x y))
>   (+ x y))
> ```
>
> -   Zeichnen Sie zu den folgenden Programmpunkten jeweils den Zustand der Environments und geben Sie die Werte von `x` und `y` an:
>     -   direkt nach `def x`
>     -   nach Eintritt in den ersten `let`‑Block (noch vor dem ersten `(+ x y)`)
>     -   nach Eintritt in den inneren `let`‑Block (vor `(+ x y)` im inneren Block)
>     -   nach Verlassen des inneren `let`‑Blocks (vor dem letzten `(+ x y)` im äußeren Block)
> -   Erläutern Sie kurz, wie der `BlockStmt`‑Fall in `exec(stmt)` dafür sorgt, dass die richtigen Environments angelegt und wieder verlassen werden.
>
> **Mini-C++: Implementieren von `assign()` im Environment**
>
> Wenn es wie in Mini-C++ Zuweisungen in der Sprache gibt, dann braucht man eine Möglichkeit, um Namen in einem `Env` einen neuen Wert zuzuweisen.
>
> Für diese Neuzuweisung von Namen in Mini-C++ kann man sich eine Methode `void assign(String name, Value value, int depth)` definieren, die analog zu `get()` das Elternenvironment in der Tiefe `depth` aufsucht und dort dem Namen `name` den neuen Wert `value` zuweist. Skizzieren Sie diese Methode.
>
> Beachten Sie die Semantik: Bei einer Zuweisung wie `c = 42;` muss die Variable vom aktuellen Scope aus sichtbar sein, aber sie muss nicht im aktuellen Scope selbst definiert sein. Im Nameresolver hatten wir bereits die Sichtbarkeit geprüft und berechnet, wie viele Schritte man in der Scope-/Environment-Kette nach "oben" gehen muss bis zum Scope/Environment, in dem dieser Name definiert wurde. Nutzen Sie diese Information.
>
> **Mini-C++: Implementieren von `AssignStmt` im Interpreter**
>
> In L-Var gibt es keine Zuweisung, deshalb wurde die Behandlung von `AssignStmt` in der Methode `exec(Stmt stmt)` ausgelassen. In Mini-C++ existiert die Zuweisung - skizzieren Sie diesen Fall in Java.
>
> Welche Elemente hat ein `AssignStmt`-Knoten (wie sah der entsprechende Teil der konkreten und abstrakten Syntax aus)? Gab es Einschränkungen für die linke Seite der Zuweisung? Wie sollte die Zuweisung durchgeführt werden?
>
> **Fehlerfälle - Was passiert, wenn der Nameresolver "versagt"?**
>
> Angenommen, in Ihrem L-Var-Compiler gäbe es (hypothetisch) einen Bug im Nameresolver, sodass für einige `VarExpr`-Knoten keine oder eine falsche Tiefe in `sema.decls` eingetragen wird.
>
> 1.  Diskutieren Sie anhand eines kleinen Beispiels:
>
>     ``` clojure
>     (def x : int 1)
>     (let ((y : int 2))
>       (+ x y))
>     ```
>
>     was passieren könnte, wenn:
>
>     -   `depth` für beide `VarExpr` fälschlicherweise 0 wäre,
>     -   `depth` für `x` korrekt und für `y` zu groß ist.
>
> 2.  Überlegen Sie, welche zusätzlichen Prüfungen man in `Env#get` und `Env#define` ergänzen könnte, um solche internen Inkonsistenzen zu erkennen.
>
> 3.  Formulieren Sie, wie eine Fehlermeldung in diesem Fall aussehen sollte, damit klar ist, dass es sich um einen **internen Fehler** des Compilers (und nicht um einen Fehler im Programm der User) handelt.
>
> **`Scope` vs. `Env`**
>
> Im Skript wurde behauptet, dass man zum Speichern der Werte während der Interpretation neue Datenstrukturen benötigt und nicht die bereits in der semantischen Analyse aufgebauten Symboltabellen dafür nutzen kann.
>
> Demonstrieren Sie an einem praktischen Beispiel, warum dies so ist.
>
> **Nested Environments vs. Stack von Environments**
>
> Unsere Environments sind analog zu den Scopes aufgebaut und haben einen Verweis auf das Eltern-Environment. Damit kann man einen Namen rekursiv vom aktuellen Environment aus nach "oben" bis zur Wurzel (globales Environment) suchen.
>
> In vielen Fällen könnte man auf diese Verzeigerung verzichten und im Interpreter einfach einen Stack von einfachen Environments pflegen - jeder neue Scope legt ein neues Environment oben auf den Stack, jedes Verlassen eines Scopes entfernt den obersten Eintrag. Das funktioniert sogar für Funktionsaufrufe!
>
> Es gibt aber Szenarien, wo dies nicht ausreicht. Wir werden möglicherweise für unser Lispy so ein Szenario sehen. Können Sie sich selbst ein Szenario überlegen, wo ein `Stack<Env>` im Interpreter nicht reicht und wir wissen müssen, was das Eltern-Environment `Env parent` ist?
>
> </details>

<a id="id-66f5b6de521db28f066c73c170b61741af8a0710"></a>

#### L-Var: Integration & Pipeline-Gesamtbild

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> In L-Var fügen wir zu Lispy Variablen und Blöcke mit eigenen Scopes hinzu. Ein L-Var-Programm durchläuft eine feste Pipeline: Quelltext $\to$ Lexer/Parser (ANTLR) $\to$ Parse-Tree $\to$ AST-Builder $\to$ AST $\to$ Nameresolver $\to$ Interpreter.
>
> Der AST-Builder für L-Var (`LispyAstBuilderLvar`) erweitert den AST-Builder aus L-Expr und übersetzt den Parse-Tree in unsere abstrakte Syntax (AST).
>
> Der Nameresolver (`NameResolverLvar`) läuft als erster Pass über den AST, verwaltet Scopes, prüft die Gültigkeit von Namen und trägt in den Sidetable `SemaInfo` unter anderem die Symboltabellen als auch die Tiefeninformationen ein.
>
> Im Interpreter (`InterpreterLvar`) als letztem Pass über den AST evaluieren wir nun nicht nur Ausdrücke, sondern führen nun auch Statements aus und verwalten zur Laufzeit verschachtelte Environments (`Env`). Bei lesenden Variablenzugriffen nutzt der Interpreter die im Resolver berechneten Tiefeninformationen, um gezielt das richtige Environment auszuwählen, ohne zur Laufzeit rekursiv suchen zu müssen.
>
> Dieses Muster "AST $\to$ Resolver $\to$ Interpreter mit *side tables* (z.B. `decls` in `SemaInfo`)" wird sich in den späteren Sprachstufen (L-If, L-Fun, L-Class, ...) wiederholen. Alle Sprachstufen leiten ihre Grammatik, AST-Klassen, Resolver und Interpreter etc. jeweils von der vorherigen Stufe ab und erweitern diese nur um die neuen Sprachfeatures.
>
> </details>

> [!TIP]
>
> <details open>
> <summary><strong>🎦 Videos</strong></summary>
>
> Vorlesung \[[YT](https://youtu.be/BNTR3xAkt2w)\], \[[HSBI](https://www.hsbi.de/medienportal/video/cb-l-var-integration-pipeline-gesamtbild/209dc93d954c7087e8a65a4ff7c15f51)\]
>
> </details>

##### Pipeline-Gesamtbild für L-Var

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/04-lvar/images/lvar-overview_inv.png" /><img src="https://raw.githubusercontent.com/Compiler-CampusMinden/CB-Vorlesung-Bachelor/_w26/lecture/04-lvar/images/lvar-overview.png"  /></picture></p>

1.  **Lexing & Parsing** (ANTLR):
    -   Konkrete Grammatik $\to$ ANTLR-Grammatik
    -   Quelltext $\to$ Parse-Tree: `LispyLexer` & `LispyParser` (generiert)
2.  **AST-Builder**:
    -   Abstrakte Grammatik $\to$ AST-Klassen
    -   Parse-Tree $\to$ AST: `LispyAstBuilderLvar`
        -   `class LispyAstBuilderLvar extends LispyAstBuilderLexpr`
        -   Visitor-Pattern
3.  **Nameresolver**:
    -   `Scope`: **statische** Sicht (Namen $\to$ Deklarationen = Symboltabelle)
    -   AST $\to$ `SemaInfo` (Sidetable), gefüllt mit:
        -   `Map<Stmt, Scope> scopes`: Statement $\to$ Scope (Symboltabellen)
        -   `Map<Expr, Resolution> decls`: `VarExpr` $\to$ Tiefeninformation
        -   `Scope globalScope`, `Env globalEnv`
    -   `resolve(expr)`, `resolve(stmt)` mit `switch`-Expressions und Pattern Matching
4.  **Interpreter**:
    -   AST + `SemaInfo` $\to$ Ausführung:
        -   `Env env`: **dynamische** Sicht (Namen $\to$ Laufzeitwerte)
        -   `class InterpreterLvar extends InterpreterLexpr`
        -   `eval(expr)` und `exec(stmt)` nutzen `decls` für gezielte Environment-Zugriffe

##### Gesamtbild im Code

``` java
    var source = "(def x : int 10)  (let ((x : int 1)) (+ x 1))  (+ x 5)";

    var input = CharStreams.fromString(source);
    var lexer = new LispyLexer(input);
    var tokens = new CommonTokenStream(lexer);
    var parser = new LispyParser(tokens);
    var parsetree = parser.lvar();

    var astBuilder = new LispyAstBuilderLvar();
    var ast = astBuilder.visitLvar(parsetree);

    SemaInfo sema = new SemaInfo();
    new NameResolverLvar().resolve(ast, sema);

    Value result = new InterpreterLvar().interpret(ast, sema);
```

##### InterpreterLvar - Rolle von `interpret(...)`

Noch einmal der Einstiegspunkt des Interpreters ab jetzt:

``` java
public class InterpreterLvar extends InterpreterLexpr {
    protected SemaInfo sema;
    protected Env env;
    protected Value last;

    public Value interpret(List<Stmt> stmts, SemaInfo semaInfo) {
        sema = semaInfo;  env = sema.globalEnv;  last = null;

        stmts.forEach(this::exec);

        return last;
    }

    // protected void exec(Stmt stmt) ...
    // protected Value eval(Expr expr) ...
}
```

-   `sema.globalEnv` kann bereits vordefinierte Klassen/Funktionen/Variablen enthalten
-   `exec(stmt)` & `eval(expr)`:
    -   Deklarationen binden Werte in `env`
    -   Blocks erzeugen neue `Env`-Instanzen
    -   `VarExpr` nutzt `sema.decls` zur Navigation

##### Reflexion: Muster für spätere Sprachstufen

Das folgende Muster wird uns in L-If, L-Fun, L-Class usw. begleiten:

1.  **Konkrete Syntax** erweitern (ANTLR)
2.  **Abstrakte Syntax** erweitern (AST, AST-Builder)
3.  **Nameresolver**:
    -   erster AST-Pass, baut Symboltabellen auf
    -   neue Prüfungen, neue Scopes (z.B. Funktions-Scopes, Klassen-Scopes)
    -   zusätzliche Einträge in `SemaInfo` (z.B. Funktions-Typen, Klasseninfos)
4.  **Typechecker**:
    -   weiterer AST-Pass
    -   Prüfung der Typen, statische vs. dynamische Polymorphie, ...
5.  **Interpreter**:
    -   finaler AST-Pass
    -   Behandlung der neuen Features
    -   "vertraut" auf Ergebnisse von semantischer Analyse (im Sidetable)

**Alle Bausteine leiten jeweils von den Bausteinen der Vorgängerstufe ab.**

##### Wrap-up

-   **Pipeline** L-Var:
    -   Quelltext $\to$ Lexer/Parser (ANTLR) $\to$ Parse-Tree
    -   Parse-Tree $\to$ AST (`LispyAstBuilderLvar`)
    -   AST $\to$ `SemaInfo` (`NameResolverLvar`)
    -   AST + `SemaInfo` $\to$ Ausführung (`InterpreterLvar`)
-   **Resolver** (`NameResolverLvar`):
    -   verwaltet Scopes (Symboltabellen) und prüft Namenssichtbarkeit
    -   befüllt `SemaInfo.scopes` (Statements $\to$ `Scope`)
    -   berechnet `SemaInfo.decls` für alle `VarExpr` (lexikalische Tiefe)
-   **Interpreter** (`InterpreterLvar`):
    -   führt Statements aus und evaluiert Expressions
    -   nutzt `Env`-Kette zur Laufzeit für Variablenwerte
    -   verwendet `decls` für direkten Zugriff auf richtiges Environment

<!-- -->

-   **Muster**: Jede neue Sprachstufe erweitert die Bausteine der Vorgängerstufe

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann den Unterschied zwischen `Scope` (statische Sicht) und `Env` (Laufzeitumgebung) erklären.
> -   k2: Ich kann beschreiben, welche Aufgaben der `NameResolverLvar` übernimmt und welche der `InterpreterLvar`.
> -   k3: Ich kann für ein gegebenes L-Var-Programm die Scopes und Environments skizzieren und erklären, wie `decls` berechnet werden.
> -   k3: Ich kann einen bestehenden Resolver/Interpreter um ein einfaches neues Statement oder eine neue Ausdrucksform erweitern.
> -   k3: Ich kann den Datenfluss in der Pipeline (Quelltext $\to$ Parse-Tree $\to$ AST $\to$ SemaInfo $\to$ Ausführung) auf konkrete Beispiele anwenden.
> -   k4: Ich kann kritisch beurteilen, welche Prüfungen sinnvoll im Resolver und welche im Interpreter oder Typechecker stattfinden sollten.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Pipeline für L-Var**
>
> 1.  Zeichnen Sie für ein kleines L-Var-Programm die gesamte Pipeline als Kette von Bausteinen. Was geht jeweils hinein, was kommt heraus? Welche Informationen werden benötigt, wo kommen diese her?
> 2.  Markieren Sie:
>     -   Wo werden **Namen gebunden**?
>     -   Wo werden **Werte gespeichert**?
>     -   Wo werden **depth-Werte benutzt**?
> 3.  Diskutieren Sie: Welche Teile würden Sie gerne separiert vom Rest testen?
>
> **Scopes vs. Environments für ein L-Var-Beispiel**
>
> Gegeben sei das L-Var-Programm (vereinfacht, in Lispy-Notation):
>
> ``` clojure
> (def x : int 1)
> (let ((y : int 2))
>   (+ x y))
> (+ x 10)
> ```
>
> 1.  Zeichnen Sie die statischen Scopes für dieses Programm (als Baum/Grafik) und tragen Sie ein, wo `x` und `y` deklariert werden.
> 2.  Skizzieren Sie die Environments zur Laufzeit:
>     -   direkt nach `(def x : int 1)`
>     -   innerhalb von `let` vor der Addition von `x` und `y`
>     -   nach Addition von `x` und `y`
> 3.  Überlegen Sie:
>     -   Welchen `depth`-Wert bekommt der Zugriff auf `x` innerhalb des `let`-Blocks?
>     -   Wie nutzt der Interpreter diesen `depth`-Wert, um das richtige `Env` zu finden?
>
> **Welche Prüfung macht wer?**
>
> Betrachten Sie die folgenden (hypothetischen) Fehlerfälle in L-Var:
>
> -   Eine Variable wird gelesen, bevor sie deklariert wurde.
> -   Eine Variable wird zweimal im gleichen Scope deklariert.
> -   Eine Variable wird gelesen, ist aber in einem äußeren Scope deklariert.
> -   Eine Division durch 0 tritt zur Laufzeit auf.
>
> Diskutieren Sie in der Gruppe:
>
> -   Welche dieser Fälle soll der Resolver erkennen? Begründen Sie.
> -   Welche Fälle können nur zur Laufzeit im Interpreter erkannt werden?
> -   Markieren Sie die Stellen in der Pipeline, an denen Sie die jeweilige Prüfung implementieren würden.
>
> **Tiefenberechnung verstehen**
>
> Gegeben sei ein (vereinfachtes) L-Var-Programm:
>
> ``` clojure
> (def x : int 1)
> (let ((y : int 2))
>   (let ((z : int 3))
>     (+ x (+ y z))))
> ```
>
> 1.  Zeichnen Sie den AST.
> 2.  Überlegen Sie, welche `depth`-Werte der Resolver für die drei `VarExpr` (`x`, `y`, `z`) einträgt.
> 3.  Beschreiben Sie kurz, wie der Interpreter mit einem `depth`-Wert von z.B. `2` das richtige `Env` findet (ausgehend vom aktuellen `Env`).
>
> </details>

<a id="id-0e638f12c1da2fa388a172d5149c9094d3f2971a"></a>

### Sprache L-If: Datentyp Boolean, Vergleiche, Kontrollstrukturen (if/else, while)

##### Inhalte

-   konkrete Syntax (Grammatik), abstrakte Syntax (AST)
-   ResolverLIf, TypeCheckerLIf, InterpreterLIf
-   Nano-Pass mit Desugaring: for, +=, ... (??)

<a id="id-9eafa3f505cf41b64d23b75ef71eef7e2494b651"></a>

#### L-If: Überblick, Syntax und AST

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

##### L-If: Boolesche Werte und Vergleiche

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

##### L-If: Kontrollstrukturen: Verzweigung und Schleifen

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
> ###### Truthiness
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

##### L-If: Konkrete Syntax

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

##### L-If: Abstrakte Syntax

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
Stmt = IfStmt(Expr, BlockStmt, BlockStmt)
     | TimesStmt(Expr, String, BlockStmt)
Type = BoolType

Lif  = [Stmt]
```

> [!TIP]
>
> ###### Designentscheidung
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

##### L-If: AST-Builder ableiten und ergänzen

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

##### L-If: Nameresolver ableiten und ergänzen

Wir leiten den Nameresolver von der vorigen Sprachstufe L-Var ab und ergänzen die neuen Fälle (Auswahl):

``` java
public class NameResolverLif extends NameResolverLvar {
    @Override
    protected void resolve(Stmt stmt) {
        sema.scopes.put(stmt, scope);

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

##### L-If: Interpreter ableiten und ergänzen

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

##### L-If: Interpretation der Verzweigung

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

##### L-If: Interpretation von Schleifen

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

##### Wrap-up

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

<a id="id-07438d629c3bc124985685b869a1bcab14bfac3d"></a>

#### L-If: Typen und Typechecker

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

##### Vom Laufzeitfehler zur statischen Prüfung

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

##### Typen von Ausdrücken berechnen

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
> ###### Ableitung aus dem Kontext $\Gamma$ und die Methode `check()`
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
> ###### Closed-World-Assumption
>
> Wir haben hier eine deklarative Definition eines Typsystems. Die Regeln legen fest, welche Urteile ableitbar sein. Das ist im Prinzip so ähnlich wie die Closed-World-Assumption in der klassischen Logik und in der Typtheorie: Was nicht explizit aufgeschrieben ist bzw. sich nicht aus den Fakten und Regeln ableiten lässt, gilt nicht. In der Typtheorie würde man es eher so formulieren: Ein Ausdruck ist typisierbar, wenn sich sein Typ nach den Regeln des Typsystems herleiten lässt.
>
> Wenn wir also für einen Ausdruck keinen Typ ableiten können, haben wir einen Fehler im geprüften Code gefunden.

> [!TIP]
>
> ###### Truthiness
>
> In C gilt: Bei Bedingungen oder allgemein in booleschen Kontexten ist zunächst jeder Typ zulässig. Der Interpreter entscheidet zur Laufzeit über "wahr" oder "falsch". In C wird beispielsweise der Integerwert `0` als `false` interpretiert, alle anderen Integerwerte als `true`.
>
> Analog wird in vielen Sprachen der leere String oder die leere Liste/Map als `false` interpretiert, sonst `true`.
>
> Und natürlich ist `true` selbst "truthy", d.h. wird als "wahr" interpretiert (und `false` als "falsch").

##### Vom Typ eines Ausdrucks zur Gültigkeit eines Programms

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

##### Der Typechecker als weiterer AST-Pass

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

##### Prüfen von Ausdrücken (Ausschnitt)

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

###### Prüfen einer Addition

Für die Addition hatten wir definiert:

$$\frac{
\Gamma \vdash e_1 : \texttt{int}
\qquad
\Gamma \vdash e_2 : \texttt{int}
}{
\Gamma \vdash (+\ e_1\ e_2) : \texttt{int}
}$$

Entsprechend prüfen wir in `check()` für die `AddExpr` beide Operanden: Beide müssen vom Typ `int` sein. Das Ergebnis der Addition ist dann selbst vom Typ `int`.

###### Prüfen einer Variablen

Beim Typprüfen einer Variablen muss der Typechecker wissen, **welche Deklaration** gemeint ist. Der Nameresolver hatte für jede `VarExpr` in `sema.decls` die passende Deklaration gespeichert (den AST-Knoten der Deklaration).

Der Typechecker liest diese Zuordnung aus und liefert den dort deklarierten Typ zurück.

Wir müssen also die Namensauflösung nicht wiederholen! Und wir speichern für jeden AST-Knoten einer Expression den berechneten Typ im Sidetable `sema.types` - auf diese Weise können wir später einfach wieder darauf zugreifen.

**Der Side-Table ist in unserem Fall das gemeinsame Gedächtnis der Compiler-Pässe.**

###### Ergänzung des Sidetables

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

##### Prüfen der Statements (Ausschnitt)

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
> ###### Truth vs. Truthiness
>
> Die Bedingung im `if` ist üblicherweise von Typ `bool`.
>
> Wir könnten entsprechend hier im Typechecker darauf bestehen, dass hier bei `check(cond)` ein `BuiltinType.BOOL` zurück kommt.
>
> In C und einigen anderen Sprachen reicht die sogenannte "*Truthiness*": Es reicht, wenn wir einen Wert von einem bekannten Typ bekommen. Wir entscheiden zur Laufzeit, ob dieser Wert als "*truthy*" zu lesen ist. Beispielsweise können in C Integerwert ungleich `0` im booleschen Kontext als `true` interpretiert werden (und der Wert `0` wird als `false` interpretiert). Ähnliches findet man in vielen Sprachen in Bezug auf Listen oder Strings: Der leere String oder die leere Liste wird als `false` interpretiert, sonst `true`.
>
> Wir werden in Lispy (und in Mini-C++) diesen Weg gehen. Deshalb prüfen wir die Bedingung im `if` oder `while` nicht auf den konkreten Typ, sondern nur auf das Vorhandensein eines Typs, und überlassen dem Interpreter die Entscheidung über "wahr" und "falsch".

##### Prüfen des Typs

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

##### Was müssen wir noch alles prüfen?

-   Zuweisungen (Mini-C++): Der Typ des rechten Ausdrucks muss zum deklarierten Typ der Variablen passen.
-   Initialisierungen: Der Initialisierungsausdruck einer `VarDecl` muss zum deklarierten Typ passen.
-   Schleifenvariable von `times`: Unser Nameresolver bindet sie als `int`. Der Typechecker prüft den Zähl-Ausdruck als numerisch. Das ist ein gutes Beispiel dafür, dass Schleifen eine eigene Typregel haben.
-   Bedingungen (`if`, `while`, `for`): Wir folgen dem großen Vorbild C und begnügen uns mit "Truthiness". Das muss bewusst entschieden werden!
-   Arithmethische Operationen: Für Addition, Subtraktion, Multiplikation und Division sind nur `int` für beide Operanden erlaubt. Das Ergebnis ist wieder vom Typ `int`.
-   Gleichheit: Beide Operanden müssen den selben Typ haben. Für L-If sind das derzeit `int` und `bool`; später wird diese Regel für weitere Typen präzisiert. Das Ergebnis ist aber immer vom Typ `bool`.
-   Vergleichsoperatoren: Die Vergleichsoperatoren müssen vom Typ `int` sein, das Ergebnis ist `bool`.

##### Wrap-Up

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

<a id="id-7ab159a2c5205e0fa6db8afc82702716ee38a379"></a>

### Sprache L-Fun: Funktionen (Definition, Aufruf)

##### Inhalte

-   konkrete Syntax (Grammatik), abstrakte Syntax (AST)
-   ResolverLFun, TypeCheckerLFun, InterpreterLFun
-   native Funktionen vs. geparste Funktionen

<a id="id-2efe2ca50af3059d94304cd3b016e24e7872253a"></a>

#### L-Fun: Überblick, Syntax und AST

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

##### L-Fun: Funktionsdefinition, Rückgabe und Aufruf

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
> ###### Designentscheidung: Return und Rückgabetyp von Funktionen
>
> In Lispy wird geprüft, dass der Typ des Ausdrucks hinter dem `return` dem Rückgabetyp der Funktion entspricht.
>
> Bei Funktionen mit `void`-Rückgabetyp ist der Einsatz von `return` zwar möglich, ist aber eingeschränkt: Es muss ein Ausdruck angegeben werden, und dieser muss den Typ `void` haben. `void`-Funktionen sollten deshalb auf `return` verzichten und regulär mit dem Ende des Funktionskörpers enden.
>
> Genau betrachtet müsste der Typechecker für nicht-`void`-Funktionen noch mehr prüfen: Hier müsste prinzipiell für alle Kontrollflusswege durch die Funktion sichergestellt sein, dass diese irgendwann mit einem `return` enden. Diese Prüfung ist etwas komplexer, weshalb wir auf diese Prüfung in unserem Typechecker verzichten.

> [!TIP]
>
> ###### Begriffe: Parameter vs. Argumente
>
> Die Begriffe "Parameter" und "Argument" werden häufig synonym verwendet.
>
> Streng genommen bezeichnet ein Parameter eine lokale Variable im Kopf einer Funktion: in `(defn foo ((x:int)) : int ...)` ist `x` ein **Parameter**. Beim Aufruf werden dagegen Argumente übergeben: In `(foo 1)` ist der Ausdruck `1` ein **Argument**.
>
> (Wir werden noch sehen, dass beim Aufruf die Argumente ausgewertet und an die Parameter gebunden werden.)

##### L-Fun: Eingebaute (native) Funktionen

Wir können unseren Usern im Interpreter vordefinierte Funktionen bereitstellen. In Lispy gibt es beispielsweise die Möglichkeit, einen Integer über `print()` auf der Konsole auszugeben:

``` clojure
(print 42)      ;; print : int -> void
```

Die Funktion `print : int -> void` ist eine im Interpreter eingebaute Funktion. Wir können diese in Lispy direkt nutzen.

##### L-Fun: Funktionen und Scopes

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
> ###### Unterscheidung Scope vs. Environment (vs. Symboltabelle)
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
> Wir werden dem allgemeinen Sprachgebrauch folgen und hier die Begriffe "Scope" und "Environment" synonym verwenden, so lange eindeutig ist, was gemeint ist (vgl. die Diskussion in [L-Var: Environments](#id-6fbe930997449265a9d599ec2ac6a27c02d3a9d8)).

##### L-Fun: Rekursive Funktion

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
> ###### Exkurs: Tail Recursion (Endrekursion)
>
> Ein rekursiver Aufruf steht in einer **Endposition** (*tail position*), wenn die Funktion nach der Rückkehr aus diesem Aufruf nichts mehr berechnen muss, sondern dessen Ergebnis direkt zurückgibt. Betrachten wir beispielsweise die Fakultät weiter oben: In `(* n (fact (- n 1)))` müssen wir nach dem rekursiven Aufruf noch mit `n` multiplizieren. Dieser Aufruf steht also **nicht** in Endposition.
>
> Anders ist es bei `sumto()`: Im rekursiven Zweig wird das bisherige Teilergebnis zuerst berechnet und als Argument an den nächsten Aufruf übergeben. Dessen Ergebnis geben wir mit `(return (sumto ...))` direkt zurück. Der rekursive Aufruf steht damit in Endposition; die Funktion ist **endrekursiv** (*tail-recursive*).
>
> Warum ist das interessant? Normalerweise braucht jeder Funktionsaufruf einen eigenen Aufrufkontext. Bei einer endrekursiven Funktion könnte eine passende Implementierung stattdessen den aktuellen Aufrufkontext für den nächsten Aufruf wiederverwenden: Aus der Rekursion wird dann intern gewissermaßen eine Schleife. Das nennt man **Endrekursionsoptimierung** (*tail-call optimization*). Auch dabei müssen die Bindungen der Parameter für den nächsten Aufruf natürlich die neuen Werte erhalten. Ohne Tail-Call-Optimierung würden Java-Aufrufstack und Interpreter-Ausführungskontext mit jeder Rekursion weiter wachsen.
>
> Endrekursion ist zunächst nur eine Eigenschaft des Programms; daraus folgt noch nicht, dass unser Interpreter diese Optimierung tatsächlich durchführt. Java garantiert keine Tail-Call-Optimierung, und unser in Java implementierter Interpreter nutzt für die Ausführung weiterhin normale Funktionsaufrufe. Wir könnten eine Endrekursionsoptimierung selbst einbauen, werden das in diesem Semester aber nicht tun, um den Scope nicht zu sprengen.

##### L-Fun: Beispiel While-Schleife mit rekursiven Funktionen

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

###### Einfacher rekursiver Aufruf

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

###### Aufruf mit Akkumulator

In `countdown()` haben wir ohne Rückgabewert gearbeitet. Wenn die Funktion einen Rückgabewert (und entsprechende `return`-Formen) hätte und man mit dem Rückgabewert tatsächlich noch etwas berechnen wollte, dann würde das jeweils **nach** dem rekursiven Aufruf passieren. In Sprachen, die Tail Recursion unterstützen, wäre das schlecht: Durch die Berechnung nach dem rekursiven Aufruf hätten wir eben keine Tail Recursion mehr und müssten auf die Vorteile verzichten.

Man kann sich hier mit einem "Akkumulator" behelfen: Das Ergebnis der Berechnung auf einer Rekursionsstufe wird als Argument in den rekursiven Aufruf mit übergeben. Dieser Parameter wird oft als "Akkumulator" bezeichnet, weil hier das Ergebnis akkumuliert wird. Dadurch ist der rekursive Aufruf wieder in einer *tail position* - nach dem letzten Aufruf steht das Ergebnis fest und es ist nichts mehr zu berechnen: `(return acc)`.

Dies wird in `sumto()` demonstriert. Das Ergebnis wird im zweiten Parameter mitgeführt (`acc`) und initial mit 0 gestartet. In jedem Schritt der Rekursion wird eine Berechnung durchgeführt und das Teilergebnis dem nächsten rekursiven Aufruf übergeben (`(+ acc n)`). Im letzten Aufruf können wir deshalb das Gesamtergebnis direkt zurückgeben mit `(return acc)`. Wenn wir Tail Recursion unterstützen würden, könnten wir an der Stelle auf das Aufrollen der Rekursion und das schrittweise Abbauen der Environments verzichten und direkt zum Aufrufer zurückspringen.

##### L-Fun: Defaultparameter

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

##### L-Fun: Hoisting vs. Vorwärtsdeklaration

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

###### Forward Declaration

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

###### Hoisting von Funktionen

In Sprachen wie JavaScript werden die Funktionsdefinitionen virtuell nach oben in ihrem jeweiligen Block/Scope gezogen.

Man macht einen zusätzlichen Pass über den AST und baut die Scopes auf/ab und behandelt zunächst nur alle Funktionsdefinitionen und bindet ihre Namen an die Definition (`FunDecl`-Knoten im AST) im aktuellen Scope. Dabei kann man bereits Fehler wie Mehrfachdefinition von Funktionen im selben Scope finden. Im zweiten Pass macht man dann das übliche Nameresolving und im dritten Pass das Typechecking - dadurch sind dann die Funktionsnamen bereits bekannt und wir können bei Funktionsaufrufen prüfen, ob diese sichtbar sind und korrekt verwendet werden: Anzahl und Typen der Parameter vs. übergebene Argumente, Typ des Return-Ausdrucks vs. Funktionsrückgabetyp, keine Zuweisung an Funktionen, ...

> [!IMPORTANT]
>
> **Wichtig**: Wenn man das macht, dann muss man das auch für den Interpreter analog implementieren. Auch hier muss ja beim Aufruf das entsprechende Funktionswert `FunVal` der Funktion (analog zur Definition `FunDecl` der Funktion in der semantischen Analyse) vorhanden sein, weil man sonst ja gar nicht weiß, was man da ausführen/evaluieren soll. D.h. man muss auch im Interpreter beim Betreten eines Scopes dann zunächst alle `FunDecl`-Knoten in diesem Scope einmal als `FunVal` in dem Environment definieren (vgl. [L-Fun: Benutzerdefinierte Funktionen](#id-f35bd010b261e482dccf005b4e13b6ada89e6460).

In **Lispy** werden wir **Hoisting für Funktionen** (und später in L-Class für Methoden) anwenden.

Merkregel für Lispy: **Beim Betreten eines Scopes werden die Funktionsdefinitionen dieses Scopes vorab gebunden**. Das gilt auch für lokale Scopes, wie sie beispielsweise durch ein `let` oder `times` oder in den Zweigen des `if`/`else` aufgespannt werden. Bei `if`/`else` kann ein interessanter Sonderfall auftreten: Eine Funktion könnte im `if`-Zweig definiert, aber im `else`-Zweig aufgerufen werden. Da beide Zweige unabhängige Scopes darstellen, wäre dies trotz Hoisting ein Fehler.

> [!TIP]
>
> Trotz Hoisting bleibt die mehrfache Definition von Funktionen im selben Scope nicht erlaubt.

##### L-Fun: Funktionswerte und Closures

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
> ###### Funktionen als *First-Class Citizen*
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
> ###### Exkurs: Veränderliche Environments vs. persistente Environments als Closure
>
> Wer genau hinschaut, stellt fest, dass die Lispy-Closures recht großzügig sind. Sie schließen immer den **gesamten** lokalen Kontext mit ein - auch Namen, die erst später in diesem Kontext hinzugefügt werden (oder geändert würden, wenn wir eine Zuweisung hätten), würden mit eingeschlossen.
>
> Man kann das Konzept der Closure auch strikter fassen und nur die Elemente und deren Zustand zum Zeitpunkt der Erzeugung der Closure einschließen. Dies wird beispielsweise über "persistent Environments" realisiert. In ([Nystrom 2021](#ref-Nystrom2021)) (Kapitel 11 "Resolving and Binding") findet sich eine sehr anschauliche Diskussion zu diesem Thema.

##### L-Fun: Konkrete Syntax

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

###### Funktionsdefinition

Eine Funktion hat einen Namen, eine (ggf. leere) Parameterliste, einen Rückgabetyp und einen nichtleeren Funktionskörper (Liste von Statements).

Die Parameter haben jeweils einen Namen und einen Typ und optional einen Defaultwert. Die Position von Parameter mit und ohne Defaultwert ist beliebig.

Es steht ein `return` zur Verfügung, um aus einer Funktion einen Wert zurückgeben zu können. Diese `return`-Form darf nur innerhalb von Funktionen stehen - außerhalb von Funktionen ergibt sie keinen Sinn. Es ist mit CFG syntaktisch aber schwierig zu prüfen, ob ein `return` innerhalb einer Funktion auftaucht. Wir werden diese Prüfung deshalb späteren Bausteinen überlassen: Ob `return` innerhalb einer Funktion steht, prüft der Nameresolver. Ob der Rückgabewert zum Funktionstyp passt, prüft der Typechecker.

> [!TIP]
>
> **Anmerkung**: Ein `return` braucht in unserer konkreten Syntax immer einen Ausdruck. Damit kann man in einer `void`-Funktion nicht vorzeitig mit `(return)` (also ohne Ausdruck hinter dem `return`) abbrechen. `void`-Funktion enden deshalb üblicherweise ohne Rückgabewert am Ende des Funktionskörpers.

Die Funktionsdefinition ist ein Statement, die Ausführung der Definition ändert den Zustand in den Interpreter-Environments und ergibt keinen Wert.

###### Funktionsaufrufe

Ein Funktionsaufruf ist ein Ausdruck, den der Interpreter auswerten kann. Dabei wird ein Wert vom deklarierten Rückgabetyp erzeugt und zurückgegeben. In Lisp-Tradition wird das erste Symbol oder der erste Ausdruck in einer Liste als Funktionsaufruf betrachtet. Oft nutzen wir dabei direkt den Funktionsnamen, etwa in `(foo 1 2 3)`. Das wäre dann eine `ID` in der konkreten Syntax bzw. eine `VarExpr` in der abstrakten Syntax. Für den Aufruf von Closures kann an der ersten Position aber auch ein allgemeiner Ausdruck stehen, der sich nur zu einer Funktion evaluieren lassen muss: `((makeAdder 5) 3)` - hier ist `(makeAdder 5)` ein Ausdruck, der zu einer Funktion evaluiert. In L-Class werden wir analog den Zugriff auf Member einer Klasse modellieren. Deshalb formulieren wir einen Funktionsaufruf als `'(' eform eform* ')'` und prüfen im Nameresolver und Typechecker, was genau diese erste `eform` ist.

> [!TIP]
>
> ###### Designentscheidung: Aufruf von Funktionen vs. Operatoren
>
> Mit der Form `'(' eform eform* ')'` hat der Funktionsaufruf dieselbe Form wie beispielsweise eine Addition `(+ 1 2)` - der Parser beziehungsweise AST-Builder muss die vorgesehenen Operatorformen als solche erkennen.
>
> Oft sieht man in Lisp-Dialekten auf der Syntaxebene *keine* Unterscheidung zwischen Funktionsaufrufen und Operatoranwendungen. D.h. `(+ 1 2)` wäre dann ein normaler Funktionsaufruf der Funktion `+`. Das macht die Grammatik extrem einfach und übersichtlich und sorgt für eine uniforme Behandlung von Funktionen und Operatoren, verlagert aber einen großen Teil der bereits im Parser möglichen Prüfungen auf eine spätere Phase im Interpreter/Compiler. Andererseits könnte man in Verbindung mit dem Konzept von eingebauten Funktionen mit einem sehr kleinen Sprachkern flexibel unterschiedliche Dialekte aufbauen.
>
> In Lispy trennen wir Operatoraufrufe von normalen Funktionsaufrufen bereits in der Grammatik bzw. im Parser. Dadurch wird das Handling in den späteren Stufen einfacher.

###### Funktionstyp

Funktionen müssen nichts zurückgeben. Das wird über den neuen eingebauten Typ `void` ausgedrückt.

Damit wir Funktionen zurückgeben können und an Variablen binden können, müssen wir die Signatur der Funktion als Typ formulieren können. Dies wird über die syntaktische Struktur `'(' '(' type* ')' '->' type ')'` gemacht, die gut lesbar ist. In Klammern werden die Typen der Funktionsparameter angegeben, ein leeres Klammerpaar repräsentiert eine Funktion ohne Parameter. Der Rückgabetyp folgt hinter dem `->`.

##### L-Fun: Abstrakte Syntax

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
Stmt  = IfStmt(Expr, BlockStmt, BlockStmt)
      | TimesStmt(Expr, String, BlockStmt)
Type  = BoolType
---

Expr  = CallExpr(Expr, [Expr])
Stmt  = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt)
Type  = VoidType | FunType([Type], Type)

Lfun  = [Stmt]
```

###### Funktionsdefinition

Die `FunDecl` bildet die Regel aus der konkreten Syntax ab.

Die Parameter haben jeweils einen Namen und einen Typ und optional einen Defaultwert. Das erinnert von der Form her nicht zufällig an die Definition von Variablen in der `def`-Form bzw. an das Binden lokaler Variablen in der `let`-Form. Wir werden noch sehen, dass Funktionsparameter in einem neuen lokalen Scope gebunden werden. Deshalb behandeln wir die Parameter wie (lokale) Variablen und nutzen `VarDecl` für die Modellierung der Parameter.

Der Körper der Funktion bildet einen neuen lokalen Scope, in dem die Statements der Funktion ausgeführt werden sollen. In Sprachen wie Java oder C++ sieht man das schön: In Java und C++ bilden die geschweiften Klammern eines Funktionskörpers einen Block. Damit wir das uniform behandeln und uns Sonderfälle ersparen können, nutzen wir hier das bereits bekannte `BlockStmt` mit einer Liste von Statements.

###### Funktionsaufrufe

Die `CallExpr` entspricht direkt der Regel in der konkreten Syntax. Wir haben einen "Callee", also einen Ausdruck, der ausgewertet eine Funktion ergeben muss. Zusätzlich haben wir eine Liste mit Ausdrücken, deren Werte an die jeweiligen Funktionsparameter gebunden werden müssen. Diese Liste kann leer sein. Benannte Argumente kennt Lispy nicht.

###### Funktionstyp

Wir ergänzen einen `VoidType`, den wir intern über die Möglichkeiten der Hostsprache (Java) realisieren. Für den Funktionstyp kapseln wir die Liste der Typen der Funktionsparameter (kann leer sein) und den Rückgabetyp der Funktion.

Der `VoidType` ist vor allem für die Rückgabetypen von Funktionen gedacht. Als Parametertyp oder als Typ für Variablen macht dieser Typ nicht viel Sinn (wäre aber erlaubt).

> [!IMPORTANT]
>
> ###### Designentscheidung: Defaultparameter für Closures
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

##### L-Fun: Erweiterung der Pipeline für L-Fun

-   `class LispyAstBuilderLfun extends LispyAstBuilderLif`
-   `class NameResolverLfun extends NameResolverLif`
-   `class TypeCheckerLfun extends TypeCheckerLif`
-   `class InterpreterLfun extends InterpreterLif`

<!-- -->

-   Ergänzen von:
    -   Funktionsdeklaration `FunDecl`
    -   Return `ReturnStmt`
    -   Funktionsaufruf `CallExpr`

Die Erweiterung des AST-Builders ist diesmal einfach und bleibt als Fingerübung. Auf die Ergänzungen im Nameresolver, Typechecker und Interpreter gehen wir in der Folgelektion [L-Fun: Benutzerdefinierte Funktionen](#id-f35bd010b261e482dccf005b4e13b6ada89e6460) näher ein. Die für native Funktionen notwendigen Änderungen schauen wir uns in der Lektion [L-Fun: Eingebaute Funktionen (builtins)](#id-d43ede5eb113949b2708f90d8eb0058561ddb19c) genauer an.

##### Wrap-up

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

<a id="id-f35bd010b261e482dccf005b4e13b6ada89e6460"></a>

#### L-Fun: Benutzerdefinierte Funktionen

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

##### Funktionen: Von der Eingabe zum AST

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
    -   Native Funktionen wie `print()` sollen unterstützt werden -\> siehe [L-Fun: Eingebaute Funktionen (builtins)](#id-d43ede5eb113949b2708f90d8eb0058561ddb19c)

<!-- -->

-   Interessant, aber hier nicht betrachtet:
    -   Keine benannten Argumente
    -   Ausdrücke für Defaultparameter können sich nicht auf andere Parameter beziehen (Das ist ohnehin kein guter Programmier-Stil!)
    -   Prüfen, dass alle Kontrollflusswege durch eine nicht-`void`-Funktion ein passendes `return` haben
    -   Keine Vorwärtsdeklaration (stattdessen Hoisting, s.o.)
    -   Keine Tail-Call-Optimierung notwendig
    -   Environments dürfen veränderlich sein (auch die "gefangenen" Environments als Definitions-Scope)

##### Interpretation einer Funktionsdeklaration

Für die Verarbeitung einer Funktionsdeklaration im Interpreter brauchen wir einen neuen Wert, der die Laufzeitrepräsentation einer Funktion ausdrückt: `FunVal`. Diesen Wert speichern wir unter dem Funktionsnamen im aktuellen Environment, und beim Aufruf müssen wir mit diesem Wert die Funktion ausführen können. Dazu brauchen wir die Liste der Parameter (inkl. ihres ggf. vorhandenen Ausdruck für den Defaultwert) sowie die Statements aus dem Funktionskörper. Außerdem brauchen wir das aktuelle Environment - in der Funktion (und auch den Defaultausdrücken der Parameter) kann es ja Bezüge auf die zum Definitionszeitpunkt sichtbaren Namen geben.

In Vorgriff auf die [*builtin* Funktionen](#id-d43ede5eb113949b2708f90d8eb0058561ddb19c) legen wir ein gemeinsames Interface `Callable` an, welches ein `Value` ist.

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

##### Interpretation eines Funktionsaufrufs: Callee und Argumente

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

##### Interpretation eines Funktionsaufrufs: apply()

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

##### Umgang mit Rückgabewerten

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

##### Spiegeln der Scope-Kette im Nameresolver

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

##### Typechecker: Prüfen von Return nur in Funktionen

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

##### Hoisting von Funktionen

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

##### Typechecker: Details zum Funktionsaufruf, Defaultparameter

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

##### Defaultwerte im Interpreter für Funktionen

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

##### Wrap-Up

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

<a id="id-d43ede5eb113949b2708f90d8eb0058561ddb19c"></a>

#### L-Fun: Eingebaute Funktionen (builtins)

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

##### Im Interpreter eingebaute Funktionen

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

##### Modellierung von Builtins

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
> ###### Exkurs für Interessierte
>
> ####### Erinnerung: Funktionales Interface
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
> ####### Designentscheidung: Eigenes Interface oder JDK-Interface?
>
> Das `NativeFunVal` braucht eigentlich nicht unbedingt ein eigenes Interface. Wir könnten auch einfach das bereits in Java vorhandene `Function<T, R>: R apply(T t)` einsetzen.
>
> Durch unser selbst definiertes Interface können wir diesen Typ zu einem `Callable`, also einem `Value`, machen und die Integration in den Interpreter wird lesbarer.
>
> Letztlich ist das eine Designentscheidung, die hier zugunsten des selbstdefinierten Typs gefallen ist.

##### Beispiel: Implementierung der 'print()'-Funktion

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

##### Semantische Analyse: Wir brauchen einen künstlichen AST-Knoten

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

##### Laufzeit: Wir brauchen ein künstliches Callable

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

##### Interpreter: Anpassen des Funktionsaufrufs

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

Den Fall `case NativeFunVal nf -> nf.apply(as);` hatten wir bereits in [L-Fun: Benutzerdefinierte Funktionen](#id-f35bd010b261e482dccf005b4e13b6ada89e6460) gesehen, aber erstmal ignoriert. Jetzt nutzen wir diesen Zweig.

Das `NativeFunVal nf` hat ja die Signatur `Value apply(List<Value>)`. Wir rufen hier also einfach nur die in `nf` gespeicherte Implementierung über `apply()` auf und übergeben die Liste der bereits ausgewerteten Argumente.

Da die Implementierung in der Hostsprache erfolgt (Lambda-Ausdruck, Methodenreferenz, ...) und direkt auf den übergebenen Werten in der Java-VM läuft, brauchen wir im Interpreter keine Environments auf- und abbauen und Parameter binden und Statements (wir haben gar keine) ausführen ...

> [!TIP]
>
> ###### Designentscheidung
>
> Im ([Nystrom 2021](#ref-Nystrom2021)) wird das etwas anders gemacht: Dort wird ein gemeinsames Interface für benutzerdefinierte Funktionen und Builtins mit einer `apply()`-Methode definiert. Der Interpreter macht selbst keine aktive Fallunterscheidung. Diese passiert in den implementierenden Klassen für das `FunVal`. Allerdings müssen diese dann auch die Environments auf- und abbauen und die Parameter binden - d.h. hier muss der **Interpreter als Argument** mitgegeben werden und **Kernfunktionalität des Interpreters** (Felder: aktuelles Environment `env`, Methoden `exec()`, `eval()`, ...) müssen **von außen sichtbar** sein. Das erscheint aus SWE-Sicht irgendwie nicht besonders attraktiv.
>
> Deshalb hier der Weg andersherum: Der Interpreter unterscheidet, ob benutzerdefinierte Funktion oder Builtin. Benutzerdefinierte Funktionen werden vom Interpreter ausgeführt. Native Funktionen führen ihre Implementierung selbst aus.
>
> So muss der Interpreter nicht als Argument an jede native Funktion weitergereicht werden. Dafür unterscheidet der Interpreter beim Aufruf explizit die beiden Funktionsarten.

##### Ein BuiltinFunDef - zwei Zeitpunkte, zwei Repräsentationen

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

##### Einbindung in die Pipeline: Funktionsdeklaration und Funktionsaufruf

###### Semantische Analyse:

-   `FunDecl`:
    -   Name plus AST-Knoten wird im Scope gebunden;
    -   Namen und Typen werden geprüft: Die Signatur wird geprüft, die Parameter werden für den Funktionskörper gebunden und der Funktionskörper wird analysiert.
-   `CallExpr`:
    -   Der Nameresolver löst den Namen auf: `FunDecl`-AST-Knoten gefunden plus Tiefeninformation.
    -   Der Typechecker prüft den Typ des Aufrufausdrucks sowie Anzahl und Typen der Argumente.

###### Runtime:

-   `FunDecl`: Eine Funktionsdeklaration erzeugt einen Funktionswert im Environment -\> Name plus `FunVal` wird im Environment definiert.
-   `CallExpr`: Ein Aufruf wertet die aufrufbare Funktion und die Argumente aus und führt die passende Implementierung aus -\> Name wird im Environment gesucht, Argumente werden evaluiert
    -   `FunVal` gefunden: Parameter werden als Namen plus Wert im Kind-Environment definiert, Statements im Funktionskörper werden ausgeführt
    -   `NativeFunVal` gefunden: Aufruf der Methode `appy()` mit den evaluierten Argumentwerten

###### Builtin-Funktionen: Funktionsdeklaration `FunDecl` und Funktionsaufruf `CallExpr`

-   Semantische Analyse:
    -   Vor der Namensauflösung wird die Signatur als künstliches `FunDecl` im globalen Scope eingetragen.
    -   Ein Funktionsaufruf wird anschließend wie ein normaler Funktionsaufruf geprüft.
-   Runtime:
    -   Vor der Ausführung wird der native Funktionswert als `NativeFunVal` im globalen Environment eingetragen.
    -   Zur Laufzeit unterscheidet der Interpreter zwischen benutzerdefinierten und nativen Funktionswerten.

###### Resultierende Pipeline für L-Fun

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

##### Wrap-up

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

<a id="id-9c944ada9855c942abb3b2e7edfee3f4884c40a3"></a>

### Sprache L-Class: Klassen (Felder, Methoden, Objekte)

##### Inhalte

-   konkrete Syntax (Grammatik), abstrakte Syntax (AST)
-   Klassen als Environment für Methoden, Instanzen als Environment für Felder, Auflöse-Strategien
-   ResolverLClass, TypeCheckerLClass, InterpreterLClass

<a id="id-9af2bf218266c671f8fa2a9dc963204fb10ddc42"></a>

#### L-Class: Überblick, Syntax und AST

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🎯 TL;DR</strong></summary>
>
> L-Class erweitert Lispy um Klassen mit Feldern und Methoden. Eine Klasse wird mit `defc` definiert; ihre Felder sind `VarDecl` ohne Initialisierungsausdruck und ihre Methoden verwenden die bereits bekannte Form `defn`. Alle Member sind öffentlich zugänglich, und innerhalb einer Klasse müssen ihre Namen eindeutig sein.
>
> Eine Variablendefinition wie `(def p : Point)` erzeugt eine neue Instanz der Klasse. Dabei erhält jedes Feld den für seinen Typ festgelegten Defaultwert. Mit `(object Point (x 10))` lässt sich ebenfalls eine Instanz erzeugen; angegebene Felder erhalten die Werte ihrer Initialisierungsausdrücke, fehlende Felder ihre Defaultwerte.
>
> Der Ausdruck `(. p x)` liest ein Feld. Der Ausdruck `(. p m)` liefert dagegen einen an `p` gebundenen Methodenwert, den `((. p m))` aufruft. Innerhalb einer Methode erfolgt der Zugriff auf Member ausdrücklich über `this`, etwa mit `(. this x)`; ein bloßes `x` wird wie bisher als lexikalischer Name behandelt.
>
> Die konkrete Syntax erhält Regeln für Klassendefinitionen, Memberzugriffe, Objekterzeugung und Klassentypen. Im AST werden dafür insbesondere `ClassDecl`, `ClassType`, `ObjectExpr`, `ThisExpr` und `MemberAccessExpr` ergänzt. Ein Methodenaufruf benötigt keinen eigenen AST-Knoten: Er kombiniert einen `MemberAccessExpr` mit dem bereits vorhandenen `CallExpr`.
>
> </details>

##### L-Class: Definition von Klassen

Mit L-Class erweitern wir unser Lispy um Klassen.

Klassen gruppieren Daten ("Felder" oder "Attribute" genannt) und Funktionen auf diesen Daten ("Methoden" genannt). Felder und Methoden fasst man oft unter dem Namen "Member" zusammen.

> [!TIP]
>
> ###### Designentscheidung: Alles "public"
>
> In der Regel kommen noch Sichtbarkeiten hinzu, d.h. Member können beispielsweise "private" (von außerhalb nicht zugreifbar) sein oder "public" (entsprechend gekennzeichnete Member sind von außen zugreifbar).
>
> Bei uns in Lispy (und in Mini-C++) wird **alles "public"** sein, weshalb wir in Lispy auf eine entsprechende Auszeichnung verzichten. In Mini-C++ nutzen wir an einigen Stellen das Keyword `public`, um kompatibel mit dem echten C++ zu bleiben. In beiden Sprachen wird damit in der Toolchain einiges deutlich einfacher.

Mit dem Keyword `defc` können wir Klassen definieren:

``` clojure
(defc Point
    (def x : int)
    (defn m () : int (return 11)))
```

Über die Form `defc` definieren wir Klassen. Eine Klasse hat einen Namen und kann mehrere Felder und Methoden kapseln (muss aber nicht). Felder werden syntaktisch in Lispy über eine `VarDecl` **ohne Initialisierungsausdruck** modelliert. Für Methoden verwenden wir in Lispy die bereits vorhandenen Funktionsdefinitionen `FunDecl` noch einmal. Spezielle Sichtbarkeitsbezeichner gibt es in Lispy nicht, alles ist von außen sichtbar und aufrufbar.

Feldnamen müssen eindeutig sein. Methoden können in Lispy nicht überladen werden, d.h. die Funktionsnamen müssen ebenfalls eindeutig sein. Es wird zwischen Feldern und Methoden unterschieden, dennoch darf derselbe Name nicht sowohl für ein Feld als auch für eine Methode verwendet werden.

Im Beispiel ist `Point` eine Klasse mit einem Feld `x` (Integer) und einer Methode `m()`, die keine Parameter hat und einen Integerwert zurückliefert.

> [!IMPORTANT]
>
> ###### Designentscheidung: Eindeutige Membernamen
>
> In Lispy müssen Member eindeutig am Namen erkannt werden können. Es darf also keine doppelten Namen geben, d.h. insbesondere kein Überladen von Methoden, und es kann kein Feld mit dem gleichen Namen wie eine Methode (und umgekehrt) geben.
>
> Das erleichtert das Handling später deutlich ...
>
> ###### Designentscheidung: Keine Initialisierung für Felder
>
> In Lispy (und in Mini-C++) verzichten wir auf Initialisierungsausdrücke für Felder.
>
> Dadurch ist die Initialisierung etwas umständlicher, wenn man andere Werte als die Defaultwerte nutzen möchte: In Lispy muss man die `(object ...)`-Form (s.u.) bei der Objekterzeugung nutzen. In Mini-C++ existiert Zuweisung und man kann die Felder nach der Objekterzeugung einzeln nach Wunsch zuweisen.
>
> Aber es erspart auch einiges Kopfzerbrechen, in welchem Scope ein Initialisierungsausdruck nun ausgewertet werden muss. Vor allem später in L-Inherit, wo wir auch Felder der Basisklasse über Vererbung berücksichtigen müssen.
>
> ###### Designentscheidung: Felder nicht vom selben Klassentyp
>
> In Lispy (und in Mini-C++) dürfen Felder nicht den Typ der Klasse haben, in der sie definiert werden.
>
> Wir haben nur den (impliziten) Defaultkonstruktor, der für jeden Typ den Defaultwert berechnet. Wenn das für ein Feld mit dem Klassentyp passieren würde, würden wir in eine Endlosschleife geraten:
>
> ``` clojure
> (defc Point
>     (def x : Point))
> ```
>
> Wenn hier für `x` der Defaultwert berechnet wird, muss ein `Point` erzeugt werden. Dazu muss dort ein `x` initialisiert werden, was einen `Point` braucht ...
>
> Deshalb verbieten wir das in unserer Sprache. Der Typchecker muss das später prüfen (dafür sparen wir uns das Hantieren mit der Rekursion).
>
> **Hinweis**: Damit haben wir nur unmittelbare Rekursion abgedeckt. Eine Rekursion über gegenseitige Referenz wie in
>
> ``` clojure
> (defc A
>     (def x : B))
>
> (defc B
>     (def x : A))
> ```
>
> ist mit diesem Beispiel aber nicht abgedeckt. Da wir in Lispy aber für Klassen weder Forwärtsdeklaration noch Hoisting einbauen, kann dieser Fall in der Praxis nicht vorkommen: Wenn die Definition von Klasse `A` verarbeitet/geprüft wird, ist `B` noch nicht bekannt ...

##### L-Class: Instanzen von Klassen erzeugen (Konstruktoraufruf)

Klassen sind zunächst nur Strukturen mit Feldern und Methoden. Wir erzeugen Objekte und nutzen die Klassenstruktur als "Schablone", d.h. ein Objekt hat die in der Klasse angegebenen Felder und kennt die in der Klasse definierten Methoden.

``` clojure
(defc Point
    (def x : int)
    (defn m () : int (return 11)))


(def p : Point)     ;; Variable vom Typ Point - Konstruktoraufruf
(. p x)             ;; Zugriff auf das Feld x
((. p m))           ;; Aufruf der Methode m()
```

###### Konstruktor: Defaultkonstruktor vom System (Interpreter)

Unsere Beispielklasse `Point` hat ein Feld `x` sowie eine Methode `m()`. Um eine Instanz dieser Klasse zu erzeugen, reicht es, eine Variable mit diesem Typ anzulegen: `p` ist eine Variable vom Typ `Point`. Dabei wird der **parameterlose Defaultkonstruktor** aufgerufen - dieser wird **automatisch** von unserem **Laufzeitsystem (Interpreter) bereitgestellt** und initialisiert jedes Feld mit dem zum Typ passenden Defaultwert.

> [!TIP]
>
> ####### So ähnlich funktioniert das im echten C++ auch
>
> ``` cpp
> Point p;
> ```
>
> Dabei wird der parameterlose Konstruktor für `Point` verwendet. Wenn in `Point` kein solcher Konstruktor definiert wurde, wird C++ einen impliziten Defaultkonstruktor verwenden. Dabei werden Felder mit Klassentypen durch den Aufruf ihres parameterlosen Konstruktors initialisiert; für einfache Felder wie `int x` gibt es in C++ keinen definierten Defaultwert, d.h. diese erhalten dadurch bei dieser Form der Deklaration jedoch nicht automatisch den Wert 0.
>
> Lispy legt dagegen für **jeden** Feldtyp einen definierten Defaultwert fest.
>
> Es gibt in C++ noch viele weitere Formen, Konstruktoren zu definieren und aufzurufen. Zur Vereinfachung lassen wir es in Mini-C++ bei dieser einfachen Variante.

> [!TIP]
>
> ####### Defaultwert bei Funktionstypen
>
> Da Felder Funktionstypen haben dürfen, kann `(def p : Point)` auch ein Funktionsfeld ohne explizite Initialisierung erzeugen. Welchen Wert bekommt es?
>
> In L-Fun hatten wir definiert:
>
> ``` java
> // InterpreterLfun
> @Override
> protected Value defaultFor(Type t) {
>     if (t == BuiltinType.VOID) return UnitVal.UNIT;
>     if (t instanceof FunType ft) return (NativeFunVal) _ -> defaultFor(ft.type());
>     return super.defaultFor(t);
> }
> ```
>
> Felder mit Funktionstypen bekommen also eine als Lambda-Ausdruck formulierte native Funktion, die alle Parameter "schluckt", nichts tut und den Defaultwert für den Rückgabetyp zurückliefert.

> [!IMPORTANT]
>
> ###### Designentscheidung: Kein "new"
>
> In Lispy gibt es kein `new` wie in Java oder anderen objektorientierten Sprachen. Mit `(def p : Point)` wird eine neue Instanz von `Point` angelegt (mit Defaultwerten). Für andere Initialisierungen haben wir in Lispy die `(object ...)`-Form (s.u.).
>
> In C++ gibt es zwar ein `new`, und das ruft auch den jeweiligen Konstruktor auf. Aber es macht noch **mehr**: Es reserviert Speicher auf dem Heap (normalerweise leben die Objekte/Variablen wie `Point p;` auf dem Stack) und legt das neue Objekt dort an. Es kommt dann ein **Pointer** auf das Objekt zurück ... Wer von Java kommt: `new` ist hier ein "*falscher Freund*"!

###### Zugriff auf Felder und Methoden

Jedes Objekt übernimmt die Struktur der Klasse. Es bekommt eine Liste mit Feldern, die in der Klasse deklariert sind, und es kennt die Methoden, wie sie in der Klasse deklariert sind.

Für den Zugriff nutzt man den `.`-Operator:

-   `(. p x)` greift auf das Feld `x` im Objekt `p` zu
-   `(. p m)` liefert die parameterlose Methode `m` aus der Klasse `Point` zurück
-   `((. p m))` ruft die parameterlose Methode `m` aus der Klasse `Point` auf dem Objekt `p` auf

Objekte haben also die in der Klasse definierte Struktur (Felder) und API (Methoden). Gleichzeitig bilden sie eine Art Namensraum um die Felder und Methoden herum. Jedes Objekt bekommt seinen eigenen Satz an Feldern, während die Methoden nur einmal pro Klasse existieren müssen.

Über Objekte kann man also komplexere Zustände modellieren.

> [!TIP]
>
> In (Mini-) C++ wären das `p.x` bzw. `p.m()` (Feldzugriff bzw. Methodenaufruf). `(. p m)` lässt sich nicht direkt nachbauen.

##### L-Class: Zugriff auf Member in Methoden und äußere Namen

Klassen bilden ihren eigenen Namensraum mit eigenen Regeln für die Namensauflösung. Dies wird insbesondere bei L-Inherit (Vererbung) eine wichtige Rolle spielen.

Deshalb werden **Member nicht lexikalisch** aufgelöst.

``` clojure
(def y : int 9)

(defc Point
    (def x : int)
    (def y : int)
    (defn sum () : int
        (return (+ (. this x) y))))

(def p : Point)
((. p sum))
```

Für den Zugriff auf Member **innerhalb** von Methoden gibt es das Keyword `this`. Damit wird das **eigene Objekt** referenziert, d.h. zum Zugriff auf ein Feld `x` braucht man entsprechend `(. this x)`. Das funktioniert analog auch mit Methoden. Der Name `this` wird im Methodenkörper als besondere Bindung bereitgestellt. Welches Member `(. this x)` bezeichnet, wird dagegen über den Typ beziehungsweise die Klasse des Objekts bestimmt - nicht durch die gewöhnliche lexikalische Suche nach einer Variablen namens `x`.

Den Zugriff über das spezielle Keyword `this` nennt man auch "qualifiziert".

Nicht qualifizierte Namen, etwa das `y` in der Methode `sum()`, wird normal lexikalisch aufgelöst. Hier wird also **nicht** das Feld `y` gefunden, sondern nach einem Namen `y` im umgebenden Scope gesucht.

Die Verwendung von `this` außerhalb von Methoden-Scopes macht keinen Sinn und muss vom Typechecker geprüft werden.

> [!TIP]
>
> ###### Designentscheidung: Memberzugriff immer qualifiziert
>
> In Sprachen wie Java und C++ gibt es ebenfalls das `this`, mit unterschiedlicher Syntax: Java hat `this.x`, in C++ wäre es `this->x`. Damit greift man wie in Lispy und Mini-C++ auf die Member der Klasse zu.
>
> Allerdings gibt es komplexere Auflöseregeln: Für unqualifizierte Namen in Methodenkörpern wird oft zunächst lokal im Methodenkörper gesucht, dann in der Klasse und erst dann im Definitionsscope der Klasse (und ggf. weiter aufwärts in der Scope-Hierarchie).
>
> Wir sparen in Lispy und Mini-C++ diese Unterscheidung und machen uns damit das Tooling einfacher: In einer Methode bedeutet
>
> -   `x`: Zugriff auf eine Variable `x`. Diese muss entweder lokal in der Methode oder im Scope, in dem die Klasse definiert wurde (und ggf. aufwärts in der Scope-Hierarchie), sichtbar sein. Kein Zugriff auf Feld gleichen Names (sofern existent).
> -   `(m)`: Aufruf einer Funktion `m()`. Diese muss entweder lokal in der Methode oder im Scope, in dem die Klasse definiert wurde (und ggf. aufwärts in der Scope-Hierarchie), sichtbar sein. Kein Aufruf einer Methode gleichen Names (sofern existent).
> -   `(. this x)`: Zugriff auf das Feld `x` der Klasse
> -   `(. this m)` Zugriff auf die Methode `m()` der Klasse
> -   `((. this m))` Aufruf der Methode `m()` der Klasse

##### L-Class: Initialisieren von Objekten

Der Defaultkonstruktor im Interpreter weist jedem Feld einen Defaultwert zu, der für den jeweiligen Typ definiert wurde. Bei `int`-Feldern wäre dies beispielsweise der Wert `0`. Das ist nicht besonders praktisch, weil Lispy keine Zuweisung kennt und man entsprechend Objekte nach ihrer Konstruktion nicht mehr verändern kann.

Hier kommt die `(object ...)`-Form ins Spiel.

``` clojure
(defc Point
    (def x : int)
    (def y : int)
    (defn sum () : int
        (return (+ (. this x) (. this y)))))

(def p : Point (object Point (x 10) (y 2)))
((. p sum))

(+  (. (object Point (y 2))   y)
    (. (object Point (x 10))  y))       ;; 2
```

In Lispy erzeugt die `(object ...)`-Form das angegebene Objekt und initialisiert die angegebenen Felder mit den jeweiligen Ausdrücken. Es müssen nicht alle Felder angegeben werden, die fehlenden Felder werden bei der Objekterzeugung mit ihrem Defaultwert initialisiert. Die `(object ...)`-Form ist eine Expression und kann damit an der Position des Initialisierungsausdrucks bei der Variablendefinition verwendet werden, oder direkt in komplexeren Ausdrücken oder als Defaultwert für Funktionsparameter.

Es gibt folgende Rahmenbedingungen:

-   Es muss mindestens eine Initialisierung (Name, Ausdruck) angegeben werden
-   Es darf keine mehrfachen Initialisierungen geben: `(object Point (y 2) (y 4))` wäre ein Fehler
-   Die verwendeten Namen müssen zu Feldern in der Klasse passen
-   Die Typen der Initialisierungsausdrücke müssen zu den Feldtypen passen

##### L-Class: Gebundene Methoden

Eine Klasse definiert die Struktur: Welche Felder werden gruppiert, welche Methoden gibt es? Ein Objekt vom Typ der Klasse bekommt eine Kopie der Felder, damit es seinen eigenen Zustand verwalten kann (Klassen-Felder kennen Lispy und Mini-C++ nicht).

Die Methoden braucht man aber nicht pro Objekt kopieren, es reicht, wenn diese einmal pro Klasse vorhanden sind. Beim Methodenzugriff `(. p f)` wird eine "bound method" (gebundene Methode) erzeugt: Ein Methodenzugriff liefert einen Funktionswert, der das empfangende Objekt als `this` festhält.

``` clojure
(defc Point
    (def x : int)
    (defn f () : int (return (. this x))))

(def p : Point (object Point (x 7)))
(def foo : (() -> int) (. p f))

(def q : Point (object Point (x 42)))
(def bar : (() -> int) (. q f))

;; (foo) == ((. p f)), (bar) == ((. q f))
(+ (foo) (bar))
```

                       +-----------------------------------------+
                       | Global Environment                      |
                       | Point -> ClassVal {x} {f}               |
                       | p     -> InstanceVal P  {x = 7}         |
                       | q     -> InstanceVal Q  {x = 42}        |
                       | foo   -> gebundene Methode (f, P)       |
                       | bar   -> gebundene Methode (f, Q)       |
                       +-----------------------------------------+
                              ^                            ^
                              |                            |
                Closure-Env der Methode f        Closure-Env der Methode f
                              |                            |
                   +---------------------+      +---------------------+
                   | foo: This-Scope     |      | bar: This-Scope     |
                   | this -> P           |      | this -> Q           |
                   +---------------------+      +---------------------+
                              ^                            ^
                              |                            |
                   +---------------------+      +---------------------+
                   | Aufruf von (foo)    |      | Aufruf von (bar)    |
                   | Param Scope         |      | Param Scope         |
                   | (keine Parameter)   |      | (keine Parameter)   |
                   +---------------------+      +---------------------+
                              ^                            ^
                              |                            |
                   +---------------------+      +---------------------+
                   | Body Scope von f    |      | Body Scope von f    |
                   | (. this x) -> 7     |      | (. this x) -> 42    |
                   +---------------------+      +---------------------+

                                  (+ 7 42) -> 49

Die Klasse `Point` hat das Feld `x` und die Methode `f()`.

Bei der Erzeugung von `p` wird die Feldliste kopiert und in `p` das `x` mit dem Wert `7` initialisiert. Analog für `q`, hier bekommt das lokale `x` den Wert `42`.

Die Objekte brauchen aber keine Kopie der Methoden! Es reicht, wenn sie ihre Klasse kennen. Für den Methodenzugriff `(. p f)` schaut man in der Klasse von `p`, also `Point`, nach und sucht dort nach der Methode `f()`. Wir kennen seit L-Fun die Interpretation von Funktionen - und Methoden sind zunächst nichts anderes als einfache Funktionen. D.h. wir können die gefundene Methode dann im Wesentlichen so interpretieren, wie wir es in L-Fun gewohnt sind.

Damit dabei aber der Zugriff auf `this` im Methodenkörper klappt, müssen wir zur Laufzeit wissen, was `this` bedeutet: Es bezieht sich ja auf unser Objekt `p` bei `(. p f)` bzw. auf das Objekt `q` bei `(. q f)` ...

Dazu wird nach dem Finden der Methode in der Klasse `Point` ein Funktionswert erzeugt, der das empfangende Objekt als `this` festhält und diese neue Funktion als "gebundene Methode" zurückgeliefert.

Wenn bei der Ausführung der gebundenen Methoden das `(. this x)` auftaucht, wird es lexikalisch aufgelöst. Damit hat man das jeweilige aufrufende Objekt, und kann dort in diesem Objekt das Feld `x` nachschlagen.

Damit kann man die gebundenen Methoden nahezu beliebig in Lispy herumreichen und zu einer späteren Zeit aufrufen. (**In C++ geht das leider nicht so einfach.**) Beispielsweise wurden oben zwei Variablen `foo` und `bar` definiert und als Werte wurden die gebundenen Methoden zugewiesen. Damit kann man beide Variablen aufrufen und hat in der Wirkung bei `(foo)` den Methodenzugriff `(. p f)` und bei `(bar)` den Methodenaufruf von `((. q f))`.

##### L-Class: Kombination von Funktionen und Klassen

Damit lassen sich in Lispy "wilde" Sachen anstellen:

``` clojure
(defc Point
    (def x : (() -> int))
    (defn f () : (() -> int) (return (. this x))))

(defn wuppie () : int
    (return 42))

(def p : Point (object Point (x wuppie)))

;; (. p x)      ;; wuppie
;; (. p f)      ;; bound method
;; ((. p f))    ;; wuppie
;; (((. p f)))  ;; 42


(def foo : (() -> (() -> int)) (. p f))
((foo))  ;; 42
```

Felder können in Lispy auch einen Funktionstyp haben! `x` in `Point` ist vom Typ einer parameterlosen Funktion, die einen Integer zurückliefert. Die Methode `f()` in `Point` liefert eine solche Funktion zurück, indem es per `this` den Wert des Feldes `x` zurückgibt.

Entsprechend kann man in Lispy bei der Objekterzeugung mit `object` auch eine normale Funktion `wuppie()` als Initialisierung für das Feld `x` wählen.

Interessant sind jetzt die unterschiedlichen Zugriffe:

-   `(. p x)` greift auf das Feld `x` im Objekt `p` zu und liefert die Funktion `wuppie()` zurück.
-   `(. p f)` fragt die Methode `f()` auf dem Objekt `p` ab - `(. ...)` ist ja zunächst nur der Memberzugriff. Es kommt eine an `p` gebundene Methode zurück.
-   `((. p f))` ruft die Methode `f()` auf dem Objekt `p` auf und liefert über die gebundene Methode und `this` den Wert von Feld `x` im Objekt `p` zurück (also wieder die Funktion `wuppie()`)
-   `(((. p f)))` entspricht dem Funktionsaufruf von `wuppie()` und liefert die `42`.

Man sieht die gebundene Methode schön an der Signatur der Variablen `foo`: Sie ist vom Typ `(() -> (() -> int))`. `foo` ist also eine parameterlose Funktion, die eine ebenfalls parameterlose Funktion zurückliefert, die ihrerseits einen Integerwert ergibt. Genau das ist `(. p f)`! Wir greifen über `(. ...)` auf das Member `f` in `p` zu, finden die Methode `f()` in der Klasse `Point`, binden diese an `p` und liefern die damit erzeugte neue Funktion ("gebundene Methode") zurück. Diese neue Funktion ist `(. p f)`, also eine parameterlose Funktion, die beim Aufruf eine parameterlose Funktion erzeugt (nämlich die in `x` für das Objekt `p` gespeicherte Funktion zurückliefert), deren Ergebnis wiederum ein Integerwert ist.

##### L-Class: Konkrete Syntax

Wie immer ergänzen wir die bisherige konkrete Syntax mit den neuen Regeln:

``` ebnf
eform  ::= '(' '+' eform eform+ ')' | '(' '-' eform eform+ ')' | INT
INT    ::= [0-9]+
---
eform  ::= '(' '*' eform eform+ ')' | '(' '/' eform eform+ ')' | '(' '-' eform ')'
---
eform  ::= ID
sform  ::= eform
         | '(' 'def' ID ':' type eform? ')'
         | '(' 'let' '(' ltBdg* ')' sform+ ')'
ltBdg  ::= '(' ID ':' type eform? ')'
type   ::= 'int'
ID     ::= [a-zA-Z][a-zA-Z_0-9]*
---
eform  ::= 'true' | 'false'
eform  ::= '(' '<' eform eform ')' | '(' '>' eform eform ')' | '(' '==' eform eform ')' | '(' '!=' eform eform ')'
sform  ::= '(' 'if' eform sform+ elseb? ')' | '(' 'times' eform '(' ID ')'  sform+ ')'
elseb  ::= '(' 'else' sform+ ')'
type   ::= 'bool'
---
eform  ::= '(' eform eform* ')'
sform  ::= '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
         | '(' 'return' eform ')'
param  ::= '(' ID ':' type eform? ')'
type   ::= 'void' | '(' '(' type* ')' '->' type ')'
---

eform  ::= '(' '.' 'this' ID ')' | '(' '.' eform ID ')'
         | '(' 'object' ID fdInit+ ')'
sform  ::= '(' 'defc' ID member* ')'
member ::= '(' 'def' ID ':' type ')' | '(' 'defn' ID '(' param* ')' ':' type sform+ ')'
fdInit ::= '(' ID eform ')'
type   ::= ID

lclass ::= sform* EOF
```

###### Klassendefinition

Eine Klasse hat einen Namen und eine (ggf. leere) Liste mit Members (Felder und Methoden). Die Definition erfolgt mit der `defc`-Form.

Felder haben in Lispy und Mini-C++ nur einen Namen und einen Typ, aber keinen Initialisierungsausdruck.

Methoden sind in Lispy und Mini-C++ syntaktisch zunächst nur Funktionen, die in einer Klasse definiert werden.

Klassendefinitionen sind Statements (`sform`) und können damit überall auftreten, wo `sform` erlaubt ist. Beispielsweise in einer Funktion:

``` clojure
(defn makeValue () : int
    (defc Local
        (def value : int))
    (def p : Local (object Local (value 23)))
    (return (. p value)))

(makeValue)
```

###### Klassentyp

Der Name einer Klasse bildet einen neuen Typ, d.h. der Name einer Klasse darf an Stellen auftauchen, wo ein Typ erwartet wird.

###### Memberzugriffe

Der Zugriff auf Member erfolgt **innerhalb von Methoden** über `this`: `'(' '.' 'this' ID ')'`. Dabei ist der angegebene Name das gewünschte Member (Feld, Methode) der Klasse.

Für Variablen von einem Klassentyp, etwa `(def p : Point)` erfolgt der Zugriff auf Member ebenfalls über die `(. ...)`-Form: `'(' '.' eform ID ')'`, also beispielsweise `(. p x)`.

Beide Formen sind Expressions, liefern bei der Auswertung also einen Wert.

###### Objektinitialisierung

In Lispy können mit der `(object ...)`-Form neue Objekte erzeugt werden. Dazu muss der Klassenname angegeben werden und eine Folge von Name-/Initialisierungsausdruck-Paaren. Auch diese Form ist eine Expression.

##### L-Class: Abstrakte Syntax

Wir ergänzen für den AST wie gewohnt die abstrakte Syntax:

``` ebnf
Expr   = IntLiteral(Int) | AddExpr(Expr, Expr) | SubExpr(Expr, Expr)
---
Expr   = MulExpr(Expr, Expr) | DivExpr(Expr, Expr)
---
Expr   = VarExpr(String)
Stmt   = ExprStmt(Expr) | VarDecl(String, Type, Expr?) | BlockStmt([Stmt])
Type   = IntType
---
Expr   = BoolLiteral(Bool) | LessThanExpr(Expr, Expr) | GreaterThanExpr(Expr, Expr) | EqualsExpr(Expr, Expr) | NotEqualsExpr(Expr, Expr)
Stmt   = IfStmt(Expr, BlockStmt, BlockStmt) | TimesStmt(Expr, String, BlockStmt)
Type   = BoolType
---
Expr   = CallExpr(Expr, [Expr])
Stmt   = ReturnStmt(Expr) | FunDecl(String, Type, [VarDecl], BlockStmt)
Type   = VoidType | FunType([Type], Type)
---

Expr   = MemberAccessExpr(Expr, String) | ThisExpr()
Expr   = ObjectExpr(ClassType, [(String, Expr)])  // L-Class only
Stmt   = ClassDecl(String, [VarDecl], [FunDecl])
Type   = ClassType(String)

Lclass = [Stmt]
```

###### Klassendefinition

Für die Klassendefinition erzeugen wir uns ein `ClassDecl`-Statement. Dieses kennt den Namen der Klasse.

Die Felder modellieren wir im AST als Liste von `VarDecl`, letztlich sind Felder nur Variablen in einer Klasse. Der Parser prüft über die Grammatik, dass es keine Initialisierungsausdrücke gab.

Die Methoden bilden wir im AST als Liste von Funktionen ab.

###### Klassentyp

Der Name einer Klasse bildet einen neuen Typ. Der Parser "weiß", wo in der Eingabe ein Typ erwartet wird. Wenn dies ein Name (`ID`) ist, kann der Parser jetzt den `ClassType`-Knoten im AST einbauen und den Namen festhalten. Für die bisher verwendeten eingebauten Typen wie `int` ändert sich dadurch nichts.

###### Memberzugriffe

Wir definieren `this` als eigene Expression, die `ThisExpr`. Damit können wir dann den Memberzugriff uniform als `MemberAccessExpr(Expr, String)` definieren. Die `Expr` ist ein Ausdruck, der dann `this` oder `p` ergeben könnte (also das Objekt), und der String ist der Membername.

Damit können wir auf Felder zugreifen: `(. p x)` ist `MemberAccessExpr(VarExpr("p"), "x")`, `(. this x)` wäre im AST eine `MemberAccessExpr(ThisExpr, "x")`.

Der Zugriff auf Methoden ist prinzipiell damit ebenfalls abgebildet. Bei der Auswertung der `MemberAccessExpr` kommt dann etwas zurück, was **aufgerufen** werden kann. In der Regel hat deshalb man für einen Aufruf einer parameterlosen Methode wie `((. p f))` den Knoten `CallExpr(MemberAccessExpr(VarExpr("p"), "f"), [])` im AST.

> [!TIP]
>
> ####### Anmerkung zu "this": konkrete vs. abstrakte Syntax
>
> In der konkreten Syntax haben wir formuliert `eform ::= '(' '.' 'this' ID ')'`. Damit darf syntaktisch ein `this` nur innerhalb einer Dot-Expression vorkommen.
>
> Im AST heben wir mit `Expr = ThisExpr()` das `this` auf die Ebene einer eigenständigen Expression, die auch außerhalb einer Dot-Expression (im AST als `MemberAccessExpr`) vorkommen *könnte*.
>
> Dieser scheinbare Widerspruch birgt aber Vorteile.
>
> Prinzipiell könnten wir auch in der konkreten Syntax `this` als eigenständige Expression formulieren. Dann müssten wir später noch stärker prüfen, wo überall `this` verwendet wurde - es ist ja nur im Methoden-Scope erlaubt und macht auch nur in Dot-Expressions Sinn. Durch die Einschränkung `eform ::= '(' '.' 'this' ID ')'` haben wir bereits im Parser geprüft, dass es `this` zumindest nur in einer Dot-Expression vorkommt - alles andere würde der Parser zurückweisen. Die Verwendung im Methoden-Scope ist über Syntax-Regeln nur schlecht zu beschreiben, weshalb wir diese Prüfung dem Typechecker überlassen.
>
> Damit kann nach dem Parser die scheinbar freie `ThisExpr` eben nicht überall auftauchen, wo `Expr` erlaubt ist, sondern praktisch nur als Receiver in einer `MemberAccessExpr`. Damit ersparen wir uns "Verrenkungen" bei der Definition von `MemberAccessExpr` und können als Receiver einfach `Expr` setzen.

###### Objektinitialisierung

Für die `(object ...)`-Form definieren wir die neue `ObjectExpr`. Diese speichert den angegebenen Klassentyp sowie eine Liste mit Name-/Ausdruck-Paaren für die Feldinitialisierung.

##### L-Class: Erweiterung der Pipeline für L-Class

-   ANTLR-Grammatik ergänzen
-   `class LispyAstBuilderLclass extends LispyAstBuilderLfun` plus neue AST-Klassen
-   `class NameResolverLclass extends NameResolverLfun`
-   `class TypeCheckerLclass extends TypeCheckerLfun`
-   `class InterpreterLclass extends InterpreterLfun`

##### Wrap-up

-   `defc` bündelt Felder und Methoden
-   `(def p : Point)` erzeugt eine Instanz (Defaultwerte)
-   `(object Point (x 10))` erzeugt eine Instanz und setzt angegebene Felder (übrige Felder behalten Defaultwerte)
-   `(. p x)` liest ein Feld
-   `(. p m)` liefert eine an `p` gebundene Methode
-   `((. p m))` ruft gebundene Methode auf
-   innerhalb der Methode bezeichnet `this` das gebundene Objekt
-   AST kombiniert für Methodenaufrufe `MemberAccessExpr` und `CallExpr`.

> [!TIP]
>
> <details open>
> <summary><strong>📖 Zum Nachlesen</strong></summary>
>
> In ([Nystrom 2021](#ref-Nystrom2021)) kann man in Kapitel 12 "Classes" nachlesen. Wir werden allerdings einige Stellen etwas anders handhaben als im Buch.
>
> </details>

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: Ich kann Klasse, Instanz, Feld und Methode anhand eines Lispy-Beispiels voneinander unterscheiden.
> -   k2: Ich kann erklären, warum `(. p m)` einen Methodenwert liefert, während `((. p m))` die Methode aufruft.
> -   k2: Ich kann erklären, warum `x` und `(. this x)` innerhalb einer Methode unterschiedliche Namen beziehungsweise Member bezeichnen können.
> -   k3: Ich kann für kurze Programme die Feldwerte nach einer Defaultkonstruktion oder einer `(object ...)`-Initialisierung bestimmen.
> -   k3: Ich kann Klassendefinitionen, Objekterzeugungen und Memberzugriffe den vorgesehenen AST-Knoten zuordnen.
> -   k4: Ich kann an einer gegebenen Klassen- und Objekterzeugung prüfen, ob Membernamen und Feldinitialisierungen die Sprachregeln von L-Class erfüllen.
>
> </details>

> [!IMPORTANT]
>
> <details open>
> <summary><strong>🏅 Challenges</strong></summary>
>
> **Ein Zeichen mehr - ein anderer Wert**
>
> Gegeben sei:
>
> ``` clojure
> (defc Counter
>     (def n : int)
>     (defn read () : int
>         (return (. this n))))
>
> (def c : Counter (object Counter (n 8)))
> ```
>
> Ordnen Sie `(. c n)`, `(. c read)` und `((. c read))` jeweils zu: Feldwert, gebundener Methodenwert oder Ergebnis eines Methodenaufrufs. Welche der drei Formen hat/haben den Wert `8`? Skizzieren Sie für `((. c read))` die äußersten AST-Knoten.
>
> **Gleichnamig, aber nicht dasselbe**
>
> Gegeben sei:
>
> ``` clojure
> (def x : int 100)
>
> (defc Box
>     (def x : int)
>     (defn value () : int
>         (return (+ x (. this x)))))
>
> (def b : Box (object Box (x 7)))
> ((. b value))
> ```
>
> Welche beiden Werte gehen in die Addition ein, und welches Ergebnis entsteht? Ändern Sie nur den Rückgabeausdruck so, dass ausschließlich das Feld `x` der Instanz zweimal addiert wird. Erklären Sie dabei den Unterschied zwischen dem bloßen Namen `x` und `(. this x)`.
>
> **Konkrete Syntax und AST aufeinander abstimmen**
>
> Die AST-Regeln enthalten `ThisExpr()` und `MemberAccessExpr(Expr, String)`. Die konkrete Grammatik enthält dagegen als Sonderfall `'(' '.' 'this' ID ')'`.
>
> Diskutieren Sie zwei Möglichkeiten: Soll `this` eine eigenständige Expression sein, oder darf es ausschließlich innerhalb dieses Memberzugriffs vorkommen? Welche konkrete Grammatikregel beziehungsweise welche Aufgabe für den AST-Builder folgt aus Ihrer Entscheidung? Zeigen Sie anschließend den AST für `(. this x)`.
>
> </details>

<a id="id-bf0a1c0d3dcb0ca49b13664e2ead35681c78ceb3"></a>

#### L-Class: Semantische Analyse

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

##### Klassen: Von der Eingabe zum AST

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
    -   Übergabe von Objekten an Funktion und Rückgabe stets per **Call-by-Value** (rekursive Kopie -\> Laufzeit, vgl. [L-Class: Laufzeit](#id-e3a17e6c4a52e14da1b31f4e72cf2f08b8fdb65d))
    -   Klassen können verschachtelt definiert werden, beispielsweise in einem lokalen Scope o.ä.

<!-- -->

-   Interessant, aber hier nicht betrachtet:
    -   Weitere Konstruktoren (Copy-Konstruktor, User-defined Ctors, ...)
    -   Referenz- und Pointer-Typen
    -   Speicherverwaltung

##### Namensauflösung einer Klassendeklaration

Der wichtigste neue Baustein im AST ist die `ClassDecl(String name, List<VarDecl> fields, List<FunDecl> methods)`. Diesen binden wir im Nameresolver in `resolve(stmt)` als neuen Fall ein:

``` java
    // NameResolverLclass, resolve(stmt)
    case ClassDecl cls -> {
        scope.bind(cls.name(), cls);

        // check for duplicate member names
        beginScope();
        hoistFunctions(cls.methods(), scope);
        cls.fields().forEach(fd -> scope.bind(fd.name(), fd));
        endScope();

        // resolve remaining field structure: names in ClassType
        cls.fields().stream().map(VarDecl::type).forEach(this::resolve);

        // resolve remaining method structure: params and method body
        beginScope();
        scope.bind("this", cls); // "this" between enclosing and parameter scope
        cls.methods().forEach(this::resolve); // no 'scope.bind(name, stmt)' here!
        endScope();
    }
```

Wir binden zunächst den Deklarationsknoten im AST an den Klassennamen im aktuellen Scope. Damit kann dieser Klassenname sowohl für Felder als auch in den Methoden als Typ verwendet werden. Bei Feldern wollen wir dies eigentlich nicht - hier wird der Typchecker eine entsprechende Regel bekommen.

Um die Eindeutigkeit der Membernamen zu prüfen, greifen wir zu einem Trick: Wir verwenden einen "Wegwerf"-Scope und "hoisten" die Methoden und binden die Feldnamen. Dabei werden die Methodennamen und die Feldnamen im aktuellen (Wegwerf-) Scope gebunden. Da Member später nicht lexikalisch aufgelöst werden, sondern immer nur über ihre Klassenstruktur, können wir diesen Scope deshalb entfernen. Aber der Wegwerf-Scope hat seine Pflicht getan: Namen dürfen wie immer nur einmal gebunden werden, d.h. doppelte Namen würden automatisch zu einer Fehlermeldung und zum Abbruch führen.

Für die Felder müssen wir nun nur noch die Typen auflösen - bei Klassentypen (sofern für ein Feld verwendet) muss der Name über die Scopes sichtbar sein.

Für das Auflösen der Methodenkörper legen wir einen neuen Kind-Scope unter dem aktuellen Scope (in dem auch die Klasse definiert ist) an: Hier binden wir `this` an die Klasse. Dann lösen wir jede Methode wie eine `FunDecl` auf. Später im Interpreter werden wir ebenso vorgehen, d.h. die jetzt berechneten Suchtiefen (lexikalische Auflösung) passen dann ...

> [!TIP]
>
> Der Wegwerf-Scope bindet alle Membernamen werden in sich - Duplicate werden über das Scope-System zurückgewiesen. Anschließend wird der Wegwerf-Scope wieder entfernt. Für das Auflösen der Methodenkörper wird ein **neuer** Scope erzeugt.
>
> Ein unqualifizierter Zugriff auf ein Feld `x` in einem Methodenkörper taucht als `VarExpr("x")` im AST auf. Er wird bereits beim Auflösen der Methodenkörper bei `super.resolve(e)` als unbekannter Name scheitern, da der Wegwerf-Scope mit der Member-Bindung für `x` nicht mehr existiert. Falls ein äußerer lexikalischer Name `x` existiert, wird dieser aufgelöst - das entspricht den Lispy-Regeln zur lexikalischen Auflösung.
>
> Analog beim unqualifizierten Zugriff auf eine Methode `m()` in einem Methodenkörper: Diese taucht als `CallExpr(VarExpr("m"), ())` im AST auf. Sie wird ebenfalls beim Auflösen der Methodenkörper bei `super.resolve(e)` als unbekannter Name scheitern, da der Wegwerf-Scope mit der Bindung der Methodennamen bereits entfernt wurde.

Da wir kein Hoisting und keine Vorwärtsdeklarationen für Klassen haben, können Lispy-Klassen nur jeweils bereits vollständig definierte andere Klassen nutzen.

> [!IMPORTANT]
>
> ###### Die Auflösung der Member einer Klasse erfolgt **nicht lexikalisch**!
>
> Wir haben den normalen lexikalischen Auflösemechanismus über die Scopes, quasi "nach oben" über die Elternscopes ("vertikal"). Das gilt für Variablennamen, Funktionsnamen, Klassennamen, ... Bei Klassen haben wir im Methodenkörper ebenfalls diesen "vertikalen" Auflösemechanismus über die Scopes.
>
> Die **Member** lösen wir aber nicht in den Scopes auf, sondern **nur in der Klasse**. Sobald wir mit L-Inherit auch Vererbung kennen, müssen wir hier entlang der Vererbungskette auflösen. Dies ist ein zweiter Auflösestrang, der quasi "seitlich" ("horizontal") abläuft und nur die involvierten Klassen betrifft. Letztlich passiert das immer, wenn wir eine `MemberAccessExpr(Expr receiver, String memberName)` haben: Den Receiver lösen wir normal *vertikal* über die Scopes auf, das Member dann über die gefundene Klasse *seitlich*.

> [!IMPORTANT]
>
> ###### Wichtig: Der künstliche "this"-Scope muss zur späteren Environment-Kette passen
>
> Die vom Nameresolver berechnete Suchtiefe ist nur dann richtig, wenn der Interpreter zwischen Klassen-Closure und Parameter-Environment ebenfalls denselben zusätzlichen `this`-Scope anlegt (was er tun wird - siehe [L-Class: Laufzeit](#id-e3a17e6c4a52e14da1b31f4e72cf2f08b8fdb65d)).
>
> Beide Systeme (Nameresolver und Interpreter) müssen also **gemeinsam betrachtet werden und eng aufeinander abgestimmt** sein.

##### Namensauflösung der neuen Expressions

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

##### Sidetable: neue Felder

``` java
public class SemaInfo {

    public Scope globalScope = new Scope();
    public Env globalEnv = new Env();

    public Map<Stmt, Scope> scopes = new IdentityHashMap<>();
    public Map<Expr, Type> types = new IdentityHashMap<>();

    public Map<VarExpr, Resolution> varDecls = new IdentityHashMap<>();
    public Map<ThisExpr, Resolution> thisDecls = new IdentityHashMap<>();
    public Map<ClassType, Resolution> typeDecls = new IdentityHashMap<>();

    public Map<MemberAccessExpr, Stmt> memberDecls = new IdentityHashMap<>();
    public Map<MemberAccessExpr, Resolution> memberClassDecls = new IdentityHashMap<>();

    // ...
}
```

Wir hatten bereits für `VarExpr` die Auflösung festgehalten: Welche `VarDecl` gehört dazu, und wie viele Schritte muss man in der Scope-Hierarchie nach oben gehen? Dazu hatten wir die Klasse `Resolution` definiert: `Resolution(Stmt decl, int depth)`.

Nun brauchen wir das auch für `ThisExpr` und `ClassType`. Ein `this` wird innerhalb von Methoden auf die im künstlichen `this`-Scope gebundene `ClassDecl` aufgelöst. Der Name im `ClassType` wird lexikalisch zu der passenden Deklaration aufgelöst.

Für den Typechecker und Interpreter ist es wichtig, für eine `MemberAccessExpr` festhalten zu können, wohin der Member-Name aufgelöst wurde (Deklarationsknoten im AST). Dann muss diese Auflösung nicht immer wieder vorgenommen werden. Dies wird normalerweise die `VarDecl` des Feldes oder die `FunDecl` einer Methode in einer Klasse sein. Der gefundene AST-Knoten reicht; eine Suchtiefe gibt es nicht, weil wir Member nicht lexikalisch auflösen.

Überblick über die Sidetables in Sprachversion L-Class:

| Sidetable | Auflösung | Schreiben | Lesen |
|-----------|----------------------------|--------------|---------------------|
| `varDecls` | `VarExpr` zu `VarDecl` plus Tiefe | `NameResolverLvar` | Typechecker, Interpreter |
| `thisDecls` | `ThisExpr` zu `ClassDecl` plus Tiefe | `NameResolverLclass` | Typechecker, Interpreter |
| `typeDecls` | `ClassType` zu `ClassDecl` plus Tiefe | `NameResolverLclass` | Typechecker, Interpreter |
| `memberDecls` | `MemberAccessExpr` zu `VarDecl` oder `FunDecl` | `TypeCheckerLclass` | `TypeCheckerLclass`, Interpreter |

##### Typprüfen der Klassendeklaration

Im Typechecker für L-Class müssen wir nun die Typen für Klassen behandeln und prüfen.

In `check(stmt)` ergänzen wir einen neuen Fall für `ClassDecl`. Für diesen AST-Knoten müssen wir prüfen, ob die Typen der Felder auflösbar sind und ob wir nicht versehentlich als Feldtyp die aktuelle Klasse benutzt haben (`checkField()`). Für die Methoden können wir einfach den bereits existierenden `check(FunDecl)` wiederverwenden. Zusätzlich brauchen wir später bei den Expressions die aktuelle Klasse, deshalb legen wir im Typechecker einen kleinen Stack an und pushen die aktuelle ClassDecl am Anfang auf den Stack und am Ende der Behandlung nehmen wir sie wieder herunter:

``` java
protected Deque<ClassDecl> classStack = new ArrayDeque<>();

    // TypeCheckerLclass, check(stmt)
    case ClassDecl cls -> {
        classStack.push(cls); // for ThisExpr
        cls.fields().forEach(this::checkField);
        cls.methods().forEach(this::check);
        classStack.pop();
    }
```

> [!TIP]
>
> Wenn es ein `AssignStmt` gibt (etwa in Mini-C++), dann muss in `check(stmt)` die bereits seit L-Var existierende Behandlung ergänzt werden: In L-Var kannten wir nur Variablen (also `VarExpr`) als Zuweisungsziel, jetzt kann das auch eine `MemberAccessExpr` sein, die zu einer `VarExpr` auflösen sollte (also ein Feld) - anderenfalls hätten wir beispielsweise eine Methode oder andere ungeeignete Elemente als Zuweisungsziel, was wir hier verhindern müssen.

##### Typechecker: Prüfung der Klassentypen

Ein Klassentyp ist eigentlich nur ein Wrapper um einen Namen (`String`). Im Nameresolver haben wir zu diesem Namen einen Deklarationsknoten aufgelöst und im Sidetable `typeDecls` festgehalten. Jetzt müssen wir schauen, dass dieser Deklarationsknoten tatsächlich eine `ClassDecl` ist ...

Zusätzlich müssen wir im Typechecker zwei unterschiedliche `ClassType`-Knoten im AST vergleichen können. Es kann ja vorkommen, dass an unterschiedlichen Stellen im Programm auf dieselbe Klasse verwiesen wird, beispielsweise wenn zwei Variablen der Klasse `C` angelegt werden, gibt es im AST zwei verschiedene `ClassType("C")`-Knoten. Bei der Namenauflösung wurde für beide ein Deklarationsknoten gefunden und im Sidetable `typeDecls` festgehalten - hoffentlich bei beiden dieselbe `ClassDecl` von `C` (das prüfen wir jetzt).

Dazu reicht es nicht, einfach die gekapselten Strings zu vergleichen, sondern wir müssen das zugehörige `ClassDecl` finden und auf Objektgleichheit prüfen. Prinzipiell könnten wir dazu über den Sidetable `typeDecls` gehen und für beide `ClassType`-Knoten jeweils die `ClassDecl` herausfischen und diese dann vergleichen. Das passiert leider relativ oft, sodass es sich lohnt, beim Typprüfen der `ClassType` ein neues `ResolvedClassType`-Objekt anzulegen und dort die `ClassDecl` zu speichern.

``` java
record ResolvedClassType(String name, ClassDecl declaration) implements Type {}
```

``` java
@Override
protected Type check(Type type) {
    if (type instanceof ResolvedClassType) return type;
    if (type instanceof ClassType ct) {
        Stmt decl = sema.typeDecls.get(ct).decl();
        if (decl instanceof ClassDecl clsDecl) return new ResolvedClassType(clsDecl);
        throw new RuntimeException("unresolved class type: " + type);
    }
    return super.check(type);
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

##### Typprüfen der neuen Expressions

Wir haben drei neue Expressions in L-Class: `ThisExpr`, `ObjExpr` und `MemberAccessExpr`. Die ersten beiden sind relativ einfach in der Typprüfung:

Eine `ThisExpr` kapselt nichts. Aber wir müssen prüfen, ob wir aktuell in einer Klasse und in einer Methode sind - d.h. der neue Klassenstack `classStack` und der in L-Fun angelegte Funktionsstack `funStack` dürfen beide nicht leer sein. Zusätzlich muss die aktuell oben im Klassenstack liegende `ClassDecl` exakt die sein, die der Nameresolver für diesen `ThisExpr`-Knoten im Sidetable `thisDecls` abgelegt hat. (Dies sollte an sich, wenn wir im Nameresolver keinen Fehler gemacht haben, automatisch gelten.)

Eine `ObjExpr(ClassType klass, List<FieldInit> fields)` hat einen `ClassType`. Den lösen wir über `check(klass)` auf und bekommen ein `ResolvedClassType` mit dem zugehörigen `ClassDecl`-Knoten. Darin haben wir die Liste der in der Klasse deklarierten Felder samt ihrer Typen - jetzt müssen wir nur noch die Liste `fields` (die Initialisierungsausdrücke) durchgehen und schauen, (a) dass in `fields` kein Name mehrfach vorkommt, (b) dass die Namen deklarierten Feldern entsprechen, und (c) dass schließlich die Typen der Init-Ausdrücke (per `check()` auswerten) den deklarierten Feldtypen entspricht. (Über den Parser/die Grammatik ist sichergestellt, dass `ObjExpr` mindestens einen Initialisierungsausdruck enthält. Fehlende Felder werden wie gewohnt mit den zum Typ passenden Defaultwerten initialisiert.)

Die `MemberAccessExpr` ist dagegen interessanter:

``` java
    // TypeCheckerLclass, check(expr): MemberAccessExpr(Expr receiver, String memberName)
    case MemberAccessExpr mae -> {
        ClassDecl startClass = lookupClass(mae.receiver());
        Stmt member = lookupMember(startClass, mae.memberName());
        sema.memberDecls.put(mae, member);

        yield switch (member) {
            case VarDecl field -> check(field.type()); // obj.x & obj.x=42;
            case FunDecl method -> typeMethodAccess(mae, method, startClass); // obj.m()
            default -> throw new RuntimeException("(internal) unsupported member");
    };
```

``` java
protected Type typeMethodAccess(MemberAccessExpr mae, FunDecl method, ClassDecl startClass) {
    return funTypeFor(method);
}
```

Wir haben drei verschiedene Stellen, wo uns eine `MemberAccessExpr` begegnen kann:

(a) lesend in einem Ausdruck,
(b) schreibend als Ziel in einer Zuweisung, und
(c) als Methodenaufruf. Zusätzlich ist der "Receiver" der `MemberAccessExpr` eine Expression, deren Typ sich zu einem Klassentyp auflösen lassen muss: `check(receiver)` liefert den `ResolvedClassType` mit der verpackten `ClassDecl`. Dies ist oben im Beispiel in der Methode `lookupClass()` verpackt.

Dann müssen wir das Member mit dem angegebenen Namen in der Klasse suchen. Die `ClassDecl` hat eine `List<VarDecl>` mit Feldern und eine `List<FunDecl>` mit Methoden. Wir hatten bereits geprüft, dass keine Membernamen mehrfach vorkommen, d.h. wir können jetzt einfach nacheinander durch die Liste der Felder und dann durch die Liste der Methoden gehen und nach dem Namen suchen. Das ist in die Methode `lookupMember()` verpackt. Das Ergebnis ist der Deklarationsknoten im AST des gefundenen Members, also eine `VarDecl` bei einem Feld bzw. eine `FunDecl` bei einer Methode. Dieses Ergebnis legen wir im neuen Sidetable `memberDecls` ab, damit wir später diese Auflösung nicht erneut machen müssen.

> [!TIP]
>
> Die drei Methoden `lookupClass()`, `lookupMember()` und `typeMethodAccess()` sind mit Blick auf die nächste Sprachstufe L-Inherit bereits als Hilfsmethoden ausgelagert. Damit ersparen wir uns später das Refactoring - wenn nämlich Vererbung im Spiel ist, ist die Auflösung der Klasse und der Member etwas komplexer als hier in L-Class. Wir können die beiden Methoden in L-Inherit dann einfach überschreiben und haben damit automatisch die neue Funktionalität und müssen den `case` nicht noch einmal wiederholen.

Unsere Member sind entweder ein Feld (`VarDecl`) oder eine Methode (`FunDecl`). Zum Fortsetzen der Typprüfung müssen wir bei einem Feld noch den Typ des Feldes prüfen und zurückgeben, d.h. bei einem `ClassType` prüfen wir, ob der Name tatsächlich zu einer Klasse gehört. Bei einer Methode müssen wir in L-Class die Typen der Methodenparameter sowie den Rückgabetyp prüfen und ein passendes `FunType` als Rückgabe erzeugen. Da eine Methode einfach eine Funktion ist, nutzen wir die bereits in L-Fun definierte Hilfsfunktion:

``` java
// TypecheckerLfun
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

##### Wrap-Up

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

<a id="id-e3a17e6c4a52e14da1b31f4e72cf2f08b8fdb65d"></a>

#### L-Class: Laufzeit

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

##### Definition von Klassen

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

##### Modellierung von Klassen und Objekten zur Laufzeit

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
> ###### Beispiel: Klassendefinition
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
> ###### Beispiel: Anlegen eines Objekts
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

##### Interpretieren der Klassendefinition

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

##### Anlegen neuer Objekte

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

##### Detail: Relative Tiefe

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

##### Lispy: Verschachtelte Klassen, Definitionstiefe vs. Initialisierungstiefe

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
> ###### Designentscheidung: Automatischer parameterloser Defaultkonstruktor
>
> In C++ und anderen Sprachen stellt der Compiler bzw. das Laufzeitsystem automatisch einen parameterlosen Defaultkonstruktor bereit, sofern man nicht selbst für die Klasse einen solchen definiert.
>
> Wir haben für Lispy keine User-definierten Konstruktoren vorgesehen. Durch das Anlegen von Defaultwerten und die Ergänzung von `defaultFor()` für Klassentypen haben wir tatsächlich einen parameterlosen Defaultkonstruktor realisiert, den unser Laufzeitsystem (Interpreter) für alle User-definierten Klassen automatisch aufruft bei der Objekterzeugung.

> [!IMPORTANT]
>
> ###### Designentscheidung: Felder nicht vom selben Klassentyp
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

##### Lispy: Auswerten einer Objektinitialisierung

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
> ###### Designentscheidung: Reihenfolge der Initialisierung und Seiteneffekte
>
> Wir werten die Init-Ausdrücke der `(object ...)`-Form **der Reihe nach aus**. Wenn in den Ausdrücken Nebeneffekte versteckt sind, wird dies für die User beobachtbar und wird möglicherweise als "Standard" betrachtet. Spätere Änderungen an der Reihenfolge könnten damit User-Code brechen - am besten fügt man eine "laute und deutliche" Notiz mit dazu.
>
> Dies gilt analog für die Reihenfolge der Feld-Initialisierung über `defaultFor()`.

##### Zugriff auf Member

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
> ###### Schreiben in Felder
>
> Für das **Schreiben in Felder** reicht der gezeigte Mechanismus nicht. In Mini-C++ würde dies beispielsweise so aussehen: `obj.x = 7;`, also würde im AST ein Knoten `AssignStmt(MemberAccessExpr(VarExpr("obj"), "x"), IntLiteral(7))` zu finden sein.
>
> In L-Var wurde für Mini-C++ ein `AssignStmt` eingeführt, welches auf der linken Seite eine `VarExpr` hatte. In L-Class muss man in `exec(stmt)` einen weiteren `case` für `AssignStmt` ergänzen, wo man eine `MemberAccessExpr(Expr receiver, String memberName)` auf der linken Seite erlaubt...
>
> Wie schon in L-Var wertet man zunächst die rechte Seite der Zuweisung zu einem Wert aus. Dann evaluiert man den Receiver der `MemberAccessExpr` und hat damit Zugriff auf das zugehörige `InstanceVal`, welches in den Environments gespeichert ist. Dann kann man auf diesem `InstanceVal` das in der `MemberAccessExpr` bezeichnete Feld `memberName` mit dem zuvor berechneten Wert aktualisieren. Der Wert landet also **nicht** in den Environments, sondern im durch die `MemberAccessExpr` bezeichneten `InstanceVal` (welches selbst als Wert in einem Environment gespeichert ist).

##### Aufruf von Methoden: Gebundene Methoden und "self"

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
> ###### Keine Kopie der gebundenen Methode
>
> `createBoundMethod()` bindet `this` an die ausgewertete Instanz. Eine **zusätzliche Kopie beim Binden** würde die **Methode vom ursprünglichen Objekt lösen**.

> [!TIP]
>
> ###### Beispiel zu gebundenen Methoden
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
> ###### "self" in Python
>
> Das ist sehr ähnlich zum Mechanismus mit "self" in Python!
>
> Zur Erinnerung: In Python haben alle Methoden als ersten Parameter immer eine Referenz auf das Objekt. In der Regel wird dieser Parameter `self` genannt (ist aber prinzipiell frei wählbar). Wenn man eine Methode auf einem Objekt aufruft, gibt man diesen Parameter als User nicht mit - der Interpreter holt die Methode als normalen Funktionswert aus der Klasse und interpretiert sie, indem er als zusätzlichen ersten Parameter das Objekt mit übergibt.
>
> Wir übergeben das Objekt nicht und ersparen uns damit die Verwirrung um diesen "virtuellen" ersten Parameter, den man als User nicht nutzen darf. Stattdessen erzeugen wir aus der Methode eine neue Funktion, indem wir unter das Closure-Environment der Methode ein neues Environment hängen und dort `this` an das Objekt binden. Dieses neue `this`-Environment wird als Closure-Environment für die aus der Methode erzeugte Funktion genutzt. Bei der Interpretation dieser neuen Funktion gehen dann alle Verweise auf `this` in das `this`-Environment und finden dort das gebundene Objekt - die Funktion greift über diesen Weg auf die Felder des Objekts zu ...

##### Call-by-Value Semantik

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

##### Wrap-up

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

<a id="id-0ee25f396ce63919373510c93deb2a71b0aaa103"></a>

### Sprache L-Inherit: Einfachvererbung und dynamischer Dispatch

##### Inhalte

-   konkrete Syntax (Grammatik), abstrakte Syntax (AST)
-   ResolverLInherit, TypeCheckerLInherit, InterpreterLInherit

<a id="id-339b976d7f4c691df2844b84c284f70d7c8e06cc"></a>

### Sprache L-Self: native Klassen (inkl. Vererbung)

##### Inhalte

-   Einbinden von nativen Klassen
-   InterpreterLSelf, TypeCheckerLSelf/ResolverLSelf
-   Vorbereitung für Snake

<a id="id-a264d337dcfeece8936f208b6f89bb1efe99ea0f"></a>

## Praktikum

Hier finden Sie die Übungsblätter.

<a id="id-6f673c2e093cdfc53b1f78baef11fd06cc8aa415"></a>

### Blatt 01: Reguläre Sprachen

#### A1.1: Sprachen von regulären Ausdrücken

Welche Sprache wird von dem folgenden regulären Ausdruck beschrieben?

$a\ +\ a\ (a\ +\ b)^*\ a$

#### A1.2: Bezeichner in Programmiersprachen

Die Referenz einer Programmiersprache beschreibt zugelassene Bezeichner (= Namen für Variablen, Funktionen, Klassen, Methoden, ...) folgendendermaßen:

-   Alle Variablennamen beginnen mit **V** oder **v**
-   Handelt es sich um globale Variablen, beginnen Sie mit **V**, lokale beginnen mit **v**
-   Funktions- und Methodenparameter beginnen mit **p**, KLassenparameter (bei der Definition von Vererbung) beginnen mit **P**
-   Weitere Bezeichner müssen mit einem Buchstaben (a-z, A-Z) beginnen
-   Die folgenden Zeichen dürfen Buchstaben, Ziffern und ein Unterstrich sein
-   Bezeichner dürfen nicht mit einem Unterstrich enden
-   Alle Bezeichner müssen aus mindestens zwei Zeichen bestehen

Entwickeln Sie **einen** regulären Ausdruck, der den Aufbau aller Bezeichner beschreibt.

Beachten Sie, dass Ihr regex alle zulässigen Bezeichner beschreiben muss, aber keinen einzigen unzulässigen beschreiben darf. Wählen Sie zwei Bezeichner aus der Sprache und zeigen Sie, wie sie vom regex gematcht werden.

Entwickeln Sie einen DFA, der diese Bezeichner akzeptiert. Beachten Sie, dass Ihr DFA alle zulässigen Bezeichner akzeptieren muss, aber keinen einzigen unzulässigen akzeptieren darf. Wählen Sie zwei Bezeichner aus der Sprache und zeigen Sie, wie sie vom Automaten zeichenweise gelesen und akzeptiert werden.

Bitte beachten Sie, dass die Schreibweise a-z nicht unserer Definition von DFAs genügt. Eigentlich müsste jedes Zeichen aufgeführt werden.

Anmerkung: Diese Darstellung wird ab jetzt akzeptiert.

Entwickeln Sie eine reguläre Grammatik, die diese Bezeichner generiert. Beachten Sie, dass Ihre Grammatik alle zulässigen Bezeichner generieren können muss, aber keinen einzigen unzulässigen generieren darf. Wählen Sie zwei Bezeichner aus der Sprache und zeigen Sie die Ableitungsbäume dazu.

#### A1.3: Gleitkommazahlen in Programmiersprachen

Recherchieren Sie zunächst den Aufbau von Gleitkommazahlen in Python und Java.

Erstellen Sie für jede der beiden Programmiersprachen reguläre Ausdrücke, DFAs und reguläre Grammatiken wie in Aufgabe A1.2. Verifizieren Sie Ihre Lösungen wie in Aufgabe A1.2. Vorgaben, die sich auf Längen oder Werte von Teilen der Zahlen beziehen, ignorieren Sie bitte.

#### A1.4: Mailadressen?

Warum ist der folgende regex ungeeignet für die Verarbeitung von Mailadressen?

$(a-z)^+@(a-z).(a-z)$

Verbessern Sie den gegebenen regulären Ausdruck.

#### A1.5: Der zweitletzte Buchstabe

Entwickeln Sie einen DFA, der nur Wörter über $\Sigma = \lbrace 1,2 \rbrace$ akzeptiert, deren zweites und zweitletztes Zeichen eine **1** ist.

#### A1.6: Sprache einer regulären Grammatik

Welche Sprache generiert die folgende Grammatik?

$$\begin{eqnarray}
S &\rightarrow& a A \ | \ b B            \nonumber \\
A &\rightarrow& b S \ | \ c              \nonumber \\
B &\rightarrow& a S \ | \ b              \nonumber
\end{eqnarray}$$

Können Sie einen regulären Ausdruck oder einen DFA dafür angeben?

<a id="id-0db349230022c35e045dc3b052a4faea50fe5f40"></a>

### Blatt 02: CFG

#### A2.1: Akzeptierte Sprache

Ist der folgenden PDA deterministisch? Warum (nicht)?

$q_4$ sei der akzeptierende Zustand.

$$\begin{eqnarray}
\delta(q_0,a, \perp) &=& (q_0, A\perp)           \nonumber \\
\delta(q_0,a, A) &=& (q_0, AA)                   \nonumber \\
\delta(q_0,b, A) &=& (q_1, BA)                   \nonumber \\
\delta(q_1,b, B) &=& (q_1, BB)                   \nonumber \\
\delta(q_1,c, B) &=& (q_2, \epsilon)             \nonumber \\
\delta(q_2,c, B) &=& (q_2, \epsilon)             \nonumber \\
\delta(q_2,d, A) &=& (q_3, \epsilon)             \nonumber \\
\delta(q_3,d, A) &=& (q_3, \epsilon)             \nonumber \\
\delta(q_3,d, A) &=& (q_3, AA)                   \nonumber \\
\delta(q_3,\epsilon, \perp) &=& (q_4, \epsilon)  \nonumber
\end{eqnarray}$$

Zeichnen Sie den Automaten. Geben Sie das 7-Tupel des PDa an. Welche Sprache akzeptiert er?

#### A2.2: Kontextfreie Sprache

Welche Sprache generiert die folgende kontextfreie (Teil-) Grammatik?

$$G = (\lbrace \text{Statement}, \text{Condition}, \ldots \rbrace, \lbrace \text{"if"}, \text{"else"}, \ldots \rbrace, P, \text{Statement})$$

mit

$$\begin{eqnarray}
P = \lbrace &&                                                                                                           \nonumber \\
&\text{Statement}& \rightarrow \text{"if" Condition Statement} \mid \text{"if" Condition Statement "else" Statement}     \nonumber \\
&\text{Condition}& \rightarrow \ldots                                                                                    \nonumber \\
\rbrace                                                                                                                  \nonumber
\end{eqnarray}$$

Ist die Grammatik mehrdeutig? Warum (nicht)?

#### A2.3: Kontextfreie Grammatik

Entwickeln Sie eine kontextfreie Grammatik für die Sprache

$$L = \lbrace a^ib^jc^k \mid i = j \lor j = k \rbrace$$

Zeigen Sie, dass die Grammatik mehrdeutig ist. Entwickeln Sie einen PDA für diese Sprache.

#### A2.4: PDA

Erstellen Sie einen deterministischen PDA, der die Sprache

$$L = \lbrace w \in \lbrace a, b \rbrace^* \mid w  \text{ hat genauso viele a's wie b's} \rbrace$$

akzeptiert.

Beschreiben Sie Schritt für Schritt, wie der PDA die Eingaben *baba* und *bba* abarbeitet.

<a id="id-c6885788e4bb28c92d66417730e18408254766a3"></a>

### Blatt 03: L-Int und C-Int (Integer, Addition, Subtraktion)

#### A3.1: L-Int: Subtraktion verstehen und ergänzen (\*)

L-Int unterstützt Integer-Literale, Addition und Subtraktion. Im Skript wurde die Implementierung nur für Integer und Addition im Detail gezeigt.

##### 1. Sprache und Semantik nachvollziehen

Welche Werte ergeben die folgenden Ausdrücke?

``` clojure
(+ 1 2)
(- 8 3)
(- 20 5 3)
(- 10 (+ 3 5))
```

Was wären **ungültige** L-Int-Eingaben?

##### 2. Auswertung der Subtraktion skizzieren

Skizzieren Sie in Java, wie die Auswertung einer `SubExpr` aussehen könnte. Geben Sie dabei an, welche Teil-Ausdrücke ausgewertet und wie ihre Ergebnisse kombiniert werden.

#### A3.2: L-Int: Funktion `skipIrrelevant()` im Lexer ergänzen (\*\*)

Im Skript wurde die Funktion `skipIrrelevant()` eingeführt. Sie überspringt nicht benötigte Zeichen wie Whitespace und Kommentare und wird zu Beginn von `nextToken()` aufgerufen:

``` java
protected boolean skipIrrelevant() {}  // Homework
```

**Gegeben:** Betrachten Sie den folgenden Code-Rahmen für diese Aufgabe und erstellen Sie damit ein neues Java-Projekt.

<details>

``` java
public enum TokenKind { PLUS, MINUS, LPAREN, RPAREN, SEMI, INT, EOF }
public record Token(TokenKind kind, String lexeme) {}

public class LispyLexerLint {
    protected String source;
    protected int current;

    public List<Token> scan(String input) {
        source = input;  current = 0;
        List<Token> tokens = new ArrayList<>();

        do tokens.add(nextToken());
        while (tokens.getLast().kind() != EOF);

        return tokens;
    }

    protected Token nextToken() {
        skipIrrelevant();

        if (!isAtEnd()) {
            char c = advance();

            if (Character.isDigit(c)) {
                String lexeme = c + readWhile(Character::isDigit);
                return Token.from(INT, lexeme);
            }
            return switch (c) {
                case '(' -> new Token(TokenKind.LPAREN, "(");
                case '+' -> new Token(TokenKind.PLUS, "+");
                default -> throw new RuntimeException("unexpected character");
            };
        }
        return Token.from(EOF);
    }

    protected boolean isAtEnd() { return current >= source.length(); }

    protected char peek() { return peek(0); }
    protected char peek(int la) {
        if (la < 0 || current + la >= source.length()) return '\0';
        return source.charAt(current + la);
    }

    protected char advance() { return isAtEnd() ? '\0' : source.charAt(current++); }

    protected boolean skipIrrelevant() {}  // Homework

    protected String readWhile(Predicate<Character> pred) {
        StringBuilder sb = new StringBuilder();
        while (!isAtEnd() && pred.test(peek())) sb.append(advance());
        return sb.toString();
    }
}
```

</details>

1.  Zeichnen Sie den DFA für `skipIrrelevant()`.
2.  Implementieren Sie `skipIrrelevant()`.
3.  Erstellen Sie einige relevante Testfälle. Was sind interessante Fälle?

#### A3.3: C++ ausprobieren: Compiler einrichten und ein erstes Programm übersetzen (\*)

Wir werden in dieser Veranstaltung Schritt für Schritt C++ kennenlernen und einen Interpreter in Java für einen kleinen C++-Ausschnitt ("Mini-C++") entwickeln.

In dieser Aufgabe richten Sie zunächst einen C++-Compiler ein, schreiben ein kleines Programm und übersetzen sowie starten es mit `clang++` oder `g++`.

Später können wir den "echten" C++-Compiler als Referenz für unsere Java-Implementierung des Interpreters einsetzen.

##### Schritt 1: Compiler überprüfen und installieren

Prüfen Sie in einem Terminal, ob ein C++-Compiler verfügbar ist:

    clang++ --version
    g++ --version

Falls kein Compiler gefunden wird:

-   Unter **macOS**: Installation der Xcode Command Line Tools.
-   Unter **Linux**: Installation von clang++ oder g++ über die Paketverwaltung.
-   Unter **Windows**: Nutzen Sie beispielsweise WSL mit Ubuntu und installieren Sie dort `clang++` oder `g++`, oder verwenden Sie eine andere C++-Toolchain.

> [!TIP]
>
> Für C++ verwenden wir **clang++** beziehungsweise **g++**, nicht clang beziehungsweise gcc. Umgangssprachlich meint "gcc" in diesem Kontext "g++", und "clang" meint tatsächlich "clang++". Bei der Installation von clang/gcc sind in der Regel beide Varianten (C und C++) dabei.

##### Schritt 2: Erstes Programm übersetzen und ausführen

Speichern Sie das folgende Programm als `hello.cpp`:

``` cpp
#include <iostream>

int main() {
    int result = ((1 + 2) - 3);
    std::cout << "hello world: ";
    std::cout << result << '\n';
    return 0;
}
```

Übersetzen und starten Sie das Programm mit clang++:

    clang++ hello.cpp -o hello
    ./hello

Oder mit g++:

    g++ hello.cpp -o hello
    ./hello

Unter Windows heißt die ausführbare Datei meist `hello.exe`. Starten Sie diese in PowerShell mit:

    .\hello.exe

Variieren Sie den arithmetischen Ausdruck in `result` und überprüfen Sie die Ausgabe für mindestens drei Beispiele.

> [!TIP]
>
> ##### Erklärung des `hello.cpp` im Vergleich zu L-Int / C-Int / Java
>
> Zum Verständnis des obigen `hello.cpp` benötigen Sie nur wenige Konstrukte:
>
> | Zweck | C++ | Java | L-Int | C-Int |
> |:----------------|:-------------------|:-------------|:----------|:----------|
> | Integer-Variable anlegen | `int result = 42;` | `int result = 42;` | n.a. | n.a. |
> | Addition | `1 + 2` | `1 + 2` | `(+ 1 2)` | `1 + 2` |
> | Subtraktion | `7 - 2` | `7 - 2` | `(- 7 2)` | `7 - 2` |
> | Klammerung | `(1 + 2)` | `(1 + 2)` | `(+ 1 2)` | `(1 + 2)` |
> | Ausgabe einer Variablen | `std::cout << result << '\n';` | `IO.println(result)` | n.a. | n.a. |
> | Zeilenkommentar | `// Kommentar` | `// Kommentar` | `;; Kommentar` | `// Kommentar` |
> | Import von Bibliotheken | `#include <iostream>` | `import ...;` | n.a. | n.a. |
>
> **Wichtig**: Dieser Programmrahmen und diese Konstrukte sind notwendig, um ein minimales C++-Programm mit dem clang/gcc zu übersetzen. Der Sprachumfang von C-Int, den wir auf diesem Blatt implementieren, ist viel kleiner!

#### A3.4: C-Int: Addition und Subtraktion für Integer in C++ (\*\*)

Wir legen nun mit **C-Int** die Basis für den Mini-C++-Interpreter, den wir über das Semester hinweg erweitern.

C-Int erlaubt analog zu L-Int **Integer-Literale, Addition und Subtraktion**, verwendet aber die in C++ übliche **Infix-Notation**.

> [!IMPORTANT]
>
> ##### Waschzettel: In (Mini-) C++ sieht es so aus ...
>
> | Sprachelement   | L-Int (Lispy)            | C-Int (Mini-C++)         |
> |:----------------|:-------------------------|:-------------------------|
> | Integer-Literal | `42`                     | `42`                     |
> | Addition        | `(+ 1 2)`, `(+ 1 2 3 4)` | `1 + 2`, `1 + 2 + 3 + 4` |
> | Subtraktion     | `(- 7 2)`, `(- 7 2 1)`   | `7 - 2`, `7 - 2 - 1`     |
> | Klammerung      | `(+ 1 2)`                | `(1 + 2)`                |
> | Zeilenkommentar | `;; Kommentar`           | `// Kommentar`           |
>
> Beispiele (mit Ergebnis im Kommentar):
>
>     2          // => 2
>
>     1+2        // => 3
>     (1+2)      // => 3
>
>     7-2        // => 5
>     7-2-1      // => 4
>
>     1+2+3      // => 6
>     (1+2)+3    // => 6
>     ((1+2)+3)  // => 6
>
> Ein L-Int-Ausdruck wie `(- (+ 1 2) 3)` entspricht in C-Int beispielsweise:
>
>     ((1 + 2) - 3)  // oder auch
>     (1 + 2) - 3    // oder auch
>     1 + 2 - 3
>
> Addition und Subtraktion sind *linksassoziativ*. Ohne zusätzliche Klammern wird also von links nach rechts gruppiert.
>
> **Wichtig**: Damit ein C++-Compiler diese Ausdrücke übersetzen kann, müssen sie in einen passenden Programmrahmen eingebettet werden, d.h. in eine `main()`-Funktion und geeignete Statements für Zuweisung und Ausgabe.

##### Schritt 1: Java-Projekt für C-Int einrichten

Legen Sie ein Java-Projekt für **C-Int** an. Sie können dafür ein eigenes Projekt erstellen oder Ihre Projektorganisation so wählen, dass sie den fortlaufenden Ausbau im Semester unterstützt. Falls gewünscht, können Sie eines der folgenden Templates als Ausgangspunkt nutzen:

-   Gradle: https://github.com/Compiler-CampusMinden/student-support-code-template
-   Maven: https://github.com/Compiler-CampusMinden/student-support-code-template-maven

Legen Sie eine für Sie nachvollziehbare Paket- und Verzeichnisstruktur fest. Sie können diese in der Übung besprechen und bei Bedarf anpassen.

##### Schritt 2: Konkrete Syntax für C-Int festlegen

Definieren Sie analog zum Skript die **konkrete Syntax für C-Int**. Sie legen damit fest, welche Programme von Ihrem Lexer und Parser akzeptiert werden.

Berücksichtigen Sie dabei folgende Anforderungen:

-   Es gibt Addition und Subtraktion und Integerzahlen.
-   Addition und Subtraktion verwenden jeweils zwei Integer-Operanden, z.B. `1-2`.
-   Mehrfach verkettete Ausdrücke wie `1+2+3+4` sind erlaubt.
-   Ausdrücke dürfen geklammert sein.
-   Nicht geklammerte Ausdrücke werden implizit **von links nach rechts** gruppiert.
-   Whitespace darf zwischen den Bestandteilen eines Ausdrucks stehen und wird übersprungen.
-   Zeilenkommentare `// ...` bis zum Zeilenende werden unterstützt und übersprungen.

##### Schritt 3: Abstrakte Syntax für C-Int definieren

Definieren Sie analog zum Skript die **abstrakte Syntax** (AST) für **C-Int**.

Überlegen Sie vorher folgende Fragen:

-   Welche Informationen aus dem Parse-Tree müssen im AST für den Interpreter erhalten bleiben?
-   Warum müssen Klammern im AST nicht zwingend als eigene Knoten vorkommen?
-   Wie wird die Linksassoziativität in der Struktur des AST dargestellt?

##### Schritt 4: Interpreter-Pipeline für C-Int implementieren

Erstellen Sie analog zum Vorgehen im Skript für C-Int:

-   eine Tokendefinition,
-   AST-Klassen und -Interfaces,
-   einen Lexer,
-   einen handgeschriebenen Recursive-Descent-Parser,
-   einen Interpreter `InterpreterCint`.

Verwenden Sie in dieser Aufgabe **keinen** generierten ANTLR-Parser. Implementieren Sie die Pipeline wie im Skript mit handgeschriebenem Java-Code.

##### Schritt 5: Tests für C-Int schreiben

Schreiben Sie JUnit-Tests für Ihre C-Int-Pipeline. Testen Sie mindestens:

-   ein Integer-Literal,
-   eine Addition,
-   eine Subtraktion,
-   einen geschachtelten Ausdruck,
-   Whitespace an unterschiedlichen Stellen,
-   ein zusätzliches Token nach einem vollständigen Ausdruck,
-   eine fehlende schließende Klammer,
-   einen ungültigen Operator oder ein unerwartetes Zeichen.

Betrachten Sie auch diese Eingaben:

    42
    (1 + 2)
    ((1 + 2) - 3)
    (10 - (3 + 5))

Ein weiterer Test soll aufdecken, ob bei der Subtraktion versehentlich linker und rechter Operand vertauscht wurden. Testen Sie daher beispielsweise sowohl `(- 7 2)` als auch `(- 2 7)`.

> [!IMPORTANT]
>
> Testen Sie die Bausteine einzeln: Die Testfälle sind immer dieselben, aber Sie prüfen
>
> -   nach dem Lexer, ob die korrekten Token erzeugt werden,
> -   nach dem Parser, ob der korrekte AST erzeugt wurde,
> -   nach dem Interpreter, ob der korrekte Wert erzeugt wurde.
>
> Dazu müssen Sie die Eingaben entsprechend formulieren: Eingabe-String für den Lexer, Liste mit Token für den Parser, AST für den Interpreter.

##### Schritt 6: C-Int-Ergebnisse mit nativem C++ vergleichen

Schreiben Sie für die in Ihren Tests verwendeten Eingaben/Ausdrücke ein vollständiges C++-Programm mit `main()`, das diese Ausdrücke berechnet und die Ergebnisse ausgibt. Damit haben Sie eine Referenz, wie sich das "echte" C++ verhält.

#### A3.5: Vertiefung: Interpreter für L-Int mit Visitor-Pattern (\*\*\*)

Im Skript wurde die `eval()`-Funktion im L-Int-Interpreter mit Pattern Matching und `switch`-Expressions implementiert.

<details>

``` java
public interface Expr {}
public record IntLiteral(int value) implements Expr {}
public record AddExpr(Expr left, Expr right) implements Expr {}
public record SubExpr(Expr left, Expr right) implements Expr {}


public interface Value {}
public record IntVal(int v) implements Value {}


public class InterpreterLint {
    public Value eval(Expr expr) {
        return switch (expr) {
            case IntLiteral(var v) -> new IntVal(v);

            case AddExpr(var l, var r) -> {
                int a = asInt(eval(l));
                int b = asInt(eval(r));
                yield new IntVal(a + b);
            }

            // TODO: SubExpr

            default -> throw new RuntimeException("unexpected expression");
        };
    }

    protected int asInt(Value v) {
        if (v instanceof IntVal(var val)) return val;
        throw new RuntimeException("number expected");
    }
}
```

</details>

1.  Übertragen Sie dies auf das Visitor-Pattern.
2.  Skizzieren Sie Vor- und Nachteile des Visitor-Patterns im Vergleich zur `switch`-Variante aus der Vorlesung.

<a id="id-0f8d2eb5b0660d6fee0e550d3ec7fd7710efc45f"></a>

### Blatt 04: L-Expr und C-Expr (Multiplikation/Division, Vorrang und ANTLR)

#### A4.1: L-Expr: Division ergänzen (\*)

Im Skript haben Sie L-Expr als Erweiterung von L-Int um Multiplikation und Division kennengelernt. Dabei wurde die Multiplikation im Detail behandelt.

Wenden Sie das im Skript gezeigte Muster auf die Division an und skizzieren Sie in Java, wie die Auswertung einer `DivExpr` aussehen könnte.

Gegeben sei dazu der folgende Code-Rahmen.

<details>

``` java
public interface Expr {}
public record IntLiteral(int value) implements Expr {}
public record AddExpr(Expr left, Expr right) implements Expr {}
public record SubExpr(Expr left, Expr right) implements Expr {}
public record MulExpr(Expr left, Expr right) implements Expr {}
public record DivExpr(Expr left, Expr right) implements Expr {}

public interface Value {}
public record IntVal(int v) implements Value {}

public class InterpreterLint {
    public Value eval(Expr expr) {
        return switch (expr) {
            case IntLiteral(var v) -> new IntVal(v);

            case AddExpr(var l, var r) -> {
                int a = asInt(eval(l));
                int b = asInt(eval(r));
                yield new IntVal(a + b);
            }

            // TODO: SubExpr

            default -> throw new RuntimeException("unexpected expression");
        };
    }

    protected int asInt(Value v) {
        if (v instanceof IntVal(var val)) return val;
        throw new RuntimeException("number expected");
    }
}


public class InterpreterLexpr extends InterpreterLint {

    @Override
    public Value eval(Expr expr) {
        return switch (expr) {
            case MulExpr(var l, var r) -> {
                int a = asInt(eval(l));
                int b = asInt(eval(r));
                yield new IntVal(a * b);
            }

            // TODO: DivExpr

            default -> super.eval(expr);
        };
    }
}
```

</details>

Weitere Fragen:

1.  Wie behandeln Sie Vorrangregeln und die Assoziativität im Interpreter für L-Expr?
2.  Wie wird der mehrstellige Ausdruck `(/ 12 3 2)` gruppiert?
3.  Wie wird die Division durch null behandelt? Brauchen wir hier eine explizite Fehlerbehandlung im Interpreter?

#### A4.2: C-Expr: Vorrangregeln in einer gestuften Grammatik (\*\*)

Wir erstellen nun **C-Expr**, indem wir **C-Int vom letzten Blatt** erweitern.

C-Expr soll analog zu L-Expr **Multiplikation und Division und unäres Minus und geklammerte Ausdrücke** erlauben, aber in C++-üblicher Infix-Notation und unter Beachtung der üblichen Vorrang- und Assoziativitätsregeln.

> [!IMPORTANT]
>
> ##### Waschzettel: In (Mini-) C++ sieht es so aus ...
>
> | Zweck          | L-Expr (Lispy)  | C-Expr (Mini-C++) |
> |:---------------|:----------------|:------------------|
> | Multiplikation | `(* 2 3)`       | `2 * 3`           |
> | Division       | `(/ 8 3)`       | `8 / 3`           |
> | Unäres Minus   | `(- 3)`         | `-3`              |
> | Klammerung     | `(* (+ 1 2) 3)` | `(1 + 2) * 3`     |
>
> Während in Lispy (L-Int, L-Expr) die Operatoren für `+`, `-`, `*`, `/` mehrstellig sein können, sind sie in C++ (C-Int, C-Expr) **binär** (bzw. `-` zusätzlich unär).

##### Schritt 1: C-Expr ausprobieren: Vorrang und unäres Minus live testen

Wir wollen zunächst die Vorrangregeln und unäres Minus **direkt in C++** ausprobieren.

Schreiben Sie ein C++-Programm `expr.cpp`, das folgende Ausdrücke auswertet und jeweils das Ergebnis über `std::cout` ausgibt:

    1 + 2 * 3
    (1 + 2) * 3
    8 / 4 / 2
    (8 / 4) / 2
    8 / (4 / 2)
    7 - 2 - 1
    7 - (2 - 1)
    -3 * 4
    -(3 * 4)
    -(1 + 2) * 3

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren Erwartungen entspricht.

##### Schritt 2: Konkrete Syntax für C-Expr (gestufte Variante)

Ergänzen Sie Ihre **konkrete Grammatik** aus C-Int für C-Expr (in EBNF) mit folgenden Anforderungen:

-   Zulässige Ausdrücke enthalten:
    -   Integer-Literale
    -   binäre Operatoren `+`, `-`, `*`, `/`
    -   unäres Minus: `-x`
    -   Klammern `(` und `)`
-   Vorrang:
    -   `*` und `/` **binden stärker** als `+` und `-`
    -   Unäres Minus und geklammerte Ausdrücke haben höchsten Vorrang
-   Alle vier binären Operatoren sind **linksassoziativ**
-   Whitespace darf an beliebigen sinnvollen Stellen stehen und wird ignoriert
-   Zeilenkommentare werden ab dem `//` bis zum Zeilenende ignoriert

Skizzieren Sie Ihre Grammatik ausdrücklich mit **gestuften Regeln**, z.B. mit den Ebenen `expr`/`term`/`atom`.

Überprüfen Sie mit Ihrer Grammatik:

-   Wie wird `1 + 2 * 3` geparst und ausgewertet?
-   Wie wird `8 / 4 / 2` geparst und ausgewertet?
-   Wie wird `-3 * 4` geparst und ausgewertet?
-   Wie werden Klammern berücksichtigt, z.B. `(1 + 2) * 3`, `-(1 + 2) * 3`?

Zeichnen Sie jeweils den Parse-Tree. Entspricht das dem Verhalten von C++ aus der vorigen Aufgabe?

##### Schritt 3: ANTLR-Grammatik für C-Expr

Definieren Sie nun ausgehend von der konkreten Grammatik eine **ANTLR-Grammatik** für **C-Expr**.

Berücksichtigen Sie dabei die für C-Expr formulierten Operatoren und Vorrangregeln und Assoziativitäten.

##### Schritt 4: Abstrakte Syntax für C-Expr

Definieren Sie nun die **abstrakte Syntax für C-Expr**. Orientieren Sie sich am Skript und bauen Sie auf Ihrer abstrakten Syntax von C-Int auf.

Diskutieren Sie: Welche neuen AST-Knoten sind notwendig und warum?

##### Schritt 5: Parsen von C-Expr und bauen des AST

1.  Handimplementierte Lexer und Parser

    1.  Implementieren Sie für Ihre konkrete Grammatik (mit den gestuften Regeln) für **C-Expr einen Lexer**. Erweitern Sie dazu die Tokendefinitionen passend.

    2.  Implementieren Sie einen **RD-Parser für C-Expr**, der als Ausgabe einen AST erzeugt. Ergänzen Sie dazu die AST-Klassen entsprechend Ihrer abstrakten Syntax.

2.  ANTLR und AST-Builder

    1.  Lassen Sie sich von **ANTLR** für die Grammatik aus der vorigen Aufgabe je einen **Lexer, Parser und Visitor generieren**.

    2.  Erstellen Sie analog zum Skript einen **AST-Builder**, der aus dem ANTLR-Parse-Tree einen AST entsprechend Ihrer abstrakten Syntax erzeugt. Nutzen Sie das **Visitor-Pattern**. Diskutieren Sie:

        -   Welchen generischen Typ brauchen Sie für das Ableiten des generierten `XyzBaseVisitor`?
        -   Welche der `visitXYZ()`-Methoden sollten Sie überschreiben, welche nicht? Begründen Sie Ihre Aussage.

3.  C-Expr Pipeline

    Testen Sie die neue C-Expr-Pipeline: Implementieren Sie die **obigen Beispiele in JUnit** und führen Sie diese jeweils auf den **beiden Varianten** aus (RD-Parser, ANTLR + AST-Builder). Was beobachten Sie?

> [!TIP]
>
> **Hinweis**: Sie können die Funktionalität aus dem C-Int-Lexer und -RD-Parser als Basis per Copy&Paste übernehmen und für C-Expr ergänzen/umbauen. Die gestuften Regeln vertragen sich nicht gut mit dem sonst in diesem Kurs praktizierten Ableiten `class RdParserCexpr extends RdParserCint`, weshalb wir hier an dieser Stelle darauf verzichten.

##### Schritt 6: Interpreter-Pipeline für C-Expr

Implementieren Sie nun den **Interpreter für C-Expr** in einer Klasse `InterpreterCexpr`. Dabei soll wie üblich in diesem Kurs gelten `class InterpreterCexpr extends InterpreterCint`.

Ergänzen Sie analog zum Skript die neuen Fälle für C-Expr durch Überschreiben von `eval()`. Rufen Sie für die bisherigen C-Int-Fälle `super.eval(expr)` auf.

Testen Sie Ihren Interpreter mit JUnit mit den obigen Beispielen. Dabei soll wie bei L-Expr gelten: `class InterpreterCexprTest extends InterpreterCintTest`.

> [!IMPORTANT]
>
> Der Interpreter bekommt als Eingabe den AST und ist damit unabhängig vom konkreten Parser!
>
> Testen Sie Ihren Interpreter sowohl mit dem handgeschriebenen RD-Parser als auch mit dem ANTLR-Parser plus AST-Builder.

Vergleichen Sie die Resultate der Testfälle von `InterpreterCexpr` mit dem mit g++/clang übersetzten nativen C++-Code. Gibt es Unterschiede? Woran liegt das?

#### A4.3: Vertiefung: ANTLR und Stolperfallen (\*\*\*)

Betrachten Sie die folgende ANTLR-Grammatik:

``` antlr
foo  :  (ID '(' ')' '=' '0' | ID | NUM) EOF ;

ID      : [a-z][a-zA-Z]* ;
NUM     : [0-9]+ ;
WS      : [ \t\n]+ -> skip ;
```

Was passiert bei der Eingabe von `10` und `01` und `a() = 0`, wie sieht der Parse-Tree aus? Was passiert bei der Eingabe von `0`?

Erklären Sie die Resultate.

<a id="id-98118cc81d6a530ca49ad4f799cdefcae735a708"></a>

### Blatt 05: L-Var und C-Var (Variablen, State, Scopes)

#### A5.1: L-Var: Scopes und Tiefenwerte verfolgen (\*)

Betrachten Sie das folgende L-Var-Programm:

``` clojure
(def x : int 10)

(let ((y : int 2))
  (+ x y)
  (let ((x : int 5))
    (+ x y))
  (+ x y))
```

Skizzieren Sie die Arbeit des Nameresolvers:

1.  Zeichnen Sie den Scope-Baum und tragen Sie in jeden Scope die dort definierten Variablen ein.
2.  Gehen Sie die Statements und Expressions in der Reihenfolge durch, in der der Resolver sie besucht. Notieren Sie dabei, wann ein neuer Scope betreten und wieder verlassen wird.
3.  Ordnen Sie jede `VarExpr` der passenden `VarDecl` zu.
4.  Geben Sie für jede `VarExpr` den von `scope.resolve(name)` gelieferten `depth`-Wert an.

#### A5.2: L-Var: `NameResolverLvar#resolve()` ergänzen (\*)

Sie haben im Skript für L-Var den Nameresolver `NameResolverLvar` kennengelernt. Dabei wurde die Implementierung für die AST-Knoten `ExprStmt` (`Stmt`) sowie `SubExpr`, `MulExpr` und `DivExpr` (alle drei `Expr`) nicht gezeigt.

<details>

``` java
public class NameResolverLvar {
    protected SemaInfo sema;
    protected Scope scope;

    public SemaInfo resolve(List<Stmt> stmts, SemaInfo semaInfo) {
        sema = semaInfo;  scope = sema.globalScope;
        stmts.forEach(this::resolve);
        return sema;
    }

    protected void resolve(Stmt stmt) {
        sema.scopes.put(stmt, scope);

        switch (stmt) {
            case VarDecl(var name, var type, var init) -> {
                init.ifPresent(this::resolve);
                resolve(type);
                scope.bind(name, stmt);
            }
            case BlockStmt(var s) -> {
                scope = new Scope(scope);
                s.forEach(this::resolve);
                scope = scope.parent();
            }
            default -> throw new RuntimeException("unexpected statement");
        }
    }

    protected void resolve(Expr expr) {
        switch (expr) {
            case IntLiteral _ -> { } // nothing to do
            case AddExpr(var l, var r) -> List.of(l, r).forEach(this::resolve);
            case VarExpr e -> {
                var res = scope.resolve(e.name());
                sema.decls.put(e, res);
            }
            default -> throw new RuntimeException("unexpected expression");
        }
    }
}
```

</details>

Skizzieren Sie die fehlenden Fälle in `resolve(stmt)` und `resolve(expr)` für `ExprStmt`, `SubExpr`, `MulExpr` und `DivExpr` in Java.

#### A5.3: L-Var: Von `depth` zum Laufzeitwert (\*)

Betrachten Sie erneut das Programm von oben:

``` clojure
(def x : int 10)

(let ((y : int 2))
  (+ x y)
  (let ((x : int 5))
    (+ x y))
  (+ x y))
```

Der Nameresolver hat für jede `VarExpr` eine Tiefe berechnet. Der Interpreter verwendet diese Tiefe, um vom aktuellen `Env` aus das passende Environment auszuwählen.

1.  Skizzieren Sie die Environments während der Ausführung schrittweise.
2.  Erklären Sie anhand des inneren `(+ x y)`, warum `x` und `y` über unterschiedliche Tiefen aufgelöst werden.
3.  Was würde im Interpreter schiefgehen, wenn für das innere Vorkommen von `x` fälschlich die Tiefe des globalen `x` gespeichert wäre?

#### A5.4: C-Var: Variablen, State und nested Scopes (\*\*)

Wir erweitern **C-Expr aus dem letzten Übungsblatt zu C-Var**. Dabei ergänzen wir u.a. Variablendeklarationen, Zuweisungen und Blöcke mit eigenen Scopes.

> [!TIP]
>
> Nutzen Sie Ihre bestehende **ANTLR-Pipeline** aus C-Expr als Ausgangspunkt. Erweitern Sie die ANTLR-Grammatik, leiten Sie den AST-Builder und die übrigen Komponenten von den entsprechenden C-Expr-Bausteinen ab und ergänzen Sie die neuen Fälle. Ein handgeschriebener Lexer oder RD-Parser ist ab diesem Blatt nicht (mehr) erforderlich.

> [!IMPORTANT]
>
> ##### Waschzettel: In (Mini-) C++ sieht es so aus ...
>
> | Zweck | L-Var (Lispy) | C-Var (Mini-C++) |
> |:---------------------|:----------------------------|:--------------------|
> | Variable definieren (mit Initialisierung) | `(def x : int 10)` | `int x = 10;` |
> | Variable definieren (Defaultwert) | `(def x : int)` | `int x;` |
> | Zuweisung an Variablen | n.a. | `x = 2;` |
> | Variable lesen (Teil eines Ausdruck) | `x` | `x` |
> | Nested Scopes | `(def x : int 10) (let ((a : int 2) (x : int 3)) (+ a x))` | `int x=10; { int a=2; int x=3; a+x; }` |
>
> Ein `let` öffnet in Lispy einen neuen lokalen Scope mit lokalen Variablen:
>
> ``` clojure
> (def x : int 10)
> (let ((a : int 2)
>       (x : int 3))
>   (+ a x))
> ```
>
> In C++ nutzen wir dafür die geschweiften Klammern:
>
> ``` cpp
> int x=10;
> {
>     int a=2;
>     int x=3;
>     a+x;
> }
> ```
>
> Für C-Var gelten die folgenden Festlegungen:
>
> -   Variablen haben den Typ `int` und können bei der Definition mit einem Ausdruck initialisiert werden.
> -   Eine Variable darf in ihrer Initialisierung nicht auf sich selbst verweisen.
> -   Eine Variable darf innerhalb desselben Scopes nur einmal definiert werden.
> -   Eine Definition in einem inneren Scope darf eine Definition in einem äußeren Scope verdecken (*shadowing*).
> -   Variablenzugriffe werden lexikalisch aufgelöst.
> -   Es darf keine Zugriffe (lesend, schreibend) auf nicht sichtbare Variablen geben.
> -   Zuweisungen dürfen in C-Var nur an Variablen erfolgen.
> -   Der Nameresolver speichert für jede Variablenreferenz (auch für die Zielvariable einer Zuweisung!) die Tiefe, die der Interpreter später zum Zugriff auf das passende Environment verwendet.
> -   Ein C-Var-Programm besteht aus einer **Folge von Statements**.
> -   **Abweichungen** vom "echten" C++:
>     -   Zuweisungen ergeben in Mini-C++ keinen Wert (sind also Statements und nicht Expressions).
>     -   Der Wert des zuletzt ausgewerteten Expression-Statements ist der Rückgabewert des Interpreters.
>     -   Der Interpreter nutzt für Integer-Variablen den Defaultwert `0`, falls eine Variable nicht vom User initialisiert wird.

##### Schritt 1: C-Var ausprobieren

Wir wollen Variablendeklarationen, Zuweisungen und Blockverhalten zunächst direkt in C++ ausprobieren.

Schreiben Sie ein C++-Programm `var.cpp` mit dem üblichen `main()`-Block und den folgenden Statements:

``` cpp
int x = 10;
x = x + 1;
x + 2;
{
    int y = 3;
    x + y;
}
```

Ergänzen Sie an geeigneten Stellen `std::cout`-Ausgaben, sodass die Werte vor und nach der Zuweisung sowie im und nach dem Block sichtbar werden.

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren Erwartungen entspricht.

##### Schritt 2: C-Var-Grammatiken und AST ergänzen

1.  Ergänzen Sie die **konkrete Grammatik** um passende Regeln für die neuen Sprachkonstrukte. Orientieren Sie dabei am Vorgehen im Skript.

2.  Leiten Sie aus der konkreten Grammatik die notwendigen Ergänzungen Ihrer **ANTLR-Grammatik** aus C-Expr ab.

3.  Ergänzen Sie die **abstrakte Grammatik** und leiten Sie daraus die neuen Knotentypen für den AST ab.

4.  Leiten Sie Ihren C-Expr-AST-Builder zu einem **C-Var-AST-Builder** ab. Überschreiben Sie die benötigten `visitXYZ()`-Methoden und erläutern Sie kurz, welche bisherigen Methoden Sie weiterverwenden können.

##### Schritt 3: Nameresolver und Scopes

Implementieren Sie einen `NameResolverCvar`. Orientieren Sie sich am Vorgehen im Skript.

Testen Sie den Resolver mindestens mit diesen Fällen:

``` cpp
int x = 1;
x + 2;
```

``` cpp
int x = 1;
{
    int y = x + 2;
    y + x;
}
```

``` cpp
int x = 1;
{
    int x = 2;
    x + 1;
}
```

Prüfen Sie für diese Tests, ob die richtigen Namen im richtigen Scope gebunden wurden und die korrekte Tiefeninformation berechnet wurde.

Erstellen Sie außerdem noch **Negativtests**: Welche Eingaben sollte der Nameresolver zurückweisen?

##### Schritt 4: Interpreter und Environments

Erweitern Sie Ihren C-Expr-Interpreter zu einem `InterpreterCvar`. Ergänzen Sie eine `Env`-Struktur, die Namen und Laufzeitwerte speichert und auf das Eltern-Environment verweist.

Erläutern Sie, welche Informationen der Interpreter aus der Sidetable benötigt.

Legen Sie fest, welchen Wert Ihr Interpreter für ein Programm zurückgibt. Orientieren Sie sich dabei an der L-Var-Semantik: Der Wert des letzten ausgewerteten Expression-Statements wird zurückgegeben; falls keines vorkommt, wird ein Einheitswert zurückgegeben.

Ergänzen Sie Ihre JUnit-Tests so, dass die neuen Sprachkonstrukte in der Pipeline getestet werden.

Vergleichen Sie das beobachtbare Verhalten Ihres Interpreters mit einem entsprechenden C++-Programm (clang/g++). Welche Unterschiede ergeben sich durch die Festlegungen von Mini-C++?

#### A5.5: Vertiefung: Namensauflösung (\*\*\*)

Betrachten Sie:

``` cpp
int x = 1;
{
    int x = x + 1;
}
```

Was passiert bei der Namensauflösung des `x` im Initialisierungsausdruck? Vergleichen Sie das mit dem Verhalten des "echten" C++.

<a id="id-a5500f88117058f00686dab12ad71c93a04aec4a"></a>

### Blatt 06: L-If und C-If (Bool, If/Else, Schleifen)

#### A6.1: L-If: Typen von Programmen bestimmen (\*)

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

#### A6.2: C-If: Bool, Schleifen und Verzweigungen (\*\*)

Wir erweitern C-Var aus dem letzten Übungsblatt zu **C-If**. Unterstützt wird die in dieser Aufgabe festgelegte Mini-C++-Teilmenge: Datentyp `bool` und einige Vergleichsoperatoren, Verzweigungen mit `if`/`else` und verschiedene Schleifen.

> [!TIP]
>
> Nutzen Sie Ihre bestehende **ANTLR-Pipeline** aus C-Var als Ausgangspunkt. Erweitern Sie die ANTLR-Grammatik, leiten Sie den AST-Builder und die übrigen Komponenten zu den entsprechenden C-If-Bausteinen ab und ergänzen Sie die neuen Fälle.

> [!IMPORTANT]
>
> ##### Waschzettel: In (Mini-) C++ sieht es so aus ...
>
> | Zweck | L-If (Lispy) | C-If (Mini-C++) |
> |:----------------|:----------------------------|:-------------------------|
> | Wahrheitswerte | `true`, `false` | `true`, `false` |
> | Typ | `bool` | `bool` |
> | Vergleiche | `(< 4 5)`, `(> 5 2)`, `(== true true)`, `(!= true false)` | `4 < 5`, `5 > 2`, `true == true`, `true != false` |
> | Verzweigung (ohne `else`-Teil) | `(if eform sform+)` | `if (cond) { stmt+ }` |
> | Verzweigung (mit `else`-Teil) | `(if eform sform+ (else sform+))` | `if (cond) { stmt+ } else { stmt+ }` |
> | Schleifen | `(times 5 (i) sform+)` | `int i=0; while (i<5) { stmt+; i=i+1; }` |
> | Schleifen (`for`) | n.a. | `for (int i=0 ; i<5 ; i=i+1) { stmt+ }` |
>
> In C++ können Sie in den Blöcken der Verzweigung oder Schleifen auch mehrere Statements ausführen (wie in Lispy auch). Die `for`-Schleife muss nur in der gezeigten Syntax unterstützt werden: `for (vardecl ; condition ; update) { stmt+ }`, wobei bei der Deklaration der Laufvariablen eine Initialisierung notwendig ist. Die Laufvariable ist nur im Inneren der Schleife sichtbar.

##### Schritt 1: C-If ausprobieren

Wir wollen die neuen Features zunächst direkt in C++ ausprobieren.

Schreiben Sie ein C++-Programm `if.cpp` mit dem üblichen `main()`-Block und untersuchen Sie aktiv die neuen Features von Mini-C++. Ergänzen Sie an geeigneten Stellen `std::cout`-Ausgaben, sodass die Werte sichtbar werden.

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren Erwartungen entspricht.

##### Schritt 2: C-If-Grammatiken und AST ergänzen

1.  Ergänzen Sie die **konkrete Grammatik** um passende Regeln für die neuen Sprachkonstrukte. Orientieren Sie dabei am Vorgehen im Skript.

    Legen Sie Regeln sowohl für `for`- als auch `while`-Schleifen an.

    **Priorität und Assoziativität**: Wie ist der Vorrang der Vergleichsoperatoren in C++ gegenüber den bereits vorhandenen arithmetischen Operatoren? Wie werden beispielsweise `1 < 2 == 11 > 22` und `1 + 2 < 11 * 22` korrekt geklammert?

2.  Leiten Sie aus der konkreten Grammatik die notwendigen Ergänzungen Ihrer **ANTLR-Grammatik** ab. Berücksichtigen Sie dabei die Vorrangregeln für die Vergleichsoperatoren.

3.  Ergänzen Sie die **abstrakte Grammatik** und leiten Sie daraus die neuen Knotentypen für den AST ab.

    Legen Sie dabei **keinen** eigenen Knoten für `for`-Schleifen an!

4.  Leiten Sie den **AST-Builder** für C-If vom C-Var-AST-Builder ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

    Führen Sie in der `visitXYZ()`-Methode für die `for`-Regel ein *Desugaring* durch und stellen Sie eine geparste `for`-Schleife im AST als `while`-Schleife dar. Achten Sie dabei insbesondere auf den Gültigkeitsbereich der in `for` deklarierten Variable!

##### Schritt 3: Nameresolver ableiten und ergänzen

Leiten Sie den Nameresolver für C-If von `NameResolverCvar` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

##### Schritt 4: Typechecker erstellen

Schreiben Sie einen Typechecker `TypeCheckerCif` und binden Sie diesen in Ihre C-If-Pipeline ein. In C++ gilt wie in Lispy "**Truthiness**" im booleschen Kontext. Orientieren Sie sich am Vorgehen im Skript. Testen Sie Ihren Code.

##### Schritt 5: Interpreter ableiten und ergänzen

Leiten Sie den Interpreter für C-If von `InterpreterCvar` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

#### A6.3: Vertiefung: Typechecker (\*\*\*)

Formulieren Sie die Typregel für `times`. Nutzen Sie dabei die Notation $\Gamma \vdash e : \tau$ für Ausdrücke und $\Gamma \vdash s : \texttt{ok}$ für typkorrekte Statements. Achten Sie insbesondere darauf, welchen Typ der Zählerausdruck haben muss und welchen Typ die gebundene Zählvariable besitzt.

<a id="id-b865d67651b916d9b6ac96b25d4af778e48bef50"></a>

### Blatt 07: L-Fun und C-Fun (Funktionen)

#### A7.1: L-Fun: Ablauf von Funktionen und Scopes/Closures (\*)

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

#### A7.2: L-Fun: Definition von Builtin-Funktionen (\*\*)

Im Skript wurde `print : int -> void` als native Funktion in die Lispy-Pipeline eingebunden.

Entwerfen Sie eine Funktion mit **mindestens zwei Parametern** und einem **nicht-`void`-Rückgabetyp**. Geben Sie ihre Definition mittels `BuiltinFunDef` an.

Funktioniert Ihr Builtin unmittelbar mit dem im Skript gezeigten Tooling? Unterscheiden Sie dabei zwischen der **Typprüfung des Aufrufs** und der **Java-Implementierung**, die die ausgewerteten `Value`-Objekte verarbeitet. Welche Annahmen muss diese Implementierung über Anzahl und Typen der Argumente machen?

#### A7.3: C-Fun: Funktionen in Mini-C++ (\*\*)

Wir erweitern C-If aus dem letzten Übungsblatt zu **C-Fun**. Ausgangspunkt ist Ihre bestehende ANTLR-Pipeline aus C-If.

> [!IMPORTANT]
>
> ##### Waschzettel: In (Mini-) C++ sieht es so aus ...
>
> | Zweck | L-Fun (Lispy) | C-Fun (Mini-C++) |
> |:--------------|:----------------------------|:---------------------------|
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
> -   **Funktionsdefinitionen** werden auf **oberster Ebene *gehoistet***. Deshalb sind gegenseitige Aufrufe ohne Vorwärtsdeklaration in C-Fun zulässig.
> -   `return` mit Ausdruck ist in Funktionen mit Rückgabewert zulässig. Eine `void`-Funktion endet am Ende ihres Körpers.
> -   `print_int : int -> void` steht als native Funktion zur Ausgabe von Integern auf der Konsole zur Verfügung.
>
> <details>
> <summary><strong>Abgrenzung zu echtem C++</strong></summary>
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
> </details>

##### Schritt 1: C-Fun ausprobieren

Wir wollen die neuen Features zunächst direkt in C++ ausprobieren.

Schreiben Sie ein C++-Programm `fun.cpp` mit dem üblichen `main()`-Block und untersuchen Sie aktiv die neuen Features von Mini-C++. Ergänzen Sie an geeigneten Stellen `std::cout`-Ausgaben, sodass die Werte sichtbar werden.

Übersetzen Sie es mit g++/clang und prüfen Sie, ob jeweils das Ergebnis Ihren Erwartungen entspricht.

##### Schritt 2: C-Fun-Grammatiken und AST ergänzen

1.  Ergänzen Sie die **konkrete Grammatik** um passende Regeln für die neuen Sprachkonstrukte. Orientieren Sie sich dabei am Vorgehen im Skript.

2.  Leiten Sie aus der konkreten Grammatik die notwendigen Ergänzungen Ihrer **ANTLR-Grammatik** ab.

3.  Ergänzen Sie die **abstrakte Grammatik** und leiten Sie daraus die neuen Knotentypen für den AST ab.

4.  Leiten Sie den **AST-Builder** für C-Fun vom C-If-AST-Builder ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

##### Schritt 3: Nameresolver ableiten und ergänzen

Leiten Sie den Nameresolver für C-Fun von `NameResolverCif` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

##### Schritt 4: Typechecker ableiten und ergänzen

Leiten Sie den Typechecker für C-Fun von `TypeCheckerCif` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

##### Schritt 5: Interpreter ableiten und ergänzen

Leiten Sie den Interpreter für C-Fun von `InterpreterCif` ab und ergänzen Sie die neuen Regeln. Testen Sie Ihren Code.

#### A7.4: Vertiefung: Have Yourself a Merry Little Closure (\*\*\*)

In L-Fun sind Funktionen Werte. Im Skript wurde gezeigt, wie man Funktionen an Variablen bindet und aus einer Funktion zurückgibt. Untersuchen Sie nun, wie eine Funktion **als Argument** an eine andere Funktion übergeben wird.

1.  Schreiben Sie ein kurzes L-Fun-Programm mit einer Funktion `applyTwice()`, die eine Funktion vom Typ `((int) -> int)` und einen Integer entgegennimmt. Sie soll die übergebene Funktion zweimal hintereinander anwenden und das Ergebnis zurückgeben.
2.  Übergeben Sie `applyTwice()` einmal eine benannte Funktion und einmal eine Closure. Geben Sie für beide Aufrufe das erwartete Ergebnis an.
3.  Skizzieren Sie für diese Aufrufe den relevanten AST, die Typprüfung des Funktionsparameters und die Environment-Kette beim Ausführen.
4.  Erläutern Sie, warum der Typechecker in unserer Lispy-Implementierung beim Aufruf über den Parameter keine Defaultparameter der übergebenen Funktion nutzen kann.

#### A7.5: Vertiefung: All I Want for Christmas Is REPL (\*\*\*)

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

> [!NOTE]
>
> <details >
> <summary><strong>👀 Quellen</strong></summary>
>
> <div id="refs" class="references csl-bib-body hanging-indent">
>
> <div id="ref-Aho2023" class="csl-entry">
>
> Aho, A. V., M. S. Lam, R. Sethi, J. D. Ullman, und S. Bansal. 2023. *Compilers: Principles, Techniques, and Tools, Updated 2nd Edition by Pearson*. Pearson India. <https://learning.oreilly.com/library/view/compilers-principles-techniques/9789357054881/>.
>
> </div>
>
> <div id="ref-Grune2012" class="csl-entry">
>
> Grune, D., K. van Reeuwijk, H. E. Bal, C. J. H. Jacobs, und K. Langendoen. 2012. *Modern Compiler Design*. Springer.
>
> </div>
>
> <div id="ref-hopcroft2003" class="csl-entry">
>
> Hopcroft, J. E., R. Motwani, und J. D. Ullman. 2003. *Einführung in die Automatentheorie, formale Sprachen und Komplexitätstheorie*. I theoretische informatik. Pearson Education Deutschland GmbH.
>
> </div>
>
> <div id="ref-Nystrom2021" class="csl-entry">
>
> Nystrom, R. 2021. *Crafting Interpreters*. Genever Benning. <https://github.com/munificent/craftinginterpreters>.
>
> </div>
>
> <div id="ref-Parr2010" class="csl-entry">
>
> Parr, T. 2010. *Language Implementation Patterns*. Pragmatic Bookshelf. <https://learning.oreilly.com/library/view/language-implementation-patterns/9781680500097/>.
>
> </div>
>
> <div id="ref-Parr2014" class="csl-entry">
>
> Parr, T. 2014. *The Definitive ANTLR 4 Reference*. Pragmatic Bookshelf. <https://learning.oreilly.com/library/view/the-definitive-antlr/9781941222621/>.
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
> <div id="ref-Torczon2012" class="csl-entry">
>
> Torczon, L., und K. Cooper. 2012. *Engineering a Compiler*. Morgan Kaufmann. <https://learning.oreilly.com/library/view/engineering-a-compiler/9780080916613/>.
>
> </div>
>
> </div>
>
> </details>

------------------------------------------------------------------------

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, this work is licensed under CC BY-SA 4.0.

**Exceptions:**

-   Screenshot of ["Language Brainfuck"](https://99-bottles-of-beer.net/language-brainfuck-2542.html) by Michal Wojciech Tarnowski on 99-bottles-of-beer.net
-   Abzählreim "99 Bottles of Beer" nach ["Lyrics of the song 99 Bottles of Beer"](https://www.99-bottles-of-beer.net/lyrics.html) on 99-bottles-of-beer.net
-   ["Language Java"](https://www.99-bottles-of-beer.net/language-java-4.html) by Sean Russell on 99-bottles-of-beer.net
-   ["Language Haskell"](https://www.99-bottles-of-beer.net/language-haskell-1070.html) by Iavor on 99-bottles-of-beer.net
-   [A Map of the Territory (mountain.png)](https://github.com/munificent/craftinginterpreters/blob/master/site/image/a-map-of-the-territory/mountain.png) by [Bob Nystrom](https://github.com/munificent) on Github.com ([MIT](https://github.com/munificent/craftinginterpreters/blob/master/LICENSE))
-   ["Language Prolog"](https://www.99-bottles-of-beer.net/language-prolog-965.html) by M@ on 99-bottles-of-beer.net
-   ["Language C"](https://www.99-bottles-of-beer.net/language-c-116.html) by Bill Wein on 99-bottles-of-beer.net
-   [Clojure.org: Learn Clojure](https://clojure.org/guides/learn/syntax#_structure_vs_semantics)

<blockquote><p><sup><sub><strong>Last modified:</strong> e71cafd 2027-01-02 lclass: add explanation to offset calculation<br></sub></sup></p></blockquote>
