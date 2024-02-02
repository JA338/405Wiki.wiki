### Sensors ### 

The sensor table allows to put up however many rows for their sensors. The saving function for the sensors was unfortunately not figured out before this sprint was over. 

(Presently...)

Graphs currently display random data. Once Sensor data is being inputted and saved, over a period of time, graphs will use data from that period for the graphs rather than the present data. 

Included presently is,
   - Bar chart

![image](https://github.com/JA338/405Wiki/assets/75494575/ea48cc9c-5983-4194-8ff9-be4cf977c98d)
      // Bar Chart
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


   - Pie Chart

![image](https://github.com/JA338/405Wiki/assets/75494575/7e10c816-f9b8-4bdc-9bd8-54e3078daf4f)
      // Pie Chart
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

   - Line Chart

![image](https://github.com/JA338/405Wiki/assets/75494575/b74f3c7c-777e-4578-a039-700afe70fc99)
      // Line Chart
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
  </script>

   - Scatter Chart (this one may not be used. It is simply what i started with when attempting to learn.)

![image](https://github.com/JA338/405Wiki/assets/75494575/e7332936-be6d-48a7-aeac-89c948fb1860)

      // Scatter Chart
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
