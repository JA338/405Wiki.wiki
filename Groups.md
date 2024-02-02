### Groups ### 

***

* The grouping system is designed to contain all the controllers, notifications, sensors, settings, and triggers related to a given group, and make them easily manageable in terms of the IoT agriculture system.
* Because of how black-bloxed our system is and how unfamiliar most of us are with tools such as Arduino and cshtml, the design of the grouping system is relatively basic, but allows basic UI input via a locally hosted website.
* Currently, a group is defined by it's custom name, sensors, controllers, and attached notification systems. The GUI/page has a place for modifying the group name, but it does not function currently/breaks.

**Sample code for backend of groups structure**
```
public class Group : BaseClass
{
    // Properties
    public string Name { get; set; }
    public List<Sensors> Sensors { get; set; }
    public List<Controllers> Controllers { get; set; }
    public List<Notifications> Notifications { get; set; }

    // list of groups
    public static List<Group> groups = null;

    // a list of ids for this group
    public List<String> IDs { get; set; }
    // a list of objects for quick access
    public List<Object> Objects { get; set; }

    // Constructor for a basic group 
    public Group(string name)
    {
        Name = name;
        Sensors = new List<Sensors>();
        Controllers = new List<Controllers>();
        Notifications = new List<Notifications>();
    }

    // Methods to manage devices in the group
    public void AddSensor(Sensors sensor) => Sensors.Add(sensor);
    public void RemoveSensor(Sensors sensor) => Sensors.Remove(sensor);

    public void AddController(Controllers controller) => Controllers.Add(controller);
    public void RemoveController(Controllers controller) => Controllers.Remove(controller);

    public void AddNotification(Notifications notification) => Notifications.Add(notification);
    public void RemoveNotification(Notifications notification) => Notifications.Remove(notification);
```

***

