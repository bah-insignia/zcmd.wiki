The ZCMD framework has built in integration with the AWS S3 bucket system.

# Environment Variables
To utilize the S3 integration from ZCMD, set the following variables in your team-profile.env file.

|Name|Description|
|----|-----------|
|SHARED_S3_STAGING_BUCKET_NAME|Simply the AWS assigned name of an S3 bucket.  The ZCMD import and export utilities use that bucket for staging and finding staged backup files.|
|SHARED_S3_ASSETS_BUCKET_NAME|Simply the AWS assigned name of an S3 bucket.  The ZCMD import and export utilities use that bucket for staging and finding staged asset files.|
|SHARED_S3_BUCKET|Prefix the value given to SHARED_S3_STAGING_BUCKET_NAME with 's3://' and assign to this variable as a literal.|
|SHARED_S3_ASSETS_BUCKET|Prefix the value given to SHARED_S3_ASSETS_BUCKET_NAME with 's3://' and assign to this variable as a literal.|

