While the nifty little blue leaflet icon may serve its purpose well, many times we want to use a different graphic/icon to represent what we are displaying on our map. Since we are mapping bus stops, let’s replace the leaflet marker with an icon with a bus.  In the course resources section, you will find an image “bus.png”. In your root folder, create a new folder and title it “images”. Put the bus.png file inside the images folder.

![](https://github.com/yohman/Metro-Web/blob/master/images/bus.png?raw=true)

In the global section of your javascript code, add the following code to create an object that references your bus icon:

```javascript
// map markers
metro.busicon = L.icon({
	iconUrl: 'images/bus.png',
	iconSize: [22, 22], // size of the icon
});
```

Now that we have created a global object for our bus marker, let’s add it to the code that generates the bus stop. Find the metro.mapBusStops function in your javascript file, and add the code marked in red below:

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
```
