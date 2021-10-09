# AKS (Azure Kubernetes Service)

## Introduction to AKS

Azure Kubernetes Service (AKS) is a managed container orchestration service based on the open-source Kubernetes system, which is available on the Microsoft Azure public cloud. AKS is designed for organizations that want to build scalable applications with Docker and Kubernetes while using the Azure architecture. AKS helps manage much of the overhead involved, reducing the complexity of deployment and management tasks.

## Set up Cluster using Kubenet Networking

By default, AKS Cluster uses kubnet, and an Azure virtual network and subnet are created for you. With kubenet, nodes get an IP address from the Azure virtual network subnet. Pods receive an IP address from a logically different address space to the Azure virtual network subnet of the nodes. 

**NOTE**: To set up a cluster using Azure CLI, you need Azure CLI version 2.0.65 or later installed and configured. To install you can follow the link:
```
https://docs.microsoft.com/en-us/cli/azure/install-azure-cli
```

Steps to be followed to create a cluster using Kubenet Networking are as follows:

**Step 1**: To get started with using kubenet and your own virtual network subnet, first create a resource group with the command
```
az group create --name kubenetaks --location eastus
```

**Step 2**: If you don't have an existing virtual network and subnet to use, create these network resources
```
az network vnet create \
    --resource-group kubenetaks \
    --name myAKSVnet \
    --address-prefixes 192.168.0.0/16 \
    --subnet-name myAKSSubnet \
    --subnet-prefix 192.168.1.0/24
```

**Step 3**: To allow an AKS cluster to interact with other Azure resources, an Azure Active Directory service principal is used. The service principal needs to have permissions to manage the virtual network and subnet that the AKS nodes use. To create a service principal:
```
az ad sp create-for-rbac --skip-assignment
```
The output for the above includes the credentials that you must protect. But those values are used in additional steps to assign a role to the service principal and then create the AKS cluster. To assign the correct delegations we use command:
```
VNET_ID=$(az network vnet show --resource-group kubenetaks --name myAKSVnet --query id -o tsv)
SUBNET_ID=$(az network vnet subnet show --resource-group kubenetaks --vnet-name myAKSVnet --name myAKSSubnet --query id -o tsv)
```

Now assign the service principal for your AKS cluster Network Contributor permissions on the virtual network using the following command where you provide the appID which will be shown in the first command of this step.
```
az role assignment create --assignee <appId> --scope $VNET_ID --role "Network Contributor"
```

**Step 4**: Till now you have created a virtual network and subnet, and created and assigned permissions for a service principal to use those network resources. Now create an AKS cluster in your virtual network and subnet:
```
az aks create \
    --resource-group kubenetaks \
    --name myAKSCluster \
    --node-count 3 \
    --network-plugin kubenet \
    --service-cidr 10.0.0.0/16 \
    --dns-service-ip 10.0.0.10 \
    --pod-cidr 10.244.0.0/16 \
    --docker-bridge-address 172.17.0.1/16 \
    --vnet-subnet-id $SUBNET_ID \
    --service-principal <appId> \
    --client-secret <password>
```
(NOTE: appId and password are to be used from the output of the command ran at first of step 3)



