We are now trying to design a modular system for well... modules. 

1. **Module**: This is the interface that defines the contract for all modules. It contains pure virtual functions that must be implemented by any module. It ensures that all modules adhere to a common interface, making it easier to manage them in a centralized way.
    
2. **AModule**: This is an abstract class that implements `IModule` and provides default implementations for some or all of the methods defined in `IModule`. This class can implement common behavior that is shared across all modules, reducing code duplication.
    
3. **WindowModule, InputModule, etc.**: These are concrete classes that inherit from `AModule` and implement the specific behavior for each module. They can override methods from `AModule` to provide module-specific behavior.
    
4. **REGISTER_MODULE Macro**: This macro helps in registering a module along with its dependencies in the `ModuleRegistry`. It makes the registration process easier and less error-prone by automating the creation of registrar objects and instances of the modules.
    
5. **ModuleRegistry**: This is a singleton class that manages all the modules in the system. It keeps track of all registered modules and their dependencies, and provides methods to initialize, update, and clean up modules in the correct order based on their dependencies.

```mermaid 
classDiagram
    class IModule {
        +virtual InitializeModule() : void = 0
        +virtual UpdateModule() : void = 0
        +virtual CleanUpModule() : void = 0
    }
    
    class AModule {
        +InitializeModule() : void
        +UpdateModule() : void
        +CleanUpModule() : void
    }
    
    class WindowModule {
        +InitializeModule() : void
        +UpdateModule() : void
        +CleanUpModule() : void
    }
    
    class InputModule {
        +InitializeModule() : void
        +UpdateModule() : void
        +CleanUpModule() : void
    }
    
    class ModuleRegistry {
        -modules : map<string, IModule*>
        +Instance() : ModuleRegistry&
        +GetModule<T>() : T*
        +RegisterModule<T>(T*) : void
        +InitializeModules() : void
        +UpdateModules() : void
        +CleanUpModules() : void
    }
    
    IModule <|-- AModule 
    AModule <|-- WindowModule 
    AModule <|-- InputModule 
    ModuleRegistry "1" o-- "*" IModule : manages

```

Module Registry
