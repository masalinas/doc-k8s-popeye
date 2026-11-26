# Description
DoC k8s Kubernetes Live Cluster Linter

## Steps

- **STEP02**: install popeye

```shell
$ curl -sL https://github.com/derailed/popeye/releases/download/v0.22.1/popeye_linux_amd64.tar.gz | tar -xz popeye_linux_amd64.tar.gz
$ sudo mv popeye /usr/local/bin/
```

- **STEP02**: Execute popeye

popeye will use the current context configured in your default .kube/config to connect to a kubernetes cluster
```shell
$ popeye -A -s cm
```

This analysis come from my local training kubernetes cluster. For more details go to [training-kubernetes-admin](https://github.com/masalinas/training-kubernetes-admin)

![Popeye CLI](images/popeye.png)

Explicación del resultado

# Resumen de auditoría Popeye (Kubernetes)

* **Fecha del escaneo:** `2026-11-26T15:00:00+01:00`
* **Puntuación global:** **A (100)**
* **Resultado:** 0 errores, 0 advertencias, 5 avisos informativos

## 1. Estado general (`GENERAL`)
* **Connectivity (✅):** Conexión correcta con la API del clúster.
* **MetricServer (💥):** No se detecta `metrics-server` en el clúster (o no responde). No penaliza esta puntuación, pero impide a Popeye auditar el consumo real de CPU/memoria de nodos y Pods (y deshabilita `kubectl top`).

## 2. ConfigMaps (`17` escaneados — `100%`)
* **12 correctos (✅):** Certificados raíz (`kube-root-ca.crt`) y configuraciones activas (`coredns`, `kube-proxy`, `kube-flannel-cfg`, `local-path-config` y `cluster-info`).
* **5 avisos informativos (`[POP-400]` — 🔊):** Popeye indica que no encuentra Pods referenciando los siguientes ConfigMaps:
  * `kube-system/extension-apiserver-authentication`
  * `kube-system/kube-apiserver-legacy-service-account-token-tracking`
  * `kube-system/kubeadm-config`
  * `kube-system/kubelet-config`
  * `kubernetes-dashboard/kubernetes-dashboard-settings`

> **Nota sobre `POP-400`:** Son falsos positivos habituales en clústeres `kubeadm` con Kubernetes Dashboard. Estos ConfigMaps los consumen directamente los componentes del plano de control y el Dashboard vía API (no mediante volúmenes ni variables de entorno en Pods), por lo que **no deben eliminarse**.

## 3. Conclusión y siguientes pasos
* No se requieren acciones correctivas sobre los ConfigMaps.
* **Recomendación:** Instalar **Metrics Server** para habilitar métricas de rendimiento y auditorías completas de recursos en Popeye.
* *Nota:* En esta salida únicamente se han evaluado recursos de tipo `ConfigMap`.
```[cite: 1]


## Links

- [Popeye Portal](https://popeyecli.io/)


