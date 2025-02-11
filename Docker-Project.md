# TEST VIDEO: https://drive.google.com/file/d/14YjW63buZuvzAmvZrZHgcaLKoEx9Mg4e/view?usp=sharing

## Tools required: Docker
### Step 1 - Install the Calibre Server
1. pull the docker image using "docker pull linuxserver/calibre:latest"
2. run the container on port 8080 using "docker run -d --name calibre-server -p 8080:8080 -v /calibre/library:/config linuxserver/calibre:latest"

(config options: https://manual.calibre-ebook.com/customize.html)

### Step 2 - Install the Calibre Web Client
1. pull the docker image using "docker pull linuxserver/calibre-web:latest"
2. run the container on port 8083 using "docker run -d --name calibre-web -p 8083:8083 -v /calibre/library:/config linuxserver/calibre-web:latest"

(config options: https://docs.linuxserver.io/images/docker-calibre-web/)

### Step 3 - Install the File Browser Client
1. pull the docker image using "docker pull filebrowser/filebrowser:latest"
2. run the container on port 8083 using "docker run -d --name filebrowser -p 443:8080 -v /calibre/library:/data -v /filebrowser/config:/config

(config options: https://filebrowser.org/configuration)

### Step 4 - How to Access Each Site
To access the Calibre server, go to "(hostname):8080", default credentials is username: admin password: admin123

To access the Calibre Web Client, go to "(hostname):8083", default credentials is username: admin password: admin123

To access the File Browser, go to "(hostname):443", default credentials is username: admin password: admin

### Step 5 - Add Books to Your Server
1. Go to the File Browser service on a remote pc at "(hostname):443" and upload a .pdf or .epub file for a book you want to upload.
2. Go to the Calibre Server at "(hostname):8080" and click "add book" in the top left, the server will automatically grab metadata for you.
3. Refresh the Calibre-Web at "(hostname):8083", and now you can download/stream the book from the server!