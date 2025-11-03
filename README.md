# Probiotic Health Hub - Static Website

A complete, static HTML/CSS/JavaScript affiliate website for probiotic products. Ready to upload to any traditional web hosting (Apache/Nginx) via FTP or cPanel.

## 📁 Directory Structure

```
probiotic_static_site/
├── index.html              # Homepage
├── products.html           # Products catalog page
├── product.html            # Product detail page
├── blog.html               # Blog listing page
├── blog-post.html          # Blog post detail page
├── about.html              # About page
├── robots.txt              # SEO robots file
├── sitemap.xml             # XML sitemap
├── README.md               # This file
├── css/
│   └── style.css           # Global styles (all pages)
├── js/
│   └── app.js              # Main JavaScript app
└── data/
    ├── products.json       # Products data
    └── blog.json           # Blog posts data
```

## 🚀 Quick Start

### 1. Download Files
Download all files from the project directory.

### 2. Update Configuration
Before uploading, edit these files:

**sitemap.xml** - Replace `yourdomain.com` with your actual domain:
```xml
<loc>https://yourdomain.com/</loc>
```

**data/products.json** - Update affiliate links:
- Change Amazon links to your affiliate links
- Update product images if needed
- Modify prices and descriptions

**data/blog.json** - Update blog content:
- Change author names
- Update blog images
- Modify content as needed

### 3. Upload to Server

#### Via FTP:
1. Connect to your FTP server
2. Navigate to `public_html` folder
3. Upload all files maintaining the directory structure
4. Ensure files are readable (permissions 644 for files, 755 for folders)

#### Via cPanel File Manager:
1. Log in to cPanel
2. Open File Manager
3. Navigate to `public_html`
4. Upload files (drag & drop or upload button)
5. Extract if uploaded as ZIP

#### Via cPanel Backup/Restore:
1. Create a ZIP file with all contents
2. Upload via cPanel > Backup > Restore
3. Or use cPanel > File Manager to extract

### 4. Test Website
Visit your domain to verify all pages load correctly:
- Homepage
- Products page
- Individual product pages
- Blog listing
- Blog posts
- About page

## 📊 Data Management

### Adding Products
Edit `data/products.json` and add a new object:

```json
{
  "id": 7,
  "name": "Product Name",
  "slug": "product-slug",
  "description": "Short description",
  "longDescription": "Long description",
  "image": "https://image-url.jpg",
  "category": "Category Name",
  "price": 2999,
  "priceDisplay": "$29.99",
  "strains": ["Strain 1", "Strain 2"],
  "cfu": "50 Billion CFU",
  "benefits": ["Benefit 1", "Benefit 2"],
  "affiliateLink": "https://affiliate-link.com",
  "affiliateNetwork": "Amazon",
  "rating": 4.8,
  "reviewCount": 245,
  "featured": true,
  "active": true
}
```

### Adding Blog Posts
Edit `data/blog.json` and add a new object:

```json
{
  "id": 4,
  "title": "Article Title",
  "slug": "article-slug",
  "excerpt": "Short excerpt",
  "content": "<h1>Title</h1><p>Content with HTML</p>",
  "image": "https://image-url.jpg",
  "category": "Category",
  "author": "Author Name",
  "published": true,
  "featured": true,
  "publishedAt": "2024-11-03"
}
```

## 🎨 Customization

### Colors
Edit `css/style.css` and update the CSS variables in `:root`:

```css
:root {
  --primary: #1e5a96;        /* Main blue */
  --accent: #0ea5e9;         /* Light blue */
  --foreground: #1f2937;     /* Text color */
  --background: #ffffff;     /* Background */
}
```

### Fonts
Update the Google Fonts link in each HTML file:

```html
<link href="https://fonts.googleapis.com/css2?family=Your+Font:wght@400;700&display=swap" rel="stylesheet">
```

### Newsletter Integration
The newsletter form currently shows a success message. To integrate with a service:

1. **Formspree** (Free, email-based):
   - Go to formspree.io
   - Create a form
   - Update form action in HTML

2. **Mailchimp** (Free, email list):
   - Create audience in Mailchimp
   - Get embed code
   - Replace newsletter form HTML

3. **EmailJS** (Free, JavaScript-based):
   - Set up at emailjs.com
   - Add API keys to `js/app.js`

## 📱 Mobile Responsive
The website is fully responsive and tested on:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

## ⚡ Performance Tips

1. **Optimize Images**: Compress images before uploading
   - Use tools like TinyPNG or ImageOptim
   - Keep images under 500KB each

2. **Enable Gzip**: Ask your hosting provider to enable Gzip compression

3. **Cache Headers**: Add to `.htaccess` (if using Apache):
```apache
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType text/css "access plus 1 year"
  ExpiresByType text/javascript "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
</IfModule>
```

## 🔍 SEO Optimization

### Already Included:
- ✅ Meta tags and descriptions
- ✅ Open Graph tags
- ✅ robots.txt file
- ✅ sitemap.xml
- ✅ Responsive design
- ✅ Fast loading

### To Improve Further:
1. Update meta descriptions for each page
2. Add more blog content
3. Build backlinks to your site
4. Use Google Search Console
5. Monitor rankings with SEO tools

## 🛠️ Troubleshooting

### Pages Not Loading
- Check file permissions (644 for files)
- Verify all files are uploaded
- Check browser console for errors (F12)

### Images Not Showing
- Verify image URLs are correct
- Check image file permissions
- Ensure images are accessible

### Links Not Working
- Check file names match (case-sensitive on Linux)
- Verify HTML file names: index.html, products.html, etc.
- Test links in different browsers

### Newsletter Not Working
- Integrate with Formspree or Mailchimp
- Check form submission in browser console
- Verify email service credentials

## 📧 Support & Updates

To add new features or modify the site:
1. Edit the JSON data files
2. Update HTML/CSS as needed
3. Test locally in a browser
4. Upload updated files via FTP/cPanel

## 📄 License

This website template is provided as-is for your use. Modify and customize as needed for your business.

## 🎯 Next Steps

1. ✅ Upload all files to your server
2. ✅ Update domain in sitemap.xml
3. ✅ Customize colors and branding
4. ✅ Add your affiliate links
5. ✅ Set up newsletter service
6. ✅ Submit sitemap to Google Search Console
7. ✅ Monitor analytics and conversions

---

**Built with:** HTML5, CSS3, Vanilla JavaScript
**Hosting:** Apache/Nginx (any traditional web host)
**Last Updated:** November 3, 2024
