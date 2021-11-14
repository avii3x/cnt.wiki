# Kompetenzbereich A


**A1  Ich kann VMs für Services einsetzen**
Folgende Services wurde verwendet:

* apache2 
* mySQL 
* BitVise
* Wireguard VPN

**A2 Ich kann selber (SSH) Public/Private Keys erstellen und einsetzen**


Mittel SSH Key kann ein verschlüsselter Zugriff auf ein System hergestellt werden. SSH Keys bestehen immer aus einem Public Key und einem Private Key. Der Public Key wird auf dem Cloud Service hinterlegt. Der Private Key auf dem Zugriffsgerät.

Die hier verwendet SSH Keys haben wird mit dem Programm Bitvise erzeugt:

Über den [Client](https://www.bitvise.com/ssh-client-download) Key Manager (1/2) kann ein neuer SSH Key erzeugt werden der dann über die Export Funktion (3) auf einer VM abgespeichert werden kann. 

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/Bitvise.PNG)

Den zuvor auf dem lokalen Computer exportierten Schlüssel, mittels Notepad öffnen, und denn Inhalt beim erstellen der VM auf [Azure](https://portal.azure.com/home ) mitgeben

![](https://github.com/avii3x/cnt/blob/e23a0f4b99877460b026e1eafb5c934a8acc7a17/Kompetenz%20A/Bitvise2.PNG)

**A3 Ich kann einen SSH Key erstellen und diesen für die Verbindung zur VM verwenden**

Wir haben mittels Bitvise ein SSH Key erstellt und auf dem MAAS hinterlegt. 
![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/SSH%20Key%20MAAS.JPG)

Dannach eine Machine erstellen und mit der gegeben IP Adresse und Bitvise verbinden. 

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/MAAS.JPG)

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/Bitvise%20to%20maas.JPG)

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/Terminal%20Ubuntu.JPG)


**A4 Ich kann Linux Pakete suchen und installieren**

Linux packages können Online gesucht werden oder alternativ mit "apt search" und dann mittel Cloud-Init file oder dem Befehl "apt install" installiert werden.

Linux Packages: 
apache2     webserver
nginx       webserver
adminer     Datenbankverwaltung


**A5 Ich kann Linux Befehle einsetzen und deren Funktion erklären**

Einige Beispiele für Linux befehle: 

* Sudo - Superuser command
* sudo apt-get -y upgrade - führt ein softwareupdate durch falls vorhanden
* sudo apt-get remove - entfernt ein package, Konfiguration bleibt aber vorhanden für späteren gebrauch bei neuinstallation
* sudo apt-get purge - entfernt ein package komplett mit Konfiguration
* sudo apt-get changelog - zeigt das changelog


Beispiel für den Command sudo apt-get -y upgrade
![](https://github.com/avii3x/cnt/blob/b5bcef624b7315da64ae896bdee6044119fee345/Kompetenz%20A/Terminal%20Upgrade.JPG)



# Kompetenzbereich B

**B1 Ich kann Infrastructure as Code mit Beispielen erklären**

Mit Infrastructure as Code können VM automatisiert aufgesetzt werden. Dazu wird eine Konfigurationsdatei erstellt wo alle Vorgaben enthalten sind. 
Somit wird die Infrastructure jedes mal gleich programmiert und aufgesetzt, egal wie viele Maschinen angeschlossen werden. 

Dies geschieht in unserem Projekt mittel Cloud-Init Datei.


**B2 Ich kann VMs mit eigenen Cloud-init Scripten aufsetzen**

Wir haben ein Cloud-init File erstellt das automatisch ein apache2 Server erstellt mit einem Begrüssungstext.

**B3 Ich habe Cloud-init mit Beispielen Dokumentiert**



