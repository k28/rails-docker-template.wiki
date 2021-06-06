# Railsの勉強メモ

## エラーメッセージの日本語化

```
$ wget https://raw.githubusercontent.com/svenfuchs/rails-i18n/master/rails/locale/ja.yml -P config/locales/
```

config/initializers/locale.rb
```
Rails.application.config.i18n.default_locale = :ja
```

## Dockerでエラーになる時には

M1 Macの時にdocker buildで失敗する場合はリセットするといいかもしれない。
```
Troubleshoot > Reset to factory defaults
```