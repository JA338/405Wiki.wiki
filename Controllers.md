### Controllers ###

The controllers page displays all of the controllers the user has connected to the software. A user is able to setup a controller with it begin given an id number, the name of the sensor/group connected to the controller, and an option to turn it off or on.

```
            <title>Controllers</title>
        </head>
        <body>
            <h1 id="titlename">Controllers:</h1>
            <hr />
            <form method="post">
                <label>
                    Controller Name:
                </label>
                <input type="text" name="controllername"/>
                <label> Sensor name or Group name:</label>
                <select>
                    @{
                        foreach (var sensor in Sensor.Sensors)
                        {
                            <option value="_sensor" mode="@sensor">
                                @sensor.Name
                            </option>
                        }
                    }
                </select>
                <label> Action:</label>
                <input type="Radio" id="On" value="On"/>On
                <input type="Radio" id="Off" value="Off"> Off
                <button type="submit">Submit</button>
            </form>
```
This sets up the basic framework for the controllers page, similar to the sensors page. 

Saving the controller to the backend is done in the model page using the code:
```
    public class ControllersModel : PageModel
    {
        [BindProperty]
        public string Name { get; set; }
        [BindProperty]
        public Controller NewCon { get; set; }
        public void OnPost()
        {
            Name = Request.Form["controllername"];
            NewCon = new Controller(Name);
            NewCon.Save();
        }
```

Displaying said controller(s) is done on the view page with:

```
            <table>
                <th> Controller Name </th>
                <th> Controller ID </th>
                <th> On/Off </th>
                @foreach (var controller in headers.Controller.Controllers)
                {
                    <partial name="_controller" model="@controller" />
                }
            </table>
```