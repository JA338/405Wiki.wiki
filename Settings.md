### Settings ### 
   - Further development necessary.
     * Light/Dark theme /|\ Complete
```
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Settings Page</title>
  <style>
    body {
      transition: background-color 0.5s ease;
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    .container {
      max-width: 600px;
      margin: 50px auto;
      text-align: center;
    }

    select {
      padding: 10px;
      font-size: 16px;
    }
  </style>
</head>

<body>

  <div class="container">
    <h1>Settings</h1>
    <label for="theme">Select Theme:</label>
    <select id="theme" onchange="changeTheme()">
      <option value="light">Light</option>
      <option value="dark">Dark</option>
    </select>
  </div>

  <script>
    // Function to change the theme
    function changeTheme() {
      var theme = document.getElementById("theme").value;

      // Update the body background color based on the selected theme
      if (theme === "light") {
        document.body.style.backgroundColor = "#ffffff";
      } else if (theme === "dark") {
        document.body.style.backgroundColor = "#333333";
      }
    }
  </script>

</body>

</html>
```