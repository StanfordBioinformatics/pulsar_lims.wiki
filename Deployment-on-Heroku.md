\>heroku create pulsar-encode  
Creating ⬢ pulsar-encode... done

\>heroku addons:create heroku-postgresql:standard-0  
Creating heroku-postgresql:standard-0 on ⬢ pulsar-encode... $50/month  
The database should be available in 3-5 minutes.  
! CAUTION: The database will be empty. If upgrading, you can transfer  
!          data from another database with pg:copy.  
Use `heroku pg:wait` to track status.  
postgresql-concave-14404 is being created in the background. The app will restart when complete...  
Use heroku addons:info postgresql-concave-14404 to check creation progress  
Use heroku addons:docs heroku-postgresql to view documentation  

\>git push heroku master  