Prompts

Lies die CLAUDE.md und überprüfe meine app.vue in T06.Mein Nuxt-Projekt läuft, allerdings werden keine Punkte, Orte und Beschriftungen angezeigt.
Vergleiche die aktuelle app.vue mit der bisherigen Karte aus T05. Überprüfe, ob orte.json und die Funktionen aus projektion.js richtig eingebunden sind.
Ich möchte zunächst, dass meine bisherige Karte mit den Orten, Beschriftungen, Breite und Zoom in Nuxt funktioniert.
Verwende ref, computed, v-model und v-for entsprechend der Vorlesung. Verändere die bestehenden Funktionen in lib nicht.
Erkläre mir zuerst, woran das Problem liegt, bevor du Änderungen vornimmst.



Ich möchte als nächstes in T06 umsetzen.
Wenn ich auf einen Kreis, einen Ortsnamen auf der Karte oder einen Ort in der Liste klicke, soll dieser Ort ausgewählt werden.
Der ausgewählte Ort soll folgendermaßen hervorgehoben werden: Der Kreis wird orange und erhält einen dünnen Außenring. Der Ortsname wird fett und orange.
Der entsprechende Listeneintrag wird ebenfalls fett und orange und erhält einen dezenten Hintergrund.
Es soll immer nur ein Ort ausgewählt sein. Beim Zoomen soll die Auswahl erhalten bleiben. Die berechneten Punktgrößen sollen unverändert bleiben.
Verwende ein ref für den ausgewählten Ort. Halte den Code möglichst einfach und verständlich für Anfänger.
Ändere nur die app.vue in T06. Beachte die CLAUDE.md. Erkläre mir zuerst was du nacheinander machen würdest und ändere noch nicht direkt die Datei.



Ich habe meine orte.json in T06 durch zehn Drehorte ersetzt, ohne Einwohnerzahl aber dafür mit festgelegter Farben. Entferne die nicht mehr benötigte Einwohnerberechnung aus der app.vue. Alle Kreise sollen einen festen Radius von 5 haben und ihre Farbe aus ort.farbe beziehen. Die orange Hervorhebung bei der Auswahl soll erhalten bleiben. Prüfe auch den Außenring auf Abhängigkeiten von der bisherigen Radiusberechnung. Zoom, Umkreisfilter, Liste und Auswahl sollen weiterhin funktionieren. Ändere nur die app.vue in T06. Keine Änderungen an T05 oder den Bibliotheken. Erkläre zuerst was du nacheinander machen würdest.



Ich möchte zwei Dinge an meiner bisherigen Karte in T06 verbessern.
Zuerst die Beschriftung der Kartenpunkte
- Die Schriftgröße der Ortsnamen soll etwas kleiner werden.
- Die Beschriftung soll aus zwei Zeilen bestehen.
- Oben steht der Filmname aus `ort.film`.
- Unten steht der Ortsname aus `ort.name`.
- Der Filmname soll etwas kleiner und in einem helleren Grau dargestellt werden.
- Der Ortsname soll dunkler und dadurch besser lesbar sein.
- Beide Zeilen sollen linksbündig nebeneinander zum jeweiligen Kartenpunkt positioniert werden.
- Der Abstand zwischen den Zeilen soll gering sein.
- Die orangefarbene Hervorhebung bei der Auswahl soll weiterhin funktionieren. Beide Textzeilen sollen anklickbar sein.
Als zweites möchte ich den Zoom erweitern
- Aktuell kann ich nicht weit genug herauszoomen. Beispielsweise liegt Hobbiton in Neuseeland teilweise außerhalb des sichtbaren Kartenausschnitts.
- Erweitere den Zoombereich so, dass beim maximalen Herauszoomen alle zehn Filmschauplätze gleichzeitig sichtbar sein können.
- Prüfe, ob das Problem am Zoombereich, am Kartenausschnitt oder am Umkreisfilter liegt.
- Der bisherige Zoompunkt in Schwäbisch Gmünd soll möglichst erhalten bleiben.
Halte den Code einfach und verständlich. Die bisherigen Funktionen, Genrefarben, Auswahl und sortierte Liste sollen erhalten bleiben. Ändere möglichst nur die app.vue in T06. Keine neuen Pakete.
Erstelle zuerst einen kurzen Plan und ändere noch keine Dateien.