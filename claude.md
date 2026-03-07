# Photography Portfolio Website

## Project Overview
Static photography portfolio website with HTML, CSS, and JavaScript.

## Structure
- `index.html` - Homepage
- `about.html` - About page
- `portfolio.html` - Portfolio gallery
- `services.html` - Services offered
- `contact.html` - Contact page
- `css/style.css` - Styles
- `js/main.js` - JavaScript
- `images/` - Photography images (DSC*.jpg files)

## Domain & Hosting
- **Domain**: johnbarbeecreative.com (GoDaddy)
- **Hosting**: Netlify
- **Repository**: https://github.com/itzbarbee/photography-portfolio

## Deployment

### URLs
- **Production**: https://johnbarbeecreative.com
- **Netlify URL**: https://itzbarbee-photography.netlify.app
- **Admin**: https://app.netlify.com/projects/itzbarbee-photography

### Deploy Commands
```bash
# Deploy to production
netlify deploy --prod --dir=.

# Preview deploy (staging)
netlify deploy --dir=.
```

### DNS Configuration (GoDaddy)
| Type | Name | Value |
|------|------|-------|
| A | @ | 75.2.60.5 |
| CNAME | www | itzbarbee-photography.netlify.app |

### CI/CD
To enable automatic deploys from GitHub:
1. Go to https://app.netlify.com/projects/itzbarbee-photography/configuration/deploys
2. Link the GitHub repository
3. Pushes to `master` branch will auto-deploy
