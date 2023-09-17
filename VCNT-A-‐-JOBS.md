
1. Zunächst wurde eine [Kubernetes Umgebung erstellt](https://gitlab.com/ch-tbz-hf/Stud/cnt/-/blob/main/2_Unterrichtsressourcen/K/kubernetes.md)


2. folgender Code als .yaml Datei gespeichert 

```
apiVersion: batch/v1
kind: CronJob
metadata:
name: hello
spec:
schedule: "* * * * *"
jobTemplate:
    spec:
    template:
        spec:
        containers:
        - name: hello
            image: busybox:1.28
            imagePullPolicy: IfNotPresent
            command:
            - /bin/sh
            - -c
            - date; echo Hello from the Kubernetes cluster
        restartPolicy: OnFailure
```



3. Nun auf der Weboberfläche der zuvor erstellten Kubernetes unter "neue Ressourcen" die .yaml datei hochladen

( Bilder fehlen)

4. Danach per CLI der Kubernetes VM mittels folgenden Befehl starten:

```
kubectl apply -f https://k8s.io/examples/application/job/cronjob.yaml`

```

5. mittels folgenden Befehl sehen wir nun den gestarteten Job, beenden mit Ctrl+c:

```
kubectl get jobs --watch
```


![](https://github.com/avii3x/cnt/blob/a7ab678b8ba64d27c008ae8a257325c43a208574/Vertiefung%20Komp%20A/Komp%20A%20CLI.JPG)


![](https://github.com/avii3x/cnt/blob/a7ab678b8ba64d27c008ae8a257325c43a208574/Vertiefung%20Komp%20A/Komp%20A%20Job%20List.JPG)


![](https://github.com/avii3x/cnt/blob/a7ab678b8ba64d27c008ae8a257325c43a208574/Vertiefung%20Komp%20A/Komp%20A%20Jobs.JPG)

![](https://github.com/avii3x/cnt/blob/a7ab678b8ba64d27c008ae8a257325c43a208574/Vertiefung%20Komp%20A/Komp%20A%20Z%C3%A4hler.JPG)


6. Am schluss räumen wir noch auf und löschen den Job

```
kubectl delete -f https://k8s.io/examples/application/job/cronjob.yaml
```