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

![Popeye CLI](images/popeye.png)


## Links

- [Popeye Portal](https://popeyecli.io/)


