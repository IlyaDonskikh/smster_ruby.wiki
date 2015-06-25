Instructions for Clickatell.

### Configuration
Add configuration folder and file config/initializers/smster.rb:

```ruby
Smster.configure do |config|
  config.clickatell_authorization_code = $YOUR_CODE
end
```


### Send sms
```ruby 
Sms::Clickatell.send_sms(to: $to, text: $text)
```

**Additional attributes:** 
* name (api: from)
* unicode

### Source
https://github.com/IlyaDonskikh/smster_ruby/blob/master/lib/smster/sms/clickatell.rb