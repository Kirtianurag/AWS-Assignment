# AWS S3 Static Website Hosting Assignment

This repository contains the files for my college assignment: **Host a Static Website using Amazon S3**.

## Objective
Create and host a simple static website using Amazon S3 and make it accessible via a public URL.

## Files
- `index.html`: The main webpage content.
- `README.md`: Project documentation and steps.

## Steps Followed

### 1. Create Website
I developed a modern, responsive HTML page with AWS branding and dark mode aesthetics.

### 2. Create S3 Bucket
- Logged into the [AWS Management Console](https://aws.amazon.com/console/).
- Navigated to **S3** and clicked **Create bucket**.
- Entered a unique bucket name (e.g., `my-aws-assignment-site`).
- Selected the appropriate region.

### 3. Upload File
- Opened the bucket and clicked **Upload**.
- Selected `index.html` and uploaded it to the root of the bucket.

### 4. Enable Static Website Hosting
- Went to the **Properties** tab.
- Scrolled down to **Static website hosting** and clicked **Edit**.
- Selected **Enable**.
- Set the Index document to `index.html`.
- Saved changes and noted the **Bucket website endpoint**.

### 5. Make Bucket Public
- Went to the **Permissions** tab.
- Under **Block public access (bucket settings)**, clicked **Edit**.
- Unchecked **Block all public access** and saved changes (confirmed by typing 'confirm').
- Under **Bucket policy**, added the following JSON policy:
  ```json
  {
      "Version": "2012-10-17",
      "Statement": [
          {
              "Sid": "PublicRead",
              "Effect": "Allow",
              "Principal": "*",
              "Action": "s3:GetObject",
              "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
          }
      ]
  }
  ```
  *(Replaced `YOUR-BUCKET-NAME` with my actual bucket name).*

## Final Output
- **S3 Website URL**: [http://aws-assignment-kirti-anurag.s3-website.eu-north-1.amazonaws.com/](http://aws-assignment-kirti-anurag.s3-website.eu-north-1.amazonaws.com/)

## Screenshots
*(Add your screenshots here before final submission)*
