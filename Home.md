This Application is my Final year project in Dundalk Institute of Technology. 
I am developing an application that allows users, that are new to an area, find routes around town. A possible scenario to explain this is, when a student in their first year of college moves in to a new town or city and would like to know what are the best ways to get there. These routes will be recorded and provided by other users. So, from their supplier/ provider side. A user starts at location, like college apartments. Starts to record their route. Walks to Location B stops recording and then when they wish to share they upload the route to the server.
The main components of the application are: 
* SQLite for temporary coordinate storage. 
* Location Manager for retrieval of geographic coordinates of the user using the built-in GPS sensor. (user will be able to set how often the coordinates are recorded every 1 meter or 5 etc. a recommended value will be set after testing)
* OSM maps instead of Google maps for offline use. OSM provide map tiles that are made up of vector maps rather than bit maps. Storing an entire country with OSM requires less space.
* Use of osmdroid and osmbonuspack libraries for various functions like drawing poly lines on OSM maps in the Map View.  Another feature is Points of Interest which requires an login to use the library but I will probably use this in a future release.
* Saving the list of coordinates for one route to a file. This is achieved by passing the SQLite table of coordinates into an ArrayList and then serializing the ArrayList.
These functions have already been implemented in the next release I plan to add a server to store uploaded routes. Points of Interest, which will be like saving one route to file however, there will be no line connecting the dots. Waypoints will also require more than just coordinates there will possibly be a name and/or a note to them so that will possibly be stored a s a geojson file for Points of Interest. Another function that is on my would like list is to display all routes to a single destination that a user searches, which in turn will show few routes but some may be overlapping which in turn will reassure the user that yes this route is good.

During the development of this application I had to take advantage of some online tutorials and guides thy are as follows:
* https://www.youtube.com/watch?v=BXTanDpOTVU& Used to get input Dialog (not yet implemented but will be added to get user input for a route name).
* https://www.youtube.com/watch?v=LsbYu-j6_TE& Used to retrieve data from SQLite database table.
* https://www.youtube.com/watch?v=sK15YvRIdqY Used to retrieve data from SQLite database table.
* https://www.youtube.com/watch?v=cp2rL3sAFmI& Used for database Creation.
* https://www.youtube.com/watch?v=lvcGh2ZgHeA Used to get user location function be done in a service.
* https://www.youtube.com/watch?v=X93-NXH-JgA This was used to get an understanding how to use osmdroid and create a mapview.
* https://www.youtube.com/watch?v=hWcA5LL27Ms Interesting solution to a disappearing line when the zoom level is 15 or higher. This is caused by how osmdroid draws polylines and if the second coordinate is not visible on the screen then the line is not visible, that is my understanding of the issue.
