# Deploying a static website on amazon S3
Amazon Simple Storage Service (S3) is a cloud-based storage service offered by Amazon Web Services (AWS). It provides a secure, highly scalable and highly available way to store and retrieve any amount of data from anywhere on the web.

This is a mini project to demonstrate the use of S3 for deploying a static website on Amazon S3.

## Prerequisites
Before you begin, ensure you have the following:
* An **AWS Account**
* **AWS CLI** installed and configured
* A **Git** client installed

## Deployment Steps
Follow these steps to deploy the website on your S3 bucket

### 1. Create an S3 bucket
* Create a new S3 bucket with a unique name
* Disable block public access to ensure teh website to be visible to the public
### 2. Upload Files
* Upload the files you want to be displayed to your s3 bucket such as the index.html file
### 3. Enable static website hosting
* Choose the name of your bucket and under properties tab select static website hosting and enable
* Specify the landing page of your website and error page under this option
### 4. Add a bucket policy to make your bucket public
* Under the permissions tab in your bucket, select edit bucket policy then add the folowing policy to make your bucket public:
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "PublicReadGetObject",
                "Effect": "Allow",
                "Principal": "*",
                "Action": [
                    "s3:GetObject"
                ],
                "Resource": [
                    "arn:aws:s3:::Bucket-Name/*"
                ]
            }
        ]
  }

### 5. Test your website endpoint
* Choose your bucket name and select the properties tab.
* Under properties tab at the bootom o fthe page there is a link under static website hosting which displays your bucket website endpoint
* Click on the bucket website endpoint link to access your website over the internet
  
## Cleanup
If you are doing an academic exercise, delete the aws resources allocated to prevent accumulating charge sto your account 
