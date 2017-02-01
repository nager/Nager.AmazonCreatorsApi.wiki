The Amazon AccessKey and SecretKey are a powerful key to the AWS Cloud.

It is important to protect this key. If a attacker can stole your credentials he can start servers and a lot of other services in the AWS Cloud. I recommend to create a own IAM key with a special policy.

1. Create a new Policy, name for example "DenyAllServices"
2. Create a new Group, name for example "ProductApiGroup"
3. Add the following Policies to this Group (AdministratorAccess, DenyAllServices)
4. Create a new User, name for example "ProductApiUser" (Programmatic access) with the Group "ProductApiGroup"
5. Disable the AccessKey on your root account 

**Example Policy:**

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1467823903000",
            "Effect": "Deny",
            "Action": [
                "discovery:*",
                "aws-portal:*",
                "acm:*",
                "cloudformation:*",
                "cloudhsm:*",
                "cloudtrail:*",
                "codecommit:*",
                "codedeploy:*",
                "codepipeline:*",
                "config:*",
                "dms:*",
                "devicefarm:*",
                "directconnect:*",
                "ds:*",
                "elasticbeanstalk:*",
                "iam:*",
                "importexport:*",
                "iot:*",
                "kms:*",
                "lambda:*",
                "aws-marketplace:*",
                "mobilehub:*",
                "opsworks:*",
                "sts:*",
                "trustedadvisor:*",
                "waf:*",
                "execute-api:*",
                "appstream:*",
                "cloudfront:*",
                "cloudsearch:*",
                "cloudwatch:*",
                "events:*",
                "logs:*",
                "cognito-identity:*",
                "cognito-sync:*",
                "dynamodb:*",
                "ec2:*",
                "ecr:*",
                "ecs:*",
                "elasticache:*",
                "elasticfilesystem:*",
                "elasticmapreduce:*",
                "elastictranscoder:*",
                "es:*",
                "gamelift:*",
                "glacier:*",
                "inspector:*",
                "kinesis:*",
                "firehose:*",
                "machinelearning:*",
                "mechanicalturk:*",
                "mobileanalytics:*",
                "rds:*",
                "route53:*",
                "route53domains:*",
                "s3:*",
                "ses:*",
                "sns:*",
                "sqs:*",
                "ssm:*",
                "swf:*",
                "sdb:*",
                "storagegateway:*",
                "workdocs:*",
                "workmail:*",
                "workspaces:*",
                "wam:*",
                "autoscaling:*",
                "datapipeline:*",
                "elasticloadbalancing:*",
                "apigateway:*",
                "redshift:*"
            ],
            "Resource": [
                "*"
            ]
        }
    ]
}
```

Infos:
(AWS Account is compromised)
https://aws.amazon.com/de/premiumsupport/knowledge-center/potential-account-compromise/