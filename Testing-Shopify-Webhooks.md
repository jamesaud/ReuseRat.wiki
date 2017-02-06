Login to the shopify page, go to settings, notifications, webhooks.

download ngrok to funnel requests to your local machine https://dashboard.ngrok.com/get-started

Point ngrok to your localhost:8000 (or wherever your local django server is) with:

>./ngrok http localhost:8000

Then, check the ngrok.io outputted in terminal:

http://2ebc754c.ngrok.io (something like this) 

Check the url in your browser to verify it works.

Add to shopify webhooks from the 1st step, but add the proper url routing:

http://2ebc754c.ngrok.io/shopify/webhook

Use the ngrok GUI at:

http://localhost:4040/