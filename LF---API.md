1. List Register Bucket under Lake Formation 

(base) home$ aws lakeformation list-resources
{
    "ResourceInfoList": [
        {
            "ResourceArn": "arn:aws:s3:::lf-paris-bucket-fd",
            "RoleArn": "arn:aws:iam::XXXXXXXXXXXX:role/aws-service-role/lakeformation.amazonaws.com/AWSServiceRoleForLakeFormationDataAccess",
            "LastModified": "2020-10-20T01:43:02.423000+02:00"
        }
    ]
}

