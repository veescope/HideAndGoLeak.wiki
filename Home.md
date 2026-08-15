<img width="100" height="100" alt="HideAndGoLeak-100x100" src="https://github.com/user-attachments/assets/5f72f9f6-b554-485c-8ebb-c67ae52595ac" />
Welcome to the HideAndGoLeak wiki!

# **LeakDetective Documentation**

# **Overview**

**Hide and Go Leak** is a high-performance memory management framework designed for iOS, Apple TV, and macOS. It enables developers to detect memory leaks—specifically retain cycles—in real-time during the development lifecycle without incurring a significant performance penalty.

The framework works by maintaining weak references to tracked objects. If an object is expected to be deallocated but remains in memory, LeakDetective identifies the leak and provides diagnostic information.

# **Getting Started**

To get started, simply add the swift package to your XCode Project.  

1. If you are not familiar with this process, check [Xcode’s documentation](https://developer.apple.com/documentation/xcode/creating-a-standalone-swift-package-with-xcode).  
2. The Swift Package dependency is found by selecting the main project name in the files section of XCode.

<img width="1376" height="584" alt="image3" src="https://github.com/user-attachments/assets/956da294-cafd-45f9-94c1-8a88c6868913" />

3. Select the “Package Dependencies” tab in XCode.  
4. Press the “+” symbol to add a new package.

<img width="1106" height="634" alt="image4" src="https://github.com/user-attachments/assets/2c8ad1e1-3250-4597-8306-cf439ae09a1d" />

5. Enter the URL for “HideAndGoLeak” which is:  
 [https://github.com/veescope/HideAndGoLeak](https://github.com/veescope/HideAndGoLeak)  
7. Press the “Add Package” button.  
8. XCode will prompt you for a target for this package.  If you have multiple targets, you will need to add them later.  

<img width="1093" height="612" alt="image2" src="https://github.com/user-attachments/assets/05002744-4572-40f2-b7c8-8f7a18987ed0" />

9. Select the “Add Package” button.  
10. You should see the “Package Dependencies” under the XCode files section.

<img width="293" height="491" alt="image1" src="https://github.com/user-attachments/assets/8ee8bf6d-0280-4bf0-bc20-319ba32fddc0" />


11. Check to make sure the package has been resolved correctly and that there are no warnings in XCode.

# **Core Components**

## **MemoryObject**

A wrapper class used to track individual instances. It utilizes a weak reference to ensure that the tracking mechanism itself does not contribute to a retain cycle or prevent the object from being naturally deallocated.

* **trackedObject**: A `weak` reference to the object being monitored.  
* **infoDescription**: An optional string providing context about the object (e.g., class name or purpose).

## **LeakDetective**

The primary utility class contains static methods for object tracking, cleanup, and system resource inspection.

# **Key Features**

## **1\. Object Tracking**

Tracking is initiated by passing an object to the detective. The framework generates a unique identifier based on the object's memory address.

| Method | Description |
| :---- | :---- |
| `trackObject(_:description:)` | Starts tracking an object and returns its unique memory address identifier. |
| `trackObject(_:uniqueName:description:)` | Tracks an object using a custom key. Returns `false` if an object with that name already exists and is still in memory (indicating a leak). |
| `trackObjectDebugOnly(_:)` | Executes tracking only in `#DEBUG` builds. |

## **2\. Leak Detection Logic**

The framework identifies leaks by checking if a previously tracked unique name is still associated with an active object. If `trackObject(uniqueName:)` is called and finds the old instance still exists, it flags a potential retain cycle.

## **3\. System Inspection**

Beyond individual objects, `LeakDetective` provides insight into global system resources:

* **RAM Usage**: Calculates free, used, and percentage of RAM utilized by the application.  
* **Disk Space**: Reports available disk space on the device.  
* **Memory Footprint**: The `all()` method provides a summary of all currently tracked objects and calculates their total size in bytes using `malloc_size`.

# **Implementation Example**

To detect a leak in a parent-child relationship (a common source of retain cycles), use the unique name tracking method:import LeakDetective

class MyClass {

    var child: MyChildClass?

    init() {

        self.child \= MyChildClass(parent: self)

        

        // If trackObject returns false, the previous instance of "MyClass" leaked

        if \!LeakDetective.trackObject(self, uniqueName: "MyClass") {

            fatalError("Leak detected in \\(\#function) line \\(\#line)")

        }

    }

}

class MyChildClass {

    var parent: MyClass? // Potential retain cycle if not 'weak'

    init(parent: MyClass) {

        self.parent \= parent

    }

}

# **API Reference: System Statistics**

| Property | Type | Description |
| :---- | :---- | :---- |
| `freeRAM` | `UInt64` | Total virtual memory size is currently free. |
| `usedRAM` | `UInt64` | Internal and compressed memory used by the task. |
| `percentageRAMUsed` | `Double` | Ratio of used RAM to total (used \+ free) RAM. |
| `freeDiskSpace` | `UInt64` | Available volume capacity for important usage. |

# **Cleanup & Maintenance**

`LeakDetective` includes automatic and manual cleanup routines to ensure the tracking dictionary does not grow indefinitely:

* **removeFreedObjects()**: Iterates through tracked items and removes any where the `weak` reference has become `nil`.  
* **removeObject(\_:)**: Manually stops tracking a specific instance.  
* **trackObjectFreeing(\_:time:)**: Tracks an object and automatically checks if it has been leaked after a specified `TimeInterval`.