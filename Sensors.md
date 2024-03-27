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
The table itself, along with the script that allows it to stack the user input onto the table were created using the code block

```
       <hr />
        <table id="senTable"  bgcolor="black">
                <tr bgcolor="grey">
                    <th>Sensor Name</th>
                    <th>Group Number</th>
                </tr>
            <tr bgcolor="lightgrey" align="center"> 
            </tr>
        </table>
        <script>
            @* This function changes the default values in the table to what the user inputs*@
            function addRow(sensor, group) {
                let sensorname = sensor.value;
                let groupname = group.value;
                var table = document.getElementById("senTable");
                var row = table.insertRow(1);
                row.style.backgroundColor = "#D3D3D3"
                var cell1 = row.insertCell(0);
                var cell2 = row.insertCell(1);
                cell1.innerHTML = sensorname;
                cell2.innerHTML = groupname;
            }
        </script>
```
Sensor names are now able to be saved to the backend from User inputted name from the website. 
The creation of the objects for storing the sensor Name, ID, and the actual sensor are created in the controller (Sensor.cshtml.cs) below
```
    public class SensorsModel : PageModel
    {
        [BindProperty]
        public string Name { get; set; } 
        [BindProperty]
        public string ID { get; set; }
        [BindProperty]
        public Sensor NewSen { get; set; }
```
The following code retrieves the name to store in the Sensor file.
```
        public void OnPost()
        {
            Name = Request.Form["sensorname"];
            ID = Request.Form["ID"];
            NewSen = new Sensor(Name);
            NewSen.Save();
        }
```


(Presently...)

Graphs currently display random data. Once Sensor data is being inputted and saved, over a period of time, graphs will use data from that period for the graphs rather than the present data. 

Much of the charts actually function rather simply using more built in options than I(Christian) originally thought possible.

Included presently is,
   - Bar chart

```
      var barChart = new CanvasJS.Chart("barChartContainer", {
        title: {
          text: "Soil Moisture Levels"
        },
        data: [{
          type: "column",
          dataPoints: [
            {label: "Sunday", y: Math.floor(Math.random() * 1000)},
            {label: "Monday", y: Math.floor(Math.random() * 1000)},
            {label: "Teusday", y: Math.floor(Math.random() * 1000)},
            {label: "Wednesday", y: Math.floor(Math.random() * 1000)},
            {label: "Thursday", y: Math.floor(Math.random() * 1000)},
            {label: "Friday", y: Math.floor(Math.random() * 1000)},
            {label: "Saterday", y: Math.floor(Math.random() * 1000)},
          ]
        }]
      });

      barChart.render();
```


   - Pie Chart

```
      var pieChart = new CanvasJS.Chart("pieChartContainer", {
        title: {
          text: "Sensor Data"
        },
        data: [{
          type: "pie",
          showInLegend: true,
          legendText: "{indexLabel}",
          dataPoints: [
            {indexLabel: "Light", y: Math.floor(Math.random() * 1000)},
            {indexLabel: "Dark", y: Math.floor(Math.random() * 1000)},
          ]
        }]
      });

      pieChart.render();
```

 

   - Line Chart

```
      var lineChart = new CanvasJS.Chart("lineChartContainer", {
        title: {
          text: "Growth"
        },
        data: [{
          type: "line",
          dataPoints: [
            {x: 10000, y: Math.floor(Math.random() * 10)},
            {x: 20000, y: Math.floor(Math.random() * 100)},
            {x: 30000, y: Math.floor(Math.random() * 200)},
            {x: 40000, y: Math.floor(Math.random() * 400)},
            {x: 50000, y: Math.floor(Math.random() * 600)},
            {x: 60000, y: Math.floor(Math.random() * 8000)},
          ]
        }]
      });

      lineChart.render();
    }
```


   - Scatter Chart (this one may not be used. It is simply what i started with when attempting to learn.)

```
      var scatterChart = new CanvasJS.Chart("scatterChartContainer", {
        title: {
          text: "Figuring out use (Originally Sensor Data)"
        },
        data: [{
          type: "scatter",
          // to be used with sensor data.
          dataPoints: [
            {x: 10000, y: 1100},
            {x: 11000, y: 1200},
            {x: 13000, y: 1250},
            {x: 15000, y: 1280},
            {x: 18000, y: 1600},
            {x: 20000, y: 2200},
            {x: 90500, y: 13400}
          ]
        }]
      });

      scatterChart.render();
```
