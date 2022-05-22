# Kompetenzbereich H.1

**HE1: Ich kann die Technologien hinter Container mit Beispielen erklären**

Bevor wir uns den Container zuwenden, schauen wir uns zunächst die zugrunde liegende Technologie und Standards für die Container an: 

Die Open Container Initiative ist eine offene Governance-Struktur die 2015 geschaffen wurde, um offene Industriestandards für das Container Image Format und Laufzeitumgebungen (Runtime) zu schaffen.
Die Laufzeitumgebung (Runtime) beschreibt, wie ein Container Image (OCI) erstellt und auf die Festplatte entpackt wird. Und wie ein Container Image heruntergeladen, entpackt und aus Container ausgeführt wird.
Mit Containern kann der Anwendungscode von der zugrunde liegenden Infrastruktur abgekoppelt werden. Das erleichtert auch das Management unterschiedlicher Versionen einer Software. Außerdem lassen sich Anwendungen so schneller und leichter auf andere Deployment-Umgebungen migrieren.

Wenn Sie viele verschiedene Prozesse und Anwendungen auf einem einzigen Server ausführen, wie dies bei Bereitstellungstools wie Kubernetes der Fall ist, ist es vor allem aus Sicherheitsgründen wichtig, jeden Prozess zu isolieren.

Ein Container sollte nicht in der Lage sein, die Kontrolle über die Ressourcen eines anderen zu erlangen, denn wenn dieser Container dann kompromittiert wird, könnte dies das gesamte System kompromittieren. Diese Angriffsmethode ähnelt der Funktionsweise des CPU-Bugs Meltdown; verschiedene Threads eines Prozessors sollten voneinander isoliert werden. Ebenso sollten Prozesse, die auf unterschiedlichen virtuellen Systemen (Containern) laufen, von anderen Containern isoliert werden.

Namespaces erreichen diese Isolation auf Kernel-Ebene. Ähnlich wie die Anwendung chroot funktioniert, die einen Prozess in einem anderen Root-Verzeichnis einsperrt, trennen Namespaces andere Aspekte des Systems. 

Es gibt 7 Namespaces, in unserem Fall schauen wir uns die 5 wichtigsten an

* IPC -Interprozess-Kommunikation: Dieser Namespace steuert, ob Prozesse direkt miteinander kommunizieren können. (Beispiel, Screenshot?)
* NET - Netzwerkressourcen
* PID -Prozess-IDs
* USER - Benutzer/Gruppen-Ids
* (UTS - Systemidentifikation): Über diesen Namespace kann jeder Container einen eigenen Host- und Domänennamen erhalten.

* IPC Um die IPC aufzuzeigen, wechseln wir mittels dem Befehl `sudo unshare -n  -p --fork  --mount-proc sh` (Anschauen!) auf einen eigenen Netzwerk- und Prozess-ID

Und testen dieses mit folgenden Befehlen: 

pstree -p               # zeigt nur Prozess in meinem Namespace
ping google.com         # kann nicht aufgelöst werden, weil Netzwerk fehlt
ip addr                 # nur loopback Netzwerkadapter vorhanden

Dabei erhalten wir die gewünschten Resultaten: 

![](https://github.com/avii3x/cnt/blob/af50761ea3ae2ea318443f1d41d3e1144c0250a7/Kompetenz%20H/IPC.PNG)


Verwendung von docker statt sudo unshare und Ausführen der drei obigen Befehle: (ANSCHAUEN!)

![](https://github.com/avii3x/cnt/blob/db388263487aa83d29e372591aa7ec5604f2b572/Kompetenz%20H/IPC2.PNG)



Wofür Container?

zum abklären: Wie zeige ich die grösse von node.js auf, die nicht packetiert wurde


# Kompetenzbereich H.2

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

Wir können auch eine weitere Instanz starten lassen, dabei verändert sich die App selbst nicht, sondern delegieren dem Container Runtime (Docker) das Portmapping, mittels folgendem Befehl: `docker container run -d --name app2 -p 8081:8080 marcellocalisto/webapp_one:1.0
curl localhost:8081`, und kontrollieren mittels Iptables über den Befehl `sudo iptables -t nat -L -n`, und erhalten folgende Liste, worauf wir die zwei gestarteten Instanzen mit eigener Port sehen:

![](https://github.com/avii3x/cnt/blob/e60133101f95fdd0ae184e0e4611cabf5deabce9/Kompetenz%20H/Iptable.PNG)


Frage: (Warum kann ich die App aber mehrmals starten? Nur am Portmapping kann es nicht liegen, siehe Linux Namespaces.)

Wir wechseln in den ersten Container mittel dem Befehl `docker exec -it app1 bash` und schauen uns die Netzwerk-Adapter an.

Jetzt sind wir im Container, dort fehlen aber einige Befehle, welche wir zuerst installieren müssen. Der Hintergrund ist, dass im Container nur die Dateien seines Images sichtbar sind:
`apt update`
`apt install -y iproute2 psmisc`

Nachdem wir nun in den Container befinden, welchen wir updatet haben, können wir mittel dem Befehle `ip addr` uns die Netzwerkadapter anschauen: 

Wenn wir nun die Ip unseers Dockers. hier 172.17.0.2 mit der IP der VM 10.0.43.49 vergleichen, sehen wir, dass sie unterschiedlich ist

![](https://github.com/avii3x/cnt/blob/1afb7f1827f4fe63e10d4b7de60ca4714dc6cd86/Kompetenz%20H/Netzwerkadapter.PNG)


Ein blick in die Prozess Hierarchie mittels dem Befehl `pstree -p -T` zeigt die abgespeckte Hierarchie im Container

![](https://github.com/avii3x/cnt/blob/a07d9a958a2f0df6bc5bd47d5bfa91a4edbe3ae3/Kompetenz%20H/prozesshierarchiecontainer.PNG)

Fazit: Jeder Container verfügt, vereinfacht, über:

ein eigenes Dateisystem (darum mussten wir zuerst SW installieren)

einen eigenen Netzwerk-Adapter

eine eigene Prozesshierarchie.


# Kompetenzbereich I

**IE1: Ich kann Container Laufzeitumgebungen für verschiedene Anwendungsfälle aufsetzen**

Die Laufzeitumgebung ist die Umgebung, in der ein Programm oder eine Anwendung ausgeführt wird. In dieser Umgebung wird kein komplettes Betriebssystem installiert, sondern nur ein Hostsystem und die  benötigten Komponenten damit ein System funktioniert. Dadurch kann sehr viel Platz gespart werden


`            #cloud-config
            users:
            - name: ubuntu
            sudo: ALL=(ALL) NOPASSWD:ALL
            groups: users, admin
            home: /home/ubuntu
            shell: /bin/bash
            lock_passwd: false
            plain_text_passwd: 'password'        
            # login ssh and console with password
            ssh_pwauth: true
            disable_root: false    
            packages:
            - docker.io
            runcmd:
            - sudo usermod -aG docker ubuntu `


**IE2: Ich kann Container Images erstellen**

Zunächst wurde das Repository, (App, Dockerfile) aus dem gitlab auf einen lokales zuvor erstelltes Verzeichnis geklont

Danach wird ein Image mittels dem Befehl `docker image build -t fitimj/webapp_one:1.0 .` aus das geklonte Repository ( APP samt Dockerfile) erstellt
![](https://github.com/avii3x/cnt/blob/ed12497c0efdae0c2584654dbb3ad361a95cf056/Kompetenz%20I/2.1.PNG)

Wenn wir es mit dem Inhalt des Dockerfile vergleichen, so sehen wir, dass Docker das Image, wie durch die Image-Spezifikation der OCI vorgeschrieben in 6 Schritten erstellt hat. 
![](https://github.com/avii3x/cnt/blob/18c29145c6c31bd9a3b1e6e4015dd7e658d2175b/Kompetenz%20I/dockerfile.PNG)

mittels dem Befehl `docker image ls` werden unsere Images aufgelistet
![](https://github.com/avii3x/cnt/blob/ed12497c0efdae0c2584654dbb3ad361a95cf056/Kompetenz%20I/4.PNG)

Um das Image für weitere Anwendungen und in anderen Umgebungen nutzen zu können, speichern wir es zu Testzwecken auf dem dem Repository von Docker Hub, dazu müssen wir einen Account erstellen, und uns mittels dem account über den Befehl docker login --username=fitimj einlogen

![](https://github.com/avii3x/cnt/blob/93af1bde1862d99c3a996f89a5b9814cb73d5a41/Kompetenz%20I/6.PNG)


Und mittels dem Befehl `docker image push fitimj/webapp_one:1.0` das Image auf Docker-Hub raufladen
![](https://github.com/avii3x/cnt/blob/93af1bde1862d99c3a996f89a5b9814cb73d5a41/Kompetenz%20I/7.PNG)



Wenn wir nun unser account auf DockerHub  ansehen, so finden wir unser zuvor raufgeladenes Image
![](https://github.com/avii3x/cnt/blob/93af1bde1862d99c3a996f89a5b9814cb73d5a41/Kompetenz%20I/imageaufdockerhub.PNG)

weitere nützliche Befehle: 

*  `docker image ls | grep -i fitimj`  Checken, ob Images mit dem Namen "Calisto" vorhanden sind
*  `docker image inspect <ID>`  Image-Details inspizieren
*  `docker container run -d --name cal-web -p 8080:8080 fitimj/webapp_one:1.0`  Docker Container starten

*  `docker container ls -a | grep -i fitimj`  Checken, ob Container mit dem Namen "Calisto" läuft
*  `docker container stop 055`  Container mit der ID 055* stoppen
*  `docker container start 055`  Container mit der ID 055* starten
*  `docker container stop cal-web01`  Container mit dem Containernamen "cal-web01 stoppen
*  `docker container rm 055`  Container mit der ID 055* löschen

(was ist dre UNterschied zwischen container run und container start?)


**IE3: Ich kann unterschiedliche Container Registries verwenden**

![](https://github.com/avii3x/cnt/blob/dcdeb3a817827ec0b2d7a6fee79da98b498c53b1/Kompetenz%20I/Gitlabrepository.PNG)

![](https://github.com/avii3x/cnt/blob/368a32a2ae7403fe5dffab52557966326901ec00/Kompetenz%20I/cloneausGitLab.PNG)

![](https://github.com/avii3x/cnt/blob/368a32a2ae7403fe5dffab52557966326901ec00/Kompetenz%20I/cloneausGitLab2.PNG)

![](https://github.com/avii3x/cnt/blob/368a32a2ae7403fe5dffab52557966326901ec00/Kompetenz%20I/cloneausGitLab3.PNG)



# Kompetenzbereich J

**JE1: Ich kann Microservices erstellen**

(Frage: Order, Catalog usw.  ist als eigener Microservices erstellt worden, oder eigene Container?)
 fehlermeldung siehe fotos


Zuerst brauchen wir eine HTML Seite die wir angezeigt haben wollen. Dazu nehmen wir unsere Seite vom Modul IG2.

![image](https://github.com/avii3x/cnt/blob/a0651310a49faec7eaeb622a6ddfa7ddeed2378a/Kompetenz%20J/MicrosoftTeams-image%20(6).png)


Nun müssen wir eine neue Docker Datei im Visual Studio Code erstellen. In diesem brauchen wir die zwei Variabeln From und Copy. Bei From geben wir nginx:alpine ein damit unsere Datei auf den nginx Webserver zugreifen kann. Bei Copy geben wir den Pfad unserer HTML Datei an.

![image](https://github.com/avii3x/cnt/blob/a0651310a49faec7eaeb622a6ddfa7ddeed2378a/Kompetenz%20J/MicrosoftTeams-image%20(7).png)


Hier erstellen wir ein docker image mit dem Namen testappwebseite3.

![image](https://github.com/avii3x/cnt/blob/a0651310a49faec7eaeb622a6ddfa7ddeed2378a/Kompetenz%20J/MicrosoftTeams-image%20(5).png)


Anschliessend starten wir das image welches wir erstellt haben mit dem run Befehl.

![image](https://github.com/avii3x/cnt/blob/a0651310a49faec7eaeb622a6ddfa7ddeed2378a/Kompetenz%20J/MicrosoftTeams-image%20(3).png)


Da wir den Port 80:80 beim run mitgegeben haben können wir unsere HTML Seite aufrufen indem wir lediglich localhost im Browser eingeben.

![image](https://github.com/avii3x/cnt/blob/a0651310a49faec7eaeb622a6ddfa7ddeed2378a/Kompetenz%20J/MicrosoftTeams-image%20(4).png)


Hier kann man unsere verschiedenen images sehen und diese auch bei Bedarf von hier aus starten, indem man auf run drückt.

![image](https://github.com/avii3x/cnt/blob/afcbea4b494b188bc66e300da1ff05c7f96e26ad/Kompetenz%20J/MicrosoftTeams-image%20(8).png)


Nun kann man alle Containers sehen sowie starten und anschliessend im Brwoser öffnen.

![image](https://github.com/avii3x/cnt/blob/afcbea4b494b188bc66e300da1ff05c7f96e26ad/Kompetenz%20J/MicrosoftTeams-image%20(9).png)









# Kompetenzbereich K

**KE1: Ich kann die Merkmale von Kubernetes erklären**

Mit Kubernetes erhalten Sie eine Plattform, auf der Sie Container in Clustern auf physischen oder virtuellen Maschinen planen und ausführen können. 
Kubernetes ist ein Begriff, der sich aus dem altgriechischen abgeleitet hat und Steuermann oder Pilot bedeutet.
Stellen Sie sich vor, der Entwickler sagt dem Steuermann: „Ich will eine skalierbare App, wie eine digitale Workstation, aber ich will nicht die Infrastruktur berücksichtigen müssen“, das ist die Rolle, die Kubernetes spielt. Kubernetes ist eine portable, erweiterbare und skalierbare Open-Source-Containercluster-Management-Lösung. K8s automatisiert die Bereitstellung, Skalierung und Verwaltung von containerisierten Anwendungen vollständig. Es synchronisiert die Computer-, Netzwerk- und Speicherinfrastruktur entsprechend den Workloads der Benutzer.


![](https://github.com/avii3x/cnt/blob/d2770cddcd642075aea60692c3d0c8204effd943/Kubernaters1.PNG)

Der Altbekannte Weg zur Bereitstellung von Anwendungen war die Installation der Anwendungen auf einem Host mit dem Betriebssystempaketmanager. Dies hatte den Nachteil, dass die ausführbaren Dateien, Konfigurationen, Bibliotheken und Lebenszyklen der Anwendungen untereinander und mit dem Host-Betriebssystem verwoben waren. Man könnte unveränderliche Virtual-Machine-Images erzeugen, um vorhersehbare Rollouts und Rollbacks zu erreichen, aber VMs sind schwergewichtig und nicht portierbar.

Der Neue Weg besteht darin, Container auf Betriebssystemebene und nicht auf Hardware-Virtualisierung bereitzustellen. Diese Container sind voneinander und vom Host isoliert: Sie haben ihre eigenen Dateisysteme, sie können die Prozesse des anderen nicht sehen, und ihr Ressourcenverbrauch kann begrenzt werden. Sie sind einfacher zu erstellen als VMs, und da sie von der zugrunde liegenden Infrastruktur und dem Host-Dateisystem entkoppelt sind, sind sie über Clouds und Betriebssystem-Distributionen hinweg portabel.

**KE1.1  

* Immutable (Unveränderlich) statt Mutable.
> Wenn die Kubernetes-infrastruktur mal erstellt wird, ist es unveränderbar. 
> Vorteile: 
> Unabhängig von anderen, jede Version ist ein eigener Kubernetes-Infrastruktur und es laufen nicht zwei gleiche Versionen in der gleichen Zeit
> Jedes Update, wird als neue Version erstellt, das mehr Übersicht liefert und eine bessere Übersehbarkeit der Probleme
> Bei Problemen bei der neuen Versionen, kann man einfach die alte Versionen wieder verwenden, da sie auch unberührt sind

> Nachteile:
> Man kann bestehende Kubernetis-infrastrukturen nicht modifizieren, im Falle von Problemen, muss eine neue Kubernetes-Infrastrktur erstellt werden
> Man kann Kubernetes-infrasktruktur nicht lokal abspeichern, sondern muss der externen Datenspeicher (Cloud?) erweitern werden
         

* Deklarative statt Imperative (Ausführen von Anweisungen) Konfiguration.
> Deklarative: Anstatt jeden Schritt/Anweisung aufzuführen, entscheidet eine zugrunde liegende Software, wie genau dies passieren soll. 
> (Frage: Wo am Kubernetes-infrastruktur ist die Deklarative Arbeitsweise, Konfiguration, FUnktion?)


* Selbstheilende Systeme - Neustart bei Absturz.
> Nach einem Absturz wird die gleiche Infrastruktur wieder geladen, ohne fremdeinwirkung


* Entkoppelte APIs – LoadBalancer / Ingress (Reverse Proxy).
>  Nicht klar was INgress (Reverse Proxy) ist, und warum "entkoppelte APIS" wenn der LOadbalacaner in Kubernetes verwendet wird

* Skalieren der Services durch Änderung der Deklaration.
>  Kann jederzeit erweitert werden (mit Marcel anschauen)

* Anwendungsorientiertes statt Technik (z.B. Route 53 bis AWS) Denken.
> Wird nur Ressourcen die gebraucht werden (mit Marcel anschauen)

* Abstraktion der Infrastruktur statt in Rechnern Denken.
> Kubernetes im Aufbau als digitale Infrasktruktur, anstatt zahlendaten (Mit Marcel prüfen)


**KE2: Ich kann einen Kubernetes Cluster installieren**

(frage, was ist unterschied zwischen normalen join und worker join in den cluster)
(frage. join 39 hat nicht funktioniert)
(frage: weiteres 39 hat nicht funktioniert
(frage: unterschied wen man die VM ohne cloudinit als worker verwendt)

Vm erstellt : cluster-35, cluster-36, cluster-38
![](https://github.com/avii3x/cnt/blob/eb2ecdf412d814c0ceefe4a7285880d9437f3ac6/Kompetenz%20K/ke2.1.PNG)

Cluster-35 ist matser, die anderen zwei worker
![](https://github.com/avii3x/cnt/blob/eb2ecdf412d814c0ceefe4a7285880d9437f3ac6/Kompetenz%20K/ke2.2.PNG)

mit Befehl `microk8s add-node` die VM cluster-35 zum Master erklärt, und die ausgegeben informationen `microk8s join 10.0.43.59:25000/1e54986e0ff03b9647117af2b5ef4af0/c162e05f8f96 --worker`   dazu verwendet die andreen zwei VM als seine worker/slave zu verbinden
![](https://github.com/avii3x/cnt/blob/eb2ecdf412d814c0ceefe4a7285880d9437f3ac6/Kompetenz%20K/ke2.3.PNG)


mit dem Befehl `microk8s kubectl get no` den Cluster anschauen, bzw.- die nun in einem Cluster  erbundenen VM`s, das geht nur über den masters
![](https://github.com/avii3x/cnt/blob/eb2ecdf412d814c0ceefe4a7285880d9437f3ac6/Kompetenz%20K/ke2.6.PNG)



dashborad-view funktioniert nicht

**KE3: Ich kann Kubernetes Ressourcen deren Einsatzzweck zuordnen**

Die wichtigsten Ressourcen:

Pods - Eine Gruppe von Container

Service - steuert den Zugriff auf einen Pod

Ingress - ermöglicht den Zugriff auf einen Service über einen URL (Reverse Proxy)

ReplicaSet - Bestimmt die anzahl Pods und stellt diese zur Verfügung, kann neue nach Template erstellen damit gewünschte Anzahl Verfügbar ist

Deployment - für deklarative Updates von Container Images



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


![](https://github.com/avii3x/cnt/blob/4380bd27e71c0e42500a9f9d73594df00ffc8389/Kompetenz%20L/hero-banner.png)

