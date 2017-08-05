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
Aggregate-roots' responsibility is to keep its state consistent - at all times!
It guards its state by just letting actions (aka "commands") happen, if and only if they are allowed in the current state. I.e. an deactivated article cannot be put into a shopping cart.

In SimpleEventSourcing the aggregate-roots really only contain the logic to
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

    public Article(ArticleId id, Articlenumber articlenumber, string description, Money price)
        : base(new ArticleCreated(id, articlenumber, description, price, DateTime.UtcNow))
    {

    }

    public void ChangeArticlenumber(Articlenumber articlenumber)
    {
        RaiseEvent(new ArticleArticlenumberChanged(Id, articlenumber, DateTime.UtcNow));
    }
}
```