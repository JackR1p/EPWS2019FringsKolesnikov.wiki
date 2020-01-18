## Erfordernisse
Als <**spezifischer Benutzer**> muss man <**X**> <**wissen/verfügbar haben**>, um <**Y**> <**entscheiden/tun**> zu können.

Begriff **Abnehmer** umfasst: Student, Vegetarier/Veganer, Eltern mehr köpfiger Familien, Rentner, Restaurants, Gaststätten, Mensen, Caterer und Hilfsorganisationen

* Als Abnehmer muss man den Haltbarkeitszeitraum von Lebensmitteln wissen, um diese vor Ablauf ihrer Haltbarkeit verbrauchen zu können.
* Als Abnehmer muss man die Art der Lagerung von Lebensmitteln wissen, um die maximale Haltbarkeit der Waren zu garantieren.
* Als Abnehmer muss man Anzeichen für schlecht gewordene Lebensmittel kennen, um sich vor dem Verzehr von verdorbenen Lebensmitteln zu schützen.
* Als Abnehmer muss man den Inhalt seines Lebensmittel Inventars wissen, um zu erkennen von welchen Waren man zu viel oder zu wenig besitzt.
* Als Abnehmer muss man Rezepte zur Herstellung von Gerichten verfügbar haben, um Mahlzeiten korrekt zubereiten zu können.
* Als Abnehmer muss man die Mengen an Zutaten für ein Gericht wissen, um für eine bestimmte Anzahl an Menschen kochen zu können.
* Als Abnehmer muss man Methoden zur Weiterverarbeitung von Lebensmitteln wissen, um diese verbrauchen zu können.
* Als Abnehmer muss man die Inhaltsstoffe der zu verwendenden Produkte wissen, um bei Unverträglichkeiten nur verträgliche Produkte zu nutzen.
* Als Abnehmer muss man die Anzahl eines vorhandenen Produktes wissen, um bei der Planung von Gerichten seinen vorhandenen Bestand immer im Auge behalten zu können.
* Als Abnehmer muss man Möglichkeiten zur Schenkung von nicht brauchbaren Produkten verfügbar haben, um eine Lebensmittelverschwendung zu verhindern. 
* Als Abnehmer muss man ein System und seine Möglichkeiten verstanden haben um es optimal nutzen zu können.
* Als Vegetarier/Veganer muss man Alternative Inhaltsstoffe zu Rezepten kennen, um Gerichte aufgrund der ausgesuchten Ernährungsweise zubereiten zu können.
* Als Ernährungsberater muss man die Kalorien der Produkte kennen, um seinen Klienten für eine optimale Beratung zur Verfügung zu stehen.

## Anforderungen
### Funktionale Anforderungen

* Das System muss dem Benutzer die Möglichkeit bieten, neue Waren dem Lebensmittelinventar manuell oder automatisch hinzuzufügen.
* Das System muss fähig sein, dem Benutzer den Haltbarkeitszeitraum von Lebensmitteln anzuzeigen und diesen immer auf einen aktuellen Stand halten.
* Das System muss dem Benutzer die Möglichkeit bieten, das Ablaufdatum von Lebensmitteln manuell/automatisch einzugeben und den Haltbarkeitszeitraum anhand des aktuellen Datums zu berechnen.
* Das System muss fähig sein, dem Benutzer die durchschnittliche Haltbarkeit von Lebensmitteln mitzuteilen.
* Das System muss fähig sein, den Benutzer über den Unterschied zwischen Mindesthaltbarkeit und tatsächlicher Haltbarkeit aufzuklären.
* Falls Lebensmittel drohen in näherer Zukunft abzulaufen, muss das System fähig sein, dem Benutzer diesbezüglich eine Warnung mitzuteilen.
* Falls Waren geöffnet, jedoch nicht verbraucht und wieder zurück gestellt werden, muss das System fähig sein, den Haltbarkeitszeitraum zu aktualisieren und überarbeitet anzuzeigen.
* Das System muss dem Benutzer die Möglichkeit bieten, Einträge im System nach Verbrauch der Lebensmittel zu entfernen.
* Das System muss fähig sein, dem Benutzer Informationen zur richtigen Lagerung von Produkten bereitzustellen, damit für eine maximale Haltbarkeit bei Lebensmitteln gesorgt ist.
* Das System muss fähig sein, dem Benutzer mitzuteilen, dass der Haltbarkeitszeitraum immer in Bezug auf die richtige Art der Lagerung berechnet wird.
* Das System muss dem Benutzer die Möglichkeit bieten, Informationen zu einzelnen Produkten gezielt heraussuchen zu können.
* Das System muss fähig sein, den Benutzer auf Merkmale von schlecht gewordenen Lebensmitteln hinzuweisen.
* Das System muss fähig sein, dem Benutzer den Inhalt seines Lebensmittel Inventars in einer Übersicht anzuzeigen.
* Das System muss fähig sein, den angezeigten Inhalt nach der Länge der Haltbarkeit zu sortieren, damit Lebensmittel die drohen abzulaufen dem Benutzer immer als erstes ins Auge fallen.
* Das System muss dem Benutzer die Möglichkeit bieten, den Sortier-Algorithmus des Inhalts individuell anzupassen.
* Das System muss dem Benutzer die Möglichkeit bieten, eine Anzahl von bestimmten Lebensmitteln anzugeben.
* Das System muss dem Benutzer die Möglichkeit bieten, die Anzahl von Lebensmitteln zu erhöhen bzw. zu verringern, damit die Inhaltsübersicht immer auf einem aktuellen Stand ist.
* Das System muss fähig sein, anhand einer Analyse des Inhalts passende Rezepte bzw. Verarbeitungsmethoden von Lebensmitteln bereitzustellen. 
* Das System muss dem Benutzer die Möglichkeit bieten, nach Rezepten zur Verwendung bestimmter Lebensmittel zu suchen.
* Das System muss fähig sein, dem Benutzer die Anzahl der Zutaten und die Art der Zubereitung bereitzustellen, damit die Rezepte verstanden und korrekt nach gekocht werden könne.
* Neben Rezepten zum kochen, muss das System muss dem Benutzer die Möglichkeit bieten, Wege zur Weiterverwendung von Lebensmitteln heraussuchen zu können, damit diese nicht verschwendet werden.
* Falls das System für einen Rezeptvorschlag nicht genügend Zutaten im Eintrag finden kann, muss es fähig sein, dem Benutzer für einen Zukauf von Lebensmitteln zu raten.
* Das System muss fähig sein, den Benutzer über die Inhaltsstoffe in Produkten aufzuklären, damit bei Unverträglichkeiten keine schädlichen Produkte eingenommen werden.
* Das System muss dem Benutzer die Möglichkeit geben, Rezepte mit unverträglichen Zutaten aus den Rezeptvorschlägen zu filtern.
* Das System muss fähig sein, dem Benutzer Informationen zur Schenkung bzw. Spende von Lebensmitteln bereitzustellen.

### Nicht funktionale Anforderungen
* Das System muss dem Benutzer die Möglichkeit bieten, die Einträge im System unkompliziert zu entfernen.
* Das System muss dem Benutzer die Möglichkeit bieten neue Einträge schnell und unkompliziert dem System hinzuzufügen.
* Das System muss fähig sein dem Benutzer die Haltbarkeitszeiträume zuverlässig und überschaubar anzuzeigen.
* Das System muss fähig sein, den Unterschied zwischen Mindesthaltbarkeit und tatsächlicher Haltbarkeit kurz und verständlich zu erklären.
* Das System muss fähig sein, den Benutzer über eine schnelle Verbindung in den Bearbeitungsmodus von Produkten wechseln zu lassen.
* Die Dialogschritte des Systems müssen verständlich dem Benutzer präsentiert werden.