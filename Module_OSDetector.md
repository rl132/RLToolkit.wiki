# OS Detector

***

## Module purpose:

This module allows the user to easily find out which OS the user is using. If the OS fetch has been done once, it'll also cache the information for the duration of the execution 

## Example usage:

Finding which OS is used:

`string myOs;`<br>
`OsDetector.OsSelection selectedOS = OsDetector.DetectOs();`<br>
`if (selectedOS == OsDetector.OsSelection.Windows)`<br>
`{`<br>
`  myOs = "Windows";`<br>
`}`<br>
`else if (selectedOS == OsDetector.OsSelection.Unix)`<br>
`{`<br>
`  myOs = "Unix/Linux";`<br>
`}`<br>
`else`<br>
`{`<br>
`  myOs = "Unknown";`<br>
`}`<br>

## Special Notes:
* none
