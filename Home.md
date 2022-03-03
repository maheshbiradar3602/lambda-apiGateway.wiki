# Prerequisites# 
AWS and az CLI's should be configured with desired Project Account/Subscription.

# Procedure# 
**SUMMARY**    
First Four steps in the below explaination creates all the AWS services.    
step Five is used to create API gateway and Lambda Service which is used to import data from Azure Storage.   
step Six and Seven is to create Azure services.   

* **First step**  of the Project is to Launch AWS Grafana Service.   
  Step 1 : Navigate to [GrafanaService](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard/GrafanaService) folder of [Grafana-billing-dashboard](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard) folder from the [multicloud_tooling repo](https://github.com/crederauk/multicloud_tooling)

  Step 2 : Things to take care:
> > > > > > > 1.All the variables, like workspace name and Iam role are configurable through [terraform.tfvars](https://github.com/crederauk/multicloud_tooling/blob/main/Grafana-billing-dashboard/GrafanaService/terraform.tfvars) file.   
> > > > > > > 2. Note that,User access is currently configured manually. Please refer https://github.com/crederauk/multicloud_tooling/wiki/Adding-Users-Access-to-Grafana-Workspace

      Step 3 : Terraform init, plan and apply should launch Grafana Service.

* **Second Step** is to Create 3 S3 buckets - 1st bucket to export AWS cost and usage report, 2nd Bucket to import Azure Billing data and 3rd Bucket to store Athena query results. Steps to follow:

  Step 1 : Navigate to [s3-Bucket folder](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard/s3-bucket)

  Step 2 : Things to take care:
> > > > > > > 1.All the variable like S3 bucket names are configurable through terraform.tfvars file. 
 
      Step 3 : Terraform init, plan and apply should launch 3 Buckets with desired policies.

* **Third step** is to schedule export of AWS cost and usage report to one of the buckets created in step 2. Procedure follows:
  
  Step 1  : Navigate to [billingReport](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard/billingReport) folder
  
  Step 2  : Things to take care:
> > > > > > > 1.Provide billingreport name and other configurable variables in terraform.tfvars file. 

> > > > > > > 2.Ensure S3 bucket name and region is correctly provided from the output of Step 2.

> > > > > > > 3.Additional artefacts' parameter is provided as Athena. This generates CFT which will be further used.

         Step 3  : Terraform init,plan and apply should schedule report delivery to s3 Bucket.

* **Fourth step** is to launch Athena service using cloudformation template created in step 3.

  Step 1 : Navigate to [Athena-cft](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard/Athena-cft) folder.
  
  Step 2 : Things to take care:
> > > > > > > 1. Provide athena service name and other configurable variable in terraform.tfvars file.
> > > > > > > 2. template url provided in the terraform.tfvars is the object url generated in the s3 bucket on the first report scheduled delivery.

       Step 3 :  Terraform init, plan and apply should launch s3 service to perform analytics on s3 bucket.

* **Fifth step** is to launch Lambda Function and API Gateway 
  
  Step 1  : Navigate to [tf-lambda](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard/tf-lambda) 

  Step 2  : Things to take care:
> > > > > > > 1. Provide lambda function and API Gateway name and other configurable variables in terraform.tfvars file.
> > > > > > > 2. Lambda function timeout is changed to 120 seconds

       Step 3: Terraform init, plan and apply should create lambda function and API Gateway required to import azure billing data.

* **Sixth step** is to schedule Azure billing export to Storage account.
  
  Step 1  : Navigate to [Azure-BillingExport](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard/Azure-BillingExport)
 
  Step 2  : Things to take care:
> > > > > > > 1.
> > > > > > > 2.

       Step 3: Terraform init, plan and apply should export Azure billing data to storage account.

* **Seventh step** is launch runbook to move data from Azure storage to AWS s3 bucket via Apigateway/Lambda.
  
  Step 1:  Navigate to [Azure-RunBook](https://github.com/crederauk/multicloud_tooling/tree/main/Grafana-billing-dashboard/Azure-RunBook) folder.

  Step 2: Things to take care:
> > > > > > > 1. API Gateway invoke URL should be provided from from the output of Fifth step
> > > > > > > 2.

        Step 3: Terraform init, plan and apply should export Azure billing data to storage account







