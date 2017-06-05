```
>heroku create pulsar-encode  
Creating ⬢ pulsar-encode... done

>heroku addons:create heroku-postgresql:standard-0  
Creating heroku-postgresql:standard-0 on ⬢ pulsar-encode... $50/month  
The database should be available in 3-5 minutes.  
! CAUTION: The database will be empty. If upgrading, you can transfer  
!          data from another database with pg:copy.  
Use `heroku pg:wait` to track status.  
postgresql-concave-14404 is being created in the background. The app will restart when complete...  
Use heroku addons:info postgresql-concave-14404 to check creation progress  
Use heroku addons:docs heroku-postgresql to view documentation  

>git push heroku master  
```
Now you need to set some environment variables to instruct your Heroku app how to access your S3 Bucket. You set environment variables with the "heroku config:set" command:

```
>heroku config:set S3_BUCKET=bucket-name AWS_ACCESS_KEY_ID=access-key AWS_SECRET_ACCESS_KEY=secret-key  
```

You can inspect the environment variables that are set in production with the "heroku config" command. Included in that output will be some that you didn't explicitly set, one of which is DATABASE_URL. This was set automatically when you enabled the Postgres addon, and it instructs your app how where to find your database.

The web application runs in a [dyno](https://devcenter.heroku.com/articles/dynos#dynos), what Heroku defines as a lightweight linux container, that runs on Ubuntu 16.04 (see Heroku [stacks](https://devcenter.heroku.com/articles/stack) for details). 