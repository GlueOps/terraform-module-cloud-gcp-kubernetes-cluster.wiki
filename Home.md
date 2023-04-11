## FAQ 

### Creating a GCP Project

The project walkthrough relies upon `CloudShell`, but can also be completed in the console UI.

1. Create a **new** GCP Project and set configure cloud shell to new project context.
```bash
gcloud projects create <unique-project-id>
gcloud config set project <unique-project-id>
```

```bash
gcloud alpha billing projects link <unique-project-id> --billing-account=$(gcloud alpha billing accounts list --format=json | jq '.[]."name"'  | tr -d '"' | awk -F'/' '{ print $2}')
```

3. Enable the APIs required by the deployment: [`cloudresourcemanager.googleapis.com`, `compute.googleapis.com`].

```bash
gcloud services enable cloudresourcemanager.googleapis.com compute.googleapis.com
```


### Service Account

1. [Create a service account](https://console.cloud.google.com/iam-admin/serviceaccounts/create).

```bash
gcloud iam service-accounts create <service-account-name> \
    --description="<service-account-description>" \
    --display-name="<service-account-display-name>"
```

2. [Grant the service account the `Owner` role](https://console.cloud.google.com/iam-admin/iam).

```bash
gcloud projects add-iam-policy-binding <unique-project-id> \
    --member="serviceAccount:<service-account-name>@<unique-project-id>.iam.gserviceaccount.com" \
    --role="roles/owner"
```

3. [Download the json key file](https://console.cloud.google.com/iam-admin/serviceaccounts/details/101612329871957262389/keys) and save the file as `creds.json` in the root directoy of the new directory created for this deployment.

```bash
gcloud iam service-accounts keys create creds.json \
    --iam-account=<service-account-name>@<unique-project-id>.iam.gserviceaccount.com
```

4. If using terraform (most likely yes), set environment variable while in the directory with the `creds.json`:

    ```bash

    export GOOGLE_CREDENTIALS=$(pwd)/creds.json
    ```