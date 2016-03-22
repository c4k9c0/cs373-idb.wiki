# 4th To Life Project Details
Jena Cameron, Charlie Cox, Hunter DeGroot, Andy Medina, Gabriel Moriera

## Introduction
Crime rates for NFL players is lower than the average for men ages 20-29. Despite that fact, there is always a news story about a NFL star turned criminal, which can make it seem like NFL players are more likely to break the law. Our project aims to inform you on the actual statistics of crime committed by NFL players. When looking into your favorite team, you'll be able to see...[example use case] The three pillars for the project are crimes, teams, and players.

##Design

###RESTful API
We used the Representational State Transfer (REST) approach for defining our API calls. Our API on [NFL Arrests](http://docs.nflarrests.apiary.io/#reference) is restricted to GET requests using HTTP requests. The following are the requests that can be made. 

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

###Back-end
####Flask
####Docker
####RackSpace

###Embedding Media Services
