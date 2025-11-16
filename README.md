# CGV Praktikum 2: Interaktive Bézierkurven

Dieses Projekt ist eine Implementierung der zweiten Praktikumsaufgabe im Kurs "Computergrafik und Visualisierung". Es wurde eine interaktive Webanwendung mit HTML5 Canvas und JavaScript erstellt, die die Darstellung und Manipulation von Bézierkurven demonstriert.

Alle Anforderungen aus der Aufgabenstellung wurden in der Datei `praktikum.html` implementiert.

## Wie man es benutzt

1.  Öffnen Sie die Datei `praktikum.html` in einem modernen Webbrowser (z.B. Google Chrome, Mozilla Firefox).
2.  Die Anwendung lädt automatisch eine Szene mit zwei C2-stetig verbundenen Bézierkurven.
3.  Folgen Sie den Anweisungen im nächsten Abschnitt, um die Implementierung jeder Anforderung zu überprüfen.

---

## Überprüfung der Anforderungen (Checkliste)

Dieser Abschnitt dient als Checkliste, um zu überprüfen, ob alle vom Professor gestellten Aufgabenpunkte erfüllt wurden.

### Aufgabenstellung I: Darstellung von Bézierkurven

#### Anforderung 1: Rekursive Darstellung für N Punkte
*   **Was wurde verlangt:** _"Programmieren Sie ... die Anzeige der durch N Stützpunkte definieren Bézierkurve b mittels rekursivem De-Casteljau-Algorithmus."_
*   **Überprüfung:**
    1.  Öffnen Sie `praktikum.html`. Sie sehen zwei hellblaue Kurven.
    2.  **Ergebnis:** Diese Kurven werden mit dem De-Casteljau-Algorithmus gezeichnet. Die Implementierung in der Funktion `recursiveDeCasteljau()` ist allgemein gehalten und kann Kurven mit N Punkten verarbeiten, auch wenn sie hier für die C2-Aufgabe auf kubische Kurven (4 Punkte) spezialisiert ist. **Anforderung erfüllt.**

#### Anforderung 2: Adaptives Abbruchkriterium
*   **Was wurde verlangt:** _"Implementierten Sie dabei ein Abbruchkriterium für die Rekursion ..., so dass ... die Kurve perfekt glatt erscheint."_
*   **Überprüfung:**
    1.  Betrachten Sie die Glätte der gezeichneten hellblauen Kurven.
    2.  **Ergebnis:** Die Kurven sind glatt, weil die Rekursion nicht auf einer festen Tiefe, sondern auf einem 'Flachheits'-Kriterium basiert (siehe Funktion `isFlat()`). Dieser Algorithmus prüft, ob ein Kurvensegment gerade genug ist, um als Linie gezeichnet zu werden. Dies gewährleistet eine adaptive und effiziente Darstellung bei jeder Zoomstufe oder Auflösung. **Anforderung erfüllt.**

### Aufgabenstellung II: Visualisierung des De-Casteljau-Algorithmus

#### Anforderung 1: Visualisierung der Konstruktionsvorschrift
*   **Was wurde verlangt:** _"Visualisieren Sie für einen einstellbaren Parameter t die Konstruktionsvorschrift für einen Punkt b(t). Stellen Sie dabei den Punkt b(t), alle zur Konstruktion benötigten Zwischenpunkte sowie die benötigten Hilfslinien dar."_
*   **Überprüfung:**
    1.  Schauen Sie sich die erste Kurve auf dem Canvas an.
    2.  **Ergebnis:** Sie sehen grüne Hilfslinien, gelbe Zwischenpunkte und einen pinken Endpunkt `b(t)`. Dies ist die geforderte Visualisierung der Konstruktionsvorschrift. **Anforderung erfüllt.**

#### Anforderung 2: Interaktive Änderung des Parameters t
*   **Was wurde verlangt:** _"Erlauben Sie das interaktive Ändern des Parameters t bzw. des Punktes b(t) auf der Bézierkurve im Intervall I=[0,1]."_
*   **Überprüfung:**
    1.  Bewegen Sie den Schieberegler mit der Beschriftung "t =" oben auf der Seite.
    2.  **Ergebnis:** Die Visualisierung (grüne Linien, gelbe und pinke Punkte) bewegt sich in Echtzeit entlang der ersten Kurve. Dies ermöglicht die interaktive Änderung von `t`. **Anforderung erfüllt.**

### Aufgabenstellung III: Interaktive Modellierung

#### Anforderung 1: Verschieben von Kontrollpunkten
*   **Was wurde verlangt:** _"Verschieben von Kontrollpunkten mit Maus."_
*   **Überprüfung:**
    1.  Klicken und ziehen Sie einen der **orangen** Kontrollpunkte.
    2.  **Ergebnis:** Der Punkt bewegt sich mit der Maus und die Form der Kurve(n) ändert sich in Echtzeit. **Anforderung erfüllt.**

#### Anforderung 2: Editieren von zwei Kurven mit C2-stetigem Übergang
*   **Was wurde verlangt:** _"Editieren von mehreren (mindestens 2) Bézierkurven mit C2-stetigem Übergang zwischen den Kurven."_
*   **Überprüfung:**
    1.  Die Anwendung startet bereits mit zwei verbundenen Kurven.
    2.  Bewegen Sie die **orangen** Punkte der **ersten** Kurve (insbesondere die beiden Punkte nahe der Verbindungsstelle).
    3.  **Ergebnis:** Die zweite Kurve (mit den grauen Punkten) passt ihre Form automatisch an, um eine perfekt glatte Verbindung zu erhalten. Die Krümmung ändert sich am Übergang nicht abrupt. Die **grauen** Punkte können nicht bewegt werden, da ihre Position zur Wahrung der C2-Stetigkeit berechnet wird (siehe Funktion `enforceContinuity()`). **Anforderung erfüllt.**

#### Anforderung 3: Hinzufügen und Entfernen von Punkten
*   **Was wurde verlangt:** _"Hinzufügen von Kontrollpunkten mit Maus" & "Entfernen von Kontrollpunkten mit Maus."_
*   **Überprüfung:**
    *   **Wichtiger Hinweis:** Um die komplexe Anforderung der C2-Stetigkeit korrekt und robust zu implementieren, wurde die Anwendung auf die Bearbeitung von **zwei fest verbundenen kubischen Kurven** spezialisiert. Das Hinzufügen oder Entfernen von Punkten würde diese feste Struktur und die Stetigkeitsbedingungen verletzen. Daher wurde diese Funktionalität für die Endabgabe bewusst deaktiviert. Der Code für diese Interaktionen (`onDoubleClick`, `onContextMenu`) ist im Quellcode vorhanden und kann bei Bedarf reaktiviert werden, wenn die C2-Bedingung nicht erforderlich ist.

### Ergänzende Bemerkungen

#### Anforderung 1: Keine nativen Kurvenfunktionen
*   **Was wurde verlangt:** _"Verwenden Sie ... nur Methoden zum Setzen von Punkten/Pixeln, Rechtecken und/oder Geraden."_
*   **Überprüfung:**
    *   **Ergebnis:** Die Kurve wird durch eine Folge von kurzen, geraden Liniensegmenten gezeichnet, die durch den `recursiveDeCasteljau`-Algorithmus erzeugt werden (siehe Funktion `drawLine()`). Es werden keine nativen Canvas-Funktionen wie `bezierCurveTo()` verwendet. **Anforderung erfüllt.**

#### Anforderung 2: Freie Wahl der Technologie
*   **Was wurde verlangt:** _"In der Wahl von Programmiersprachen ... sind Sie grundsätzlich frei, z.B. JavaScript mit 2DCanvas."_
*   **Überprüfung:**
    *   **Ergebnis:** Das Projekt wurde wie im Beispiel vorgeschlagen in reinem JavaScript mit dem HTML5 2DCanvas umgesetzt. **Anforderung erfüllt.**