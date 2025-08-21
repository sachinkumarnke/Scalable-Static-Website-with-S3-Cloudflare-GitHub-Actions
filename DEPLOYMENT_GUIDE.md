# Quick Deployment Guide

## Prerequisites Checklist
- [ ] AWS Account (Free Tier)
- [ ] Domain name (GoDaddy or any registrar)
- [ ] Cloudflare account (Free)
- [ ] GitHub repository

## 🚀 Quick Setup (30 minutes)

### 1. AWS S3 Setup (10 minutes)
```bash
# Replace YOUR-BUCKET-NAME with your unique bucket name
BUCKET_NAME="your-website-bucket-$(date +%s)"

# Create bucket
aws s3 mb s3://$BUCKET_NAME --region us-east-1

# Enable static website hosting
aws s3 website s3://$BUCKET_NAME --index-document index.html --error-document error.html

# Upload files
aws s3 sync src/ s3://$BUCKET_NAME --acl public-read
```

**Bucket Policy** (replace YOUR-BUCKET-NAME):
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

### 2. IAM User for GitHub Actions (5 minutes)
**Policy JSON**:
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

### 3. Cloudflare Setup (10 minutes)
1. Add site to Cloudflare
2. **DNS Records**:
   ```
   CNAME @ your-bucket.s3-website-us-east-1.amazonaws.com (Proxied)
   CNAME www your-bucket.s3-website-us-east-1.amazonaws.com (Proxied)
   ```
3. **SSL/TLS**: Set to "Flexible"
4. **Always Use HTTPS**: Enable
5. Update nameservers at domain registrar

### 4. GitHub Secrets (5 minutes)
Add these in Repository → Settings → Secrets:
- `AWS_ACCESS_KEY_ID`: Your IAM access key
- `AWS_SECRET_ACCESS_KEY`: Your IAM secret key  
- `AWS_S3_BUCKET`: Your S3 bucket name
- `CLOUDFLARE_ZONE_ID`: From Cloudflare dashboard
- `CLOUDFLARE_API_TOKEN`: Create with Zone:Cache Purge permission

## 🧪 Testing Commands

### Test S3 Direct Access
```bash
curl -I http://your-bucket.s3-website-us-east-1.amazonaws.com
```

### Test Domain with HTTPS
```bash
curl -I https://yourdomain.com
```

### Check Cloudflare Headers
```bash
curl -H "Accept-Encoding: gzip" https://yourdomain.com -v | grep -i cf-
```

### DNS Propagation Check
```bash
nslookup yourdomain.com
dig yourdomain.com
```

## 🔧 Troubleshooting Quick Fixes

### 403 Forbidden
```bash
# Check bucket policy allows public read
aws s3api get-bucket-policy --bucket YOUR-BUCKET-NAME

# Verify public access settings
aws s3api get-public-access-block --bucket YOUR-BUCKET-NAME
```

### SSL Issues
- Wait 24 hours for certificate provisioning
- Ensure SSL mode is "Flexible" not "Full"
- Check "Always Use HTTPS" is enabled

### DNS Not Resolving
- Verify nameservers: `whois yourdomain.com`
- Wait 24-48 hours for propagation
- Check DNS records in Cloudflare dashboard

### GitHub Actions Failing
```bash
# Test AWS credentials locally
aws sts get-caller-identity

# Verify S3 permissions
aws s3 ls s3://YOUR-BUCKET-NAME
```

## 📊 Performance Verification

### Check Cache Headers
```bash
curl -I https://yourdomain.com/css/style.css | grep -i cache
curl -I https://yourdomain.com/index.html | grep -i cache
```

### Cloudflare Analytics
- Visit Cloudflare Dashboard → Analytics
- Check cache hit ratio (should be >90%)
- Monitor bandwidth savings

### Page Speed Test
```bash
# Using curl to measure load time
time curl -s https://yourdomain.com > /dev/null
```

## 🎯 Success Criteria
- [ ] Website loads at https://yourdomain.com
- [ ] SSL certificate shows as valid
- [ ] Cloudflare headers present (cf-ray, cf-cache-status)
- [ ] GitHub Actions deploy successfully
- [ ] Cache headers set correctly
- [ ] 404 page works for invalid URLs

## 💰 Cost Monitoring
- **S3 Storage**: ~$0.023/GB/month
- **S3 Requests**: ~$0.0004/1000 requests
- **Data Transfer**: First 1GB free, then $0.09/GB
- **Expected Monthly Cost**: $0.50-$2.00 for small sites

## 🔄 Maintenance Tasks
- Monitor AWS billing dashboard monthly
- Check Cloudflare analytics for performance
- Update dependencies in GitHub Actions
- Review S3 access logs if needed
- Test disaster recovery by redeploying