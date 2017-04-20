If desiring to deploy on a physical machine that's not PAAS (such as an EC2 or digital ocean machine), please follow the cookiecutter "Deploy with Docker" tutorial:

 http://cookiecutter-django.readthedocs.io/en/latest/deployment-with-docker.html

Heroku instructions are also available via the cookiecutter documentation, but I will list our steps here.

### Login to Heroku

> heroku login

Use our usual username and password.

### Push to the heroku git repo

> git add -A

> git commit -m 'message'

> git push heroku master

Getting an error that Heroku is not a git remote? 

> heroku git:remote -a name_of_app

You can find "name_of_app" on heroku.com via the dashboard. Then rerun the git commands above.

Heroku should now auto deploy if there are no errors. 