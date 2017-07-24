## Overview 
Heroku uses email verification when a new user signs up. Heroku hosts several mail service addons. Pulsar expects the Mailgun addon by default to be in use, however, any other mail service addon can be preferentially selected, in which case some mailer configuration variables need to be changed.

The [Devise](https://github.com/plataformatec/devise) Rails engine handles the logic to send out an email for us behind the scenes when a user signs up and verify new users, since the "confirmable" module from Devise is in use. Devise is a modular Rails engine (installed as a gem), meaning that it contains its own controllers and views. When building an app that uses devise, the developer picks and chooses which modules to incorporate, and "confirmable" is one of them used within Pulsar.

In order for an email to actually be sent out though, one must specify a mail service to use. Puslar is configured to use [Mailgun](https://elements.heroku.com/addons/mailgun) in the production and development environments, which Heroku hosts as an addon. So the first thing to do is install the addon. 

### Installing the Mailgun addon
We'll select the starter plan (see plan details [here](https://elements.heroku.com/addons/mailgun)), which is free.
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

ActionMailer, the layer of Rails that wraps around email logic, already is setup to use these very ones. Before your application can start sending out emails, however, you'll need to update a couple of configuration lines.
 
### A closer look at email configuration in Pulsar

ActionMailer has been configured to use Mailgun in both production and development enviornments via settings in the files config/environments/production.rb and config/environments/development.rb. This is where we let ActionMailer know how to send an email by employing the environment variables that Heroku automatically sets for Mailgun when added, as listed earlier.  In production.rb, the relevant code block is:

```
    ActionMailer::Base.delivery_method = :smtp

    host = ENV["APP_HOST_NAME"]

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
Note that for the _host_ setting, we refer to the environment variable APP_HOST_NAME. If you haven't yet defined this, you should go ahead and do so, for example ```heroku config:set APP_HOST_NAME=pulsar-encode.herokuapp.com```. Change the definition of host to be equal to the domain name of your Heroku application by changing the part that says "pulsar-encode" to whatever app name you chose on Heroku. Then, in development.rb, set the host value to ```host = "localhost:5000"```.  This setting is appropriate if you working in your development environment locally. The port is set to 5000 since Pulsar is setup to use the Puma web server in both production and development environments. 

### Emails may or may not send in development mode
If your Mailgun plan is the _Starter_ one, then you're only allotted one domain from which you can send emails (see Mailgun plan details [here](https://elements.heroku.com/addons/mailgun)). That domain was set to the root URI of your Heroku app when you added Mailgun. Thus, you won't be able to send emails using Mailgun when running in development since the domain is now set to localhost. Two suggestions you can use to get around that:
1. Upgrade your Mailgun plan. Starting with the _Basic_ plan you get the multiple domains per account perk. You can upgrade your plan through the Heroku Dashboard, or via the Heroku CLI using the ```heroku addons:upgrade``` command. 
2. Parse the URL out of your development log file. Before an email is supposed to be sent out, ActionMailer logs its intentions to the log files. There, you'll find the confirmation link that was generated and would have been sent to the user. For example, in development.log you'll find something like  
```
...
<p><a href="http://localhost/users/confirmation?confirmation_token=xt1vbzoca_EnH2cKH_AZ">Confirm my account</a></p>
...
``` 
Thus, when working locally in development you can look for the link in the development log file and copy and paste it into your web browser. 