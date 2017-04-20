We want to be able to hook up Pycharm with our Python interpreter that's installed in our docker container. Otherwise, we miss out on code completion and other goodies.

In the 'docs/pycharm/images' folder, you'll find detailed instructions on how to configure your interpreter in Pycharm.



OUT OF DATE WITH LATEST PYCHARM UPDATE - YOU DON'T NEED SOCAT

However, one extra step is needed. Pycharm has a bug where it won't recognize native docker for Mac, so we have to set up a 'fake' tcp address for Docker. We'll use a tool called 'socat' to do this.

> brew install socat

> socat -d -d TCP-L:8099,fork UNIX:/var/run/docker.sock

Look at '1.png'. The 'API_URL' will be what we assigned the docker daemon using Socat, 'tcp://localhost:8099'.

One last thing. Ignore '5.png' and keep the service name as 'django'. A bug with cookie cutter django causes the pycharm docker container to crash on startup.

Finish the instructions and you should be good to go now!