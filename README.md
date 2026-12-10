# Carlo Micieli's Personal Site

This repository contains the source for [carlo::to_blog()](https://carlomicieli.github.io),
a personal blog and portfolio built with [Zola](https://www.getzola.org/) and the
[Tabi](https://github.com/welpo/tabi) theme.

## Local development

Install Zola, then run the development server:

```sh
zola serve
```

The site is available at `http://127.0.0.1:1111/` by default.

## Build

Generate the static site into the `public/` directory:

```sh
zola build
```

## Deployment

The site is automatically deployed to GitHub Pages when changes are pushed to the
`main` branch. The deployment workflow is defined in
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

## License

This project is licensed under the [Creative Commons Attribution 4.0
International License](https://creativecommons.org/licenses/by/4.0/). See
[LICENSE](LICENSE) for the full text.
