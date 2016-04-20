Some useful notes to get you started quickly.

## Rails integration

Integrating the Immobilienscout24 api in your rails project is simple. Add the `immobilienscout24` gem and the `omniauth-immobilienscout24` gem to your Gemfile.

```ruby
# Gemfile
gem 'immobilienscout24'
gem 'omniauth-immobilienscout24'
```

Generate an initializer in your `config/initializers` folder and setup the configuration.

```ruby
# config/initializers/immobilienscout24.rb
Immobilienscout24.configure do |config|
  config.consumer_key 'your_consumer_key'
  config.consumer_secret 'your_consumer_secret'

  config.faraday_logger = [:logger, Logger.new('log/immobilienscout24.log')] # optional
  config.sandbox = true # optional
end

# initialize the oauth setup (same file or another initializer)
configuration = Immobilienscout24.configuration
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :immobilienscout24, configuration.consumer_key, configuration.consumer_secret
end
```

In the next step you generate the controller for the oauth callback and the callback path to your routes.

```ruby
# cmdline
rails generate controller immobilienscout24

# routes.rb
get '/auth/immobilienscout24/callback', to: 'immobilienscout24#create'
```

For more information on omniauth checkout this [railscast][railscast].

[railscast]: http://railscasts.com/episodes/241-simple-omniauth

Once you have set up everything you can start making requests to the Immobilienscout24 api. Take a look at the [readme][readme] for more information on this topic.

[readme]: https://github.com/converate-consulting-group/immobilienscout24#immobilienscout24


## How to Immobilienscout24

The Immobilienscout24-API is very "special". Here is some advice to prevent you from hours of research and frustration:

### JSON and XML attribute order is *relevant*

```ruby
# bad (wrong order)
json.energy_certificate do
  # ...
end
json.apartment_type 'LOFT'

# good
json.apartment_type 'LOFT'
json.energy_certificate do
  # ...
end
```

Take a look at the [real estate min max][minmax] files for more details on the attribute order.
[minmax]: http://developerwiki.immobilienscout24.de/images/d/da/Realestate-min-max-xml.zip


### Consuming collections

```ruby
# There are multiple pictures on the estate
multiple_attachments = client.attachments(estate: 'estate_with_multiple_attachments', user: usernumber)

# There is just one picture on the estate
one_attachments = client.attachments(estate: 'estate_with_one_attachment', user: usernumber)
```

The structure of the `multiple_attachments` response is different from the `one_attachments` response although the request is the same!

