# TamarinOpenXrAndroidBindings

This is a java-c binding for OpenXR on Android. It provides similar functionally (and uses a similar approach) to LWJGL's OpenXR binding but is targeting android rather than PC. 

This is primarily a **thin** binding to the c api. Meaning all OpenXR function calls and structs are exposed 1 to 1 to the java layer. It additionally has funcionality for handling native memory (for use in those calls and structs) and a small amount of thick-binding for certain start up operations which are inconvenient to do over a java-c boundary.

Note that this project makes extensive use of code generation. Therefore **you will not see any of theOpenXR structs or functions** by looking at the source code. Instead look at the dependency or build the project to see the generated file.

## Tamarin

The primary purpose of this binding is to allow Tamarin (a VR library for JMonkeyEngine) to run on Android. As such the best example of how to use this library can be found in the android module of [Tamarin](https://github.com/oneMillionWorlds/Tamarin).

Note that TamarinOpenXrAndroidBindings is **extremely** low level and difficult to use. If you want to get an android VR project up and running quickly using Tamarin and JMonkeyEngine is likely to be much easier (which will indirectly use this project but in a much more user friendly way). [TamarinTestBedAndroid](https://github.com/oneMillionWorlds/TamarinTestBedAndroid) is an example project showing a working VR application that could be run on an android VR device (e.g. Quest)

## Gradle/maven dependency

This project is provided as a maven/gradle dependency.

Find the most recent version (and the syntax to add it to your project) at [mvnrepository](https://mvnrepository.com/artifact/com.onemillionworlds.tamarin/openxr-bindings-native)

## Quick start

Unlike PC based openXR it is necessary to initialise a binding before using 

    ThickC.initializeLoader(androidActivity);

Note androidActivity should be the activity itself **not** `androidActivity.getApplicationContext()`

This should be called some time after the activity is ready (the onResume is a possible place to do this but makes sure you only call it once)

After this it should be possible to call all the openXR methods. They are all found as static methods on the XR10 class. Full documentation of the openXR calls required to set up a VR application are beyond the scope of this wiki but the calls for setting up an OpenXR session (and pairing it with an existing openGL session) can be seen at https://github.com/oneMillionWorlds/Tamarin/blob/main/tamarin-android/src/main/java/tamarin/android/openxr/OpenXrAndroidSessionManager.java#L189

An example of the first calls are:

    private void createOpenXRInstance(InitialisationData initialisationData) {
        try (MemoryStack stack = MemoryStack.stackGet().push()) {
            // skip the layers check as android doesn't provide any debugging layers
            ExtensionsCheckResult extensionsCheckResult = makeExtensionsCheck(stack, xrSettings.getRequiredXrExtensions());
            this.extensionsLoaded = extensionsCheckResult.getExtensionsLoaded();
            for(String extension : extensionsCheckResult.getExtensionsLoaded().keySet()){
                if (extensionsCheckResult.getExtensionsLoaded().get(extension)){
                    LOGGER.fine("OpenXR extension " + extension + " loaded");
                }else{
                    LOGGER.warning("OpenXR extension " + extension + " NOT loaded");
                }
            }

            missingXrDebug = extensionsCheckResult.missingXrDebug();

            if(extensionsCheckResult.missingOpenGL()) {
                throw new IllegalStateException("OpenXR library does not provide required extension: " + XR_KHR_OPENGL_ES_ENABLE_EXTENSION_NAME);
            }
            missingHandTracking = extensionsCheckResult.missingHandTracking();

            XrSettings.XRVersion xrVersion = xrSettings.xrApiVersion;
            // should this be a XrInstanceCreateInfoAndroidKHR?

            XrInstanceCreateInfoAndroidKHR androidKHR = XrInstanceCreateInfoAndroidKHR.calloc(stack);
            androidKHR.type$Default();
            androidKHR.applicationActivity(initialisationData.activityContext);
            androidKHR.applicationVM(initialisationData.javaVm);
            androidKHR.next(NULL);

            XrInstanceCreateInfo createInfo = XrInstanceCreateInfo.calloc(stack)
                    .type$Default()
                    .next(androidKHR.address())
                    .createFlags(0)
                    .enabledApiLayerCount(0)
                    .enabledApiLayerNames(NULL)
                    .applicationInfo(XrApplicationInfo.calloc(stack)
                            .applicationName(stack.utf8(xrSettings.getApplicationName()))
                            .apiVersion(XR10Utils.xrMakeVersion(xrVersion.getMajor(), xrVersion.getMinor(), xrVersion.getPatch())))
                    .enabledExtensionCount(extensionsCheckResult.getNumberOfExtensionsToLoad())
                    .enabledExtensionNames(extensionsCheckResult.getExtensionsToLoadBuffer().address());


            XrInstance.HandleBuffer pp = XrInstance.create(1,stack);
            checkResponseCode(XR10.xrCreateInstance(createInfo, pp));
            xrInstance = new XrInstance(pp.get(0));
        }
    }

## Memory management

### MemoryStack 

The c binding requires native memory. MemoryStack provides an easy and efficient way to access **stack based** thread local native memory. This functions by allocating (by default) 64kb of native memory when first used and keeping it forever. This stack is then reused for different calls. This is considerable more efficient that allocating new memory for each struct and buffer required for each call

    try (MemoryStack stack = MemoryStack.stackGet().push()) {
         // this pushes a stack frame, memory can be allocated here
    }
    // the stack frame exits and previously used memory becomes available again to use

### Structs

Structs are conceptually similar to java objects but considerably lower level; they are a contiguous section of memory that contains some complex object. TamarinOpenXrAndroidBindings allows for allocating structs both on the stack (fast, short lived), backend by java managed memory (slow, automatically garbage collected) or native allocated (probably moderate speed, a pain, has to be manaually freed, probably not a good idea)

#### Allocating structs on the stack

     try (MemoryStack stack = MemoryStack.stackGet().push()) {
         XrSystemGetInfo xrSystemGetInfo = XrSystemGetInfo.malloc(stack)
                            .type$Default()
                            .next(NULL)
                            .formFactor(XrFormFactor.FORM_FACTOR_HEAD_MOUNTED_DISPLAY);

         // use xrSystemGetInfo  in some openXR call
    }

**Don't do this:**

     try (MemoryStack stack = MemoryStack.stackGet().push()) {
         this.xrSystemGetInfo = XrSystemGetInfo.malloc(stack)
                            .type$Default()
                            .next(NULL)
                            .formFactor(XrFormFactor.FORM_FACTOR_HEAD_MOUNTED_DISPLAY)
    }

as after the stack frame exits this.xrSystemGetInfo will have its memory reallocated for other structs to use (so if you read it later it will contain junk)

Note there are calloc and malloc versions of each allocation. `calloc` will allocate the memory and clear it (so everything starts with zeros) whereas `malloc` will leave whatever memory was there to begin with. However malloc will throw an exception if a struct is used without all of its setters being called so it is the recommended approach to use.

#### Allocating a long lived struct

If a struct is going to be kept long term (usually not the case) you can instead allocate it in its own direct memory. This is still native memory but it is separate from the stack and long lived

    XrSystemGetInfo systemInfo = XrSystemGetInfo.create();

Note it is very important that the java object (in this case systemInfo) is retained for as long as the memory will be used to ensure it is not garbage collected

Do do:

    this.systemInfo = XrSystemGetInfo.create();

    // later
    someCallOtherStuctMethod(this.systemInfo.address())

Do not do

    this.systemInfoAddress = XrSystemGetInfo.create().address();

    // later
    someCallOtherStuctMethod(this.systemInfoAddress)


### Buffers

Buffers are used to hold primarives (ints, longs etc) and are used both for giving values to OpenXR and for OpenXR to return them to us

#### Allocating buffers on the stack

     try (MemoryStack stack = MemoryStack.stackGet().push()) {
         LongBufferView bufferFor5Longs = stack.mallocLong(5);
     }

#### Allocating long lived buffers

    LongBufferView bufferFor5Longs = LongBufferView.createLongBufferView(5)

Just like structs it is important to keep a reference to the LongBufferView for as long as you want the memory to not be garbage collected
