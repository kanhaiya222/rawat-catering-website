# Rawat Catering Services - Static Website

Professional corporate catering website for Rawat Catering Services, Gurgaon.

## Folder Structure

```
rawat-catering/
│
├── index.html              # Home page
├── about.html              # About Us page
├── services.html           # Services & Menu page
├── gallery.html            # Gallery page
├── contact.html            # Contact Us page
├── contact.php             # PHP contact form handler
│
├── css/
│   └── style.css           # Main stylesheet
│
└── images/                 # Create this folder for gallery images
    ├── kitchen/
    ├── food-prep/
    └── canteen/
```

## Deployment Instructions

### Option 1: Shared Hosting (Recommended)

1. **Prepare Files:**
   - Download all files
   - Create an `images` folder
   - Add your actual kitchen, food, and canteen photos to the images folder

2. **Upload to Hosting:**
   - Connect via FTP/cPanel File Manager
   - Upload all files to `public_html` or `www` directory
   - Ensure folder structure is maintained

3. **Configure PHP Mail:**
   - Most shared hosting supports PHP mail() by default
   - If emails aren't working, contact your hosting provider
   - Alternative: Use PHPMailer with SMTP (Gmail, SendGrid, etc.)

4. **Test:**
   - Visit your domain
   - Test contact form
   - Check all links
   - Test on mobile devices

### Option 2: cPanel Hosting

1. Log into cPanel
2. Navigate to File Manager
3. Upload zip file and extract
4. Set permissions (755 for directories, 644 for files)
5. Test website

### Option 3: VPS/Dedicated Server

1. Upload files via SFTP
2. Set up Apache/Nginx web server
3. Configure PHP (version 7.4+ recommended)
4. Point domain to web directory
5. Test functionality

## Email Configuration

The contact form uses PHP's `mail()` function. If emails aren't being delivered:

1. Check spam folder
2. Verify hosting supports mail() function
3. Consider using SMTP instead:
   - Install PHPMailer via Composer
   - Configure with Gmail/SendGrid credentials
   - Update contact.php to use PHPMailer

## SEO Optimization

### Already Implemented:
- Page-specific meta titles and descriptions
- H1 tags on every page
- SEO-friendly URLs
- Mobile-responsive design
- Fast loading CSS
- Semantic HTML structure
- Alt tags for images (add when you upload images)

### Additional Recommendations:
1. **Google Search Console:**
   - Add your website
   - Submit sitemap
   - Monitor performance

2. **Google My Business:**
   - Create business listing
   - Add same NAP (Name, Address, Phone)
   - Link to website

3. **Add Images:**
   - Replace gallery placeholders with real photos
   - Optimize images (use TinyPNG or similar)
   - Use descriptive filenames: `corporate-catering-kitchen-gurgaon.jpg`

4. **Create Sitemap:**
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
     <url><loc>https://yourdomain.com/</loc><priority>1.0</priority></url>
     <url><loc>https://yourdomain.com/about.html</loc><priority>0.8</priority></url>
     <url><loc>https://yourdomain.com/services.html</loc><priority>0.9</priority></url>
     <url><loc>https://yourdomain.com/gallery.html</loc><priority>0.7</priority></url>
     <url><loc>https://yourdomain.com/contact.html</loc><priority>0.8</priority></url>
   </urlset>
   ```

5. **Add robots.txt:**
   ```
   User-agent: *
   Allow: /
   Sitemap: https://yourdomain.com/sitemap.xml
   ```

## Browser Compatibility

Tested and compatible with:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Mobile Responsive

The website is fully responsive with breakpoints:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

## Features

✅ SEO-optimized HTML structure
✅ Mobile-responsive design
✅ WhatsApp floating button
✅ Contact form with PHP
✅ Google Maps integration
✅ Fast loading
✅ No external frameworks
✅ FSSAI license prominently displayed
✅ Location-specific SEO keywords

## Support

For customization or issues:
- Review HTML/CSS comments
- Check browser console for errors
- Verify PHP version (7.4+ recommended)
- Contact your hosting provider for server issues

## License

This website is created for Rawat Catering Services.
All content and branding © 2025 Rawat Catering Services.

---

**Ready to Deploy!**

Simply upload all files to your web hosting and you're live!
