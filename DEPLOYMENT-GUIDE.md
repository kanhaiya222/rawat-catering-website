# DEPLOYMENT GUIDE
## Rawat Catering Services Website

### PRE-DEPLOYMENT CHECKLIST

□ Purchase domain name (e.g., rawatcatering.com)
□ Purchase web hosting (shared hosting recommended)
□ Prepare company images for gallery
□ Update contact.php with correct email
□ Update sitemap.xml with actual domain
□ Update robots.txt with actual domain

---

## STEP-BY-STEP DEPLOYMENT

### 1. PREPARE FILES

1. **Update Domain References:**
   - Open `sitemap.xml`
   - Replace `https://yourdomain.com/` with your actual domain
   - Open `robots.txt`
   - Replace `https://yourdomain.com/` with your actual domain

2. **Verify Email Address:**
   - Open `contact.php`
   - Confirm `$to_email = "mahitabs10@gmail.com";` is correct

3. **Add Images:**
   - Create folder: `images/`
   - Add subfolders: `kitchen/`, `food-prep/`, `canteen/`
   - Add your actual photos
   - Update `gallery.html` with image paths

---

### 2. UPLOAD TO HOSTING

#### Method A: cPanel File Manager

1. Log into cPanel
2. Click "File Manager"
3. Navigate to `public_html`
4. Click "Upload"
5. Upload all files and folders
6. Ensure structure is maintained

#### Method B: FTP (FileZilla)

1. Download FileZilla (free FTP client)
2. Get FTP credentials from hosting provider:
   - Host: ftp.yourdomain.com
   - Username: your_username
   - Password: your_password
   - Port: 21

3. Connect to server
4. Navigate to `public_html` or `www` folder
5. Drag and drop all files from local to remote

---

### 3. FILE PERMISSIONS

Set proper permissions using cPanel File Manager or FTP:

**Directories:** 755
- rawat-catering/
- css/
- images/

**Files:** 644
- All .html files
- style.css
- .htaccess
- robots.txt
- sitemap.xml

**PHP Files:** 644
- contact.php

---

### 4. TEST WEBSITE

1. **Visit your domain:**
   - http://yourdomain.com
   
2. **Check all pages:**
   - Home page loads correctly
   - All navigation links work
   - Images display (if added)
   - Mobile responsive (test on phone)
   
3. **Test contact form:**
   - Fill out form
   - Submit
   - Check if email received
   - Check spam folder if not received

4. **Test WhatsApp button:**
   - Click floating WhatsApp button
   - Verify it opens WhatsApp with correct number
   - Verify message is pre-filled

5. **Check Google Maps:**
   - Verify map loads on contact page
   - Verify location is correct

---

### 5. ENABLE HTTPS (SSL Certificate)

1. **In cPanel:**
   - Look for "SSL/TLS" or "Let's Encrypt SSL"
   - Install free SSL certificate
   - Usually takes 5-10 minutes

2. **After SSL is active:**
   - Open `.htaccess` file
   - Uncomment these lines (remove the # at start):
     ```
     RewriteCond %{HTTPS} off
     RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
     ```

3. **Update sitemap.xml:**
   - Change all `http://` to `https://`

---

### 6. SUBMIT TO GOOGLE

#### Google Search Console:

1. Go to: https://search.google.com/search-console
2. Click "Add Property"
3. Enter your domain
4. Verify ownership (multiple methods available)
5. Submit sitemap:
   - Click "Sitemaps" in left menu
   - Enter: sitemap.xml
   - Click "Submit"

#### Google My Business:

1. Go to: https://www.google.com/business
2. Create business listing
3. Add business details:
   - Name: Rawat Catering Services
   - Address: 197-A/4, Subhash Nagar, Gurgaon – 122001
   - Phone: 9911102306, 8368432808
   - Website: Your domain
   - Category: Catering Service
   - FSSAI License: 10819003000154

---

### 7. TROUBLESHOOTING

**Contact form not sending emails?**

1. Check spam folder
2. Verify hosting supports PHP mail()
3. Contact hosting provider
4. Alternative solution: Use SMTP
   ```php
   // Install PHPMailer and configure with Gmail
   // Search: "PHPMailer SMTP setup tutorial"
   ```

**Website not loading?**

1. Check DNS settings (may take 24-48 hours)
2. Clear browser cache
3. Check nameservers point to hosting
4. Contact hosting support

**Images not showing?**

1. Verify images uploaded to correct folder
2. Check file permissions (644)
3. Check file paths in HTML
4. File names are case-sensitive

**WhatsApp button not working?**

1. Verify number format: 918368432808
2. Test on mobile device
3. Check for ad blockers

---

### 8. OPTIONAL ENHANCEMENTS

□ Add Google Analytics tracking code
□ Add Facebook Pixel (if running ads)
□ Create 404 error page
□ Add favicon (icon in browser tab)
□ Set up email forwarding: info@yourdomain.com
□ Create business email: contact@yourdomain.com
□ Add structured data (Schema.org markup)
□ Install caching plugin (if applicable)

---

### 9. ONGOING MAINTENANCE

**Monthly:**
- Check contact form working
- Update menu if changed
- Add new photos to gallery
- Monitor website speed

**Quarterly:**
- Review Google Analytics
- Update content if needed
- Check broken links
- Update PHP version if needed

**Annually:**
- Renew domain
- Renew hosting
- Backup website files
- Review and update SEO keywords

---

### SUPPORT RESOURCES

**Hosting Issues:**
Contact your hosting provider's support

**Website Changes:**
Edit HTML files and re-upload

**SEO Questions:**
Google Search Console Help Center

**Email Setup:**
cPanel documentation or hosting support

---

## QUICK REFERENCE

**Website Files Location:** public_html/
**Contact Email:** mahitabs10@gmail.com
**WhatsApp:** 8368432808
**FSSAI License:** 10819003000154

**Important URLs:**
- Domain: http://yourdomain.com
- Sitemap: http://yourdomain.com/sitemap.xml
- Contact Form: http://yourdomain.com/contact.html

---

**DEPLOYMENT COMPLETE!**

Your professional corporate catering website is now live and ready to attract customers!

For any customization needs, refer to the README.md file or contact a web developer.
