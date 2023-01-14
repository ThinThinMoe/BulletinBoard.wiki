# Welcome to the BulletinBoard wiki!
## --- Setup Error and Answer ------

**Error :** Webpacker::Manifest::MissingEntryError in Pages#home

`<%= javascript_pack_tag 'application', 'data-turbolinks-track': 'reload' %>`

Answer => run `bundle exec rails webpacker:install`

**Error :** `./bin/webpack-dev-server `doesn't work with rails 6

[Answer](https://github.com/rails/rails/issues/43062#issuecomment-905538937) => `yarn remove webpack-dev-server`

`yarn add webpack-dev-server@3.11.2 --exact`