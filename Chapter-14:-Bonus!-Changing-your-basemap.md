At this point, you may be wondering, can I change the basemap? Luckily, there are many free tile service providers that gives us many options to choose from. Here is a good source for freely available basemaps that can be used in Leaflet:

https://leaflet-extras.github.io/leaflet-providers/preview/

One visual strategy to make the important data "pop" to the user to mute the basemap by using a grayscale pallette in the background, and highlight the bus stops in color. I particularly like the maps provided by [stamen maps](http://maps.stamen.com/#terrain/12/37.7706/-122.3782).

```javascript
// https: also suppported.
var Stamen_TonerLite = L.tileLayer('http://stamen-tiles-{s}.a.ssl.fastly.net/toner-lite/{z}/{x}/{y}.{ext}', {
	attribution: 'Map tiles by <a href="http://stamen.com">Stamen Design</a>, <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>',
	subdomains: 'abcd',
	minZoom: 0,
	maxZoom: 20,
	ext: 'png'
});
```

We can use this basemap to our application by adding it to our metro.init function:

```javascript
metro.init = function()
{
	console.log("hello world")
	metro.map = L.map('map').setView([34.0522, -118.2437], 10);

	Stamen_TonerLite = L.tileLayer('http://stamen-tiles-{s}.a.ssl.fastly.net/toner-lite/{z}/{x}/{y}.{ext}', {
		attribution: 'Map tiles by <a href="http://stamen.com">Stamen Design</a>, <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>',
		subdomains: 'abcd',
		minZoom: 0,
		maxZoom: 20,
		ext: 'png'
	}).addTo(metro.map);

	metro.getBusRoutes();
	//Map bus route 20
	metro.mapBusStops(10);

}
```