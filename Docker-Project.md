For this project, I am using Docker, NGINX as the front end, and Subversion as the back end. 

Step one is to create the Docker file. The contents of the file are below. To do this, type "nano dockerfile" and copy the contents into that new file.
# Use a base image with Ubuntu
FROM ubuntu:latest

# Install Nginx and Subversion
RUN apt-get update && \
    apt-get install -y nginx subversion libapache2-mod-svn subversion-tools

# Configure Nginx to proxy requests to Subversion
RUN rm /etc/nginx/sites-enabled/default
COPY nginx.conf /etc/nginx/sites-available/subversion
RUN ln -s /etc/nginx/sites-available/subversion /etc/nginx/sites-enabled/subversion

# Create a directory for Subversion repositories
RUN mkdir -p /var/svn/repos

# Expose Nginx HTTP port
EXPOSE 80

# Run Nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]

After we do this, we need to configure NGINX. This can be done similarly to how we created the first file. This will be the contents of the new file below:

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:3690;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}


From here, you build the docker image. To build the image, enter the following commands:

docker build -t nginx-svn .

After the image is constructed, we need to run the docker container:

docker run -d -p 80:80 nginx-svn

Next, we are going to configure the SVN repo, to do this, we need to see the Container ID. 

docker ps

Then we can create the new repo,

docker exec [enter container ID here] svnadmin create /var/svn/repos/myrepo

And that should do it!


