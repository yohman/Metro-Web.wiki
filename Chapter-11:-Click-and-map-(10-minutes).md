You have successfully created a series of functions that map every single bus stop of a given bus route.  Now you want to be able to use the route list in your side panel to dynamically generate their routes when you click on them.  In other words, you want to hyperlink the route numbers so that they show up on the map.

You created the mapBusStops function call to map the bus stop locations for a given route. You have added the following call in the “initialize” function.

```javascript
//Map bus route 20
metro.mapBusStops(20);
```

First, let’s make sure to delete this line from the initialize function.

This example has a hard coded “20”. What we want to do is make the “20” dynamic, meaning that the value would be defined by whatever route a user clicks on.

Let’s look back at the code that displays our bus route numbers. This is part of the “getBusRoutes” function.

```javascript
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
				$('#stoplist').append('<div class="well well-sm">' + item.display_name + '</div>');
			});
		}
	);
}
```
Here, we are appending the “item.display_name” value to the stoplist DIV. So, instead of appending just the display value, we need to append an entire hyperlink so that it calls the “mapBusStops” function, and feeds it the item.id value.

```javascript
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
				$('#stoplist').append('<div class="well well-sm" onclick="metro.mapBusStops('+item.id+')">' + item.display_name + '</div>');
			});
		}
	);
}
```

Now you should see that every route in your side panel is a hyperlink. Click on one of them, and it should map its route.
