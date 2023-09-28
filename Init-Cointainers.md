# Init Cointainers

In Kubernetes ist ein Init-Container ein spezieller Typ von Container, der vollständig ausgeführt wird, bevor irgendwelche App-Container in einem Pod starten. Der Hauptzweck von Init-Containern ist es, die richtige Umgebung für die App-Container einzurichten. Sie bieten einen Mechanismus, um den Start von Anwendungs-Containern zu blockieren oder zu verzögern, bis bestimmte Bedingungen erfüllt sind.

Init-Container sind genau wie normale Container, mit folgenden Ausnahmen:

* Init-Container werden immer bis zur Fertigstellung ausgeführt.
* Jeder Init-Container muss erfolgreich abgeschlossen sein, bevor der nächste sta


```
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app.kubernetes.io/name: MyApp
spec:
  containers:
  - name: myapp-container
    image: busybox:1.28
    command: ['sh', '-c', 'echo The app is running! && sleep 3600']
  initContainers:
  - name: init-myservice
    image: busybox:1.28
    command: ['sh', '-c', "until nslookup myservice.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for myservice; sleep 2; done"]
  - name: init-mydb
    image: busybox:1.28
    command: ['sh', '-c', "until nslookup mydb.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for mydb; sleep 2; done"]
```