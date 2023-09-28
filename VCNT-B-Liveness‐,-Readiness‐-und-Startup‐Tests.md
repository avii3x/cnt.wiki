Kubernetes "Liveness-Probes" (auf Deutsch etwa: "Lebendigkeits-Prüfungen") sind Mechanismen, um festzustellen, ob eine laufende Anwendung in einem Container weiterhin funktioniert. Wenn die Liveness-Probe für einen Container feststellt, dass die Anwendung nicht mehr reagiert oder nicht mehr korrekt arbeitet, wird Kubernetes diesen Container automatisch neu starten.

Dies ist nützlich, um Anwendungen wiederherzustellen, die in einen fehlerhaften Zustand geraten sind, sich aufgehängt haben oder aus irgendeinem anderen Grund nicht mehr korrekt reagieren.

Es gibt verschiedene Arten von Liveness-Proben:

HTTP-Get-Probe: Diese Probe führt einen HTTP GET-Aufruf an die angegebene Adresse und den Port des Containers durch. Der Container gilt als lebendig, wenn der Aufruf einen Statuscode zwischen 200 und 399 zurückgibt.

TCP-Socket-Probe: Hierbei wird versucht, eine TCP-Verbindung zum angegebenen Port des Containers herzustellen. Ist das erfolgreich, gilt der Container als lebendig.

Exec-Probe: Bei dieser Probe wird ein angegebener Befehl im Container ausgeführt. Der Container gilt als lebendig, wenn der Befehl den Exit-Code 0 zurückgibt.

1. `apiVersion: v1
1. kind: Pod
1. metadata:
1.   labels:
1.     test: liveness
1.   name: liveness-exec
1. spec:
1.   containers:
1.   - name: liveness
1.     image: registry.k8s.io/busybox
1.     args:
1.     - /bin/sh
1.     - -c
1.     - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
1.     livenessProbe:
1.       exec:
1.         command:
1.         - cat
1.         - /tmp/healthy
1.       initialDelaySeconds: 5
1.       periodSeconds: 5
1. `
