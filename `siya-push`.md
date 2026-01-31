# 'Push' Command Implementation

Will push all commits to **aws S3 bucket**.

## Workflow :
* get each files in each committed dir
* read the file content and store it in variable
* set S3 bucket params : 
  * set Bucket with aws bucket name
  * set Key as the path setup on aws
  * set Body as the stored file content
* use `aws-sdk` `PutObjectCommand(params)` to push the changes.