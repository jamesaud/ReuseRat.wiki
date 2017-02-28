There are two options to adding requirements to the project.

### If it is a pip package, add the package to requirements (requirements/whatever.txt)

Protip: install directly to your docker container before adding to requirements.txt:

> docker-compose -f dev.yml run django pip install package_name


### If it is a different linux package, add it to "compose/django/Dockerfile-dev". Then, rebuild with 

>docker-compose -f dev.yml build --no-cache

Remove your old containers with:

>docker-compose -f dev.yml rm

And start your server with:

>docker-compose -f dev.yml up

Protip: Install directly to the container first before adding it to Dockerfile-dev.

>docker-compose -f dev.yml run django apt-get install package_name

Make sure to add to the production dockerfile if it is necessary!