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
```
    <h3>Group Details</h3>
    @if (Model != null && Model.MyGroup != null)
    {
        <p>Group Name: @Model.MyGroup.Name</p>

        <h4>Sensors</h4>
        @foreach (var sensor in Model.MyGroup.Sensors)
        {
            <p>@sensor.Name</p>
        }

        <h4>Controllers</h4>
        @foreach (var controller in Model.MyGroup.Controllers)
        {
            <p>@controller.Name</p>
        }

        <h4>Notifications</h4>
        @foreach (var notification in Model.MyGroup.Notifications)
        {
            <p>@notification.Name</p>
        }
    }
    else
    {
        <p>Group information not available.</p>
    }
</body>
```