# Trusted Execution Environment (TEE)

TEE ist in Android ein sicherer Bereich innerhalb der Hardware und Software. TEE bietet vertrauenswürdige Umgebung für die Ausführung sensibler Vorgänge.
Es wird für verschiedene Zwecke eingesetzt, darunter sicherer Schlüsselspeicher, mobile Zahlungen, sicheres Booten, Digital Rights Management (DRM) und sichere biometrische Authentifizierung. Es bietet eine vertrauenswürdige Umgebung, in der kritische Vorgänge mit einem hohen Maß an Sicherheit und Schutz vor Angriffen durchgeführt werden können.
Das TEE arbeitet in einer separaten Ausführungsumgebung neben dem Hauptbetriebssystem, auch bekannt als Rich Execution Environment (REE).

Das TEE ist vom REE isoliert und verfügt über seinen eigenen Speicher, seine eigene Ablage und seine eigene Verarbeitungsfunktionen. Dabei werden sichere Hardwarekomponenten wie die ARM TrustZone-Technologie eingesetzt, um eine sichere Grenze zwischen dem TEE und dem Rest des Geräts zu schaffen. Diese Isolierung gewährleistet, dass selbst wenn das REE durch Malware oder andere Sicherheitslücken kompromittiert wird, die sensiblen Daten und Vorgänge innerhalb des TEE geschützt bleiben.

## Sicherheitsfunktionen

### Sicherer Speicher:
Das TEE verfügt über einen eigenen verschlüsselten Speicherbereich, in dem sensible Daten sicher gespeichert werden können. Dieser Speicher ist für das REE und andere auf dem Gerät ausgeführte Anwendungen nicht zugänglich.

### Sichere Eingabe und Ausgabe:
Das TEE kann sensible Benutzereingaben, wie PINs oder biometrische Daten, sicher verarbeiten. Außerdem kann es sensible Informationen sicher auf dem Bildschirm des Geräts anzeigen.

### Ausführung vertrauenswürdiger Anwendungen:
Im TEE können vertrauenswürdige Anwendungen, auch als sichere Enklaven bezeichnet, ausgeführt werden. Diese Anwendungen haben Zugriff auf die sicheren Ressourcen des TEE und können sichere Operationen wie kryptografische Operationen oder die Verarbeitung sensibler Daten durchführen.

### Remote-Attestierung:
Das TEE unterstützt die Remote-Attestierung, was externen Parteien ermöglicht, die Integrität und Sicherheit des TEE zu überprüfen. Diese Funktion ist nützlich, um Vertrauen zwischen Geräten und Remote-Diensten aufzubauen.


![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/6d58645c-363a-4078-b9b9-e362c20ce42e)
