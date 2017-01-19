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
