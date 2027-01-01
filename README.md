# Deploying an Azure Container App with Azure CLI

## Objective

Deploy a serverless container application with Azure Container Apps using Azure CLI, configure external HTTPS ingress, and validate the running application in East US.

## Resources Created

- Container App `containerdemo-app`, 0.5 CPU cores and 1 GiB memory, single revision mode, scaling up to 10 replicas
- Container Apps Environment `my-containerdemo-apps` on the Consumption workload profile
- Log Analytics workspace for container logs and metrics
- External HTTPS ingress on target port 80
- Application URL `https://containerdemo-app.proudsand-a0c38744.eastus.azurecontainerapps.io`

## Implementation

### 1. Install the Container Apps extension

Added and upgraded the Azure CLI `containerapp` extension with preview features enabled.

![Install containerapp extension](images/01-install-containerapp-extension.png)

### 2. Deploy the container app

Ran `az containerapp up` to deploy `containerdemo-app` in the `my-containerdemo-apps` environment using the quickstart image `mcr.microsoft.com/k8se/quickstart:latest`, with external ingress on target port 80. The command created the Log Analytics workspace and returned the application FQDN.

![Create container app](images/02-create-container-app.png)

### 3. Review the deployed resources

Reviewed the resource group to confirm the Container App, Container Apps Environment, and Log Analytics workspace were created in East US.

![Resource group resources](images/03-resource-group-resources.png)

## Validation

Opened the application URL in a browser. The Azure Container Apps Hello World page loaded over HTTPS, confirming the container app was running and accepting external traffic.

![Validate container app](images/04-validate-container-app.png)

## Key Learnings

- Installing and upgrading Azure CLI extensions
- Deploying a container app with `az containerapp up`
- Container Apps managed environments and the Consumption workload profile
- External ingress and target port configuration
- Log Analytics integration for container logs
