# My Jekyll Blog

A minimal Jekyll blog setup for GitHub Pages with automatic deployment.

## Features

- ✅ Clean, responsive design
- ✅ Automatic GitHub Pages deployment
- ✅ Syntax highlighting for code blocks
- ✅ RSS feed support
- ✅ Sitemap generation
- ✅ Mobile-friendly layout
- ✅ SEO optimized

## Quick Start

### 1. Fork or Clone This Repository

```bash
git clone https://github.com/yourusername/yourusername.github.io.git
cd yourusername.github.io
```

### 2. Customize Your Blog

Edit the following files to personalize your blog:

- `_config.yml` - Site configuration, title, description, etc.
- `about.md` - Your about page
- `_posts/` - Add your blog posts here
- `assets/css/main.css` - Customize the styling

### 3. Add Your Content

Create new blog posts in the `_posts` directory with the following naming convention:
```
YYYY-MM-DD-post-title.md
```

Each post should start with front matter:
```yaml
---
layout: post
title: "Your Post Title"
date: 2024-01-15
author: "Your Name"
tags: [tag1, tag2]
---

Your post content here...
```

### 4. Deploy to GitHub Pages

1. Push your changes to the main branch:
   ```bash
   git add .
   git commit -m "Add my blog content"
   git push origin main
   ```

2. GitHub Actions will automatically build and deploy your site to GitHub Pages.

3. Your site will be available at `https://yourusername.github.io`

## Local Development

To run the site locally for testing:

### Prerequisites

- Ruby 3.1 or higher
- Bundler gem

### Setup

1. Install dependencies:
   ```bash
   bundle install
   ```

2. Run the development server:
   ```bash
   bundle exec jekyll serve
   ```

3. Open your browser to `http://localhost:4000`

## Project Structure

```
.
├── _config.yml          # Jekyll configuration
├── _layouts/            # HTML layouts
│   ├── default.html     # Default page layout
│   └── post.html        # Blog post layout
├── _posts/              # Blog posts (markdown files)
├── _includes/           # Reusable HTML components
├── assets/              # Static assets
│   └── css/
│       └── main.css     # Main stylesheet
├── .github/
│   └── workflows/
│       └── pages.yml    # GitHub Actions workflow
├── index.html           # Homepage
├── about.md             # About page
├── Gemfile              # Ruby dependencies
└── README.md            # This file
```

## Customization

### Changing the Theme

The blog uses a custom CSS theme. To modify the appearance:

1. Edit `assets/css/main.css` for styling changes
2. Modify `_layouts/default.html` and `_layouts/post.html` for layout changes

### Adding Pages

Create new `.md` or `.html` files in the root directory. They will automatically be included in your site navigation.

### Adding Plugins

Add Jekyll plugins to your `Gemfile` and `_config.yml`:

1. Add the gem to `Gemfile`:
   ```ruby
   gem "jekyll-plugin-name"
   ```

2. Add to `_config.yml`:
   ```yaml
   plugins:
     - jekyll-plugin-name
   ```

## GitHub Pages Setup

### Automatic Deployment

This repository includes a GitHub Actions workflow (`.github/workflows/pages.yml`) that automatically builds and deploys your Jekyll site whenever you push to the main branch.

### Manual Setup (if needed)

If you prefer to set up GitHub Pages manually:

1. Go to your repository settings
2. Navigate to the "Pages" section
3. Under "Source", select "GitHub Actions"
4. The workflow will handle the rest automatically

## Troubleshooting

### Common Issues

1. **Site not updating**: Check that GitHub Actions workflow completed successfully
2. **Styling issues**: Ensure CSS file paths are correct in your layouts
3. **Posts not appearing**: Verify front matter format and file naming convention

### Getting Help

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Jekyll Themes](https://jekyllthemes.org/)

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Feel free to submit issues and pull requests to improve this blog template!

---

Happy blogging! 🎉
