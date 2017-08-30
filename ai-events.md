# AI Events

The solution for making events for AIs available is done with the help of the **Observer Design Pattern**. The core classes are found in the namespace BRO.AI.Framework.Events. This part of the technical documentation describes the flow of events and how new events are implemented.

## Event Manager

The singleton instance of the EventManager class is in charge of distributing events to the observers (i.e. subscribers). Observers are of type [AIEventListener](api-reference#aieventlistener) and are referenced inside a list. As soon as events are raised, by calling the **Raise(AIEvent)**, all observers get notified. Observers are added by invoking **AddListener(AIEventListener)** and are removed using **RemoveListener(AIEventListener)**.

## Event Classes

AI concerned events are supposed to be of the type **AIEvent**. An instance of an AIEvent, which is instantiated by a blank constructor, may provide public properties for distributing information along with the invocation of the event. Calling the AIEvent's Send() function triggers the event, which is then getting invoked on the subscribed observers. The csharp file **EventClasses.cs** contains currently all available event types. This is an example for implementing an AIEvent class:

```csharp
public class MatchDoneEvent : AIEvent
{
    public int Winner
    {
        get; set;
    }
}
```

## IInitAI Interface

The [AIEventListener](api-reference#aieventlistener) class inherits [AIBehaviour](api-reference#aibehaviour) which derives from the interface **IInitAI**. This interface requires to implement the function **Init()**. Init() is used to meet some important preconditions to ease the usage of [AIEventListener](api-reference#aieventlistener) classes. It is in charge of initializing member fields and to be added as observer to the available events. This way the AI developer does not have to add an event observer himself. He can directly focus on implementing AI logics.

```csharp
public override void Init()
{
    base.Init();
    EventManager.Instance.AddListener(this);
}
```

## Flow of Events

![Flow of Events](images/technical/eventFlow.png "Flow of Events")

## Adding a new Event

An event is added by first defining an AIEvent class. For example this class definition can be added to the file **EventClasses.cs**:

```csharp
public class BeastSpawnedEvent : AIEvent
{
    public Beast Beast
    {
        get; set;
    }
}
```

After that, the AIEventListener class has to be extended by overloading the OnEvent() function using the new event class:

```csharp
public virtual void OnEvent(BeastSpawnedEvent e)
{

}
```

The if-statement inside the EventManager's Raise(AIEvent) function has to be adjusted next:

```csharp
else if (ev.GetType() == typeof(BeastSpawnedEvent))
{
    observer.OnEvent((BeastSpawnedEvent)ev);
}
```

The final step is to send the event within the gameplay code. The portrayed event could be fired inside the GameController class within the function DelayLaunchInitialEntities():

```csharp
// spawn Beast
m_beast = BoltNetwork.Instantiate(BoltPrefabs.Beast, new Vector3(0, 0.5f, 0), Quaternion.identity);
m_beastBehavior = m_beast.GetComponent<BeastBehavior>();
state.beastEntity = m_beast.GetComponent<BoltEntity>();
// raise AI Event
var aiEvent = new BeastSpawnedEvent();
aiEvent.Beast = new Beast(...);
aiEvent.Send();
```

To actually make use of this event, the to be implemented AIEventListener class has to override the related virtual function.