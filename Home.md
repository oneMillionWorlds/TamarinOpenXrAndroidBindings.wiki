Notes

ThickC.initializeLoader(this);


LWJGL differences

                    .enabledExtensionCount(extensionsCheckResult.getNumberOfExtensionsToLoad())
                    .enabledExtensionNames(extensionsCheckResult.getExtensionsToLoadBuffer().address());

vs 

                    .enabledExtensionNames(extensionsCheckResult.getExtensionsToLoadBuffer().address());

Remove getPhysicalBindingForAction from Testbed