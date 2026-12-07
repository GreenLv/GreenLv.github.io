# Gerui Lv’s Homepage

This repository contains the Jekyll source for my personal academic website at [greenlv.github.io](https://greenlv.github.io/).

- [Home](https://greenlv.github.io/) introduces my research and the Network Architecture and System Research Group (NASG), with recent news, projects, and selected publications.
- [Publications](https://greenlv.github.io/publications/) lists my publications by research area.
- [CV](https://greenlv.github.io/cv/) covers my education, awards, patents, standards and drafts, and academic service.
- [Blogs](https://greenlv.github.io/blogs/) collects my English technical articles and links to their Chinese originals.

## Preview locally

The local build works on macOS with Ruby 2.6.10 and Bundler 1.17.2.
Use the Bundler version listed in [`Gemfile.lock`](Gemfile.lock).
In a fresh checkout, install dependencies into the repository’s local bundle.

```sh
bundle config --local path vendor/bundle
bundle install
```

From the repository root, start Jekyll with the development configuration.

```sh
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```

Open [localhost:4000](http://localhost:4000/) once Jekyll starts serving.
On later runs, reuse `vendor/bundle/` and run `bundle check` to check for missing dependencies.
Restart the preview after changing Jekyll configuration.

## Edit the site

| To update | Edit |
| --- | --- |
| Homepage or selected publications | [`_pages/about.md`](_pages/about.md) |
| Recent news | [`_data/news.yml`](_data/news.yml) |
| Full publication list | [`_pages/publications.md`](_pages/publications.md) |
| Curriculum vitae | [`_pages/cv.md`](_pages/cv.md) |
| English articles and their index | [`_posts/`](_posts/) and [`_pages/blogs.md`](_pages/blogs.md) |
| Site metadata and navigation | [`_config.yml`](_config.yml) and [`_data/navigation.yml`](_data/navigation.yml) |

Run `bundle exec jekyll build` for a production build. Jekyll writes the generated site to `_site/`.
GitHub Pages publishes the site from `master`. The footer’s **Last updated** date reflects the Jekyll build date.

See [`AGENTS.md`](AGENTS.md) for editing and validation guidance and [`LICENSE`](LICENSE) for the site code’s license and copyright notice.
