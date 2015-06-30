### Configuration
Add configuration folder and file config/initializers/smster.rb:

```ruby
Smster.configure do |config|
  config.smsru_api_id = API_KEY
end
```


### Send sms
```ruby 
Sms::Smsru.send_sms(to: $to, text: $text)
```

**Additional attributes:** 
* test

### Calc cost
```ruby 
Sms::Smsru.new(to: $to, text: $text).calc_cost
```

### Source
https://github.com/IlyaDonskikh/smster_ruby/blob/master/lib/smster/sms/clickatell.rb