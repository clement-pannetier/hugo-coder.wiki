# Quick Start

To start using `hugo-coder`:

1. Add the repository into your Hugo Project repository as a submodule, `git submodule add https://github.com/luizdepra/hugo-coder.git themes/coder`.
2. Configure your `config.toml`. You can either use the [this minimal configuration](Configurations#complete-example) as a base, or look for a complete explanation about all configurations [here](Configurations). The [`config.toml`](https://github.com/luizdepra/hugo-coder/blob/master/exampleSite/config.toml) inside the [exampleSite](https://github.com/luizdepra/hugo-coder/tree/master/exampleSite) directory is also a good reference.
3. Build your site with `hugo server` and see the result at `http://localhost:1313/`.

If you just want to test this theme, go to [this page](https://themes.gohugo.io/theme/hugo-coder/).

You can also clone or download it and run these commands:

```bash
  git clone https://github.com/luizdepra/hugo-coder.git

  cd hugo-coder/exampleSite/

  hugo server -t ../..

```

You will see the result at [http://localhost:1313/](http://localhost:1313/).

> These last two methods don't use the same content directory, the first one leads to 404 pages for some pages. More info [here](https://github.com/gohugoio/hugoThemes#adding-a-theme-to-the-list).
