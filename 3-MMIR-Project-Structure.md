# MMIR Project Structure 
This chapter describes the typical directory structure of a MMIR-based application.
Figure 10 shows the structure of StarterKit example.
If you are familiar with Cordova (previously PhoneGap), you may have noticed that the structure is similar to
Cordova projects (v2.x). 

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/image006_new.png">
<br>Figure 4: Basic directory structure for a MMIR-based application
</p>

## Naming Conventions for Models, Views, and Controllers 
The framework uses naming conventions in order to keep the configuration simple. Following this convention means, that you use the same name for controller-files (which hold the implementation for the controller), controller-class (the JavaScript class of the controller implementation), and the controller's view directory (the directory which holds all view definitions for the controller) etc.

As a result, you do not have to make additional configurations that tell the framework for instance "view XY for controller AB can be found in location IJ". Instead the framework derives all this information from the controller's name.

   |Description|Example
---|---|---
**[controller name]**|the controller's class name|`CalendarExample`
**\controllers\\[controller name].js**|File name for controller implementation|`calendarExample.js`
**\views\\[controller name]\\[view name].ehtml**|A view definition for the controller|`calendarExample\main.ehtml`
**\views\layouts\\[controller name].ehtml**|Layout definition for the controller's views|`calendarExample.ehtml`
<div align="center">
Table 2: Naming convention for controllers and views
</div>

The controller's class name should always start with an upper case letter.
The file in which the controller's class is specified may begin with a lower case letter, but except for this,
must have the same name.


----

[< previous: "What is MMIR"](./2-What-is-MMIR) | [next: "The WWW Directory" >](./3.1-WWW-Directory)

----

_**LINKS TO:**_

_**1. WWW**_
_**2. Setup and Configuration and Add new Stuff**_
