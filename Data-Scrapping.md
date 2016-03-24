All of our data was pulled from the [NFL Arrest API's](http://nflarrest.com/api/) endpoints. Data was collected into two JSONs, one representing Players, one representing Crimes. In order to collect all the crime records we aggregated the crime records related to each individual NFL team. We used this [endpoint](http://nflarrest.com/api/v1/team/arrests/). We used the player’s name as the key in the JSON. The value is an array of objects, where each object contains information about a crime that player has committed. Below is an example from our ```crimes.JSON``` file.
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