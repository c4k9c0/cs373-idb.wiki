# 4th To Life Project Details
Jena Cameron, Charlie Cox, Hunter DeGroot, Andy Medina, Gabriel Moriera

## Introduction
Crime rates for NFL players is lower than the average for men ages 20-29. Despite that fact, there is always a news story about a NFL star turned criminal, which can make it seem like NFL players are more likely to break the law. Our project aims to inform you on the actual statistics of crime committed by NFL players. When looking into your favorite team, you'll be able to see...[example use case] The three pillars for the project are crimes, teams, and players.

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

#####Views/

####Bootstrap
####JQuery Data table
###Back-end

####Flask
####Docker
####RackSpace

###Embedding Media Services
####NFL Team Logos
[Sports Logos](http://www.sportslogos.net/teams/list_by_league/7)
####Inmate Clipart
[Can Stock Photo](http://cdn.xl.thumbs.canstockphoto.com/canstock23413019.jpg)
####Chart Graphics
[High Charts](Highcharts.com)
