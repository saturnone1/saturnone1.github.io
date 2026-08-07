# saturnone1.github.io

Personal site and blog, built with Jekyll and published through GitHub Pages at
[saturnone1.github.io](http://saturnone1.github.io).

Its subject at the time of writing was **ROS and automatic driving systems**.

> **Legacy.** Kept for the archive; not actively maintained.

## Structure

```text
_config.yml      site title, URL, profile and social links
_includes/       page sections — profile, cv, portfolio, blog, contact, head, footer
_layouts/        default page layout and HTML compression
assets/          CSS, JS and images (Bootstrap-based theme with colour variants)
_site/           Jekyll build output, committed here
```

Content is edited by changing the section files under `_includes/`, not by editing the
layout.

## Running locally

```bash
bundle install
bundle exec jekyll serve
```

The site is then served at `http://localhost:4000`.

Note that `_site/` is generated output and is committed in this repository — regenerate it
with `jekyll build` rather than editing it by hand.
