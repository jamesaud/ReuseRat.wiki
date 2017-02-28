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



### Quick installation for development testing:

'Open up the 'compose/django/dockerfile-dev' file.

On the line before "WORKDIR /app", add your command you would like to install, for example:

"RUN pip install django-private-chat"

<a href="https://ibb.co/kSQhbF"><img src="https://image.ibb.co/cy98GF/dockerfile.png" alt="dockerfile" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>upload photo</a><br />

Always pre-append your command with 'RUN'.

Now, in the project folder, in your terminal run:

docker-compose -f dev.yml up --build django

This will run the server, but first will rebuild the django app to include the new dependencies.

When you are finished testing, delete the RUN command and put the requirement in requirements.txt

Protip: Install directly to the container first before adding it to Dockerfile-dev.

>docker-compose -f dev.yml run django apt-get install package_name

Make sure to add to the production dockerfile if it is necessary!
