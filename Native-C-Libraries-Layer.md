# Kurze Beschreibung
Die Schicht der nativen C/C++-Bibliotheken in Android ist eine grundlegende Komponente der Plattform, die wichtige native Bibliotheken und Frameworks zur Unterstützung des zugrunde liegenden Systems und der Anwendungen bereitstellt. Diese Schicht spielt eine entscheidende Rolle bei der Gewährleistung der Sicherheit von Android-Geräten und den darauf ausgeführten Anwendungen. Hier sind einige wichtige Sicherheitsfunktionen, die in der Schicht der nativen C/C++-Bibliotheken implementiert sind.

## Speichersicherheit und Vermeidung von Pufferüberläufen

Die nativen C/C++-Bibliotheken in Android wurden unter Berücksichtigung der Speichersicherheit entwickelt und implementieren Techniken zur Verhinderung von Pufferüberläufen und damit verbundenen Schwachstellen. Dies trägt zum Schutz vor unberechtigtem Zugriff und der Ausführung von beliebigem Code bei.

## Sicherheitsverbesserungen durch Address Space Layout Randomization (ASLR)

Die Adressraum-Layout-Randomisierung (ASLR) wird in den nativen C/C++-Bibliotheken eingesetzt, um Speicherlayouts zu randomisieren, wodurch es für Angreifer schwieriger wird, Speicheradressen vorherzusagen und erfolgreiche Angriffe zu starten.

## Code Signing und Verifizierung

Android enthält Code-Signierungs- und Verifizierungsmechanismen für native Bibliotheken, die deren Integrität und Authentizität sicherstellen. Dies hilft, die Ausführung von manipuliertem oder bösartigem nativen Code zu verhindern.

## Ergänzendes Bild zu dem Bild der Gesamtarchitektur

![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/91f662e8-3c47-40b8-88f5-8c8ae5884c14)
