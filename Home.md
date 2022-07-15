## Django How to

Quick install guide

### Install python 3.8,3.9 or 3.10
```
sudo apt upgrade
sudo apt update
sudo apt install -y xz-utils
sudo apt install -y build-essential
sudo apt install -y libssl-dev
sudo apt install -y libsqlite3-dev
sudo apt install -y zlib1g-dev
sudo apt install -y libffi-dev
mkdir ~/python_src
wget https://www.python.org/ftp/python/3.9.9/Python-3.9.9.tar.xz
tar xf Python-3.9.9.tar.xz 
cd Python-3.9.9
./configure --enable-shared --prefix=/home/wsgi/Python-3.9.9 --with-ensurepip=install --enable-optimizations
make
make install

vim ~/.bashrc
export PATH=/home/wsgi/Python-3.9.9/bin:$PATH
export LD_LIBRARY_PATH=/home/wsgi/Python-3.9.9/lib
export LD_RUN_PATH=/home/wsgi/Python-3.9.9/lib
```

### Install Apache and mod_wsgi for Production
To be ...}

### Install databindings
`If you’re using PostgreSQL, you’ll need the psycopg2 package. Refer to the PostgreSQL notes for further details.`
`If you’re using MySQL or MariaDB, you’ll need a DB API driver like mysqlclient. See notes for the MySQL backend for details.`
`If you’re using SQLite you might want to read the SQLite backend notes.`
`If you’re using Oracle, you’ll need a copy of cx_Oracle, but please read the notes for the Oracle backend for details regarding supported versions of both Oracle and cx_Oracle.`
`If you’re using an unofficial 3rd party backend, please consult the documentation provided for any additional requirements.`


### Install Docker 
[[here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04-es)]


### Clone the repository to your local machine.
git clone https://github.com/jordy33/django-markdown-editor.git

### Create a Python virtual environment:
```
cd django-markdown-editor/
python3 -m venv venv
echo venv/ >> .gitignore
echo martor >> requirements.txt
echo gunicorn >> requirements.txt
pip install -r requirements.txt
```


- And start the development server, you can visit your application at http://127.0.0.1:8000:
```
cd martor_demo
python manage.py runserver 0.0.0.0:8000
```
Note:
```
You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
```

Django uses the standard [Unittest](https://docs.python.org/3/library/unittest.html) library, 
so we can get on writing tests right away.

Create a file called app/testPosts.py:
```
cd django-markdown-editor/martor_demo
python3 manage.py test
```

Another tests that Django supplies are the [deployment checklists](https://docs.djangoproject.com/en/3.0/howto/deployment/checklist/). These are scripts that check for potentially dangerous security settings.

```
python manage.py check --deploy
```

### Continuous Integration

Deploy using docker

Docker Commands:

Virtual Machine Info:
```
docker info
```

Docker pull: used to pull from docker hub
```
docker pull ubuntu:20.04
```
 
Docker push: To push an image to Docker Hub, you must first name your local image using your Docker Hub username and the repository name that you created through Docker Hub on the web.

Docker image: 
An image is comparable to a snapshot in virtual machine (VM) environments
```
docker image ls -a
```

Docker run an image
```
docker run -it -p 80:80 <image ID>
```

The 'docker ps' is a Docker command to list the running containers by default
```
docker ps -a
```

Stop a container:
```
docker stop <container id>
```

Start a container:
```
docker start <container id>
```
Kill a container:
```
docker kill <container id>
```

Remove a container:
```
docker rm <container id>
```

Docker commit
```
docker commit <container id> python39
```

Open Terminal of a running container:

docker exec -it <container> bash

Create a Dockerfile with vim:
```
FROM ubuntu:20.04
MAINTAINER JorgeMacias
ENV DEBIAN_FRONTEND="noninteractive"
ENV TZ="America/Mexico_City"
RUN apt update
RUN apt -y install tzdata
RUN ln -fs /usr/share/zoneinfo/America/Mexico_City /etc/localtime
RUN apt --no-install-recommends -y install python3.9
RUN apt -y install python3.9-venv
RUN apt -y install git
RUN cd /home
RUN git clone https://github.com/jordy33/django-markdown-editor.git /home/django-markdown-editor
RUN ls /home
RUN echo martor >> /home/django-markdown-editor/requirements.txt
RUN echo gunicorn >> /home/django-markdown-editor/requirements.txt
RUN python3.9 -m venv /home/django-markdown-editor/venv
RUN ls /home/django-markdown-editor/*
RUN /home/django-markdown-editor/venv/bin/pip install -r /home/django-markdown-editor/requirements.txt
EXPOSE 80
CMD /home/django-markdown-editor/venv/bin/python3.9 /home/django-markdown-editor/martor_demo/manage.py  runserver 0.0.0.0:80
```
Buid image:
```
docker build -t webserver .
```
Run the image created by the docker file:
```
docker run -itd -p 80:80 <image>
```

List the cointainers:
```
docker container ls
```

AWS ECR Elastic Container Service: Repository for storing the containers (Like Docker Hub)
Click on ECR (elastic container registry
And click get start to create a repository


Instalal in machine
sudo apt install awscli

aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/v3b5k4d4

