# Init Container

Init-Container in Kubernetes haben spezielle Anwendungsfälle, die sich von regulären Containern unterscheiden. Der Hauptzweck eines Init-Containers ist es, sicherzustellen, dass bestimmte Vorbedingungen erfüllt sind, bevor der Hauptcontainer eines Pods gestartet wird.
Ein Pod kann mehrere Container haben, die Apps darin ausführen, aber er kann auch einen oder mehrere Init-Container haben, die ausgeführt werden, bevor die App-Container gestartet werden.

Init-Container sind genau wie normale Container, außer:
* Init-Container werden immer bis zur Fertigstellung ausgeführt. 
* Jeder Init-Container muss erfolgreich abgeschlossen sein, bevor der nächste startet.

Wenn der Init-Container eines Pods fehlschlägt, startet der kubelet diesen Init-Container wiederholt neu, bis er erfolgreich ist. Wenn jedoch der Pod eine `restartPolicy` von `Never` hat und ein Init-Container beim Start dieses Pods fehlschlägt, behandelt Kubernetes den gesamten Pod als fehlgeschlagen.

## Handson von M.Ben

Pod mit zwei Container wird mittels yaml auf dem Dashboard hochgeladen: 

```
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
spec:
  containers:
  - name: myapp-container
    image: busybox:1.28
    command: ['sh', '-c', 'echo The app is running! && sleep 3600']
  initContainers:
  - name: init-myservice
    image: busybox:1.28
    command: ['sh', '-c', 'until nslookup myservice; do echo waiting for myservice; sleep 2; done;']
  - name: init-mydb
    image: busybox:1.28
    command: ['sh', '-c', 'until nslookup mydb; do echo waiting for mydb; sleep 2; done;']
```
mittels `kubectl get pods/myapp-pod` kann der Pod angezeigt werden
Man sieht das der Pod existiert aber 0/2 init und ebenfalls 0/1 ready. SPrich der Pod ist da aber nicht bereit.

![](https://github.com/avii3x/cnt/blob/81f4726cb2d17b15adc30dc27e0907da892fe7d0/Vertiefung%20Komp%20C/Init%20Container%20pod.JPG)

Nun kann der zweite Container hochgeladen werden. Dies geschieht wieder über das Dashboard. 

```
apiVersion: v1
kind: Service
metadata:
  name: myservice
spec:
  ports:
  - protocol: TCP
    port: 80
    targetPort: 9376
```
![](https://github.com/avii3x/cnt/blob/81f4726cb2d17b15adc30dc27e0907da892fe7d0/Vertiefung%20Komp%20C/Init%20container%20pod%202.JPG)

Und noch der letzte Container

```
apiVersion: v1
kind: Service
metadata:
  name: mydb
spec:
  ports:
  - protocol: TCP
    port: 80
    targetPort: 9377
```

![](https://github.com/avii3x/cnt/blob/81f4726cb2d17b15adc30dc27e0907da892fe7d0/Vertiefung%20Komp%20C/Init%20container%20pod%20%203.JPG)

Sobald der letzte Container aktiv ist, startet auch der pod. 

## 2. Hands On

Das zweite Hands on von Kubernetes verlief gleich ab wie das erste. Mittel yaml file wurde der Pod hochgeladen und aktiviert. 

Hier das script: 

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
Darin werden zwei container erstellet udn zwar `init-myservice` und `init-mydb`. sobald beide container gestartet sind, startet auch der Pod. 

Hier sind alle ersichtlich:

![](https://github.com/avii3x/cnt/blob/81f4726cb2d17b15adc30dc27e0907da892fe7d0/Vertiefung%20Komp%20C/Dashboard%20pods%202.0.JPG)


