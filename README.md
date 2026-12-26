# saturnone1.github.io

[한국어](README.ko.md) · **English**

> Personal site and blog built with Jekyll and published through GitHub Pages at [saturnone1.github.io](http://saturnone1.github.io). Its subject at the time of writing was **ROS and automatic driving systems**.

![Jekyll](https://img.shields.io/badge/Jekyll-site-CC0000)
![Pages](https://img.shields.io/badge/GitHub-Pages-222)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-legacy-lightgrey)

> **Legacy.** Kept for the archive; not actively maintained.

## Structure

```mermaid
flowchart LR
  cfg[_config.yml<br/>title · URL · profile links] --> layout[_layouts/<br/>default layout · HTML compression]
  inc[_includes/<br/>profile · cv · portfolio · blog · contact · head · footer] --> layout
  assets[assets/<br/>Bootstrap-based theme: CSS · JS · images · fonts] --> layout
  layout -- "jekyll build" --> site[_site/<br/>committed output]
```

Content is edited in the section files under `_includes/`, not in the layout. `_site/` is generated output that is committed in this repository; regenerate it with `jekyll build` instead of editing it by hand.

## Quick start

```bash
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

## Requirements

Ruby with Bundler (see `Gemfile` / `Gemfile.lock`).

## License and provenance

[MIT](LICENSE). The license file credits "Jekyll themes" (2017), the origin of the Bootstrap-based theme this site started from.
