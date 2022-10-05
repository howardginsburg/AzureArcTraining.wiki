# Arc Day Prequisites

## Step 1: Run the server environment setup script.

1. https://github.com/howardginsburg/AzureArcTraining#1-deploy-resources

## Step 2: Prepare a Kubernetes (K3S) environment.

1.Make sure Azure CLI & extensions are installed on your machine [ az extension add --name connectedk8s].

2.Install [Helm 3](https://helm.sh/docs/intro/install/).

3.[Deploy](https://github.com/cloudk8swizard/csuazk8s/wiki/Lab-1-K3S-deployment-to-Azure) a Kubernetes cluster - [K3S - Recap Kubernetes Day, if not deployed,run existing Git Action workflow ].

4.Login to K3S cluster and download config file [Ex.quickstart-azure-custom.YAML]
