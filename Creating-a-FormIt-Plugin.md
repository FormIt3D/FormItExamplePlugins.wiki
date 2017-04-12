1 - General Plugin Setup
All FormIt Plugins comprise of a key core component called a manifest.json file. The Manifest file is a JSON object that tells the FormIt infrastructure what files to fetch and what kind of plugin to create.
A manifest file has the following structure:
manifest.json:

{
   "PluginName" : "[PluginName]",
   "PluginDescription": "[PluginDescription]",
   "ToolbarURL": "PLUGINLOCATION/toolbar.json",
   "Scripts": [ 
      "PLUGINLOCATION/[script1].js",
      "PLUGINLOCATION/[script2].js",
      ...
      "PLUGINLOCATION/[scriptn].js"
   ],
   "Panel": "PLUGINLOCATION/[PanelDisplay].html"
}
The PluginName represents the name of the plugin for internal and most display purposes. Scripts script1 - scriptn describe the external scripts associated with the plugin that will be loaded into the FormIt application and can be executed (See Creating Scripts) as part of the plugin. The Panel Name is required for both toolbars and panels but the scripts field is optional if you would like to include additional scripts.
The first step is to create the manifest.json file in your plugin folder. After you have set up the initial manifest.json file, next you will need to decide if you are making a toolbar plugin, a panel plugin, or both.
Note - The use of PLUGINLOCATION throughout the manifest.json file above is essential and is case sensitive. FormIt will replace PLUGINLOCATION with the server location for the plugin.

2 - Creating a Toolbar

The first step after creating the manifest file for a toolbar is to create a json file describing the toolbar's functionality. You can name this file whatever you would like but be sure that the appropriate file name is used for the manifest.json file so that FormIt can correctly interpret that the plugin defines a toolbar and can pull down the information for the toolbar's json file.
Next we need to create the toolbar.json file which will define the toolbar buttons that will be added, their names, text, and icons as well the onClick function. The toolbar's json file will have the following format:
 {
   "name": "[ToolbarName]",
   "buttons": [
     {
         "name": "[Button 1 Name]",
         "command": "[Toolbar Command Function]",
         "iconText": "[Icon Text]",
         "iconURL": "[Icon URL]"
      },
      {
         "name": "[Button 2 Name]",
         "command": "[Toolbar Command Function]",
         "iconText": "[Icon Text]",
         "iconURL": "[Icon URL]"
       }
       ....
      {
         "name": "[Button n Name]",
         "command": "[Toolbar Command Function]",
         "iconText": "[Icon Text]",
         "iconURL": "[Icon URL]"
       }
    ]
}
The first field in the toolbar's json file called "name" represents the name of the overall toolbar. It is used internally to associate all of the buttons to the single toolbar menu.
Next you need to define the buttons that will be added inside of the toolbar. You can have n number of buttons (1 - n) and they are listed in the json array above inside of the "buttons" field. The "name" field of the button is used to define the button's internal name which is used internally to associate the button to the toolbar and to associate the button to it's onClick function. The "command" field is used to define the function of the button. The button's command can come in one of two forms: It can be a Javascript function (which can be defined in a script contained in the manifest's Scripts field) or it can be a FormIt Command i.e. "Draw: Circle". There is not a master list of the FormIt commands at present but you can obtain a list by running the Messages plugin.
The last two fields of the button's json array are the "iconText" and "iconURL" fields. The "iconText" field is used to set the tooltip and description text in the button and the "iconURL" field can be set to use a custom icon for the button. After the buttons have all been defined in the toolbar json file, the plugin is ready to go. If there are any additional javascript functions you would like to define, add them to the same folder as the manifest.json file and be sure to add the file reference to the "Scripts" field of the manifest file as well so that FormIt can find the files.
3 - Creating a Panel
The first step in creating a panel plugin is to define in your manifest.json file that you are creating a panel using the "panel" field (see manifest file above). The panel field should be set to a new HTML file that you create. The HTML file will design the layout and functionality of the panel. All style sheets and javascript files will be linked to the HTML document through the panel. The PLUGINLOCATION string will be replaced with the default directory of the server where the files are located.
The panel.html file will be set up and look exactly as a web page will embedded inside of FormIt. You can add any div elements or styling that you would like to your panel and hook up any buttons to any functions defined in your Javascript or within FormItCore. Once your panel web page  is finished and added to the manifest file you can begin testing your panel.
4- Installing/Uninstalling Plugins
Pyramid:
Open the Javascript Console

Web:
Open FormIt Web in a web browser
Open the JavaScript console using F12.
In the JavaScript console, type the following:
Install: FormIt.InstallPlugin(url);
Uninstall: FormIt.UninstallPlugin(url);
Jeff's Git repo contains links to installing the internal plugins Jeff has created (tentatively only work with Pyramid):
https://jhauswirth.github.io/FormItPlugins/
4 - Important Notes about Plugins
Most of the Javascript language functionality is supported by the FormIt Infastructure however there are functionalities that have been extended by FormIt to allow crossplatform support of plugins. For this purpose, a cross platform interface javascript file exists that will assist in writing functionality for Windows and Web applications when their frameworks may behave differently. FormIt's extended Javascript functionality can be accessed through the namespace: FormItInterface.
Tentatively, the following functions are supported for cross platform support:
Adding Event Listener: FormItInterface.AddEventListener(string messageToListenFor, callback)
   This function will add an event listener for the corresponding message will handle receiving the message back through the optional callback function passed into the listener.
FormItConsole: FormItInterface.FormItConsole
   The FormItInterface.FormItConsole is a static object that is accessible by all of the javascript. The FormItInterface.FormItConsole object has extended functionality for cross platform support between different consoles in the two applications and where their logs are printed as well as their scope.
 FormItConsole.CallMethod: FormItInterface.FormItConsole.CallMethod(method, args, callback)
   The CallMethod() function will call methods through FormIt's framework. This method be used when calling infastructure methods such as "Draw: Circle" so that it can be routed into FormIt's core to execute the command in the appropriate scope for Web or Windows. The method is a string name of the function to be called, the args are a json encoded string of the parameters of the function, and the optional callback method will be called with the results of the CallMethod function passed in.
More functionality will be added as necessary to the interface script. 