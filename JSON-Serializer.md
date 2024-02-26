### JSON Serializer ### 

## File Parser / Editor ##
* Integrated into the JsonSeralizer, the ParseAndReplace method takes an input of a given file path, a list of strings which the parser should parse the input file and look for, then a list of strings which those parsed values should be replaced with; I.E: wifi SSID, password, and websiteu URL.

```
public static void ParseAndReplace(string filePath, string[] parse, string[] replace)
{
    try
    {
        // Read the entire contents of the Arduino file
        string arduinoCode = File.ReadAllText(filePath);
        //Console.WriteLine(filePath);

        // Replace placeholders with actual variables
        for(int x = 0; x < parse.Count(); x++) {
            Console.WriteLine(parse[x]);
            arduinoCode = arduinoCode.Replace(parse[x], replace[x]);
            //Console.WriteLine(arduinoCode);
        }

        // Write the modified Arduino code back to the file
        string outputFilePath = "./data\\programs\\output\\output.ino"; 
        File.WriteAllText(outputFilePath, arduinoCode);


        //string outputFileFull = File.ReadAllText(outputFilePath);
        //Console.WriteLine(outputFileFull);

        Console.WriteLine("Arduino file successfully parsed and replaced.");
    }
    catch (IOException e)
    {
        Console.WriteLine($"Error reading/writing file: {e.Message}");
    }
    catch (Exception e)
    {
        Console.WriteLine($"Error: {e.Message}");
    }
}
```
### load function ###
A function for loading all of the object files. Called at the first OnGet() call of the index page

### Save function ###
a function for all child classes to use to save to a file. Takes no inputs just saves to the folder with the same name as the object it is called from. The name of the file is the ID of the object