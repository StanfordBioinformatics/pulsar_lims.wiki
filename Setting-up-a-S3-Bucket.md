### Summary
In Pulsar, when a user uploads a given file, whether that be a protocol document or an image, the file will either be stored directly in the database, or in an AWS S3 bucket. Currently, only images associated with cloning_vectors are uploaded into S3. However, protocol documents may make their way into S3 soon instead of the database, and other object types that require the user to upload static assets may end up being stored in the same S3 bucket. Thus, you must have an S3 bucket configured to be able to use Pulsar.

Objectives:
    - Create an Amazon IAM root user
    - Create an S3 bucket
    - Configure your bucket