#### Angular
For our project we had to decide whether to use AngularJS or Flask to render templates. We 
used Flask’s ```send_file() ``` method to load ```index.html```. Once Flask renders the initial page, AngularJS takes over. AngularJS allows us to create single page applications. We use the ```ng-view``` directive as a container to hold all the views a user may load. By placing ```ng-view``` in ```index.html``` we are able to have a shared navigation bar without sacrificing the ability to load dynamic content. Finally we make use of AngularJS’s ```$routeParams``` service to pass parameters in the url. This allows us to send information from one view to another. 


####Flask
Flask was used exclusively to render our index.html file. Instead of using Docker to run our project locally, we used Flask. If you execute ```app.py``` an instance of our site is displayed at ```127.0.0.0:5000```.