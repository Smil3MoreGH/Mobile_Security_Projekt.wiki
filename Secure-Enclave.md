# Secure Enclave
Die Secure Enclave ist ein dediziertes sicheres Subsystem, das bei Apple in die SoCs "System on Chip" integriert ist.
Es handelt sich dabei um einen separaten Prozessor, der in den Hauptchip eingebettet und vom Rest des Systems isoliert ist.
Die Secure Enclave bietet eine sichere Umgebung für die Speicherung und Verarbeitung sensibler Daten wie biometrische Informationen (wie Fingerabdrücke oder Gesichtserkennungsdaten) und kryptografische Schlüssel.
Sie bietet einen starken Schutz vor unbefugtem Zugriff und Manipulation, da sie über einen eigenen sicheren Boot-Prozess verfügt und ihr Speicher verschlüsselt und vom Rest des Systems isoliert ist.
Die Secure Enclave spielt eine entscheidende Rolle bei verschiedenen Sicherheitsfunktionen von iOS, darunter die sichere Entsperrung von Geräten, Apple Pay und der Datenschutz.
Siehe Bild:
![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/bb24d67f-f100-4d55-a500-db9d90105f51)


## Secure memory
Die Secure Enclave verfügt über einen sicheren Speicher, in dem sensible Daten sicher gespeichert und verarbeitet werden. Dieser Speicher ist vom Rest des Systems isoliert und durch Verschlüsselung auf Hardwareebene geschützt. Er stellt sicher, dass kritische Daten, wie kryptografische Schlüssel und biometrische Vorlagen, nicht von anderen Teilen des Geräts oder potenziell bösartiger Software abgerufen oder manipuliert werden können.
### EEPROM
![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/79a63587-341c-4822-b761-7c62b745ea1c)
Im Zusammenhang mit der Secure Enclave in iOS steht EEPROM für Electrically Erasable Programmable Read-Only Memory (elektrisch löschbarer programmierbarer Festspeicher). EEPROM ist eine Form des nichtflüchtigen Speichers, der auch bei Unterbrechung der Stromversorgung seine Daten behält.

In der Secure Enclave wird EEPROM zur sicheren Speicherung kritischer Daten eingesetzt, die über Stromzyklen hinweg erhalten bleiben müssen. Hierzu zählen sensible Informationen wie kryptografische Schlüssel, biometrische Vorlagen und andere sichere Konfigurationsdaten. Durch den Einsatz von EEPROM bleibt gewährleistet, dass die gespeicherten Daten intakt und auch beim Herunterfahren oder Neustart des Geräts zugänglich sind.

Der Vorteil der Verwendung von EEPROM in der Secure Enclave liegt in der Fähigkeit, sensible Daten sicher zu speichern und gleichzeitig die Datenintegrität zu wahren. Die im EEPROM gespeicherten Daten werden durch verschiedene Mechanismen, wie beispielsweise Hardware-Verschlüsselung und starke Isolierung, geschützt, um unbefugten Zugriff oder Manipulation zu verhindern. Dies gewährleistet die Vertraulichkeit, Integrität und Verfügbarkeit wichtiger Informationen innerhalb der Secure Enclave.

## Boot
Die Secure Enclave verfügt über einen eigenen, vom Hauptprozessor unabhängigen, sicheren Boot-Prozess. Er stellt sicher, dass nur vertrauenswürdige und authentifizierte Software in die Enklave geladen wird und schützt sie so vor Manipulationen oder unberechtigtem Zugriff.

## True Random Number Generator
Die Secure Enclave stützt sich auf den True Random Number Generator (TRNG), um hochsichere Zufallsdaten zu erzeugen. Wann immer die Secure Enclave einen zufälligen kryptografischen Schlüssel, einen Zufallswert für einen Schlüssel oder eine andere Entropiequelle erzeugen muss, verwendet sie den TRNG. Der TRNG in der Secure Enclave basiert auf mehreren Ringoszillatoren und verwendet CTR_DRBG, einen Algorithmus, der auf Blockchiffren im Zählermodus basiert, zur Nachbearbeitung der erzeugten Zufallsdaten.

## AES-Engine
Jedes Apple Gerät mit Secure Enclave verfügt über eine dedizierte AES-256 Kryptographie-Engine.
Während des Bootvorgangs erzeugt das sepOS der Secure Enclave einen temporären Paketierungsschlüssel unter Verwendung des True Random Number Generator (TRNG). Dieser Schlüssel wird über spezielle Leitungen sicher an die AES-Engine übertragen, so dass er für Software außerhalb der Secure Enclave unzugänglich bleibt. Mit dem temporären Paketierungsschlüssel kann das sepOS Dateischlüssel, die vom Dateisystemtreiber des Anwendungsprozessors verwendet werden, effektiv verpacken. Wenn der Treiber Dateivorgänge durchführt, wird der verpackte Schlüssel zur Entschlüsselung an die AES-Engine gesendet, ohne dass die AES-Engine den entpackten Schlüssel jemals der Software preisgibt.
Siehe Bild:
![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/fe85fac6-2206-41f0-927a-9b5e939a6f63)

## PCA (Protected Configuration Area)
Der geschützte Konfigurationsbereich ist ein sicherer Bereich innerhalb der Secure Enclave, in dem Konfigurationsdaten und Geheimnisse in Bezug auf den Betrieb der Enklave gespeichert werden. Dieser Bereich ist vor unbefugtem Zugriff oder Änderungen geschützt, um die Integrität und Vertraulichkeit der internen Einstellungen der Enklave zu gewährleisten. Die PCA trägt zur Gesamtsicherheit der Secure Enclave bei und hilft bei der Aufrechterhaltung der vertrauenswürdigen Ausführungsumgebung, die sie bietet.


