Setting up your coding environment

In order to create our web map, we need to make sure we have the right coding environment to work with. While there are many different ways to do so, this course will use the following applications:

- Text editor: [Sublime Text 3](https://www.sublimetext.com/3)
- Web browser: [Google Chrome](https://www.google.com/chrome/browser/desktop/)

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
