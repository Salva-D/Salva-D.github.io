# Academic website

This site uses Jekyll with local layouts and one stylesheet. About is the homepage, and Research contains Publications, Talks, and Posters.

## Edit the content

- Edit `pages/about.md` for the biography and research description. Set the title and description in each page's front matter for search and browser metadata.
- Edit `_data/profile.yml` for the name, academic title, portrait, CV, and contact links used across pages. Store images under `assets/img/`, place the CV under `assets/files/`, and set `cv` to its site path, such as `/assets/files/cv.pdf`. Contact links use a `label`, a full `url` such as a `mailto:` link, and an optional `icon` of `email`, `github`, `linkedin`, or `scholar`. Other profiles use a generic link icon.
- Add publications to `_data/publications.yml` in display order. Each record has a `title`, an ordered `authors` list, and optional `venue`, `year`, `status`, `paper`, `code`, and `links` fields. Use `name` for coauthors and `is_self: true` to use `author_name` from `_data/profile.yml`. A `status` value is displayed as entered, such as `Accepted` or `In progress`. Additional links use `label` and `url`. Use full URLs or site paths for resources.
- Add events under `talks` or `posters` in `_data/presentations.yml`. Each record has a `title`, a quoted `date` in `YYYY-MM-DD` or `YYYY` form, and optional `event`, `is_self`, `presenter`, `poster`, and `links` fields. Set `is_self: true` to use `author_name` from `_data/profile.yml`, or set `presenter` to credit another speaker. Set `poster` to the PDF's site path. Additional links use `label` and `url`. Both lists are sorted newest first, with ties in YAML order.
- Add future pages in `pages/` with `layout: page` and an explicit `permalink`. Include a numeric `nav_order` to add the page to the navigation.

## Preview locally

```sh
bundle install
bundle exec jekyll serve --destination _preview/site
```

Open `http://localhost:4000/`. To check asset paths under a subpath, serve with `--baseurl /preview` and open `http://localhost:4000/preview/`.

The shared navigation and page metadata live in `_layouts/default.html`. Page layouts and research includes own the markup, and `assets/css/style.scss` defines the component styles and tokens documented in [DESIGN.md](DESIGN.md).

The Email, GitHub, and LinkedIn SVGs in `_includes/icons/` come from [Bootstrap Icons v1.13.1](https://github.com/twbs/icons/releases/tag/v1.13.1). The [MIT license](assets/licenses/bootstrap-icons.txt) accompanies the site.

The site hosts [Inter v4.1](https://github.com/rsms/inter/tree/v4.1) and the [Google Scholar icon from Simple Icons 16.40.0](https://github.com/simple-icons/simple-icons/blob/16.40.0/icons/googlescholar.svg) locally with their [Inter](assets/licenses/inter-OFL.txt) and [Simple Icons](assets/licenses/simple-icons.txt) licenses.
