## Summary 
Heroku uses email verification when a new user signs up. Heroku hosts several mail service addons. Pulsar expects the Mailgun addon by default to be present. Using a different one is a matter of changing some configuration variables.
Pulsar uses email to send new users a confirmation token before their account can be activated. The Devise Rails engine handles all of this for us behind the scenes since the "confirmable" module from Devise is in use. Devise is a modular Rails engine (installed as a gem), meaning that it contains its own controllers and views. When building an app that uses devise, the developer picks and chooses which modules to incorporate, and "confirmable" is one of them used within Pulsar.

In order for an email to actually be sent out though, one must specify a mail service to use. Puslar is configured to use Mailgun in the production and development environments, and fortunately Heroku hosts Mailgun as an addon. 

## Adding the Mailgun configuration
You'll be editing the config/environments/production.rb and config/environments/development.rb files. This is where we let ActionMailer know how to send an email, such as the email service server, port, API credentials, etc. Go ahead and open up production.rb and insert the following at the top, but after the line that reads ```Pulsar::Application.configure do```:

###  Adding Mailgun
We'll add the starter plan (see plan details [here](https://elements.heroku.com/addons/mailgun)), which is free.
```
heroku addons:create mailgun:starter
```
This will automatically set up several MAILGUN_* environment variables, including  
+ MAILGUN_API_KEY
+ MAILGUN_DOMAIN
+ MAILGUN_PUBLIC_KEY
+ MAILGUN_SMTP_LOGIN
+ MAILGUN_SMTP_PASSWORD
+ MAILGUN_SMTP_PORT
+ MAILGUN_SMTP_SERVER     

ActionMailer, the part of Rails that configures the emailing, already is setup to use these very ones. For a deeper dive into the configuration settings, see [this](https://github.com/nathankw/pulsar_lims/wiki/Setting-up-mail-with-Mailgun) wiki page. Also, 

```
    ActionMailer::Base.delivery_method = :smtp

    host = "pulsar-encode.herokuapp.com"

    ActionMailer::Base.smtp_settings = { 
      port: ENV['MAILGUN_SMTP_PORT'],
      address: ENV['MAILGUN_SMTP_SERVER'],
      user_name: ENV['MAILGUN_SMTP_LOGIN'],
      password: ENV['MAILGUN_SMTP_PASSWORD'],
      domain: host,
      authentication: :plain,
    }   

    #specify default URL for links that are sent in the emails (i.e confirmation email)
    config.action_mailer.default_url_options = { 
    host: host
    }
```
Notice the MAILGUN_* environment variables. When adding the Heroku Mailgun addon as described here, these environment variables are automatically set, so all you need to do is refer to them as done here.   
  
Next, do the same for development.rb, with one change: Update the line that reads ```host = "pulsar-encode.herokuapp.com"``` to be ```host = "localhost:5000"```.  This setting is appropriate if you working in your development environment locally while using the Puma web server (running on port 5000 by default). 

### Emails may or may not send in development mode
If your Mailgun plan is the _Starter_ one, then you only get one domain you can send emails from (see Mailgun plan details [here](https://elements.heroku.com/addons/mailgun)). That domain was set to the root URL of your Heroku app when you added Mailgun. Thus, you won't be able to send emails using Mailgun when running the development since the domain is now set to localhost. Two suggestions you can use to get around that:
1. Upgrade your Mailgun plan. Starting with the _Basic_ plan you get the multiple domains per account perk.
2. Parse the URL out of your development log file. Before an email is supposed to be sent out, ActionMailer logs its intentions to the log files. There, you'll find the confirmation link that was generated and would have been sent to the user. For example, in development.log you'll find something like  
```
...
<p><a href="http://localhost/users/confirmation?confirmation_token=xt1vbzoca_EnH2cKH_AZ">Confirm my account</a></p>
...
``` 
Thus, when working locally in development you can look for the link in the log file and copy and paste it into your browser. 