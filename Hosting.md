# Rackspace

This is a walkthrough to configure the Rackspace server and to deploy the application on Carina with Docker Compose. 

## Preparation
To get started first install Docker Toolbox to ease the installation and setup of Docker environments. Create an account on Docker Hub to host the application images that will be pulled to every segment of the Docker Swarm Cluster hosted on Carina.

## Carina
Carina is a container runtime environment by Rackspace that offers performance, container-native tools, and portability. It works by provisioning Docker Swarm clusters to run the containerized application on. To set a cluster up simply register an account on Carina, spin up a new cluster and download the provided client.

##Initialize Environment
With the environment initialized simply source the downloaded client.

`$ source docker.env`

To verify correct setup execute:
	
`$ env | grep DOCKER`

The environment variables that were sourced into the environment configure the docker CLI to communicate with the Carina cluster that was previously setup.

##Build Images
Once the application is ready to be deployed, login and begin pushing the application images to Docker Hub. 

`$ docker login`
`$ export DOCKER_HUB_USERNAME=<docker-hub-username>`
`$ cd carina-examples/python-web-app`
`$ declare -a images=(app db lb)`
`$ for image in "${images[@]}" ; do`
    `IMAGE_NAME=pythonwebapp_${image}`
    `docker build -t ${DOCKER_HUB_USERNAME}/${IMAGE_NAME} ${image}`
    `docker push ${DOCKER_HUB_USERNAME}/${IMAGE_NAME}`
  `done`

##Run the Application
Once the application images have been pushed to Docker Hub begin configuring MySQL. Store the user credentials in “pythonwebapp-mysql-prod.env” and the password for root in “pythonwebapp-mysql-root-prod.env”

Once figured run the following docker-compose command to run the application

`$ docker-compose --file docker-compose-prod.yml up -d`

The --flag is used to specify the production environment and the -d flag is used to detach from the run so closing the terminal will not kill the application. 

Finally, initialize the database by using docker-compose to run the create_db function from the app:

`$ docker-compose --file docker-compose-prod.yml run -d --rm --no-deps app python app.py create_db`

To view the application:
`$ docker port pythonwebapp_lb 80`
