# 'Push' Command Implementation

Will push all commits to **aws S3 bucket**.

## Workflow :
1. get each files in each committed dir
2. read the file content and store it in variable
3. set S3 bucket params : 
   * set Bucket with aws bucket name
   * set Key as the path setup on aws
   * set Body as the stored file content
4. use `aws-sdk` `PutObjectCommand(params)` to push the changes.