Ein Kubernetes Pod Autoscaler ist ein Mechanismus in Kubernetes, der automatisch die Anzahl und Größe der Pods in einem Kubernetes-Cluster anpasst, um die Effizienz und Verfügbarkeit von Anwendungen zu gewährleisten Durch den Einsatz eines Autoscalers können Anwendungen dynamisch auf Veränderungen in der Last reagieren. Das bedeutet, dass bei steigender Nachfrage mehr Ressourcen (in Form von zusätzlichen oder größeren Pods) bereitgestellt werden, und bei sinkender Nachfrage werden diese Ressourcen wieder reduziert, um Effizienz und Kostenersparnis zu maximieren. Der Autoscaler hilft dabei, einen optimalen Betriebszustand zu gewährleisten, indem er sicherstellt, dass weder zu viele noch zu wenige Ressourcen für die laufenden Anwendungen verwendet werden.

Als Beispiel verwenden wir folgenden Code

```
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    shell: /bin/bash
    lock_passwd: false
    plain_text_passwd: 'password'        
# login ssh and console with password
ssh_pwauth: true
disable_root: false    
packages:
  - unzip
runcmd:
  - sudo snap install microk8s --classic
  - sudo usermod -a -G microk8s ubuntu
  - sudo microk8s enable dns ingress
  - sudo mkdir -p /home/ubuntu/.kube
  - sudo microk8s config >/home/ubuntu/.kube/config
  - sudo chown -f -R ubuntu /home/ubuntu/.kube
  - sudo snap install kubectl --classic   
  - sudo microk8s kubectl apply -f https://raw.githubusercontent.com/mc-b/duk/master/addons/dashboard-skip-login-no-ingress.yaml
  - su - ubuntu -c "git clone https://gitlab.com/ch-tbz-hf/Stud/cnt.git"
  - sudo mkdir /data
  - sudo chown ubuntu:ubuntu /data
  - su - ubuntu -c "cp -rp cnt/2_Unterrichtsressourcen/K/jupyter /data"
  - sudo microk8s kubectl apply -f https://raw.githubusercontent.com/mc-b/lernkube/master/data/DataVolume.yaml
  - sudo microk8s kubectl apply -f https://raw.githubusercontent.com/mc-b/duk/master/jupyter/jupyter-base-microk8s.yaml         

```

Nach erfolgreichem installieren können wir miitels `kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10` den Autoscaler deployen. 

Mit `kubectl get hpa` können wir prüfen ob das auch geklappt hat. 

![](https://github.com/avii3x/cnt/blob/1f9301c58de55daf30522ee2764bdca62e2e8107/Vertiefung%20Komp%20D/Pods%20CLI.JPG)


Nun erhöhen wir die Last. 

`kubectl run -i --tty load-generator --rm --image=busybox:1.28 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"`

![](https://github.com/avii3x/cnt/blob/1f9301c58de55daf30522ee2764bdca62e2e8107/Vertiefung%20Komp%20D/Load%20Generator.JPG)

Leider hat sich in diesem Beispiel die Last nicht verändert. Genauso sollte beim ersten Bild auch nicht unknown bei Target stehen sondern 0%.