
![image](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/assets/73059580/fe0f38a7-3399-4e1d-8376-dcaa8bc9c8fd)


Die Android-Plattform verwendet das benutzerbasierte Berechtigungsmodell von Linux, um Anwendungsressourcen zu isolieren.
Dieser Prozess wird als Anwendungs-Sandbox bezeichnet.
Das Ziel von Sandboxing ist es, zu verhindern, dass bösartige externe Programme mit der geschützten Anwendung interagieren.

Auch die internen Komponenten des Betriebssystems werden durch den Sandboxing-Mechanismus geschützt. Die von einer Anwendung aufgedeckten Schwachstellen können nicht ausgenutzt werden, um Zugriff auf das äußere System zu erhalten.

Die Android-Plattform nutzt das benutzerbasierte Schutzmodell von Linux, um App-Ressourcen zu isolieren und sowohl Apps voneinander als auch das System vor schädlichen Apps zu schützen. Jede Android-Anwendung erhält eine eindeutige **Benutzer-ID (UID)** und wird in einem eigenen Prozess ausgeführt.

Durch die Verwendung der **UID** wird auf [Kernel-Ebene](https://github.com/Smil3MoreGH/Mobile_Security_Projekt/wiki/Linux-Kernel-Layer) eine Anwendungs-Sandbox eingerichtet, die die Sicherheit zwischen Apps und dem System durch Standard-Linux-Einrichtungen wie Benutzer- und Gruppen-IDs erzwingt. Apps haben standardmäßig eingeschränkten Zugriff auf das Betriebssystem und können nicht miteinander interagieren, es sei denn, sie besitzen die entsprechenden Standardbenutzerrechte.

Die Anwendungs-Sandbox basiert auf der jahrzehntelangen Praxis der Benutzertrennung von Prozessen und Dateiberechtigungen im UNIX-Stil. Dieses einfache und überprüfbare Sicherheitsmodell gilt sowohl für nativen Code als auch für Betriebssystemanwendungen. Die gesamte Software oberhalb des Kernels, einschließlich Betriebssystembibliotheken, Anwendungsframework, Anwendungslaufzeit und alle Anwendungen, wird in der Anwendungs-Sandbox ausgeführt.

Im Gegensatz zu einigen Plattformen gibt es auf Android keine Einschränkungen bezüglich der Entwicklungssprache oder des Frameworks, was Flexibilität und Sicherheit gewährleistet. Sowohl nativer Code als auch interpretierter Code sind gleichermaßen in der Sandbox geschützt.