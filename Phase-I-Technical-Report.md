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
All of the views have a navigation bar at the top allowing the user to easily switch between our pillars of content, about page, and splash page. These pages are all accessible no matter what page the user is on, thanks to our shared navigation bar.   
__In mobile/small screen__: the navigation menu can be accessed by clicking the hamburger icon in the top right corner. A link to the splash page is available in the top left corner by clicking **'NFL Crime Stats'**.   

All the views marked with \*\* use controllers that are located in the ```Controller.js``` file. The Splash and About pages did not need information dynamically rendered and so they do not have a controller typed to them.
   
######\*\*Players View ```players.html```   
The purpose of the players view is to display a table of all the players that have committed a crime since 2000. The table by default shows the first 10 entries, but can change to show players in increments of 25, 50, or 100 entries per page. Each player is represented as a row in the table with the columns **Name**, **Team**, **Position**, **Arrest Count**, and **Last Arrest**. See our Back-end model section for column descriptions. All of the columns are alphabetically sortable. Columns can be sorted by clicking the column header. In addition, the table can be searched by player name. For example, one could search "Ricky" and all players with the name Ricky will be displayed. Finally, the player and team name are clickable and will take you to the single player and single team pages, respectively.
   
######\*\*Single Player View ```single_player.html```   
The purpose of the single player view is to present information about a specific NFL player that has committed a crime. The player's name is displayed at the top of the page. Next to their name is their team's logo. The columns listed in the players view (described above) are displayed under the player's name. Information about the player's crime history is displayed below in table format. Rows in the table represent crimes the player committed. Some players only have one row in their table, but some have up to nine. The columns of the table are as follows: **category**, **date**, **encounter**, **description**, and **outcome**. Every column is sortable. In addition, the table can be searched by crime category name. For example, one could search "DUI" and the table would render all of the player's DUI charges. Finally, the crime category is clickable and links to the Single Crime View.
   
######About View ```about.html```   
The purpose of the about page is to display our team information. Each team member has a picture, their name, a short bio, a description of their responsibilities, the number of git commits they had, the number of git issues they created, and the number of unit tests they created.
   
######\*\*Crimes View ```crimes.html```   
The purpose of the crimes view is to display all of the crimes that have been committed by NFL players since 2000. Crimes are displayed in a table that by default shows the first 10 entries, but can change to list crimes in increments of 25, 50, or 100. Each row in the table represents a single crime committed by a player. A row contains the columns **player name**, **category**, **position**, *date** of the crime, **encounter**, **description**, and **outcome**. See our Back-end model section for column descriptions. These columns are all sortable. To sort a column the user simply clicks the column's header. In addition, users are able to search the table by crime name. For example if you typed "DUI" into the search bar, every DUI incident since 2000 would be displayed. Finally, the player's name and crime category are clickable and will redirect to the single player and single crime pages, respectively.
   
######\*\*Single Crime View```single_crime.html```   
The purpose of the single crime view is to show which players have committed a specific crime. At the top of the page the crime's name is displayed. Below there is a table with rows representing players who have committed the specified crime. The columns in the table are **player name**, **team**, **position**, **date**, **encounter**, **description**, **outcome**. All of the columns are sortable by clicking the column header. In addition, the table can be searched by player name. For example if you typed in "Ricky" every player named Ricky, who has committed the specific crime, would be displayed. Finally, the player name and team name are clickable and link single player and single team pages, respectively.
   
######\*\*Teams View ```teams.html```   
The purpose of the Teams view is to display information about all of the current NFL teams. Teams are represented as rows in the table at the bottom of the page. The table by default shows the first 10 entries, but can change to show 25, 50, or 100 teams per page. Each row in the table contains the columns **team name**, **city**, **state**, **mascot**, **division**, and number of **championships**. See our Back-end model section for column descriptions. These columns are all sortable. In addition, team name is searchable. If you typed "DAL", you would see the row that represented that Dallas Cowboys. Finally, each team's name is clickable and redirects to the specific team page.
   
######\*\*Single Team View ```single_team.html```   
The purpose of the single team view is to present the data on a specific team. The team abbreviation is displayed at the top of the page, next to the team's logo. Under this the team's city, state, mascot, division, and number of championships won is listed. There is a dynamic pie chart illustrating the breakdown of crimes for the team. At the bottom of the page there is a table that shows all the crimes players on the team have committed. Columns in this table are **player name**, **position**, crime **category**, **encounter**, and **outcome**. All of the columns are sortable by clicking the column's header. In addition, player name is searchable. For example if you typed "Ricky" into the search bar, you would see all the crimes players named Ricky committed on the specific team. Finally, the player name and crime category are clickable and link to the single player and single crime pages respectively.
   
######Splash View ```splash.html```   
The purpose of the splash page is to have a landing page that is appealing and helps the user navigate to the rest of the site easily. There is an image of football players from various teams standing together. Under is our title, "NFL Crime Stats" with our motto, "The stats they don't show you in the game".
   
   
####Bootstrap
We used Bootstrap's framework to effectively layout our site's content and to make the content beautiful. We used the ```Jumbotron``` CSS class as well as Bootstrap's grid system. An example of the grid system can be found on the about page.
   
####JQuery Data table
We used this tool to render our tables for our Players, Teams, and Crimes pages. JQuery Data Table is an easy-to-use, dynamic table that is responsive to desktop and mobile. You feed the table’s data property with an array of arrays containing the data for each row and the table is automatically made. You can also define column properties to create links out of each member of the column or make the column sortable. The table comes with sorting, filtering, and view features. The data table works great with the bootstrap design and doesn’t interfere with the mobile compatibility or scaling.
   
###Back-end

####Flask
Flask was used exclusively to render our index.html file. Instead of using Docker to run our project locally, we used Flask. If you execute ```app.py``` an instance of our site is displayed at ```127.0.0.0:5000```.

####Models

We divided our data into three models for this project: Team, Player, and Crime. Below is a brief description of each of our models.

#####Player

Our player model is used to store information about a NFL player, past and present. Below is a description of the fields player holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| Name                            | The players first and last name|
| Team                  | The last team a player played for|
| Position                          | The position a player plays|
| Arrests           | The number of times a player has been arrested|
| Last Arrest  | The data of the players last arrest|

#####Crime

Our crime model is used to store information about the crimes NFL players commit. Below is a description of the fields crime holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| Name                            | The name of the player who committed the crime|
| Category                  | The name of the crime committed|
| Position                          | The position of the player who committed the crime|
| Date           | The date the player was arrested for the crime|
| Encounter  | The result the players encounter with police|
| Description  | A more detailed account of the players encouter with police|
| Outcome  | The result of the player being arrested|

#####Team

Our team model is used to store information about NFL teams. Below is a description of the fields team holds.

| Field                            | Description                          |
|:---------------------------------|:----------------------------------------|
| Name                            | The team's abbreviation|
| City                  | The city the team plays in|
| State                          | The state the team plays in|
| Mascot           | The symbol used to represent the team|
| Division  | The conference the team plays in|
| Championships  | The number of Superbowls won|

####Docker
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
[High Charts](Highcharts.com) is an open source pie graph that we use to display crime count metrics for each team. Like the JQuery Data Table, this chart is dynamic and has a graphdata property. You must format the data to be a dictionary with each category as a key. The values must be a dictionary with a name and a 'Y' value that is used to size each piece of the pie. Properties like colors, data labels, and legend properties are just some of the many options High Charts offers in the High Charts pie graph. This pie graph doesn’t affect the compatibility or functionality of the
bootstrap scaling. The pie graph also transitions well to the mobile platform, and the pie graph’s appearance does not differ from the desktop version.
