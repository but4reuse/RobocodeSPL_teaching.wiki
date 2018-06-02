# Getting ready
Before starting, it might be useful to know the basics of two separated things:
- FeatureIDE https://github.com/FeatureIDE
- Robocode http://robowiki.net/ and the Module Robocode Framework https://github.com/jabiercoding/ModuleRobocodeFramework

## Install Environment
- RobocodeSPL is an Eclipse project, to use it easily you should install EclipseIDE.
- To use RobocodeSPL in Eclipse you need to add FeatureIDE to your Eclipse installation. In EclipseIDE menu: Help -> Eclipse Marketplace -> search FeatureIDE. Check "Feature Modeling", "featureIDE", "FeatureIDE extension for FeatureHouse", and if you want "FeatureIDE example projects", then install them.

## Import Projects
- On EclipseIDE, click right on "Package Explorer" view, click on "import" and choose your preferred method to import the project. To use RobocodeSPL you just need to import "RobocodeSPL" folders.
- This is not mandatory but it will be better if you also import the project ModuleTester from https://github.com/jabiercoding/ModuleRobocodeFramework It will allow you to easily see your bots in action.

## How to use
- In the configs folder you can select the features of the robot that you want to create. Then save it. To change the selected config file please Right click the config file -> FeatureIDE -> Set as current configuration.
- In the src folder we will automatically have the source code of the robot.
- The generation is not magic : in the features folder we have the modular implementation of the features based on the FeatureHouse compositional approach.
- In the build folder there is an ant file that will automatically create the jar files of the selected robot (the one in the "src" folder) and it will prepare the robot for testing : Right click on build.ant file -> Run As -> Ant Build. Press F5 in the build folder to see the "ready to use" robots. If the build failed because the ant was unable to find a javac compiler, then download an Eclipse JDK so you will have something like C:\java\jdk1.8.0_121. Then, in Eclipse menu, go to Window -> Preferences. Then Java -> Installed JREs, Add and select the downloaded JDK.
- In the ModuleTester project there are some Java main methods that can be used to launch the battles directly to see the built robot in action. For example right click on LaunchRobocode1v1.java file -> Run As -> Java Application.

## Create new Feature and test it
### Create a feature
- With FeatureIDE installed, in the RobocodeSPL project, open model.xml. Select the parent feature from which you want to create your child feature, then right click the parent and select Create feature below. Then introduce the name of the feature. In the features folder of the project, a new folder with this name will be automatically created to introduce its implementation.

### Implement a feature
The implementation of a feature must be introduced in the corresponding folder of the RobocodeSPL "features" folder. Not in the "src" folder as the "src" folder is the derived robot from the current configuration. Check for a similar feature in the features folder to see how it should be implemented.

### Derive a robot with a given configuration
Create a configuration file "config" in the "configs" folder of RobocodeSPL. Open it and select the features with the FeatureIDE editor for configurations. Check that the config file is the currently selected. Right click the config file -> FeatureIDE -> Set as current configuration, this way, the robot will be automatically derived in the "src" folder of RobocodeSPL.

### Build a robot source code
Once you have the source code of a derived robot in the "src" folder of RobocodeSPL. Open the "build" folder of RobocodeSPL, right click build.ant and select "Run as" -> Ant build. Then right click the "build" folder and click refresh (or F5 with the folder selected). You will see the jar files.

### Watch the bot in action
Follow the steps for Deriving a robot and Building a bot described below. Then, in ModuleTester project, right click the LaunchRobocode1v1.java and Run as -> Java application. Robocode application will be launched and the built robot will be there with the name jab.Module.
