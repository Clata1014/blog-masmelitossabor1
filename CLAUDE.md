# CLAUDE.md - AI Assistant Guide for blog-masmelitossabor1

> Last Updated: 2026-01-01
> Repository: Clata1014/blog-masmelitossabor1

## 📋 Project Overview

This repository contains a static website for **Empresa Masmelitos de Corazón**, a candy/gummy manufacturing company. The site is a simple, single-page application built with vanilla HTML and styled using Tailwind CSS.

### Project Purpose
- Showcase the company's products (gummy candies)
- Provide contact information for sales
- Share business documents with stakeholders

### Tech Stack
- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (loaded via CDN)
- **Vanilla JavaScript** - Minimal scripting for dynamic year display
- **Static hosting** - No build process required

---

## 📁 Repository Structure

```
blog-masmelitossabor1/
├── index.html              # Main website file (single-page application)
├── imageneimagenes/        # Images directory (NOTE: directory name has typo)
│   └── .gitkeep           # Placeholder to track empty directory
└── CLAUDE.md              # This file
```

### Missing Directories (Referenced but Not Present)
- `imagenes/` - Correctly spelled image directory (referenced in HTML but doesn't exist)
- `Pdf/` - PDF documents directory (referenced in HTML at line 83)

### Expected Files (Referenced but Missing)
- `imagenes/RGAPXJ6CPZDR3CFUJVGMJ4QPW4.JPG` - Hero image (index.html:34)
- `imagenes/DSC2153.JPG` - Product image (index.html:51)
- `Pdf/Estudio de Tiempos con Cronometro.pdf` - Time study document (index.html:83)

---

## 🎨 Code Structure & Conventions

### HTML Structure (index.html)

The website follows a classic single-page layout:

1. **Header** (lines 22-31)
   - Company branding
   - Navigation menu with anchor links
   - Pink color scheme (#pink-500)

2. **Hero Section** (lines 33-35)
   - Full-width image banner
   - Fallback placeholder image via `onerror` handler

3. **Main Content** (lines 37-93)
   - **Quiénes Somos** (Who We Are) - lines 39-54
   - **Contacto** (Contact) - lines 56-78
   - **Documentos** (Documents) - lines 80-92

4. **Footer** (lines 96-99)
   - Copyright notice with dynamic year
   - Brand messaging

5. **Scripts** (lines 101-104)
   - Dynamic year calculation for copyright

### Styling Approach

- **Framework**: Tailwind CSS 3.x (CDN)
- **Color Palette**:
  - Primary: Pink tones (`pink-50`, `pink-500`, `pink-600`)
  - Text: Gray shades (`gray-700`, `gray-800`)
  - Accent: Red for hearts (`red-400`)

- **Custom Styles** (lines 8-18):
  - Inter font family
  - Hero image sizing (60vh)
  - Object-fit cover for images

- **Responsive Design**:
  - Mobile-first approach
  - Breakpoints: `md:` prefix for medium screens and up
  - Flexbox and Grid layouts

### JavaScript Conventions

- Minimal vanilla JavaScript
- No external dependencies
- Current implementation: Dynamic year in footer (line 103)

---

## 🔧 Development Workflows

### Branch Strategy

- **Main Branch**: (not specified - likely `main` or `master`)
- **Feature Branches**: Use `claude/` prefix (e.g., `claude/claude-md-mjw1nv9s5gu313am-vpewU`)
- **Current Working Branch**: `claude/claude-md-mjw1nv9s5gu313am-vpewU`

### Git Commit History

Recent commits:
```
e833beb - Crear carpeta imagenes
e148961 - Subir index.html
451c69a - Subir index.html
```

Commit message language: Spanish
Commit style: Descriptive, imperative mood

### Deployment

- **Type**: Static site (no build process)
- **Requirements**: Any web server or static hosting platform
- **Entry Point**: `index.html`
- **Dependencies**: None (Tailwind loaded via CDN)

---

## ⚠️ Known Issues & Technical Debt

### 1. Directory Naming Typo
- **Issue**: Directory named `imageneimagenes` (should be `imagenes`)
- **Impact**: HTML references `imagenes/` which doesn't exist
- **Location**: Root directory, referenced in index.html:34, 51
- **Resolution**: Rename directory OR update HTML references

### 2. Missing Assets
- Hero image: `imagenes/RGAPXJ6CPZDR3CFUJVGMJ4QPW4.JPG`
- Product image: `imagenes/DSC2153.JPG`
- PDF document: `Pdf/Estudio de Tiempos con Cronometro.pdf`
- **Current Behavior**: Falls back to placeholder images via `onerror` handlers

### 3. Missing Directories
- `Pdf/` directory not created
- Correct `imagenes/` directory not created

### 4. Hardcoded Contact Information
- Phone: 324567895 (index.html:65)
- Email: lolita@hotmail.com (index.html:74)
- **Note**: Update these if they're placeholder values

---

## 🤖 AI Assistant Guidelines

### When Making Changes

1. **Maintain Spanish Language**: All user-facing content is in Spanish
2. **Preserve Color Scheme**: Pink-themed branding is core to identity
3. **Keep It Simple**: This is intentionally a simple static site
4. **Test Image Paths**: Verify image references match actual file locations
5. **Responsive First**: Always test changes on mobile and desktop

### Before Modifying HTML

- Read the entire file first (it's only 108 lines)
- Preserve Tailwind utility classes
- Maintain accessibility features (alt text, semantic HTML)
- Keep fallback images for missing assets

### Before Adding Features

- **Ask yourself**: Does this need a build process? (Avoid if possible)
- **Consider**: Can this be done with Tailwind utilities?
- **Check**: Does this maintain the simple, static nature of the site?

### Common Tasks

#### Adding New Images
```bash
# 1. Resolve directory naming first
mv imageneimagenes imagenes

# 2. Add images to correct directory
cp /path/to/image.jpg imagenes/

# 3. Update HTML references if needed
```

#### Adding New Sections
- Follow existing pattern (see lines 39-54 for template)
- Use pink color scheme (`pink-600` for headings, `pink-100` for backgrounds)
- Add navigation link to header (line 26-28)
- Use consistent spacing: `mb-12 p-6 bg-white rounded-lg shadow-md`

#### Updating Content
- Contact info: Lines 65 (phone), 74 (email)
- Company description: Lines 43-48
- Document links: Lines 83-90

### File Size Considerations

- Current index.html: ~6.5KB
- Keep total page weight minimal
- Optimize images before adding (recommended: WebP format, compressed)
- Consider lazy loading for multiple images

### Testing Checklist

Before committing changes:
- [ ] Open index.html in browser (works without server)
- [ ] Test all anchor links (navigation)
- [ ] Verify responsive behavior (resize browser)
- [ ] Check image fallbacks (if images missing)
- [ ] Validate Spanish grammar/spelling
- [ ] Test external links (email mailto, PDF downloads)

---

## 📝 Content Guidelines

### Language & Tone
- **Language**: Spanish (Latin America)
- **Tone**: Warm, friendly, brand-focused
- **Voice**: First person plural ("Somos", "nuestros")

### Brand Identity
- **Company Name**: Empresa Masmelitos de Corazón
- **Tagline**: "Hecho con ❤️ para endulzar tu día"
- **Product**: Gomitas (gummy candies)
- **Value Proposition**: High quality ingredients, happiness, dopamine boost

### Terminology
- Gomitas = Gummy candies
- Masmelitos = Little marshmallows/gummies (brand name)
- Administradora de Ventas = Sales Administrator

---

## 🚀 Quick Start for AI Assistants

### Initial Analysis Checklist
```bash
# 1. Check current branch
git branch --show-current

# 2. View file structure
ls -la

# 3. Check git status
git status

# 4. Read the main file
cat index.html
```

### Common Modification Workflow
```bash
# 1. Create/checkout feature branch (if needed)
git checkout -b claude/feature-name

# 2. Make changes to index.html
# (Use Edit tool)

# 3. Test locally (if possible)
# Open index.html in browser

# 4. Commit changes
git add index.html
git commit -m "Descriptive commit message in Spanish"

# 5. Push to remote
git push -u origin claude/feature-name
```

---

## 🔍 SEO & Performance Notes

### Current SEO Status
- Title tag: ✅ Present (line 6)
- Meta viewport: ✅ Present (line 5)
- Meta description: ❌ Missing
- Semantic HTML: ✅ Good (header, main, footer, section)
- Alt text: ⚠️ Present but images missing

### Performance Considerations
- Tailwind CDN: ~70KB gzipped (acceptable for small site)
- No JavaScript dependencies
- Minimal custom JavaScript
- Image optimization needed when assets added

### Recommendations for Future
- Add meta description tag
- Consider self-hosting Tailwind CSS (if offline use needed)
- Implement image optimization workflow
- Add Open Graph tags for social sharing

---

## 📚 Resources

### Tailwind CSS Documentation
- Docs: https://tailwindcss.com/docs
- Current version: 3.x (loaded via CDN)

### Spanish Language Resources
- Ensure translations are Latin American Spanish
- Use formal "usted" forms where appropriate

### Color Reference
Tailwind Pink Palette (primary brand color):
- `pink-50`: #fdf2f8 (backgrounds)
- `pink-100`: #fce7f3 (light backgrounds)
- `pink-200`: #fbcfe8 (hover states)
- `pink-500`: #ec4899 (primary brand)
- `pink-600`: #db2777 (headings, footer)
- `pink-700`: #be185d (dark accents)

---

## 🤝 Contributing Notes

### For AI Assistants
- Always read this file before making changes
- Update this file if you discover new patterns or conventions
- Document any new issues in the "Known Issues" section
- Keep commit messages in Spanish to match existing history

### Questions to Ask User Before Major Changes
1. Should we fix the `imageneimagenes` directory name?
2. Are the contact details (phone/email) correct?
3. Do you have the actual image files to upload?
4. Is the PDF document available?
5. Do you want to add more sections to the website?

---

## 📊 Project Status

- **Current State**: Basic structure complete, missing assets
- **Ready for Production**: ❌ (missing images and PDF)
- **Needs Immediate Attention**:
  1. Fix directory naming issue
  2. Add actual image assets
  3. Add PDF document
  4. Verify contact information

---

## 🎯 Future Enhancement Ideas

Consider these improvements (discuss with user first):
- Add favicon
- Implement image gallery for products
- Add Google Analytics or privacy-friendly analytics
- Create contact form (would require backend/service)
- Add social media links
- Implement dark mode (while keeping brand identity)
- Add product catalog with prices
- Multi-language support (English)
- Add structured data (JSON-LD) for local business

---

## 📞 Support & Maintenance

### Critical Files to Protect
- `index.html` - The entire website
- `imagenes/*` - All product images (when added)
- `Pdf/*` - Business documents (when added)

### Backup Recommendations
- Git history serves as primary backup
- Consider backing up image files separately (not in git if large)
- Keep PDF documents in cloud storage

### Emergency Recovery
```bash
# Restore to last known good state
git log --oneline  # Find commit hash
git checkout <hash> index.html

# Or reset branch entirely
git reset --hard <hash>
```

---

**Remember**: This is a simple, effective static website. Keep it that way unless there's a compelling reason to add complexity.
