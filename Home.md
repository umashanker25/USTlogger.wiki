# USTLogger is a source code for redirecting nslog output in a file.

## Objective-c

## Installation

    Add USTLogger.h and USTLogger.m into your source bundle.


    #import "AppDelegate.h"
    #import "USTLogger.h"

    @interface AppDelegate ()

    @end

    @implementation AppDelegate


    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [[USTLogger sharedInstance] writeNSLogToFile];
    NSLog(@"didFinishLaunchingWithOptions");
    
    return YES;
    }