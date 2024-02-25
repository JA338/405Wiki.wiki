### Groups ### 

***

* The grouping system is designed to contain all the controllers, notifications, sensors, settings, and triggers related to a given group, and make them easily manageable in terms of the IoT agriculture system.
* Because of how black-bloxed our system is and how unfamiliar most of us are with tools such as Arduino and cshtml, the design of the grouping system is relatively basic, but allows basic UI input via a locally hosted website.
* Currently, a group is defined by it's custom name, sensors, controllers, and attached notification systems. The GUI/page has a place for modifying the group name, but it does not function currently/breaks.

**Sample code for backend of groups structure**
* Group class generates a new unique ID for the given group, checks against the list of registered devices within the system, then assigns those devices internally to the group.
* The group class then generates a set of empty lists of given types Notification, Sensors, Triggers, and Controllers. It then calls the loadGroups() method from the JsonSerializer to deserialize the saved file identifiable by the Group's unique ID. 
```
public Group()
{ }

// default constructor to get name and generate ID
public Group(string name)
{
    // save the name
    this.Name = name;
    // generate an id
    this.ID = "Group-" + Guid.NewGuid().ToString();
    // make sure its unique
    bool found = false;
    do
    {
        // loop through all of the devices
        foreach (var x in Group.Groups)
        {
            // check if they match
            if (x.ID == this.ID)
            {
                found = false;
            }
        }
    } while (found);
    // add to the list of devices
    Group.Groups.Add(this);
    // save 
    this.Save();

    // init the lists
    Sensors = new List<Sensor>();
    Controllers = new List<Controller>();
    Notifications = new List<Notification>();
    Triggers = new List<Trigger>();

    LoadGroups();
}
// Static method to create a new group
public static Group CreateGroup(string name)
{
    var group = new Group(name);
    Groups.Add(group);
    return group;
}
```

***

**Sample code for frontend of groups structure**
* The backend for the Grouping system is handled by the user via a GUI interface that displays the given groups and their associated information
* The interface includes two buttons and two drop-down menus, associated with creating a new group, adding a specific device type via a dropdown menu, adding a specific *literal* device within the network to the group, and actually confirming assigning that device to the group via the second button input.
* **NOTE: Currently, directory issues cause problems with displaying group information on the webpage itself, but the interface and Serializer backend work and do save the group information to file **
```
    <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agricultural Monitoring System</title>

    <style>
        form {
            background-color: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            margin-bottom: 20px;
        }

        h2 {
            color: #333;
        }

        label {
            display: block;
            margin-bottom: 8px;
        }

        input {
            width: 100%;
            padding: 8px;
            margin-bottom: 10px;
            box-sizing: border-box;
        }

        button {
            background-color: #4caf50;
            color: #fff;
            padding: 10px 15px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }

            button:hover {
                background-color: #45a049;
            }

        hr {
            border: 1px solid #ddd;
            margin: 20px 0;
        }

        h3 {
            color: #333;
        }

        p {
            margin-bottom: 8px;
        }

        h4 {
            color: #333;
        }
    </style>
</head>
<body>
    <form method="post">
        <h2>Group Information</h2>
        <label for="newGroupName">New Group Name:</label>
        <input type="text" id="newGroupName" name="newGroupName">
        <button type="submit" name="command" value="create">Create New Group</button>
    </form>

    <hr />

    <h3>Group Details</h3>
    @if (Model != null && Model.MyGroup != null)
    {
        <div>
            <p><strong>Group Name:</strong> @Model.MyGroup.Name</p>

            <h4>Sensors</h4>
            @if (Model.MyGroup.Sensors != null)
            {
                foreach (var sensor in Model.MyGroup.Sensors)
                {
                    <p>@sensor.Name</p>
                }
            }
            else
            {
                <p>No sensors available.</p>
            }

            <h4>Controllers</h4>
            @if (Model.MyGroup.Controllers != null)
            {
                foreach (var controller in Model.MyGroup.Controllers)
                {
                    <p>@controller.Name</p>
                }
            }
            else
            {
                <p>No controllers available.</p>
            }

            <h4>Notifications</h4>
            @if (Model.MyGroup.Notifications != null)
            {
                foreach (var notification in Model.MyGroup.Notifications)
                {
                    <p>@notification.Name</p>
                }
            }
            else
            {
                <p>No notifications available.</p>
            }

            <h4>Triggers</h4>
            @if (Model.MyGroup.Triggers != null)
            {
                foreach (var trigger in Model.MyGroup.Triggers)
                {
                    <p>@trigger.Name</p>
                }
            }
            else
            {
                <p>No triggers available.</p>
            }
        </div>

        <form method="post">
            <h4>Add Items to Group</h4>
            <label for="objectType">Select Object Type:</label>
            <select id="objectType" name="objectType">
                <option value="Sensor">Sensor</option>
                <option value="Controller">Controller</option>
                <option value="Notification">Notification</option>
            </select>
            <label for="objectId">Select Object:</label>
            <select id="objectId" name="objectId">
                <!-- Populate with available objects -->
            </select>
            <button type="submit" name="command" value="add">Add to Group</button>
        </form>
    }
    else
    {
        <p>Group information not available.</p>
    }
</body>
</html>
```