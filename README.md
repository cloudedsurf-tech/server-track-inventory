Step 1: Create the DynamoDB Table
Go to AWS Console  DynamoDB.
Click Create table.
Example settings:
Setting	Value
Table name	ServerInventory
Partition key	serverId (String)
Keep default settings.
Create the table.

Example item:

{
  "serverId": "srv001",
  "hostname": "web01",
  "ip": "10.0.1.5",
  "os": "Ubuntu 24.04",
  "status": "Running"
}


Step 2: Create IAM Role for Lambda

Go to IAM → Roles → Create Role.

Trusted entity:

AWS Service
Lambda

Attach policies:

AWSLambdaBasicExecutionRole
AmazonDynamoDBFullAccess

For production you'd use least-privilege permissions, but this is fine while learning.

Role name:

LambdaDynamoDBRole


Step 3: Create Lambda Function

Go to Lambda : Create Function.

Settings:

Author from scratch
Runtime: Python 3.13 (or version matching your code)
Role: LambdaDynamoDBRole

Upload your code.

Example DynamoDB connection:

import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('ServerInventory')

Deploy and test.


Step 4: Configure Lambda CRUD Operations

Typical REST mapping:

Method	Action
GET	Read servers
POST	Create server
PUT	Update server
DELETE	Delete server

Many people implement everything in one Lambda and route by:

event["httpMethod"]

Example:

method = event["httpMethod"]

if method == "GET":
    ...
elif method == "POST":
    ...


Step 5: Create API Gateway

Go to API Gateway.

Choose:

REST API

Create API:

ServerInventoryAPI

Create resource:

/servers

Add methods:

GET
POST
PUT
DELETE

Integration type:

Lambda Function

Select your Lambda.

Enable:

Lambda Proxy Integration

Deploy API:

Stages → prod

You will get a URL like:

https://xxxxx.execute-api.region.amazonaws.com/prod


Step 6: Enable CORS

In API Gateway:

Resources
→ Actions
→ Enable CORS

This allows your S3-hosted frontend to call the API.



Step 7: Create Frontend

Example structure:

index.html
style.css
app.js

Example API call:

fetch(
  "https://xxxxx.execute-api.us-east-1.amazonaws.com/prod/servers"
)
  .then(res => res.json())
  .then(data => console.log(data));


Step 8: Create S3 Bucket

Go to S3.

Create bucket:

server-inventory-ui

Disable:

Block Public Access

Upload:

index.html
style.css
app.js

Enable:

Static Website Hosting

Set:

Index document = index.html

Bucket policy:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::server-inventory-ui/*"
    }
  ]
}


Step 9: Test End-to-End

Open:

http://your-bucket.s3-website-region.amazonaws.com

Then test:

Create server
View server list
Update server
Delete server

Verify items appear in DynamoDB.



Step 10: Monitor with CloudWatch

Lambda automatically writes logs to CloudWatch.

Inside your Lambda:

print("Received event:", event)

View logs:

CloudWatch
→ Log Groups
→ /aws/lambda/your-function-name