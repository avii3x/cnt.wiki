# Init Container

Init-Container in Kubernetes haben spezielle Anwendungsfälle, die sich von regulären Containern unterscheiden. Der Hauptzweck eines Init-Containers ist es, sicherzustellen, dass bestimmte Vorbedingungen erfüllt sind, bevor der Hauptcontainer eines Pods gestartet wird.
Ein Pod kann mehrere Container haben, die Apps darin ausführen, aber er kann auch einen oder mehrere Init-Container haben, die ausgeführt werden, bevor die App-Container gestartet werden.

Init-Container sind genau wie normale Container, außer:
* Init-Container werden immer bis zur Fertigstellung ausgeführt. 
* Jeder Init-Container muss erfolgreich abgeschlossen sein, bevor der nächste startet.

Wenn der Init-Container eines Pods fehlschlägt, startet der kubelet diesen Init-Container wiederholt neu, bis er erfolgreich ist. Wenn jedoch der Pod eine `restartPolicy` von `Never` hat und ein Init-Container beim Start dieses Pods fehlschlägt, behandelt Kubernetes den gesamten Pod als fehlgeschlagen.