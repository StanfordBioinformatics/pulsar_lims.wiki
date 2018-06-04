Elastic Cloud is a SaaS offering form the Elastic company which was founded in 2010 in Amsterdam. Pulsar is using Elastic Cloud to manage a cluster of Elasticsearch nodes. On the Heroku platform, enabling Elasicsearch (with Elastic Cloud to manage it) is as simple as a single command:
 
```
heroku addons:create foundelasticsearch:dachs-standard
``

Here I've selected the most basic plan. For a list of all plans, see the [Heroku documentation](https://elements.heroku.com/addons/foundelasticsearch).

At this point, I have an Elasticsearch cluster running a single node. A new configuration variable has been added by the name of FOUNDELASTICSEARCH_URL, which can be inspected as follows:

```
heroku config:get FOUNDELASTICSEARCH_URL
```  

What you'll see after running that command is a URL that points to your Elasticsearch cluster. 


heroku config:set ES_USER=elastic
heroku config:set ES_PASSWORD=${elastic_pw}
```
Get indices
```
curl -u elastic:${elastic_pw}  ${FOUNDELASTICSEARCH_URL}/_cat/indices?v
```