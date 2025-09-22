# Kredivo Infrastructure Deployment Guide with Terraform

This document provides a complete guide for provisioning and managing the Kredivo infrastructure on Google Cloud Platform (GCP) using Terraform.

## Prerequisites

Before you begin, ensure your system has the following tools installed:

1.  **Terraform**: [Download and install the Terraform CLI](https://developer.hashicorp.com/terraform/downloads) from the official website. Ensure the `terraform` command is accessible from your terminal.
2.  **Google Cloud SDK**: [Install the `gcloud` CLI](https://cloud.google.com/sdk/docs/install) to authenticate with your GCP account.
3.  **Access to a GCP Project**: Make sure the account you are using has sufficient permissions (e.g., `Editor` or `Owner`) within the target GCP project.

---

## Initial Setup

These are the initial steps that must be completed before running `terraform apply` in any directory.

### 1. Clone the Repository

If you don't have the code locally, clone the repository first.

```bash
git clone <YOUR_REPOSITORY_URL>
cd <REPOSITORY_NAME>

```

### 2. Authenticate to GCP

Run the following command in your terminal to log in to your Google Cloud account. A browser window will open for the authentication process.

Bash

```
gcloud auth application-default login

```

This command stores your credentials in a default location that Terraform will automatically detect and use.

### 3. Prepare the Variables File

In each directory (`bigquery`, `cloudsql`, etc.), Terraform looks for a file named `terraform.tfvars` to populate required variables (like `project_id`, `region`, etc.).

**You must manually create a `terraform.tfvars` file in each directory you intend to apply.** Here is an example:

Terraform

```
// File: customer/kredivo/gce/terraform.tfvars

project_id = "your-kredivo-gcp-project-id"
region     = "asia-southeast2"
zone       = "asia-southeast2-a"
// add other variables required by the main.tf in this directory

```

**Important**: The `terraform.tfvars` file often contains sensitive information. Ensure this filename is added to your `.gitignore` file to prevent it from being committed to the repository.

----------

## Directory Structure

Each directory inside `customer/kredivo` represents a specific infrastructure component and is managed as a separate Terraform state.

-   `bigquery`: Manages BigQuery datasets and tables.
    
-   `cloudsql`: Manages Cloud SQL database instances.
    
-   `gce`: Manages Google Compute Engine virtual machine instances.
    
-   `gke`: Manages Google Kubernetes Engine clusters.
    
-   `loadbalancer`: Manages Global/Regional Load Balancer components.
    
-   `notification_channel`: **(MUST BE APPLIED FIRST)** Manages notification channels for alerting (e.g., email, Slack).
    
-   `vpn`: Manages Cloud VPN connections.
    
-   `modules`: Contains reusable Terraform modules called by the `main.tf` files in other directories.
    

----------

## Deployment Steps

The order of deployment is crucial to ensure that resource dependencies are met correctly.

### **Step 1: Apply Notification Channel (Mandatory First Step)**

Notification channels are often dependencies for other modules (e.g., for alerts in GKE or GCE). Therefore, this module **MUST** be applied first.

1.  **Change to the directory:**
    
    Bash
    
    ```
    cd customer/kredivo/notification_channel
    
    ```
    
2.  **Initialize Terraform:** This command downloads the necessary providers and modules.
    
    Bash
    
    ```
    terraform init
    
    ```
    
3.  **Plan the Changes:** Review what Terraform will create or modify.
    
    Bash
    
    ```
    terraform plan
    
    ```
    
4.  **Execute the Changes:** If the plan looks correct, apply it to create the resources.
    
    Bash
    
    ```
    terraform apply
    
    ```
    
    Type `yes` when prompted for confirmation.
    

### **Step 2: Apply Other Infrastructure Modules**

The reason why Notification Channel resource is important because the rest of the modules will require you to fill in a **notification_channel.id** that you acquire from applying Notification Channel module. There are two **notification_channel.id** that you need to fill. You already acquired the one for **Email Notification Channel**, if you don't have **Slack Notification Channel** you can create one from GCP Console or just fill it with your **Email Notification Channel ID**.

Once the `notification_channel` has been successfully created, you can copy the notification_channel id and proceed with the other modules. The order for the remaining modules is generally more flexible, but it is recommended to provision foundational components like networking (`vpn`) before compute services (`gce`, `gke`).

For each subsequent directory (`vpn`, `gce`, `gke`, `cloudsql`, etc.), repeat the same process as in Step 1:

1.  **Change to the directory**, for example, `vpn`:
    
    Bash
    
    ```
    cd ../vpn  # Move from notification_channel to vpn
    
    ```
    
2.  **Run `init`, `plan`, and `apply`:**
    
    Bash
    
    ```
    terraform init
    terraform plan
    terraform apply
    
    ```
    

Repeat this process for all other directories you wish to deploy:

-   `vpn`
    
-   `gce`
    
-   `gke`
    
-   `cloudsql`
    
-   `bigquery`
    
-   `loadbalancer`
    

----------

## Destroying Infrastructure

To remove the resources created by Terraform, navigate to the respective directory and run the `destroy` command.

**Warning**: This command will **permanently delete** all resources managed by Terraform in that directory. Proceed with caution or use ```-target``` property for one particular resource you want to destroy.

Bash

```
# Example of destroying GCE resources
cd customer/kredivo/gce
terraform destroy

```

It is recommended to perform the `destroy` operations in the reverse order of the `apply` operations.