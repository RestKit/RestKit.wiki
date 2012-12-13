tl;dr:

    pod 'RestKit', '~>  0.20.0pre'

# If you're new to CocoaPods

## CocoaPods Overview

CocoaPods is a dependency manager for iOS. It lets you specify and manage your 3rd-party library dependencies in a single text file (called a "Podfile").  CocoaPods uses a command-line executable ("pod"), and its end result is a new .xcworkspace based on your .xcodeproj, that already has all the 3rd-party code pulled in.

The process of using CocoaPods is typically:
   1. You create a Podfile.
   1. You run "pod install Podfile".
   1. CocoaPods downloads the 3rd-party code and creates a new .xcworkspace.
   1. From now on, you use that .xcworkspace to open your project in Xcode.

For more information on CocoaPods, see [http://cocoapods.org/](http://cocoapods.org/)

## Installing CocoaPods
   1. gem install cocoapods
   1. pod setup

## Creating your Podfile 
Create the Podfile in the root of your Xcode project directory. Here's an example Podfile pulling in the lastest RestKit:

    platform :ios, '5.0'
    pod 'RestKit', '~>  0.20.0pre'

## Running pod install
Do this from the root of your Xcode project directory, where your Podfile is.  

   1. pod install 

You should now have a .xcworkspace. Open this in Xcode and start coding :)