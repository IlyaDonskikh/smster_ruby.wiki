### Configuration
Add configuration file config/initializers/smster.rb:

```ruby
Smster.configure do |config|
  config.nexmo_key = API_KEY
  config.nexmo_sekret = API_SECRET
end
```


### Send sms
```ruby 
Sms::Nexmo.send_sms(to: $to, text: $text, name: $name) # name (api: from)
```

### Source
https://github.com/IlyaDonskikh/smster_ruby/blob/master/lib/smster/sms/nexmo.rb