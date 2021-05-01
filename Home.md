# Railsの勉強メモ

## エラーメッセージの日本語化

```
$ wget https://raw.githubusercontent.com/svenfuchs/rails-i18n/master/rails/locale/ja.yml -p config/locales/
```

config/initializers/locale.rb
```
Rails.application.config.i18n.default_locale = :ja
```