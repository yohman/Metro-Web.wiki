###jQuery

Now, we are going to bring jQuery into our project. jQuery is a javascript library that allows us to do more with less, or, as their official slogan goes, "write less, do more". What does that mean? It means that jQuery gives us access to code snippets that do a lot of the heavy lifting for us with just a few lines of code, including for example, grabbing data from external sites and parsing it with ease. Take some time to learn more about what jQuery is, how it is used, and why it is useful for javascript development.

- [jQuery](http://jquery.com/)
- [jQuery Learning Center](http://learn.jquery.com/)
- [A nice explanation about what jQuery is](http://www.1stwebdesigner.com/css/taking-a-closer-look-at-jquery/)

Let's add this useful library into our project. Believe it or not, this is accomplished by adding a single line of code to our project. Add the following reference to jQuery to your index.html  file, between the < body >  tags, above your javascript and css calls:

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
