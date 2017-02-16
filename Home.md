Welcome to the WebService wiki!
# Docker
docker run -d -v /home/jupyter/retkowski:/home/retkowski -v nltk_data:/opt/nltk_data -v conda:/opt/conda --name connexion -p 5555:8080 bomberus/webservice-rest:v2 app.py


# To Create DB
```sh
$ python manage.py db init
$ python manage.py db migrate
$ python manage.py db upgrade
```

# To start Flask
`python app.py`

# Urls
* [API-Docs](http://localhost:5000/apidocs/index.html)
* [Swagger-JSON-Specs](http://localhost:5000/spec)