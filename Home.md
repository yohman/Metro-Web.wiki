# Part 1
## Chapter 1: Introduction (2 minutes)  
The following "Metro Web" tutorials are all part of a two-course series on how to build a real-time bus locator in the city of Los Angeles. This course is for those of you who may have been involved in a web project, but did not actually develop the website programmatically. Or perhaps you would like to know more about the underlying code that goes into developing an interactive mapping website. Or perhaps, you would like to learn more about how to utilize existing data API’s from other agencies, and how to incorporate them into a custom mapping interface that you design.

- Course 1: Setting up and creating your first web map
- Course 2: Using the Metro API to add bus stops and routes to the map

Now, to get us started, let’s have a look at the finished product:

## Chapter 2: Introducing the Metro API (10 minutes)
Let's start by having a look at the Metro LA API website.

The LA Metro's realtime data feed is provided as a RESTful web service. REST is fast becoming the most popular standard for web services based data communications. In short, it is a way for organizations to share their data with the public. Since it uses HTTP protocols, we are able to use simple URL calls to access data.

So how do you start a web project? It all begins with figuring out a good plan on how to structure your different files. Here, you will learn how and where to create a recommended setup for the different folders and files for the HTML, CSS, and javascript. You will also learn how to incorporate  jQuery, a javascript library that allows you to parse and display data in a user friendly interface.

## Chapter 3: Getting started (15 minutes)
Setting up your coding environment

In order to create our web map, we need to make sure we have the right coding environment to work with. While there are many different ways to do so, this course will use the following applications:

- Text editor: Sublime Text 3
- Web browser: Google Chrome

Now let’s create the folder structure for your site. Decide on a location on your hard drive to store your project files. Create the "parent" or "root" folder for the project and name it metro . Inside the metro folder, create two more folders and name them “js” and “css”.

	metro
		|--js
		|--css 

We will now move on to create the three files that will form the basis of our application.

### Create an HTML page

Open sublime text, and copy and paste the following html:

	<html>
	<head>

	<!-- 	

		Stylesheets 

	-->
		<!-- leaflet -->
		<!-- Source: http://leafletjs.com -->
		<link rel="stylesheet" href="https://npmcdn.com/leaflet@1.0.0-rc.3/dist/leaflet.css" />

		<!-- bootstrap 3.3.7 -->
		<!-- Source: http://getbootstrap.com -->
		<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">

		<!-- custom styles -->
		<link href="css/style.css" rel="stylesheet" />

	</head>
	<body>

	<!-- 	

		Main Layout 

	-->
		<!-- main container -->
		<div class="container-fluid">
			<!-- Columns are always 50% wide, on mobile and desktop -->
			<!-- Source: http://getbootstrap.com/css/#grid-example-mixed -->
			<div class="row">
				<!-- map column -->
				<div class="col-xs-6" id="map"></div>
				<!-- data column -->
				<div class="col-xs-6" id="data">
					<h1 id="title">Data</h1>
					<div id="stoplist"></div>
				</div>
			</div>
		</div>

	<!-- 

		Javascript libraries

	 -->
		<!-- jQuery 1.12.4 -->
		<script src="https://code.jquery.com/jquery-git.min.js"></script>

		<!-- bootstrap 3.3.6 -->
		<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>

		<!-- leaflet -->
		<script src="https://npmcdn.com/leaflet@1.0.0-rc.3/dist/leaflet.js"></script>

		<!-- custom javascript -->
		<script src="js/metro.js"></script>

	</body>
	</html>


Go to File/save and save the file as “index.html”. You might be wondering why you are naming the file "index.html".  It just so happens that index.html is a special file name that the server will automatically look for in case a file name missing in the URL.  For example, if your project url is http://www.myproject.com/metro, the server will look for a file called "index.html", and if it exists, it will serve that file.  If not, it will either throw an error (because index.html does not exist), or it may show the files inside the "twitter" folder on the server if file browsing is turned on.

### Create a css file

Finally, create the css file that will define the look and feel of the site. Create a new file in sublime, and add the following code:

	/*

		This is the CSS stylesheet for the quakes application
		A good CSS resource: https://developer.mozilla.org/en-US/docs/Web/CSS

	*/
	html, body {
		height:100%;
	}

	body {
		margin:0; 
		padding:0; 
	}

	#map {
		height:100%;
	}

	#data {
		overflow: scroll;
		height: 100%;
	}

Save the file in your css folder.

### Create a javascript file

Notice that the html code above includes a relative path reference to a javascript file js/metro.js .  We have already created the “js” folder, so let’s create the “metro.js” file. Create a new file in Sublime and copy and paste the following javascript code.

	/*

		Global variables

	*/
	var metro = {};

	/*

		Run this when the html document is loaded
		Source: https://learn.jquery.com/using-jquery-core/document-ready/

	*/
	$( document ).ready(function() {
		metro.init();
	});

	/*

		The initialize function is the first thing this application does

	*/
	metro.init = function()
	{
		console.log("hello world")
	}

Now go to File/save and save the file as metro.js inside the “js” folder.

## Chapter 4: jQuery, Bootstap, and Leaflet (10 minutes)
###jQuery

Now, we are going to bring jQuery into our project. jQuery is a javascript library that allows us to do more with less, or, as their official slogan goes, "write less, do more". What does that mean? It means that jQuery gives us access to code snippets that do a lot of the heavy lifting for us with just a few lines of code, including for example, grabbing data from external sites and parsing it with ease. Take some time to learn more about what jQuery is, how it is used, and why it is useful for javascript development.

- jQuery website
- jQuery Learning Center
- A nice explanation about what jQuery is

Let's add this useful library into our project. Believe it or not, this is accomplished by adding a single line of code to our project. Add the following reference to jQuery to your index.html  file, between the <body>  tags, above your javascript and css calls:

	<!-- Access jQuery Library -->
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>

### Check that jQuery is working

Let's make sure that jQuery is working on your site.  Access your site in a browser and open the development console (instructions).  You can run javascript code (including jQuery) directly in the console window.  This is handy to manually run functions, or manipulate the look and feel of your page without altering the actual code.  In the console prompt, enter the following jQuery call to add some html text to your body:

	$('body').html('jQuery to the rescue!');

If all went well, you should see your message on your page!

### Bootstrap

Along with jQuery, our HTML code references another library called Bootstrap. Bootstrap is a front-end framework for faster and easier web development. In other words, it allows us to manipulate the “look-and-feel” of the website through a series of “shorthand” HTML and CSS coding. For example, we can add stylized buttons, or nice looking tables. We can also divide our page layout in various grid formations to put different content in, a process that would take hundreds of lines of code if we were to build it from scratch. Once again, familiarize yourself with the general idea behind the Bootstrap library by perusing through their documentation:

<http://getbootstrap.com/>

### Leaflet

<http://leafletjs.com/>

## Chapter 5: Developer Tools (10 mins)

The developer tools are an integral part of any coding project. It allows a developer to debug, and identify where errors may be happening. It also allows you to use the "console" as a way to log, or display messages from your code without it being seen to the general public. This technique is commonly used to test whether or not a particular variable is being set correctly, or to detect whether data is being fed from one part of the site to another.


## Review
Now you are ready to begin your project. Your development structure has been built with the following three components:

### index.html
This is where you will add external libraries and add html code for the front end interface. For now, you have added jQuery as well as references for your css and javascript files. You will also be adding additional libraries that will enable you to include interactive maps to your website.

### metro.js
This is your javascript file. Here you will add code that will allow you to bring in data from external sources for you to create interactive maps with.

### style.css
This is your stylesheet file. Here you will add design elements to the visual components of your website such as colors, font types, sizes, padding, borders, etc.

## Chapter 6: My first map (20 minutes)

You now have your application ready for some real development action. Your folder structure is set, your html, stylesheet, and javascript files are ready to go, and the jQuery and Bootstrap  libraries have been included. Now all we need is an interactive map! Let’s get started with this.

### Create a leaflet map

Our HTML code reveals it calls yet another javascript library: Leaflet (line 53).  Leaflet is an open source javascript library that allows anybody to include interactive maps on their website. First, let’s look at your HTML code. In line 31, there is a reference for a div with an id for map: <div id='map'></div>. However, no map shows up, in fact, the entire content in the left panel is empty. The map will be created and added to this div using javascript. 

First, let's head over to the leaflet website (http://leaflet.com) and find out how to generate a map.

Now open the metro.js javascript file in Sublime. Look for the function metro.init, and paste the code for a map in between the squiggly brackets { }. Make sure to change the latitude and longitude values to that of Los Angeles. You can do find out the exact coordinates by googling "Los Angeles latitude". Your final init function code should look like this:

	metro.init = function()
	{
		console.log("hello world")
		metro.map = L.map('map').setView([34.0522, -118.2437], 10);

		L.tileLayer('http://{s}.tile.osm.org/{z}/{x}/{y}.png', {
		    attribution: '&copy; <a href="http://osm.org/copyright">OpenStreetMap</a> contributors'
		}).addTo(metro.map);
	}

## Connect to the Metro API data
Now we are ready to use jQuery function calls to grab data from Metro. Let’s put mapping aside for now. What we want to do is display a list of all available bus lines in the side panel. According to Metro’s documentation, you can access the routes by making a call to:

http://api.metro.net/agencies/lametro/routes/ 

jQuery has a function called .getJSON that lets us grab external data from an API feed that allows for JSON and JSONP requests. Let’s create a function that gets the bus routes.  Add the following function to your code, below the initialize function.

	//get bus routes
	metro.getBusRoutes = function()
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/',
			function(data)
			{
				console.log(data);
			}
		);
	}

All jQuery functions begin with the dollar ($) sign. In this case,

	$.getJSON(url, callback function);

We have populated the url parameter with the call to the Metro API. Notice also that the url has been appended with “callback=?“. This is necessary because this is what makes jQuery recognize the request as a JSONP request (read more details here).

The second part of .getJSON is the callback function. This is done by creating a function call like this:

	function(data) { do something }

“data” is a variable that “holds” the results that came from the URL provided, so in this case, it holds the data that was retrieved from Metro, in JSON format.

For now, let’s see what happens when we “trace” the data.

Copy and paste the code above to your maproom (again, making sure to modify the namespace). Make sure to put it in the “global” space of your javascript code and not within another function.

Then, inside the “initialize” function, add a call to the getBusRoutes function.

	//get bus routes from Metro
	metro.getBusRoutes();

### Tracing the data

Access your maproom using Chrome, and turn on the development tools. Click on the console window. You should see an entry that says “object“. Expand that list to see what’s inside by clicking on the little triangle to the left of ‘object.’ You will have to expand the list for the ‘item’ tag as well.

In this example, you will notice that there are 164 “items” (it was 176 in April, 2012), and each item has a “display_name” and an “id“. Each “item” is a Metro bus route, and each “display_name” is the name of the route. The “id” refers to the bus number. This is how the data is arranged:

	object -> item (array) -> display_name
	object -> item (array) -> id

### Displaying the data

Now that we have successfully “traced” the data, let’s display it in our side panel. jQuery has another useful function called .each that lets you loop through an array and perform an action on individual items.

	metro.getBusRoutes = function()
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/',
			function(data)
			{
				//loop through each item
				$.each(data.items, function(i,item){
					console.log(item.display_name);
				});
			}
		);
	}

The jQuery call for .each says to loop through every “data.items” object (which we know there are 176 of), and then perform a function on each object. The function call “function(i,item)” has two parameters:

- “i” is the number in the array, starting from “0” (zero)
- “item” is the object that holds the data values, in this case “display_name” and “id”

By adding a trace for each “item.display_name”, we should get a list of all the stops in our console window.

list of stops in console

Now all we have to do is display the data in our sidebar instead of the console window. Our HTML file already has a placeholder for our bus stops, it is a DIV with a unique “id” value of “stoplist”. We can use jQuery’s append function to add text to this DIV. All jQuery functions begin with the dollar ($) sign. jQuery functions can be applied to elements on a web page by “calling” them by their ID values. For example, you can call the “stoplist” DIV using this jQuery syntax:

	$(‘#stoplist’).{some jQuery function};

The pound sign (#) in front of the word “stoplist” symbolizes that you are “calling” for an element’s ID value. Using this syntax, let’s append some text to the “stoplist” div. Notice that we are also tacking on a “<br>” (line break) at the end of each item.

	//get bus routes
	metro.getBusRoutes = function()
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/',
			function(data)
			{
				console.log(data)
				//loop through each item
				$.each(data.items, function(i,item){
					//add bus stops to the side panel
					$('#stoplist').append(item.display_name + '<br>');
				});

			}
		);
	}

Hurray! You should now see an (endless) list of all the bus routes Metro offers in your side panel.

# Part 2
## Chapter 7: Map the stops (15 minutes)

We have successfully retrieved data from Metro’s API using jQuery. Now it is time to put mapping back on the table! Since we now have a list of route numbers in our side panel, this tutorial will:

- make each route in the side panel into hyperlink that when clicked, will display the bus stop locations for that route on the map
- create a function called “mapBusStops()” that will do this task based on the route ID you feed it

Since we know the route ID for each bus line, we can now make a new call to the Metro API.  Take the following call as an example:

http://api.metro.net/agencies/lametro/routes/704/sequence/

This call will return all the stops for route number 704, including their latitude and longitude coordinates.  You can change the route number in the URL to get the location of stops for any of the other 176 routes available.  

For example, the following calls are for different routes:

http://api.metro.net/agencies/lametro/routes/102/sequence/
http://api.metro.net/agencies/lametro/routes/215/sequence/

For each call, you get the following attributes:

	items (array) -> display_name
	items (array) -> id
	items (array) -> latitude
	items (array) -> longitude

### Creating a function

Let’s create a function that uses jQuery to map these locations. First, define a global array variable that will “hold” every bus stop in a particular route. Let’s call it “busstop”. Arrays are defined with square brackets ([]).

	//bus stop location array
	metro.busstops = [];

Now let’s create the function that will make the jQuery call to the Metro API to get the bus stop locations. Make sure to put this function in the global space, and not within any other function.

	//map bus stops
	metro.mapBusStops = function(busnum)
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/sequence/', function(data)
		{
			$.each(data.items, function(i,item){
				console.log(item);
			});
		});
	}

	//map bus stops
	metro.mapBusStops = function(busnum)
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/sequence/', function(data)
		{
			$.each(data.items, function(i,item){
				console.log(i + ': ' + item.display_name);
				console.log(item.latitude);
				console.log(item.longitude);
			});
		});
	}

This function looks very similar to our previous function “getBusRoutes“. However, it has a required parameter for “busnum“, which is the numeric ID value for the requested bus route. The busnum variable is then inserted as part of the URL call made by the .getJSON function. This ensures that this function can accept any of the 176 bus routes, and return the correct locations for each. For now, let’s use the “trace” function to ensure that it is working. There are 3 trace calls to display the name, latitude and longitude values for each item returned by the API.

In order to “test” this function, let’s add a call to it in the “initialize” function, using route 20 as our test case:

	//Map bus route 20
	metro.mapBusStops(20);

Open the Chrome developer tools console window, and check to see that the your trace variables are being displayed correctly. If so, it should look like this:

trace bus stop locations

That’s great! We now see latitude and longitude numbers, and that is golden for the “mapper” in us. Let’s put those numbers to work and modify the content in the .each loop by adding the code to actually place a marker at each bus stop. 

Note: Most of the information on how to add placemarkers in leaflet are provided in their Quick Start Guide.

	//map bus stops
	metro.mapBusStops = function(busnum)
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/sequence/', function(data)
		{
			$.each(data.items, function(i,item){
				//create the lat/lon for this stop
				var thisbusstop = L.marker([item.latitude, item.longitude]).addTo(metro.map)
					.bindPopup(item.display_name);

				metro.busstops.push(thisbusstop); //adds this new stop to the busstop array
			});
		});
	}

You should now see a placemarker on every bus stop for route 20.

route 20 mapped

## Chapter 8: Use my icon (10 minutes)

While the nifty little blue leaflet icon may serve its purpose well, many times we want to use a different graphic/icon to represent what we are displaying on our map. Since we are mapping bus stops, let’s replace the leaflet marker with an icon with a bus.  In the course resources section, you will find an image “bus.png”. In your root folder, create a new folder and title it “images”. Put the bus.png file inside the images folder.

In the global section of your javascript code, add the following code to create an object that references your bus icon:

	// map markers
	metro.busicon = L.icon({
		iconUrl: 'images/bus.png',
		iconSize: [22, 22], // size of the icon
	});

Now that we have created a global object for our bus marker, let’s add it to the code that generates the bus stop. Find the metro.mapBusStops function in your javascript file, and add the code marked in red below:

	//map bus stops
	metro.mapBusStops = function(busnum)
	{
		//remove any existing bus stops
		metro.removeLayer();

		//get bus stops for busnum from metro API
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/sequence/', function(data)
		{
			// loop through each stop
			$.each(data.items, function(i,item){
				//create the marker for this stop
				var thisbusstop = L.marker([item.latitude, item.longitude],{icon:metro.busicon}).addTo(metro.map)
					.bindPopup(item.display_name);

				//add this new stop to the busstop array
				metro.busstops.push(thisbusstop); 
			});

			// zoom map to extent of all bus stops
			var group = new L.featureGroup(metro.busstops);
			metro.map.fitBounds(group.getBounds());
		});
	}

## Chapter 9: Zoom to route (5 minutes)

Now that you have mapped the locations of a given bus route, you may have noticed that the map window did not automatically zoom to display all of the bus stop locations. Fortunately, there is a nice leaflet function that allows you to zoom to the extent of a given “bounds”. Bounds is defined by a bounding box, and its size can be determined by the extent of all points that fall inside of it. In other words, we can create a leaflet “featureGroup” variable, add each bus stop location to it, and it will automatically adjust itself to generate a bounding box of all bus stop locations. You can then tell your maproom to “fit” the map to the bounds variable you created.

	//map bus stops
	metro.mapBusStops = function(busnum)
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/sequence/', function(data)
		{
			$.each(data.items, function(i,item){
				//create the lat/lon for this stop
				var thisbusstop = L.marker([item.latitude, item.longitude]).addTo(metro.map)
					.bindPopup(item.display_name);

				//add this new stop to the busstop array
				metro.busstops.push(thisbusstop); 
			});

			// zoom map to extent of all bus stops
			var group = new L.featureGroup(metro.busstops);
			metro.map.fitBounds(group.getBounds());
		});
	}

Now, when you refresh the page, the map should automatically zoom to the extent of all the stops on the requested route.

## Chapter 10: Click and map (10 minutes)

You have successfully created a series of functions that map every single bus stop of a given bus route.  Now you want to be able to use the route list in your side panel to dynamically generate their routes when you click on them.  In other words, you want to hyperlink the route numbers so that they show up on the map.

You created the mapBusStops function call to map the bus stop locations for a given route. You have added the following call in the “initialize” function.

	//Map bus route 20
	metro.mapBusStops(20);

First, let’s make sure to delete this line from the initialize function.

This example has a hard coded “20”. What we want to do is make the “20” dynamic, meaning that the value would be defined by whatever route a user clicks on.

Let’s look back at the code that displays our bus route numbers. This is part of the “getBusRoutes” function.

	//get bus routes
	metro.getBusRoutes = function()
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/',
			function(data)
			{
				console.log(data)
				//loop through each item
				$.each(data.items, function(i,item){
					console.log(item.display_name);
					//add bus stops to the side panel
					$('#stoplist').append(item.display_name + '<br>');
				});
			}
		);
	}

Here, we are appending the “item.display_name” value to the stoplist DIV. So, instead of appending just the display value, we need to append an entire hyperlink so that it calls the “mapBusStops” function, and feeds it the item.id value.

	//get bus routes
	metro.getBusRoutes = function()
	{
		$.getJSON('http://api.metro.net/agencies/lametro/routes/',
			function(data)
			{
				console.log(data)
				//loop through each item
				$.each(data.items, function(i,item){
					console.log(item.display_name);
					//add bus stops to the side panel
					$('#stoplist').append('<div onclick="metro.mapBusStops('+item.id+')">'+item.display_name+'</div>');
				});
			}
		);
	}

Now you should see that every route in your side panel is a hyperlink. Click on one of them, and it should map its route.

## Chapter 11: Removing routes (10 minutes)

You will notice, however, that every time you click on a new route, more and more icons keep piling up on your map. Soon, your entire maproom is covered with icons, and everything has gotten very sluggish. In order to avoid this, we need to remove any previous route before we add a new route. This ensures that only the route that the user has clicked on is visible at any given time.

The way that leaflet allows you to turn things on and off, is by using the “removeLayer” function. 

	metro.map.addLayer(marker)

And, to turn that something off:

	metro.map.removeLayer(marker)

In the case of our bus stop placemarkers, we have put each marker in the metro.busstops array. This means that in order to erase all the markers, you would have to do the following:

	metro.map.removeLayer(metro.busstops[0]);
	metro.map.removeLayer(metro.busstops[1]);
	metro.map.removeLayer(metro.busstops[2]);
	…
	…

But this is highly inefficient, and besides, each route that a user clicks on has a different number of bus stop locations. So, in order to delete all the markers for a given route, we need to simply loop through every busstop marker in the array. We will do so by creating a new function.

	//remove layer
	metro.removeLayer = function()
	{
		//check if busstops has values in it
		if (metro.busstops) 
		{
			//loop through each bus stop and remove it
			for (i in metro.busstops) 
			{
				metro.map.removeLayer(metro.busstops[i]);
			}
			// reset the busstops array to null
			metro.busstops = [];
		}
	}

Let’s break this function down.

- “if(busstop)” checks to see if there are any values in the busstop array. If so, it executes the following lines of code within the { }
- “for (i in busstop)” loops through every value in the busstop array
- metro.map.removeLayer(metro.busstops[i]) deletes the placemarker for that value in the array
- metro.busstops = []; resets the busstop array

Now you just need to call this function before you map a new route. Add the call to removeLayer in the “mapBusStops” function.

	//map bus stops
	metro.mapBusStops = function(busnum)
	{
		//remove any existing bus stops
		metro.removeLayer();

		//get bus stops for busnum from metro API
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/sequence/', function(data)
		{
			// loop through each stop
			$.each(data.items, function(i,item){
				//create the lat/lon for this stop
				var thisbusstop = L.marker([item.latitude, item.longitude]).addTo(metro.map)
					.bindPopup(item.display_name);

				//add this new stop to the busstop array
				metro.busstops.push(thisbusstop); 
			});

			// zoom map to extent of all bus stops
			var group = new L.featureGroup(metro.busstops);
			metro.map.fitBounds(group.getBounds());
		});
	}

## Chapter 12: real time buses (10 minutes)

The real value of having our map being fed with data coming directly from a transportation agency is in our ability to get “real time” data. LA Metro’s API, as with most other transportation agency’s with open data, gives us the location of every running bus on their routes. We get this information much in the same way we got the bus stops, by sending a URL call that includes the bus number. For example, to get real time buses on route 20, the call would be: 

http://api.metro.net/agencies/lametro/routes/20/vehicles/ 

*Source: http://developer.metro.net/introduction/realtime-api-overview/realtime-api-examples/ 

The key would then be to replace the number “20” with the appropriate route number triggered by a user click. 

Before we start though, let’s create another map marker for our “live bus”. Put the livebus.png file in your “images” folder, and create the global object for it:

	metro.livebusicon = L.icon({
		iconUrl: 'images/livebus.png',
		iconSize: [32, 32], // size of the icon
	});

Now create a new function that “gets” us a feed of real time buses and call it “metro.getLiveBus”. 

	//get bus routes
	metro.getLiveBus = function(busnum)
	{
		// get real time buses from metro API
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/vehicles/',
			function(data)
			{
				console.log(data)
				//loop through each item
				$.each(data.items, function(i,item){

					//create the marker for this bus
					var thisbusstop = L.marker([item.latitude, item.longitude],{icon:livebusicon}).addTo(metro.map)
						.bindPopup(item.display_name);

					//add this bus to the busstop array (so that we can delete it later)
					metro.busstops.push(thisbusstop); 
				});
			}
		);
	}

Finally, we need to “call” this function. Where do we call for the live bus function? One logical place for it would be at the very end of the metro.mapBusStops function, so that the live buses gets mapped along with the call to map each bus stop:

	//map bus stops
	metro.mapBusStops = function(busnum)
	{
		//remove any existing bus stops
		metro.removeLayer();

		//get bus stops for busnum from metro API
		$.getJSON('http://api.metro.net/agencies/lametro/routes/' + busnum + '/sequence/', function(data)
		{
			// loop through each stop
			$.each(data.items, function(i,item){
				console.log(i + ': ' + item.display_name);
				console.log(item.latitude);
				console.log(item.longitude);

				//create the marker for this stop
				var thisbusstop = L.marker([item.latitude, item.longitude],{icon:metro.busicon}).addTo(metro.map)
					.bindPopup(item.display_name);

				//add this new stop to the busstop array
				metro.busstops.push(thisbusstop); 
			});

			// zoom map to extent of all bus stops
			var group = new L.featureGroup(metro.busstops);
			metro.map.fitBounds(group.getBounds());
		});

		// let's also get the location of live buses
		metro.getLiveBus(busnum);
	}


