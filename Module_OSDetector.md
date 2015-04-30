# OS Detector

***

## Module purpose:

This module allows the user to easily find out which OS the user is using. If the OS fetch has been done once, it'll also cache the information for the duration of the execution 

## Example usage:

Finding which OS is used:

```
string myOs;
OsDetector.OsSelection selectedOS = OsDetector.DetectOs();
if (selectedOS == OsDetector.OsSelection.Windows)
{
  myOs = "Windows";
}
else if (selectedOS == OsDetector.OsSelection.Unix)
{
  myOs = "Unix/Linux";
}
else
{
  myOs = "Unknown";
}
```

## Special Notes:
* none
