<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [ComponentAddedMessage\<T>](#T-DefaultEcs-Message-ComponentAddedMessage<T> 'DefaultEcs.Message.ComponentAddedMessage<T>')
  - [Entity](#F-DefaultEcs-Message-ComponentAddedMessage<T>-Entity 'DefaultEcs.Message.ComponentAddedMessage<T>.Entity')
- [ComponentRemovedMessage\<T>](#T-DefaultEcs-Message-ComponentRemovedMessage<T> 'DefaultEcs.Message.ComponentRemovedMessage<T>')
  - [Entity](#F-DefaultEcs-Message-ComponentRemovedMessage<T>-Entity 'DefaultEcs.Message.ComponentRemovedMessage<T>.Entity')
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
- [EntityCreatedMessage](#T-DefaultEcs-Message-EntityCreatedMessage 'DefaultEcs.Message.EntityCreatedMessage')
  - [Entity](#F-DefaultEcs-Message-EntityCreatedMessage-Entity 'DefaultEcs.Message.EntityCreatedMessage.Entity')
- [EntityDisposedMessage](#T-DefaultEcs-Message-EntityDisposedMessage 'DefaultEcs.Message.EntityDisposedMessage')
  - [Entity](#F-DefaultEcs-Message-EntityDisposedMessage-Entity 'DefaultEcs.Message.EntityDisposedMessage.Entity')
- [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet')
  - [Count](#P-DefaultEcs-EntitySet-Count 'DefaultEcs.EntitySet.Count')
  - [Dispose()](#M-DefaultEcs-EntitySet-Dispose 'DefaultEcs.EntitySet.Dispose')
  - [GetEntities()](#M-DefaultEcs-EntitySet-GetEntities 'DefaultEcs.EntitySet.GetEntities')
- [EntitySetExtension](#T-DefaultEcs-EntitySetExtension 'DefaultEcs.EntitySetExtension')
  - [CopyEntities(entitySet)](#M-DefaultEcs-EntitySetExtension-CopyEntities-DefaultEcs-EntitySet- 'DefaultEcs.EntitySetExtension.CopyEntities(DefaultEcs.EntitySet)')
  - [CopyEntitiesTo(entitySet,destination)](#M-DefaultEcs-EntitySetExtension-CopyEntitiesTo-DefaultEcs-EntitySet,System-Span<DefaultEcs-Entity>- 'DefaultEcs.EntitySetExtension.CopyEntitiesTo(DefaultEcs.EntitySet,System.Span<DefaultEcs.Entity>)')
- [SubscribeAction\<T>](#T-DefaultEcs-SubscribeAction<T> 'DefaultEcs.SubscribeAction<T>')
- [World](#T-DefaultEcs-World 'DefaultEcs.World')
  - [#ctor(maxEntityCount)](#M-DefaultEcs-World-#ctor-System-Int32- 'DefaultEcs.World.#ctor(System.Int32)')
  - [MaxEntityCount](#F-DefaultEcs-World-MaxEntityCount 'DefaultEcs.World.MaxEntityCount')
  - [AddComponentType\<T>(maxComponentCount)](#M-DefaultEcs-World-AddComponentType<T>-System-Int32- 'DefaultEcs.World.AddComponentType<T>(System.Int32)')
  - [CreateEntity()](#M-DefaultEcs-World-CreateEntity 'DefaultEcs.World.CreateEntity')
  - [Dispose()](#M-DefaultEcs-World-Dispose 'DefaultEcs.World.Dispose')
  - [GetAllComponents\<T>()](#M-DefaultEcs-World-GetAllComponents<T> 'DefaultEcs.World.GetAllComponents<T>')
  - [GetAllEntity()](#M-DefaultEcs-World-GetAllEntity 'DefaultEcs.World.GetAllEntity')
  - [GetEntityWith\<T>()](#M-DefaultEcs-World-GetEntityWith<T> 'DefaultEcs.World.GetEntityWith<T>')
  - [GetEntityWith\<T1, T2>()](#M-DefaultEcs-World-GetEntityWith<T2> 'DefaultEcs.World.GetEntityWith<T1, T2>')
  - [GetEntityWith\<T1, T2, T3>()](#M-DefaultEcs-World-GetEntityWith<T3> 'DefaultEcs.World.GetEntityWith<T1, T2, T3>')
  - [GetEntityWith\<T1, T2, T3, T4>()](#M-DefaultEcs-World-GetEntityWith<T4> 'DefaultEcs.World.GetEntityWith<T1, T2, T3, T4>')
  - [Publish\<T>(arg)](#M-DefaultEcs-World-Publish<T>-T- 'DefaultEcs.World.Publish<T>(T)')
  - [Subscribe\<T>(action)](#M-DefaultEcs-World-Subscribe<T>-DefaultEcs-SubscribeAction<T>- 'DefaultEcs.World.Subscribe<T>(DefaultEcs.SubscribeAction<T>)')

<a name='assembly'></a>
# DefaultEcs [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-DefaultEcs-Message-ComponentAddedMessage<T>'></a>
## ComponentAddedMessage\<T> [#](#T-DefaultEcs-Message-ComponentAddedMessage<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs.Message

##### Summary

Message sent when the component of type `T` is setted on an [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') for the first time.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

<a name='F-DefaultEcs-Message-ComponentAddedMessage<T>-Entity'></a>
### Entity `constants` [#](#F-DefaultEcs-Message-ComponentAddedMessage<T>-Entity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') on which the component was setted.

<a name='T-DefaultEcs-Message-ComponentRemovedMessage<T>'></a>
## ComponentRemovedMessage\<T> [#](#T-DefaultEcs-Message-ComponentRemovedMessage<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs.Message

##### Summary

Message sent when the component of type `T` is removed from an [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity').

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

<a name='F-DefaultEcs-Message-ComponentRemovedMessage<T>-Entity'></a>
### Entity `constants` [#](#F-DefaultEcs-Message-ComponentRemovedMessage<T>-Entity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') from which the component was removed.

<a name='T-DefaultEcs-Entity'></a>
## Entity [#](#T-DefaultEcs-Entity 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs

##### Summary

Represents an item in the [World](#T-DefaultEcs-World 'DefaultEcs.World'). Only use [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') generated from the [CreateEntity](#M-DefaultEcs-World-CreateEntity 'DefaultEcs.World.CreateEntity') method.

<a name='M-DefaultEcs-Entity-Dispose'></a>
### Dispose() `method` [#](#M-DefaultEcs-Entity-Dispose 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Clean the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of all its components and a [EntityDisposedMessage](#T-DefaultEcs-Message-EntityDisposedMessage 'DefaultEcs.Message.EntityDisposedMessage') message is published. The current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') should not be used again after calling this method.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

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
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | The type of component `T` has not been added to the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')[World](#T-DefaultEcs-World 'DefaultEcs.World') yet. |
| [System.IndexOutOfRangeException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IndexOutOfRangeException 'System.IndexOutOfRangeException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') does not have a component of type `T`. |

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
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

<a name='M-DefaultEcs-Entity-Remove<T>'></a>
### Remove\<T>() `method` [#](#M-DefaultEcs-Entity-Remove<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes the component of type `T` on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') had a component of type `T`, a [ComponentRemovedMessage\<T>](#T-DefaultEcs-Message-ComponentRemovedMessage<T> 'DefaultEcs.Message.ComponentRemovedMessage<T>') message is published.

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Entity was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |

<a name='M-DefaultEcs-Entity-Set<T>-T-'></a>
### Set\<T>(component) `method` [#](#M-DefaultEcs-Entity-Set<T>-T- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sets the value of the component of type `T` on the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') did not have a component of type `T`, a [ComponentAddedMessage\<T>](#T-DefaultEcs-Message-ComponentAddedMessage<T> 'DefaultEcs.Message.ComponentAddedMessage<T>') message is published.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| component | [T](#T-T 'T') | The value of the component. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the component. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Max number of component of type `T` reached. |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | The type of component `T` has not been added to the current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity')[World](#T-DefaultEcs-World 'DefaultEcs.World') yet. |

<a name='M-DefaultEcs-Entity-SetSameAs<T>-DefaultEcs-Entity@-'></a>
### SetSameAs\<T>(reference) `method` [#](#M-DefaultEcs-Entity-SetSameAs<T>-DefaultEcs-Entity@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sets the value of the component of type `T` on the current Entity to the same instance of an other [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). If current [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') did not have a component of type `T`, a [ComponentAddedMessage\<T>](#T-DefaultEcs-Message-ComponentAddedMessage<T> 'DefaultEcs.Message.ComponentAddedMessage<T>') message is published.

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
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Reference [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') comes from a different [World](#T-DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | Reference [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') does not have a component of type `T`. |

<a name='T-DefaultEcs-Message-EntityCreatedMessage'></a>
## EntityCreatedMessage [#](#T-DefaultEcs-Message-EntityCreatedMessage 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs.Message

##### Summary

Message sent when an [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') is created.

<a name='F-DefaultEcs-Message-EntityCreatedMessage-Entity'></a>
### Entity `constants` [#](#F-DefaultEcs-Message-EntityCreatedMessage-Entity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') created.

<a name='T-DefaultEcs-Message-EntityDisposedMessage'></a>
## EntityDisposedMessage [#](#T-DefaultEcs-Message-EntityDisposedMessage 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

DefaultEcs.Message

##### Summary

Message sent when an [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') is disposed.

<a name='F-DefaultEcs-Message-EntityDisposedMessage-Entity'></a>
### Entity `constants` [#](#F-DefaultEcs-Message-EntityDisposedMessage-Entity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') cleaned up.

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
| destination | [System.Span<DefaultEcs.Entity>](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span 'System.Span<DefaultEcs.Entity>') | The [Span\<T>](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Span<T> 'System.Span<T>') on which to copy [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity'). |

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

<a name='F-DefaultEcs-World-MaxEntityCount'></a>
### MaxEntityCount `constants` [#](#F-DefaultEcs-World-MaxEntityCount 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets the maximum number of [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') this [World](#T-DefaultEcs-World 'DefaultEcs.World') can create.

<a name='M-DefaultEcs-World-AddComponentType<T>-System-Int32-'></a>
### AddComponentType\<T>(maxComponentCount) `method` [#](#M-DefaultEcs-World-AddComponentType<T>-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Sets up the current [World](#T-DefaultEcs-World 'DefaultEcs.World') to handle component of type `T`.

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
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | This component type has already been added. |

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

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.InvalidOperationException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.InvalidOperationException 'System.InvalidOperationException') | The type of component `T` has not been added to the current [World](#T-DefaultEcs-World 'DefaultEcs.World') yet. |

<a name='M-DefaultEcs-World-GetAllEntity'></a>
### GetAllEntity() `method` [#](#M-DefaultEcs-World-GetAllEntity 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of all the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of the current [World](#T-DefaultEcs-World 'DefaultEcs.World').

##### Returns

An [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

<a name='M-DefaultEcs-World-GetEntityWith<T>'></a>
### GetEntityWith\<T>() `method` [#](#M-DefaultEcs-World-GetEntityWith<T> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of all the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of the current [World](#T-DefaultEcs-World 'DefaultEcs.World') which have a component `T`.

##### Returns

An [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | A type of component needed. |

<a name='M-DefaultEcs-World-GetEntityWith<T2>'></a>
### GetEntityWith\<T1, T2>() `method` [#](#M-DefaultEcs-World-GetEntityWith<T2> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of all the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of the current [World](#T-DefaultEcs-World 'DefaultEcs.World') which have a component `T1` and `T2`.

##### Returns

An [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T1 | A type of component needed. |
| T2 | A type of component needed. |

<a name='M-DefaultEcs-World-GetEntityWith<T3>'></a>
### GetEntityWith\<T1, T2, T3>() `method` [#](#M-DefaultEcs-World-GetEntityWith<T3> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of all the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of the current [World](#T-DefaultEcs-World 'DefaultEcs.World') which have a component `T1`, `T2` and `T3`.

##### Returns

An [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T1 | A type of component needed. |
| T2 | A type of component needed. |
| T3 | A type of component needed. |

<a name='M-DefaultEcs-World-GetEntityWith<T4>'></a>
### GetEntityWith\<T1, T2, T3, T4>() `method` [#](#M-DefaultEcs-World-GetEntityWith<T4> 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets an [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of all the [Entity](#T-DefaultEcs-Entity 'DefaultEcs.Entity') of the current [World](#T-DefaultEcs-World 'DefaultEcs.World') which have a component `T1`, `T2`, `T3` and `T4`.

##### Returns

An [EntitySet](#T-DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

##### Parameters

This method has no parameters.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T1 | A type of component needed. |
| T2 | A type of component needed. |
| T3 | A type of component needed. |
| T4 | A type of component needed. |

<a name='M-DefaultEcs-World-Publish<T>-T-'></a>
### Publish\<T>(arg) `method` [#](#M-DefaultEcs-World-Publish<T>-T- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Publishes a `T` object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| arg | [T](#T-T 'T') | The object to publish. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object to publish. |

<a name='M-DefaultEcs-World-Subscribe<T>-DefaultEcs-SubscribeAction<T>-'></a>
### Subscribe\<T>(action) `method` [#](#M-DefaultEcs-World-Subscribe<T>-DefaultEcs-SubscribeAction<T>- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Subscribes an [SubscribeAction\<T>](#T-DefaultEcs-SubscribeAction<T> 'DefaultEcs.SubscribeAction<T>') to be called back when a `T` object is published.

##### Returns

An [IDisposable](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IDisposable 'System.IDisposable') object used to unsubscribe.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [DefaultEcs.SubscribeAction\<T>](#T-DefaultEcs-SubscribeAction<T> 'DefaultEcs.SubscribeAction<T>') | The delegate to be called back. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the object to be called back with. |
