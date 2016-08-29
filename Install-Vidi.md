It is easiest to run GC2 using [Docker](https://docs.docker.com/linux/step_one/). After Docker is up and running, fetch the install, start and update scripts and run them.

Get the scripts.

    curl https://raw.githubusercontent.com/mapcentia/dockerfiles/master/scripts/get.sh | bash

Run the install script.   

    bash scripts/vidi/install.sh

Run the start script.
   
    bash scripts/vidi/start.sh  

Update Vidi source code with latest. The script will pull from Git and process html and JavaScript for production use. After updating restart Vidi by running the start script.   

    bash scripts/gc2/update.sh
    bash scripts/vidi/start.sh 

