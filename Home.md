Welcome to the surya-aws-notes wiki!

### What are `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`?

- **`AWS_ACCESS_KEY_ID`**: This is a unique identifier associated with an AWS account. It is similar to a username and is used to identify the user or the application interacting with AWS services.

- **`AWS_SECRET_ACCESS_KEY`**: This is the secret key associated with the access key ID. It is similar to a password and should be kept confidential. It is used to authenticate the requests made to AWS.

### How are they Created?

1. **AWS Management Console**:
   - Navigate to the AWS Management Console.
   - Go to the **IAM (Identity and Access Management)** service.
   - Under **Users**, select the user for whom you want to create an access key.
   - Go to the **Security credentials** tab and click **Create access key**.

2. **AWS CLI**:
   - Use the AWS Command Line Interface (CLI) to create access keys programmatically.
   - The command might look like this:
     ```bash
     aws iam create-access-key --user-name your-username
     ```

### Why Do They Need to Be Created?

These keys are necessary for secure access to AWS services. When you interact with AWS services (such as S3, EC2, etc.), the access key and secret key are used to sign your requests, ensuring that they are authenticated and authorized. 

They are often created for:
- **Programmatic Access**: Allowing applications, scripts, or CI/CD pipelines to interact with AWS services.
- **Security**: To manage and restrict access to specific AWS resources and actions.

### Why Are They Used in Docker Images?

When you run a Docker container that needs to interact with AWS services (e.g., uploading files to S3, interacting with DynamoDB, or deploying to ECS), these credentials are required for authentication.

- **Environment Variables**: The keys are often passed as environment variables (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`) to the Docker container.
- **Security**: Using environment variables ensures that the credentials are accessible only within the container and not hard-coded in the application code, which helps in managing secrets securely.

### Example Use Case

Suppose you have a Docker container that runs a Python script to upload files to an S3 bucket. You would need to provide your AWS credentials so that the script can authenticate with AWS. This can be done by passing the keys as environment variables when running the container:

```bash
docker run -e AWS_ACCESS_KEY_ID=your-access-key-id -e AWS_SECRET_ACCESS_KEY=your-secret-access-key your-image-name
```

This ensures that the application running inside the container can securely access the necessary AWS services.
_______________________________________

