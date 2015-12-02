The project will be organized as a server application having two client types ( a web client and a Android mobile application).

The server is a multi-layer ASP.NET MVC application, as described below: 

* The Domain Layer - will be used to describe the business model. It will contain the definitions of the entities
* The Data Layer - will be used to communicate with a MS SQL database. This is managed by Entity Framework, in it's Code-First variation
* The Application Layer - will expose the application logic. This is where the services can be found.
* The Web (Client) Layer - will contain the front-end and the web API.

Data Input-Output
![Input Output](images/Input-Output Diagram.png)

The Android mobile application is a client application that will be used to display data retrieved by server and using Google Places API for Android. Some of the main features provided by this API that will be used are described below:

* Autocomplete when searching for a place - The autocomplete service in the Google Places API for Android returns place predictions in response to a text-based location search query
* Current place - the place where the device is last known to be located. The API returns a list of likely places and an indication of the relative likelihood for each place.
* Place picker - The PlacePicker provides a UI dialog that displays an interactive map and a list of nearby places, including places corresponding to geographical addresses and local businesses. User can choose a place, and the app can then retrieve the details of the selected place.
* Point of interest details - provides app with rich information about places, including the place's name and address, the geographical location specified as latitude/longitude coordinates, the type of place (such as night club, pet store, museum), and more. To access this information for a specific place, the place ID can be used, a stable identifier that uniquely identifies a place.
* Access high-quality photos of a place.
* Accurate place detection at low power with WiFi scan.
