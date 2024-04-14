# Groups # 

***

* The grouping system is designed to contain all the controllers, notifications, sensors, settings, and triggers related to a given group, and make them easily manageable in terms of the IoT agriculture system.
* Currently, a group is defined by it's custom name, sensors, controllers, and attached notification systems.

## Backend Structure ##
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

## Interface ##
![image](https://github.com/JA338/405Wiki/assets/80926242/d67f8ef8-71ba-4d15-bde1-8add4eef0b0d)



**Sample code for frontend of groups structure**
* The backend for the Grouping system is handled by the user via a GUI interface that displays the given groups and their associated information
* The interface includes 3 form boxes and a table of the actual groups saved to the backend. 
* >The first form contains an input box and button for creating new groups, with its associated second having a drop down menu where you can select a group to delete. 
* > The second form contains a procedurally generated box of buttons allowing the user to select a specific group to modify. 
* > The third form contains two boxes that allow a user to add or remove a selected sensor, controller, or notification from the backend structure via dropdown menus.
```
 <div class="form-container">
    <form method="post">
        <h2>Group Information</h2>
        <label for="newGroupName">New Group Name:</label>
        <input type="text" id="groupName" name="groupName" class="half-input">
        <button type="submit" name="command" value="create">Create New Group</button>
    </form>
    <form method="post">
        <h4>Delete Group</h4>
        <label for="selectedGroupToDelete">Select Group to Delete:</label>
        <select id="groupName" name="groupName" class="large-select">
            @foreach (var group in Group.Groups)
            {
                <option value="@group.Name">@group.Name</option>
            }
        </select>
        <button type="submit" name="command" value="delete" class="deletebutton">Delete Group</button>
    </form>
</div>
<div class="form-container"> 
 <form method="post">
     <div class="group-buttons-container">
        <h2>Select Group</h2>
        <br/>
         @foreach (var group in Group.Groups)
         {
             <form method="post" style="display: inline;" class="compact-form">
                 <button type="submit" name="groupName" value="@group.ID">@group.Name</button>
             </form>
         }
     </div>
 </form>
 </div>
<div class="form-container">
    <form method="post">
        <h4>Add Items to @GroupsModel.MyGroup.Name</h4>
        <label for="objectId">Select Object:</label>
        <select id="objectId" name="objectId">
            @foreach (var sensor in Sensor.Sensors)
            {
                <option value="@sensor.ID">@sensor.Name</option>
            }
            @foreach (var controller in headers.Controller.Controllers)
            {
                <option value="@controller.ID">@controller.Name</option>
            }
            @foreach (var notification in headers.Notification.Notifications)
            {
                <option value="@notification.ID">@notification.Name</option>
            }
        </select>
        <button type="submit" name="command" value="add">Add to Group</button>
    </form>
    <form method="post">
        <h4>Remove Items from @GroupsModel.MyGroup.Name</h4>
        <label for="objectId">Select Object:</label>
        <select id="objectId" name="objectId">
            @foreach (var sensor in GroupsModel.MyGroup.Sensors)
            {
                <option value="@sensor.ID">@sensor.Name</option>
            }
            @foreach (var controller in GroupsModel.MyGroup.Controllers)
            {
                <option value="@controller.ID">@controller.Name</option>
            }
            @foreach (var notification in GroupsModel.MyGroup.Notifications)
            {
                <option value="@notification.ID">@notification.Name</option>
            }
        </select>
        <button type="submit" name="command" value="remove">Remove from Group</button>
    </form>
</div>
```