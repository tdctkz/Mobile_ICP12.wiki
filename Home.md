# Welcome to the Mobile_ICP12 wiki!
## Programming elements:
RESTful Services, ListView, Adapter, Recycling, Multi-Threading, and Async Task
***
Github link: [https://github.com/UMKC-APL-WebMobileProgramming/ICP10-tdctkz](https://github.com/UMKC-APL-WebMobileProgramming/ICP10-tdctkz)
***
### [Source code](https://github.com/tdctkz/Mobile_ICP10/tree/main/sources/EarthquakeApp)
* **TODO: 1. Create a URL from the requestUrl string and make a GET request to it.**

Add the ability to create a new URL, retrieve information from it and save it as a JSON string, then parse the string to retrieve the required information.

* **TODO: 2. Read from the Url Connection and store it as a string(jsonResponse)**

In order to save the data to read the URL. From the URL, I retrieve the contents using the openStream method.

* **TODO: 3. Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of"mag","place","time","url"f or every earth quake and create corresponding Earthquake objects with them. Add each earthquake object to the list(earthquakes) and return it.**

To extract desired values, I would have to parse the string I created. This can be done with the JSONObject class. An object of JSON is created which will be useful for storing information. Then create objects that will access the information I am looking for. The getJSONObject method will allow to return a JSON object and the getString method will return a string from the specified key.

* **TODO: 4. Create a new intent to view the earthquake URI.Send the intent to launch a new activity**

 Intent browserIntent = new Intent(Intent.ACTION_VIEW, earthquakeUri);

 startActivity(browserIntent);//opens info in new browser

* **TODO 5: Add internet permission**

In the AndroidManifest.xml file I added the internet permission for the code to work in the application. 

### [Output](https://github.com/tdctkz/Mobile_ICP10/tree/main/documents)
![](https://github.com/tdctkz/Mobile_ICP10/blob/main/documents/Output1.png)
![](https://github.com/tdctkz/Mobile_ICP10/blob/main/documents/Output2.png)
![](https://github.com/tdctkz/Mobile_ICP10/blob/main/documents/Output3.png)
![](https://github.com/tdctkz/Mobile_ICP10/blob/main/documents/Output4.png)
![](https://github.com/tdctkz/Mobile_ICP10/blob/main/documents/Output5.png)