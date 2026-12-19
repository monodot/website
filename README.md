# monodot-co-uk

A repository for my personal blog.

To install:

```shell
bundle config set --local path vendor/bundle
bundle install
```

Then serve:

```sh
./bin/serve
```

(`bin/serve` activates the local Ruby toolchain via chruby before running
`bundle exec jekyll serve --livereload`; pass Jekyll options through if needed.)
