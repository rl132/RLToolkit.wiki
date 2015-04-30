# File Handler

***

## Module purpose:

This module allows the user to easily read and write text files. The module handles all the access modes, read-only flags, file existing and null/empty paths by itself. 

## Example usage:

File reading with no folder specified:

```
FileHandler reader = new FileHandler("file.txt");
List<string> output = reader.ReadLines();
reader.CloseStream();
```

File reading while specifying the folder

```
FileHandler reader = new FileHandler("file.txt", AppDomain.CurrentDomain.BaseDirectory);
List<string> output = reader.ReadLines();
reader.CloseStream();
```

File reading with a full path provided:

```
string filePath = System.IO.Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "file.txt");
FileHandler reader = new FileHandler(filePath);
List<string> output = reader.ReadLines();
reader.CloseStream();
```

File Write with a file and folder:

```
List<string> input = new List<string>()
// insert data in the input list
FileHandler writer = new FileHandler("file.txt", AppDomain.CurrentDomain.BaseDirectory, true);
writer.WriteLines(input);
writer.CloseStream();
```

## Special Notes:
* Input and Output of the read/write methods are using List<string> type.
* Stream should be closed after usage. See CloseStream method.
* Supplying a full path as 'filename' will use this and ignore if a folder is supplied.