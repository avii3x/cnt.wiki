# Kompetenzbereich A


**A1  Ich kann VMs für Services einsetzen**

Folgende Services wurde verwendet:

* apache2 
* mySQL 
* BitVise
* Wireguard VPN
* Adminer
* PHP

**A2 Ich kann selber (SSH) Public/Private Keys erstellen und einsetzen**


Mittel SSH Key kann ein verschlüsselter Zugriff auf ein System hergestellt werden. SSH Keys bestehen immer aus einem Public Key und einem Private Key. Der Public Key wird auf dem Cloud Service hinterlegt. Der Private Key auf dem Zugriffsgerät.
[Beispiel](https://github.com/avii3x/cnt/blob/21c76c6f5646c05f37208ae9feab586d5d107177/SSH%20Key/keytest.pub.txt) wie ein SSH Key aussehen kann. 




Die hier verwendet SSH Keys haben wird mit dem Programm [Bitvise](https://www.bitvise.com/ssh-client-download) erzeugt:



Über den Client Key Manager (1/2) kann ein neuer SSH Key erzeugt werden der dann über die Export Funktion (3) auf einer VM abgespeichert werden kann. 

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/Bitvise.PNG)

Den zuvor auf dem lokalen Computer exportierten Schlüssel, mittels Notepad öffnen, und denn Inhalt beim erstellen der VM auf [Azure](https://portal.azure.com/home ) mitgeben

![](https://github.com/avii3x/cnt/blob/e23a0f4b99877460b026e1eafb5c934a8acc7a17/Kompetenz%20A/Bitvise2.PNG)




**A3 Ich kann einen SSH Key erstellen und diesen für die Verbindung zur VM verwenden**

Ein SSH Key wurde mittels Bitvise erstellt und im MAAS abgespeichert. 
Im Maas kann unter dem Reiter Ubuntu/SSH Keys ein SSH Key importiert (1) werden. 
Im Pop-Up fenster uplaod (2) auswählen und den SSH Key kopieren. 


![](https://github.com/avii3x/cnt/blob/8285d4c9b88009f6c656a3b0d6cd1c3493b85e8c/Kompetenz%20A/Maas%20SSH%20key.JPG)


Auf Bitviser, die IP der zuvor erstellten VM eintragen (1), Username und den zuvor erstellten SSH Schlüssel auswählen (2), sich einloggen (3) und die cmd Konsole(4) zur VM starten (5)

![](https://github.com/avii3x/cnt/blob/303a1e71bd1e718af267f2233e3bb018cac78882/Kompetenz%20A/A3Bitvise.png)


Alternative kann die VM übers CMD mit dem SSH Key zugegriffen werden: `ssh -i C:\Users\fjanu\Downloads\VM2test_key.pem azureuser@20.67.50.165` 





**A4 Ich kann Linux Pakete suchen und installieren**

Die Linux Pakete, Task und Gruppen können Online gesucht werden, und mittels Cloud.Init installiert. 

Alternativ auch mit den Befehlen `apt-cache pkgnames` oder `apt search` gesucht, und mit dem Befehl `apt install` installiert 


Folgende Linux Pakete wurden mittels Cloud.Init installiert:

* apache2     webserver
* nginx       webserver
* adminer     Datenbank
* mysql       Datenbank


**A5 Ich kann Linux Befehle einsetzen und deren Funktion erklären**

Einige Beispiele für Linux befehle: 


* Sudo - Superuser command
* sudo apt-get -y upgrade - führt ein softwareupdate durch falls vorhanden
* sudo apt-get remove - entfernt ein package, Konfiguration bleibt aber vorhanden für späteren gebrauch bei neuinstallation
* sudo apt-get purge - entfernt ein package komplett mit Konfiguration
* sudo apt-get changelog - zeigt das changelog
* sudo apt update  - update von etc/apt/sources.list repository
* sudo a2enconf    - start app and load new config


`sudo apt install apache2` - installiert paket apache2

`sudo apt-get update-` -Repositories aktualisieren

`sudo apt-get -y upgrade- ` -bestehende Software aktualisieren

`sudo apt-get -y autoremove -` -Aufräumen, nicht mehr benötigte Software entfernen

`sudo apt-cache search [keyword] - ` -Suchen nach einem bestimmen Programmpaket.

`sudo dpkg -i [Programmpaket] -` -Installieren eines vorher downloadeten Programmpaketes



Beispiel für den Command sudo apt-get -y upgrade
![](https://github.com/avii3x/cnt/blob/b5bcef624b7315da64ae896bdee6044119fee345/Kompetenz%20A/Terminal%20Upgrade.JPG)

BefehL: sudo apt install apache 2 

Bedeutung Code: Der Webserver Apache 2 wird installiert. 

![](https://github.com/avii3x/cnt/blob/9da3c3127baafbcaf526a47eb33de5eefc0a2f68/Kompetenz%20A/GetImage.png)


# Kompetenzbereich B

**B1 Ich kann Infrastructure as Code mit Beispielen erklären**


Mit Infrastructure as Code können unter anderem VM automatisiert verwaltet und aufgesetzt werden. Dazu wird eine Konfigurationsdatei erstellt wo alle Vorgaben enthalten sind. Somit wird die Infrastructure jedes mal gleich programmiert und aufgesetzt, egal wie viele Maschinen angeschlossen sind

Dies geschieht in unserem Projekt mittel Cloud-Init Datei.


**B2 Ich kann VMs mit eigenen Cloud-init Scripten aufsetzen**

Wir haben 2 [Cloud-Init](https://github.com/avii3x/cnt/tree/main/Config%20Files) Files erstellt und damit 2 VMs auf 3 verschiedenen Clouds erstellt. 

**B3 Ich habe Cloud-init mit Beispielen Dokumentiert**

Cloud Init Files dienen zur Automatischen Aufsetzung von VMs

Beginnt immer mit #cloud-config
* users: erstellt user und user gruppen
* packages: installiert gewünschte Linux pakete
* Write_files: neues modulabschnitt 
* content: der Inhalt der Konfigurationsdatei
* runcmd: führt shell befehle aus

Mit diesem [Cloud-Init](https://github.com/avii3x/cnt/blob/df4ae4ba2613b208677943f0b4d8766b05f62e78/Config%20Files/apache.yaml) File wurde getestet.


**Apache**


Über die Öffentliche IP kann auf die VM zugegeriffen werden und mit folgendem Resultat:

![](https://github.com/avii3x/cnt/blob/e566b3f9e1428d4e32a89d4aa28f0a9df1b8ff32/Kompetenz%20B/Result%20cloud%20init.png)

**SQL/Adminer**

Auf einer VM wurde mittel Cloud-Init File ein SQL Server erstellt. Auf einer zweiten VM mittels Cloud-Init das package Adminer zur Datenbankverwaltung. 
Der Port 3306 muss zwingend für SQL offen sein. 

Die VM mit Adminer per IP/Adminer aufrufen, Login daten eingeben.

![](https://github.com/avii3x/cnt/blob/e8c72674e449470c73105609cd32966a59bb6196/Kompetenz%20C/Adminer%20login.png)

![](https://github.com/avii3x/cnt/blob/e8c72674e449470c73105609cd32966a59bb6196/Kompetenz%20C/adminer%20start.png)


**B4 Ich kann den Aufbau einer YAML Datei erklären**

YAML ist eine vereinfachte Auszeichnungssprache (markup language) zur Datenserialisierung.

Jede YAML datei beginnt mit --- und ist als .yaml abgespeichert.
YAML unterstützt unter anderem Zeichen, Zeichenfolgen, Ganzzahlen, schwebende Werte und Sammlungen wie Arrays, Listen, die aus grundlegenden Datentypen erstellt werden.

Hier ist ein Beispiel von einer YAML Datei die auch funktioniert. Das der Code richtig ist sieht man in der Überprüfung von YAML-Lint
![](https://github.com/avii3x/cnt/blob/1dadf1bd2ecfaa861677f06f757ec3cbd175691f/Kompetenz%20B/YAML.PNG)


**B5: Ich kann die Cloud-init Scripte mit Dokumentation (z.B. als Markdown) in einem Git Repository ablegen**

Für die Dokumentation unseres Projektes werde Github verwendet.
Die Cloud-init Files sind auf Git-hub abgelegt. 

**B6 Ich kenne Git Funktionen zur Repository Pflege wie git pull, commit und push**

Die Grundlegenden Befehle für Git: 

* git clone - nimmt das aktive repository und erstellt eine Kopie
* git pull - nimmt Inhalte von einem 2. Repository und übernimmt diese in das Aktive Repository
* git commit - änderungen werden mit diesem Befehl gesendet (commited)
* git push - wird verwendet um lokale änderungen an ein Zentrales Repository zu senden

# Kompetenzbereich C

**CE1: Ich kann die Cloud Services einsetzen**

In diesem Projekt wurde TBZ MAAS, Microsoft Azure und Amazone AWS verwendet. 

**CE2: Ich kann Cloud CLI Tools einsetzen und habe diese mit Beispielen Dokumentiert**

[Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli) auf dem lokalen CMD mit `az login` starten und über den Webserver Anmelden, danach zurück zum CMD Fenster

`az login`

`az vm create --resource-group mygroup --name myvm --image UbuntuLTS`

https://docs.microsoft.com/en-us/cli/azure/service-page/list%20a%20-%20z?view=azure-cli-latest


**CE3: Ich kann mittels Lift und Shift/Reshape Services in die Cloud verschieben, mit Dokumentation**

Lift & Shift verschiebt Anwendungen und Daten in die Cloud, ohne dass grössereVeränderungen an der Funktionsweise, dem Design und dem Code der Applikation vorgenommen werden. In unserem Fall wurden VM auf die Cloud AWS und Azure mittels Cloud-Init Code verschoben. 

Lift & Reshape, erweitert „Lift & Shift“ dahingehend, dass bei der Migration eine Optimierung hinsichtlich der Infrastruktur (z.B. Anzahl der virtuellen CPUs in einer VM oder Update auf eine neuere Betriebssystemversion) vorgenommen wird.

![](https://github.com/avii3x/cnt/blob/5b07713b2440d79b8c001572f86483be8911a600/Kompetenz%20C/Lift%20and%20shift.JPG)

Lift&Shift wurde in C4 behandelt in dem VMs aus MaaS auf Cloud AWS und Azure mittels Cloud-Init Code verschoben wurden.

 
Im Lift&Reshape wurde der Service vom IAAS in PAAS verschoben:

**Auf Microsoft Azure neue SQL Datenbank erstellt**

![](https://github.com/avii3x/cnt/blob/5b07713b2440d79b8c001572f86483be8911a600/Kompetenz%20C/DB%20Infos.png)

Loginfenster Adminer

![](https://github.com/avii3x/cnt/blob/5b07713b2440d79b8c001572f86483be8911a600/Kompetenz%20C/db%20login.png)

Oberfläche Adminer Datenbankverwaltung mit Verküpfung zur SQL Datenbank

![](https://github.com/avii3x/cnt/blob/5b07713b2440d79b8c001572f86483be8911a600/Kompetenz%20C/DB%20Oberfl%C3%A4che.png)


**C4: Ich kann VMs auf mindestens 3 Cloud erstellen**

**[Azure Cloud](    www.portal.azure.com )**

Auf der Azure Cloud unter Virtuelle Computer eine neue VM erstellen
Je nach bedarf kann ein neuer SSH Key generiert werden, ein bestehender oder ein bereits zuvor abgespeicherten SSH Key verwendet werden. 

![](https://github.com/avii3x/cnt/blob/2ba4814750f5345abe34b1c2d09fc684c5af4711/Kompetenz%20C/Azure%20Setup.png)

Ports freigeben damit von extren zugegriffen werden kann. 

![](https://github.com/avii3x/cnt/blob/2ba4814750f5345abe34b1c2d09fc684c5af4711/Kompetenz%20C/Azure%20Ports.png)

Optional kann noch ein Cloud-Init File hinzugefügt werden.

Sobald die VM bereit ist wird sie auf der Übersicht unter Virtuelle Computer aufgelistet.

![](https://github.com/avii3x/cnt/blob/48a7793b059cf8af771aedfaa82495506bd9faf7/Kompetenz%20C/uebersicht%20Azure.png)


**TBZ MAAS**

Mittels Wireguard VPN auf die TBZ MAAS verbinden. 
Im Reiter KVM das project auswählen wo eine VM erstellt werden soll. Bei uns heisst das project cnt-24 itse21a.

![](https://github.com/avii3x/cnt/blob/41dc2617d09b4a3d0109b420444b21e999e51db6/Kompetenz%20C/MAAS%20KVM.JPG)

Hier kommt man auf eine übersicht mit einem button für compose VM. 

![](https://github.com/avii3x/cnt/blob/41dc2617d09b4a3d0109b420444b21e999e51db6/Kompetenz%20C/MAAS%20Compose%20VM.JPG)

In diesem Bereich werden die Parameter für die VM gesetzt. 

![](https://github.com/avii3x/cnt/blob/41dc2617d09b4a3d0109b420444b21e999e51db6/Kompetenz%20C/MAAS%20VM%20setup.JPG)

Im Bereich Machines ist die Übersicht wann die VM Ready ist. 

![](https://github.com/avii3x/cnt/blob/41dc2617d09b4a3d0109b420444b21e999e51db6/Kompetenz%20C/MAAS%20VM%20ready.JPG)

Sobald die VM ready ist, auswählen und über take action auf Deploy. 
In diesem Pop-Up fenster kann optional der Cloud-Init text eingefügt werden. 

![](https://github.com/avii3x/cnt/blob/41dc2617d09b4a3d0109b420444b21e999e51db6/Kompetenz%20C/MAAS%20deploy.JPG)

Der status wechselt auf Deployed wenn alles fertig ist. 

![](https://github.com/avii3x/cnt/blob/41dc2617d09b4a3d0109b420444b21e999e51db6/Kompetenz%20C/MAAS%20uebersicht.JPG)


**AWS Cloud**

Unter EC2 eine neue Instance starten

![](https://github.com/avii3x/cnt/blob/c860a5781cc3c4a700d55fb3d647450960a1f4b6/Kompetenz%20C/AWS%20start.JPG)

Image für die VM auswählen. In unserem Fall Ubuntu. 

![](https://github.com/avii3x/cnt/blob/c860a5781cc3c4a700d55fb3d647450960a1f4b6/Kompetenz%20C/AWS%20IMage%20auswahl.png)

Instance Typ auswählen

![](https://github.com/avii3x/cnt/blob/70c2eaaf42b5dc02fb2a2653a7bf69fd4536083e/Kompetenz%20C/AWS%20Typ%20auswahl.JPG)

im Nächsten Abschnitt kann wenn gewünscht ein Cloud-Init Text hinzugefügt werden.

![](https://github.com/avii3x/cnt/blob/70c2eaaf42b5dc02fb2a2653a7bf69fd4536083e/Kompetenz%20C/AWS%20Konfig.png)

Im Abschnitt 6. Security Groupe gewünschte Port konfigurieren

![](https://github.com/avii3x/cnt/blob/70c2eaaf42b5dc02fb2a2653a7bf69fd4536083e/Kompetenz%20C/AWS%20Ports.png)

Wenn die VM bereits, wird sie in der Übersicht angezeigt.

![](https://github.com/avii3x/cnt/blob/70c2eaaf42b5dc02fb2a2653a7bf69fd4536083e/Kompetenz%20C/AWS%20Instance.png)

