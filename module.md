# ECMAScript Module Spec reference

*Visual navigation of the module spec*


- [Abstract Module Records](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-abstract-module-records)
- [Cyclic Module Records](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#cyclic-module-record)
- [Source Text Module Records](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sourctextmodule-record)
- [Environment Records](https://tc39.es/ecma262/#sec-environment-records)
- [Declarative Environment Records](https://tc39.es/ecma262/#sec-declarative-environment-records)
- [Module Environment Records](https://tc39.es/ecma262/#sec-module-environment-records)

---


```mermaid
---
title: Module Record class hierarchy
---
classDiagram
  note for ModuleRecord "<a href=https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-abstract-module-records>spec link</a>"
    class ModuleRecord {
        <<abstract>>
        [[Realm]] : Realm Record
        [[Environment]] : Module Environment Record | EMPTY
        [[Namespace]] : Object | EMPTY
        [[HostDefined]] : anything
    }

  note for CyclicModuleRecord "<a href=https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#cyclic-module-record>spec link</a>"
    class CyclicModuleRecord {
        <<abstract>>
        [[Status]]
        [[EvaluationError]]
        [[DFSAncestorIndex]]
        [[RequestedModules]] : List~ModuleRequest Records~
        [[LoadedModules]] : List~LoadedModuleRequest Records~
        [[CycleRoot]]
        [[HasTLA]] : Boolean
        [[AsyncEvaluationOrder]]
        [[TopLevelCapability]]
        [[AsyncParentModules]]
        [[PendingAsyncDependencies]]
    }

  
    class SourceTextModuleRecord {
        [[ECMAScriptCode]] : Parse Node
        [[Context]] : Execution Context | EMPTY
        [[ImportMeta]] : Object | EMPTY
        [[ImportEntries]] : List~ImportEntry Records~
        [[LocalExportEntries]] : List~ExportEntry Records~
        [[IndirectExportEntries]] : List~ExportEntry Records~
        [[StarExportEntries]] : List~ExportEntry Records~
    }
    note for SourceTextModuleRecord "<a href=https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sourctextmodule-record>spec link</a> <br>where the magic happens:<a href=https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-source-text-module-record-initialize-environment>InitializeEnvironment()</a>"

    class SyntheticModuleRecord {
        [[ExportNames]] : List~String~
        [[EvaluationSteps]] : Abstract Closure
    }

  note for EnvironmentRecord "<a href=https://tc39.es/ecma262/#sec-environment-records>spec link</a>"
    class EnvironmentRecord {
        <<abstract>>
        [[OuterEnv]] : Environment Record | null
    }

  note for DeclarativeEnvironmentRecord "<a href=https://tc39.es/ecma262/#sec-declarative-environment-records>spec link</a>"
    class DeclarativeEnvironmentRecord {
    }

    class ObjectEnvironmentRecord {
        [[BindingObject]] : Object
        [[IsWithEnvironment]] : Boolean
    }

    class GlobalEnvironmentRecord {
        [[ObjectRecord]] : Object Environment Record
        [[GlobalThisValue]] : Object
        [[DeclarativeRecord]] : Declarative Environment Record
        [[OuterEnv]] = null
    }

    class FunctionEnvironmentRecord {
        [[ThisValue]]
        [[ThisBindingStatus]]
        [[FunctionObject]]
        [[NewTarget]]
    }

    note for ModuleEnvironmentRecord "<a href=https://tc39.es/ecma262/#sec-module-environment-records>spec link</a>"
    class ModuleEnvironmentRecord {
        [[OuterEnv]] : is a Global Environment Record 
    }

    class RealmRecord {
        [[AgentSignifier]]
        [[Intrinsics]]
        [[GlobalObject]] : Object
        [[GlobalEnv]] : Global Environment Record
        [[TemplateMap]]
        [[LoadedModules]]
        [[HostDefined]]
    }

    ModuleRecord <|-- CyclicModuleRecord
    ModuleRecord <|-- SyntheticModuleRecord
    CyclicModuleRecord <|-- SourceTextModuleRecord
    EnvironmentRecord <|-- DeclarativeEnvironmentRecord
    EnvironmentRecord <|-- ObjectEnvironmentRecord
    EnvironmentRecord <|-- GlobalEnvironmentRecord
    DeclarativeEnvironmentRecord <|-- FunctionEnvironmentRecord
    DeclarativeEnvironmentRecord <|-- ModuleEnvironmentRecord

    ModuleRecord --> RealmRecord : [[Realm]]
    ModuleRecord --> ModuleEnvironmentRecord : [[Environment]]
    RealmRecord --> GlobalEnvironmentRecord : [[GlobalEnv]]
    ModuleEnvironmentRecord --> GlobalEnvironmentRecord : [[OuterEnv]]
    GlobalEnvironmentRecord --> ObjectEnvironmentRecord : [[ObjectRecord]]
    GlobalEnvironmentRecord --> DeclarativeEnvironmentRecord : [[DeclarativeRecord]]
```


## Initialize Environment

[SourceTextModuleRecord#InitializeEnvironment()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-source-text-module-record-initialize-environment)