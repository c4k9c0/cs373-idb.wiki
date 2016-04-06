######Setting up the Rackspace server
We are using Carina by Rackspace to host our containerized python application. The process was simple as we spun up a Docker Swarm cluster via the Carina UI and then download the cluster's credentials. The following commands are given assuming you're in a Linux environment.

The Carina UI can be found by logging into an account here https://app.getcarina.com/app/login.

We then configure the client to connect to our cluster
```
$ cd Downloads/mycluster
$ mkdir -p $HOME/bin
$ mv docker-1.9.0 $HOME/bin/docker
$ chmod u+x $HOME/bin/docker
$ export PATH=$HOME/bin:$PATH
$ if [ -f ~/.bash_profile ]; then echo 'export PATH=$HOME/bin:$PATH' >> $HOME/.bash_profile; fi
$ source docker.env
```

If the cluster was connected successfully, the following command should give you a similar output
```
$ docker info
Containers: 3
Images: 2
Role: primary
Strategy: spread
Filters: affinity, health, constraint, port, dependency
Nodes: 1
 57d513b9-ed36-487d-8415-4ac65b6d41a8-n1: 104.130.0.124:42376
  └ Containers: 3
  └ Reserved CPUs: 0 / 12
  └ Reserved Memory: 0 B / 4.2 GiB
  └ Labels: executiondriver=native-0.2, kernelversion=3.18.21-1-rackos, operatingsystem=Debian GNU/Linux 7 (wheezy) (containerized), storagedriver=aufs
CPUs: 12
Total Memory: 4.2 GiB
Name: 3e867f7a955f
```
After the cluster is configured, we can build and push any images from docker hub repo. The docker hub repo is specified in the ```docker-compose.yml``` file. 

```$ docker login``` can be used to log into your docker hub account.

Declare your images
```$ declare -a images=(app db lb)```

Build and push your images to your docker repo, assuming your docker hub username has been saved into a env var called DOCKER_HUB_USERNAME
```
$ for image in "${images[@]}" ; do
    IMAGE_NAME=pythonwebapp_${image}
    docker build -t ${DOCKER_HUB_USERNAME}/${IMAGE_NAME} ${image}
    docker push ${DOCKER_HUB_USERNAME}/${IMAGE_NAME}
  done
```

Run the application 
```
$ docker-compose up
```
We sometimes ran into issue here after rebuilding the app for updates. These were solved by:

killing the old app before running it or initializing a database.
```$ docker kill <old_app_name>```

Because we use a Manager, we are able to run functions from bash. The reason we have to run functions from the outside is because when the docker containers are spinning up, the initialization could happen before the MySQL container is finished spinning up. That would cause an error.
After the containers have started, open up another terminal and run
```docker-compose run -d --rm --no-deps app python app.py create_db```,
that will create the database.

The ```-d``` flag means to detach and run the container in the background. If there are prints in the function you are calling you may want to remove the flag. 

The data is stored in a Data Volume Container (DVC) called ```pythonwebapp_db_data``` which is a container that houses a volume and stores data in a persistent way. These volumes can be shared with other containers and are usually used as a centralized data store across multiple containers on the same Docker host.

Finally, make it visible by connecting to port 80
```$ docker port pythonwebapp_lb 80```