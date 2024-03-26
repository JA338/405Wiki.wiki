# **Demeter Device** #

# Hardware Pieces #
* LOLIN Arduino D1 Mini

![d1_mini_v4 0 0_5_16x9](https://github.com/JA338/405Wiki/assets/80926242/b91112a4-5458-4795-8fd5-14cb04e62a32)

* Waveshare DHT11 Temperature/Humidity Sensor

![DHT11-Sensor](https://github.com/JA338/405Wiki/assets/80926242/8c3ff4b9-c545-4c83-b1bf-72f4ee3e7d89)

* Addicore BH1750 Light Sensor Diode

![BH1750 jpg](https://github.com/JA338/405Wiki/assets/80926242/8996f5cf-480b-4b15-8e19-a10f82583c4f)

* Gikfun Capacitive Moisture Sensor

![modifiedsoilprobe_readytodeploy](https://github.com/JA338/405Wiki/assets/80926242/094721be-60e2-4f86-90c7-ef3f95a0255e)


## Driver Software ##
* Sample Arduino code for operating the DHT11 and Capacitive Moisture Sensors on the same system
```
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
#include <BH1750.h>
// Include the DHT11 library for interfacing with the sensor.
#include <DHT11.h>
#include <Wire.h>

// Create an instance of the DHT11 class.
// - For Arduino: Connect the sensor to Digital I/O Pin 2.
DHT11 dht11(2);
const int dry = 1000; // value for dry sensor
const int wet = 0; // value for wet sensor
unsigned long previous_time = 0;

void setup() {
  // Initialize serial communication to allow debugging and data readout.
  // Using a baud rate of 9600 bps.
  Serial.begin(9600);
  
  // Uncomment the line below to set a custom delay between sensor readings (in milliseconds).
  dht11.setDelay(500); // Set this to the desired delay. Default is 500ms.
  Wire.begin();
}

void loop() {
  int temperature = 0;
  int humidity = 0;

  // Attempt to read the temperature and humidity values from the DHT11 sensor.
  int result = dht11.readTemperatureHumidity(temperature, humidity);

  // Check the results of the readings.
  // If the reading is successful, print the temperature and humidity values.
  // If there are errors, print the appropriate error messages.
  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" °C\tHumidity: ");
  Serial.print(humidity);
  Serial.println(" %");

  int sensorVal = analogRead(A0);
  int percentageHumididy = map(sensorVal, wet, dry, 100, 0); 
  Serial.print(percentageHumididy);
  Serial.println("%");   
   // send the data to the server
  if (WiFi.status() == WL_CONNECTED) { //Check WiFi connection status

    //set up http and wifi clients
    WiFiClient wifiClient;
    HTTPClient http;
    // make object and connect to server
    http.begin(wifiClient, "http://192.168.1.191:7287");


    // add headers
    http.addHeader("Content-Type", "html");
    // send the data
    int httpCode = http.POST("{data :" + String(sensorVal) + ", sensor : 0}"); 
    //Send the request

    http.end();   //Close connection
 
  }
  // reconnect if needed
    unsigned long current_time = millis(); // number of milliseconds since the upload

  // checking for WIFI connection
  if ((WiFi.status() != WL_CONNECTED) && (current_time-previous_time >=3000)) {
    Serial.print(millis());
    Serial.println("Reconnecting to WIFI network");
    WiFi.disconnect();
    WiFi.reconnect();
    previous_time = current_time;
  }
  delay(1000);    //Send a request every 30 seconds


}
```
## Circuit Diagrams for Wiring Hardware to Arduino ##

![assamble_9ugUblqIQY](https://github.com/JA338/405Wiki/assets/80926242/788a93b3-2698-4d56-95d8-f59808362966)

![fattah_47iJXzLSS1](https://github.com/JA338/405Wiki/assets/80926242/9503007b-6d22-4195-add0-a962a0ab306e)

