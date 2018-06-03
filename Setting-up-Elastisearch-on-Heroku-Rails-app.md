```
heroku addons:create foundelasticsearch:dachs-standard``

heroku config:set ES_USER=elastic
heroku config:set ES_PASSWORD=${elastic_pw}
```
Get indices
```
curl -u elastic:${elastic_pw}  ${FOUNDELASTICSEARCH_URL}/_cat/indices?v
```