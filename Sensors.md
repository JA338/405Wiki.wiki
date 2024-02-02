### Sensors ### 

The sensors page is designed to allow a user to type in a sensor name, sensor type, and group names if the sensor is a part of a group. The basic layout for the page is formed by this code block

```
<head>
        <title>Sensors</title>
    </head>
    <body>
        <h1 id="titlename">Configure Sensors:</h1>
        <hr />
        <form action="/Sensors.cshtml.cs" method ="get">
            <label>
                Sensor name:
            </label>
            @* This takes in the user input for storing*@
            <input type="text" id="sensorname"/>
            <label> Group name: </label>
            <input type="text" id="groupname"/>
            <label> Sensor type: </label>
            <button onclick="addRow(sensorname,groupname);" type="button">Submit</button>
        </form>
``` 

(Presently...)

Graphs currently display random data. Once Sensor data is being inputted and saved, over a period of time, graphs will use data from that period for the graphs rather than the present data. 

Much of the charts actually function rather simply using more built in options than I(Christian) originally thought possible.

Included presently is,
   - Bar chart

![image](https://github.com/JA338/405Wiki/assets/75494575/ea48cc9c-5983-4194-8ff9-be4cf977c98d)


   - Pie Chart

![image](https://github.com/JA338/405Wiki/assets/75494575/7e10c816-f9b8-4bdc-9bd8-54e3078daf4f)
 

   - Line Chart

![image](https://github.com/JA338/405Wiki/assets/75494575/b74f3c7c-777e-4578-a039-700afe70fc99)


   - Scatter Chart (this one may not be used. It is simply what i started with when attempting to learn.)

![image](https://github.com/JA338/405Wiki/assets/75494575/e7332936-be6d-48a7-aeac-89c948fb1860)
