# Kurze Beschreibung
Der Core OS Layer in iOS dient als grundlegende Schicht des Betriebssystems, die wichtige Systemdienste und Low-Level-Funktionen bereitstellt. Sie enthält robuste Sicherheitsfunktionen zum Schutz des Geräts vor verschiedenen Bedrohungen und zur Gewährleistung der Integrität des Betriebssystems. Hier sind die drei wichtigsten Sicherheitsfunktionen, die in der zentralen Betriebssystemschicht implementiert sind:

## Sicherer Boot-Prozess

Die Kern-Betriebssystemschicht umfasst einen sicheren Boot-Prozess, der die Integrität des Betriebssystems von dem Moment an gewährleistet, in dem das Gerät eingeschaltet wird. Dabei wird eine Vertrauenskette verwendet, die vom Bootloader ausgeht und die verschiedenen Schichten des Systems durchläuft. Dieser Prozess prüft die Integrität und Authentizität jeder Komponente und verhindert, dass das Gerät mit kompromittierter oder manipulierter Software gebootet wird. Er schützt vor unbefugten Änderungen und gewährleistet die Integrität und Vertrauenswürdigkeit des Systems.

## Sandboxing und Prozessisolierung

iOS implementiert starke Sandboxing- und Prozessisolierungsmechanismen innerhalb der Kernschicht des Betriebssystems. Jede Anwendung wird in ihrer eigenen Sandbox-Umgebung ausgeführt, die von anderen Anwendungen und dem zugrunde liegenden System isoliert ist. Dadurch wird verhindert, dass böswillige oder gefährdete Anwendungen auf sensible Daten zugreifen oder andere Anwendungen oder das Betriebssystem gefährden. Dies trägt dazu bei, potenzielle Sicherheitslücken innerhalb der Grenzen einzelner Anwendungen einzudämmen und erhöht die Sicherheit des gesamten Systems.

## Laufzeitschutz und Exploit-Abwehr

Der Core OS Layer beinhaltet Laufzeitschutz und Exploit Mitigation, um verschiedene Arten von Angriffen abzuwehren. Dazu gehören Technologien wie Address Space Layout Randomization (ASLR) zur Randomisierung von Speicherplätzen, Data Execution Prevention (DEP) zur Verhinderung der Ausführung von bösartigem Code und Control Flow Integrity (CFI) zur Erkennung und Verhinderung von Code-Hijacking zur Laufzeit. Diese Mechanismen erschweren es Angreifern, Software-Schwachstellen auszunutzen und beliebigen Code auszuführen, wodurch die Sicherheit des Betriebssystems und der Anwendungen erhöht wird.