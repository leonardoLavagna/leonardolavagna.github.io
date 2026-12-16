A Github Pages template for academic websites. This was forked (then detached) by [Stuart Geiger](https://github.com/staeiou) from the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/), which is © 2016 Michael Rose and released under the MIT License. See LICENSE.md.

I think I've got things running smoothly and fixed some major bugs, but feel free to file issues or make pull requests if you want to improve the generic template / theme.

### Note: if you are using this repo and now get a notification about a security vulnerability, delete the Gemfile.lock file. 

# Instructions

1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
1. Fork [this repository](https://github.com/academicpages/academicpages.github.io) by clicking the "fork" button in the top right. 
1. Go to the repository's settings (rightmost item in the tabs that start with "Code", should be below "Unwatch"). Rename the repository "[your GitHub username].github.io", which will also be your website's URL.
1. Set site-wide configuration and create content & metadata (see below -- also see [this set of diffs](http://archive.is/3TPas) showing what files were changed to set up [an example site](https://getorg-testacct.github.io) for a user with the username "getorg-testacct")
1. Upload any files (like PDFs, .zip files, etc.) to the files/ directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
1. Check status by going to the repository settings, in the "GitHub pages" section
1. (Optional) Use the Jupyter notebooks or python scripts in the `markdown_generator` folder to generate markdown files for publications and talks from a TSV file.

See more info at https://academicpages.github.io/

## To run locally (not on GitHub Pages, to serve on your own computer)

Use Ruby 3.3 and Bundler. On a Mac with Homebrew Ruby 3.3, first run
`export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"` in your terminal.

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --config _config.yml,_config.dev.yml --host 127.0.0.1
```

Open <http://localhost:4000/publications/>. Jekyll rebuilds when source files
change; refresh the browser to see the result. Local gems, Bundler configuration,
lockfile, caches and `_site/` output are ignored by Git. To check the site without
starting a server, run `bundle exec jekyll build --config _config.yml,_config.dev.yml`.

### Publication figures

Each `_publications/` entry has a `figure` record containing a PNG image, a smaller
WebP thumbnail of the same figure, alt text, a short caption and image
dimensions. `source_pdf`, `source_page` and `source_figure` identify the original
paper figure. Assets live in `assets/images/publications/<paper>/`.

The publication list reads this metadata through `_includes/publication-card.html`.
An explicit `{% include publication-figure.html %}` in the publication body places
the larger figure within its description. Move that include to adjust placement.
Every list entry has the same small 4:3 frame to the left of its text, including
on mobile. Optional `figure.thumbnail_crop` metadata (`x`, `y`, `width`, `height`
in full-size image pixels) selects a meaningful subfigure using an SVG viewport.
Provide `thumbnail_alt` to describe that selection. Images retain their proportions;
complete panels are preferred over cutting through labels or plot axes.
The larger figure links to its full-size PNG, with the theme's existing
image viewer providing enlargement when JavaScript is enabled.

`_data/publication_figure_sources.json` records the source PDF hashes, page numbers,
crop coordinates and selection rationale. The supplied PDFs stay outside the
repository; only extracted figure assets are included. For a replacement, update
both derivatives from the same source crop and keep the dimensions, caption and
alt text in the publication metadata in sync. Publications without a `figure`
record still render as text entries.

### Talk illustrations

The talks archive uses the publication card styles and the same responsive 4:3
frames. Each `_talks/` entry supplies a short `excerpt`, a `materials` link
(`url` and `label`) and a `figure` with the same image, thumbnail, dimensions,
alt text and caption fields as the publications. The talk layout inserts the
figure after the description. Entries without an illustration still work.

The original talk illustrations were generated with ImageGen. They illustrate
the topics of the presentations. Store the uncropped WebP versions together
in `assets/images/talks/<talk>/` as `illustration.webp` (1448 × 1086) and
`preview.webp` (444 × 333). Use `{{ page.materials.url | relative_url }}`
in the Markdown body to keep the notes or slides link in sync with the archive.

# Changelog -- bugfixes and enhancements

There is one logistical issue with a ready-to-fork template theme like academic pages that makes it a little tricky to get bug fixes and updates to the core theme. If you fork this repository, customize it, then pull again, you'll probably get merge conflicts. If you want to save your various .yml configuration files and markdown files, you can delete the repository and fork it again. Or you can manually patch. 

To support this, all changes to the underlying code appear as a closed issue with the tag 'code change' -- get the list [here](https://github.com/academicpages/academicpages.github.io/issues?q=is%3Aclosed%20is%3Aissue%20label%3A%22code%20change%22%20). Each issue thread includes a comment linking to the single commit or a diff across multiple commits, so those with forked repositories can easily identify what they need to patch.

### Research at a glance

The Research overview at `/research/overview/` uses `_includes/research-glance.html` and a scoped stylesheet
at `assets/css/research-glance.css`. Resource and theme entries live in
`_data/research.yml`; count distinct datasets once even if they have multiple mirrors.

When adding a publication, supply `type` (`journal`, `conference`, or `preprint`),
`work_id` (a stable identifier), and `status` (`published` or `preprint`) in its front
matter. Give preprint and published versions the same `work_id`. The Research overview
counts unique works, journal entries (including dataset articles), conference
entries, and the talks collection. These describe the selection listed on the
site rather than a complete career publication total. Update theme destinations
in the data file when a more representative publication or talk becomes available.

Research is the main navigation entry. Publications (`/publications/`) and talks
(`/talks/`) retain their existing URLs and share `_includes/research-navigation.html`
with the overview. Set `research_section: true` on these pages to load their styling.
The overview is accessible by its URL only and is omitted from both navigation menus.

The main Research menu uses native `<details>` with data-driven child links.
Its dropdown opens on mouse hover, Enter/Space or Arrow Down from the keyboard,
and taps. Escape and outside clicks close it. The existing overflow menu moves
the complete Research item, including its children, on narrow screens.

Research themes and their related-work links are authored in `_data/research.yml`.
Emerging directions use an optional `status` label. The Research overview also
renders two contextual illustrations from `assets/images/research/`, with short
captions and no work links. They are artistic illustrations generated with the
built-in image tool and exported as WebP for the website. Emerging-direction
cards have no related-work links.

Research document links use `_includes/research-document-url.html` to point to
the `.html` files emitted for extensionless publication and talk permalinks. This
works on a basic static preview server as well as GitHub Pages. Research archives
and previous/next links use the same helper and stay on the current site.
Application-domain descriptions live under `applications` in `_data/research.yml`.
