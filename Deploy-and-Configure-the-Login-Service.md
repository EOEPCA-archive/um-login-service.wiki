* ⏬ [Getting Started](Home)
* ▶️ [Deploy and Configure the Login Service (this page)](Deploy-And-Configure-the-Login-Service)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Client Registration](Client-Registration)
* ⏬ [External Identity Providers](External-IDPs)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Token Type Reference](Token-Type-Reference)

The following sections briefly describe the deployment options for the Login Service. In upcoming releases, it is expected to provide Helm Charts allowing easier deployment and configuration of a Login Service instance.

## Deployment using Kubernetes templates

Within this repository, it is possible to simply deploy a sample Login Service by following the steps indicated in its README.

```shell script
cd gh_actions/
./setupCluster.sh
```

Alternatively, terraform-based deployments can be achieved by following the instructions in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca).

## Deployment using Helm Charts

### Pre-requisites

Installed Helm v3  (Can be done with [helper script](https://github.com/EOEPCA/eoepca/blob/develop/bin/install-helm.sh), available in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca))

Installed Minikube  (Can be achieved by following the instructions in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca))

### Configuration

The global values used in the definition of the charts can be modified in the [values.yaml](https://github.com/EOEPCA/um-login-service/blob/develop/charts/login-service/values.yaml) of the parent chart

### Installation

In order to deploy this repository with Helm Charts is needed to navigate to the ```/charts``` path within the repo.
Run the following command specifying the name of the release:

```helm install --name myRelease ./login-service/```


> ⏭️ Next step: [Chart Configuration](Chart-Configuration)