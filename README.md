# Winter Conference website

This starter uses the [DigitaleGesellschaft Jekyll Conference theme](https://github.com/DigitaleGesellschaft/jekyll-theme-conference) as a remote theme and GitHub Actions to build and publish the site.

## First setup

1. Add the confirmed conference name, date, location, and public contact details to the pages and `_config.yml`.
2. Fill in `_data/schedule.yml`, `_data/hotels.yml`, and `_data/routes.yml` only with information checked by the organisers.
3. In the GitHub repository, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source.
4. Push a commit to the `main` branch. The workflow in `.github/workflows/pages.yml` will build and deploy the site.

## Preview locally (optional)

Install Ruby and Bundler, then from this folder run:

```sh
bundle install
bundle exec jekyll serve
```

Open the local address printed by Jekyll, usually `http://127.0.0.1:4000`. The remote theme and plugins are downloaded during the build, so the first run needs internet access.

## Main files

- `_config.yml` sets Jekyll options, loads the conference theme, and declares its required collections.
- `Gemfile` lists the GitHub Pages compatible Jekyll environment and theme plugin.
- `_data/` contains YAML lists for the programme, hotels, and transport routes.
- `index.md` and the other Markdown pages hold public website content.
- `conference.navigation` in `_config.yml` supplies the theme's responsive navigation links.
- `_layouts/info.html` wraps the content in the theme's default layout.
- `assets/css/main.scss` is the theme's custom style entry point; it loads `assets/css/custom.css`, where the responsive styling lives separately from the theme.
- `.github/workflows/pages.yml` builds the site and deploys `_site` to GitHub Pages.

Event details are intentionally marked as pending. Replace them with confirmed information before sharing the site with attendees.
