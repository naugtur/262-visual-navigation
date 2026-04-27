# ECMAScript Module Spec reference

*Visual navigation of the module spec*


- [Abstract Module Records](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-abstract-module-records)
- [Cyclic Module Records](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#cyclic-module-record)
- [Source Text Module Records](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sourctextmodule-record)
- [Environment Records](https://tc39.es/ecma262/#sec-environment-records)
- [Declarative Environment Records](https://tc39.es/ecma262/#sec-declarative-environment-records)
- [Module Environment Records](https://tc39.es/ecma262/#sec-module-environment-records)
- [Module Source Objects (Source Phase Imports)](https://tc39.es/proposal-source-phase-imports/#sec-module-source-objects)
- [%AbstractModuleSource% Constructor](https://tc39.es/proposal-source-phase-imports/#sec-abstract-module-source-constructor)
- [HostGetModuleSourceModuleRecord](https://tc39.es/proposal-source-phase-imports/#sec-hostgetmodulesourcemodulerecord)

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
        [[ModuleSource]] : module source object | EMPTY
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

    note for AbstractModuleSource "<a href=https://tc39.es/proposal-source-phase-imports/#sec-abstract-module-source-constructor>spec link</a>"
    class AbstractModuleSource:::sourceproposal {
        <<abstract>>
      
    }

    class HostDefinedModuleSource:::sourceproposal {
        <<host-defined>>
        e.g. WebAssembly.Module
    }

    note for ModuleRequestRecord "<a href=https://tc39.es/proposal-source-phase-imports/#sec-modulerequest-records>spec link</a>"
    class ModuleRequestRecord:::sourceproposal {
        [[Specifier]] : String
        [[Phase]] : source | evaluation
    }

    AbstractModuleSource <|-- HostDefinedModuleSource
    ModuleRecord --> AbstractModuleSource : [[ModuleSource]]
    CyclicModuleRecord --> ModuleRequestRecord : [[RequestedModules]]

    classDef sourceproposal fill:#9f9
```

## InitializeEnvironment and how we got there

[SourceTextModuleRecordnitializeEnvironment(#InitializeEnvironment()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-source-text-module-record-initialize-environment)

1. Host calls [ParseModule(sourceText, realm, hostDefined)](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-parsemodule) — parses the source text and returns a **Source Text Module Record** with `[[Status]]: NEW`, `[[Environment]]: EMPTY`
2. Host calls [module.LoadRequestedModules()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-LoadRequestedModules) — begins recursive loading of the dependency graph
   - Calls [InnerModuleLoading(state, module)](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-InnerModuleLoading) for each dependency
   - For each `[[RequestedModules]]` entry, calls [HostLoadImportedModule()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-HostLoadImportedModule) which triggers the host to load and parse dependencies (calling ParseModule for each)
   - Host completes loading via [FinishLoadingImportedModule()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-FinishLoadingImportedModule), which calls [ContinueModuleLoading()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-ContinueModuleLoading) to re-enter the graph traversal
   - When all dependencies are loaded, `[[Status]]` transitions from `NEW` → `UNLINKED`
3. Host calls [module.Link()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-modulelinking) — transitions `[[Status]]` from `UNLINKED` → `LINKING` → `LINKED`
   - Calls [InnerModuleLinking(module, stack, 0)](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-InnerModuleLinking) which does a depth-first traversal
   - For each dependency: recursively calls InnerModuleLinking
   - **Step 10** of InnerModuleLinking: calls **module.InitializeEnvironment()** ← this is where it happens
4. [SourceTextModuleRecord InitializeEnvironment()](https://tc39.es/ecma262/multipage/ecmascript-language-scripts-and-modules.html#sec-source-text-module-record-initialize-environment) is called
   - Validates all indirect exports via ResolveExport()
   - Creates a new **Module Environment Record** via [NewModuleEnvironment(realm.\[\[GlobalEnv\]\])](https://tc39.es/ecma262/multipage/executable-code-and-execution-contexts.html#sec-newmoduleenvironment) — this sets `[[OuterEnv]]` to the Global Environment Record
   - Sets `module.[[Environment]]` to the new env
   - Creates import bindings (indirect bindings via CreateImportBinding, or namespace bindings)
   - Creates the module's execution context and stores it in `module.[[Context]]`
   - Instantiates var and lexical declarations in the module environment