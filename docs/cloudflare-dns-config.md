# Cloudflare DNS Configuration

## Required DNS Records

### For Root Domain (example.com)
```
Type: CNAME
Name: @
Content: your-bucket.s3-website-us-east-1.amazonaws.com
Proxy Status: Proxied (Orange Cloud)
TTL: Auto
```

### For WWW Subdomain (www.example.com)
```
Type: CNAME
Name: www
Content: your-bucket.s3-website-us-east-1.amazonaws.com
Proxy Status: Proxied (Orange Cloud)
TTL: Auto
```

## SSL/TLS Settings

### Encryption Mode
- **Recommended**: Flexible
- **Path**: SSL/TLS → Overview → Configure

### Edge Certificates
- **Always Use HTTPS**: On
- **HTTP Strict Transport Security (HSTS)**: Enable
- **Minimum TLS Version**: 1.2

## Page Rules for Caching

### Rule 1: Cache Everything
```
URL Pattern: yourdomain.com/*
Settings:
- Cache Level: Cache Everything
- Edge Cache TTL: 1 month
- Browser Cache TTL: 4 hours
```

### Rule 2: HTML Files (Short Cache)
```
URL Pattern: yourdomain.com/*.html
Settings:
- Cache Level: Cache Everything
- Edge Cache TTL: 2 hours
- Browser Cache TTL: 1 hour
```

### Rule 3: Static Assets (Long Cache)
```
URL Pattern: yourdomain.com/assets/*
Settings:
- Cache Level: Cache Everything
- Edge Cache TTL: 1 year
- Browser Cache TTL: 1 year
```

## Security Headers

### Transform Rules (Optional)
Add these response headers for better security:

```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

## Verification Steps

1. **DNS Propagation Check**:
   ```bash
   nslookup yourdomain.com
   dig yourdomain.com
   ```

2. **SSL Certificate Check**:
   ```bash
   curl -I https://yourdomain.com
   openssl s_client -connect yourdomain.com:443 -servername yourdomain.com
   ```

3. **Cloudflare Headers Check**:
   ```bash
   curl -H "Accept-Encoding: gzip" https://yourdomain.com -v | grep -i cf-
   ```

## Common Issues & Solutions

### Issue: DNS Not Resolving
- **Solution**: Wait 24-48 hours for nameserver propagation
- **Check**: Verify nameservers at domain registrar match Cloudflare

### Issue: SSL Certificate Pending
- **Solution**: Wait up to 24 hours for certificate issuance
- **Check**: Ensure domain is proxied (orange cloud) in DNS settings

### Issue: 522 Connection Timed Out
- **Solution**: Check S3 bucket endpoint is accessible
- **Verify**: Test S3 website endpoint directly

### Issue: Redirect Loop
- **Solution**: Change SSL mode from "Full" to "Flexible"
- **Reason**: S3 static hosting doesn't support SSL natively