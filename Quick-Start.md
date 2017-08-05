SimpleEventSourcing enables you to create event sourced applications with ddd, event-streams and read-models.

# Events
Events describe **what happened in your domain**. I.e. `CustomerRegistered`, `CustomerAddressTypoFixed`, `CustomerMoved`,...

Your events must be **marked** with the **`IEvent` interface**.

```csharp
[Versioned("ArticleCreated", 0)]
public class ArticleCreated : IEvent
{
    public string Articlenumber { get; private set; }
    public string Description { get; private set; }
    public DateTime DateTime { get; private set; }
    
    public ArticleCreated(
        string id,
        string articlenumber,
        string description,
        DateTime dateTime)
    {
        Id = id;
        Articlenumber = articlenumber;
        Description = description;
        DateTime = dateTime;
    }
}
```

- `Versioned["<identifier>", <Version>]`  
Attribute used to make events **refactorable** and **evolveable**.
With this in place you can **move to different namespaces/assemblies and/or rename** the event class without having to worry about old events not getting deserialized anymore.
- Event Name  
**Past tense** because it already happened and can't be changed ("it's part of the immutable past")
- Properties  
Contain the data neccessary to describe the change expressed by the event at hand.  
Public are ***only* getters, not setters**, because of the immutable nature of events.  
Tip: always save the **date and time** an event happend.  
- 

# Aggregate-Roots
Aggregate-roots' responsibility is to **keep its state consistent** - at all times!
It **guards its state** by just letting actions (aka "commands") happen, if and only if they are allowed in the current state. I.e. an deactivated article cannot be put into a shopping cart.

In SimpleEventSourcing the aggregate-roots really **only contain the logic** to
- **check** if action is possible
- **raise an event** if action is possible and action was carried out

Aggregates must implement **`IAggregateRoot` interface**. For ease of use you can just inherit from `AggregateRoot<TState, TKey>`
- `TState`  
The current state of your aggregate
- `TKey`  
The type of your **aggregate-root key**, i.e. `Guid`, `string`, `int` or a **custom type like `ArticleId`**

Here's an example of a simple aggregate-root:

```csharp
public class Article : AggregateRoot<ArticleState, ArticleId>
{
    public Article() : base(Enumerable.Empty<IEvent>()) { }

    public Article(ArticleId id, Articlenumber articlenumber, string description)
        : base(new ArticleCreated(id, articlenumber, description, DateTime.UtcNow))
    {

    }

    public void ChangeArticlenumber(Articlenumber articlenumber)
    {
        RaiseEvent(new ArticleArticlenumberChanged(Id, articlenumber, DateTime.UtcNow));
    }
}
```

## Constructor
The **constructor** of `AggregateRoot<,>` accepts either 
- **_one_ event** or 
- a **_list_ of events**  
Moreover it supports an **optional initial state**.

You can use the overload with one event to **pass** the **creation-event** (as seen in the example above).  
Providing an **initial state** could come handy later by the time **snapshots** get supported.

## RaiseEvent
`RaiseEvent` is used to add a **_new_ event** to the events to be **saved _later_ on**. It adds the event to a **list of _uncommitted_ events**. By **saving the aggregate-root these events get added permanently** in the write-model.

## Child-Entities
TODO: Describe support for child-entities.

# States
States hold the **current calculated state** of an entity or projection. A state gets populated by **passing a series of relevant events** into it one after another in **chronological order**.

Here an example of a state for an aggregate-root:
```csharp
public class ArticleState : AggregateRootState<ArticleState, ArticleId>
{
    public string Articlenumber { get; private set; }
    public bool Active { get; private set; }
    public string Description { get; private set; }

    public ArticleState() { }
    public ArticleState(ArticleState state)
        : base(state)
    {
        Articlenumber = state.Articlenumber;
        Active = state.Active;
        Description = state.Description;
    }

    public ArticleState Apply(ArticleCreated @event)
    {
        var s = new ArticleState(this);
        s.StreamName = @event.Id;
        s.Articlenumber = @event.Articlenumber;
        s.Description = @event.Description;
        s.Active = true;

        return s;
    }

    public override object ConvertFromStreamName(Type tkey, string streamName)
    {
        return new ArticleId(streamName);
    }

    public override string ConvertToStreamName(Type tkey, object id)
    {
        return ((ArticleId)id).Value;
    }
}

```

- `AggregateRootState<<type of current state>, <type of aggregate-root key>>`  
A state for an aggregate-root inherits from `AggregateRootState<,>`.
- Apply(<type of event> @event)  
A state can implement any number of handlers for events. Such event handlers are resolved at runtime, no need to register them explicitly.  
The return-value can be **either `void` or the _type of the current state_**. Returning a **_new_ state** of the same type but with the new changes **underlines the immutability** of a state. If you choose to return `void` it **works**, **but the immutable nature of such a state is lost**.

# Projections
TODO: describe support for projections

## Transient vs. Persistent Projections
TODO: describe support for both and the difference between them
