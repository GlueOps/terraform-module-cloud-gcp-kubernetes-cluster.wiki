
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