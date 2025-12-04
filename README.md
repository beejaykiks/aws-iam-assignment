# AWS IAM Assignment – Completed by Kikisuhu Bolaji  
**Account ID:** 647132523297  
**Date:** December 04, 2025  

## Tasks Completed
1. Created IAM user `StudentUser` with programmatic access  
2. Created group `Developers` and attached `AmazonS3ReadOnlyAccess`  
3. Created custom policy `S3Full_EC2ReadOnly_Custom` → full S3 + EC2 read-only  
4. Attached custom policy to Developers group (now StudentUser has full S3 access)  
5–7. Configured AWS CLI with StudentUser keys → verified identity, created bucket, tested EC2 describe  
8. Used CloudShell to list the bucket (console credentials)  
9–11. Created IAM role `EC2-S3-FullAccess-Role` → attached to EC2 instance → uploaded file to S3 without storing keys  

## Challenges Faced & How I Solved Them
- Bucket names must be globally unique → added account ID: `studentuser-assignment-647132523297`  
- Git Bash on Windows couldn’t find `aws` → fixed with `export PATH="/c/Program Files/Amazon/AWSCLIV2":$PATH`  
- Temporary AWS sign-in loop → refreshed and reconnected via EC2 Instance Connect  

## IAM Shared Responsibility Model (1–2 paragraphs)

**AWS responsibility**:  
AWS secures the global IAM infrastructure — the physical servers, encryption of data at rest/transit, availability, patching, and the core service itself. They also enforce least-privilege defaults in managed policies and provide tools like IAM Access Analyzer.

**Customer responsibility**:  
The customer (me) is fully responsible for configuring users, groups, roles, and policies correctly; enabling MFA on privileged accounts; rotating access keys; using temporary credentials via roles instead of long-term keys on servers; monitoring access with CloudTrail and Access Analyzer; and following the principle of least privilege at all times.

Using an EC2 instance role instead of storing access keys on the server (Task 6) is the perfect real-world example of customer responsibility in action.

## Files in this Repository
- All 11 required screenshots (named 01–11)  
- `custom-policy.json` – the exact custom policy I created  
- This `README.md`

**Assignment 100% complete – ready for grading!**  
Thank you!
