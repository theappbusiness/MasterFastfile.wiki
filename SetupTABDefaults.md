# Quick simple setup using TAB defaults

The following describes the easiest, quickest way to setup fastlane for your awesome iOS project. First things first make sure you have fastlane added to your Gemfile or at least on your local machine.

## Setting up your Fastfile and Appfile

To setup your project to use the master Fastfile go to your project root directory and run the following command

```
$ curl https://bitbucket.org/theappbusiness/tabfastlanemaster-ios/raw/bdc99a6bc47562c5bd5c9a16a25ea9cd6d8b6cb3/setup.sh | sh
```

This will download and execute a small shell script which will create all the necessary default files.

The TABMasterFastfile defines the following lanes

* test
    * runs tests
* hockey
    * runs tests
    * sets build number
    * adds build info to app icon
    * builds and archives project
    * generates changelog from git commits
    * uploads app to hockey
* hockey_no_test
    * sets build number
    * adds build info to app icon
    * builds and archives project
    * generates changelog from git commits
    * uploads app to hockey

## Setting up your environment

Before we can run our any of our lanes we need to set up our environment. This for once is a relatively pain free experience so fret not!!! Fastlane uses .env files to define a list of environment variables. If we create a .env.default file any environment variable declared here will automatically be set when fastlane executes. In the .env.default file we define environment variables as follows

```
ENV_VARIABLE_NAME=value
```

#### Fastlane Environment variables

###### GYM_SCHEME
Name of xcode scheme to build REQUIRED
###### GYM_CODE_SIGNING_IDENTITY
Code Signing identity to uses (a.k.a "iPhone Distribution: The App Business LTD") REQUIRED
######FL_HOCKEY_TEAMS
Hockey team that has access to app (normally 23022)
######FL_HOCKEY_API_TOKEN
Your Hockey API token REQUIRED
######FL_HOCKEY_NOTIFY
1 to email hockey team that new build is ready 0 to not notify
######FL_HOCKEY_PUBLIC_IDENTIFIER
Hockey App ID REQUIRED
######FL_UPDATE_PLIST_DISPLAY_NAME
The display name of your app FL_UPDATE_PLIST_PATH must also be set
######FL_UPDATE_PLIST_PATH
The path to your app Info.plist

#### TAB Environment variables

###### ICON_OVERLAY_ASSETS_BUNDLE
Location of Assets.xcassets REQUIRED if ICON_OVERLAY_SOURCE_PATH not set

######ICON_OVERLAY_SOURCE_PATH
Loaction of AppIcons when not using xcassets REQUIRED if ICON_OVERLAY_ASSETS_BUNDLE not set

###### XCODE_PATH
For jenkins use, sets the xcode app to use, current acceptable values are as follows "/Applications/Xcode7.2.app", "/Applications/Xcode7.1.1.app", "/Applications/Xcode.app" REQUIRED if jenkins

###### TAB_USE_TIME_FOR_BUILD_NUMBER
Boolean value if set to true will set the apps build number to the current time.

If value set to false or missing the build number will be set as the jenkins or teamcity build number.

## Running fastlane

We can now run fastlane from our project root with the following

```
$ fastlane test
```
or
```
$ fastlane hockey
```
or
```
$ fastlane hockey_no_test
```


[Next: Supporting multiple environments](MultipleEnvironments)

[Home](Home)
