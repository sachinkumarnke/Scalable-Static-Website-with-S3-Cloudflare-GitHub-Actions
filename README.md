# Scalable Static Website with S3 + Cloudflare + GitHub Actions

## Project Overview
Host a static website using AWS S3 (free tier), Cloudflare CDN, and automated GitHub Actions deployment.

## Tech Stack
- **Hosting**: AWS S3 (Static Website Hosting)
- **CDN/DNS/SSL**: Cloudflare
- **CI/CD**: GitHub Actions
- **Frontend**: HTML/CSS/JS
- **Scripts**: Bash

---

## 1. AWS S3 Setup

### Step 1: Create S3 Bucket
1. Login to AWS Console → S3
2. Click "Create bucket"
3. **Bucket name**: `your-website-bucket-name` (must be globally unique)
4. **Region**: Choose closest to your users
5. **Block Public Access**: Uncheck all boxes
6. Click "Create bucket"

### Step 2: Enable Static Website Hosting
1. Select your bucket → Properties tab
2. Scroll to "Static website hosting" → Edit
3. **Enable** static website hosting
4. **Index document**: `index.html`
5. **Error document**: `error.html`
6. Save changes
7. **Note the endpoint URL** (e.g., `http://your-bucket.s3-website-region.amazonaws.com`)

### Step 3: Configure Bucket Policy
1. Go to Permissions tab → Bucket policy
2. Add this policy (replace `YOUR-BUCKET-NAME`):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}
```

### Step 4: Create IAM User for GitHub Actions
1. IAM Console → Users → Create user
2. **Username**: `github-actions-s3-deploy`
3. **Attach policies directly** → Create policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl",
                "s3:GetObject",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::YOUR-BUCKET-NAME",
                "arn:aws:s3:::YOUR-BUCKET-NAME/*"
            ]
        }
    ]
}
```

4. Create user and **save Access Key ID and Secret Access Key**

---

## 2. Cloudflare Setup

### Step 1: Add Site to Cloudflare
1. Login to Cloudflare → Add a site
2. Enter your domain name
3. Choose **Free plan**
4. Cloudflare will scan DNS records

### Step 2: Configure DNS Records
Add these DNS records in Cloudflare:

| Type  | Name | Content | Proxy Status |
|-------|------|---------|--------------|
| CNAME | www  | your-bucket.s3-website-region.amazonaws.com | Proxied (Orange) |
| CNAME | @    | your-bucket.s3-website-region.amazonaws.com | Proxied (Orange) |

### Step 3: SSL/TLS Configuration
1. SSL/TLS tab → Overview
2. Set encryption mode to **Flexible**
3. Edge Certificates → Always Use HTTPS: **On**

### Step 4: Caching Rules
1. Rules → Page Rules → Create Page Rule
2. **URL**: `yourdomain.com/*`
3. **Settings**:
   - Cache Level: Standard
   - Browser Cache TTL: 1 year
   - Edge Cache TTL: 1 month

### Step 5: Update Nameservers
1. Copy Cloudflare nameservers from Overview tab
2. Login to GoDaddy → Domain Management
3. Change nameservers to Cloudflare's nameservers
4. Wait 24-48 hours for propagation

---

## 3. GitHub Repository Setup

### Step 1: Repository Secrets
Add these secrets in GitHub repo → Settings → Secrets and variables → Actions:

- `AWS_ACCESS_KEY_ID`: Your IAM user access key
- `AWS_SECRET_ACCESS_KEY`: Your IAM user secret key
- `AWS_S3_BUCKET`: Your S3 bucket name
- `CLOUDFLARE_ZONE_ID`: From Cloudflare dashboard → Overview → Zone ID
- `CLOUDFLARE_API_TOKEN`: Create API token with Zone:Zone:Read, Zone:Cache Purge permissions

---

## 4. Deployment Verification

### Test Steps:
1. **S3 Direct**: Visit S3 website endpoint
2. **Domain**: Visit your custom domain (HTTP)
3. **HTTPS**: Visit https://yourdomain.com
4. **CDN**: Check response headers for `cf-ray`
5. **Cache**: Test cache purge after deployment

### Verification Commands:
```bash
# Test SSL
curl -I https://yourdomain.com

# Check Cloudflare headers
curl -H "Accept-Encoding: gzip" https://yourdomain.com -v

# DNS propagation
nslookup yourdomain.com
```

---

## 5. Troubleshooting

### 403 Forbidden Errors
- Check S3 bucket policy allows public read
- Verify bucket public access settings
- Ensure index.html exists in bucket root

### SSL Issues
- Wait for SSL certificate provisioning (up to 24 hours)
- Check SSL mode is set to Flexible
- Verify Always Use HTTPS is enabled

### DNS Misconfigurations
- Confirm nameservers updated at domain registrar
- Check DNS records point to correct S3 endpoint
- Wait for DNS propagation (24-48 hours)

### GitHub Actions Failures
- Verify AWS credentials in repository secrets
- Check IAM user has correct S3 permissions
- Ensure Cloudflare API token has cache purge permissions

---

## Project Structure
```
├── .github/
│   └── workflows/
│       └── deploy.yml
├── src/
│   ├── index.html
│   ├── error.html
│   ├── css/
│   ├── js/
│   └── assets/
├── docs/
│   └── cloudflare-dns-config.md
└── README.md
```

## Cost Estimation
- **AWS S3**: ~$0.50/month (5GB storage + requests)
- **Cloudflare**: Free tier
- **Domain**: Existing cost
- **Total**: ~$0.50/month