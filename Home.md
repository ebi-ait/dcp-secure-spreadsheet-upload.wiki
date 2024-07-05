# Secure Spreadsheet Upload Workflow

This guide describes the workflow for secure spreadsheet submissions, intermediate editing, and final upload to ingest using AWS services. The process involves two Lambda functions: one for upload notification and one for manual triggering of the upload to ingest after edits are completed in AWS Workspaces.

## Workflow Overview

1. **Data Submission from Contributors**: Data contributors upload their spreadsheets to a designated S3 bucket.
2. **Upload Notification**: Upon upload, an S3 event triggers a Lambda function that sends a notification indicating the new upload.
3. **Intermediate Editing through AWS Workspaces**: Wranglers access the uploaded spreadsheets through AWS Workspaces for review and editing.
4. **Manual Trigger of Upload to Ingest**: After editing, wranglers manually trigger the Lambda function to upload the final spreadsheet to ingest.

## 1. Data Submission from Contributors

Data contributors upload their spreadsheets to the S3 bucket `hca-util-upload-area`.

## 2. Upload Notification

When a new spreadsheet is uploaded to the S3 bucket, the `notify_upload_lambda` function is triggered. This function sends a notification with details about the uploaded file.

### `notify_upload_lambda` Function

- **Trigger**: S3 event
- **Purpose**: Notify about new spreadsheet upload

## 3. Intermediate Editing through AWS Workspaces

Wranglers access the uploaded spreadsheets through AWS Workspaces for review and editing. The S3 bucket is mounted to the Workspaces VM, allowing direct access to the files.

### Mounting S3 Bucket in AWS Workspaces

To mount the S3 bucket in AWS Workspaces:

1. Open AWS Workspaces and connect to the VM.
2. Use the following command to mount the bucket:
   ```bash
   sudo s3fs hca-util-upload-area:/example_folder/ /mnt/hca-util-upload-area -o passwd_file=~/.passwd-s3fs -o url=https://s3.us-east-1.amazonaws.com -o umask=0022,allow_other,nonempty,uid=$(id -u),gid=$(id -g),use_cache=/tmp
