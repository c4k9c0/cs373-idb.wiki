SEARCH

set up a a service in angular
set up 2 controllers, one for search, one for modal instance
use whoosh default if only one word JSON returned is in THIS form
set _or to True if multiple words return a JSON in THIS form
angular then displays contect based on the json returned.

####Overview

To implement the search feature, we divided the work between, Flask and Angular.
At a high level, Angular is reponsible for getting input from the user and sending it
to Flask. Flask communicates with the MySQL database and sends data back to Angular. Angular then displays the information to the user. For more details see below.

####Angular

We split the frontend's search responsibilities into three parts, two controllers and one factory. The first controller is called ```SearchCtrl```. This controller is tied to the navigation bar with the code ```ng-controller="SearchCtrl"```. When a user types in a search term ```SearchCtrl``` gets the input from the page and create a Modal instance by calling ```$uibModal.open()```. The Modal intance is given a template and a controller. In this case the controller is the ```ModalInstanceCtrl``` controller and the template is ```search_results.html```. Finally, there is a resolve block when we call ```$uibModal.open()```. This allows us to pass the user's input to this new controller. Now the ```ModalInstanceCtrl``` controller is ready to take over.

