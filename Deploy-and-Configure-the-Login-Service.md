The following sections briefly describe the deployment options for the Login Service. In upcoming releases, it is expected to provide Helm Charts allowing easier deployment and configuration of a Login Service instance.

## Deployment using Kubernetes templates

Within this repository, it is possible to simply deploy a sample Login Service by following the steps indicated in its README.

```shell script
cd travis/
./setupCluster.sh
```

Alternatively, terraform-based deployments can be achieved by following the instructions in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca).

## Deployment using Helm Charts

### Pre-requisites

Installed Helm v2  ([Official installation guide](https://v2.helm.sh/docs/using_helm/))

Installed Minikube  (Can be achieved by following the instructions in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca))

### Installation

In order to deploy this repository with Helm Charts is needed to navigate to the ```/charts``` path within the repo.
Run the following command specifying the name of the release:

```sudo helm install --name myRelease ./login-service/```

