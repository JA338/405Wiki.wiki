### Controllers ###

The controllers page displays all of the controllers the user has connected to the software. A user is able to setup a controller with it begin given an id number, the name of the sensor/group connected to the controller, and an option to turn it off or on.

```
        <head>
            <title>Controllers</title>
        </head>
        <body>
            <h1 id="titlename">Controllers:</h1>
            <hr />
            <form method="post">
                <label>
                    Controller ID:
                </label>
                <input type="text" id="controllerID"/>
                <label> Sensor name or Group name:</label>
                <input type = "text" id="SensorGroup"/>
                <label> Action:</label>
                <input type="Radio" id="On"/>On
                <input type="Radio" id="Off"> Off
                <button onclick="displayCont(controllerID,SensorGroup);" type="button">Submit</button>
            </form>
```
This sets up the basic framework for the controllers page, similar to the sensors page. 
Displaying the user's input is done using:

```
            <hr />
            <table bgcolor="black">
                <tr bgcolor="grey">
                    <th>Controller ID:</th>
                    <th>Sensor or Group of sensors</th>
                    <th> On/Off </th>
                </tr>
                <tr bgcolor="lightgrey" align="center">
                    <td id="Cid">123456</td>
                    <td id="SenoGroup">GroupName</td>
                    <td id="Act">Off</td>
                </tr>
            </table>
            <script>
                function displayCont(Con, Sens) { 
                    let ConID = Con.value;
                    let Sen = Sens.value;
                    @*I could not figure out how to get the "radio" to change the value in the table*@
                    @*  Act = Act.value *@
                    document.getElementById("Cid").innerHTML = ConID;
                    document.getElementById("SenoGroup").innerHTML = Sen;
                    @* document.getElementById("Act").innerHTML = Act; *@
                }
            </script>
```