Quick Start

The objectives behind this project is to build a Learning Management System (LMS) Mobile application, to be highly testable, scalable both vertically and horizontally, as the main objective is to handle up to 400.000 users in education system (students, teachers, parents), loosely coupled, and easily maintainable.

This guide is intended for those who want to get a version of Akademi Al running as quickly as possible (e.g. for a development environment). 

Setup

Getting the code

You can get a copy of Akademi Al using Git.

Using Git

If you don’t already have [Git.](http://git-scm.com/)

Windows

Download the last version of Git and choose the 64/32 bit version. After the file is downloaded, install it in the system. Once installed, select Launch the Git Bash, then click on finish. The Git Bash is now launched.

Debian/Ubuntu

You can install it  on Debian/Ubuntu by running

    $ sudo apt-get install git


Once you have a copy of Git installed on your system, getting the lastest source for Akademi Al is as simple as checking out code from the repo, like so:

    $ git clone https://github.com/openakademi/akademi_al.git

Application root

Wherever you check out the code to, we’re going to call that your application root. The application root is the folder that has folders such as android, assets, and lib. For the purposes of this tutorial, we’ll assume your application root is /home/user/akademi_al.


Dependency Installation

This application is built with Flutter. For this we need to have Dart SDK and Flutter SDK installed on our computer.

Installing the Dart SDK

As the following instructions show, you can use a package manager to easily install and update a stable channel Dart SDK. Alternatively, you can [build the SDK from source](https://github.com/dart-lang/sdk/wiki/Building), grab a [Dart Docker image](https://hub.docker.com/_/dart), or install from [any release channel](https://dart.dev/get-dart#release-channels) by [downloading the SDK as zip file](https://dart.dev/get-dart/archive).

Note: The Flutter SDK includes the full Dart SDK, and has Dart’s [dart](https://dart.dev/tools/dart-tool) command-line interface in its bin folder.

Windows

You can install the Dart SDK using [Chocolatey](https://chocolatey.org/).

To install the Dart SDK:

    C:\> choco install dart-sdk

MacOS

[Install Homebrew,](https://brew.sh/) and then run the following commands:

    $ brew tap dart-lang/dart
    $ brew install dart


Installing the Flutter SDK

Download the following installation bundle to get the latest stable release of the [Flutter SDK](https://docs.flutter.dev/get-started/install?gclid=CjwKCAjwnZaVBhA6EiwAVVyv9Nw-BCl8IR4Cp3m3pcBfCorzCgj1FUAjarn1T6y-9LIAd76KQk3tOhoChQwQAvD_BwE&gclsrc=aw.ds)


Editor

Set up your favorite editor following this guide: [Editor](https://flutter.dev/docs/get-started/editor)

Running Application

Got to project root and execute the following command in console to get the required dependencies:

    flutter pub get

This project uses inject library that works with code generation, execute the following command to generate files:

    flutter packages pub run build_runner build –delete-conflicting-outputs

or watch command in order to keep the sources code synced automatically:

    flutter packages pub run build_runner watch 


Build and run

Use the command below to run the application on the emulator/simulator

    flutter run

Packages

Inside the lib/src folder the app is divided in different packages based on the feature.
Inside of each package related to a specific feature you will find two packages:

-	bloc
Inside this package will be the classes necessary to handle the state for this specific feature. 
These classes are generated using the Bloc plugin in android studio.
They follow the conventions of Bloc architecture: [Bloc](https://bloclibrary.dev/)

-	view
Inside this package you will find the view layer for this specific feature.
Two important concepts in this layer are”
	    Scenes: these are widgets which represent a screen
	    Components: these are reusable widgets used as building blocks in scenes


In the lib/components package you will find basic widgets used through-out the app like: Button, Text, Icons, etc.

In the lib/generated package is code generated in compile time which should not be modified by hand.

In the lib/packages are the repository packages for different entities used through-out the app.
These packages are organized in lib/ and a src/ package inside.
Each package has a [entity]_repository class which is injected then in the corresponding widgets.
These repository classes have usually two dependencies: An ApiProvider and a [Hive](https://pub.dev/packages/hive)Repository.
The ApiProvider class is responsible for making the api calls in the backend to fetch the data related to this entity
The HiveRepository is responsible for fetching data from the local database  Hive.


Changing environments

To change the environment which the application access you need to go and change the file located in: lib/packages/http_client/lib/src/config/http_config.dart
Inside you will find the const variables which represent the baseUrl of the apiEndpoint.

Here the “baseUrl” and “browserBaseUrl” must be changed to change environment and must be equal.

Ex:
    static const baseUrl = “ https://xxxxx.xxx/”;
    static const browserBaseUrl = “ https://xxxxx.xxx”;




Logging in For the First Time

In order to access the application you must first register as a student, and after confirming the email, you can log in to the application to access all its modules.



Offline database

In Akademi.Al you can save videos and whatch them in offline mode. For that is used [HIVE](https://pub.dev/packages/hive) database.

HIVE

Hive is an easy, fast, secure NoSQL database implementation for Flutter Applications. Hive is a lightweight and fast key-value database solution and is written in pure Dart. Hive is a dart package used in Flutter applications for storing data locally and manipulating the data on a targeted device.

A database typically allows developers to store, access, search, update , query, and otherwise manipulate data in the database via a developer language or API. These types of operations are done within an application, in the background, typically hidden from end-users. Many applications need a database as part of their technology stack. The most typical database operations are CRUD: Create, Read, Update, Delete. 


SUGGESTED PLUGINS

If you are using AndroidStudio as editor we will suggest these plugins:

•	Bloc – Generates screen, state, actions and bloc classes
•	JsonToDart – Plugin quickly generates Dart Model classes from JSON text. It can find inner classes in nested JSON and create classes in single file


Pull Requests

We welcome and encourage all pull requests. It usually will take me within 24-48 hours to respond to any issue or request. Here are some basic rules to follow to ensure timely addition of your request:
1.	Match coding style (braces, spacing, etc.) This is best achieved using Reformat Code feature of Android Studio CMD+Option+L on Mac and CTRL + ALT + L on Linux + Windows .
2.	If its a feature, bugfix, or anything please only change code to what you specify.
3.	Please keep PR titles easy to read and descriptive of changes, this will make them easier to merge :)
4.	Pull requests must be made against develop branch. Any other branch (unless specified by the maintainers) will get rejected.
5.	Check for existing issues first, before filing an issue.
6.	Make sure you follow the set standard as all other projects in this repo do
7.	Make sure the package name conforms to the format: github.nisrulz.<app_name>



Troubleshooting

If you run into a bug, please open an issue in the [issue tracker](https://github.com/openakademi/akademi_al/issues)




GNU GENERAL PUBLIC LICENSE

Copyright © <2022> <Akademi.al>

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, version 3.
This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

For more check https://www.gnu.org/licenses/.