[![Netlify Status](https://api.netlify.com/api/v1/badges/38ae83e3-75f3-4f94-8611-283c580b9ac0/deploy-status)](https://app.netlify.com/sites/malkomich/deploys)
[![Node](https://img.shields.io/badge/Node-22-informational.svg?style=for-the-badge&logo=node.js)](https://nodejs.org/es/)
[![Jekyll](https://img.shields.io/badge/Jekyll-%3E%3D%203.8.6-informational.svg?style=for-the-badge&logo=jekyll&logoColor=critical)](https://jekyllrb.com/)
[![Jekflix](https://img.shields.io/badge/Jekflix-3.1.0-informational?style=for-the-badge&logo=github&logoColor=black)](https://github.com/thiagorossener/jekflix-template)

### Run steps

Versions: Node 22 (`.nvmrc`), Ruby 3.2 (`.ruby-version`), Yarn 1 (`yarn.lock`).

1. [Install Ruby with Dev Toolkit](https://rubyinstaller.org/downloads/) (Need permissions on Ruby installation folder)
2. *ONLY WINDOWS* - `ridk install`: Install [MSYS2](https://www.msys2.org/) if not done in previous step (Need permissions on the installation folder)
3. `yarn install --frozen-lockfile`: Install Node dependencies and Ruby gems (`preinstall` runs `bundle install`)
4. `yarn build`: Build the site. This is the command Netlify runs for every deploy preview, so run it before pushing.
5. `yarn dev`: Run the blog with live reload

### Site configuration

- Edit `src/yml/*.yml` (site, social, posts, advanced). `gulp build` generates the root `_config.yml` from them, so do not edit the root file by hand.
- `yarn build` runs `gulp build`, which also optimizes the images in `assets/img/` in place. Revert the image files you did not change before committing.

### Create new Post

1. `npm run post "Your Post Title"`
2. The new post format is `YYYY-MM-DD-your-post-title.md`
3. Configure the properties, keeping them wrapped in `---` separators:
    * **date**: The post publishing date. Format: `YYYY-MM-DD hh:mm:ss`.
    * **layout**: Default to `post` for post entries.
    * **title**: The post title.
    * **subtitle**: A subtitle to appear below the title.
    * **description**: Used in the home and category pages, in meta description tag for SEO purposes and for social media sharing.
    * **image**: Featured image shown in post reading view.
    * **optimized_image** _(Optional, Recommended)_: Social preview image (LinkedIn/Open Graph) and card image for home/category pages. Recommended size: `1200x627` (ratio `1.91:1`).
    * **category**: One category defined in `category/<category>.md`.
    * **tags**: Post keywords. Used in the home, category and tags pages, and as meta keywords for SEO purposes.
    * **author**: One author defined in `_authors/<author>.md`.
    * **paginate**: To break your post into pages. Use the divider --page-break-- where you want to break it.
4. Write the post


### Theme & dependencies

- Based on the awesome [Jekflix](https://github.com/thiagorossener/jekflix-template) theme, by [@ThiagoRossener](https://github.com/thiagorossener)
- Particles animation for index page, based on [ParticlesJS](https://github.com/VincentGarreau/particles.js)
