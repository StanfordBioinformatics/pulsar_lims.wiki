### Creating a Heroku app
You'll need to make sure to have the most recent version of this codebase cloned on your local workstation.  
```
git clone https://github.com/nathankw/pulsar_lims.git
```
Make sure to have the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) installed on your local computer. 

A note regarding the web server that Pulsar is configured to use: This repo contains a [Procfile](https://devcenter.heroku.com/articles/ruby-default-web-server) in the top-level folder of the repo. Heroku looks for a Procfile in the app's root directory to determine what type of web server to use and how to start it up. If no Procfile is present, then the default web server used will be WEBrick, and you don't want that - it's a single-threaded process and can thus only handle one request at a time.  Pulsar LIMS is configured to use the Puma web server by default, as it contains this in its Procfile:
```
web: bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RACK_ENV:-development}
```

Now, in your terminal, navigate to the top level directory that contains your app. Then create an app space on Heroku:
```
>heroku create pulsar-encode  
Creating ⬢ pulsar-encode... done
```
 
Creating the app doesn't add your codebase yet. But it does create an empty git repo named "heroku", and you'll use this later when you do add your codebase.

The web application runs in a [dyno](https://devcenter.heroku.com/articles/dynos#dynos), what Heroku defines as a lightweight linux container, which runs on Ubuntu 16.04 (see Heroku [stacks](https://devcenter.heroku.com/articles/stack) for details). 

The default [dyno type](https://devcenter.heroku.com/articles/dyno-types#setting-dyno-type) in which your web application is the free type. This is too limiting, so go ahead and upgrade it. Below, we upgrade the dyno type to the next level up - the "hobby" type:

```
heroku dyno:type web=hobby
```

### Creating the Postgres database
New Rails apps on Heroku get a default, free Postgres add-on on the first code push. There are many different Postgres [pricing plans](https://elements.heroku.com/addons/heroku-postgresql#pricing), and the free one is pretty limited. Therefore, you'll want to scale it up. This should be done before pushing any code to Heroku - with Rails apps on Heroku, all add-ons must be specified before the first release is created.

``` 
>heroku addons:create heroku-postgresql:standard-0  
Creating heroku-postgresql:standard-0 on ⬢ pulsar-encode... $50/month  
The database should be available in 3-5 minutes.  
! CAUTION: The database will be empty. If upgrading, you can transfer  
!          data from another database with pg:copy.  
Use `heroku pg:wait` to track status.  
postgresql-concave-14404 is being created in the background. The app will restart when complete...  
Use heroku addons:info postgresql-concave-14404 to check creation progress  
Use heroku addons:docs heroku-postgresql to view documentation  
```
#### Adding your source code
Run the following command to push your codebase from the git repo that you've been using to the one that Heroku just created for you when you created the app:
```
>git push heroku master  
```
### Setting up some environment variables
Now you need to set some environment variables to instruct your Heroku app how to access your S3 Bucket. If you haven't [set up an S3 bucket](https://github.com/nathankw/pulsar_lims/wiki/Setting-up-a-S3-Bucket) for Pulsar to use for uploading some static assets uploaded by users, then now is the time to do so.  
You set environment variables with the "heroku config:set" command:

```
>heroku config:set S3_BUCKET=bucket-name AWS_ACCESS_KEY_ID=access-key AWS_SECRET_ACCESS_KEY=secret-key  
```

You can inspect the environment variables that are set in production with the "heroku config" command. Included in that output will be some that you didn't explicitly set, one of which is DATABASE_URL. This was set automatically when you enabled the Postgres addon, and it instructs your app where to find your database.

Details on Postgres database can be acquired with the ```heroku pg:info``` command, i.e.:

```
>heroku pg:info
=== DATABASE_URL
Plan:               Standard 0
Status:             Available
Data Size:          7.2 MB
Tables:             0
PG Version:         9.6.3
Connections:        2/120
Fork/Follow:        Available
Rollback:           earliest from 2017-06-05 00:37 UTC
Created:            2017-06-05 00:35 UTC
Region:             us
Maintenance:        not required
Maintenance window: Mondays 18:00 to 22:00 UTC
Add-on:             postgresql-concave-14404 
```

You can use the PostgreSQL interactive terminal with your database by using the following command:
```
heroku pg:psql
```
You must have PostgreSQL locally installed for this to work. 

### Loading the schema and seed data
Now that you have a Postgres database, you now need to load the schema and any seed data you may have. 

```
heroku run rake db:setup
```

### Opening your web app
```
heroku open
```

### Email support
Heroku uses email verification when a new user signs up. Heroku hosts several mail service addons. Pulsar expects the Mailgun addon by default to be present. Using a different one is a matter of changing some configuration variables.

####  Adding Mailgun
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

ActionMailer, the part of Rails that configures the emailing, already is setup to use these very ones. For a deeper dive into the configuration settings, see [this](https://github.com/nathankw/pulsar_lims/wiki/Setting-up-mail-with-Mailgun) wiki page. 