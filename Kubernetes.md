# Kompetenzbereich H

**HE1: Ich kann die Technologien hinter Container mit Beispielen erklären**

Namspaces ist die Technologie hinter den Containern.  Deren Aufgabe ist es die Ressourcen des Kernsystems (Linux Kernels) voneinander zu isolieren. Sie Unterteilen den gesamten K8s Cluster in logische Partitionen bzw. Bereiche. Vergleichbar mit Subdomains.

 

Arten von Namespaces 

 

* IPC- Interprozess Kommunikation 

* NET- Netzwerkressourcen 

* PID- Prozess IDs 

* USER- Benutzer/Gruppen IDs 

* UTS- Systemidentifikation, Über diesen Namespace kann jeder Container einen eigenen Host und Domänenamen erhalten.




# Kompetenzbereich I

**IE1: Ich kann Container Laufzeitumgebungen für verschiedene Anwendungsfälle aufsetzen**


**IE2: Ich kann Container Images erstellen**


**IE3: Ich kann unterschiedliche Container Registries verwenden**


# Kompetenzbereich J

**JE1: Ich kann Microservices erstellen**




# Kompetenzbereich K

**KE1: Ich kann die Merkmale von Kubernetes erklären**

Mit Kubernetes erhalten Sie eine Plattform, auf der Sie Container in Clustern auf physischen oder virtuellen Maschinen planen und ausführen können. 
Kubernetes ist ein Begriff, der sich aus dem altgriechischen abgeleitet hat und Steuermann oder Pilot bedeutet.
Stellen Sie sich vor, der Entwickler sagt dem Steuermann: „Ich will eine skalierbare App, wie eine digitale Workstation, aber ich will nicht die Infrastruktur berücksichtigen müssen“, das ist die Rolle, die Kubernetes spielt. Kubernetes ist eine portable, erweiterbare und skalierbare Open-Source-Containercluster-Management-Lösung. K8s automatisiert die Bereitstellung, Skalierung und Verwaltung von containerisierten Anwendungen vollständig. Es synchronisiert die Computer-, Netzwerk- und Speicherinfrastruktur entsprechend den Workloads der Benutzer.


![](https://github.com/avii3x/cnt/blob/d2770cddcd642075aea60692c3d0c8204effd943/Kubernaters1.PNG)

Der Altbekannte Weg zur Bereitstellung von Anwendungen war die Installation der Anwendungen auf einem Host mit dem Betriebssystempaketmanager. Dies hatte den Nachteil, dass die ausführbaren Dateien, Konfigurationen, Bibliotheken und Lebenszyklen der Anwendungen untereinander und mit dem Host-Betriebssystem verwoben waren. Man könnte unveränderliche Virtual-Machine-Images erzeugen, um vorhersehbare Rollouts und Rollbacks zu erreichen, aber VMs sind schwergewichtig und nicht portierbar.

Der Neue Weg besteht darin, Container auf Betriebssystemebene und nicht auf Hardware-Virtualisierung bereitzustellen. Diese Container sind voneinander und vom Host isoliert: Sie haben ihre eigenen Dateisysteme, sie können die Prozesse des anderen nicht sehen, und ihr Ressourcenverbrauch kann begrenzt werden. Sie sind einfacher zu erstellen als VMs, und da sie von der zugrunde liegenden Infrastruktur und dem Host-Dateisystem entkoppelt sind, sind sie über Clouds und Betriebssystem-Distributionen hinweg portabel.


**KE2: Ich kann einen Kubernetes Cluster installieren**


**KE3: Ich kann Kubernetes Ressourcen deren Einsatzzweck zuordnen**



# Kompetenzbereich L

**LE1: Ich kann Continuous Integration / Delivery einsetzen**


Kontinuierliche Integration bedeutet das Zusammenfügen von Komponenten zu einer Anwendung.
Das Ziel der kontinuierlichen Integration ist die Steigerung der Softwarequalität.


Grundsätze

* Gemeinsame Codebasis
* Automatisierte Übersetzung
* Kontinuierliche Test-Entwicklung
* Häufige Integration
* Integration in den Hauptbranch
* Kurze Testzyklen
* Gespiegelte Produktionsumgebung
* Einfacher Zugriff
* Automatisiertes Reporting

Continuous Delivery bezeichnet eine Sammlung von Techniken, Prozessen und Werkzeugen, die den Softwareauslieferungsprozess verbessern.

