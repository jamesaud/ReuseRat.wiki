Using digital ocean and configuring with the instructions on the mailgun website can be tricky. A good guide is at:

https://medium.com/@a4word/setting-up-mailgun-on-digital-ocean-bd7d74e501f0#.m79ix3oxc

Populate the .env file with variables like:
DJANGO_MAILGUN_API_KEY=key-23456623523
DJANGO_SERVER_EMAIL=email@gmail.com
MAILGUN_SENDER_DOMAIN=mg.reuserat.com