## Tools required: Docker
### Step 1 - Install the Calibre Server
1. pull the docker using "docker pull linuxserver/calibre:latest"
2. run the container on port 8080 using "docker run -d --name calibre-server -p 8080:8080 -v /calibre/library:/config linuxserver/calibre:latest"
### Step 2 - Install the Calibre Web Client
1. 