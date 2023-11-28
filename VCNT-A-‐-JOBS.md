Jobs sind nützlich für grosse Berechnungen und batchorientierte Aufgaben.

Mit einem Job können Sie unabhängige, aber verwandte Arbeitsaufgaben parallel ausführen: E-Mails senden, Frames rendern, Dateien transcodieren, Datenbankschlüssel scannen usw. Jobs sind jedoch nicht für intensiv kommunizierende parallele Prozesse wie kontinuierliche Hintergrundprozesse ausgelegt.

1. Zunächst wurde eine [Kubernetes Umgebung erstellt](https://gitlab.com/ch-tbz-hf/Stud/cnt/-/blob/main/2_Unterrichtsressourcen/K/kubernetes.md)


2. folgender Code als .yaml Datei gespeichert 

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  selector:
    matchLabels:
      run: php-apache
  template:
    metadata:
      labels:
        run: php-apache
    spec:
      containers:
      - name: php-apache
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          limits:
            cpu: 500m
          requests:
            cpu: 200m
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
  labels:
    run: php-apache
spec:
  ports:
  - port: 80
  selector:
    run: php-apache

```


Im Dashboard kann oben rechts über das Plus ein YAML File hinzugefügt werden. 

![](https://github.com/avii3x/cnt/blob/38a9f4ba7893ae8d473421b3e8af05698576eb77/Vertiefung%20Komp%20A/Dashboard%20Kube.JPG)


Im Dashboard ist nun ersichtlich das ein Job gestartet wurde aber noch nicht abgeschlossen ist. 

![](https://github.com/avii3x/cnt/blob/1f9301c58de55daf30522ee2764bdca62e2e8107/Vertiefung%20Komp%20A/Komp%20A%20Jobs.JPG)

![](https://github.com/avii3x/cnt/blob/f6ea4cb7ab46f49b9bbf5c4c254f0af6b033159d/Vertiefung%20Komp%20A/Namen.JPG)

Ein weiteres Beispiel: 

```
apiVersion: batch/v1
kind: Job
metadata:
  name: example-job
spec:
  template:
    metadata:
      name: example
    spec:
      containers:
      - name: hello
        image: busybox
        command: ["sh", "-c", "echo Hallo Welt; sleep 30"]
      restartPolicy: Never
  backoffLimit: 4

```
 
Falls die Jobs nicht über das Dashboard geprüft werden wollen, kann mit `kubectl get jobs` die Information ebenfalls abgerufen werden.

![](https://github.com/avii3x/cnt/blob/3c85e38e9a378cd7552fa04199308c926769631c/Vertiefung%20Komp%20A/Example%20Job.JPG)


Ein Beispiel wo auf hundert gezählt wird:

![](https://github.com/avii3x/cnt/blob/f6ea4cb7ab46f49b9bbf5c4c254f0af6b033159d/Vertiefung%20Komp%20A/Komp%20A%20Job%20List.JPG)

Output sieht folgendermassen aus: 

![](https://github.com/avii3x/cnt/blob/f6ea4cb7ab46f49b9bbf5c4c254f0af6b033159d/Vertiefung%20Komp%20A/Komp%20A%20Z%C3%A4hler.JPG)

