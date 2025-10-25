# REST API CLIENT 

Name:- DIVYA JAYANT KHACHANE 
COMPANY:- CODETECH IT SOLUTION 
DOMAIN:- JAVA PROGRAMMING 
TASK2:- REST API CLIENT 
DURATION:- 4 WEEKS 
MENTOR:- NEELA SANTHOSH KUMAR 
ID:-CTO4DR697

# WRITE A JAVA APPLICATION THAT CONSUMES A PUBLIC REST API AND DISPLAYS THE DATA IN A STRUCTURED FORMAT


        import java.io.*;
        import java.net.*;
        import org.json.JSONObject;
        
        public class WeatherApp 
        {
            public static void main(String[] args) throws IOException 
            {
                
                String apiKey = "YOUR_API_KEY";  // Your API key from OpenWeatherMap
                String city = "London";  // City name (change as needed)
                
                // URL for the OpenWeatherMap API
                String urlString = "http://api.openweathermap.org/data/2.5/weather?q=" + city + "&appid=" + apiKey + "&units=metric";
                
                // Create a URL object and establish a connection
                URL url = new URL(urlString);
                HttpURLConnection connection = (HttpURLConnection) url.openConnection();
                connection.setRequestMethod("GET");
        
                // Read the response
                BufferedReader reader = new BufferedReader(new InputStreamReader(connection.getInputStream()));
                String line;
                StringBuilder response = new StringBuilder();
                
                while ((line = reader.readLine()) != null) 
                {
                    response.append(line);
                }
                reader.close();
        
                // Parse JSON response
                JSONObject jsonResponse = new JSONObject(response.toString());
                
                // Extract weather data from the response
                String cityName = jsonResponse.getString("name");
                double temperature = jsonResponse.getJSONObject("main").getDouble("temp");
                int humidity = jsonResponse.getJSONObject("main").getInt("humidity");
                String description = jsonResponse.getJSONArray("weather").getJSONObject(0).getString("description");
        
                // Display weather data
                System.out.println("Weather Information for " + cityName + ":");
                System.out.println("Temperature: " + temperature + "°C");
                System.out.println("Humidity: " + humidity + "%");
                System.out.println("Description: " + description);
            }
        }

        
  OUTPUT:-
  
    <img width="563" height="694" alt="Image" src="https://github.com/user-attachments/assets/f64b18be-2f3a-4cd9-b2d6-bfdb6af953ec" />

-Description:-

This project is about creating a Java application that connects to a public REST API (like the OpenWeatherMap API) to get real-time weather data and show it to users in an easy-to-read way.
The main goal is to learn how to:

    Send and receive data over the internet using HTTP requests.
    Read and understand JSON responses.
    Display useful information (like temperature, humidity, and weather conditions) neatly on a web page.

    

# DELIVERABLE: A JAVA PROGRAM THAT HANDLES HTTP REQUESTS AND PARSES JSON RESPONSES



            import java.io.IOException;
            import java.net.URI;
            import java.net.http.HttpClient;
            import java.net.http.HttpRequest;
            import java.net.http.HttpResponse;
            import java.time.Duration;
            import com.google.gson.Gson;
            import com.google.gson.JsonElement;
            import com.google.gson.JsonObject;
            import com.google.gson.JsonParser;
            
            public class Main 
            {
                private static final HttpClient client = HttpClient.newBuilder()
                    .connectTimeout(Duration.ofSeconds(10))
                    .build();
                private static final Gson gson = new Gson();
            
                public static void main(String[] args) 
              {
                    try 
                      {
                        System.out.println("== HTTP GET Example ==");
                        String getUrl = "https://jsonplaceholder.typicode.com/posts/1";
                        String getResponse = sendGet(getUrl);
                        System.out.println("Raw response:\n" + getResponse + "\n");
            
                        System.out.println("Parsed (Gson) fields:");
                        parseAndPrintJson(getResponse);
            
                        System.out.println("\n== HTTP POST Example ==");
                        String postUrl = "https://jsonplaceholder.typicode.com/posts";
                        JsonObject payload = new JsonObject();
                        payload.addProperty("title", "foo");
                        payload.addProperty("body", "bar");
                        payload.addProperty("userId", 1);
            
                        String postResponse = sendPostJson(postUrl, payload.toString());
                        System.out.println("Raw POST response:\n" + postResponse + "\n");
            
                        System.out.println("Parsed POST response:");
                        parseAndPrintJson(postResponse);
            
                    } catch (Exception e) {
                        System.err.println("Error: " + e.getMessage());
                        e.printStackTrace();
                    }
                }
            
                // Sends an HTTP GET and returns the response body as String
                public static String sendGet(String url) throws IOException, InterruptedException 
              {
                    HttpRequest req = HttpRequest.newBuilder()
                        .uri(URI.create(url))
                        .timeout(Duration.ofSeconds(10))
                        .GET()
                        .header("Accept", "application/json")
                        .build();
            
                    HttpResponse<String> resp = client.send(req, HttpResponse.BodyHandlers.ofString());
                    int status = resp.statusCode();
                    if (status >= 200 && status < 300) 
                    {
                        return resp.body();
                    } else {
                        throw new IOException("GET request failed: HTTP " + status + " - " + resp.body());
                    }
                }
            
                // Sends a JSON POST and returns response body
                public static String sendPostJson(String url, String jsonPayload) throws IOException, InterruptedException 
              {
                    HttpRequest req = HttpRequest.newBuilder()
                        .uri(URI.create(url))
                        .timeout(Duration.ofSeconds(10))
                        .POST(HttpRequest.BodyPublishers.ofString(jsonPayload))
                        .header("Content-Type", "application/json")
                        .header("Accept", "application/json")
                        .build();
            
                    HttpResponse<String> resp = client.send(req, HttpResponse.BodyHandlers.ofString());
                    int status = resp.statusCode();
                    if (status >= 200 && status < 300) 
                    {
                        return resp.body();
                    } else {
                        throw new IOException("POST request failed: HTTP " + status + " - " + resp.body());
                    }
                }
            
                // Parse JSON and print some fields generically
                public static void parseAndPrintJson(String json) 
              {
                    try 
                      {
                        JsonElement el = JsonParser.parseString(json);
                        if (el.isJsonObject()) 
                        {              
                            JsonObject obj = el.getAsJsonObject();
                            // print all top-level name=value
                            for (String key : obj.keySet()) 
                            {
                                JsonElement val = obj.get(key);
                                System.out.printf("%s: %s\n", key, val.isJsonPrimitive() ? val.getAsString() : val.toString());
                            }
                        } else {
                            System.out.println("Response is not a JSON object: " + el);
                        }
                    } catch (Exception e) 
                      {
                        System.err.println("Failed to parse JSON: " + e.getMessage());
                    }
                }
            }

  
