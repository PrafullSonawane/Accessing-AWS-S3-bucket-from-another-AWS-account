# AWS S3 Cross-Account Access Project  

This project is about sharing an Amazon S3 bucket from one AWS account (Account A) to another AWS account (Account B).  
I created IAM roles, trust policy, permission policy, and bucket policy to make it possible.  

---

Project Goal  
- Share an S3 bucket from **Account A** (bucket owner) to **Account B**.  
- Allow Account B to **list, upload, download, and delete objects** in the bucket.  
- Test cross-account access using IAM role assumption.  

---

Steps I Followed  

### 1. Created an S3 Bucket in Account A  
- Made a bucket in Account A.  
- Enabled bucket ownership so Account A owns all objects.  

### 2. Created IAM Role in Account A (`S3ShareRole`)  
- Trusted **Account B** in the trust policy.  
- Added permission policy to allow ListBucket, GetObject, PutObject, DeleteObject.  

### 3. Updated Bucket Policy in Account A  
- Allowed IAM role from **Account B** to access the bucket and objects.  

### 4. Tested from Account B  
- Logged in to Account B.  
- Assumed role from Account A using AWS console.  
- Checked if I can see the bucket and upload files.  
- Successfully verified read and write access.  

---

Files in this Repo  
- `trust-policy.json` → IAM trust policy for Account A role.  
- `iam-role-policy.json` → Permission policy attached to the role in Account A.  
- `bucket-policy.json` → S3 bucket policy for cross-account access.  
- `screenshots/` → Screenshots of my setup (IAM role, bucket policy, testing).  

---

Key Learnings  
- Cross-account access requires **both IAM role trust + bucket policy**.  
- Without bucket policy, even if IAM role exists, access fails.  
- Always test with **assume-role** to make sure it works.  

---

✌️ This was my first AWS project uploaded to GitHub.  
