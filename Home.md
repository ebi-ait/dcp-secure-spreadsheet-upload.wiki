# Secure Spreadsheet Upload Workflow

This guide describes the workflow for secure spreadsheet submissions, intermediate editing, and final upload to ingest using AWS services. The process involves two Lambda functions: one for upload notification and one for manual triggering of the upload to ingest after edits are completed in AWS Workspaces.

## Workflow Overview

1. **Data Submission from Contributors**: Data contributors upload their spreadsheets to a designated upload area inside the `hca-util-upload-area` S3 bucket.
2. **Upload Notification**: Upon upload, an S3 event triggers a Lambda function that sends a notification indicating the new upload.
3. **Intermediate Editing through AWS Workspaces**: Wranglers access the uploaded spreadsheets through AWS Workspaces for review and editing.
4. **Manual Trigger of Upload to Ingest**: After editing, wranglers manually trigger the Lambda function to upload the final spreadsheet to ingest. A notification is sent to confirm the upload.

## 1. Data Submission from Contributors

Data contributors upload their spreadsheets to the designated upload area of the S3 bucket using `hca-util`, tagged with the **Project UUID**.

## 2. Upload Notification

When a new spreadsheet is uploaded to the S3 bucket, the  function 
[notify-spreadsheet-upload-function](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/notify-spreadsheet-upload-function?tab=code) is triggered. This function sends a notification with details about the uploaded file.

## 3. Intermediate Editing through AWS Workspaces

Wranglers access the uploaded spreadsheets through AWS Workspaces for review and editing. The S3 bucket is mounted to the Workspaces VM, allowing direct access to the files.

### Mounting S3 Bucket in AWS Workspaces

To mount the S3 bucket in AWS Workspaces:

1. Open AWS Workspaces and connect to the VM.
2. Use the following command to mount the bucket:
   ```bash
   sudo s3fs hca-util-upload-area:/<folder-uuid>/ /mnt/hca-util-upload-area/<folder-uuid> -o passwd_file=~/.passwd-s3fs -o url=https://s3.us-east-1.amazonaws.com -o umask=0022,allow_other,nonempty,uid=$(id -u),gid=$(id -g),use_cache=/tmp
   ```
3. Open the LibreOffice application and navigate to the mounted directory to access the spreadsheet file.
4. Edit and save the spreadsheet as needed.

## 4. Manual Trigger of Upload to Ingest

After editing, wranglers manually trigger the [dcp-secure-spreadsheet-upload-auth](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#/functions/dcp-secure-spreadsheet-upload-auth?tab=image) Lambda function to upload the final spreadsheet to ingest.

- **Input Parameters**:
  - `folder_name`: The name of the folder (UUID) in the `hca-util-upload-area` S3 bucket containing the spreadsheet.
  - `file_name`: The name of the spreadsheet file to be uploaded to ingest.

### Sample Function Invocation

Manually trigger the Lambda function with the following command:
```bash
aws lambda invoke --function-name dcp-secure-spreadsheet-upload-auth --payload '{"folder_name": "example_folder_uuid", "file_name": "example_spreadsheet_filename.xlsx"}' response.json
```

Inspect the response by using e.g. `cat response.json`.
