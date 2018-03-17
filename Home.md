<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')
  - [Dispose()](#M-DefaultEcs-Entity-Dispose 'DefaultEcs.Entity.Dispose')
  - [Equals(other)](#M-DefaultEcs-Entity-Equals-DefaultEcs-Entity- 'DefaultEcs.Entity.Equals(DefaultEcs.Entity)')
  - [Equals(obj)](#M-DefaultEcs-Entity-Equals-System-Object- 'DefaultEcs.Entity.Equals(System.Object)')
  - [Get\<T>()](#M-DefaultEcs-Entity-Get<T> 'DefaultEcs.Entity.Get<T>')
  - [GetHashCode()](#M-DefaultEcs-Entity-GetHashCode 'DefaultEcs.Entity.GetHashCode')
  - [Has\<T>()](#M-DefaultEcs-Entity-Has<T> 'DefaultEcs.Entity.Has<T>')
  - [Remove\<T>()](#M-DefaultEcs-Entity-Remove<T> 'DefaultEcs.Entity.Remove<T>')
  - [Set\<T>(component)](#M-DefaultEcs-Entity-Set<T>-T- 'DefaultEcs.Entity.Set<T>(T)')
  - [SetSameAs\<T>(reference)](#M-DefaultEcs-Entity-SetSameAs<T>-DefaultEcs-Entity@- 'DefaultEcs.Entity.SetSameAs<T>(DefaultEcs.Entity@)')
- [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')
  - [Count](#P-DefaultEcs-EntitySet-Count 'DefaultEcs.EntitySet.Count')
  - [Dispose()](#M-DefaultEcs-EntitySet-Dispose 'DefaultEcs.EntitySet.Dispose')
  - [GetEntities()](#M-DefaultEcs-EntitySet-GetEntities 'DefaultEcs.EntitySet.GetEntities')
- [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder')
  - [Build()](#M-DefaultEcs-EntitySetBuilder-Build 'DefaultEcs.EntitySetBuilder.Build')
  - [With\<T>()](#M-DefaultEcs-EntitySetBuilder-With<T> 'DefaultEcs.EntitySetBuilder.With<T>')
  - [Without\<T>()](#M-DefaultEcs-EntitySetBuilder-Without<T> 'DefaultEcs.EntitySetBuilder.Without<T>')
- [EntitySetExtension](#T-DefaultEcs-EntitySetExtension 'DefaultEcs.EntitySetExtension')
  - [CopyEntities(entitySet)](#M-DefaultEcs-EntitySetExtension-CopyEntities-DefaultEcs-EntitySet- 'DefaultEcs.EntitySetExtension.CopyEntities(DefaultEcs.EntitySet)')
  - [CopyEntitiesTo(entitySet,destination)](#M-DefaultEcs-EntitySetExtension-CopyEntitiesTo-DefaultEcs-EntitySet,System-Span<DefaultEcs-Entity>- 'DefaultEcs.EntitySetExtension.CopyEntitiesTo(DefaultEcs.EntitySet,System.Span{DefaultEcs.Entity})')
- [SubscribeAction\<T>](#T-DefaultEcs-SubscribeAction<T> 'DefaultEcs.SubscribeAction<T>')
- [World](#T-DefaultEcs-World 'DefaultEcs.World')
  - [#ctor(maxEntityCount)](#M-DefaultEcs-World-#ctor-System-Int32- 'DefaultEcs.World.#ctor(System.Int32)')
  - [MaxEntityCount](#P-DefaultEcs-World-MaxEntityCount 'DefaultEcs.World.MaxEntityCount')
  - [CreateEntity()](#M-DefaultEcs-World-CreateEntity 'DefaultEcs.World.CreateEntity')
  - [Dispose()](#M-DefaultEcs-World-Dispose 'DefaultEcs.World.Dispose')
  - [GetAllComponents\<T>()](#M-DefaultEcs-World-GetAllComponents<T> 'DefaultEcs.World.GetAllComponents<T>')
  - [GetEntities()](#M-DefaultEcs-World-GetEntities 'DefaultEcs.World.GetEntities')
  - [Publish\<T>(arg)](#M-DefaultEcs-World-Publish<T>-T- 'DefaultEcs.World.Publish<T>(T)')
  - [SetComponentTypeMaximumCount\<T>(maxComponentCount)](#M-DefaultEcs-World-SetComponentTypeMaximumCount<T>-System-Int32- 'DefaultEcs.World.SetComponentTypeMaximumCount<T>(System.Int32)')
  - [Subscribe\<T>(action)](#M-DefaultEcs-World-Subscribe<T>-DefaultEcs-SubscribeAction<T>- 'DefaultEcs.World.Subscribe<T>(DefaultEcs.SubscribeAction<T>)')

<a name='assembly'></a>
# DefaultEcs [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-DefaultEcs-Entity'></a>
## Entity [#](#T-DefaultEcs-Entity 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs

##### Summary

Represents an item in the [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). Only use [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') generated from the [CreateEntity](#M-DefaultEcs-World-CreateEntity 'DefaultEcs.World.CreateEntity') method.

<a name='M-DefaultEcs-Entity-Dispose'></a>
### Dispose() `method` [#](#M-DefaultEcs-Entity-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clean the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of all its components and a [EntityDisposedMessage](#T-DefaultEcs-Technical-Message-EntityDisposedMessage 'DefaultEcs.Technical.Message.EntityDisposedMessage') message is published. The current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') should not be used again after calling this method.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). |

<a name='M-DefaultEcs-Entity-Equals-DefaultEcs-Entity-'></a>
### Equals(other) `method` [#](#M-DefaultEcs-Entity-Equals-DefaultEcs-Entity- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether the current object is equal to another object of the same type.

##### Returns

true if the current object is equal to the other parameter; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [DefaultEcs.Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') | An object to compare with this object. |

<a name='M-DefaultEcs-Entity-Equals-System-Object-'></a>
### Equals(obj) `method` [#](#M-DefaultEcs-Entity-Equals-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether this instance and a specified object are equal.

##### Returns

true if obj and this instance are the same type and represent the same value; otherwise, false.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to compare with the current instance. |

<a name='M-DefaultEcs-Entity-Get<T>'></a>
### Get\<T>() `method` [#](#M-DefaultEcs-Entity-Get<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the component of type `T` on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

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
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') does not have a component of type `T`. |

<a name='M-DefaultEcs-Entity-GetHashCode'></a>
### GetHashCode() `method` [#](#M-DefaultEcs-Entity-GetHashCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns the hash code for this instance.

##### Returns

A 32-bit signed integer that is the hash code for this instance.

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-Entity-Has<T>'></a>
### Has\<T>() `method` [#](#M-DefaultEcs-Entity-Has<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Determines whether the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') has a component of type `T`.

##### Returns

true if the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') has a component of type `T`; otherwise, false.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). |

<a name='M-DefaultEcs-Entity-Remove<T>'></a>
### Remove\<T>() `method` [#](#M-DefaultEcs-Entity-Remove<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes the component of type `T` on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') had a component of type `T`, a [ComponentRemovedMessage\<T>](#T-DefaultEcs-Technical-Message-ComponentRemovedMessage<T> 'DefaultEcs.Technical.Message.ComponentRemovedMessage<T>') message is published.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Entity was not created from a [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). |

<a name='M-DefaultEcs-Entity-Set<T>-T-'></a>
### Set\<T>(component) `method` [#](#M-DefaultEcs-Entity-Set<T>-T- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sets the value of the component of type `T` on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') did not have a component of type `T`, a [ComponentAddedMessage\<T>](#T-DefaultEcs-Technical-Message-ComponentAddedMessage<T> 'DefaultEcs.Technical.Message.ComponentAddedMessage<T>') message is published.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| component | [\`\`0@](#T-T 'T') | The value of the component. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Max number of component of type `T` reached. |

<a name='M-DefaultEcs-Entity-SetSameAs<T>-DefaultEcs-Entity@-'></a>
### SetSameAs\<T>(reference) `method` [#](#M-DefaultEcs-Entity-SetSameAs<T>-DefaultEcs-Entity@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sets the value of the component of type `T` on the current Entity to the same instance of an other [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') did not have a component of type `T`, a [ComponentAddedMessage\<T>](#T-DefaultEcs-Technical-Message-ComponentAddedMessage<T> 'DefaultEcs.Technical.Message.ComponentAddedMessage<T>') message is published.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| reference | [DefaultEcs.Entity@](#T-DefaultEcs-Entity@ 'DefaultEcs.Entity@') | The other [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') used as reference. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Reference [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') comes from a different [WorldId](#F-DefaultEcs-Entity-WorldId 'DefaultEcs.Entity.WorldId'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Reference [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') does not have a component of type `T`. |

<a name='T-DefaultEcs-EntitySet'></a>
## EntitySet [#](#T-DefaultEcs-EntitySet 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs

##### Summary

Represents a sub-selection of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') instances from a [World](#T-DefaultEcs-World 'DefaultEcs.World').

<a name='P-DefaultEcs-EntitySet-Count'></a>
### Count `property` [#](#P-DefaultEcs-EntitySet-Count 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the numbers of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') in the current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

<a name='M-DefaultEcs-EntitySet-Dispose'></a>
### Dispose() `method` [#](#M-DefaultEcs-EntitySet-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Releases current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of its subscriptions, stopping it to get modifications on the [World](#T-DefaultEcs-World 'DefaultEcs.World')'s [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-EntitySet-GetEntities'></a>
### GetEntities() `method` [#](#M-DefaultEcs-EntitySet-GetEntities 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') contained in the current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Returns

A [ReadOnlySpan\<T>](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ReadOnlySpan<T> 'System.ReadOnlySpan<T>') of the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') contained in the current [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

<a name='T-DefaultEcs-EntitySetBuilder'></a>
## EntitySetBuilder [#](#T-DefaultEcs-EntitySetBuilder 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs

##### Summary

Represent an helper object to create an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') to retrieve specific subset of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

<a name='M-DefaultEcs-EntitySetBuilder-Build'></a>
### Build() `method` [#](#M-DefaultEcs-EntitySetBuilder-Build 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') with the specified rules.

##### Returns

The [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-EntitySetBuilder-With<T>'></a>
### With\<T>() `method` [#](#M-DefaultEcs-EntitySetBuilder-With<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Makes a rule to observe [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') with a component of type `T`.

##### Returns

The current [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='M-DefaultEcs-EntitySetBuilder-Without<T>'></a>
### Without\<T>() `method` [#](#M-DefaultEcs-EntitySetBuilder-Without<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Makes a rule to ignore [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') with a component of type `T`.

##### Returns

The current [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='T-DefaultEcs-EntitySetExtension'></a>
## EntitySetExtension [#](#T-DefaultEcs-EntitySetExtension 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs

##### Summary

Provides a set of static methods for getting data from an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

<a name='M-DefaultEcs-EntitySetExtension-CopyEntities-DefaultEcs-EntitySet-'></a>
### CopyEntities(entitySet) `method` [#](#M-DefaultEcs-EntitySetExtension-CopyEntities-DefaultEcs-EntitySet- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Copies [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array').

##### Returns

The [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array') with all the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entitySet | [DefaultEcs.EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') | The [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') from which to get [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). |

<a name='M-DefaultEcs-EntitySetExtension-CopyEntitiesTo-DefaultEcs-EntitySet,System-Span<DefaultEcs-Entity>-'></a>
### CopyEntitiesTo(entitySet,destination) `method` [#](#M-DefaultEcs-EntitySetExtension-CopyEntitiesTo-DefaultEcs-EntitySet,System-Span<DefaultEcs-Entity>- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Copies [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') to a destination [Span\<T>](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span<T> 'System.Span<T>'). Passed parameter destination should be created with the correct length.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| entitySet | [DefaultEcs.EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') | The [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') from which to get [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). |
| destination | [System.Span{DefaultEcs.Entity}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span 'System.Span{DefaultEcs.Entity}') | The [Span\<T>](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span<T> 'System.Span<T>') on which to copy [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). |

<a name='T-DefaultEcs-SubscribeAction<T>'></a>
## SubscribeAction\<T> [#](#T-DefaultEcs-SubscribeAction<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs

##### Summary

Encapsulates a method that has a single in parameter and does not return a value used for [Subscribe\<T>](#M-DefaultEcs-World-Subscribe<T>-DefaultEcs-SubscribeAction<T>- 'DefaultEcs.World.Subscribe<T>(DefaultEcs.SubscribeAction<T>)') method.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of message to subscribe to. |

<a name='T-DefaultEcs-World'></a>
## World [#](#T-DefaultEcs-World 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs

##### Summary

Represents a item use to create and manage [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') objects.

<a name='M-DefaultEcs-World-#ctor-System-Int32-'></a>
### #ctor(maxEntityCount) `constructor` [#](#M-DefaultEcs-World-#ctor-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initializes a new instance of the [World](#T-DefaultEcs-World 'DefaultEcs.World') class.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxEntityCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') that can exist in this [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

<a name='P-DefaultEcs-World-MaxEntityCount'></a>
### MaxEntityCount `property` [#](#P-DefaultEcs-World-MaxEntityCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the maximum number of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') this [World](#T-DefaultEcs-World 'DefaultEcs.World') can create.

<a name='M-DefaultEcs-World-CreateEntity'></a>
### CreateEntity() `method` [#](#M-DefaultEcs-World-CreateEntity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') struct.

##### Returns

The created [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Max number of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') reached. |

<a name='M-DefaultEcs-World-Dispose'></a>
### Dispose() `method` [#](#M-DefaultEcs-World-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Cleans up all the components of existing [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). The current [World](#T-DefaultEcs-World 'DefaultEcs.World'), all [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') and [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') created from this instance, should not be used again after calling this method.

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-World-GetAllComponents<T>'></a>
### GetAllComponents\<T>() `method` [#](#M-DefaultEcs-World-GetAllComponents<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets all the component of a given type `T`.

##### Returns

A [Span\<T>](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span<T> 'System.Span<T>') pointing directly to the component values to edit them.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

<a name='M-DefaultEcs-World-GetEntities'></a>
### GetEntities() `method` [#](#M-DefaultEcs-World-GetEntities 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets an [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder') to create a subset of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of the current [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Returns

An [EntitySetBuilder](#T-DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-World-Publish<T>-T-'></a>
### Publish\<T>(arg) `method` [#](#M-DefaultEcs-World-Publish<T>-T- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Publishes a `T` object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| arg | [\`\`0@](#T-T 'T') | The object to publish. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object to publish. |

<a name='M-DefaultEcs-World-SetComponentTypeMaximumCount<T>-System-Int32-'></a>
### SetComponentTypeMaximumCount\<T>(maxComponentCount) `method` [#](#M-DefaultEcs-World-SetComponentTypeMaximumCount<T>-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sets up the current [World](#T-DefaultEcs-World 'DefaultEcs.World') to handle component of type `T` with a different maximum count than [MaxEntityCount](#P-DefaultEcs-World-MaxEntityCount 'DefaultEcs.World.MaxEntityCount'). If the type of component is already handled by the current [World](#T-DefaultEcs-World 'DefaultEcs.World'), does nothing.

##### Returns

The current [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxComponentCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The maximum number of component of type `T` that can exist in this [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | `maxComponentCount` can not be negative. |

<a name='M-DefaultEcs-World-Subscribe<T>-DefaultEcs-SubscribeAction<T>-'></a>
### Subscribe\<T>(action) `method` [#](#M-DefaultEcs-World-Subscribe<T>-DefaultEcs-SubscribeAction<T>- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Subscribes an [SubscribeAction\<T>](#T-DefaultEcs-SubscribeAction<T> 'DefaultEcs.SubscribeAction<T>') to be called back when a `T` object is published.

##### Returns

An [IDisposable](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IDisposable 'System.IDisposable') object used to unsubscribe.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [DefaultEcs.SubscribeAction{\`\`0}](#T-DefaultEcs-SubscribeAction<T> 'DefaultEcs.SubscribeAction<T>') | The delegate to be called back. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object to be called back with. |
