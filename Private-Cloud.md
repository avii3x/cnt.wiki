 Private Cloud 


# Kompetenzbereich D


**DE1  Ich kann Metal as a Service mit Beispielen erklären**

In unserem Fall verwenden wir die von der TBZ zur Verfügung gestellte Hardware, dabei wird anders als auf dem Bild dargestellt, auf einem! Rechner der Rack Control, Region Control und Ubuntu installiert, und drei weitere Rechner werden als als Ressource für die Cloud zur Verfügung gestellt.




![](https://github.com/avii3x/cnt/blob/3784f6c0c238318388d3912f81a8a8dadffbc2e6/Kompetenz%20D/C1.PNG)





**DE2: Ich kann weitergehende Konzepte von Maas.io einsetzen, wie Region Controller, VLANs, Monitoring etc.**

In unserem Fall haben wir drei verschiedne VLAN, Subnetz erstellt, und ihre zu testzwecken an drei verschiedene VMs zugeordnet. 


Die Vlan können im User Interface, oder per Command Line Interface per befehle erstellt werden, wir haben es mit dem UI erstellt

Vlan werden über den Subnet task erstellt, indem man einen beliebigen Namen und eine VID vergibt

![](https://github.com/avii3x/cnt/blob/608b51b085a8e8be6ede744fc975476bda904749/Kompetenz%20D/DE2_2.PNG)


Im zweiten Schritt wird ein Subnetz erstellt, worin die IP samt Maskierung eingegeben wird, und mit dem zuvor erstellten Vlan verbunden. 

Die Vlan werden anhand Änderung der zwei-letzten IP-Oktete voneinander getrennt  

![](https://github.com/avii3x/cnt/blob/357ec05b4c9d401bc724f3313ca53e41d3549d23/Kompetenz%20D/DE2_3.PNG)

Im letzten Schritt werden die VM kommissioniert, und den zuvor erstellten Vlans zugewiesen und anschliessend deployed. 

Nachträglich können die VM nicht an verschiedene Vlan verschoben werden

![](https://github.com/avii3x/cnt/blob/927c50f7dc689575a3a1ba998bb62982f3fc22fa/Kompetenz%20D/DE1_1.PNG)

Dies Zuweisung geschieht über die Netzwerkkarte

![](https://github.com/avii3x/cnt/blob/a3df5227da59808986bd77235f109ed513df99ee/Kompetenz%20D/DE1_2.PNG)

Dabei wird das Vlan ausgewählt, das dazu gehörige Subnetz,  und der VM eine statische IP vergeben. Für DHCP müsste man die IP Range der Subnetzes definieren. 

![](https://github.com/avii3x/cnt/blob/bdbd98eb86871eea0a14b389032ea86ec883f8c6/Kompetenz%20D/DE1_3.PNG)

ZU testzwecken, wurden hier drei VMs an drei zuvor erstellte VLANs zugewiesen. Die IP bestätigt die verschiedenen Netze 

![](https://github.com/avii3x/cnt/blob/c9d8c535a7b24ba0e4aa3945828f61cd5f748223/Kompetenz%20D/DE2_7.png)


**DE3: Ich kann VPN mittels Metadata konfigurieren**

Eine VPN ist einfach ausgedrückt, eine Verbindung zwischen zwei verschiedenen Netze, die in unserem Fall durch Wireguard erstellt wird.

Dazu wird mittels Metadaten oder Cloud init  

Mittels Metadaten oder Cloud init können VPN eingebunden werden, wir haben uns für die Cloud Init Methode entschieden. 

Dabei werden die VPN Information für WireGuard im Cloud-init Script mitgegeben.

Der Begriff bezieht sich auf Informationen, welche die eigentlichen Daten ergänzen. Oftmals liefern Metadaten nähere Details über den Kontext des Inhalts oder geben Anweisungen zum Umgang mit Daten. Auf diese Weise spielen Metadaten sowohl in der EDV als auch in der traditionellen Datenverarbeitung (wie etwas Bibliothekskatalogen oder dem Postwesen) eine große Rolle.


ren Konfiguration die Metadaten bereits integriert sind. Dabei werden die VPN-Informationen für WireGuard im Cloud-init Script mitgegeben.


Cloud-Init

In unsrem Fall werden die VPN Informationen für das Wireguard im Cloud-Init Script mitgegeben. 
Jedoch ist auf dem lernMAAS eine Konfiguration schon installiert die es ermöglicht durch ein (- und eine Zahl) bei der Benennung einer VM die VPN IP für diese VM zu vergeben. Doch zuerst muss die VM zu einem AZ hinzugefügt werden, das ermöglicht der VM die WireGuard Konfiguration zu übernehmen. 
Man muss jedoch aufpassen die Nummer 01 ist schon für den Gateway reserviert.



Jede Cloud gibt Metadaten zur Verfügung das sind z.B Cloud Region, Computer Name, Betriebssystem und noch vieles mehr. Diese Daten können benutzt werden um z.B das VPN einzurichten.)


**DE4: Ich kann eine abgesicherte Multicloud Umgebung aufsetzen**

Multi-Cloud beschreibt die Nutzung von zwei oder mehreren verschiedenen Cloud-Diensten gleichzeitig. Während sich der Begriff Multi-Cloud technisch auf jede Implementierung von mehreren Software-as-a-Service- oder Platform-as-a-Service-Angeboten (Software/Platform as a Service) beziehen kann, ist damit meist konkret eine Kombination verschiedener Infrastructure-as-a-Service-Umgebungen (IaaS)-, wie zum Beispiel Amazon Web Services (AWS) und Microsoft Azure gemeint.

Redundanz und Herstellerbindung sind heute die Hauptgründe für den Einsatz von Multi-Cloud.

Vergleich Single Cloud und Multicloud
![](https://github.com/avii3x/cnt/blob/62600353837c0523cf8f718e743fa9c69d877fd8/Kompetenz%20D/Multicloud.PNG)

Bei Single Cloud benützt man nur die Cloud von einem Provider. Anderst ist es bei der Multicloud dort greift man auf mehrere Cloud Anbieter zu wie in unserem Fall auf MAAS, Azure und AWS.

Multicloud Funktionen

![](https://github.com/avii3x/cnt/blob/62600353837c0523cf8f718e743fa9c69d877fd8/Kompetenz%20D/Multicloud_Funktionen.PNG)

Die Multicloud kommt auch oft zum Einsatz wenn man mehrere Dienste von verschiedenen Cloudanbietern braucht. 


Damit wir eine Multicloud einrichten konnten mussten wird das Cloud init File bei jeder VM anpassen. Genauer gesagt musste man die IP Adresse und de Private Key anpassen damit das ganze funktionieren kann. 
Die IP Adressen wurden wie folgt vergeben: MAAS VM 10.3.38.20, Azure VM 10.3.38.21, AWS 10.3.38.22

Das Ziel war es das die verschiedenen VMs der verschiedenen Clouds sich gegenseitig erreichen bzw. anpingen können. Dies testeten wir aus indem wir uns mit den verschiedenen IP Adressen der VMs beim Bitvise anmeldeten. Anschliessend wurde das Terminal gestartet und dort dann ein ping auf eine andere Cloud VM getätigt.


Bitvise AWS

![](https://github.com/avii3x/cnt/blob/62600353837c0523cf8f718e743fa9c69d877fd8/Kompetenz%20D/Bitvise_AWS.png)


Bitvise MAAS

![](https://github.com/avii3x/cnt/blob/62600353837c0523cf8f718e743fa9c69d877fd8/Kompetenz%20D/Bitvise_MAAS.png)


Ping MAAS --> Azure

![](https://github.com/avii3x/cnt/blob/62600353837c0523cf8f718e743fa9c69d877fd8/Kompetenz%20D/Ping_MAAS_Azure.png)

Ping Azure --> MAAS

![](https://github.com/avii3x/cnt/blob/62600353837c0523cf8f718e743fa9c69d877fd8/Kompetenz%20D/Ping_Azure_MAAS.png)

Ping AWS --> MAAS

![](https://github.com/avii3x/cnt/blob/62600353837c0523cf8f718e743fa9c69d877fd8/Kompetenz%20D/Ping_AWS_MAAS.png)


Ping AWS --> Azure

![](https://github.com/avii3x/cnt/blob/c590a5479f3ae8cdc98c0fa74b6a118da99261e7/Kompetenz%20D/Ping_AWS_Azure.png)

# Kompetenzbereich E


**EE1: Ich kann die Service Discovery Umsetzungen einsetzen und dokumentieren**

Mittels Service-Discovery können  Dienste von verschiedenen Clients  anhand Registry und Protokolle sich finden und miteinander kommunizieren

In unserem Test Fall, werden die Port-Informationen, welche für die Dienstnutzung dienen, in unserem Server gespeichert:


NAT Port Weiterleitung aktivieren (ist beim rackserver standardmässig aktiviert) 

`sudo sysctl net.ipv4.ip_forward=1`

Portmapping




Folgende Befehle werden für die Einrichtung der Port Erweiterung angepasst, und auf MAAS über den Wireguard, mit Bitvise eingegeben. 



Für VM order:

`sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 10.0.43.21:80`
`sudo iptables -t nat -A POSTROUTING -p tcp -d 10.0.43.21 --dport 80 -j SNAT --to-source 10.0.38.8`

Für VM customer:
 
`sudo iptables -t nat -A PREROUTING -p tcp --dport 8081 -j DNAT --to-destination 10.0.43.22:80`
`sudo iptables -t nat -A POSTROUTING -p tcp -d 10.0.43.22 --dport 80 -j SNAT --to-source 10.3.38.8`

Für VM catalog:

`sudo iptables -t nat -A PREROUTING -p tcp --dport 8082 -j DNAT --to-destination 10.0.43.23:80`
`sudo iptables -t nat -A POSTROUTING -p tcp -d 10.0.43.23 --dport 80 -j SNAT --to-source 10.3.38.8`


Um zu zu überprüfen, ob die Port Erweiterung erfolgreich war, wird folgender Befehl ausgeführt:
 
`sudo iptables -t nat -L -n`

![](https://github.com/avii3x/cnt/blob/a0be2b98b8c1d6dfface15f4495294358b856c1f/Kompetenz%20E/Portmapping1.png)

Der Reverse Proxy ist ein Proxy, der Ressourcen für einen Client von einem oder mehreren Servern holt. Die Adressumsetzung wird in der entgegengesetzten Richtung vorgenommen, wodurch die wahre Adresse des Zielsystems dem Client verborgen bleibt. Während ein typischer Proxy dafür verwendet werden kann, mehreren Clients eines internen (privaten – in sich geschlossenen) Netzes den Zugriff auf ein externes Netz zu gewähren, funktioniert ein Reverse Proxy genau andersherum.

Der Zugang mittels Port Angabe

`http://<VPN IP Adresse Rack Server>:8080 


Startseite

![](https://github.com/avii3x/cnt/blob/59a3df1281b70efade163c9d8de1d3486fc97746/Kompetenz%20D/My%20Applikation%20Seite.png)


Ordner Seite

![](https://github.com/avii3x/cnt/blob/59a3df1281b70efade163c9d8de1d3486fc97746/Kompetenz%20D/Ordner%20Testseite.png)

Katalog Seite

![](https://github.com/avii3x/cnt/blob/59a3df1281b70efade163c9d8de1d3486fc97746/Kompetenz%20D/Katalog%20Testseite.png)

Ordner Testdatei

![](https://github.com/avii3x/cnt/blob/59a3df1281b70efade163c9d8de1d3486fc97746/Kompetenz%20D/Ordner%20Testdatei.png)


# Kompetenzbereich F

**FE1: Ich kann Persistenz und Sicherung der Daten implementieren und dokumentieren**

**Backup mit Borg auf MAAS**

Datensicherung wurde mittel Borgbackup auf dem MAAS verwirklicht. 

Borg kann mittels apt install borgbackup installiert werden. 

![](https://github.com/avii3x/cnt/blob/ea213a79ba7d56633f53baa5ce1a7925de5f66a2/Kompetenz%20F/Instllation%20backup.JPG)

Mittels mkdir Borg wurde ein neues direcotry erstellt und dann mit  borg init --encryption=repokey /Borg initialisiert. 

![](https://github.com/avii3x/cnt/blob/41d41ef1558afe2090323df3753d992aacaa66e3/Kompetenz%20F/Borg%20init.JPG)

Mit dem Befehl borg create /Borg::Monday ~/backup wird im DIrecotry Borg ein Backup vom Ordner namens backup erstellt. 
Das Backup in Borg wird als Monday bezeichnet. 

![](https://github.com/avii3x/cnt/blob/0e8962c046d4efe1e02f35983be22063d618753c/Kompetenz%20F/Borg%20create.JPG)

Dies kann mit dem command borg list /Borg überprüft werden. 

![](https://github.com/avii3x/cnt/blob/0e8962c046d4efe1e02f35983be22063d618753c/Kompetenz%20F/Borg%20List.JPG)

Mit borg extract /Borg::Monday kann ein Backup in das aktuelle Direcotry extrahiert werden. 
Falls ein Backup nicht mehr benötigt wird kann es mit borg delete /Borg::Monday gelsöcht werden. 

![](https://github.com/avii3x/cnt/blob/5a2388e9920d29ea5e873a020d4c84be0c9017e1/Kompetenz%20F/Borg%20delete.JPG)

**Backup auf Azure**

Backups auf Azure werden über das Backupcenter erstellt. 

![](https://github.com/avii3x/cnt/blob/3ab4b524268ba23c41127d57614830535da2db59/Kompetenz%20F/Azure%20Backup/Backup%20Center.JPG)

Im Backup center kann ein Vault erstellt werden und die VMs in diesem Vault können die VMs gesichert werden. 

Erstellen eines Vault:
![](https://github.com/avii3x/cnt/blob/3ab4b524268ba23c41127d57614830535da2db59/Kompetenz%20F/Azure%20Backup/Backup%20selection.JPG)

Sicherung der VM starten: 

![](https://github.com/avii3x/cnt/blob/3ab4b524268ba23c41127d57614830535da2db59/Kompetenz%20F/Azure%20Backup/VM%20selection.JPG)






