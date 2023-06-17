# Sicherheits Aspekt?

* Die AOT-Kompilierung (Ahead-of-Time) gilt als sicherer, da sie den Quellcode während des Erstellungsprozesses in Maschinencode umwandelt und die Just-in-Time-Kompilierung (JIT) zur Laufzeit überflüssig macht.
* Dies verringert die Angriffsfläche, da die dynamische Codegenerierung entfällt, was es Angreifern erschwert, Schwachstellen auszunutzen oder bösartigen Code einzuschleusen.
* Darüber hinaus ermöglicht die AOT-Kompilierung eine gründlichere statische Analyse und Optimierung, so dass Sicherheitsprobleme frühzeitig erkannt und verhindert werden können. Der kompilierte Code ist auch weniger anfällig für Reverse Engineering, was einen zusätzlichen Schutz für sensible Algorithmen oder geistiges Eigentum darstellt.

# Hier eine kleine Erklärung zu JIT / AOT:

## Dalvik / Just in Time (JIT) Compilation
Dalvik, ist eine Android-Laufzeitumgebung, welche auf der JIT-Kompilierung basiert.
JIT-Kompilierung bedeutet Just-In-Time-Kompilierung.
Da die .dex-Datei den Bytecode enthält, muss sie in Maschinencode übersetzt werden, um ausgeführt werden zu können.

Da die Dalvik Android Runtime auf JIT basiert, wird sie übersetzt, wenn wir die Anwendung ausführen. Wenn wir die Anwendung weiter verwenden, wird nur der Teil des Bytecodes in Maschinencode umgewandelt. Außerdem wird der am häufigsten verwendete Code zwischengespeichert, so dass wir ihn nicht erneut übersetzen müssen.
Dieser Vorgang wird jedes Mal wiederholt, wenn wir die Anwendung öffnen, was die CPU-Zyklen beansprucht und sich somit auf die Lebensdauer der Batterie auswirkt.

**Nachteilig:** Geringe Leistung und geringere Akkuleistung.

Seit Android 5.0 (Lollipop) wurde die neue Android Runtime eingeführt: ART.

## ART / Ahead of Time (AOT)
ART, die neueste Android Runtime, basiert auf der AOT-Kompilierung.
AOT Kompilierung bedeutet Ahead of Time Kompilierung.

Da ART Android Runtime auf AOT basiert, wird er übersetzt, bevor wir die Anwendung ausführen. Er wird erst bei der Installation der Anwendung übersetzt. Wenn wir die App installieren, wird der Bytecode in den Maschinencode übersetzt und auf der Festplatte gespeichert.

**Vorteil:** Hohe Leistung

**Nachteile:** Ein Nachteil ist die längere Installationszeit, da der Bytecode erst zum Zeitpunkt der Installation der Anwendung in den Maschinencode übersetzt wird.

Ein weiterer Nachteil von ART ist, dass es mehr Platz benötigt, da es den Bytecode in Maschinencode übersetzt und auf der Festplatte speichert. Die vorkompilierte Binärdatei nimmt mehr Platz ein als der DEX-Bytecode. Es benötigt also mehr Platz als die Dalvik-Laufzeitumgebung.

Der letzte Nachteil ist, dass die Boot-Zeit im Vergleich zu Dalvik länger ist, da der Cache während des Bootens aufgebaut wird.

![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/24067d14-a094-4e65-a0f7-b3536f5e36a1)
