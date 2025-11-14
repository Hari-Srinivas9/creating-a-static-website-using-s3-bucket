# 🌐 Hosting a Static Website Using Amazon S3 Bucket

This project demonstrates how to host a **static website** using an **Amazon S3 Bucket**, configure static hosting, and access it publicly via a website endpoint.  
A complete step-by-step demo video is included below.

---

## ▶️ **Watch the Demo Video**

[![Watch the video](https://img.youtube.com/vi/hwy2O1AZa3Q/0.jpg)](https://youtu.be/hwy2O1AZa3Q)

---

## 🔗 **Direct YouTube Link**

👉 https://youtu.be/hwy2O1AZa3Q

---

## 📄 **Project Overview**

This project outlines the full process of hosting a static website on Amazon Web Services (AWS) using an S3 bucket.

### ✔️ Key Objectives
- Create an S3 bucket for website hosting  
- Upload HTML/CSS/JS files  
- Configure bucket properties for static website hosting  
- Set correct bucket policy for public access  
- Access the website through the S3 endpoint  

---

## 🛠️ **Steps Involved**

### 1️⃣ Create an S3 Bucket
- Go to AWS S3 Console  
- Click **Create Bucket**  
- Enter a bucket name  
- Disable *Block all public access* if required  
- Create the bucket  

### 2️⃣ Upload Website Files
- Upload your `index.html`, `styles.css`, images, etc.  

### 3️⃣ Enable Static Website Hosting
- Open **Properties** tab → Scroll to **Static website hosting**  
- Enable hosting  
- Set:
  - **Index document:** `index.html`  
  - **Error document:** `error.html` (optional)  

### 4️⃣ Add Bucket Policy for Public Access
Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }
  ]
}
