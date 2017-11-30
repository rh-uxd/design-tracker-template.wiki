# Installing Locally

When installing the Design Tracker locally, you will need to first meet all of the [dependency](https://github.com/rh-uxd/design-tracker-template/wiki/Dependencies) requirements, but also follow the below instructions.

1. Download or Fork this repository
1. Run `npm initialize`
    * commands run as part of this script:
      - `gem install bundler`
      - `bundle install`
      - `npm install`
      - `gulp`
      - `jekyll build`
    * if `jekyll build` errors, run `bundle exec jekyll build`
1. Run `jekyll serve`
    * [http://localhost:4000](http://localhost:4000)