Now that you have mapped the locations of a given bus route, you may have noticed that the map window did not automatically zoom to display all of the bus stop locations. Fortunately, there is a nice leaflet function that allows you to zoom to the extent of a given “bounds”. Bounds is defined by a bounding box, and its size can be determined by the extent of all points that fall inside of it. In other words, we can create a leaflet “featureGroup” variable, add each bus stop location to it, and it will automatically adjust itself to generate a bounding box of all bus stop locations. You can then tell your maproom to “fit” the map to the bounds variable you created.

```javascript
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
```

Now, when you refresh the page, the map should automatically zoom to the extent of all the stops on the requested route.
