## SSL Connections
The default app domains provided by heroku are SSL-enabled. If a user tries to reach the app using the HTTP protocol, the web browser will switch to HTTPS. 
Additionally, the application conf includes ```config.force_ssl = true``` (see Rails security guide [here](http://guides.rubyonrails.org/security.html)) such that HTTP connections are disallowed altogether. 