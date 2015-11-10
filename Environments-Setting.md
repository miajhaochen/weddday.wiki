####建立 config/secure.yml Sample
```ruby
defaults: &defaults
  facebook_app_id: ""
  facebook_secret: ""

  mailer:
    username: ""
    password: ""

development:
  <<: *defaults

production:
  <<: *defaults
```