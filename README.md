# Weather-app
# USING JAVA SERVLET JSP

## Description
WeatherApp is a Java-based web application built using Servlets, JSP, HTML, CSS, and JavaScript. The application integrates with the OpenWeatherMap API to retrieve real-time weather information for a user-specified city and present it in a user-friendly interface.

## Features
Retrieve weather details based on the city name entered by the user
Display current weather information, including:
  * Temperature
  * Humidity
  * Wind speed
  * Visibility
  * Cloud coverage
  * Weather conditions

## Technologies Used
* Java Servlets
* JavaServer Pages (JSP)
* HTML
* CSS
* JavaScript
* Gson library (for JSON parsing)
* OpenWeatherMap API

## Setup Instructions
1. Install an IDE such as **Eclipse** or **IntelliJ IDEA**.
2. Download and install **Apache Tomcat 10.1.1**.
3. Configure Apache Tomcat in Eclipse:

   * Navigate to `Window` → `Preferences`
   * Go to `Server` → `Runtime Environments`
   * Click `Add` and select `Apache Tomcat v10.1.1`
   * Provide the Tomcat installation directory and complete the setup
4. Clone the repository to your local machine:
   git clone <repository_url>

5. Import the project into Eclipse:
   * Go to `File` → `Import`
   * Select `Existing Projects into Workspace`
   * Choose the cloned project directory and import it
6. Ensure the **Gson library** is available in `src/webapp/WEB-INF/lib`. If not, add it manually and include it in the build path.
7. Generate an API key from **OpenWeatherMap** and replace the placeholder `myApiKey` in `MyServlet.java` with your actual key.
8. Run the project on Apache Tomcat:

   * Right-click the project → `Run As` → `Run on Server`
   * Select the configured Tomcat server
9. Access the application in your browser (default):

   ```
   http://localhost:8080/WeatherApp
   ```

## API Integration Using Servlet
* A Java servlet (`MyServlet.java`) handles HTTP requests.
* The `doPost()` method retrieves the city name submitted via the form.
* An API URL is dynamically constructed using the city name and API key to fetch weather data.

### HTTP Request Handling
* `HttpURLConnection` is used to connect to the OpenWeatherMap API.
* A GET request is sent, and the response is read using input streams.

### Processing the API Response
* The response is received in JSON format.
* The Gson library parses the JSON into a `JsonObject`.
* Relevant weather parameters such as temperature, humidity, wind speed, visibility, cloud cover, and weather condition are extracted.

### Setting Request Attributes
* Extracted weather data, along with city name, date, and time, are stored as request attributes using `HttpServletRequest.setAttribute()`.

### Forwarding to JSP
* The request is forwarded to `index.jsp` using `RequestDispatcher.forward()` for data presentation.

## Displaying Data in JSP
* The JSP page (`index.jsp`) uses HTML along with JSP Expression Language (EL).
* Weather data is accessed via request attributes using `${attributeName}` syntax and displayed dynamically on the UI.


