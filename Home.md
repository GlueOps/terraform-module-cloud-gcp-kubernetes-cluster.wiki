# Creating a GCP Project and Service Account

## GCP Project Creation

_For the following steps, use a cloudshell in the GCP organization where the cluster will be deployed <br />[Click here to launch a CloudShell](https://console.cloud.google.com/home/dashboard?cloudshell=true)_

0. **Protip** within your cloudshell, set the following variables to enable easier copypasta of the below commands.  The created service account will _only_ be used to deploy a kubernetes cluster.
```sh
p=<unique-project-id>
s=<service-account-name>
```

1. Create a **new** GCP Project and set configure cloud shell to new project context.
```bash
gcloud projects create $p
gcloud config set project $p
```
_Learn about the commands:_
- https://cloud.google.com/sdk/gcloud/reference/projects/create
- https://cloud.google.com/sdk/gcloud/reference/config/set
- https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy#projects

2. Set the billing account.
```bash
gcloud alpha billing projects link $p --billing-account=$(gcloud alpha billing accounts list --format=json | jq '.[]."name"'  | tr -d '"' | awk -F'/' '{ print $2}')
```
_Learn about the commands:_
- https://cloud.google.com/sdk/gcloud/reference/alpha/billing/projects/link
- https://cloud.google.com/sdk/gcloud/reference/alpha/billing/accounts/list

3. Enable the APIs required by the deployment: [`cloudresourcemanager.googleapis.com`, `compute.googleapis.com`].

```bash
gcloud services enable cloudresourcemanager.googleapis.com compute.googleapis.com
```
_Learn about the commands:_
- https://cloud.google.com/sdk/gcloud/reference/services/enable
- https://cloud.google.com/compute/docs/reference/rest/v1#service:-compute.googleapis.com
- https://cloud.google.com/resource-manager/reference/rest

## Service Account Creation

1. [Create a service account](https://console.cloud.google.com/iam-admin/serviceaccounts/create).

```bash
gcloud iam service-accounts create $s \
    --description="$s" \
    --display-name="$s"
```
_Learn about the commands:_
- https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/create

2. [Grant the service account the `Owner` role](https://console.cloud.google.com/iam-admin/iam).

```bash
gcloud projects add-iam-policy-binding $p \
    --member="serviceAccount:$s@$p.iam.gserviceaccount.com" \
    --role="roles/owner"
```
_Learn more about the commands:_
- https://cloud.google.com/sdk/gcloud/reference/projects/add-iam-policy-binding
- https://cloud.google.com/iam/docs/understanding-roles#basic

3. [Download the json key file](https://console.cloud.google.com/iam-admin/serviceaccounts/details/101612329871957262389/keys) and save the file as `creds.json` in the root directory of the new directory created for this deployment.

```bash
gcloud iam service-accounts keys create creds.json \
    --iam-account=$s@$p.iam.gserviceaccount.com
```
_Learn more about the commands:_
- https://cloud.google.com/sdk/gcloud/reference/iam/service-accounts/keys/create

## Service Quotas

#### CPU Increase

1. If you are in one of the dev accounts (ex. Rocks) you will likely need to request a quota increase before you get started. Currently e2-medium does not have sufficient resource to run the base stack. We recommend `c2-standard-4`. It's a little upsized but if you are using `spot` instances the cost will be negligble.

2. We recommend increasing the quota to at least 24 so you can provision 3 instances with 12 units and if you wanted to upgrade or do other things you would need double the capacity to provision the second node pool. You can do the increase here:
https://console.cloud.google.com/iam-admin/quotas (Make sure you select the correct project) and [here is a video to walk you through the quota increase process](https://user-images.githubusercontent.com/6570292/231063693-72b79fbe-9217-470b-8851-cc05ed2ca0d9.mp4)



## Deploy and Access the Kubernetes Cluster

Now that the GCP project and Service Account have been created within CloudShell, copy the `creds.json` file into the Tenant Repository provisioned as a prequisite in the [Admiral](https://github.com/GlueOps/admiral) setup.

1. If using terraform (most likely yes), set environment variable while in the directory with the `creds.json`:

    ```bash

    export GOOGLE_CREDENTIALS=$(pwd)/creds.json
    ```
_Learn more about the commands:_
- https://registry.terraform.io/providers/hashicorp/google-beta/latest/docs/guides/provider_reference#credentials


2. Deploy the Kubernetes cluster via Terraform.

3. Once the cluster is deployed, use the `creds.json` file that was created earlier and run:

```bash
gcloud auth activate-service-account --key-file=creds.json
```
_Learn more about the commands:_
- https://cloud.google.com/sdk/gcloud/reference/auth/activate-service-account

Create a kubeconfig with the following:

```bash
gcloud container clusters get-credentials gke --region us-central1-a --project <PROJECT_ID> # Remove the `-a` if you set zonal to `false`
```
_Learn more about the commands:_
- https://cloud.google.com/blog/products/containers-kubernetes/kubectl-auth-changes-in-gke
- https://cloud.google.com/sdk/gcloud/reference/container/clusters/get-credentials



