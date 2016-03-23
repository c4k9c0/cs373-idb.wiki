# 4th To Life Project Details
Jena Cameron, Charlie Cox, Hunter DeGroot, Andy Medina, Gabriel Moriera

## Introduction
Crime rates for NFL players is lower than the average for men ages 20-29. Despite that fact, there is always a news story about a NFL star turned criminal, which can make it seem like NFL players are more likely to break the law. Our project aims to inform you on the actual statistics of crime committed by NFL players. When looking into your favorite team, you'll be able to [EXAMPLE - a pie chart of the type of crimes committed by players in that team.] The three pillars for the project are crimes, teams, and players.   
View our page [here](http://nflarrests.me/#/).   

##Design

###Data Scraping
All of our data was pulled from the [NFL Arrest API's](http://nflarrest.com/api/) endpoints. Data was collected into two JSONs, one representing Players, one representing Crimes. In order to collect data on crimes we searched all the crimes that were related to a specific team. We used this [NFL Team Arrest endpoint](http://nflarrest.com/api/v1/team/arrests/). We added the player’s name as the key to the JSON. The value is an array of objects that represent the crimes that player has committed. 
```
{
    "Lance Louis":{"Last_Arrest": "2009-10-13","id": 318,"Name": "Lance Louis","Pos": "OT","First_Name": "Lance","Team": "CHI","Last_Name": "Louis","Num_Arrests": "1"},
    "Jeremy Newberry":{"Last_Arrest": "2002-05-24","id": 31,"Name": "Jeremy Newberry","Pos": "C","First_Name": "Jeremy","Team": "SF","Last_Name": "Newberry","Num_Arrests": "1"},
    "Jammal Brown":{"Last_Arrest": "2006-06-22","id": 445,"Name": "Jammal Brown","Pos": "OT","First_Name": "Jammal","Team": "NO","Last_Name": "Brown","Num_Arrests": "1"}
    ...
}
```
In order to collect data on players we searched by the player name. We used [NFL player endpoint](http://nflarrest.com/api/v1/player/search/). 
 to get the last arrest date, we searched to JSON we created above, then compared arrest dates for a specific player. 
```
{
    "Lance Louis":{"Last_Arrest": "2009-10-13","id": 318,"Name": "Lance Louis","Pos": "OT","First_Name": "Lance","Team": "CHI","Last_Name": "Louis","Num_Arrests": "1"}
}
```

###RESTful API
Our API is documented in depth [here](http://docs.nflarrests.apiary.io/#reference). We divided our API to serve each of our 3 pillars of content: Players, Crimes, and Teams. (Link these to model page) Each pillar has two endpoints. One endpoint serves a JSON that hold all the tuples for a pillar. The other endpoint allows the user of the API to search each of our 

| API Call                         | Returns                          |
|:---------------------------------|:----------------------------------------|
| /teams                           | JSON listing all the teams in alphabetic order|
| /teams/**name**                  | JSON that contains the information for the team that matches **name**|
| /crimes                          | JSON listing all players and the crimes they committed|
| /crimes/**crime_name**           | JSON that contains information about players who have committed a crime that matches **crime_name**|
| /crimes/player/**player_name**   | JSON that contains information about the crimes for the **player_name** with the most recent crimes listed first|
| /crimes/team/**team_name**       | JSON that contains all the players and their crimes for a **team_name**| 
| /players                         | JSON listing every player in the NFL who has committed a crime since 2000|
| /players/**name**                | JSON that contains information about a player that matches **name**|

##Tools
###Front-end

####Angular

#####Routing

```
nflCsApp.config(['$routeProvider',
  function($routeProvider) {
    $routeProvider.
      when('/players', {
        templateUrl: 'templates/players.html',
        controller: 'PlayersCtrl'
      }).
      when('/players/:playerName', {
        templateUrl: 'templates/single_player.html',
        controller: 'SinglePlayerCtrl'
      }).
      when('/about', {
        templateUrl: 'templates/about.html'
      }).
      when('/crimes', {
        templateUrl: 'templates/crimes.html',
        controller: 'CrimeCtrl'
      }).
      when('/crimes/:crime', {
        templateUrl: 'templates/single_crime.html',
        controller: 'SingleCrimeCtrl'
      }).
      when('/teams', {
        templateUrl: 'templates/teams.html',
        controller: 'TeamCtrl'
      }).
      when('/teams/:teamAbrv', {
        templateUrl: 'templates/single_team.html',
        controller: 'SingleTeamCtrl'
      }).
      when('/', {
        templateUrl: '/templates/splash.html'
      }).
      otherwise({
        redirectTo: '/'
      });
  }]);
```

#####Views/Controllers
All of the views have a navigation bar at the top allowing the user to easily switch between our pillars, about page, landing home page, and our splash page. These pages are all accessible no matter what page the user is on.
     
**Players View ```players.html```   
The purpose of the Players page is to display all of the players that have committed since 2000. The table by default shows the first 10 entries, but can change to increments of 25, 50, or 100 entries per page. It allows you to sort by team, position, number of arrests, or date of the last arrests. The search bar is available to search by any one of the listed categories. For example, one could search MIN (Minnesota) and all players that have committed a crime that are on team MIN will be displayed. 

**Single Player View ```single_player.html```   

About View ```about.html```   

**Crimes View ```crimes.html```   

**Single Crime View```single_crime.html```   

**Teams Views ```teams.html```   

**Single Team View ```single_team.html```   

Splash View ```splash.html```   

**These views controllers are located in the ```Controller.js``` file. The ones without this annotation did not need controllers since there was no dynamic data behind the page needed to be rendered.

####Bootstrap

####JQuery Data table

###Back-end

####Flask

####Docker


###Embedding Media Services
####NFL Team Logos
[Sports Logos](http://www.sportslogos.net/teams/list_by_league/7)
####Inmate Clipart
[Can Stock Photo](http://cdn.xl.thumbs.canstockphoto.com/canstock23413019.jpg)
####Chart Graphics
[High Charts](Highcharts.com)

###Hosting
####Setting up the Rackspace server
We are using Carina by Rackspace to host our containerized python application. The process was simple as we spun up a Docker Swarm cluster via the Carina UI and then download the cluster credentials. The following commands are given assuming you're in a linux environment.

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

Finally run the application 
```
$ docker-compose up
```
We sometimes ran into issue here after rebuilding the app for updates. These were solved by:

killing the old app before running it or initializing a database.
```$ docker kill <old_app_name>```

make it visible by connecting to port 80x
```$ docker port pythonwebapp_lb 80```