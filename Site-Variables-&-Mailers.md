### Site Variables

In an initializer, we have the following code:

```ruby
SS_CONFIG = if File.exists?("./config/site_production.yml")
    ConfigReader::EnvConfigReader.new("site_production.yml")
  else
    ConfigReader::EnvConfigReader.new("site.yml")
  end
```

On the production server, we have a file called `config/site_production.yml` which contains sensitive production files: the secret key, our gmail password, etc.  Locally, we have a `config/site.yml` file which is checked into version control - it should be enough to get the app up and running.  If you want to test emails in development, you'll need to change your `site.yml` file to match your personal or development email account/password.

### Mailers

We're using [Sidekiq](https://github.com/mperham/sidekiq) to delay our emails.  That means you need to have Sidekiq up and running to process the asynchronous email delivery.  In a new terminal window, simply do `bundle exec sidekiq` in the app directory to spawn up a Sidekiq process.

If you try to deliver mail on development and don't put a gmail username/password into `config/site.yml`, you'll get the following error:

`ArgumentError: SMTP-AUTH requested but missing user name`