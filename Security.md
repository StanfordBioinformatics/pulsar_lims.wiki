## SSL Connections
The default app domains provided by heroku are SSL-enabled. If a user tries to reach the app using the HTTP protocol, the web browser will switch to HTTPS. 
Additionally, the application conf includes ```config.force_ssl = true``` [1] such that HTTP connections are disallowed altogether. 

## Encrypted Cookies
Each user session is stored in a cookie whose contents are encrypted [1]. This prevents users from being able to directly modify the session stored in the cookie. The encryption key (created with ```rake secret```) is stored in an environment variable, and referenced in ```config/initializers/secret_token.rb```.  


# References
[1] Rails security guide - http://guides.rubyonrails.org/security.html