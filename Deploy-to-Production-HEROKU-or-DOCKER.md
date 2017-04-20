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

### Environment Variables

There are lots of environment variables and secret keys we need to inject into our application at runtime. From the heroku dashboard you can set these variables - make sure they are all set here, and stay secret!

### Heroku buildpacks & machine dependencies

Unlike our docker deployments, if we have non-python dependencies (such as an Ubuntu package), we cannot install it to the machine automatically via a Dockerfile. Heroku's solution to this is buildpacks.

Refer to: https://devcenter.heroku.com/articles/using-multiple-buildpacks-for-an-app

Currently we are using 2 buildpacks: 1 for Python, 1 for our PDF package depency 

### Point our Shopify Webhooks to the correct url

https://sell-stuff-get-paid.myshopify.com/admin/settings/notifications

Please set the webhooks accordingly. As of April 20th, 2017 we need to set:

>product/create, product/update, product/delete, order/payment

Set the url endpoint like this via the "Online Store > Notifications" tab

> https://sell.reuserat.com/shopify/

The trailing slash IS IMPORTANT. Do not forget it.

NOTE: We can automatically set these endpoints via shopify API. It would be wise to implement an automated webhook creation
