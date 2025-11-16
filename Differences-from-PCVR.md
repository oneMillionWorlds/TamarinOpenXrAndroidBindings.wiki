# Initialisation

Before any OpenXR calls can be made the runtime must be initialised. This is done by calling xrInitializeLoaderKHR. There is no equivalent of this in PCVR. TamarinOpenXrAndroidBindings has a special call ThickC.initializeLoader that does this 

# Creating the instance

xrCreateInstance is called much like in PCVR but the XrInstanceCreateInfo must have a XrInstanceCreateInfoAndroidKHR put into the NEXT chain. This gives details on the activity and VM