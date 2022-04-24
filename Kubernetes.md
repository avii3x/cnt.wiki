# Kompetenzbereich H

**HE1: Ich kann die Technologien hinter Container mit Beispielen erklären**

Um ein Beispiel zu demonstrieren, wurden zwei VM erstellt, die beide über eine Webapplikation verfügen. 
Damit wir die Unterschiede demonstrieren können, wurde auf einer VM die Webapplikation in einem Container paketiert, und beim anderen VM nicht. 

VM ohne paketierte Web-Applikation:

Der Nachteile nicht paketierter web-Applikation sind die grossen Datenmengen. Sogennante monolithische  applikation. 
Um dies zu testen haben wir eine VM erstellt. und dort Node.js installiert.

CLone Git Repository

![](https://github.com/avii3x/cnt/blob/2710b63b1e642e5d29bf8343464a2a2a2503ef77/Kompetenz%20H/FV_Git%20Clone.JPG)

Und dann mit dem Befehlt `sudo apt-get install -y nodejs npm ` Node.js installiert

![](https://github.com/avii3x/cnt/blob/2710b63b1e642e5d29bf8343464a2a2a2503ef77/Kompetenz%20H/FV_Install%20NodeJS%20finish.JPG)





VM mit paketierter Web-Applikation:

Zuerst wird dazu eine VM mit folgender cloud-init Konfiguration erstellt

![](https://github.com/avii3x/cnt/blob/cd70f010527c8dba842ac6980a1ddf5d78d2ae57/Kompetenz%20H/mitCloudInit.PNG)

Danach wird die Web-Appikation aus der Quelle GIt-Repository mit folgenden Befehlen geklont: 

`git clone https://gitlab.com/ser-cal/Container-CAL-webapp_v1.git`

`cd Container-CAL-webapp_v1/App`


![](https://github.com/avii3x/cnt/blob/147603c63acca0d1e8c0fb348b45aaf53a2986f3/Kompetenz%20H/mitWebbAppClone.PNG)

Danach laden wir das Docker-Image herunter, und paketieren unsere WebbApplikation
 
![](https://github.com/avii3x/cnt/blob/2710b63b1e642e5d29bf8343464a2a2a2503ef77/Kompetenz%20H/Apppacketieren.PNG)

Und nun sehen wir die Grösse unserer paketierten Webb Applikation und können nun mit der nicht-paketierten Webbapplikation vergleichen: 

WebbApp ohne docker contenierung:


WebbApp mit docker contenierung:

![](https://github.com/avii3x/cnt/blob/2710b63b1e642e5d29bf8343464a2a2a2503ef77/Kompetenz%20H/mitgr%C3%B6sse.PNG)


Fazit: (1zu1 kopiert) "Statt 1 GB für NodeJS und npm sind es jetzt, inkl. unserer App (Microservice), nur 195 MB."



Um unseren WebbApp zu starten, geben wir folgenden Befehl ein: 

`docker container run -d --name app1 -p 8080:8080 marcellocalisto/webapp_one:1.0
curl localhost:8080`

Und überprüfen, mittels `docker container ps` ob der Container gestartet ist:

![](https://github.com/avii3x/cnt/blob/f5769789a9640f16cca0bd2e631c1ee7b25c281c/Kompetenz%20H/%C3%BCberpr%C3%BCfen.PNG)

alternativ können wir auch die Prozess-Hierarchie anschauen, dazu geben wir den Befehl `pstree -n -p -T -A` ein:

![](https://github.com/avii3x/cnt/blob/b1897d78459ce18fa18e3b8686420e48dfab693f/Kompetenz%20H/prozesshirarchie.PNG)

Wir können auch eine weitere Instanz starten lassen, dabei verändert sich die App selbst nicht, sondern delegieren dem COntainer RUntime (Docker) die Portmapping, mittels folgendem Befehl: `docker container run -d --name app2 -p 8081:8080 marcellocalisto/webapp_one:1.0
curl localhost:8081`, und kontrollieren mittels Iptables über dne Befehl `sudo iptables -t nat -L -n`, und erhalten folgende Liste:

![](https://github.com/avii3x/cnt/blob/e60133101f95fdd0ae184e0e4611cabf5deabce9/Kompetenz%20H/Iptable.PNG)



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

