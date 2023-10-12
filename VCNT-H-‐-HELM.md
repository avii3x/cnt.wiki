# HELM

Helm ist ein Paketmanager für Kubernetes. Ähnlich wie apt für Debian-basierte Systeme oder yum für RPM-basierte Systeme können mit Helm Anwendungen (als "Charts" bezeichnet) in Kubernetes bereitgestellt, verwaltet und paketiert werden.

Charts: Ein Helm-Paket wird als "Chart" bezeichnet. Ein Chart ist eine Sammlung von vorgefertigten Kubernetes Ressourcen. Es kann Services, Deployments, ConfigMaps und viele andere Kubernetes-Objekte enthalten. Charts sind in einer bestimmten Verzeichnisstruktur organisiert, die den Aufbau und die Konfiguration der Anwendung definiert.

Repositories: Dies sind Orte, an denen Charts gespeichert und freigegeben werden können. Sie können als Analogie zu Paket-Repositories für Linux-Distributionen betrachtet werden.

Templating:
Helm verwendet die Go-Template-Sprache für das Templating. Dies ermöglicht die dynamische Generierung von Kubernetes-Ressourcen-Dateien basierend auf den in values.yaml angegebenen Werten.

Installation von Helm mittels der [Installationsanleitung](https://helm.sh/docs/intro/install/). 

![](https://github.com/avii3x/cnt/blob/c680cf0e9b1fa4e7e7842ccf48dbf87bcf247242/Vertiefung%20Komp%20H/HELM%20inst.JPG)


## Chart Repository

Verwendet wurde der HELM [Quickstart guide](https://helm.sh/docs/intro/quickstart/).
Auf [Artifacthub](https://artifacthub.io/packages/search?kind=0) ist ersichtlich was für repos alles verfügbar sind.

HELM Chart Repository:

Chart Repository hinzufügen: 

`helm repo add bitnami https://charts.bitnami.com/bitnami`

Chart anschauen:

`helm search repo bitnami`


![](https://github.com/avii3x/cnt/blob/c680cf0e9b1fa4e7e7842ccf48dbf87bcf247242/Vertiefung%20Komp%20H/HELM%20Bitnami.JPG)


Chart installieren:

`helm install bitnami/mysql --generate-name`

![](https://github.com/avii3x/cnt/blob/402de071f358a1a384ab8ec7c1c859dfce1014e0/Vertiefung%20Komp%20H/HELM%20SQL.JPG)

Mit `helm list` können charts die deployed wurden angeschaut werden. Ersichtlich ist, dass diese SQL Beispiel seit kurzem aktiv ist. 

![](https://github.com/avii3x/cnt/blob/402de071f358a1a384ab8ec7c1c859dfce1014e0/Vertiefung%20Komp%20H/HELM%20List.JPG)

Mit `helm uninstall "name"` kann ein release wieder gelöscht werden. Falls die History nicht gelöscht werden soll, kann mit dem Flag `--keep-history` deklariert werden. In unserem fall wäre das: 

`helm uninstall mysql-1697132979`

![](https://github.com/avii3x/cnt/blob/f054860b7c53b3b6813732d96d1fd36c3c63396c/Vertiefung%20Komp%20H/HELM%20l%C3%B6schen.JPG)

Zur Veranschaulichung

Wenn ohne `keep-history` gelöscht wird, findet HELM nachher nichts mehr. Wenn mit `helm status "name"` gepürft wird ob er existiert, kommt die meldung "release not found"

![](https://github.com/avii3x/cnt/blob/e94ee79d68a6e10c6e198e37cb867a7f2addd246/Vertiefung%20Komp%20H/HELM%20not%20found.JPG)

Wenn `keep-history` hinzugefügt wird, kommt beim selben Befehl folgedne Meldung: "Uninstalled". Man weiss aber, dass er mal installiert war.

![](https://github.com/avii3x/cnt/blob/e94ee79d68a6e10c6e198e37cb867a7f2addd246/Vertiefung%20Komp%20H/HELM%20History.JPG)

Es wäre sogar möglich einen bereits gelöschten release so wieder zu installieren. 

## Chart Beispiel

Mit `helm create mychart`wird ein chart namen mychart erstellt.

![](https://github.com/avii3x/cnt/blob/269ac02e3639926827e68b8e8d9b458f4a55170f/Vertiefung%20Komp%20H/HELM%20create%20chart.JPG)

Diese neu erstellt haben wir dann kurz überprüft um zu sehen was da drinn ist. 

![](https://github.com/avii3x/cnt/blob/774a427c8d6f1f7be5f7332876bfbc05c5cc45cc/Vertiefung%20Komp%20H/HELM%20Chart.JPG)

Dieser Inhalt kann mit gelöscht werden, damit wir diesen chart selber mit eigenen beispielen befüllen können. 

`rm -rf mychart/templates/*`

![](https://github.com/avii3x/cnt/blob/a0ef910b02843198ba2b1bab6a8c16f21b50b551/Vertiefung%20Komp%20H/HELM%20remove%20chart.JPG)



