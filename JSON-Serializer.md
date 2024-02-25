### JSON Serializer ### 

## File Parser / Editor ##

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