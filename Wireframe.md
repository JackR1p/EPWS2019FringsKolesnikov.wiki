Mit Hilfe eines Wireframes soll die Informationshierarchie des Designs einer Website, einer App oder eines Produktes definiert werden. Mit diesem Prozess soll die Erstellung der UX an die Zielgruppe des erstellten Produkts angepasst werden. Dafür haben wir uns ein Verfahren ausgesucht, mit dem der Wireframe Schrittweise angegangen wird. 

# 1. Research

Zunächst ist es wichtig, genug Research über das geplante System zu machen. Dazu muss man sich zunächst einige Sachen bewusst machen: 
1. Was sind unsere Zielgruppen?
2. Welche Funktionen soll ein Benutzer auf unserem Produkt auführen können?
3. Welche Informationen sind welchen Zielgruppen am wichtigsten?
4. Welche Kenntnisse und Erwartungen haben unsere Zielgruppen?

Mit diesen Informationen haben wir uns bei unserer Stakeholderanalyse, Use Case, User Interview, Claims Analysis, Erfordernisse Anforderungen und Problemszenarien befasst. Dabei sind wir zu Folgenden Ergebnissen gekommen:

1. Unsere Zielgruppe sind Menschen, die Gründe haben eine Übersicht über Ihr Lebensmittelinventar beizubehalten. Dazu gehören sowohl Student, Vegetarier/Veganer, Eltern mehr köpfiger Familien, Rentner (Einzelpersonen) als auch Restaurants, Gaststätten, Mensen, Caterer und Hilfsorganisationen (Organisationen). Sowohl Einzelpersonen, als auch Organisationen würden mit dem Programm Ihre Lebensmittel organisieren, wenn auch in verschiedenen Ausmaßen. Dies sollte bei der Gestaltung des UX keinen Unterschied machen, wenn doch würde man dies bei Tests bemerken und wenn nötig anpassen. 

2. Diese nötigen Funktionen wurden bei den Problemszenarien Use Cases und User Interviews ausgearbeitet. Als wichtigste Funktionen wurde das Einscannen von Lebensmittel (per Barcodescanner oder manuell), das Organisieren von Lebensmittel (Überblick über alle Lebensmittel, die sich derzeit im besitz befinden und die Möglichkeit diese nach verschiedenen Kriterien zu sortieren. Sinnvolle Sortierungskriterien wären z.B. alphabetisch, als nächstes anfallende Mindesthaltbarkeitsdatum, Menge, vegan, vegetarisch, karnisch) und verbrauchte Lebensmittel wieder aus dem System entfernen. Von zweitrangiger Wichtigkeit wäre die Darstellung möglicher Rezepte für zur Verfügung stehende Lebensmittel und das Anzeigen genauerer Informationen von Lebensmittel. Diese Funktionen sind relevant, aber im Vergleich zu Funktionen erstrangiger Wichtigkeit nicht Voraussetzung zur Benutzung des Systems und nicht für alle Benutzer relevant. Dieser Unterschied muss auch beim Layout beachtet werden.

3. Für alle Zielgruppen wäre ein Überblick über verfügbare Lebensmittel und Mindesthaltbarkeitsdaten relevant, da dies die Grundfunktion des Systems. Andere Funktionen wie eine Analyse auf unverträgliche Substanzen oder Rezeptlisten sind Erweiterungen dieser, welche für spezifische Personen relevant sind. 

4. Unsere Zielgruppen können Personen verschiedenen Alters und Berufsgrads sein, mit unterschiedlichen Kenntnissen und Erwartungen. Sowohl Studenten, die unvertraut mit dem Führen eines Haushalts sind und ein zu erwartetes Verständnis mit dem Umgang von Software haben, als auch Rentner, die eine Küche führen können aber sich schwerer mit Technik tun, sollen sich mit der Benutzung des Systems zurechtfinden können. Da unser System somit sehr unsterschiedliche Demografiken haben, sollte es neutral verhalten (also nicht zum Beispiel Jugendsprache benutzen, welche nur für jüngere Generationen ansprechend wären). Unser Layout sollte  möglichst selbsterklärend, übersichtlich und simpel sein. Dies sind bereits Qualitäten eines guten UX Designs, sind aber noch relevanter wenn man technisch inepte Personen als Zielgruppe hat.

# 2. User Flow

Als nächstes sollten wir uns bewusst machen, welche user flows die Benutzer durchgehen sollen. Darunter versteht man mögliche Aktionen, welcher Benutzer auf unserem System ausführen will. Mit Verständnis der möglichen User Flows, können wir verstehen welche Screens wir brauchen und wie man von einem Screen auf den anderen kommt. Mögliche User Flows können sein: 
### oberste Priorität
Einspeichern eines neuen Lebensmittels per Barcodescanner
Einspeichern eines neuen Lebensmittels manuell
Entfernen eines Verbrauchten Lebensmittels
Alle im System gespeicherten Lebensmittel ansehen und nach Kriterien sortieren
### sonstige
Änderungen von Einstellungen (Helligkeit, Sprache, usw.)
Ansehen und Durchsuchen möglicher Rezepte
Ansehen genauerer Details eines Lebensmittels
(Falls nötig und Teil des Systems)Registrierung, Anmeldung und Abmeldung

Da die Funktionen von oberster Priorität die Funktionen sind, die am häufigsten bei der Benutzung des Systems benutzt werden, sollten diese mit möglichst wenigen Klicks durchführbar sein. Zusätzlich sollte das Layout helfen diese Funktionen am einfachsten zu finden und diese so schnell wie möglich nacheinander durchzuführen oder von einer Funktion zu einer anderen hoher Priorität zu wechseln. Zusätzlich sollten Funktionen die für gewöhnlich nacheinander benutzt werden, simpel nacheinander benutzt werden können. So würde jemand, der zum Kühlschrank geht um zu sehen welche Lebensmittel gerade zur Verfügung stehen, häufig gleichzeitig genauere Informationen zu einem Lebensmittel nachschauen oder mögliche Rezepte für Speisen ansehen, welche mit jenem Lebensmittel erstellt werden können. Dies bedeutet, das man vom Überblick-frame auf die Frames mit diesen Informationen springen können soll.

# 3. Inspiration anhand exisierender UI/UX

Bei der Erstellung eines Wireframes ist es sinnvoll, sich von bereits vorhandener UI inspirieren zu lassen. Anhand dieser kann man sich selbst ein Verständnis davon machen, was gut ankommt und was für unser System unbrauchbar ist. Dies ist ein normaler Vorgang bei der Erstellung von UI, da man damit rechnet das Benutzer in ihrem Alltag sehr viele Programme, Systeme, Apps usw benutzen und benutzt haben. Bei der Benutzung eines neuen Systems ist man es gewohnt, die Anwendungslogik anzuwenden, welche man aus ähnlichen Programmen gelernt hat. Dies bedeutet nicht das man ein System einfach klauen kann, sondern das man nicht bei der Erstellung einer UI das Rad neu erfinden sollte wenn man es vermeiden kann. 

## Beispiele

### Bring!

Die App Bring! dient als digitale Einkaufsliste. In dieser werden Lebensmittel Quadrate dargestellt, in denen der Name des Produktes steht und ein Logo welches jenes repräsentiert. Da diese noch dazu in Kategorien sortiert und in den Kategorien alphabetisch sortiert sind, sind diese sehr einfach zu finden. Hinzu kommt eine Suchleiste, mit welcher Lebensmittel noch einfacher zu finden sind. Beim Scrollen durch die Liste verschwindet die Suchleiste, womit man noch mehr Produkte gleichzeitig im Bild hat. 

# 4. Erstellung Mockup Frames

Es werden nun mit den Vorkenntnissen der Vorherigen Schritte Frames mit vielen verschiedenen Layouts gemacht. Diese müssen in diesem Schritt noch nicht detailiert sein sondern einen Überblick geben, wie auf einem Frame Information verschieden dargestellt werden kann. 

![](https://www.draw.io/#G1h4N5v8IV2vf08NklBBJH3-Zxs3VNhZHS)

### Mockup Abwägungen

Begrüßungsbildschirm?
Anzeige des Systemnamen/Titels
Größe der Buttons

# 5. Erstellung des Wireframes

Aus den auf dem ersten Blick geeignetsten Frames soll nun ein echtes, detailiertes Wireframe erstellt werden und Personen zum testen gegeben werden. Anhand des Feedbacks sollen Probleme behoben und Frames angepasst werden. Die Angepassten Frames werden so oft wieder getestet und angepasst, bis Sie der nötigen Qualität entsprechen. 








      



