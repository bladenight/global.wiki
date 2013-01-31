**WORK IN PROGRESS !!!!**

# Prerequisites

You need the following tools:

*     Eclipse
*     The Eclipse EGit plugin (available in Eclipse under Install software / Collaboration / Eclipse EGit)
*     JDK
*     Maven
*     Android SDK

# Get the code

You have to clone 5 different repositories and create the corresponding Eclipse projects. All repositories are available on Github.

*     [bladenight/bladenightapp-common](https://github.com/bladenight/bladenightapp-common) : code shared between the client and the server
*     [bladenight/bladenightapp-android](https://github.com/bladenight/bladenightapp-android) : the Android client
*     [bladenight/bladenightapp-server](https://github.com/bladenight/bladenightapp-server) : the server, in Java
*     [bladenight/bladenightapp-simulator](https://github.com/bladenight/bladenightapp-simulator) : client capable of simulating several clients and replaying entire bladenights 2012 from the log files
*     [ocroquette/wampoc](https://github.com/ocroquette/wampoc) : a Java library implementing the [WAMP protocol](http://wamp.ws/).

For each of them, follow these steps:

*     File / Import
*     Projects from Git
*     Select “URI”
*     Enter the following URI: ssh://github/<repository>
*     Finish with defaults

Note that due to the way EGit works, the source files are physically not in your workspace (they are by default in ~/git/<name>).

If you get an error during the import of bladenightserver, clone on the command line (git clone …) and then import the clone into the workspace as workaround.

# Building


Once you have the 3 projects, you can build them.

Start with the shared library (bladenightlib):

```
cd bladenightlib
./update.sh
```

Then in Eclipse clean and build bladenightapp and bladenightserver.

You can also run the JUnit tests for bladenightlib:

*     Right click on the bladenightlib project
*     Run As
*     JUnit Test

JUnit shall pass.
Starting the server

*     Right click on bladenightserver / … / Main.java
*     Run as / Java application
*     It will start and report an error (“please provide -Dbnserver.configuration”)

You have therefore to create your own configuration files:
```
cp -r config/development config/users/<your login>
```
You can modify the files as required.

Then:

*     Add the following VM argument: `-Dbnserver.configuration=config/users/<your login>/bnserver.properties`
*     Start again. The server should be up and running

Starting the client

*     Right click on bladenightapp
*     Run as / Android Application

If your phone is connected via USB and recognized, the application will start on your phone. Otherwise it will start in the emulator.

You should have access to the productive and the development servers out of the box (check the app settings).

If you want to have access to your own instance of the server, you have to modify the class ApplicationConfiguration. For now, the available servers are hard-coded:

```
...
	public static void initializeNetwork(Context context) { 
		Helper.defineDefaultLogicalNames();
		if ( DeviceId.isDeviceSpecial(context)) {
			Helper.defineLogicalName("TEST-Olivier", "http://192.168.178.37:8080");
		}
...
```

Just add your own TEST-… logical name pointing to your own server.

Be careful while testing not to mess up with the productive server !
