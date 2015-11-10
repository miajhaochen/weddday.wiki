####建立 config/secure.yml Sample  
######app_id, secret跟我要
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