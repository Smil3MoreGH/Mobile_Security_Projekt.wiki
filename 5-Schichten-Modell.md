# Kurze Beschreibung der 5 Schichten
Die Android-Sicherheitsarchitektur besteht aus fünf wesentlichen Schichten, die verschiedene Aspekte der Sicherheit abdecken:

## Linux-Kernel
Auf der untersten Ebene befindet sich der Linux-Kernel, der grundlegende Sicherheitsfunktionen wie Speicherschutz, Prozessisolierung und Berechtigungsverwaltung bereitstellt. Er gewährleistet eine solide Grundlage für die Sicherheit des Betriebssystems.

## Hardware Abstraction Layer (HAL)
Diese Schicht dient als Schnittstelle zwischen dem Betriebssystem und der Hardware. Sie ermöglicht die Interaktion mit verschiedenen Hardwarekomponenten und stellt sicher, dass diese sicher und effizient genutzt werden können. Die HAL-Schicht spielt eine wichtige Rolle bei der Gewährleistung der Hardware-Sicherheit.

## Android Runtime (ART)
ART fungiert als Laufzeitumgebung für Android und führt den Programmcode aus. Sie implementiert Sicherheitsmechanismen wie die Sandbox-Isolierung von Apps, die sie voneinander trennt, und die Just-in-Time (JIT) Kompilierung, um sicherzustellen, dass die Ausführung von Code sicher und effizient erfolgt.

## Framework
Das Framework bietet eine umfangreiche Sammlung von APIs und Diensten, die Entwicklern bei der Entwicklung von Android-Anwendungen helfen. Es umfasst auch wichtige Sicherheitsfunktionen wie die Berechtigungsverwaltung, Verschlüsselung, sichere Netzwerkkommunikation und Authentifizierung. Das Framework stellt eine robuste Sicherheitsschicht bereit, um die Integrität und Vertraulichkeit von Daten zu gewährleisten.

## Anwendungen
Auf der obersten Schicht befinden sich die Anwendungen, die auf dem Android-Gerät ausgeführt werden. Jede App wird in einer isolierten Sandbox-Umgebung ausgeführt, was bedeutet, dass sie von anderen Apps und dem Betriebssystem getrennt ist. Dieser Ansatz gewährleistet die Sicherheit und den Datenschutz, da jede App in ihrer eigenen Umgebung agiert und somit potenzielle Sicherheitsrisiken minimiert werden.

![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/38f499e4-77ca-4890-bf61-92b4a41e392f)
