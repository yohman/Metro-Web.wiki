You will notice, however, that every time you click on a new route, more and more icons keep piling up on your map. Soon, your entire maproom is covered with icons, and everything has gotten very sluggish. In order to avoid this, we need to remove any previous route before we add a new route. This ensures that only the route that the user has clicked on is visible at any given time.

The way that leaflet allows you to turn things on and off, is by using the “removeLayer” function. 

```javascript
metro.map.addLayer(marker)
```

And, to turn that something off:

```javascript
metro.map.removeLayer(marker)
```

In the case of our bus stop placemarkers, we have put each marker in the metro.busstops array. This means that in order to erase all the markers, you would have to do the following:

```javascript
metro.map.removeLayer(metro.busstops[0]);
metro.map.removeLayer(metro.busstops[1]);
metro.map.removeLayer(metro.busstops[2]);
…
…
```

But this is highly inefficient, and besides, each route that a user clicks on has a different number of bus stop locations. So, in order to delete all the markers for a given route, we need to simply loop through every busstop marker in the array. We will do so by creating a new function.

```javascript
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
```

Let’s break this function down.

- “if(busstop)” checks to see if there are any values in the busstop array. If so, it executes the following lines of code within the { }
- “for (i in busstop)” loops through every value in the busstop array
- metro.map.removeLayer(metro.busstops[i]) deletes the placemarker for that value in the array
- metro.busstops = []; resets the busstop array

Now you just need to call this function before you map a new route. Add the call to removeLayer in the “mapBusStops” function.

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
```
