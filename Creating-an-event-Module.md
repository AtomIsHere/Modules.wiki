To create an event module you have to create a package called modules in the root of your project (The "java" folder), create a class inside the package called ModuleClass, make it extends "EventModule" 
```java
public class ModuleClass extends EventModule {
    
}
```
The just add your normal event code inside that class. For Example:
```java
public class ModuleClass extends EventModule {
    @EventHandler
    public void onPlayerJoin(PlayerJoinEvent e) {
        //Do stuff
    }
}
```