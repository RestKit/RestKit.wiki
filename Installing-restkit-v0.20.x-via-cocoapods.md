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
    # platform :osx, '10.7'
    pod 'RestKit', '~>  0.20.0pre'

Note that if you are installing into an OS X app, you'll want to comment out the `:ios` platform declaration and enable the `:osx` platform declaration instead.

## Running pod install
Do this from the root of your Xcode project directory, where your Podfile is.  

   1. pod install 

You should now have a '.xcworkspace' file within your project directory. You will use this workspace going forward instead of the '.xcodeproj' file.

## Adding Frameworks to the Precompiled Header File

Open your project's precompiled header file within Xcode. This file is generally named after your project and has a '.pch' suffix. Add the following lines:

``` objc
#import <Availability.h>
#if __IPHONE_OS_VERSION_MIN_REQUIRED
  #import <SystemConfiguration/SystemConfiguration.h>
  #import <MobileCoreServices/MobileCoreServices.h>
#else
  #import <SystemConfiguration/SystemConfiguration.h>
  #import <CoreServices/CoreServices.h>
#endif

// If using Core Data, you may also wish to append
#import <CoreData/CoreData.h>
```