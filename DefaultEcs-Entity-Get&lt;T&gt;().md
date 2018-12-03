### [DefaultEcs](./Home.md 'Home')
# DefaultEcs.Entity.Get&lt;T&gt;() 'method'
<a name='DefaultEcs-Entity-Get&lt;T&gt;()'></a>
### Get&lt;T&gt;() `method`
Gets the component of type [T](#DefaultEcs-Entity-Get&lt;T&gt;()-T 'DefaultEcs.Entity.Get&lt;T&gt;().T') on the current [DefaultEcs.Entity](./DefaultEcs-Entity.md 'DefaultEcs.Entity').
### Type parameters
<a name='DefaultEcs-Entity-Get&lt;T&gt;()-T'></a>
'** T **'
The type of the component.

|   |   |
| - | - |
| **Returns** | A reference to the component. |

### Exceptions
[System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception')
[DefaultEcs.Entity](./DefaultEcs-Entity.md 'DefaultEcs.Entity') was not created from a [DefaultEcs.World](./DefaultEcs-World.md 'DefaultEcs.World') or does not have a component of type [T](#DefaultEcs-Entity-Get&lt;T&gt;()-T 'DefaultEcs.Entity.Get&lt;T&gt;().T').
