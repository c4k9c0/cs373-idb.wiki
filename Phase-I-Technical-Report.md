# 4th To Life Project Details
Jena Cameron, Charlie Cox, Hunter DeGroot, Andy Medina, Gabriel Moriera

## Introduction
Crime rates in the NFL are lower than the average for men ages 20-29. Despite that fact, there is always a news story about a NFL star turned criminal. This causes the public to think NFL players are more likely to break the law. Our project aims to inform users on the actual crime statistics for NFL players. When users explore our content they can see what crimes their favorite players have committed. In addition they can learn which depth chart holds first time offenders and which holds career criminals, among other things.   

View our page [here](http://nflarrests.me/#/).   

##Design

###Data Scraping
The first step we took was to mine the data. All of our data was pulled from the [NFL Arrest API's](http://nflarrest.com/api/) endpoints. Data was collected into two JSONs, one representing Players, one representing Crimes. In order to collect all the crime records we aggregated the crime records related to each individual NFL team. We used this [endpoint](http://nflarrest.com/api/v1/team/arrests/). We used the player’s name as the key in the JSON. The value is an array of objects, where each object contains information about a crime that player has committed. Below is an example from our ```crimes.JSON``` file.
```
{
  "Ricky Williams": [
    {
      "Category": "License",
      "Encounter": "Cited",
      "Date": "2002-06-18",
      "Description": "Pulled over in Fort Lauderdale, accused of acting incoherently and driving his Hummer with expired tags, no license or proof of insurance. Handcuffed and ticketed.",
      "Outcome": "Guilty on traffic tickets.",
      "Team": "MIA",
      "Position": "RB"
    },
    {
      "Category": "Reckless driving",
      "Encounter": "Arrested",
      "Date": "2002-02-24",
      "Description": "Pulled over, arrested and accused of driving 126 mph on Interstate 10 in Louisiana.",
      "Outcome": "Pleaded to a reduced charge of speeding, $500 fine.",
      "Team": "MIA",
      "Position": "RB"
    },
    {
      "Category": "Failure to appear",
      "Encounter": "Arrested",
      "Date": "2000-02-21",
      "Description": "Pulled over in Austin, Texas, accused of improperly signaling lane change, failure to appear in court for previous traffic incidents.",
      "Outcome": "Guilty, pleaded $429 in fines.",
      "Team": "NO",
      "Position": "RB"
    }
  ]
}
```
In order to retrieve information about players, we looped through every team, collecting data about every player on that team. We used [this](http://nflarrest.com/api/v1/player/search/) endpoint. This ensured that we did not miss a player. One issue we ran into was determining a player's current team, since some players have played for many teams. To solve this issue we used the players crimes array in the ```crimes.JSON``` above. The crime with the most recent date, told us which team a player last played for. Below is an example from our ```players.JSON``` file.

```
{
    "Lance Louis":{"Last_Arrest": "2009-10-13","id": 318,"Name": "Lance Louis","Pos": "OT","First_Name": "Lance","Team": "CHI","Last_Name": "Louis","Num_Arrests": "1"}
}
```

###RESTful API

Our API is documented in depth [here](http://docs.nflarrests.apiary.io/#reference). We divided our API to serve each of our three pillars of content: Players, Crimes, and Teams. Each pillar has two endpoints. One endpoint serves a JSON that contains all the tuples for a pillar. The other endpoint allows the user of the API to restrict the tuples returned in the JSON based on the tuple’s name attribute. In addition to the two common endpoints, Crimes has two additional endpoints. They allow a user to group crimes by player name and team name. Below is a quick overview of our API.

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

For our project we had to decide whether to use AngularJS or Flask to render templates. We 
used Flask’s ```send_file() ``` method to load ```index.html```. Once Flask renders the initial page, AngularJS takes over. AngularJS allows us to create single page applications. We use the ```ng-view``` directive as a container to hold all the views a user may load. By placing ```ng-view``` in ```index.html``` we are able to have a shared navigation bar without sacrificing the ability to load dynamic content. Finally we make use of AngularJS’s ```$routeParams``` service to pass parameters in the url. This allows us to send information from one view to another. 

#####Views/Controllers
All of the views have a navigation bar at the top allowing the user to easily switch between our pillars, about page, landing home page, and our splash page. These pages are all accessible no matter what page the user is on.   
__In mobile/small screen__: the nav menu become the three line symbol in top right corner and link to splash page available on the upper left as **'NFL Crime Stats'**   

\*\*All the views marked use controllers that are located in the ```Controller.js``` file. The Splash and About pages did not need information dynamically rendered and so they do not use controllers.
   
######\*\*Players View ```players.html```   
The purpose of the Players page is to display all of the players that have committed since 2000. The table by default shows the first 10 entries, but can change to increments of 25, 50, or 100 entries per page. There are rows of players and each have columns listing **Name**, **Team**, **Position**, **Arrest**, **Last Arrests**. All of the columns are searchable using the search bar located at the top of the table. For example, one could search "MIN" (Minnesota) and all players that have committed a crime that are on team MIN will be displayed. The Player and team name are clickable and will take you to the respective pages.
   
######\*\*Single Player View ```single_player.html```   
The purpose of the single player view page is to present the data on one specific NFL player that has committed a crime. The player's name is the title and their team logo is their picture. There are the columns listed in the Players View under the title as well. The player's crime information is displayed in a table format with the rows as the crimes and the columns listing the crime **category**, **date**, **encounter**, **description**, and **outcome**. All of the columns are searchable using the search bar located at the top of the table. For example, one could search "pleaded guilty" and the table would dynamically filter all the players whose outcome was that they pleaded guilty. The crime category is clickable and links to the Single Crime View.
   
######About View ```about.html```   
The purpose of the about page is to display our team information. Each team member has a picture, their name, a short bio, a description of their responsibilities, the number of git commits, the number of git issues, and the number of unit tests created.
   
######\*\*Crimes View ```crimes.html```   
The purpose of the Crimes page is to display all of the types of crimes that have been committed by NFL players since 2000. The table by default shows the first 10 entries, but can change to increments of 25, 50, or 100 entries per page. There are rows of players and each have columns listing their **name**, their crime **category**, **position**, *date** of the crime, **encounter**, **description**, and **outcome**. These columns are all searchable by the search bar located at the top of the table. For example, one could search "Theft" and the NFL players who have been involved in a theft will be listed. The player's name and crime category are clickable and will redirect to their repective pages.
   
######\*\*Single Crime View```single_crime.html```   
The purpose of the single crime view page is to present the data on all of the players and their crime that fits the category. The crime category is the title and there is a prisoner guy underneath. There is a table with rows of players who have committed the crime specified and the columns listing the player **name**, **team**, **position**, **date**, **encounter**, **description**, **outcome**. All of the columns are searchable using the search bar located at the top of the table. For example, one could search "Charged" and the table would dynamically filter all the players whose encounter was that they were charged with the crime. The player name and team name are clickable and link to the respective pages.
   
######\*\*Teams Views ```teams.html```   
The purpose of the Teams page is to display all of the teams with players that have committed crimes since 2000. The table by defualt shows the first 10 entries, but can change to increments of 25, 50, or 100 entries per page, There are row of teams and each have columns listing the team's **name**, **city**, **state**, **mascot**, **division**, and number of **championships**. These columns are all searchable by the search bar located at the top of the table. For example, one could search "NFC" and all of the teams in the NFC Division would be listed. Each team name is clickable and redirects to the specific team's page.
   
######\*\*Single Team View ```single_team.html```   
The purpose of the single team view page is to present the data on all the teams that have players that have committed crimes since 2000. The team abbreviation is the title next to the team's NFL logo. Under this is listed the team city, state, mascot, division, and number of championships won. There is pie chart graphic displaying the crime category percentages for the team. There is also a table with rows of players names and the columns listing the player **name**, **position**, crime **category**, **encounter**, and **outcome**. All of the columns are searchable using the search bar located at the top of the table. For example, one could search "LB" and the table would render all the players who have committed a crime and played the LB (left back) position. The player and crime category are clickable and link to the respective pages.
   
######Splash View ```splash.html```   
The purpose of the splash page is to have a landing page that is appealing and helps the user navigate to the rest of the site easily. There is an image of football players of various teams standing together. Under is our title, "NFL Crime Stats" with the subtitle, "The stats they don't show you in the game". The nav bar is visible at the top of the screen at all times.
   
   
####Bootstrap
We used bootstrap's framework to build the skeleton of our website. It came with premade CSS and JS files that we used. It allowed us quickly create our website and get started on the back-end.
   
   
####JQuery Data table
We used this to render our tables for our Players, Teams, and Crimes pages. JQ Data Tables is an easy-to-use, dynamic table that is easy to setup and use. You feed the table’s data property with an array of arrays of the data for each row and the table is automatically made. You can also define column properties to create links out of each member of the column or make the column sortable. The table comes with sorting, filtering, and view features. The data table works great with the bootstrap design and doesn’t interfere with the mobile compatability or scaling.
   
###Back-end

####Flask
Flask was used exclusively to render the index.html.

####Docker
#####Hosting
######Setting up the Rackspace server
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

###Embedding Media Services
####NFL Team Logos
[Sports Logos](http://www.sportslogos.net/teams/list_by_league/7)
####Inmate Clipart
[Can Stock Photo](http://cdn.xl.thumbs.canstockphoto.com/canstock23413019.jpg)
####Chart Graphics
[High Charts](Highcharts.com) offers an open source pie graph that we use to display crime count metrics for each team. Like the JQ Data Table, this chart is dynamic and has a graph data property. You must format the data to be a dictionary with each category as a key. The values must be a dictionary with a name and a y value that is used to size each piece of the pie. Properties like colors, data labels, and legend properties are just some of the many options highcharts offers in the Highcharts pie graph. This pie graph doesn’t affect the compatability or functionality of the bootstrap scaling. The pie graph also trasitions well to the mobile platform, and the pie graph’s appearance does not differ from the desktop version.