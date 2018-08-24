<a name='assembly'></a>
# DefaultEcs

## Contents

- [AComponentSystem](#T-DefaultEcs-System-AComponentSystem 'DefaultEcs.System.AComponentSystem')
  - [#ctor(world,runner)](#M-DefaultEcs-System-AComponentSystem-#ctor-DefaultEcs-World,DefaultEcs-System-SystemRunner{}- 'DefaultEcs.System.AComponentSystem.#ctor(DefaultEcs.World,DefaultEcs.System.SystemRunner{})')
  - [#ctor(world)](#M-DefaultEcs-System-AComponentSystem-#ctor-DefaultEcs-World- 'DefaultEcs.System.AComponentSystem.#ctor(DefaultEcs.World)')
  - [Update(state,component)](#M-DefaultEcs-System-AComponentSystem-Update-,@- 'DefaultEcs.System.AComponentSystem.Update(,@)')
  - [Update(state,components)](#M-DefaultEcs-System-AComponentSystem-Update-,System-Span{}- 'DefaultEcs.System.AComponentSystem.Update(,System.Span{})')
- [ActionSystem](#T-DefaultEcs-System-ActionSystem 'DefaultEcs.System.ActionSystem')
  - [#ctor(action)](#M-DefaultEcs-System-ActionSystem-#ctor-System-Action{}- 'DefaultEcs.System.ActionSystem.#ctor(System.Action{})')
  - [Update(state)](#M-DefaultEcs-System-ActionSystem-Update-- 'DefaultEcs.System.ActionSystem.Update()')
- [AEntitySystem](#T-DefaultEcs-System-AEntitySystem 'DefaultEcs.System.AEntitySystem')
  - [#ctor(set,runner)](#M-DefaultEcs-System-AEntitySystem-#ctor-DefaultEcs-EntitySet,DefaultEcs-System-SystemRunner{}- 'DefaultEcs.System.AEntitySystem.#ctor(DefaultEcs.EntitySet,DefaultEcs.System.SystemRunner{})')
  - [#ctor(set)](#M-DefaultEcs-System-AEntitySystem-#ctor-DefaultEcs-EntitySet- 'DefaultEcs.System.AEntitySystem.#ctor(DefaultEcs.EntitySet)')
  - [Update(state,entity)](#M-DefaultEcs-System-AEntitySystem-Update-,DefaultEcs-Entity@- 'DefaultEcs.System.AEntitySystem.Update(,DefaultEcs.Entity@)')
  - [Update(state,entities)](#M-DefaultEcs-System-AEntitySystem-Update-,System-ReadOnlySpan{DefaultEcs-Entity}- 'DefaultEcs.System.AEntitySystem.Update(,System.ReadOnlySpan{DefaultEcs.Entity})')
- [ASystem](#T-DefaultEcs-System-ASystem 'DefaultEcs.System.ASystem')
  - [#ctor(runner)](#M-DefaultEcs-System-ASystem-#ctor-DefaultEcs-System-SystemRunner{}- 'DefaultEcs.System.ASystem.#ctor(DefaultEcs.System.SystemRunner{})')
  - [#ctor()](#M-DefaultEcs-System-ASystem-#ctor 'DefaultEcs.System.ASystem.#ctor')
  - [PostUpdate(state)](#M-DefaultEcs-System-ASystem-PostUpdate-- 'DefaultEcs.System.ASystem.PostUpdate()')
  - [PreUpdate(state)](#M-DefaultEcs-System-ASystem-PreUpdate-- 'DefaultEcs.System.ASystem.PreUpdate()')
  - [Update(state)](#M-DefaultEcs-System-ASystem-Update-- 'DefaultEcs.System.ASystem.Update()')
- [BinarySerializer](#T-DefaultEcs-Serialization-BinarySerializer 'DefaultEcs.Serialization.BinarySerializer')
  - [Deserialize(stream)](#M-DefaultEcs-Serialization-BinarySerializer-Deserialize-System-IO-Stream- 'DefaultEcs.Serialization.BinarySerializer.Deserialize(System.IO.Stream)')
  - [Serialize(stream,world)](#M-DefaultEcs-Serialization-BinarySerializer-Serialize-System-IO-Stream,DefaultEcs-World- 'DefaultEcs.Serialization.BinarySerializer.Serialize(System.IO.Stream,DefaultEcs.World)')
- [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')
  - [CopyTo(world)](#M-DefaultEcs-Entity-CopyTo-DefaultEcs-World- 'DefaultEcs.Entity.CopyTo(DefaultEcs.World)')
  - [Dispose()](#M-DefaultEcs-Entity-Dispose 'DefaultEcs.Entity.Dispose')
  - [Equals(other)](#M-DefaultEcs-Entity-Equals-DefaultEcs-Entity- 'DefaultEcs.Entity.Equals(DefaultEcs.Entity)')
  - [Equals(obj)](#M-DefaultEcs-Entity-Equals-System-Object- 'DefaultEcs.Entity.Equals(System.Object)')
  - [Get()](#M-DefaultEcs-Entity-Get 'DefaultEcs.Entity.Get')
  - [GetHashCode()](#M-DefaultEcs-Entity-GetHashCode 'DefaultEcs.Entity.GetHashCode')
  - [Has()](#M-DefaultEcs-Entity-Has 'DefaultEcs.Entity.Has')
  - [ReadAllComponents(reader)](#M-DefaultEcs-Entity-ReadAllComponents-DefaultEcs-Serialization-IComponentReader- 'DefaultEcs.Entity.ReadAllComponents(DefaultEcs.Serialization.IComponentReader)')
  - [Remove()](#M-DefaultEcs-Entity-Remove 'DefaultEcs.Entity.Remove')
  - [Set(component)](#M-DefaultEcs-Entity-Set-@- 'DefaultEcs.Entity.Set(@)')
  - [SetAsChildOf(parent)](#M-DefaultEcs-Entity-SetAsChildOf-DefaultEcs-Entity@- 'DefaultEcs.Entity.SetAsChildOf(DefaultEcs.Entity@)')
  - [SetAsParentOf(child)](#M-DefaultEcs-Entity-SetAsParentOf-DefaultEcs-Entity@- 'DefaultEcs.Entity.SetAsParentOf(DefaultEcs.Entity@)')
  - [SetSameAs(reference)](#M-DefaultEcs-Entity-SetSameAs-DefaultEcs-Entity@- 'DefaultEcs.Entity.SetSameAs(DefaultEcs.Entity@)')
- [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')
  - [Count](#P-DefaultEcs-EntitySet-Count 'DefaultEcs.EntitySet.Count')
  - [Dispose()](#M-DefaultEcs-EntitySet-Dispose 'DefaultEcs.EntitySet.Dispose')
  - [GetEntities()](#M-DefaultEcs-EntitySet-GetEntities 'DefaultEcs.EntitySet.GetEntities')
- [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder')
  - [Build()](#M-DefaultEcs-EntitySetBuilder-Build 'DefaultEcs.EntitySetBuilder.Build')
  - [With()](#M-DefaultEcs-EntitySetBuilder-With 'DefaultEcs.EntitySetBuilder.With')
  - [Without()](#M-DefaultEcs-EntitySetBuilder-Without 'DefaultEcs.EntitySetBuilder.Without')
- [IComponentReader](#T-DefaultEcs-Serialization-IComponentReader 'DefaultEcs.Serialization.IComponentReader')
  - [OnRead(component,componentOwner)](#M-DefaultEcs-Serialization-IComponentReader-OnRead-@,DefaultEcs-Entity@- 'DefaultEcs.Serialization.IComponentReader.OnRead(@,DefaultEcs.Entity@)')
- [IComponentTypeReader](#T-DefaultEcs-Serialization-IComponentTypeReader 'DefaultEcs.Serialization.IComponentTypeReader')
  - [OnRead(maxComponentCount)](#M-DefaultEcs-Serialization-IComponentTypeReader-OnRead-System-Int32- 'DefaultEcs.Serialization.IComponentTypeReader.OnRead(System.Int32)')
- [ISerializer](#T-DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer')
  - [Deserialize(stream)](#M-DefaultEcs-Serialization-ISerializer-Deserialize-System-IO-Stream- 'DefaultEcs.Serialization.ISerializer.Deserialize(System.IO.Stream)')
  - [Serialize(stream,world)](#M-DefaultEcs-Serialization-ISerializer-Serialize-System-IO-Stream,DefaultEcs-World- 'DefaultEcs.Serialization.ISerializer.Serialize(System.IO.Stream,DefaultEcs.World)')
- [ISystem](#T-DefaultEcs-System-ISystem 'DefaultEcs.System.ISystem')
  - [Update(state)](#M-DefaultEcs-System-ISystem-Update-- 'DefaultEcs.System.ISystem.Update()')
- [ParallelSystem](#T-DefaultEcs-System-ParallelSystem 'DefaultEcs.System.ParallelSystem')
  - [#ctor(mainSystem,runner,systems)](#M-DefaultEcs-System-ParallelSystem-#ctor-DefaultEcs-System-ISystem{},DefaultEcs-System-SystemRunner{},DefaultEcs-System-ISystem{}[]- 'DefaultEcs.System.ParallelSystem.#ctor(DefaultEcs.System.ISystem{},DefaultEcs.System.SystemRunner{},DefaultEcs.System.ISystem{}[])')
  - [#ctor(runner,systems)](#M-DefaultEcs-System-ParallelSystem-#ctor-DefaultEcs-System-SystemRunner{},DefaultEcs-System-ISystem{}[]- 'DefaultEcs.System.ParallelSystem.#ctor(DefaultEcs.System.SystemRunner{},DefaultEcs.System.ISystem{}[])')
  - [PreUpdate(state)](#M-DefaultEcs-System-ParallelSystem-PreUpdate-- 'DefaultEcs.System.ParallelSystem.PreUpdate()')
- [SequentialSystem](#T-DefaultEcs-System-SequentialSystem 'DefaultEcs.System.SequentialSystem')
  - [#ctor(systems)](#M-DefaultEcs-System-SequentialSystem-#ctor-DefaultEcs-System-ISystem{}[]- 'DefaultEcs.System.SequentialSystem.#ctor(DefaultEcs.System.ISystem{}[])')
  - [Update(state)](#M-DefaultEcs-System-SequentialSystem-Update-- 'DefaultEcs.System.SequentialSystem.Update()')
- [SubscribeAction](#T-DefaultEcs-SubscribeAction 'DefaultEcs.SubscribeAction')
- [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')
  - [#ctor(degreeOfParallelism)](#M-DefaultEcs-System-SystemRunner-#ctor-System-Int32- 'DefaultEcs.System.SystemRunner.#ctor(System.Int32)')
  - [Dispose()](#M-DefaultEcs-System-SystemRunner-Dispose 'DefaultEcs.System.SystemRunner.Dispose')
- [TextSerializer](#T-DefaultEcs-Serialization-TextSerializer 'DefaultEcs.Serialization.TextSerializer')
  - [Deserialize(stream)](#M-DefaultEcs-Serialization-TextSerializer-Deserialize-System-IO-Stream- 'DefaultEcs.Serialization.TextSerializer.Deserialize(System.IO.Stream)')
  - [Serialize(stream,world)](#M-DefaultEcs-Serialization-TextSerializer-Serialize-System-IO-Stream,DefaultEcs-World- 'DefaultEcs.Serialization.TextSerializer.Serialize(System.IO.Stream,DefaultEcs.World)')
- [World](#T-DefaultEcs-World 'DefaultEcs.World')
  - [#ctor(maxEntityCount)](#M-DefaultEcs-World-#ctor-System-Int32- 'DefaultEcs.World.#ctor(System.Int32)')
  - [MaxEntityCount](#P-DefaultEcs-World-MaxEntityCount 'DefaultEcs.World.MaxEntityCount')
  - [CreateEntity()](#M-DefaultEcs-World-CreateEntity 'DefaultEcs.World.CreateEntity')
  - [Dispose()](#M-DefaultEcs-World-Dispose 'DefaultEcs.World.Dispose')
  - [GetAllComponents()](#M-DefaultEcs-World-GetAllComponents 'DefaultEcs.World.GetAllComponents')
  - [GetAllEntities()](#M-DefaultEcs-World-GetAllEntities 'DefaultEcs.World.GetAllEntities')
  - [GetEntities()](#M-DefaultEcs-World-GetEntities 'DefaultEcs.World.GetEntities')
  - [Publish(arg)](#M-DefaultEcs-World-Publish-@- 'DefaultEcs.World.Publish(@)')
  - [ReadAllComponentTypes(reader)](#M-DefaultEcs-World-ReadAllComponentTypes-DefaultEcs-Serialization-IComponentTypeReader- 'DefaultEcs.World.ReadAllComponentTypes(DefaultEcs.Serialization.IComponentTypeReader)')
  - [SetMaximumComponentCount(maxComponentCount)](#M-DefaultEcs-World-SetMaximumComponentCount-System-Int32- 'DefaultEcs.World.SetMaximumComponentCount(System.Int32)')
  - [Subscribe(action)](#M-DefaultEcs-World-Subscribe-DefaultEcs-SubscribeAction{}- 'DefaultEcs.World.Subscribe(DefaultEcs.SubscribeAction{})')

<a name='T-DefaultEcs-System-AComponentSystem'></a>
## AComponentSystem `type`

##### Namespace

DefaultEcs.System

##### Summary

Represents a base class to process updates on a given [World](#T-DefaultEcs-World 'DefaultEcs.World')instance to all its components of type `TComponent`.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TState | The type of the object used as state to update the system. |
| TComponent | The type of component to update. |

<a name='M-DefaultEcs-System-AComponentSystem-#ctor-DefaultEcs-World,DefaultEcs-System-SystemRunner{}-'></a>
### #ctor(world,runner) `constructor`

##### Summary

Initialise a new instance of the [AComponentSystem](#T-DefaultEcs-System-AComponentSystem 'DefaultEcs.System.AComponentSystem')class with the given [World](#T-DefaultEcs-World 'DefaultEcs.World')and [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| world | [DefaultEcs.World](#T-DefaultEcs-World 'DefaultEcs.World') | The [World](#T-DefaultEcs-World 'DefaultEcs.World')on which to process the update. |
| runner | [DefaultEcs.System.SystemRunner{\}](#T-DefaultEcs-System-SystemRunner{} 'DefaultEcs.System.SystemRunner{}') | The [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')used to process the update in parallel if not null. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `world`is null. |

<a name='M-DefaultEcs-System-AComponentSystem-#ctor-DefaultEcs-World-'></a>
### #ctor(world) `constructor`

##### Summary

Initialise a new instance of the [AComponentSystem](#T-DefaultEcs-System-AComponentSystem 'DefaultEcs.System.AComponentSystem')class with the given [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| world | [DefaultEcs.World](#T-DefaultEcs-World 'DefaultEcs.World') | The [World](#T-DefaultEcs-World 'DefaultEcs.World')on which to process the update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `world`is null. |

<a name='M-DefaultEcs-System-AComponentSystem-Update-,@-'></a>
### Update(state,component) `method`

##### Summary

Update the given `TComponent`once.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |
| component | [@](#T-@ '@') | The `TComponent`to update. |

<a name='M-DefaultEcs-System-AComponentSystem-Update-,System-Span{}-'></a>
### Update(state,components) `method`

##### Summary

Update the given `TComponent`once.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |
| components | [System.Span{}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span 'System.Span{}') | The `TComponent`to update. |

<a name='T-DefaultEcs-System-ActionSystem'></a>
## ActionSystem `type`

##### Namespace

DefaultEcs.System

##### Summary

Represents a class to set up easily a custom action as a system update.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object used as state to update the system. |

<a name='M-DefaultEcs-System-ActionSystem-#ctor-System-Action{}-'></a>
### #ctor(action) `constructor`

##### Summary

Initialise a new instance of the [ActionSystem](#T-DefaultEcs-System-ActionSystem 'DefaultEcs.System.ActionSystem')class with the given [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Action{\}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{}') | The [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action')to call as update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `action`is null. |

<a name='M-DefaultEcs-System-ActionSystem-Update--'></a>
### Update(state) `method`

##### Summary

Updates the system once.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |

<a name='T-DefaultEcs-System-AEntitySystem'></a>
## AEntitySystem `type`

##### Namespace

DefaultEcs.System

##### Summary

Represents a base class to process updates on a given [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')instance.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object used as state to update the system. |

<a name='M-DefaultEcs-System-AEntitySystem-#ctor-DefaultEcs-EntitySet,DefaultEcs-System-SystemRunner{}-'></a>
### #ctor(set,runner) `constructor`

##### Summary

Initialise a new instance of the [AEntitySystem](#T-DefaultEcs-System-AEntitySystem 'DefaultEcs.System.AEntitySystem')class with the given [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')and [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| set | [DefaultEcs.EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') | The [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')on which to process the update. |
| runner | [DefaultEcs.System.SystemRunner{\}](#T-DefaultEcs-System-SystemRunner{} 'DefaultEcs.System.SystemRunner{}') | The [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')used to process the update in parallel if not null. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `set`is null. |

<a name='M-DefaultEcs-System-AEntitySystem-#ctor-DefaultEcs-EntitySet-'></a>
### #ctor(set) `constructor`

##### Summary

Initialise a new instance of the [AEntitySystem](#T-DefaultEcs-System-AEntitySystem 'DefaultEcs.System.AEntitySystem')class with the given [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| set | [DefaultEcs.EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') | The [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')on which to process the update. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `set`is null. |

<a name='M-DefaultEcs-System-AEntitySystem-Update-,DefaultEcs-Entity@-'></a>
### Update(state,entity) `method`

##### Summary

Update the given [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')instance once.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |
| entity | [DefaultEcs.Entity@](#T-DefaultEcs-Entity@ 'DefaultEcs.Entity@') | The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')instance to update. |

<a name='M-DefaultEcs-System-AEntitySystem-Update-,System-ReadOnlySpan{DefaultEcs-Entity}-'></a>
### Update(state,entities) `method`

##### Summary

Update the given [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')instances once.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |
| entities | [System.ReadOnlySpan{DefaultEcs.Entity}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ReadOnlySpan 'System.ReadOnlySpan{DefaultEcs.Entity}') | The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')instances to update. |

<a name='T-DefaultEcs-System-ASystem'></a>
## ASystem `type`

##### Namespace

DefaultEcs.System

##### Summary

Represents a base class to process updates, supporting a [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner'). Do not inherit from this class directly.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object used as state to update the system. |

<a name='M-DefaultEcs-System-ASystem-#ctor-DefaultEcs-System-SystemRunner{}-'></a>
### #ctor(runner) `constructor`

##### Summary

Initialise a new instance of the [ASystem](#T-DefaultEcs-System-ASystem 'DefaultEcs.System.ASystem')class with the given [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| runner | [DefaultEcs.System.SystemRunner{\}](#T-DefaultEcs-System-SystemRunner{} 'DefaultEcs.System.SystemRunner{}') | The [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')used to process the update in parallel if not null. |

<a name='M-DefaultEcs-System-ASystem-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initialise a new instance of the [ASystem](#T-DefaultEcs-System-ASystem 'DefaultEcs.System.ASystem')class.

##### Parameters

This constructor has no parameters.

<a name='M-DefaultEcs-System-ASystem-PostUpdate--'></a>
### PostUpdate(state) `method`

##### Summary

Performs a post-update treatment.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |

<a name='M-DefaultEcs-System-ASystem-PreUpdate--'></a>
### PreUpdate(state) `method`

##### Summary

Performs a pre-update treatment.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |

<a name='M-DefaultEcs-System-ASystem-Update--'></a>
### Update(state) `method`

##### Summary

Updates the system once.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |

<a name='T-DefaultEcs-Serialization-BinarySerializer'></a>
## BinarySerializer `type`

##### Namespace

DefaultEcs.Serialization

##### Summary

Provides a basic implementation of the [ISerializer](#T-DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer')interface using a binary format.

<a name='M-DefaultEcs-Serialization-BinarySerializer-Deserialize-System-IO-Stream-'></a>
### Deserialize(stream) `method`

##### Summary

Deserializes a [World](#T-DefaultEcs-World 'DefaultEcs.World')instance from the given [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream').

##### Returns

The [World](#T-DefaultEcs-World 'DefaultEcs.World')instance loaded.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream')from which the data will be loaded. |

<a name='M-DefaultEcs-Serialization-BinarySerializer-Serialize-System-IO-Stream,DefaultEcs-World-'></a>
### Serialize(stream,world) `method`

##### Summary

Serializes the given [World](#T-DefaultEcs-World 'DefaultEcs.World')into the provided [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream')in which the data will be saved. |
| world | [DefaultEcs.World](#T-DefaultEcs-World 'DefaultEcs.World') | The [World](#T-DefaultEcs-World 'DefaultEcs.World')instance to save. |

<a name='T-DefaultEcs-Entity'></a>
## Entity `type`

##### Namespace

DefaultEcs

##### Summary

Represents an item in the [World](#T-DefaultEcs-World 'DefaultEcs.World').
Only use [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')generated from the [CreateEntity](#M-DefaultEcs-World-CreateEntity 'DefaultEcs.World.CreateEntity')method.

<a name='M-DefaultEcs-Entity-CopyTo-DefaultEcs-World-'></a>
### CopyTo(world) `method`

##### Summary

Creates a copy of current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')with all of its components in the given [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Returns

The created [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')in the given [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| world | [DefaultEcs.World](#T-DefaultEcs-World 'DefaultEcs.World') | The [World](#T-DefaultEcs-World 'DefaultEcs.World')instance to which copy current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')and its components. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

<a name='M-DefaultEcs-Entity-Dispose'></a>
### Dispose() `method`

##### Summary

Clean the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')of all its components and a [EntityDisposedMessage](#T-DefaultEcs-Technical-Message-EntityDisposedMessage 'DefaultEcs.Technical.Message.EntityDisposedMessage')message is published.
The current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')should not be used again after calling this method.

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-Entity-Equals-DefaultEcs-Entity-'></a>
### Equals(other) `method`

##### Summary

Indicates whether the current object is equal to another object of the same type.

##### Returns

true if the current object is equal to the other parameter; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [DefaultEcs.Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') | An object to compare with this object. |

<a name='M-DefaultEcs-Entity-Equals-System-Object-'></a>
### Equals(obj) `method`

##### Summary

Indicates whether this instance and a specified object are equal.

##### Returns

true if obj and this instance are the same type and represent the same value;
otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to compare with the current instance. |

<a name='M-DefaultEcs-Entity-Get'></a>
### Get() `method`

##### Summary

Gets the component of type `T`on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

##### Returns

A reference to the component.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World')or does not have a component of type `T`. |

<a name='M-DefaultEcs-Entity-GetHashCode'></a>
### GetHashCode() `method`

##### Summary

Returns the hash code for this instance.

##### Returns

A 32-bit signed integer that is the hash code for this instance.

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-Entity-Has'></a>
### Has() `method`

##### Summary

Returns whether the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')has a component of type `T`.

##### Returns

true if the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')has a component of type `T`; otherwise, false.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

<a name='M-DefaultEcs-Entity-ReadAllComponents-DefaultEcs-Serialization-IComponentReader-'></a>
### ReadAllComponents(reader) `method`

##### Summary

Calls on `reader`with all the component of the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').
This method is primiraly used for serialization purpose and should not be called in game logic.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [DefaultEcs.Serialization.IComponentReader](#T-DefaultEcs-Serialization-IComponentReader 'DefaultEcs.Serialization.IComponentReader') | The [IComponentReader](#T-DefaultEcs-Serialization-IComponentReader 'DefaultEcs.Serialization.IComponentReader')instance to be used as callback with the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')components. |

<a name='M-DefaultEcs-Entity-Remove'></a>
### Remove() `method`

##### Summary

Removes the component of type `T`on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').
If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')had a component of type `T`, a [ComponentRemovedMessage](#T-DefaultEcs-Technical-Message-ComponentRemovedMessage 'DefaultEcs.Technical.Message.ComponentRemovedMessage')message is published.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

<a name='M-DefaultEcs-Entity-Set-@-'></a>
### Set(component) `method`

##### Summary

Sets the value of the component of type `T`on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').
If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')did not have a component of type `T`, a [ComponentAddedMessage](#T-DefaultEcs-Technical-Message-ComponentAddedMessage 'DefaultEcs.Technical.Message.ComponentAddedMessage')message is published.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| component | [\`\@](#T-@ '@') | The value of the component. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Max number of component of type `T`reached. |

<a name='M-DefaultEcs-Entity-SetAsChildOf-DefaultEcs-Entity@-'></a>
### SetAsChildOf(parent) `method`

##### Summary

Makes it so when given [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')is disposed, current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')will also be disposed.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| parent | [DefaultEcs.Entity@](#T-DefaultEcs-Entity@ 'DefaultEcs.Entity@') | The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')which acts as parent. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Child and parent [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')come from a different [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

<a name='M-DefaultEcs-Entity-SetAsParentOf-DefaultEcs-Entity@-'></a>
### SetAsParentOf(child) `method`

##### Summary

Makes it so when current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')is disposed, given [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')will also be disposed.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| child | [DefaultEcs.Entity@](#T-DefaultEcs-Entity@ 'DefaultEcs.Entity@') | The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')which acts as child. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Child and parent [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')come from a different [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

<a name='M-DefaultEcs-Entity-SetSameAs-DefaultEcs-Entity@-'></a>
### SetSameAs(reference) `method`

##### Summary

Sets the value of the component of type `T`on the current Entity to the same instance of an other [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').
If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')did not have a component of type `T`, a [ComponentAddedMessage](#T-DefaultEcs-Technical-Message-ComponentAddedMessage 'DefaultEcs.Technical.Message.ComponentAddedMessage')message is published.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reference | [DefaultEcs.Entity@](#T-DefaultEcs-Entity@ 'DefaultEcs.Entity@') | The other [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')used as reference. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Reference [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')comes from a different [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Reference [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')does not have a component of type `T`. |

<a name='T-DefaultEcs-EntitySet'></a>
## EntitySet `type`

##### Namespace

DefaultEcs

##### Summary

Represents a sub-selection of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')instances from a [World](#T-DefaultEcs-World 'DefaultEcs.World').

<a name='P-DefaultEcs-EntitySet-Count'></a>
### Count `property`

##### Summary

Gets the numbers of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')in the current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

<a name='M-DefaultEcs-EntitySet-Dispose'></a>
### Dispose() `method`

##### Summary

Releases current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')of its subscriptions, stopping it to get modifications on the [World](#T-DefaultEcs-World 'DefaultEcs.World')'s [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-EntitySet-GetEntities'></a>
### GetEntities() `method`

##### Summary

Gets the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')contained in the current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Returns

A [ReadOnlySpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ReadOnlySpan 'System.ReadOnlySpan')of the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')contained in the current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

<a name='T-DefaultEcs-EntitySetBuilder'></a>
## EntitySetBuilder `type`

##### Namespace

DefaultEcs

##### Summary

Represent an helper object to create an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')to retrieve specific subset of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

<a name='M-DefaultEcs-EntitySetBuilder-Build'></a>
### Build() `method`

##### Summary

Returns an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')with the specified rules.

##### Returns

The [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-EntitySetBuilder-With'></a>
### With() `method`

##### Summary

Makes a rule to observe [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')with a component of type `T`.

##### Returns

The current [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='M-DefaultEcs-EntitySetBuilder-Without'></a>
### Without() `method`

##### Summary

Makes a rule to ignore [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')with a component of type `T`.

##### Returns

The current [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='T-DefaultEcs-Serialization-IComponentReader'></a>
## IComponentReader `type`

##### Namespace

DefaultEcs.Serialization

##### Summary

Exposes a method to be called back when getting an [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')components, primarly used for serialization purpose.

<a name='M-DefaultEcs-Serialization-IComponentReader-OnRead-@,DefaultEcs-Entity@-'></a>
### OnRead(component,componentOwner) `method`

##### Summary

Processes the component of type `T`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| component | [\`\@](#T-@ '@') | The component. |
| componentOwner | [DefaultEcs.Entity@](#T-DefaultEcs-Entity@ 'DefaultEcs.Entity@') | The owner of the component instance, in case it is used by multiple [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='T-DefaultEcs-Serialization-IComponentTypeReader'></a>
## IComponentTypeReader `type`

##### Namespace

DefaultEcs.Serialization

##### Summary

Exposes a method to be called back when getting the maximum number of component of a [World](#T-DefaultEcs-World 'DefaultEcs.World'), primarly used for serialization purpose.

<a name='M-DefaultEcs-Serialization-IComponentTypeReader-OnRead-System-Int32-'></a>
### OnRead(maxComponentCount) `method`

##### Summary

Processes the maximum number of component of type `T`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxComponentCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of component of type `T`. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='T-DefaultEcs-Serialization-ISerializer'></a>
## ISerializer `type`

##### Namespace

DefaultEcs.Serialization

##### Summary

Provides a set of methods to save and load DefaultEcs objects.

<a name='M-DefaultEcs-Serialization-ISerializer-Deserialize-System-IO-Stream-'></a>
### Deserialize(stream) `method`

##### Summary

Deserializes a [World](#T-DefaultEcs-World 'DefaultEcs.World')instance from the given [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream').

##### Returns

The [World](#T-DefaultEcs-World 'DefaultEcs.World')instance loaded.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream')from which the data will be loaded. |

<a name='M-DefaultEcs-Serialization-ISerializer-Serialize-System-IO-Stream,DefaultEcs-World-'></a>
### Serialize(stream,world) `method`

##### Summary

Serializes the given [World](#T-DefaultEcs-World 'DefaultEcs.World')into the provided [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream')in which the data will be saved. |
| world | [DefaultEcs.World](#T-DefaultEcs-World 'DefaultEcs.World') | The [World](#T-DefaultEcs-World 'DefaultEcs.World')instance to save. |

<a name='T-DefaultEcs-System-ISystem'></a>
## ISystem `type`

##### Namespace

DefaultEcs.System

##### Summary

Exposes a method to update a system.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object used as state to update the system. |

<a name='M-DefaultEcs-System-ISystem-Update--'></a>
### Update(state) `method`

##### Summary

Updates the system once.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |

<a name='T-DefaultEcs-System-ParallelSystem'></a>
## ParallelSystem `type`

##### Namespace

DefaultEcs.System

##### Summary

Represents a collection of [ISystem](#T-DefaultEcs-System-ISystem 'DefaultEcs.System.ISystem')to update in parallel.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object used as state to update the systems. |

<a name='M-DefaultEcs-System-ParallelSystem-#ctor-DefaultEcs-System-ISystem{},DefaultEcs-System-SystemRunner{},DefaultEcs-System-ISystem{}[]-'></a>
### #ctor(mainSystem,runner,systems) `constructor`

##### Summary

Initialises a new instance of the [ParallelSystem](#T-DefaultEcs-System-ParallelSystem 'DefaultEcs.System.ParallelSystem')class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mainSystem | [DefaultEcs.System.ISystem{\}](#T-DefaultEcs-System-ISystem{} 'DefaultEcs.System.ISystem{}') | The [ISystem](#T-DefaultEcs-System-ISystem 'DefaultEcs.System.ISystem')instance to be updated on the calling thread. |
| runner | [DefaultEcs.System.SystemRunner{\}](#T-DefaultEcs-System-SystemRunner{} 'DefaultEcs.System.SystemRunner{}') | The [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')used to process the update in parallel if not null. |
| systems | [DefaultEcs.System.ISystem{\}[]](#T-DefaultEcs-System-ISystem{}[] 'DefaultEcs.System.ISystem{}[]') | The [ISystem](#T-DefaultEcs-System-ISystem 'DefaultEcs.System.ISystem')instances. |

<a name='M-DefaultEcs-System-ParallelSystem-#ctor-DefaultEcs-System-SystemRunner{},DefaultEcs-System-ISystem{}[]-'></a>
### #ctor(runner,systems) `constructor`

##### Summary

Initialises a new instance of the [ParallelSystem](#T-DefaultEcs-System-ParallelSystem 'DefaultEcs.System.ParallelSystem')class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| runner | [DefaultEcs.System.SystemRunner{\}](#T-DefaultEcs-System-SystemRunner{} 'DefaultEcs.System.SystemRunner{}') | The [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')used to process the update in parallel if not null. |
| systems | [DefaultEcs.System.ISystem{\}[]](#T-DefaultEcs-System-ISystem{}[] 'DefaultEcs.System.ISystem{}[]') | The [ISystem](#T-DefaultEcs-System-ISystem 'DefaultEcs.System.ISystem')instances. |

<a name='M-DefaultEcs-System-ParallelSystem-PreUpdate--'></a>
### PreUpdate(state) `method`

##### Summary

Performs a pre-update treatment.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |

<a name='T-DefaultEcs-System-SequentialSystem'></a>
## SequentialSystem `type`

##### Namespace

DefaultEcs.System

##### Summary

Represents a collection of [ISystem](#T-DefaultEcs-System-ISystem 'DefaultEcs.System.ISystem')to update sequentially.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object used as state to update the systems. |

<a name='M-DefaultEcs-System-SequentialSystem-#ctor-DefaultEcs-System-ISystem{}[]-'></a>
### #ctor(systems) `constructor`

##### Summary

Initialises a new instance of the [SequentialSystem](#T-DefaultEcs-System-SequentialSystem 'DefaultEcs.System.SequentialSystem')class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| systems | [DefaultEcs.System.ISystem{\}[]](#T-DefaultEcs-System-ISystem{}[] 'DefaultEcs.System.ISystem{}[]') | The [ISystem](#T-DefaultEcs-System-ISystem 'DefaultEcs.System.ISystem')instances. |

<a name='M-DefaultEcs-System-SequentialSystem-Update--'></a>
### Update(state) `method`

##### Summary

Updates all the systems once sequentially.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [\](#T- '') | The state to use. |

<a name='T-DefaultEcs-SubscribeAction'></a>
## SubscribeAction `type`

##### Namespace

DefaultEcs

##### Summary

Encapsulates a method that has a single in parameter and does not return a value used for [Subscribe](#M-DefaultEcs-World-Subscribe-DefaultEcs-SubscribeAction{}- 'DefaultEcs.World.Subscribe(DefaultEcs.SubscribeAction{})')method.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of message to subscribe to. |

<a name='T-DefaultEcs-System-SystemRunner'></a>
## SystemRunner `type`

##### Namespace

DefaultEcs.System

##### Summary

Represents an helper object used to update a system in parallel.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object used as state to update the system. |

<a name='M-DefaultEcs-System-SystemRunner-#ctor-System-Int32-'></a>
### #ctor(degreeOfParallelism) `constructor`

##### Summary

Initialises a new instance of the [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| degreeOfParallelism | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of [Task](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task 'System.Threading.Tasks.Task')instances used to update a system in parallel. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | `degreeOfParallelism`cannot be inferior to one. |

<a name='M-DefaultEcs-System-SystemRunner-Dispose'></a>
### Dispose() `method`

##### Summary

Releases all the resources used by the current [SystemRunner](#T-DefaultEcs-System-SystemRunner 'DefaultEcs.System.SystemRunner')instance.

##### Parameters

This method has no parameters.

<a name='T-DefaultEcs-Serialization-TextSerializer'></a>
## TextSerializer `type`

##### Namespace

DefaultEcs.Serialization

##### Summary

Provides a basic implementation of the [ISerializer](#T-DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer')interface using a text readable format.

<a name='M-DefaultEcs-Serialization-TextSerializer-Deserialize-System-IO-Stream-'></a>
### Deserialize(stream) `method`

##### Summary

Deserializes a [World](#T-DefaultEcs-World 'DefaultEcs.World')instance from the given [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream').

##### Returns

The [World](#T-DefaultEcs-World 'DefaultEcs.World')instance loaded.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream')from which the data will be loaded. |

<a name='M-DefaultEcs-Serialization-TextSerializer-Serialize-System-IO-Stream,DefaultEcs-World-'></a>
### Serialize(stream,world) `method`

##### Summary

Serializes the given [World](#T-DefaultEcs-World 'DefaultEcs.World')into the provided [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | The [Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream')in which the data will be saved. |
| world | [DefaultEcs.World](#T-DefaultEcs-World 'DefaultEcs.World') | The [World](#T-DefaultEcs-World 'DefaultEcs.World')instance to save. |

<a name='T-DefaultEcs-World'></a>
## World `type`

##### Namespace

DefaultEcs

##### Summary

Represents a item use to create and manage [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')objects.

<a name='M-DefaultEcs-World-#ctor-System-Int32-'></a>
### #ctor(maxEntityCount) `constructor`

##### Summary

Initializes a new instance of the [World](#T-DefaultEcs-World 'DefaultEcs.World')class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxEntityCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')that can exist in this [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | `maxEntityCount`cannot be negative. |

<a name='P-DefaultEcs-World-MaxEntityCount'></a>
### MaxEntityCount `property`

##### Summary

Gets the maximum number of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')this [World](#T-DefaultEcs-World 'DefaultEcs.World')can create.

<a name='M-DefaultEcs-World-CreateEntity'></a>
### CreateEntity() `method`

##### Summary

Creates a new instance of the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')struct.

##### Returns

The created [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Max number of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')reached. |

<a name='M-DefaultEcs-World-Dispose'></a>
### Dispose() `method`

##### Summary

Cleans up all the components of existing [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').
The current [World](#T-DefaultEcs-World 'DefaultEcs.World'), all [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')and [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')created from this instance, should not be used again after calling this method.

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-World-GetAllComponents'></a>
### GetAllComponents() `method`

##### Summary

Gets all the component of a given type `T`.

##### Returns

A [Span](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span 'System.Span')pointing directly to the component values to edit them.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='M-DefaultEcs-World-GetAllEntities'></a>
### GetAllEntities() `method`

##### Summary

Get all the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')of the current [World](#T-DefaultEcs-World 'DefaultEcs.World').
This method is primiraly used for serialization purpose and should not be called in game logic.

##### Returns

All the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')of the current [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-World-GetEntities'></a>
### GetEntities() `method`

##### Summary

Gets an [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder')to create a subset of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')of the current [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Returns

An [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-World-Publish-@-'></a>
### Publish(arg) `method`

##### Summary

Publishes a `T`object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| arg | [\`\@](#T-@ '@') | The object to publish. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object to publish. |

<a name='M-DefaultEcs-World-ReadAllComponentTypes-DefaultEcs-Serialization-IComponentTypeReader-'></a>
### ReadAllComponentTypes(reader) `method`

##### Summary

Calls on `reader`with all the maximum number of component of the current [World](#T-DefaultEcs-World 'DefaultEcs.World').
This method is primiraly used for serialization purpose and should not be called in game logic.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reader | [DefaultEcs.Serialization.IComponentTypeReader](#T-DefaultEcs-Serialization-IComponentTypeReader 'DefaultEcs.Serialization.IComponentTypeReader') | The [IComponentTypeReader](#T-DefaultEcs-Serialization-IComponentTypeReader 'DefaultEcs.Serialization.IComponentTypeReader')instance to be used as callback with the current [World](#T-DefaultEcs-World 'DefaultEcs.World')maximum number of component. |

<a name='M-DefaultEcs-World-SetMaximumComponentCount-System-Int32-'></a>
### SetMaximumComponentCount(maxComponentCount) `method`

##### Summary

Sets up the current [World](#T-DefaultEcs-World 'DefaultEcs.World')to handle component of type `T`with a different maximum count than [MaxEntityCount](#P-DefaultEcs-World-MaxEntityCount 'DefaultEcs.World.MaxEntityCount').
If the type of component is already handled by the current [World](#T-DefaultEcs-World 'DefaultEcs.World'), does nothing.

##### Returns

The current [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxComponentCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of component of type `T`that can exist in this [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | `maxComponentCount`cannot be negative. |

<a name='M-DefaultEcs-World-Subscribe-DefaultEcs-SubscribeAction{}-'></a>
### Subscribe(action) `method`

##### Summary

Subscribes an [SubscribeAction](#T-DefaultEcs-SubscribeAction 'DefaultEcs.SubscribeAction')to be called back when a `T`object is published.

##### Returns

An [IDisposable](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IDisposable 'System.IDisposable')object used to unsubscribe.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [DefaultEcs.SubscribeAction{\`\}](#T-DefaultEcs-SubscribeAction{} 'DefaultEcs.SubscribeAction{}') | The delegate to be called back. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object to be called back with. |
