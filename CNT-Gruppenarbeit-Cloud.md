**Kompetenzbereich A**


**A1  Ich kann VMs für Services einsetzen**
Folgende Services wurde verwendet:

* apache2 
* mySQL 
* BitVise
* Wireguard VPN

**A2 Ich kann selber (SSH) Public/Private Keys erstellen und einsetzen**

Die verwendet SSH Keys haben wird mit dem Programm Bitvise erzeugt. SSH Keys bestehen immer aus einem Public Key und einem Private Key. 
Mittel SSH Key kann ein verschlüsster Zugriff auf ein System hergestellt werden.
Der Public Key wird auf dem Cloud Service hinterlegt. Der Private Key auf dem Zugriffsgerät.
Über den Client Key Manager (1/2) kann ein neuer SSH Key erzeugt werden der dann über die export funktion (3) auf einer VM abgespeichert werden kann. 

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/Bitvise.PNG)


**A3 Ich kann einen SSH Key erstellen und diesen für die Verbindung zur VM verwenden**

Wir haben mittels Bitvise ein SSH Key erstellt und auf dem MAAS hinterlegt. 
![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/SSH%20Key%20MAAS.JPG)

Dannach eine Machine erstellen und mit der gegeben IP Adresse und Bitvise verbinden. 

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/MAAS.JPG)

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/Bitvise%20to%20maas.JPG)

![](https://github.com/avii3x/cnt/blob/cb38e552f99c4d69d116bf01489b156ee20a1897/Kompetenz%20A/Terminal%20Ubuntu.JPG)


**A4**

Einige Beispiele für Linux befehle: 

* Sudo - Superuser command
* sudo apt-get -y upgrade - führt ein softwareupdate durch falls vorhanden
* sudo apt-get remove - entfernt ein package, Konfiguration bleibt aber vorhanden für späteren gebrauch bei neuinstallation
* sudo apt-get purge - entfernt ein package komplett mit Konfiguration
* sudo apt-get changelog - zeigt das changelog






