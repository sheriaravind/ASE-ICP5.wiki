ASE ICP-5 Document.

Name: Aravind Sheri, Class_Id - 36, Team - 10-2:

Technical Partner:
Name: Sharath Koppu, Class_ID - 13, Team - 10-2
Wiki Document Link: https://github.com/sharathk91/ASE-ICP-Spring-2018/wiki/ICP-%235:-Google-Maps-API

Problem Statement: Creating an Android Application for showing the users current location using Google Maps API.

Source Code Link: https://github.com/sheriaravind/ASE-ICP5/tree/master/Source/SourceCode

Steps for Creating the Application.

1. Created a Android Project(Geo_Location) with Google Maps Activity in the project.
2. Created a Google Maps API Key to use in the program.
3. Added user permission tabs in the AndroidManifest.xml file so that we will be able to retrieve the users present location.
4. Initiated Location Manager system Service to get the location service in the MapsActivity file.
5. Using Location Manager we can get Network Provider so that we can get the latitude and Longitude of the current location using Network Provider.
6. Using Network Provider we can get Latitude and Longitude for the current position.
      latitude = location.getLatitude();
      longitude = location.getLongitude();
      LatLng latLng = new LatLng(latitude,longitude);
7. Added the Latitude, Longitude object to the Camera Factory to get the view of the passed Latitude and Longitude.
8. Run the app in the Android Emulator to get the current location.

Application Screenshots:

1. Google Maps API Key.
![Google Maps API Keys](https://raw.githubusercontent.com/sheriaravind/ASE-ICP5/master/Documentation/Images/GoogleAPIKeys.PNG)

2. Geo_Location Project.
![Geo_location Project ](https://raw.githubusercontent.com/sheriaravind/ASE-ICP5/master/Documentation/Images/Geo_Location%20Project.PNG)

3. Latitude and Longitude Code.
![Latitude and Longitude](https://raw.githubusercontent.com/sheriaravind/ASE-ICP5/master/Documentation/Images/Latitude%20and%20Longitude.PNG)

4. Launching the App in Android Emulator.
![Running the App](https://raw.githubusercontent.com/sheriaravind/ASE-ICP5/master/Documentation/Images/RunTheApp.PNG)

5. Output showing the current Location.
![Current Location](https://raw.githubusercontent.com/sheriaravind/ASE-ICP5/master/Documentation/Images/Current%20Location.PNG)













