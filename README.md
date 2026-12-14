# AWS S3 Static Website Hosting

## Project objective
Deploy a simple static website using Amazon S3 website hosting.

## Files
- `index.html` — website structure
- `styles.css` — website design
- `script.js` — small JavaScript interaction

## Run locally
Open `index.html` in a web browser.

## Deploy to Amazon S3
1. Create an S3 bucket in your chosen AWS Region.
2. Upload `index.html`, `styles.css`, and `script.js` to the bucket root.
3. In the bucket, open **Properties** and enable **Static website hosting**.
4. Set the index document to `index.html`.
5. For a public demonstration, configure only the required public read access and a bucket policy for `s3:GetObject`. Do not enable public access for buckets containing private data.
6. Open the S3 website endpoint shown in the Static website hosting section.

## Important
S3 website endpoints use HTTP. For HTTPS and a production setup, use Amazon CloudFront with a private S3 origin (Origin Access Control).

## AWS services
- Amazon S3
