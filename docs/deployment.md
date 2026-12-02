# Deployment guide

This repository uses Terraform to provision AWS resources and GitHub Actions to
deploy Lambda code updates. The Lambda deployment workflow updates existing
functions; it does not create the S3 bucket or Lambda functions.

## AWS and GitHub prerequisites

- AWS CLI credentials with permission to manage the Terraform resources and
  upload the initial Lambda artifacts.
- Terraform initialized in `terraform/`.
- A local `terraform/terraform.tfvars` file with the required values:
  - `artifact_bucket`: the artifact bucket name. The current workflow and
    `deploy.sh` expect `todo-lambda-artifacts-bucket`.
  - `lambda_s3_keys`: a map from each Lambda name to its initial S3 object key.
- For GitHub Actions, an AWS IAM role named `github-actions-role` configured
  for GitHub OIDC, with permissions to write to the artifact bucket and update
  Lambda code, publish versions, and update aliases. Configure the repository
  secret `AWS_ACC_ID` with the AWS account ID. The workflow uses region
  `ap-south-1`.

Keep `terraform.tfvars` and AWS credentials private; do not commit them.

## First deployment

Terraform's Lambda resources refer to ZIP files already in S3, so bootstrap the
bucket and artifacts before creating the functions.

1. Commit the Lambda code you intend to deploy. `deploy.sh` uses the current
   Git commit's short SHA as the artifact filename.
2. From the repository root, build all four Lambda packages:

   ```bash
   ./build.sh
   ```

   This creates `build/<lambda-name>.zip` files. Each ZIP contains the
   function code and its Python dependencies.
3. Set `lambda_s3_keys` in `terraform/terraform.tfvars` to the keys that
   `deploy.sh` will upload. For example, replace `<short-sha>` below with the
   output of `git rev-parse --short HEAD`:

   ```hcl
   artifact_bucket = "todo-lambda-artifacts-bucket"

   lambda_s3_keys = {
     "create-todo-lambda"    = "create-todo-lambda/<short-sha>.zip"
     "get-todo-lambda"       = "get-todo-lambda/<short-sha>.zip"
     "get-todo-by-id-lambda" = "get-todo-by-id-lambda/<short-sha>.zip"
     "delete-todo-lambda"    = "delete-todo-lambda/<short-sha>.zip"
   }
   ```

4. Create the bucket first. From the `terraform/` directory:

   ```bash
   terraform init
   terraform apply -target=aws_s3_bucket.lambda_artifact_bucket
   ```

   If the bucket already exists, you can skip this targeted apply.
5. From the repository root, upload the ZIPs:

   ```bash
   ./deploy.sh
   ```

   The script uploads each package to
   `s3://todo-lambda-artifacts-bucket/<lambda-name>/<short-sha>.zip`.
6. Create the rest of the infrastructure and Lambda functions:

   ```bash
   cd terraform
   terraform apply
   ```

Review the Terraform plan before applying. Terraform also provisions the
supporting resources declared in `terraform/`, not just the Lambda functions.

## Deploying Lambda code changes

After the infrastructure exists, routine Lambda updates do not require a
manual ZIP build or S3 upload:

1. Edit the relevant function under `lambdas/<lambda-name>/`. Keep its
   `lambda_function.py` handler and `requirements.txt` in that function folder.
2. Push or merge the change to `master`.
3. The `Deploy Lambda Dev` workflow runs when the push changes a file under
   `lambdas/`. It detects changed function folders, builds a ZIP for each,
   uploads each ZIP to S3 using the commit SHA, updates the existing function,
   publishes a Lambda version, and points the `dev` alias at that version.
4. Check the workflow run in GitHub Actions and confirm it completed
   successfully.

The workflow does not currently have a manual `workflow_dispatch` trigger.
Changes only to the workflow file or Terraform files do not trigger this Lambda
deployment workflow.

## Notes and troubleshooting

- The Lambda folder names must match the AWS function names configured in
  `terraform/locals.tf`.
- The initial `lambda_s3_keys` values must exactly match the S3 keys uploaded
  by `deploy.sh`. That script uses `git rev-parse --short HEAD`; the GitHub
  Actions workflow uses the first eight characters of `GITHUB_SHA` for later
  artifacts.
- Terraform declares the initial S3 key and local ZIP hash as the desired
  Lambda code. GitHub Actions updates the function and `dev` alias outside
  Terraform. Review the plan carefully before running Terraform again after a
  CI deployment, since Terraform may try to reconcile those changes.
- The workflow's change detector currently checks `-z "CHANGED"` instead of
  `-z "$CHANGED"`. Correct that condition in
  `.github/workflows/lambda_deploy.yaml` so an empty change list is handled
  properly.
- If an Actions run cannot assume its AWS role, check the `AWS_ACC_ID` secret
  and the role's GitHub OIDC trust policy. For access errors, check that the
  role grants the S3 and Lambda permissions used by the workflow.
