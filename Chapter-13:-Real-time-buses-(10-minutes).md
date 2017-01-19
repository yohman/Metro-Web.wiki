The real value of having our map being fed with data coming directly from a transportation agency is in our ability to get “real time” data. LA Metro’s API, as with most other transportation agency’s with open data, gives us the location of every running bus on their routes. We get this information much in the same way we got the bus stops, by sending a URL call that includes the bus number. For example, to get real time buses on route 20, the call would be: 

http://api.metro.net/agencies/lametro/routes/20/vehicles/ 

*Source: http://developer.metro.net/introduction/realtime-api-overview/realtime-api-examples/ 

The key would then be to replace the number “20” with the appropriate route number triggered by a user click. 

Before we start though, let’s create another map marker for our “live bus”. Put the livebus.png file in your “images” folder, and create the global object for it:

![](https://github.com/yohman/Metro-Web/blob/master/images/livebus.png?raw=true)

```javascript
metro.livebusicon = L.icon({
	iconUrl: 'images/livebus.png',
	iconSize: [32, 32], // size of the icon
});
```

Now create a new function that “gets” us a feed of real time buses and call it “metro.getLiveBus”. 

```javascript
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
				var thisbusstop = L.marker([item.latitude, item.longitude],{icon:metro.livebusicon}).addTo(metro.map)
					.bindPopup(item.display_name);

				//add this bus to the busstop array (so that we can delete it later)
				metro.busstops.push(thisbusstop); 
			});
		}
	);
}
```

Finally, we need to “call” this function. Where do we call for the live bus function? One logical place for it would be at the very end of the metro.mapBusStops function, so that the live buses gets mapped along with the call to map each bus stop:

```javascript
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
```

