You now have your application ready for some real development action. Your folder structure is set, your html, stylesheet, and javascript files are ready to go, and the jQuery and Bootstrap  libraries have been included. Now all we need is an interactive map! Let’s get started with this.

### Create a leaflet map

Our HTML code reveals it calls yet another javascript library: Leaflet.  Leaflet is an open source javascript library that allows anybody to include interactive maps on their website. First, let’s look at your HTML code. Find the reference for a div with an id for map:

	<div class="col-xs-6" id="map"></div>
 
However, no map shows up, in fact, the entire content in the left panel is empty. The map will be created and added to this div using javascript. 

First, let's head over to the leaflet website (http://leafletjs.com/) and find out how to generate a map.

Now open the metro.js javascript file in Sublime. Look for the function metro.init, and paste the code for a map in between the squiggly brackets { }. Make sure to change the latitude and longitude values to that of Los Angeles. You can do find out the exact coordinates by googling "Los Angeles latitude". Your final init function code should look like this:

```javascript
metro.init = function()
{
	console.log("hello world")
	metro.map = L.map('map').setView([34.0522, -118.2437], 10);
		L.tileLayer('http://{s}.tile.osm.org/{z}/{x}/{y}.png', {
		attribution: '&copy; <a href="http://osm.org/copyright">OpenStreetMap</a> contributors'
	}).addTo(metro.map);
}
```

