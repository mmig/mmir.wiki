# Getting Started 
This chapter describes the system and software requirements for developing multimodal mobile interaction
 applications using MMIR-framework for Android operating system. 

## Supported Operating Systems
- Windows XP, Vista, or Windows 7
- Mac OS

# Use MMIR for a Cordova 3 Project

**TBD**

Please see README file at [mmir-cordova] for instructions on how 
to create a new Cordova 3.x project and/or add MMIR to an existing Cordova 3.x project.

---------------------------------------------------------------------

<img align="left" width="10%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/icon-info.png" alt="attention">
<img align="right" width="10%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/icon-note.png" alt="attention">
>
> &nbsp;
> 
> **__NOTE: the following is a copy from the README file in [mmir-cordova]:__**
>
> &nbsp;
>

---------------------------------------------------------------------

### Add MMIR Resources To An Existing Cordova Project

Starting with your Cordova 3 project which should look something like this

    hooks/
    merges/
    platforms/
    plugins/
    www/
    config.xml

create a new sub-direcotry `build/`.

Then, copy the the contents of the [MMIR tooling][2] repository into 
sub-directory `build/`.

Go into the new sub-directory and execute the default [ANT][3] task in
`build/build.xml` (e.g. execute `ant` in directory `build/`).

This will copy some files into the Cordova-project's root directory
(as well as some files into `hooks/before_prepare/`):
    
    build/
    mmir-build.properties
    mmir-build.settingsDefault
    mmir-build.xml
    mmir-parse.xml
    
Then you can use the contents of `www-example/` from [mmir-tooling][0] as starting point for
your application code in `www/`.

_NOTE_: You should replace the contents of `www/mmirf/` with a current version from [mmir-lib][1].

### Create A New Cordova Project (Cordova CLI)

after creating a new Cordova project using ```cordova create DIR PACKAGE+APPNAME APPNAME```,
change into the newly created project directory ```DIR```.

The contents of ```DIR``` should look something like:

    hooks/
    merges/
    platforms/
    plugins/
    www/
    config.xml

Now, in order to add the MMIR framework, do the following:

1. add platforms, e.g. Android:

   `cordova platform add android`  
   
2. add plugin-dependencies 
   (i.e. Cordova plugins required by the MMIR framework; 
    for specific dependency details see below)
    
   `cordova plugin add org.apache.cordova.media`
   
   `cordova plugin add org.apache.cordova.network-information`
   
   `cordova plugin add org.apache.cordova.vibration`
   
3. edit `config.xml`: the `src` attribute of the `content` tag should
   be modified to set the query parameter of the URL:
   ```xml
   <content src="index.html?env=cordova" />
   ```  
  and add / modify other tags in `config.xml` as needed, e.g. set CORS filter
  to allow HTTPS access to domain `www.some-site.com`:
   ```xml
   <access origin="https://www.some-site.com*"/>
   ``` 


4. add the MMIR framework

  1. add the _SCION queue plugin_
     
     `cordova plugin add  https://github.com/mmig/mmir-plugin-scionqueue.git`
     
  2. copy the [MMIR tooling][2] files into sub-directory `build/`
     of the newly created Cordova project at `DIR`
     * there should not exist a directory `build/` yet, so you should create it
     * after copying the files into `build/`, go into this new sub-direcotry and
       exectue the default ANT build task from `build/build.xml`.
       This will copy some scripts into `hooks/before_prepare` as well as
       several ANT build / configuration files into the root directory `DIR`
       (these will have the prefix `mmir-` in their file name):
       
       ```
       ...
       hooks/before_prepare/**
       mmir-build.properties
       mmir-build.settingsDefault
       mmir-build.xml
       mmir-parse.xml
       ...
       ```
     
  3. copy the JavaScript application code and the main `index.html` into `DIR/www`
     (you can use the 
       [example index.html](https://github.com/mmig/mmir-cordova/blob/master/www-example/index.html) and 
       [app.js](https://github.com/mmig/mmir-cordova/blob/master/www-example/app.js)
      as starting point)
  
  4. copy the the [MMIR-library][1] files into the sub-directory `DIR/www/mmirf`
     
5. build the project for all installed platforms using the command `cordova build` 

   NOTE: You may have to create / configure `mmir-build.settings` within the project's root
         directory `DIR`. If this file does not exist yet, it will be created automatically
         as a copy of `mmir-build.settingsDefault`. You may have to edit 
         `mmir-build.settings` to match your build environment (see comments within the 
         file for more information). 
         
   NOTE: If you want to update the platforms (with changes you made in `/www`) without triggering
         a complete build, you can use the command `cordova prepare`.

--
### Use Cordova Platform-Specific Resources

If, after the first build, you want to continue the development with platform-specific
tools (i.e. only work on / modify resources located under the `/platform` directory
of the Cordova project), you can _transfer_ the build-tools for the MMIR framework / resources
into the platform-specific sub-directories and use them there (see also the Cordova 
documentation for more details about platform specific development).

Firstly, copy the ANT build files and settings for MMIR (i.e. the files in the root directory
with prefix  `mmir-`) over to the root directory of the platform-specific project, along
with the `/build` directory.

You may need to modify the settings in `build.properties` to match the platform-specific
file structure.


#### Android Platform

For _Android_ you have to copy the files/directories into the
platform-specific project in `platform/android/`.

The you have to change the property `baseDir` in the file `build.properties`.
This property specifies the location for the web resources (i.e. the `/www` directory):
change this from

    baseDir=./
    
to

    baseDir=assets/
    
in order to specify, that the project's web resources can be found in directory `assets/www`
of the platform-specific project.



For Android, Cordova automatically generates `build.xml` and `custom_rules.xml`. In order
to integrate the MMIR build process, you can modify `custom_rules.xml` by adding the 
following target:
```xml
<target name="-pre-build">
	<ant antfile="mmir-build.xml" target="compileAllNodeJs"></ant>
	<ant antfile="mmir-parse.xml" target="parseTemplatesNodeJsEnv"></ant>
</target>
```

This will trigger the same build processes, as the _hooks_ in the (platform-independent) Cordova
root project, that are triggered by using the command `cordova prepare` (or `cordova build`)
(i.e. the hooks specified in `hooks/before_prepare`).

#### xxxx Platform

TODO

[0]: https://github.com/mmig/mmir-cordova
[1]: https://github.com/mmig/mmir-lib
[2]: https://github.com/mmig/mmir-tooling
[3]: http://ant.apache.org/

---------------------------------------------------------------------

<img align="left" width="10%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/icon-info.png" alt="attention">
<img align="right" width="10%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/icon-note.png" alt="attention">
>
> &nbsp;
> 
> **__NOTE: end of copy from [mmir-cordova].__**
>
> &nbsp;
>

---------------------------------------------------------------------

## MMIR StarterKit for Android
### Requirements
For development based on the MMIR Starter Kit application


- Download and install Eclipse (3.4+)
   
   e.g. the Classic, or EE Developer edition (_recommended_, see also
   section below [HTML Editing](https://github.com/mmig/mmir/wiki/4-Getting-started#html-editing))

- Download and install Android SDK (2.2+)
- Download and install ADT Plugin
- Download the MMIR-StarterKit.zip 

You should also ensure that you have created at least one Android virtual device (AVD): in 
Eclipse select the **Java** perspective and open from the menu **Window &#8594; Android Virtual Device Manager**; 
for detailed instructions on how to create a new AVD in Eclipse, we refer 
to the [online instructions](http://developer.android.com/guide/developing/devices/index.html).
You will need an AVD to run your project in the Android emulator. You should have the Android `tools/` and
Android `platform-tool/` folders listed in your system path. Both these folders can be found inside your
Android installation directory.

Use **Window &#8594; Android SDK Manager** for installing the SDK of the Android version you are targeting with your application; at least one SDK has to be installed (we recommend to use at least ver. 2.2+).

# Using Eclipse
While using Eclipse as development environment is not strictly required, we recommend it.
The following gives some hints for setting up Eclipse in order to ease development of MMIR based applications.

## HTML Editing
*Hint:* If your Eclipse environment brings an HTML editor (e.g. as the **EE Developer edition** does) 
<a name="fn-eclipse-html-editor-backlink" href="#fn-eclipse-html-editor">[&#8855;]</a> you can setup Eclipse to use this editor for eHTML files. eHTML is the template format used by the framework, similar to JSP (Java Server Pages) or ASP (Active Server Pages) templates.

For setting the HTML editor as default editor: **Preferences &#8594; General &#8594; Editors &#8594; File Associations**, then in **File types**, add an entry for **\*.ehtml** and set the HTML editor as its default.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/image012.png">
<br>Figure 6: Eclipse Preferences dialog for associating file extensions with content types.
</p>

For using the syntax highlight of the HTML editor: in 
**Preferences &#8594; General &#8594; Content Types** select **Text &#8594; HTML**,
 then in **Text &#8594; File Associations** add an entry `*.ehtml`.

<p align="center">
<img width="48%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/image013.png">
<img width="48%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/image014.png">
<br>Figure 7: <code>*.ehtml</code> file without (<em>left</em>) and with (<em>right</em>) syntax highlighting for content type HTML in Eclipse.
</p>

Similary, you can use the JavaScript editor as default for opening JSON files, by adding the entry `*.json` to
**Text &#8594; File Associations** (and adding the JavaScript editor if necessary).

### Setting up Eclipse for Android

First, you should download and install the Android SDK; you should note the directory where the
SDK is installed into, as you may need this information later. Next, install the ADT Plugins
 (e.g. in Eclipse, using the update site); see also section [Requirements](https://github.com/mmig/mmir/wiki/4-Getting-started#requirements), above.

#### Android Source Code
For debugging purposes, you may want to configure Eclipse to have access to the Android source code. For Android 4.x you can use the SDK Manager, e.g. in Eclipse in the Java perspective, open **Window &#8594; Android SDK Manager**, expand the entry for the corresponding Android 4.x version and select **Sources for Android SDK** for installing the source. When prompted with No sources attached... for Android code (e.g. during debugging), select the `[Android SDK directory]/sources/[version]` subdirectory for the version currently used in your project from the Android SDK installation directory, e.g. `/android-sdk/sources/android-16`.

For some of the older Android versions <a name="fn-android3-source-code-backlink" href="#fn-android3-source-code">[&#8869;]</a>,
the plugin from http://code.google.com/p/adt-addons/ **&#8594; Android Sources** can be used to integrate source code support.
You can use the update site http://adt-addons.googlecode.com/svn/trunk/source/com.android.ide.eclipse.source.update/ for 
installing the **Android Sources** plugin.

----

[< previous: "Speech Processing in MMIR"](./3.9.2-Speech-Processing-in-MMIR) | [next: "Import MMIR StarterKit into Eclipse" >](./4.1-Import-MMIR-StarterKit-into-Eclipse)

----
_<a name="fn-eclipse-html-editor" href="#fn-eclipse-html-editor-backlink">[&#8855;]</a>
  Eclipse Classic does not bring an editor for HTML by default; you can install an editor manually e.g.
  using your Eclipse’s update page `Install New Software...`: select the entry with
  `[version name] - http://download.eclipse.org/releases/[version_name]`, there expand the entry
  `Web, XML and Java EE development` and select `Web Page Editor`._

_<a name="fn-android3-source-code" href="#fn-android3-source-code-backlink">[&#8869;]</a>
  Note, that currently no source code is available for Android ver. 3.x._

[mmir-cordova]: https://github.com/mmig/mmir-cordova
