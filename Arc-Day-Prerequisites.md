# Arc Day Prequisites

## Step 1: Run the server environment setup script.

1. https://github.com/howardginsburg/AzureArcTraining#1-deploy-resources

## Step 2: Prepare a Kubernetes (K3S) environment.

1. Ensure Docker for Desktop is installed on your machine. [ Windows or Linux Machines - Recap:Docker Day ].
2. Enable Kubernetes cluster Docker for Desktop [kubeconfig created and pointing to a cluster].
3. Make sure Azure CLI & extensions are installed on your machine [ az extension add --name connectedk8s].
4. Login to Azure & set your subscription( az login, az account set -s 'your subscription').
5. Install [Helm 3](https://helm.sh/docs/intro/install/).
6. [Deploy](https://github.com/cloudk8swizard/csuazk8s/wiki/Lab-1-K3S-deployment-to-Azure) a Kubernetes cluster if needed - [K3S  - Recap Kubernetes Day, if not deployed,run existing Git Action workflow ].
7. Login to K3S cluster and download config file [Ex.quickstart-azure-custom.YAML]
8. Make sure local kubectl [client] points to your K3S cluster.

    - Either move and rename the file downloaded[quickstart-azure-custom.YAML]to be your default kubeconfig context [home/.kube/config.file]
    - or point kubectl to use the downloaded context.[Refer kubernetes day Lab 1 steps](https://jamesdefabia.github.io/docs/user-guide/sharing-clusters/).
    - Now you should be able to execute any kubectl command at this point [Ex.kubectl config get-contexts]

