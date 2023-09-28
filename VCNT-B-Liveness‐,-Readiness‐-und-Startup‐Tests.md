# Liveness‐, Readiness‐ und Startup‐Tests

## Liveness Test

Kubernetes "Liveness-Probes" (auf Deutsch etwa: "Lebendigkeits-Prüfungen") sind Mechanismen, um festzustellen, ob eine laufende Anwendung in einem Container weiterhin funktioniert. Wenn die Liveness-Probe für einen Container feststellt, dass die Anwendung nicht mehr reagiert oder nicht mehr korrekt arbeitet, wird Kubernetes diesen Container automatisch neu starten.

Dies ist nützlich, um Anwendungen wiederherzustellen, die in einen fehlerhaften Zustand geraten sind, sich aufgehängt haben oder aus irgendeinem anderen Grund nicht mehr korrekt reagieren.

Es gibt verschiedene Arten von Liveness-Proben:

HTTP-Get-Probe: Diese Probe führt einen HTTP GET-Aufruf an die angegebene Adresse und den Port des Containers durch. Der Container gilt als lebendig, wenn der Aufruf einen Statuscode zwischen 200 und 400 zurückgibt.

TCP-Socket-Probe: Hierbei wird versucht, eine TCP-Verbindung zum angegebenen Port des Containers herzustellen. Ist das erfolgreich, gilt der Container als lebendig.

Exec-Probe: Bei dieser Probe wird ein angegebener Befehl im Container ausgeführt. Der Container gilt als lebendig, wenn der Befehl den Exit-Code 0 zurückgibt.

Als Voraussetzung muss folgendes bereit sein: 
* minikube 
* kubectl
* Kubernetes cluster

```
apiVersion: v1
kind: Pod
metadata:
  labels:
    test: liveness
  name: liveness-exec
spec:
  containers:
  - name: liveness
    image: registry.k8s.io/busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5


```


## Readiness Test

Ein Readiness Test überprüft, ob ein Pod bereit ist, abfragen zu erhalten. Während die Liveness-Prüfung (Liveness Probe) überwacht, ob der Container noch läuft, stellt die Readiness-Prüfung sicher, dass der Container nicht nur läuft, sondern auch funktioniert, d.h. er kann seinen beabsichtigten Zweck erfüllen. Wenn ein Container nicht den Readiness-Test besteht, wird er von den Service-Load-Balancern nicht berücksichtigt und erhält keine eingehenden Anfragen, bis er wieder als "bereit" gemeldet wird.

Beispiel:

```
apiVersion: v1
kind: Pod
metadata:
  labels:
    test: liveness
  name: liveness-exec
spec:
  containers:
  - name: liveness
    image: registry.k8s.io/busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5


```
* Der Container erstellt beim Start eine Datei `/tmp/ready`.
* Die Readiness-Probe führt den Befehl `cat /tmp/read`y aus.
* Wenn der Befehl erfolgreich (Rückgabewert 0) ausgeführt wird, wird der Container als bereit gemeldet.
* Die `initialDelaySeconds` gibt an, dass das kubelet 5 Sekunden warten soll, bevor es die erste Probe durchführt.
* `periodSeconds` gibt an, dass das kubelet alle 5 Sekunden eine Prüfung durchführen sollte.



## Startup Test

Die "Startup Probe" überprüft, ob eine Anwendung innerhalb ihres Pods erfolgreich gestartet wurde. Wenn die Startup-Probe erfolgreich ist, werden alle anderen Probes (Liveness und Readiness) aktiviert. Wenn die Startup-Probe jedoch fehlschlägt, wird der Container von Kubernetes neu gestartet.

Startup Test wird verwendet mit Pods mit langer Startzeit verwendet.

```
apiVersion: v1
kind: Pod
metadata:
  name: startup-sample
spec:
  containers:
  - name: startup-container
    image: k8s.gcr.io/busybox
    args:
    - /bin/sh
    - -c
    - sleep 60; touch /tmp/started
    startupProbe:
      exec:
        command:
        - test
        - -e
        - /tmp/started
      initialDelaySeconds: 5
      periodSeconds: 5
```

* Der Container wartet 60 Sekunden und erstellt dann eine Datei `/tmp/started`.
* Die Startup-Probe überprüft die Existenz dieser Datei mit dem Befehl `test -e /tmp/started`.
* Wenn die Datei existiert (der Befehl gibt den Wert 0 zurück), wird die Startup-Probe als erfolgreich betrachtet.
* Die `initialDelaySeconds` gibt an, dass das kubelet 5 Sekunden warten soll, bevor es die erste Probe durchführt.
* `periodSeconds` gibt an, dass das kubelet alle 5 Sekunden eine Prüfung durchführen sollte.
