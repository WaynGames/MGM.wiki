# MGM Main Concepts :

## InputListener :
These scripts run on hte main thread and are charged to capture tue player input through the new component ssytem and store them in the components data of an entity.

## Capabilities :
These scripts are to be attached in the inspector to a game object that goes through the conversiont workflow to add the component necessary to run the job system that define the behavior wanted for a capability. They can be inherited from to further customize the behavior.

## Systems : 
As stated above, the capabilities behavior are defined in job systems that are scheduled on the main thread to be executed on "background" threads. They rely on the [WriteGroups](https://docs.unity3d.com/Packages/com.unity.entities@0.0/manual/ecs_write_groups.html) feature of the  job system to define a base behavior (generaly loging some data) that can be overwriten by adding a new system that filters on complementary components. 