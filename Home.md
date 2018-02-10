# DefaultEcs

<table>
<tbody>
<tr>
<td><a href="#entity">Entity</a></td>
<td><a href="#componentremovedmessage\`1">ComponentRemovedMessage\`1</a></td>
</tr>
<tr>
<td><a href="#componentsettedmessage\`1">ComponentSettedMessage\`1</a></td>
<td><a href="#entitycleanedmessage">EntityCleanedMessage</a></td>
</tr>
<tr>
<td><a href="#entitycreatedmessage">EntityCreatedMessage</a></td>
<td><a href="#world">World</a></td>
</tr>
</tbody>
</table>


## Entity

Represents an item in the <a href="#world">World</a>. Only use <a href="#entity">Entity</a> generated from the <a href="#world.createentity">World.CreateEntity</a> method.

### Clean

Clean the current <a href="#entity">Entity</a> of all its components and a <a href="#message.entitycleanedmessage">Message.EntityCleanedMessage</a> message is published. The current <a href="#entity">Entity</a> should not be used again after calling this method.

*System.InvalidOperationException:* <a href="#entity">Entity</a> was not created from a <a href="#world">World</a>.

### Equals(other)

Indicates whether the current object is equal to another object of the same type.

| Name | Description |
| ---- | ----------- |
| other | *DefaultEcs.Entity*<br>An object to compare with this object. |

#### Returns

true if the current object is equal to the other parameter; otherwise, false.

### Get\`\`1

Gets the component of type T on the current <a href="#entity">Entity</a>.

#### Type Parameters

- T - The type of the component.

#### Returns

A reference to the component.

*System.InvalidOperationException:* <a href="#entity">Entity</a> was not created from a <a href="#world">World</a>.

*System.InvalidOperationException:* The type of component T has not been added to the current <a href="#entity">Entity</a><a href="#world">World</a> yet.

*System.IndexOutOfRangeException:* <a href="#entity">Entity</a> does not have a component of type T.

### Has\`\`1

Determines whether the current <a href="#entity">Entity</a> has a component of type T.

#### Type Parameters

- T - The type of the component.

#### Returns

true if the <a href="#entity">Entity</a> has a component of type T; otherwise, false.

*System.InvalidOperationException:* <a href="#entity">Entity</a> was not created from a <a href="#world">World</a>.

### Remove\`\`1

Removes the component of type T on the current <a href="#entity">Entity</a>. If current <a href="#entity">Entity</a> had a component of type T, a <a href="#message.componentremovedmessage\`1">Message.ComponentRemovedMessage\`1</a> message is published.

#### Type Parameters

- T - The type of the component.

*System.InvalidOperationException:* Entity was not created from a <a href="#world">World</a>.

### Set\`\`1(component)

Sets the value of the component of type T on the current <a href="#entity">Entity</a>. If current <a href="#entity">Entity</a> did not have a component of type T, a <a href="#message.componentsettedmessage\`1">Message.ComponentSettedMessage\`1</a> message is published.

#### Type Parameters

- T - The type of the component.

| Name | Description |
| ---- | ----------- |
| component | *\`\`0@*<br>The value of the component. |

*System.InvalidOperationException:* <a href="#entity">Entity</a> was not created from a <a href="#world">World</a>.

*System.InvalidOperationException:* Max number of component of type T reached.

*System.InvalidOperationException:* The type of component T has not been added to the current <a href="#entity">Entity</a><a href="#world">World</a> yet.

### SetSameAs\`\`1(reference)

Sets the value of the component of type T on the current Entity to the same instance of an other <a href="#entity">Entity</a>. If current <a href="#entity">Entity</a> did not have a component of type T, a <a href="#message.componentsettedmessage\`1">Message.ComponentSettedMessage\`1</a> message is published.

#### Type Parameters

- T - The type of the component.

| Name | Description |
| ---- | ----------- |
| reference | *DefaultEcs.Entity@*<br>The other <a href="#entity">Entity</a> used as reference. |

*System.InvalidOperationException:* <a href="#entity">Entity</a> was not created from a <a href="#world">World</a>.

*System.InvalidOperationException:* Reference <a href="#entity">Entity</a> comes from a different <a href="#world">World</a>.

*System.InvalidOperationException:* Reference <a href="#entity">Entity</a> does not have a component of type T.


## ComponentRemovedMessage\`1

Message sent when the component of type T is removed from an <a href="#defaultecs.entity">DefaultEcs.Entity</a>.

#### Type Parameters

- T - The type of the component.

### Entity

The <a href="#defaultecs.entity">DefaultEcs.Entity</a> from which the component was removed.


## ComponentSettedMessage\`1

Message sent when the component of type T is setted on an <a href="#defaultecs.entity">DefaultEcs.Entity</a>.

#### Type Parameters

- T - The type of the component.

### Entity

The <a href="#defaultecs.entity">DefaultEcs.Entity</a> on which the component was setted.


## EntityCleanedMessage

Message sent when an <a href="#defaultecs.entity">DefaultEcs.Entity</a> is cleaned up.

### Entity

The <a href="#defaultecs.entity">DefaultEcs.Entity</a> cleaned up.


## EntityCreatedMessage

Message sent when an <a href="#defaultecs.entity">DefaultEcs.Entity</a> is created.

### Entity

The <a href="#defaultecs.entity">DefaultEcs.Entity</a> created.


## World

Represents a item use to create and manage <a href="#entity">Entity</a> objects.

### Constructor(maxEntityCount)

Initializes a new instance of the <a href="#world">World</a> class.

| Name | Description |
| ---- | ----------- |
| maxEntityCount | *System.Int32*<br>The maximum number of <a href="#entity">Entity</a> that can exist in this <a href="#world">World</a>. |

### AddComponentType\`\`1(maxComponentCount)

Sets up the current <a href="#world">World</a> to handle component of type T.

#### Type Parameters

- T - The type of component.

| Name | Description |
| ---- | ----------- |
| maxComponentCount | *System.Int32*<br>The maximum number of component of type T that can exist in this <a href="#world">World</a>. |

*System.ArgumentException:* maxComponentCount can not be negative.

*System.InvalidOperationException:* This component type has already been added.

### CreateEntity

Creates a new instance of the <a href="#entity">Entity</a> struct.

#### Returns

The created <a href="#entity">Entity</a>.

*System.InvalidOperationException:* Max number of <a href="#entity">Entity</a> reached.

### Dispose

Cleans up all the components of existing <a href="#entity">Entity</a>. The current <a href="#world">World</a>, all <a href="#entity">Entity</a> and <a href="#aentityset">AEntitySet</a> created from this instance, should not be used again after calling this method.

### GetAllComponents\`\`1

Gets all the component of a given type T.

#### Type Parameters

- T - The type of component.

#### Returns

A <a href="#system.span\`1">System.Span\`1</a> pointing directly to the component values to edit them.

*System.InvalidOperationException:* The type of component T has not been added to the current <a href="#world">World</a> yet.

### Publish\`\`1(arg)

Publishes a T object.

#### Type Parameters

- T - The type of the object to publish.

| Name | Description |
| ---- | ----------- |
| arg | *\`\`0@*<br>The object to publish. |

### Subscribe\`\`1(action)

Subscribes an <a href="#system.action\`1">System.Action\`1</a> to be called back when a T object is published.

#### Type Parameters

- T - The type of the object to be called back with.

| Name | Description |
| ---- | ----------- |
| action | *System.Action{\`\`0}*<br>The delegate to be called back. |
