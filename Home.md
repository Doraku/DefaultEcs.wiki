- [DefaultEcs](#DefaultEcs 'DefaultEcs')
  - [Entity](#DefaultEcs-Entity 'DefaultEcs.Entity')
    - [CopyTo(DefaultEcs.World)](#DefaultEcs-Entity-CopyTo(DefaultEcs-World) 'DefaultEcs.Entity.CopyTo(DefaultEcs.World)')
    - [Dispose()](#DefaultEcs-Entity-Dispose() 'DefaultEcs.Entity.Dispose()')
    - [Equals(DefaultEcs.Entity)](#DefaultEcs-Entity-Equals(DefaultEcs-Entity) 'DefaultEcs.Entity.Equals(DefaultEcs.Entity)')
    - [Equals(System.Object)](#DefaultEcs-Entity-Equals(System-Object) 'DefaultEcs.Entity.Equals(System.Object)')
    - [Get&lt;T&gt;()](#DefaultEcs-Entity-Get&lt;T&gt;() 'DefaultEcs.Entity.Get&lt;T&gt;()')
    - [GetChildren()](#DefaultEcs-Entity-GetChildren() 'DefaultEcs.Entity.GetChildren()')
    - [GetHashCode()](#DefaultEcs-Entity-GetHashCode() 'DefaultEcs.Entity.GetHashCode()')
    - [Has&lt;T&gt;()](#DefaultEcs-Entity-Has&lt;T&gt;() 'DefaultEcs.Entity.Has&lt;T&gt;()')
    - [ReadAllComponents(DefaultEcs.Serialization.IComponentReader)](#DefaultEcs-Entity-ReadAllComponents(DefaultEcs-Serialization-IComponentReader) 'DefaultEcs.Entity.ReadAllComponents(DefaultEcs.Serialization.IComponentReader)')
    - [Remove&lt;T&gt;()](#DefaultEcs-Entity-Remove&lt;T&gt;() 'DefaultEcs.Entity.Remove&lt;T&gt;()')
    - [RemoveFromChildrenOf(DefaultEcs.Entity)](#DefaultEcs-Entity-RemoveFromChildrenOf(DefaultEcs-Entity) 'DefaultEcs.Entity.RemoveFromChildrenOf(DefaultEcs.Entity)')
    - [RemoveFromParentsOf(DefaultEcs.Entity)](#DefaultEcs-Entity-RemoveFromParentsOf(DefaultEcs-Entity) 'DefaultEcs.Entity.RemoveFromParentsOf(DefaultEcs.Entity)')
    - [Set&lt;T&gt;(T)](#DefaultEcs-Entity-Set&lt;T&gt;(T) 'DefaultEcs.Entity.Set&lt;T&gt;(T)')
    - [SetAsChildOf(DefaultEcs.Entity)](#DefaultEcs-Entity-SetAsChildOf(DefaultEcs-Entity) 'DefaultEcs.Entity.SetAsChildOf(DefaultEcs.Entity)')
    - [SetAsParentOf(DefaultEcs.Entity)](#DefaultEcs-Entity-SetAsParentOf(DefaultEcs-Entity) 'DefaultEcs.Entity.SetAsParentOf(DefaultEcs.Entity)')
    - [SetSameAs&lt;T&gt;(DefaultEcs.Entity)](#DefaultEcs-Entity-SetSameAs&lt;T&gt;(DefaultEcs-Entity) 'DefaultEcs.Entity.SetSameAs&lt;T&gt;(DefaultEcs.Entity)')
  - [EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet')
    - [Count](#DefaultEcs-EntitySet-Count 'DefaultEcs.EntitySet.Count')
    - [Dispose()](#DefaultEcs-EntitySet-Dispose() 'DefaultEcs.EntitySet.Dispose()')
    - [GetEntities()](#DefaultEcs-EntitySet-GetEntities() 'DefaultEcs.EntitySet.GetEntities()')
  - [EntitySetBuilder](#DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder')
    - [Build()](#DefaultEcs-EntitySetBuilder-Build() 'DefaultEcs.EntitySetBuilder.Build()')
    - [With&lt;T&gt;()](#DefaultEcs-EntitySetBuilder-With&lt;T&gt;() 'DefaultEcs.EntitySetBuilder.With&lt;T&gt;()')
    - [Without&lt;T&gt;()](#DefaultEcs-EntitySetBuilder-Without&lt;T&gt;() 'DefaultEcs.EntitySetBuilder.Without&lt;T&gt;()')
  - [SubscribeAction&lt;T&gt;](#DefaultEcs-SubscribeAction&lt;T&gt; 'DefaultEcs.SubscribeAction&lt;T&gt;')
  - [IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher')
    - [Publish&lt;T&gt;(T)](#DefaultEcs-IPublisher-Publish&lt;T&gt;(T) 'DefaultEcs.IPublisher.Publish&lt;T&gt;(T)')
    - [Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;)](#DefaultEcs-IPublisher-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;) 'DefaultEcs.IPublisher.Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;)')
  - [SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute')
  - [IPublisherExtension](#DefaultEcs-IPublisherExtension 'DefaultEcs.IPublisherExtension')
    - [Subscribe&lt;T&gt;(DefaultEcs.IPublisher)](#DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher) 'DefaultEcs.IPublisherExtension.Subscribe&lt;T&gt;(DefaultEcs.IPublisher)')
    - [Subscribe&lt;T&gt;(DefaultEcs.IPublisher, T)](#DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher-_T) 'DefaultEcs.IPublisherExtension.Subscribe&lt;T&gt;(DefaultEcs.IPublisher, T)')
    - [Subscribe(DefaultEcs.IPublisher, System.Type)](#DefaultEcs-IPublisherExtension-Subscribe(DefaultEcs-IPublisher-_System-Type) 'DefaultEcs.IPublisherExtension.Subscribe(DefaultEcs.IPublisher, System.Type)')
  - [World](#DefaultEcs-World 'DefaultEcs.World')
    - [MaxEntityCount](#DefaultEcs-World-MaxEntityCount 'DefaultEcs.World.MaxEntityCount')
    - [#ctor()](#DefaultEcs-World--ctor() 'DefaultEcs.World.#ctor()')
    - [#ctor(System.Int32)](#DefaultEcs-World--ctor(System-Int32) 'DefaultEcs.World.#ctor(System.Int32)')
    - [CreateEntity()](#DefaultEcs-World-CreateEntity() 'DefaultEcs.World.CreateEntity()')
    - [Dispose()](#DefaultEcs-World-Dispose() 'DefaultEcs.World.Dispose()')
    - [GetAllComponents&lt;T&gt;()](#DefaultEcs-World-GetAllComponents&lt;T&gt;() 'DefaultEcs.World.GetAllComponents&lt;T&gt;()')
    - [GetAllEntities()](#DefaultEcs-World-GetAllEntities() 'DefaultEcs.World.GetAllEntities()')
    - [GetEntities()](#DefaultEcs-World-GetEntities() 'DefaultEcs.World.GetEntities()')
    - [GetMaximumComponentCount&lt;T&gt;()](#DefaultEcs-World-GetMaximumComponentCount&lt;T&gt;() 'DefaultEcs.World.GetMaximumComponentCount&lt;T&gt;()')
    - [Publish&lt;T&gt;(T)](#DefaultEcs-World-Publish&lt;T&gt;(T) 'DefaultEcs.World.Publish&lt;T&gt;(T)')
    - [ReadAllComponentTypes(DefaultEcs.Serialization.IComponentTypeReader)](#DefaultEcs-World-ReadAllComponentTypes(DefaultEcs-Serialization-IComponentTypeReader) 'DefaultEcs.World.ReadAllComponentTypes(DefaultEcs.Serialization.IComponentTypeReader)')
    - [SetMaximumComponentCount&lt;T&gt;(System.Int32)](#DefaultEcs-World-SetMaximumComponentCount&lt;T&gt;(System-Int32) 'DefaultEcs.World.SetMaximumComponentCount&lt;T&gt;(System.Int32)')
    - [Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;)](#DefaultEcs-World-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;) 'DefaultEcs.World.Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;)')
- [DefaultEcs.Serialization](#DefaultEcs-Serialization 'DefaultEcs.Serialization')
  - [BinarySerializer](#DefaultEcs-Serialization-BinarySerializer 'DefaultEcs.Serialization.BinarySerializer')
    - [Deserialize(System.IO.Stream)](#DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream) 'DefaultEcs.Serialization.BinarySerializer.Deserialize(System.IO.Stream)')
    - [Deserialize(System.IO.Stream, DefaultEcs.World)](#DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream-_DefaultEcs-World) 'DefaultEcs.Serialization.BinarySerializer.Deserialize(System.IO.Stream, DefaultEcs.World)')
    - [Read&lt;T&gt;(System.IO.Stream)](#DefaultEcs-Serialization-BinarySerializer-Read&lt;T&gt;(System-IO-Stream) 'DefaultEcs.Serialization.BinarySerializer.Read&lt;T&gt;(System.IO.Stream)')
    - [Serialize(System.IO.Stream, DefaultEcs.World)](#DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_DefaultEcs-World) 'DefaultEcs.Serialization.BinarySerializer.Serialize(System.IO.Stream, DefaultEcs.World)')
    - [Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;)](#DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;) 'DefaultEcs.Serialization.BinarySerializer.Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;)')
    - [Write&lt;T&gt;(System.IO.Stream, T)](#DefaultEcs-Serialization-BinarySerializer-Write&lt;T&gt;(System-IO-Stream-_T) 'DefaultEcs.Serialization.BinarySerializer.Write&lt;T&gt;(System.IO.Stream, T)')
  - [IComponentReader](#DefaultEcs-Serialization-IComponentReader 'DefaultEcs.Serialization.IComponentReader')
    - [OnRead&lt;T&gt;(T, DefaultEcs.Entity)](#DefaultEcs-Serialization-IComponentReader-OnRead&lt;T&gt;(T-_DefaultEcs-Entity) 'DefaultEcs.Serialization.IComponentReader.OnRead&lt;T&gt;(T, DefaultEcs.Entity)')
  - [IComponentTypeReader](#DefaultEcs-Serialization-IComponentTypeReader 'DefaultEcs.Serialization.IComponentTypeReader')
    - [OnRead&lt;T&gt;(System.Int32)](#DefaultEcs-Serialization-IComponentTypeReader-OnRead&lt;T&gt;(System-Int32) 'DefaultEcs.Serialization.IComponentTypeReader.OnRead&lt;T&gt;(System.Int32)')
  - [ISerializerExtension](#DefaultEcs-Serialization-ISerializerExtension 'DefaultEcs.Serialization.ISerializerExtension')
    - [Serialize(DefaultEcs.Serialization.ISerializer, System.IO.Stream, DefaultEcs.Entity[])](#DefaultEcs-Serialization-ISerializerExtension-Serialize(DefaultEcs-Serialization-ISerializer-_System-IO-Stream-_DefaultEcs-Entity--) 'DefaultEcs.Serialization.ISerializerExtension.Serialize(DefaultEcs.Serialization.ISerializer, System.IO.Stream, DefaultEcs.Entity[])')
  - [ISerializer](#DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer')
    - [Deserialize(System.IO.Stream)](#DefaultEcs-Serialization-ISerializer-Deserialize(System-IO-Stream) 'DefaultEcs.Serialization.ISerializer.Deserialize(System.IO.Stream)')
    - [Deserialize(System.IO.Stream, DefaultEcs.World)](#DefaultEcs-Serialization-ISerializer-Deserialize(System-IO-Stream-_DefaultEcs-World) 'DefaultEcs.Serialization.ISerializer.Deserialize(System.IO.Stream, DefaultEcs.World)')
    - [Serialize(System.IO.Stream, DefaultEcs.World)](#DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_DefaultEcs-World) 'DefaultEcs.Serialization.ISerializer.Serialize(System.IO.Stream, DefaultEcs.World)')
    - [Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;)](#DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;) 'DefaultEcs.Serialization.ISerializer.Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;)')
  - [TextSerializer](#DefaultEcs-Serialization-TextSerializer 'DefaultEcs.Serialization.TextSerializer')
    - [Deserialize(System.IO.Stream)](#DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream) 'DefaultEcs.Serialization.TextSerializer.Deserialize(System.IO.Stream)')
    - [Deserialize(System.IO.Stream, DefaultEcs.World)](#DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream-_DefaultEcs-World) 'DefaultEcs.Serialization.TextSerializer.Deserialize(System.IO.Stream, DefaultEcs.World)')
    - [Read&lt;T&gt;(System.IO.Stream)](#DefaultEcs-Serialization-TextSerializer-Read&lt;T&gt;(System-IO-Stream) 'DefaultEcs.Serialization.TextSerializer.Read&lt;T&gt;(System.IO.Stream)')
    - [Serialize(System.IO.Stream, DefaultEcs.World)](#DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_DefaultEcs-World) 'DefaultEcs.Serialization.TextSerializer.Serialize(System.IO.Stream, DefaultEcs.World)')
    - [Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;)](#DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;) 'DefaultEcs.Serialization.TextSerializer.Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;)')
    - [Write&lt;T&gt;(System.IO.Stream, T)](#DefaultEcs-Serialization-TextSerializer-Write&lt;T&gt;(System-IO-Stream-_T) 'DefaultEcs.Serialization.TextSerializer.Write&lt;T&gt;(System.IO.Stream, T)')
- [DefaultEcs.System](#DefaultEcs-System 'DefaultEcs.System')
  - [AComponentSystem&lt;TState, TComponent&gt;](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt; 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;')
    - [#ctor(DefaultEcs.World)](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World) 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.#ctor(DefaultEcs.World)')
    - [#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;TState&gt;)](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;) 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;TState&gt;)')
    - [Dispose()](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Dispose() 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.Dispose()')
    - [Update(TState, System.Span&lt;TComponent&gt;)](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_System-Span&lt;TComponent&gt;) 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.Update(TState, System.Span&lt;TComponent&gt;)')
    - [Update(TState, TComponent)](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_TComponent) 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.Update(TState, TComponent)')
  - [ActionSystem&lt;T&gt;](#DefaultEcs-System-ActionSystem&lt;T&gt; 'DefaultEcs.System.ActionSystem&lt;T&gt;')
    - [#ctor(System.Action&lt;T&gt;)](#DefaultEcs-System-ActionSystem&lt;T&gt;--ctor(System-Action&lt;T&gt;) 'DefaultEcs.System.ActionSystem&lt;T&gt;.#ctor(System.Action&lt;T&gt;)')
    - [Dispose()](#DefaultEcs-System-ActionSystem&lt;T&gt;-Dispose() 'DefaultEcs.System.ActionSystem&lt;T&gt;.Dispose()')
    - [Update(T)](#DefaultEcs-System-ActionSystem&lt;T&gt;-Update(T) 'DefaultEcs.System.ActionSystem&lt;T&gt;.Update(T)')
  - [ComponentAttribute](#DefaultEcs-System-ComponentAttribute 'DefaultEcs.System.ComponentAttribute')
    - [ComponentType](#DefaultEcs-System-ComponentAttribute-ComponentType 'DefaultEcs.System.ComponentAttribute.ComponentType')
    - [Include](#DefaultEcs-System-ComponentAttribute-Include 'DefaultEcs.System.ComponentAttribute.Include')
    - [#ctor(System.Type, System.Boolean)](#DefaultEcs-System-ComponentAttribute--ctor(System-Type-_System-Boolean) 'DefaultEcs.System.ComponentAttribute.#ctor(System.Type, System.Boolean)')
  - [WithAttribute](#DefaultEcs-System-WithAttribute 'DefaultEcs.System.WithAttribute')
    - [#ctor(System.Type)](#DefaultEcs-System-WithAttribute--ctor(System-Type) 'DefaultEcs.System.WithAttribute.#ctor(System.Type)')
  - [WithoutAttribute](#DefaultEcs-System-WithoutAttribute 'DefaultEcs.System.WithoutAttribute')
    - [#ctor(System.Type)](#DefaultEcs-System-WithoutAttribute--ctor(System-Type) 'DefaultEcs.System.WithoutAttribute.#ctor(System.Type)')
  - [AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;')
    - [#ctor(DefaultEcs.EntitySet)](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet) 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.EntitySet)')
    - [#ctor(DefaultEcs.EntitySet, DefaultEcs.System.SystemRunner&lt;T&gt;)](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet-_DefaultEcs-System-SystemRunner&lt;T&gt;) 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.EntitySet, DefaultEcs.System.SystemRunner&lt;T&gt;)')
    - [#ctor(DefaultEcs.World)](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World) 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.World)')
    - [#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;T&gt;)](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;T&gt;) 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;T&gt;)')
    - [Dispose()](#DefaultEcs-System-AEntitySystem&lt;T&gt;-Dispose() 'DefaultEcs.System.AEntitySystem&lt;T&gt;.Dispose()')
    - [Update(T, DefaultEcs.Entity)](#DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_DefaultEcs-Entity) 'DefaultEcs.System.AEntitySystem&lt;T&gt;.Update(T, DefaultEcs.Entity)')
    - [Update(T, System.ReadOnlySpan&lt;DefaultEcs.Entity&gt;)](#DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_System-ReadOnlySpan&lt;DefaultEcs-Entity&gt;) 'DefaultEcs.System.AEntitySystem&lt;T&gt;.Update(T, System.ReadOnlySpan&lt;DefaultEcs.Entity&gt;)')
  - [ASystem&lt;T&gt;](#DefaultEcs-System-ASystem&lt;T&gt; 'DefaultEcs.System.ASystem&lt;T&gt;')
    - [#ctor()](#DefaultEcs-System-ASystem&lt;T&gt;--ctor() 'DefaultEcs.System.ASystem&lt;T&gt;.#ctor()')
    - [#ctor(DefaultEcs.System.SystemRunner&lt;T&gt;)](#DefaultEcs-System-ASystem&lt;T&gt;--ctor(DefaultEcs-System-SystemRunner&lt;T&gt;) 'DefaultEcs.System.ASystem&lt;T&gt;.#ctor(DefaultEcs.System.SystemRunner&lt;T&gt;)')
    - [Dispose()](#DefaultEcs-System-ASystem&lt;T&gt;-Dispose() 'DefaultEcs.System.ASystem&lt;T&gt;.Dispose()')
    - [PostUpdate(T)](#DefaultEcs-System-ASystem&lt;T&gt;-PostUpdate(T) 'DefaultEcs.System.ASystem&lt;T&gt;.PostUpdate(T)')
    - [PreUpdate(T)](#DefaultEcs-System-ASystem&lt;T&gt;-PreUpdate(T) 'DefaultEcs.System.ASystem&lt;T&gt;.PreUpdate(T)')
    - [Update(T)](#DefaultEcs-System-ASystem&lt;T&gt;-Update(T) 'DefaultEcs.System.ASystem&lt;T&gt;.Update(T)')
  - [ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;')
    - [Update(T)](#DefaultEcs-System-ISystem&lt;T&gt;-Update(T) 'DefaultEcs.System.ISystem&lt;T&gt;.Update(T)')
  - [ParallelSystem&lt;T&gt;](#DefaultEcs-System-ParallelSystem&lt;T&gt; 'DefaultEcs.System.ParallelSystem&lt;T&gt;')
    - [#ctor(DefaultEcs.System.ISystem&lt;T&gt;, DefaultEcs.System.SystemRunner&lt;T&gt;, DefaultEcs.System.ISystem&lt;T&gt;[])](#DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;-_DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--) 'DefaultEcs.System.ParallelSystem&lt;T&gt;.#ctor(DefaultEcs.System.ISystem&lt;T&gt;, DefaultEcs.System.SystemRunner&lt;T&gt;, DefaultEcs.System.ISystem&lt;T&gt;[])')
    - [#ctor(DefaultEcs.System.SystemRunner&lt;T&gt;, DefaultEcs.System.ISystem&lt;T&gt;[])](#DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--) 'DefaultEcs.System.ParallelSystem&lt;T&gt;.#ctor(DefaultEcs.System.SystemRunner&lt;T&gt;, DefaultEcs.System.ISystem&lt;T&gt;[])')
    - [Dispose()](#DefaultEcs-System-ParallelSystem&lt;T&gt;-Dispose() 'DefaultEcs.System.ParallelSystem&lt;T&gt;.Dispose()')
    - [PreUpdate(T)](#DefaultEcs-System-ParallelSystem&lt;T&gt;-PreUpdate(T) 'DefaultEcs.System.ParallelSystem&lt;T&gt;.PreUpdate(T)')
  - [SequentialSystem&lt;T&gt;](#DefaultEcs-System-SequentialSystem&lt;T&gt; 'DefaultEcs.System.SequentialSystem&lt;T&gt;')
    - [#ctor(DefaultEcs.System.ISystem&lt;T&gt;[])](#DefaultEcs-System-SequentialSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;--) 'DefaultEcs.System.SequentialSystem&lt;T&gt;.#ctor(DefaultEcs.System.ISystem&lt;T&gt;[])')
    - [Dispose()](#DefaultEcs-System-SequentialSystem&lt;T&gt;-Dispose() 'DefaultEcs.System.SequentialSystem&lt;T&gt;.Dispose()')
    - [Update(T)](#DefaultEcs-System-SequentialSystem&lt;T&gt;-Update(T) 'DefaultEcs.System.SequentialSystem&lt;T&gt;.Update(T)')
  - [SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;')
    - [#ctor(System.Int32)](#DefaultEcs-System-SystemRunner&lt;T&gt;--ctor(System-Int32) 'DefaultEcs.System.SystemRunner&lt;T&gt;.#ctor(System.Int32)')
    - [Dispose()](#DefaultEcs-System-SystemRunner&lt;T&gt;-Dispose() 'DefaultEcs.System.SystemRunner&lt;T&gt;.Dispose()')

<a name='DefaultEcs'></a>
# DefaultEcs `namespace`
<a name='DefaultEcs-Entity'></a>
## Entity `type`
Represents an item in the [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').<br/>Only use [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') generated from the [DefaultEcs.World.CreateEntity()](#DefaultEcs-World-CreateEntity() 'DefaultEcs.World.CreateEntity()') method.
<a name='DefaultEcs-Entity-CopyTo(DefaultEcs-World)'></a>
### CopyTo(DefaultEcs.World) `method`
Creates a copy of current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') with all of its components in the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').

|   |   |
| - | - |
| **Returns** | The created [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') in the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-CopyTo(DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance to which copy current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') and its components. |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |

<a name='DefaultEcs-Entity-Dispose()'></a>
### Dispose() `method`
Clean the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') of all its components.<br/>The current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') should not be used again after calling this method.
<a name='DefaultEcs-Entity-Equals(DefaultEcs-Entity)'></a>
### Equals(DefaultEcs.Entity) `method`
Indicates whether the current object is equal to another object of the same type.

|   |   |
| - | - |
| **Returns** | true if the current object is equal to the other parameter; otherwise, false. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-Equals(DefaultEcs-Entity)-other'></a>other | An object to compare with this object. |

<a name='DefaultEcs-Entity-Equals(System-Object)'></a>
### Equals(System.Object) `method`
Indicates whether this instance and a specified object are equal.

|   |   |
| - | - |
| **Returns** | true if obj and this instance are the same type and represent the same value;<br/>otherwise, false. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-Equals(System-Object)-obj'></a>obj | The object to compare with the current instance. |

<a name='DefaultEcs-Entity-Get&lt;T&gt;()'></a>
### Get&lt;T&gt;() `method`
Gets the component of type [T](#DefaultEcs-Entity-Get&lt;T&gt;()-T 'DefaultEcs.Entity.Get&lt;T&gt;().T') on the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Entity-Get&lt;T&gt;()-T'></a>T | The type of the component. |


|   |   |
| - | - |
| **Returns** | A reference to the component. |


| Exception type | Cause |
| -------------- | ----- |
| [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception') | [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') or does not have a component of type [T](#DefaultEcs-Entity-Get&lt;T&gt;()-T 'DefaultEcs.Entity.Get&lt;T&gt;().T'). |

<a name='DefaultEcs-Entity-GetChildren()'></a>
### GetChildren() `method`
Gets all the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') setted as children of the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').

|   |   |
| - | - |
| **Returns** |  |

<a name='DefaultEcs-Entity-GetHashCode()'></a>
### GetHashCode() `method`
Returns the hash code for this instance.

|   |   |
| - | - |
| **Returns** | A 32-bit signed integer that is the hash code for this instance. |

<a name='DefaultEcs-Entity-Has&lt;T&gt;()'></a>
### Has&lt;T&gt;() `method`
Returns whether the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') has a component of type [T](#DefaultEcs-Entity-Has&lt;T&gt;()-T 'DefaultEcs.Entity.Has&lt;T&gt;().T').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Entity-Has&lt;T&gt;()-T'></a>T | The type of the component. |


|   |   |
| - | - |
| **Returns** | true if the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') has a component of type [T](#DefaultEcs-Entity-Has&lt;T&gt;()-T 'DefaultEcs.Entity.Has&lt;T&gt;().T'); otherwise, false. |

<a name='DefaultEcs-Entity-ReadAllComponents(DefaultEcs-Serialization-IComponentReader)'></a>
### ReadAllComponents(DefaultEcs.Serialization.IComponentReader) `method`
Calls on [reader](#DefaultEcs-Entity-ReadAllComponents(DefaultEcs-Serialization-IComponentReader)-reader 'DefaultEcs.Entity.ReadAllComponents(DefaultEcs.Serialization.IComponentReader).reader') with all the component of the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').<br/>This method is primiraly used for serialization purpose and should not be called in game logic.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-ReadAllComponents(DefaultEcs-Serialization-IComponentReader)-reader'></a>reader | The [DefaultEcs.Serialization.IComponentReader](#DefaultEcs-Serialization-IComponentReader 'DefaultEcs.Serialization.IComponentReader') instance to be used as callback with the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') components. |

<a name='DefaultEcs-Entity-Remove&lt;T&gt;()'></a>
### Remove&lt;T&gt;() `method`
Removes the component of type [T](#DefaultEcs-Entity-Remove&lt;T&gt;()-T 'DefaultEcs.Entity.Remove&lt;T&gt;().T') on the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Entity-Remove&lt;T&gt;()-T'></a>T | The type of the component. |

<a name='DefaultEcs-Entity-RemoveFromChildrenOf(DefaultEcs-Entity)'></a>
### RemoveFromChildrenOf(DefaultEcs.Entity) `method`
Remove the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') from current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') parents.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-RemoveFromChildrenOf(DefaultEcs-Entity)-parent'></a>parent | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') which acts as parent. |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Child and parent [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') come from a different [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |

<a name='DefaultEcs-Entity-RemoveFromParentsOf(DefaultEcs-Entity)'></a>
### RemoveFromParentsOf(DefaultEcs.Entity) `method`
Remove the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') from current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') children.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-RemoveFromParentsOf(DefaultEcs-Entity)-child'></a>child | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') which acts as child. |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Child and parent [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') come from a different [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |

<a name='DefaultEcs-Entity-Set&lt;T&gt;(T)'></a>
### Set&lt;T&gt;(T) `method`
Sets the value of the component of type [T](#DefaultEcs-Entity-Set&lt;T&gt;(T)-T 'DefaultEcs.Entity.Set&lt;T&gt;(T).T') on the current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Entity-Set&lt;T&gt;(T)-T'></a>T | The type of the component. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-Set&lt;T&gt;(T)-component'></a>component | The value of the component. |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Max number of component of type [T](#DefaultEcs-Entity-Set&lt;T&gt;(T)-T 'DefaultEcs.Entity.Set&lt;T&gt;(T).T') reached. |

<a name='DefaultEcs-Entity-SetAsChildOf(DefaultEcs-Entity)'></a>
### SetAsChildOf(DefaultEcs.Entity) `method`
Makes it so when given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') is disposed, current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') will also be disposed.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-SetAsChildOf(DefaultEcs-Entity)-parent'></a>parent | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') which acts as parent. |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Child and parent [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') come from a different [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |

<a name='DefaultEcs-Entity-SetAsParentOf(DefaultEcs-Entity)'></a>
### SetAsParentOf(DefaultEcs.Entity) `method`
Makes it so when current [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') is disposed, given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') will also be disposed.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-SetAsParentOf(DefaultEcs-Entity)-child'></a>child | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') which acts as child. |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Child and parent [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') come from a different [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |

<a name='DefaultEcs-Entity-SetSameAs&lt;T&gt;(DefaultEcs-Entity)'></a>
### SetSameAs&lt;T&gt;(DefaultEcs.Entity) `method`
Sets the value of the component of type [T](#DefaultEcs-Entity-SetSameAs&lt;T&gt;(DefaultEcs-Entity)-T 'DefaultEcs.Entity.SetSameAs&lt;T&gt;(DefaultEcs.Entity).T') on the current Entity to the same instance of an other [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Entity-SetSameAs&lt;T&gt;(DefaultEcs-Entity)-T'></a>T | The type of the component. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Entity-SetSameAs&lt;T&gt;(DefaultEcs-Entity)-reference'></a>reference | The other [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') used as reference. |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Reference [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') comes from a different [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Reference [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') does not have a component of type [T](#DefaultEcs-Entity-SetSameAs&lt;T&gt;(DefaultEcs-Entity)-T 'DefaultEcs.Entity.SetSameAs&lt;T&gt;(DefaultEcs.Entity).T'). |

<a name='DefaultEcs-EntitySet'></a>
## EntitySet `type`
Represents a sub-selection of [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances from a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').
<a name='DefaultEcs-EntitySet-Count'></a>
### Count `property`
Gets the numbers of [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') in the current [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet').
<a name='DefaultEcs-EntitySet-Dispose()'></a>
### Dispose() `method`
Releases current [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of its subscriptions, stopping it to get modifications on the [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World')'s [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').
<a name='DefaultEcs-EntitySet-GetEntities()'></a>
### GetEntities() `method`
Gets the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') contained in the current [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

|   |   |
| - | - |
| **Returns** | A [System.ReadOnlySpan`1](https://docs.microsoft.com/en-us/dotnet/api/System.ReadOnlySpan-1 'System.ReadOnlySpan`1') of the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') contained in the current [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet'). |

<a name='DefaultEcs-EntitySetBuilder'></a>
## EntitySetBuilder `type`
Represent an helper object to create an [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') to retrieve specific subset of [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').
<a name='DefaultEcs-EntitySetBuilder-Build()'></a>
### Build() `method`
Returns an [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') with the specified rules.

|   |   |
| - | - |
| **Returns** | The [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet'). |

<a name='DefaultEcs-EntitySetBuilder-With&lt;T&gt;()'></a>
### With&lt;T&gt;() `method`
Makes a rule to observe [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') with a component of type [T](#DefaultEcs-EntitySetBuilder-With&lt;T&gt;()-T 'DefaultEcs.EntitySetBuilder.With&lt;T&gt;().T').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-EntitySetBuilder-With&lt;T&gt;()-T'></a>T | The type of component. |


|   |   |
| - | - |
| **Returns** | The current [DefaultEcs.EntitySetBuilder](#DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder'). |

<a name='DefaultEcs-EntitySetBuilder-Without&lt;T&gt;()'></a>
### Without&lt;T&gt;() `method`
Makes a rule to ignore [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') with a component of type [T](#DefaultEcs-EntitySetBuilder-Without&lt;T&gt;()-T 'DefaultEcs.EntitySetBuilder.Without&lt;T&gt;().T').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-EntitySetBuilder-Without&lt;T&gt;()-T'></a>T | The type of component. |


|   |   |
| - | - |
| **Returns** | The current [DefaultEcs.EntitySetBuilder](#DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder'). |

<a name='DefaultEcs-SubscribeAction&lt;T&gt;'></a>
## SubscribeAction&lt;T&gt; `type`
Encapsulates a method that has a single in parameter and does not return a value used for [DefaultEcs.World.Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;)](#DefaultEcs-World-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;) 'DefaultEcs.World.Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;)') method.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-SubscribeAction&lt;T&gt;-T'></a>T | The type of message to subscribe to. |

<a name='DefaultEcs-IPublisher'></a>
## IPublisher `type`
Exposes methods to subscribe to [DefaultEcs.SubscribeAction&lt;T&gt;](#DefaultEcs-SubscribeAction&lt;T&gt; 'DefaultEcs.SubscribeAction&lt;T&gt;') and publish message to callback those subscriptions.
<a name='DefaultEcs-IPublisher-Publish&lt;T&gt;(T)'></a>
### Publish&lt;T&gt;(T) `method`
Publishes a [T](#DefaultEcs-IPublisher-Publish&lt;T&gt;(T)-T 'DefaultEcs.IPublisher.Publish&lt;T&gt;(T).T') object.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-IPublisher-Publish&lt;T&gt;(T)-T'></a>T | The type of the object to publish. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-IPublisher-Publish&lt;T&gt;(T)-message'></a>message | The object to publish. |

<a name='DefaultEcs-IPublisher-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)'></a>
### Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;) `method`
Subscribes an [DefaultEcs.SubscribeAction&lt;T&gt;](#DefaultEcs-SubscribeAction&lt;T&gt; 'DefaultEcs.SubscribeAction&lt;T&gt;') to be called back when a [T](#DefaultEcs-IPublisher-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)-T 'DefaultEcs.IPublisher.Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;).T') object is published.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-IPublisher-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)-T'></a>T | The type of the object to be called back with. |


|   |   |
| - | - |
| **Returns** | An [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable') object used to unsubscribe. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-IPublisher-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)-action'></a>action | The delegate to be called back. |

<a name='DefaultEcs-SubscribeAttribute'></a>
## SubscribeAttribute `type`
Specifies that the method should be automatically subscribed when its parent type or instance is called with [DefaultEcs.IPublisherExtension](#DefaultEcs-IPublisherExtension 'DefaultEcs.IPublisherExtension').<br/>The decorated method should be of the type [DefaultEcs.SubscribeAction&lt;T&gt;](#DefaultEcs-SubscribeAction&lt;T&gt; 'DefaultEcs.SubscribeAction&lt;T&gt;').
<a name='DefaultEcs-IPublisherExtension'></a>
## IPublisherExtension `type`
Provides set of static methods to automatically subscribe [DefaultEcs.SubscribeAction&lt;T&gt;](#DefaultEcs-SubscribeAction&lt;T&gt; 'DefaultEcs.SubscribeAction&lt;T&gt;') methods marked with the [DefaultEcs.SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute') on a [DefaultEcs.IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher')instance.
<a name='DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher)'></a>
### Subscribe&lt;T&gt;(DefaultEcs.IPublisher) `method`
Subscribes automatically methods of a Type marked with the [DefaultEcs.SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute') on an [DefaultEcs.IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher') instance.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher)-T'></a>T | The Type. |


|   |   |
| - | - |
| **Returns** | A [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable') to unregister. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher)-publisher'></a>publisher | The [DefaultEcs.IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher') instance. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | publisher is null. |
| [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException') | [DefaultEcs.SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute') is used on an uncompatible method of the instance. |

<a name='DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher-_T)'></a>
### Subscribe&lt;T&gt;(DefaultEcs.IPublisher, T) `method`
Subscribes automatically methods of an instance and its Type marked with the [DefaultEcs.SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute') on an [DefaultEcs.IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher') instance.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher-_T)-T'></a>T | The Type. |


|   |   |
| - | - |
| **Returns** | A [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable') to unregister. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher-_T)-publisher'></a>publisher | The [DefaultEcs.IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher') instance. |
| <a name='DefaultEcs-IPublisherExtension-Subscribe&lt;T&gt;(DefaultEcs-IPublisher-_T)-target'></a>target | The instance. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | publisher or target is null. |
| [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException') | [DefaultEcs.SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute') is used on an uncompatible method of the instance. |

<a name='DefaultEcs-IPublisherExtension-Subscribe(DefaultEcs-IPublisher-_System-Type)'></a>
### Subscribe(DefaultEcs.IPublisher, System.Type) `method`
Subscribes automatically methods of a Type marked with the [DefaultEcs.SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute') on an [DefaultEcs.IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher') instance.

|   |   |
| - | - |
| **Returns** | A [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable') to unregister. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-IPublisherExtension-Subscribe(DefaultEcs-IPublisher-_System-Type)-publisher'></a>publisher | The [DefaultEcs.IPublisher](#DefaultEcs-IPublisher 'DefaultEcs.IPublisher') instance. |
| <a name='DefaultEcs-IPublisherExtension-Subscribe(DefaultEcs-IPublisher-_System-Type)-type'></a>type | The type. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | publisher or type is null. |
| [System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException') | [DefaultEcs.SubscribeAttribute](#DefaultEcs-SubscribeAttribute 'DefaultEcs.SubscribeAttribute') is used on an uncompatible method of the instance. |

<a name='DefaultEcs-World'></a>
## World `type`
Represents a item use to create and manage [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') objects.
<a name='DefaultEcs-World-MaxEntityCount'></a>
### MaxEntityCount `property`
Gets the maximum number of [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') this [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') can create.
<a name='DefaultEcs-World--ctor()'></a>
### #ctor() `constructor`
Initializes a new instance of the [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') class.
<a name='DefaultEcs-World--ctor(System-Int32)'></a>
### #ctor(System.Int32) `constructor`
Initializes a new instance of the [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') class.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-World--ctor(System-Int32)-maxEntityCount'></a>maxEntityCount | The maximum number of [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') that can exist in this [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException') | [maxEntityCount](#DefaultEcs-World--ctor(System-Int32)-maxEntityCount 'DefaultEcs.World.#ctor(System.Int32).maxEntityCount') cannot be negative. |

<a name='DefaultEcs-World-CreateEntity()'></a>
### CreateEntity() `method`
Creates a new instance of the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') struct.

|   |   |
| - | - |
| **Returns** | The created [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity'). |


| Exception type | Cause |
| -------------- | ----- |
| [System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException') | Max number of [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') reached. |

<a name='DefaultEcs-World-Dispose()'></a>
### Dispose() `method`
Cleans up all the components of existing [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity').<br/>The current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'), all [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') and [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') created from this instance, should not be used again after calling this method.
<a name='DefaultEcs-World-GetAllComponents&lt;T&gt;()'></a>
### GetAllComponents&lt;T&gt;() `method`
Gets all the component of a given type [T](#DefaultEcs-World-GetAllComponents&lt;T&gt;()-T 'DefaultEcs.World.GetAllComponents&lt;T&gt;().T').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-World-GetAllComponents&lt;T&gt;()-T'></a>T | The type of component. |


|   |   |
| - | - |
| **Returns** | A [System.Span`1](https://docs.microsoft.com/en-us/dotnet/api/System.Span-1 'System.Span`1') pointing directly to the component values to edit them. |

<a name='DefaultEcs-World-GetAllEntities()'></a>
### GetAllEntities() `method`
Get all the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') of the current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').<br/>This method is primiraly used for serialization purpose and should not be called in game logic.

|   |   |
| - | - |
| **Returns** | All the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') of the current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |

<a name='DefaultEcs-World-GetEntities()'></a>
### GetEntities() `method`
Gets an [DefaultEcs.EntitySetBuilder](#DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder') to create a subset of [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') of the current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').

|   |   |
| - | - |
| **Returns** | An [DefaultEcs.EntitySetBuilder](#DefaultEcs-EntitySetBuilder 'DefaultEcs.EntitySetBuilder'). |

<a name='DefaultEcs-World-GetMaximumComponentCount&lt;T&gt;()'></a>
### GetMaximumComponentCount&lt;T&gt;() `method`
Gets the maximum number of [T](#DefaultEcs-World-GetMaximumComponentCount&lt;T&gt;()-T 'DefaultEcs.World.GetMaximumComponentCount&lt;T&gt;().T') components this [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') can create.<br/>Returns a negative value if there is no limit.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-World-GetMaximumComponentCount&lt;T&gt;()-T'></a>T |  |


|   |   |
| - | - |
| **Returns** |  |

<a name='DefaultEcs-World-Publish&lt;T&gt;(T)'></a>
### Publish&lt;T&gt;(T) `method`
Publishes a [T](#DefaultEcs-World-Publish&lt;T&gt;(T)-T 'DefaultEcs.World.Publish&lt;T&gt;(T).T') object.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-World-Publish&lt;T&gt;(T)-T'></a>T | The type of the object to publish. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-World-Publish&lt;T&gt;(T)-message'></a>message | The object to publish. |

<a name='DefaultEcs-World-ReadAllComponentTypes(DefaultEcs-Serialization-IComponentTypeReader)'></a>
### ReadAllComponentTypes(DefaultEcs.Serialization.IComponentTypeReader) `method`
Calls on [reader](#DefaultEcs-World-ReadAllComponentTypes(DefaultEcs-Serialization-IComponentTypeReader)-reader 'DefaultEcs.World.ReadAllComponentTypes(DefaultEcs.Serialization.IComponentTypeReader).reader') with all the maximum number of component of the current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').<br/>This method is primiraly used for serialization purpose and should not be called in game logic.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-World-ReadAllComponentTypes(DefaultEcs-Serialization-IComponentTypeReader)-reader'></a>reader | The [DefaultEcs.Serialization.IComponentTypeReader](#DefaultEcs-Serialization-IComponentTypeReader 'DefaultEcs.Serialization.IComponentTypeReader') instance to be used as callback with the current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') maximum number of component. |

<a name='DefaultEcs-World-SetMaximumComponentCount&lt;T&gt;(System-Int32)'></a>
### SetMaximumComponentCount&lt;T&gt;(System.Int32) `method`
Sets up the current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') to handle component of type [T](#DefaultEcs-World-SetMaximumComponentCount&lt;T&gt;(System-Int32)-T 'DefaultEcs.World.SetMaximumComponentCount&lt;T&gt;(System.Int32).T') with a different maximum count than [DefaultEcs.World.MaxEntityCount](#DefaultEcs-World-MaxEntityCount 'DefaultEcs.World.MaxEntityCount').<br/>If the type of component is already handled by the current [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'), does nothing.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-World-SetMaximumComponentCount&lt;T&gt;(System-Int32)-T'></a>T | The type of component. |


|   |   |
| - | - |
| **Returns** | Whether the maximum count has been setted or not. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-World-SetMaximumComponentCount&lt;T&gt;(System-Int32)-maxComponentCount'></a>maxComponentCount | The maximum number of component of type [T](#DefaultEcs-World-SetMaximumComponentCount&lt;T&gt;(System-Int32)-T 'DefaultEcs.World.SetMaximumComponentCount&lt;T&gt;(System.Int32).T') that can exist in this [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'). |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException') | [maxComponentCount](#DefaultEcs-World-SetMaximumComponentCount&lt;T&gt;(System-Int32)-maxComponentCount 'DefaultEcs.World.SetMaximumComponentCount&lt;T&gt;(System.Int32).maxComponentCount') cannot be negative. |

<a name='DefaultEcs-World-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)'></a>
### Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;) `method`
Subscribes an [DefaultEcs.SubscribeAction&lt;T&gt;](#DefaultEcs-SubscribeAction&lt;T&gt; 'DefaultEcs.SubscribeAction&lt;T&gt;') to be called back when a [T](#DefaultEcs-World-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)-T 'DefaultEcs.World.Subscribe&lt;T&gt;(DefaultEcs.SubscribeAction&lt;T&gt;).T') object is published.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-World-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)-T'></a>T | The type of the object to be called back with. |


|   |   |
| - | - |
| **Returns** | An [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable') object used to unsubscribe. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-World-Subscribe&lt;T&gt;(DefaultEcs-SubscribeAction&lt;T&gt;)-action'></a>action | The delegate to be called back. |

<a name='DefaultEcs-Serialization'></a>
# DefaultEcs.Serialization `namespace`
<a name='DefaultEcs-Serialization-BinarySerializer'></a>
## BinarySerializer `type`
Provides a basic implementation of the [DefaultEcs.Serialization.ISerializer](#DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer') interface using a binary format.
<a name='DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream)'></a>
### Deserialize(System.IO.Stream) `method`
Deserializes a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance from the given [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

|   |   |
| - | - |
| **Returns** | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance loaded. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') from which the data will be loaded. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream)-stream 'DefaultEcs.Serialization.BinarySerializer.Deserialize(System.IO.Stream).stream') is null. |

<a name='DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)'></a>
### Deserialize(System.IO.Stream, DefaultEcs.World) `method`
Deserializes [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances with their components from the given [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') into the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').

|   |   |
| - | - |
| **Returns** | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances loaded. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') from which the data will be loaded. |
| <a name='DefaultEcs-Serialization-BinarySerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance on which the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') will be created. |

<a name='DefaultEcs-Serialization-BinarySerializer-Read&lt;T&gt;(System-IO-Stream)'></a>
### Read&lt;T&gt;(System.IO.Stream) `method`
Read an object of type [T](#DefaultEcs-Serialization-BinarySerializer-Read&lt;T&gt;(System-IO-Stream)-T 'DefaultEcs.Serialization.BinarySerializer.Read&lt;T&gt;(System.IO.Stream).T') from the given stream.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Read&lt;T&gt;(System-IO-Stream)-T'></a>T | The type of the object deserialized. |


|   |   |
| - | - |
| **Returns** | The object deserialized. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Read&lt;T&gt;(System-IO-Stream)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') instance from which the object is to be deserialized. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-BinarySerializer-Read&lt;T&gt;(System-IO-Stream)-stream 'DefaultEcs.Serialization.BinarySerializer.Read&lt;T&gt;(System.IO.Stream).stream') is null. |

<a name='DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_DefaultEcs-World)'></a>
### Serialize(System.IO.Stream, DefaultEcs.World) `method`
Serializes the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') into the provided [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') in which the data will be saved. |
| <a name='DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance to save. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-stream 'DefaultEcs.Serialization.BinarySerializer.Serialize(System.IO.Stream, DefaultEcs.World).stream') is null. |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [world](#DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-world 'DefaultEcs.Serialization.BinarySerializer.Serialize(System.IO.Stream, DefaultEcs.World).world') is null. |

<a name='DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)'></a>
### Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;) `method`
Serializes the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances with their components into the provided [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') in which the data will be saved. |
| <a name='DefaultEcs-Serialization-BinarySerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)-entities'></a>entities | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances to save. |

<a name='DefaultEcs-Serialization-BinarySerializer-Write&lt;T&gt;(System-IO-Stream-_T)'></a>
### Write&lt;T&gt;(System.IO.Stream, T) `method`
Writes an object of type [T](#DefaultEcs-Serialization-BinarySerializer-Write&lt;T&gt;(System-IO-Stream-_T)-T 'DefaultEcs.Serialization.BinarySerializer.Write&lt;T&gt;(System.IO.Stream, T).T') on the given stream.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Write&lt;T&gt;(System-IO-Stream-_T)-T'></a>T | The type of the object serialized. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-BinarySerializer-Write&lt;T&gt;(System-IO-Stream-_T)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') instance on which the object is to be serialized. |
| <a name='DefaultEcs-Serialization-BinarySerializer-Write&lt;T&gt;(System-IO-Stream-_T)-obj'></a>obj | The object to serialize. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-BinarySerializer-Write&lt;T&gt;(System-IO-Stream-_T)-stream 'DefaultEcs.Serialization.BinarySerializer.Write&lt;T&gt;(System.IO.Stream, T).stream') is null. |

<a name='DefaultEcs-Serialization-IComponentReader'></a>
## IComponentReader `type`
Exposes a method to be called back when getting an [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') components, primarly used for serialization purpose.
<a name='DefaultEcs-Serialization-IComponentReader-OnRead&lt;T&gt;(T-_DefaultEcs-Entity)'></a>
### OnRead&lt;T&gt;(T, DefaultEcs.Entity) `method`
Processes the component of type [T](#DefaultEcs-Serialization-IComponentReader-OnRead&lt;T&gt;(T-_DefaultEcs-Entity)-T 'DefaultEcs.Serialization.IComponentReader.OnRead&lt;T&gt;(T, DefaultEcs.Entity).T').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Serialization-IComponentReader-OnRead&lt;T&gt;(T-_DefaultEcs-Entity)-T'></a>T | The type of component. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-IComponentReader-OnRead&lt;T&gt;(T-_DefaultEcs-Entity)-component'></a>component | The component. |
| <a name='DefaultEcs-Serialization-IComponentReader-OnRead&lt;T&gt;(T-_DefaultEcs-Entity)-componentOwner'></a>componentOwner | The owner of the component instance, in case it is used by multiple [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity'). |

<a name='DefaultEcs-Serialization-IComponentTypeReader'></a>
## IComponentTypeReader `type`
Exposes a method to be called back when getting the maximum number of component of a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World'), primarly used for serialization purpose.
<a name='DefaultEcs-Serialization-IComponentTypeReader-OnRead&lt;T&gt;(System-Int32)'></a>
### OnRead&lt;T&gt;(System.Int32) `method`
Processes the maximum number of component of type [T](#DefaultEcs-Serialization-IComponentTypeReader-OnRead&lt;T&gt;(System-Int32)-T 'DefaultEcs.Serialization.IComponentTypeReader.OnRead&lt;T&gt;(System.Int32).T').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Serialization-IComponentTypeReader-OnRead&lt;T&gt;(System-Int32)-T'></a>T | The type of component. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-IComponentTypeReader-OnRead&lt;T&gt;(System-Int32)-maxComponentCount'></a>maxComponentCount | The maximum number of component of type [T](#DefaultEcs-Serialization-IComponentTypeReader-OnRead&lt;T&gt;(System-Int32)-T 'DefaultEcs.Serialization.IComponentTypeReader.OnRead&lt;T&gt;(System.Int32).T'). |

<a name='DefaultEcs-Serialization-ISerializerExtension'></a>
## ISerializerExtension `type`
Provides extension methods to the [DefaultEcs.Serialization.ISerializer](#DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer') type.
<a name='DefaultEcs-Serialization-ISerializerExtension-Serialize(DefaultEcs-Serialization-ISerializer-_System-IO-Stream-_DefaultEcs-Entity--)'></a>
### Serialize(DefaultEcs.Serialization.ISerializer, System.IO.Stream, DefaultEcs.Entity[]) `method`
Serializes the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances with their components into the provided [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-ISerializerExtension-Serialize(DefaultEcs-Serialization-ISerializer-_System-IO-Stream-_DefaultEcs-Entity--)-serializer'></a>serializer | The [DefaultEcs.Serialization.ISerializer](#DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer') instance to use. |
| <a name='DefaultEcs-Serialization-ISerializerExtension-Serialize(DefaultEcs-Serialization-ISerializer-_System-IO-Stream-_DefaultEcs-Entity--)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') in which the data will be saved. |
| <a name='DefaultEcs-Serialization-ISerializerExtension-Serialize(DefaultEcs-Serialization-ISerializer-_System-IO-Stream-_DefaultEcs-Entity--)-entities'></a>entities | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances to save. |

<a name='DefaultEcs-Serialization-ISerializer'></a>
## ISerializer `type`
Provides a set of methods to save and load DefaultEcs objects.
<a name='DefaultEcs-Serialization-ISerializer-Deserialize(System-IO-Stream)'></a>
### Deserialize(System.IO.Stream) `method`
Deserializes a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance from the given [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

|   |   |
| - | - |
| **Returns** | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance loaded. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-ISerializer-Deserialize(System-IO-Stream)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') from which the data will be loaded. |

<a name='DefaultEcs-Serialization-ISerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)'></a>
### Deserialize(System.IO.Stream, DefaultEcs.World) `method`
Deserializes [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances with their components from the given [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') into the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').

|   |   |
| - | - |
| **Returns** | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances loaded. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-ISerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') from which the data will be loaded. |
| <a name='DefaultEcs-Serialization-ISerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance on which the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') will be created. |

<a name='DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_DefaultEcs-World)'></a>
### Serialize(System.IO.Stream, DefaultEcs.World) `method`
Serializes the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') into the provided [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') in which the data will be saved. |
| <a name='DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance to save. |

<a name='DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)'></a>
### Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;) `method`
Serializes the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances with their components into the provided [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') in which the data will be saved. |
| <a name='DefaultEcs-Serialization-ISerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)-entities'></a>entities | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances to save. |

<a name='DefaultEcs-Serialization-TextSerializer'></a>
## TextSerializer `type`
Provides a basic implementation of the [DefaultEcs.Serialization.ISerializer](#DefaultEcs-Serialization-ISerializer 'DefaultEcs.Serialization.ISerializer') interface using a text readable format.
<a name='DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream)'></a>
### Deserialize(System.IO.Stream) `method`
Deserializes a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance from the given [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

|   |   |
| - | - |
| **Returns** | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance loaded. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') from which the data will be loaded. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream)-stream 'DefaultEcs.Serialization.TextSerializer.Deserialize(System.IO.Stream).stream') is null. |

<a name='DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)'></a>
### Deserialize(System.IO.Stream, DefaultEcs.World) `method`
Deserializes [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances with their components from the given [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') into the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').

|   |   |
| - | - |
| **Returns** | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances loaded. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') from which the data will be loaded. |
| <a name='DefaultEcs-Serialization-TextSerializer-Deserialize(System-IO-Stream-_DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance on which the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') will be created. |

<a name='DefaultEcs-Serialization-TextSerializer-Read&lt;T&gt;(System-IO-Stream)'></a>
### Read&lt;T&gt;(System.IO.Stream) `method`
Read an object of type [T](#DefaultEcs-Serialization-TextSerializer-Read&lt;T&gt;(System-IO-Stream)-T 'DefaultEcs.Serialization.TextSerializer.Read&lt;T&gt;(System.IO.Stream).T') from the given stream.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Read&lt;T&gt;(System-IO-Stream)-T'></a>T | The type of the object deserialized. |


|   |   |
| - | - |
| **Returns** | The object deserialized. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Read&lt;T&gt;(System-IO-Stream)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') instance from which the object is to be deserialized. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-TextSerializer-Read&lt;T&gt;(System-IO-Stream)-stream 'DefaultEcs.Serialization.TextSerializer.Read&lt;T&gt;(System.IO.Stream).stream') is null. |

<a name='DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_DefaultEcs-World)'></a>
### Serialize(System.IO.Stream, DefaultEcs.World) `method`
Serializes the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') into the provided [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') in which the data will be saved. |
| <a name='DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance to save. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-stream 'DefaultEcs.Serialization.TextSerializer.Serialize(System.IO.Stream, DefaultEcs.World).stream') is null. |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [world](#DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_DefaultEcs-World)-world 'DefaultEcs.Serialization.TextSerializer.Serialize(System.IO.Stream, DefaultEcs.World).world') is null. |

<a name='DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)'></a>
### Serialize(System.IO.Stream, System.Collections.Generic.IEnumerable&lt;DefaultEcs.Entity&gt;) `method`
Serializes the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances with their components into the provided [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') in which the data will be saved. |
| <a name='DefaultEcs-Serialization-TextSerializer-Serialize(System-IO-Stream-_System-Collections-Generic-IEnumerable&lt;DefaultEcs-Entity&gt;)-entities'></a>entities | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances to save. |

<a name='DefaultEcs-Serialization-TextSerializer-Write&lt;T&gt;(System-IO-Stream-_T)'></a>
### Write&lt;T&gt;(System.IO.Stream, T) `method`
Writes an object of type [T](#DefaultEcs-Serialization-TextSerializer-Write&lt;T&gt;(System-IO-Stream-_T)-T 'DefaultEcs.Serialization.TextSerializer.Write&lt;T&gt;(System.IO.Stream, T).T') on the given stream.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Write&lt;T&gt;(System-IO-Stream-_T)-T'></a>T | The type of the object serialized. |


| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-Serialization-TextSerializer-Write&lt;T&gt;(System-IO-Stream-_T)-stream'></a>stream | The [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') instance on which the object is to be serialized. |
| <a name='DefaultEcs-Serialization-TextSerializer-Write&lt;T&gt;(System-IO-Stream-_T)-obj'></a>obj | The object to serialize. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [stream](#DefaultEcs-Serialization-TextSerializer-Write&lt;T&gt;(System-IO-Stream-_T)-stream 'DefaultEcs.Serialization.TextSerializer.Write&lt;T&gt;(System.IO.Stream, T).stream') is null. |

<a name='DefaultEcs-System'></a>
# DefaultEcs.System `namespace`
<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;'></a>
## AComponentSystem&lt;TState, TComponent&gt; `type`
Represents a base class to process updates on a given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance to all its components of type [TComponent](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-TComponent 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.TComponent').

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-TState'></a>TState | The type of the object used as state to update the system. |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-TComponent'></a>TComponent | The type of component to update. |

<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World)'></a>
### #ctor(DefaultEcs.World) `constructor`
Initialise a new instance of the [DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt; 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;') class with the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') on which to process the update. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [world](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World)-world 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.#ctor(DefaultEcs.World).world') is null. |

<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)'></a>
### #ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;TState&gt;) `constructor`
Initialise a new instance of the [DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt; 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;') class with the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') and [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') on which to process the update. |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)-runner'></a>runner | The [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') used to process the update in parallel if not null. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [world](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)-world 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;TState&gt;).world') is null. |

<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Dispose()'></a>
### Dispose() `method`
Does nothing.
<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_System-Span&lt;TComponent&gt;)'></a>
### Update(TState, System.Span&lt;TComponent&gt;) `method`
Update the given [TComponent](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-TComponent 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.TComponent') once.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_System-Span&lt;TComponent&gt;)-state'></a>state | The state to use. |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_System-Span&lt;TComponent&gt;)-components'></a>components | The [TComponent](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-TComponent 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.TComponent') to update. |

<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_TComponent)'></a>
### Update(TState, TComponent) `method`
Update the given [TComponent](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-TComponent 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.TComponent') once.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_TComponent)-state'></a>state | The state to use. |
| <a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-Update(TState-_TComponent)-component'></a>component | The [TComponent](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;-TComponent 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.TComponent') to update. |

<a name='DefaultEcs-System-ActionSystem&lt;T&gt;'></a>
## ActionSystem&lt;T&gt; `type`
Represents a class to set up easily a custom action as a system update.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-ActionSystem&lt;T&gt;-T'></a>T | The type of the object used as state to update the system. |

<a name='DefaultEcs-System-ActionSystem&lt;T&gt;--ctor(System-Action&lt;T&gt;)'></a>
### #ctor(System.Action&lt;T&gt;) `constructor`
Initialises a new instance of the [DefaultEcs.System.ActionSystem&lt;T&gt;](#DefaultEcs-System-ActionSystem&lt;T&gt; 'DefaultEcs.System.ActionSystem&lt;T&gt;') class with the given [System.Action`1](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ActionSystem&lt;T&gt;--ctor(System-Action&lt;T&gt;)-action'></a>action | The [System.Action`1](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1') to call as update. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [action](#DefaultEcs-System-ActionSystem&lt;T&gt;--ctor(System-Action&lt;T&gt;)-action 'DefaultEcs.System.ActionSystem&lt;T&gt;.#ctor(System.Action&lt;T&gt;).action') is null. |

<a name='DefaultEcs-System-ActionSystem&lt;T&gt;-Dispose()'></a>
### Dispose() `method`
Does nothing.
<a name='DefaultEcs-System-ActionSystem&lt;T&gt;-Update(T)'></a>
### Update(T) `method`
Updates the system once.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ActionSystem&lt;T&gt;-Update(T)-state'></a>state | The state to use. |

<a name='DefaultEcs-System-ComponentAttribute'></a>
## ComponentAttribute `type`
Represents the base attribute to declare how to build the inner [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of [DefaultEcs.System.AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;') when giving a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance.
<a name='DefaultEcs-System-ComponentAttribute-ComponentType'></a>
### ComponentType `field`
The type of the component.
<a name='DefaultEcs-System-ComponentAttribute-Include'></a>
### Include `field`
Whether the component type should be included or excluded.
<a name='DefaultEcs-System-ComponentAttribute--ctor(System-Type-_System-Boolean)'></a>
### #ctor(System.Type, System.Boolean) `constructor`
Initialize a new instance of the [DefaultEcs.System.ComponentAttribute](#DefaultEcs-System-ComponentAttribute 'DefaultEcs.System.ComponentAttribute') type.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ComponentAttribute--ctor(System-Type-_System-Boolean)-componentType'></a>componentType | The type of the component. |
| <a name='DefaultEcs-System-ComponentAttribute--ctor(System-Type-_System-Boolean)-include'></a>include | Whether the component type should be included or excluded. |

<a name='DefaultEcs-System-WithAttribute'></a>
## WithAttribute `type`
Represents a component type to include when building the inner [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of [DefaultEcs.System.AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;') when giving a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance.
<a name='DefaultEcs-System-WithAttribute--ctor(System-Type)'></a>
### #ctor(System.Type) `constructor`
Initialize a new instance of the [DefaultEcs.System.WithAttribute](#DefaultEcs-System-WithAttribute 'DefaultEcs.System.WithAttribute') type.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-WithAttribute--ctor(System-Type)-componentType'></a>componentType | The type of the component to include. |

<a name='DefaultEcs-System-WithoutAttribute'></a>
## WithoutAttribute `type`
Represents a component type to exclude when building the inner [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') of [DefaultEcs.System.AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;') when giving a [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') instance.
<a name='DefaultEcs-System-WithoutAttribute--ctor(System-Type)'></a>
### #ctor(System.Type) `constructor`
Initialize a new instance of the [DefaultEcs.System.WithoutAttribute](#DefaultEcs-System-WithoutAttribute 'DefaultEcs.System.WithoutAttribute') type.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-WithoutAttribute--ctor(System-Type)-componentType'></a>componentType | The type of the component to exclude. |

<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;'></a>
## AEntitySystem&lt;T&gt; `type`
Represents a base class to process updates on a given [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') instance.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-T'></a>T | The type of the object used as state to update the system. |

<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet)'></a>
### #ctor(DefaultEcs.EntitySet) `constructor`
Initialise a new instance of the [DefaultEcs.System.AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;') class with the given [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet)-set'></a>set | The [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') on which to process the update. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [set](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet)-set 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.EntitySet).set') is null. |

<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet-_DefaultEcs-System-SystemRunner&lt;T&gt;)'></a>
### #ctor(DefaultEcs.EntitySet, DefaultEcs.System.SystemRunner&lt;T&gt;) `constructor`
Initialise a new instance of the [DefaultEcs.System.AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;') class with the given [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') and [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet-_DefaultEcs-System-SystemRunner&lt;T&gt;)-set'></a>set | The [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') on which to process the update. |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet-_DefaultEcs-System-SystemRunner&lt;T&gt;)-runner'></a>runner | The [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') used to process the update in parallel if not null. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [set](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-EntitySet-_DefaultEcs-System-SystemRunner&lt;T&gt;)-set 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.EntitySet, DefaultEcs.System.SystemRunner&lt;T&gt;).set') is null. |

<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World)'></a>
### #ctor(DefaultEcs.World) `constructor`
Initialise a new instance of the [DefaultEcs.System.AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;') class with the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').<br/>To create the inner [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet'), [DefaultEcs.System.WithAttribute](#DefaultEcs-System-WithAttribute 'DefaultEcs.System.WithAttribute') and [DefaultEcs.System.WithoutAttribute](#DefaultEcs-System-WithoutAttribute 'DefaultEcs.System.WithoutAttribute') attributes will be used.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') from which to get the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances to process the update. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [world](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World)-world 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.World).world') is null. |

<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;T&gt;)'></a>
### #ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;T&gt;) `constructor`
Initialise a new instance of the [DefaultEcs.System.AEntitySystem&lt;T&gt;](#DefaultEcs-System-AEntitySystem&lt;T&gt; 'DefaultEcs.System.AEntitySystem&lt;T&gt;') class with the given [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World').<br/>To create the inner [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet'), [DefaultEcs.System.WithAttribute](#DefaultEcs-System-WithAttribute 'DefaultEcs.System.WithAttribute') and [DefaultEcs.System.WithoutAttribute](#DefaultEcs-System-WithoutAttribute 'DefaultEcs.System.WithoutAttribute') attributes will be used.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;T&gt;)-world'></a>world | The [DefaultEcs.World](#DefaultEcs-World 'DefaultEcs.World') from which to get the [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances to process the update. |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;T&gt;)-runner'></a>runner | The [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') used to process the update in parallel if not null. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') | [world](#DefaultEcs-System-AEntitySystem&lt;T&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;T&gt;)-world 'DefaultEcs.System.AEntitySystem&lt;T&gt;.#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;T&gt;).world') is null. |

<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-Dispose()'></a>
### Dispose() `method`
Disposes of the inner [DefaultEcs.EntitySet](#DefaultEcs-EntitySet 'DefaultEcs.EntitySet') instance.
<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_DefaultEcs-Entity)'></a>
### Update(T, DefaultEcs.Entity) `method`
Update the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instance once.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_DefaultEcs-Entity)-state'></a>state | The state to use. |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_DefaultEcs-Entity)-entity'></a>entity | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instance to update. |

<a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_System-ReadOnlySpan&lt;DefaultEcs-Entity&gt;)'></a>
### Update(T, System.ReadOnlySpan&lt;DefaultEcs.Entity&gt;) `method`
Update the given [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances once.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_System-ReadOnlySpan&lt;DefaultEcs-Entity&gt;)-state'></a>state | The state to use. |
| <a name='DefaultEcs-System-AEntitySystem&lt;T&gt;-Update(T-_System-ReadOnlySpan&lt;DefaultEcs-Entity&gt;)-entities'></a>entities | The [DefaultEcs.Entity](#DefaultEcs-Entity 'DefaultEcs.Entity') instances to update. |

<a name='DefaultEcs-System-ASystem&lt;T&gt;'></a>
## ASystem&lt;T&gt; `type`
Represents a base class to process updates, supporting a [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;'). Do not inherit from this class directly.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-ASystem&lt;T&gt;-T'></a>T | The type of the object used as state to update the system. |

<a name='DefaultEcs-System-ASystem&lt;T&gt;--ctor()'></a>
### #ctor() `constructor`
Initialise a new instance of the [DefaultEcs.System.ASystem&lt;T&gt;](#DefaultEcs-System-ASystem&lt;T&gt; 'DefaultEcs.System.ASystem&lt;T&gt;') class.
<a name='DefaultEcs-System-ASystem&lt;T&gt;--ctor(DefaultEcs-System-SystemRunner&lt;T&gt;)'></a>
### #ctor(DefaultEcs.System.SystemRunner&lt;T&gt;) `constructor`
Initialise a new instance of the [DefaultEcs.System.ASystem&lt;T&gt;](#DefaultEcs-System-ASystem&lt;T&gt; 'DefaultEcs.System.ASystem&lt;T&gt;') class with the given [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;').

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ASystem&lt;T&gt;--ctor(DefaultEcs-System-SystemRunner&lt;T&gt;)-runner'></a>runner | The [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') used to process the update in parallel if not null. |

<a name='DefaultEcs-System-ASystem&lt;T&gt;-Dispose()'></a>
### Dispose() `method`
Does nothing.
<a name='DefaultEcs-System-ASystem&lt;T&gt;-PostUpdate(T)'></a>
### PostUpdate(T) `method`
Performs a post-update treatment.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ASystem&lt;T&gt;-PostUpdate(T)-state'></a>state | The state to use. |

<a name='DefaultEcs-System-ASystem&lt;T&gt;-PreUpdate(T)'></a>
### PreUpdate(T) `method`
Performs a pre-update treatment.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ASystem&lt;T&gt;-PreUpdate(T)-state'></a>state | The state to use. |

<a name='DefaultEcs-System-ASystem&lt;T&gt;-Update(T)'></a>
### Update(T) `method`
Updates the system once.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ASystem&lt;T&gt;-Update(T)-state'></a>state | The state to use. |

<a name='DefaultEcs-System-ISystem&lt;T&gt;'></a>
## ISystem&lt;T&gt; `type`
Exposes a method to update a system.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-ISystem&lt;T&gt;-T'></a>T | The type of the object used as state to update the system. |

<a name='DefaultEcs-System-ISystem&lt;T&gt;-Update(T)'></a>
### Update(T) `method`
Updates the system once.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ISystem&lt;T&gt;-Update(T)-state'></a>state | The state to use. |

<a name='DefaultEcs-System-ParallelSystem&lt;T&gt;'></a>
## ParallelSystem&lt;T&gt; `type`
Represents a collection of [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') to update in parallel.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-ParallelSystem&lt;T&gt;-T'></a>T | The type of the object used as state to update the systems. |

<a name='DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;-_DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--)'></a>
### #ctor(DefaultEcs.System.ISystem&lt;T&gt;, DefaultEcs.System.SystemRunner&lt;T&gt;, DefaultEcs.System.ISystem&lt;T&gt;[]) `constructor`
Initialises a new instance of the [DefaultEcs.System.ParallelSystem&lt;T&gt;](#DefaultEcs-System-ParallelSystem&lt;T&gt; 'DefaultEcs.System.ParallelSystem&lt;T&gt;') class.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;-_DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--)-mainSystem'></a>mainSystem | The [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') instance to be updated on the calling thread. |
| <a name='DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;-_DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--)-runner'></a>runner | The [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') used to process the update in parallel if not null. |
| <a name='DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;-_DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--)-systems'></a>systems | The [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') instances. |

<a name='DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--)'></a>
### #ctor(DefaultEcs.System.SystemRunner&lt;T&gt;, DefaultEcs.System.ISystem&lt;T&gt;[]) `constructor`
Initialises a new instance of the [DefaultEcs.System.ParallelSystem&lt;T&gt;](#DefaultEcs-System-ParallelSystem&lt;T&gt; 'DefaultEcs.System.ParallelSystem&lt;T&gt;') class.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--)-runner'></a>runner | The [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') used to process the update in parallel if not null. |
| <a name='DefaultEcs-System-ParallelSystem&lt;T&gt;--ctor(DefaultEcs-System-SystemRunner&lt;T&gt;-_DefaultEcs-System-ISystem&lt;T&gt;--)-systems'></a>systems | The [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') instances. |

<a name='DefaultEcs-System-ParallelSystem&lt;T&gt;-Dispose()'></a>
### Dispose() `method`
Disposes all the inner [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') instances.
<a name='DefaultEcs-System-ParallelSystem&lt;T&gt;-PreUpdate(T)'></a>
### PreUpdate(T) `method`
Performs a pre-update treatment.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-ParallelSystem&lt;T&gt;-PreUpdate(T)-state'></a>state | The state to use. |

<a name='DefaultEcs-System-SequentialSystem&lt;T&gt;'></a>
## SequentialSystem&lt;T&gt; `type`
Represents a collection of [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') to update sequentially.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-SequentialSystem&lt;T&gt;-T'></a>T | The type of the object used as state to update the systems. |

<a name='DefaultEcs-System-SequentialSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;--)'></a>
### #ctor(DefaultEcs.System.ISystem&lt;T&gt;[]) `constructor`
Initialises a new instance of the [DefaultEcs.System.SequentialSystem&lt;T&gt;](#DefaultEcs-System-SequentialSystem&lt;T&gt; 'DefaultEcs.System.SequentialSystem&lt;T&gt;') class.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-SequentialSystem&lt;T&gt;--ctor(DefaultEcs-System-ISystem&lt;T&gt;--)-systems'></a>systems | The [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') instances. |

<a name='DefaultEcs-System-SequentialSystem&lt;T&gt;-Dispose()'></a>
### Dispose() `method`
Disposes all the inner [DefaultEcs.System.ISystem&lt;T&gt;](#DefaultEcs-System-ISystem&lt;T&gt; 'DefaultEcs.System.ISystem&lt;T&gt;') instances.
<a name='DefaultEcs-System-SequentialSystem&lt;T&gt;-Update(T)'></a>
### Update(T) `method`
Updates all the systems once sequentially.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-SequentialSystem&lt;T&gt;-Update(T)-state'></a>state | The state to use. |

<a name='DefaultEcs-System-SystemRunner&lt;T&gt;'></a>
## SystemRunner&lt;T&gt; `type`
Represents an helper object used to update a system in parallel.

| Generic type | Description |
| ------------ | ----------- |
| <a name='DefaultEcs-System-SystemRunner&lt;T&gt;-T'></a>T | The type of the object used as state to update the system. |

<a name='DefaultEcs-System-SystemRunner&lt;T&gt;--ctor(System-Int32)'></a>
### #ctor(System.Int32) `constructor`
Initialises a new instance of the [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') class.

| Parameter name | Description |
| -------------- | ----------- |
| <a name='DefaultEcs-System-SystemRunner&lt;T&gt;--ctor(System-Int32)-degreeOfParallelism'></a>degreeOfParallelism | The number of [System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task') instances used to update a system in parallel. |


| Exception type | Cause |
| -------------- | ----- |
| [System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException') | [degreeOfParallelism](#DefaultEcs-System-SystemRunner&lt;T&gt;--ctor(System-Int32)-degreeOfParallelism 'DefaultEcs.System.SystemRunner&lt;T&gt;.#ctor(System.Int32).degreeOfParallelism') cannot be inferior to one. |

<a name='DefaultEcs-System-SystemRunner&lt;T&gt;-Dispose()'></a>
### Dispose() `method`
Releases all the resources used by the current [DefaultEcs.System.SystemRunner&lt;T&gt;](#DefaultEcs-System-SystemRunner&lt;T&gt; 'DefaultEcs.System.SystemRunner&lt;T&gt;') instance.
