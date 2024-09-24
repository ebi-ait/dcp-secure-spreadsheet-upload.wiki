# Secure Spreadsheet Upload Workflow

This guide describes the workflow for secure spreadsheet submissions, intermediate editing, and final upload to ingest using AWS services. The process involves two Lambda functions: one for upload notification and one for manual triggering of the upload to ingest after edits are completed in AWS Workspaces.

## Workflow Overview

- [Data Submission from Contributors](#data-submission-from-contributors)
- [Upload Notification](#upload-notification)
- [Intermediate Editing through AWS Workspaces](#intermediate-editing-through-aws-workspaces)
- [Manual Trigger of Upload to Ingest](#manual-trigger-of-upload-to-ingest)

## Data Submission from Contributors

Data contributors upload their spreadsheets to the designated upload area of the S3 bucket using `hca-util`, tagged with the **Project UUID**.

## Upload Notification

When a new spreadsheet is uploaded to the S3 bucket, the  function 
[notify-spreadsheet-upload-function](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/notify-spreadsheet-upload-function?tab=code) is triggered. This function sends a notification with details about the uploaded file.

## Intermediate Editing through AWS Workspaces

Wranglers access the uploaded spreadsheets through AWS Workspaces for review and editing. The S3 bucket is mounted to the Workspaces VM, allowing direct access to the files.

### Setting Up the AWS Workspaces VM
If this is your first time using the VM, follow these steps, otherwise proceed to the next section:
1. **Create an AWS Account**: Sign up for an AWS Workspaces account if you don't already have one. If you don't have the required permissions, ask someone with admin rights on AWS to do it for you.
2. **Account Confirmation**: Confirm your account through the email sent by AWS.
3. **Install AWS Workspaces Client**: Download and install the AWS Workspaces client from the link included in the email.
4. **Login**: Use the provided registration code and your login details (username & password) to access the Workspaces VM.

### Steps to Create a Folder and Mount the S3 Bucket Folder
1. Open the terminal in your AWS Workspace and create a directory in your home directory where the S3 bucket folder will be mounted. You may need to apply `sudo` rights to perform any of the following tasks.
```bash
mkdir -p ~/s3-mount-point
```

2. Install s3fs (if not already installed):

```bash
sudo apt-get update
sudo apt-get install s3fs
```

3. Create a password file that s3fs will use to authenticate with AWS. This file should contain your AWS Access Key ID and Secret Access Key. Use the AWS Access Key ID and Secret Access Key from your `hca-workspace` profile, which has been already provided to wranglers in a `aws_hca_workspace_credentials.zip` file.
```bash
echo "AWS_ACCESS_KEY_ID:AWS_SECRET_ACCESS_KEY" > ~/.passwd-s3fs
chmod 600 ~/.passwd-s3fs
```

4. Mount the specific folder in your S3 bucket to the directory you created. Replace <folder_name> with the name of the folder you want to mount. 

```diff 
- We may need to mount only the specific spreadsheet file that requires editing due to storage limitations as well as security concerns. Alternatively, we will need to increase the root or user volume in the VM to accommodate larger folders.
```

```bash
sudo s3fs hca-util-upload-area:/<folder_name> ~/s3-mount-point -o passwd_file=~/.passwd-s3fs -o url=https://s3.us-east-1.amazonaws.com -o umask=0022,allow_other,nonempty,uid=$(id -u),gid=$(id -g),use_cache=/tmp
```

5. **Unmount the Folder**: <u>!!when you are done working with the mounted folder<u>, unmount it to ensure safety and security.!!
```bash
sudo umount ~/s3-mount-point
```

**Important Notes**
Ensure you replace `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` with your actual AWS credentials.
Replace `folder_name` with the actual folder name you want to mount from the S3 bucket.
Ensure you have the necessary IAM permissions to access the S3 bucket and use s3fs.
Unmount the S3 bucket folder after use to prevent unauthorised access and ensure security.

### Editing the Spreadsheet File

1. Open the `LibreOffice` application and navigate to the mounted directory to access the spreadsheet file.
2. Edit and save the spreadsheet as needed.
3. Unmount the mounted folder, if you are done with editing the file. See previous step.

## Manual Trigger of Upload to Ingest

After editing, wranglers manually trigger the [dcp-secure-spreadsheet-upload-auth](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/dcp-secure-spreadsheet-upload-auth?tab=image) Lambda function to upload the final spreadsheet to ingest.

If not already done, configure the AWS CLI with the `hca-workspace` credentials:

```bash
aws configure
```
Enter the Access Key ID, Secret Access Key, region, and output format when prompted.

### Sample Function Invocation

- **Input Parameters**:
  - `folder_name`: The name of the folder of the upload area (UUID) in the `hca-util-upload-area` S3 bucket containing the spreadsheet. No need to provide the S3 bucket name, only the folder name, as the Lambda is setup with `hca-util-upload-area` as the root directory.
  - `file_name`: The name of the spreadsheet file to be uploaded to ingest.
  - `isUpdate` (optional): Boolean flag indicating whether this is an update to an existing submission. Defaults to false if not provided.
  - `updateProject` (optional): Boolean flag indicating whether to update project information. Defaults to false if not provided.

Manually trigger the Lambda function with the following command:
```bash
aws lambda invoke --function-name dcp-secure-spreadsheet-upload-auth --payload '{
  "folder_name": "example_folder_uuid", 
  "file_name": "example_spreadsheet_filename.xlsx",
  "isUpdate": false,
  "updateProject": false
}' response.json
```

Inspect the response by using e.g. `cat response.json`.
