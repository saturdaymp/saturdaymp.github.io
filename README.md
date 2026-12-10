# Saturday Morning Productions Website

[![Sponsor](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=fe8e86)](https://github.com/sponsors/saturdaymp)

The official website for Saturday Morning Productions, built with Jekyll and hosted on GitHub Pages.  Let me know if you spot any issues, have an improvement, or any questions by opening a [Issue](https://github.com/saturdaymp/saturdaymp.github.io/issues) or [Pull Request](https://github.com/saturdaymp/saturdaymp.github.io/pulls).  This site is public so we can all learn from it!

See how this site was migrated from a Rails app to Jekyll:

https://www.youtube.com/playlist?list=PLYPcrKbLqwutOPHv6zimONxErY7ke9tWn


## About Saturday Morning Productions

Saturday Morning Productions is a software development and consulting company based in Edmonton, Alberta, Canada. Since 2009, we've been helping people ship high-quality software faster.  Feel free to contact us if you are interested in our services or have any questions!

**Contact Us:**
- Email: [support@saturdaymp.com](mailto:support@saturdaymp.com)
- Website: [https://saturdaymp.com](https://saturdaymp.com)

## Running Locally

### Using Docker (Recommended)

```bash
docker compose up app
```

### Manual Setup

Requires Ruby 3.4. Docker and the deployment workflow both use Ruby 3.4.

```bash
bundle install
bundle exec jekyll serve --livereload
```

The site will be available at:
- Website: [http://localhost:4000](http://localhost:4000)
- LiveReload: Port 35729 (automatic browser refresh on file changes)

## Project Structure

```
_includes/      Reusable HTML partials (header, footer, home page panels, buttons)
_layouts/       Page layouts (default.html)
_plugins/       Custom Jekyll plugins for the Bootstrap gem integration
_sass/          Per-page Sass partials
assets/         CSS entry points, images, and vendored Bootstrap JS
pages/          Site pages (home, about, contact)
.github/        GitHub Actions workflows and Dependabot configuration
```

## Architecture

The site uses Jekyll 4.4 with Bootstrap 5.3 loaded via a **Ruby gem** (not a CDN). Custom plugins in `_plugins/` handle the integration:
- `bootstrap_gem_path.rb` adds Bootstrap's Sass to Jekyll's load paths
- `bootstrap_js_copier.rb` copies Bootstrap JS from the gem to `assets/js/vendor/` at build time

### Adding New Pages

Create a new file in `pages/` with front matter:

```markdown
---
layout: default
title: Page Title
permalink: /page-url/
description: Page description for SEO
---

Page content here.
```

## Deployment

This website automatically deploys to GitHub Pages using GitHub Actions. The deployment workflow is triggered when:

1. Changes are pushed or merged to the `main` branch
2. Manual workflow dispatch from the Actions tab

**Deployment Process:**
1. **Build Job**: Sets up Ruby 3.4, installs dependencies via Bundler, and builds the Jekyll site
2. **Deploy Job**: Deploys the built site to GitHub Pages

The site is built using the production Jekyll environment and is available at [https://saturdaymp.github.io](https://saturdaymp.github.io).

**Note**: When adding new configuration files, documentation files, or development-related files to the repository, remember to update the `exclude` list in `_config.yml` to prevent them from being processed and published to the live site.

## Security

Found a security problem? Please don't open a public issue.  See [SECURITY.md](SECURITY.md) for how to report it privately, either through the repository's [Security tab](https://github.com/saturdaymp/saturdaymp.github.io/security) or by email.

## Contributing

Issues and pull requests are welcome.  See [CONTRIBUTING.md](CONTRIBUTING.md) for how to get set up, what to check before opening a pull request, and the conventions this site follows.

## License

Released under the [MIT License](LICENSE).
