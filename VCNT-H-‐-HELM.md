# HELM

Helm ist ein Paketmanager für Kubernetes. Ähnlich wie apt für Debian-basierte Systeme oder yum für RPM-basierte Systeme können mit Helm Anwendungen (als "Charts" bezeichnet) in Kubernetes bereitgestellt, verwaltet und paketiert werden.

Charts: Ein Helm-Paket wird als "Chart" bezeichnet. Ein Chart ist eine Sammlung von vorgefertigten Kubernetes Ressourcen. Es kann Services, Deployments, ConfigMaps und viele andere Kubernetes-Objekte enthalten. Charts sind in einer bestimmten Verzeichnisstruktur organisiert, die den Aufbau und die Konfiguration der Anwendung definiert.

Repositories: Dies sind Orte, an denen Charts gespeichert und freigegeben werden können. Sie können als Analogie zu Paket-Repositories für Linux-Distributionen betrachtet werden.

Templating:
Helm verwendet die Go-Template-Sprache für das Templating. Dies ermöglicht die dynamische Generierung von Kubernetes-Ressourcen-Dateien basierend auf den in values.yaml angegebenen Werten.

Installation von Helm mittels der [Installationsanleitung](https://helm.sh/docs/intro/install/). 

![](https://github.com/avii3x/cnt/blob/05763e9998f387522b6e835e9d0124fb8b0d8d43/Vertiefung%20Komp%20H/HELM%20inst.JPG)


Verwendet wurde der HELM [Quickstart guide](https://helm.sh/docs/intro/quickstart/)

HELM Chart Repository:

Repository hinzufügen: 

`helm repo add bitnami https://charts.bitnami.com/bitnami`

Chart anschauen:

`helm search repo bitnami`


![](https://github.com/avii3x/cnt/blob/d8f163fb438923a01d13f1c56b915a6b8a347150/Vertiefung%20Komp%20H/HELM%20Bitnami.JPG)




