### Summary
In Pulsar, when a user uploads a given file, whether that be a protocol document or an image, the file will either be stored directly in the database, or in an AWS S3 bucket. Currently, only images associated with cloning_vectors are uploaded into S3. However, protocol documents may make their way into S3 soon instead of the database, and other object types that require the user to upload static assets may end up being stored in the same S3 bucket. Thus, you must have an S3 bucket configured to be able to use Pulsar.

#### Objectives:  
    1. Create an Amazon IAM root user  
    2. Create an S3 bucket  
    3. Configure your bucket  

### Amazon IAM Users
AWS recommends creating Identity and Access Management ([IAM](https://aws.amazon.com/iam/)), users for managing access to AWS resources. They are more secure compared to handing over your direct AWS account credentials to clients, as you can delegate with fine detail the specific privileges each IAM user is to possess.  Pulsar will use the AWS Access Key ID and AWS Secret Access Key of an IAM user to both upload files to and read files from your dedicated S3 bucket. 

#### Create an IAM User with Administrative Privileges
Create an IAM user for yourself when working in the AWS Management Console, and give this user administrative privileges. You'll use this user to create other IAM users (i.e one for Pulsar to use), and create and S3 bucket, and set user and bucket policies.   