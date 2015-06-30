### Configuration
Add configuration file config/initializers/smster.rb:

```ruby
Smster.configure do |config|
  config.smsru_uslugi_login = API_LOGIN
  config.smsru_uslugi_pwd = API_PASSWORD
end
```

### Send sms
```ruby 
Sms::SmsUslugi.send_sms(to: $to, text: $text)
```

**Additional attributes:** 
* onlydelivery
* use_alfasource
* flash
* date_time_send
* discount_id
* name (api: source)

### Calc cost
```ruby 
Sms::Smsru.new(to: $to, text: $text).calc_cost
```

### Source
https://github.com/IlyaDonskikh/smster_ruby/blob/master/lib/smster/sms/sms_uslugi.rb