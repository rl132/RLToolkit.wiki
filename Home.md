# RLToolkit wiki:

***

## Goal(s):
The goal of the RLToolkit is to have an easy to use "helper" toolkit for implementing some similar functionalities over and over again.

## Module(s):
* [Configuration Manager](https://github.com/rl132/RLToolkit/wiki/Module_CfgManager)
* [Command Runner](https://github.com/rl132/RLToolkit/wiki/Module_CmdRunner)
* [File Handler](https://github.com/rl132/RLToolkit/wiki/Module_FileHandler)
* [Ini Parser](https://github.com/rl132/RLToolkit/wiki/Module_IniParser)
* [MD5 Helper](https://github.com/rl132/RLToolkit/wiki/Module_MD5Helper)
* [OS Detector](https://github.com/rl132/RLToolkit/wiki/Module_OSDetector)
* String Crypt
* Texture Handler
* Timer Manager
* XML Handler

## Wrapper(s):
* None at the moment

## Extension(s):
* BitmapAssert 
* ColorExtension
* GtkWidgetExtension

## Widget(s):
* ButtonImage
* DynamicColumn
* DynamicRow

## FAQ:
Q: I'm trying to run the unit tests and i get some odd failures...<br>
A: Make sure you run with nUnit 2.6.3 (other version are not 100% sure to work) in x86. <br>

## ToDo list / Wishlist / Idea (none are sure to be added and in what order):
* Add a P4 Wrapper
* Add a SVN Wrapper
* Add a MailSystem module
* Add a ObjLoader module (to use with OpenTK)
* Figure out how to use nDubster to fake a SMTP Server for the MailSystem Module
* Add a Binary Reader module
* Add a Packing module (Zip, rar, etc?)
* Add more features to the Texture Module like get single channel, convert to grayscale, etc
* Add a 'Facotry' pattern for the logger layer, in order to instantiate with a different logging layer system if needed.
* Add events for the dynamic controls widgets
* Make a generic plugin system
