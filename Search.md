####Overview

To implement the search feature we divided the work between Flask and Angular.
At a high level, Angular is responsible for getting user input and sending it
to Flask. Flask communicates with the MySQL database and sends data back to Angular. Angular then displays the information to the user. For more details see below.

####Angular

We split the frontend's search responsibilities into three parts: two controllers and one factory. The first controller is called ```SearchCtrl```. This controller is tied to the navigation bar with the code ```ng-controller="SearchCtrl"```. When a user types in a search term ```SearchCtrl``` gets the input from the page and creates a Modal instance by calling ```$uibModal.open()```. The Modal instance is given a template and a controller. In this case the controller is the ```ModalInstanceCtrl``` controller and the template is ```search_results.html```. Finally, there is a resolve block that runs when we call ```$uibModal.open()```. This allows us to pass the user's input to the new controller. Now the ```ModalInstanceCtrl``` controller is ready to take over.

The first thing ```ModalInstanceCtrl``` does is make a call to the ```Search``` factory. The ```Search``` factory makes a http request to Flask and gets the search results back in JSON format. For more information about Flask's role, see below. Once ```ModalInstanceCtrl``` has the data, it must figure out how to display the data to the user. If the search term is multiple words, the controller creates six arrays. Each array represents a model, divided into and/or results. If the search term was a single word the controller creates three arrays. Each array represents a single model. The appropriate arrays are then show on ```search_results.html``` using the ```ng-show``` directive. In order to contextualize the search we use the ```ng-class``` directive which calls the ```assignFont``` function. In the ```assignFont``` function we check to see if the search term contains the model's attribute or if the models attribute contains the search term. If either of these criteria are met, the term is bolded.

####Flask

Flask's job is to get data from MySQL, then format it in a readable JSON and return the data to angular. In order to do this we set up a Flask route named ```search``` that takes in a search phrase named ```term```. ```Term``` is then broken into words by calling python's ```split``` method. A JSON named ```results``` is then created. The JSON takes the form of the JSON below.

```
{
	'AND' : {
		'players' : {},
		'teams'   : {},
		'crimes'  : {}
	}, 

	'OR' : {
		'players' : {},
		'teams'   : {},
		'crimes'  : {}
	}
}
```

Once the ```results``` JSON is created, it is ready to be filled with search results. The first step in populating the ```results``` JSON is to query every record of every model. These records are placed into the ```player_result```, ```teams_result```, and ```crimes_result``` arrays. Search is then broken into three functions, ```search_crimes()```, ```search_players()```, and ```search_teams()```. Each of these functions takes three parameters: an array (discussed above), the ```term``` array, and the ```results``` JSON.

 Each function loops over every model in its respective array. Within that array there is a loop that loops through the ```term``` array. In the second array every word in the search term is compared against every word in the model's attributes. If there is a match, ```count``` is incremented by one. Once every word has been looped over ```count``` is compared to the length of the ```term``` array. If the two are equal that means that every word in the search matched some attribute of the model. The record is then placed under the ```'AND'``` key in the ```results``` JSON. If ```count``` and ```term```'s length are not equal, that means that only some words matched an attribute of the model. In this case the record is placed under the ```'OR'``` key in ```results```. Finally if ```count``` is zero, there were no matches and the record is ignored. ```Results``` is then returned to the Angular factory.
