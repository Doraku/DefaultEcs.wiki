### [DefaultEcs](./Home.md 'Home')
# DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;TState&gt;) 'method'
<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)'></a>
### #ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;TState&gt;) `method`
Initialise a new instance of the [DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;](./DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;.md 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;') class with the given [DefaultEcs.World](./DefaultEcs-World.md 'DefaultEcs.World') and [DefaultEcs.System.SystemRunner&lt;T&gt;](./DefaultEcs-System-SystemRunner&lt;T&gt;.md 'DefaultEcs.System.SystemRunner&lt;T&gt;').
### Parameters
<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)-world'></a>
'** world **'
The [DefaultEcs.World](./DefaultEcs-World.md 'DefaultEcs.World') on which to process the update.
<a name='DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)-runner'></a>
'** runner **'
The [DefaultEcs.System.SystemRunner&lt;T&gt;](./DefaultEcs-System-SystemRunner&lt;T&gt;.md 'DefaultEcs.System.SystemRunner&lt;T&gt;') used to process the update in parallel if not null.
### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')
[world](#DefaultEcs-System-AComponentSystem&lt;TState-_TComponent&gt;--ctor(DefaultEcs-World-_DefaultEcs-System-SystemRunner&lt;TState&gt;)-world 'DefaultEcs.System.AComponentSystem&lt;TState, TComponent&gt;.#ctor(DefaultEcs.World, DefaultEcs.System.SystemRunner&lt;TState&gt;).world') is null.
