####Overview

To implement the search feature, we divided the work between, Flask and Angular.
At a high level, Angular is reponsible for getting input from the user and sending it
to Flask. Flask communicates with the MySQL database and sends data back to Angular. Angular then displays the information to the user. For more details see below.

####Angular

We split the frontend's search responsibilities into three parts, two controllers and one factory. The first controller is called ```SearchCtrl```. This controller is tied to the navigation bar with the code ```ng-controller="SearchCtrl"```. When a user types in a search term ```SearchCtrl``` gets the input from the page and create a Modal instance by calling ```$uibModal.open()```. The Modal intance is given a template and a controller. In this case the controller is the ```ModalInstanceCtrl``` controller and the template is ```search_results.html```. Finally, there is a resolve block when we call ```$uibModal.open()```. This allows us to pass the user's input to this new controller. Now the ```ModalInstanceCtrl``` controller is ready to take over.

The first thing ```ModalInstanceCtrl``` does is make a call to the ```Search``` factory. The ```Search``` factory makes a http request to Flask and gets the search results back in JSON format. For more information about Flask's role, see below. Once ```ModalInstanceCtrl``` has the data, it must figure out how to display the data to the user. If the search term was multiple words, the controller creates six arrays. Each array represents a model, divided into and/or results. If the search term was a single word the controller creates 3 arrays. Each array represents a single model.

####Flask


