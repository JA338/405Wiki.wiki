# Notifications # 
***

**Legal Requirements:**
* Because of how easily abusable code to SMS systems are, we had to legally register our group through the A2P 10DLC process to have access to a 10-digit phone number in the US for use in our notification system. 

***

## Messaging API ##
**Sample code demonstrating basic messaging API**
* Account id and authorization token are taken from your twilio account
* Twilio’s rest api is required to be installed through scoop, which requires a special installation procedure.
* The message is fed into the client’s messageResource object, taking the body of the message, along with the sender and receiver.
* **Note**: receiver has to be registered/confirmed within the Twilio developer console before they can start receiving automated messages.

```
static void Main(string[] args)
    {
        // Find your Account SID and Auth Token at twilio.com/console
        // and set the environment variables. See http://twil.io/secure
        string accountSid = Environment.GetEnvironmentVariable("TWILIO_ACCOUNT_SID");
        string authToken = Environment.GetEnvironmentVariable("TWILIO_AUTH_TOKEN");

        TwilioClient.Init(accountSid, authToken);

        var message = MessageResource.Create(
            body: "Join Earth's mightiest heroes. Like Kevin Bacon.",
            from: new Twilio.Types.PhoneNumber("+15017122661"),
            to: new Twilio.Types.PhoneNumber("+15558675310")
        );

        Console.WriteLine(message.Sid);
    }
```

***


**Code block for sending a given message to a specified user via some input string** 
* Takes the given input alert string, target phone number, and display name as parameters
* Throws a generic error exception upon failure
```
public void ReceiveAlert(string alertType, string toPhoneNumber, string friendlyName)
{
    try
    {
        // Set error code and message based on the received alert
        ErrorCode = 1; // 1 indicates an error
        ErrorMessage = errorMessages.ContainsKey(alertType) ? errorMessages[alertType] : "Unknown alert type.";

        // Send notification or take appropriate actions
        SendMessage(ErrorMessage, toPhoneNumber);
    }
    catch (Exception ex)
    {
        // Set a generic error code 
        ErrorCode = -1;
        ErrorMessage = "An unexpected error occurred";

        Console.WriteLine($"Error: {ex.Message}");
    }
}
```

***
##User Class & Control Methods##
* The User class is defined as a subclass to the Notification class, taking a 10 digit phone number and user name as input strings. 
* The AddUser method checks to see if a user already exists within the system before creating a new user entry and allowing them to recieve notifications.

```
// Define a User class to store user information
public class User
{
    public string PhoneNumber { get; set; }
    public string FriendlyName { get; set; }
}
public string AddUser(string phoneNumber, string friendlyName, NotificationsModel notifier)
{
    // Check if the user already exists
    var existingUser = NotificationsModel.Users.FirstOrDefault(u => u.PhoneNumber == phoneNumber);

    if (existingUser == null)
    {
        // If the user doesn't exist, add them to the list
        NotificationsModel.Users.Add(new User
        {
            PhoneNumber = phoneNumber,
            FriendlyName = friendlyName
        });

        existingUser = NotificationsModel.Users.FirstOrDefault(u => u.PhoneNumber == phoneNumber);

        Console.WriteLine($"Added new user: {friendlyName} - {phoneNumber} - {existingUser}");
        var validationRequest = ValidationRequestResource.Create(
        friendlyName: friendlyName,
        phoneNumber: new Twilio.Types.PhoneNumber(phoneNumber) );
        
        
        existingUser.sID = validationRequest.CallSid;
        Console.WriteLine(existingUser.sID);


        return validationRequest.ValidationCode;
    }
    else
    {
        Console.WriteLine($"User already exists: {existingUser.FriendlyName} - {existingUser.PhoneNumber}");
        return "000000";
    }

    

}
```

***
## Verifying Users ##
**Customized Methods for Sending Messages to Verified/Unverified Users**
* Takes an input message and target phone number as a string, then checks to see if the target phone number is already registered to a user. If not, a new user is created under a generic identifier.
* **NOTE: Sender phone number is intentionally obscured for privacy reasons.**
```
public void SendMessage(string inputMsg, string toPhoneNumber)
{
    // Check if the phone number is registered
    var user = Users.FirstOrDefault(u => u.PhoneNumber == toPhoneNumber);

    // If the user is not registered, add them with a default friendly name
    if (user == null)
    {
        AddUser(toPhoneNumber, "DefaultFriendlyName");
    }

    // Initialize Twilio client
    TwilioClient.Init(accountSid, authToken);

    // Create and send message
    var twilioMessage = MessageResource.Create(
        body: inputMsg,
        from: new Twilio.Types.PhoneNumber("+1XXXXXXXXXX"),
        to: new Twilio.Types.PhoneNumber(toPhoneNumber)
    );

    Console.WriteLine($"Message SID: {twilioMessage.Sid}");
}
```
## Notifications Interface ##
![image](https://github.com/JA338/405Wiki/assets/80926242/05b08384-30d4-43ee-bb60-cb601d4da77e)


* Sample code for Notifications GUI:
* The code takes the input name and number and calls the addUser function, which creates a validation request with Twilio and generates a confirmation number that the user enters when they receive the phone call. 
**Creating and Verifying a User**
```
<div class="form-container">
    <form method="post">
        <h4>Add Users to Notification System</h4>
        <label for="userName">User Name:</label>
        <input type="text" id="userName" name="userName">
        <label for="phoneNumber">Phone Number:</label>
        <input type="text" id="phoneNumber" name="phoneNumber">
        <button type="submit" name="command" value="addUser">Add User</button>
    </form>

    <form method="post" style="text-align: center;">
        <h4 style="margin-bottom: 10px;">New User Verification Code</h4>
        <br />
        <br />
        <div style="background-color: #4caf50; padding: 10px; border-radius: 64px;">
            <p style="font-size: 48px; color: #fff;">@Notification.veriCode</p>
        </div>
    </form>
</div>

<hr />

@if (Model != null)
{
    <h2>Registered Users</h2>
    <table>
        <thead>
            <tr>
                <th>User Name</th>
                <th>Phone Number</th>
                <th style="width: 100px;"></th> 
            </tr>
        </thead>
        <tbody>
            @foreach (var user in NotificationsModel.Users)
            {

                @* @if (user.isVerified)
                { *@
                <tr>
                    <td>@user.FriendlyName</td>
                    <td>@user.PhoneNumber</td>
                    <td style="text-align: center;">
                        <form method="post">
                            <input type="hidden" name="phoneNumber" value="@user.PhoneNumber" />
                            <button type="submit" name="command" value="deleteUser" class="delete-button">Delete</button>
                        </form>
                    </td>
                </tr>
                //}
            }
        </tbody>
    </table>
```

