## Hello World using the C# API
####Define a message:
```csharp
//Create an (immutable) message type that your actor will respond to
public class Greet
{
    public Greet(string who)
    {
        Who = who;
    }
    public string Who { get;private set; }
}
```

####Define your actor using the `UntypedActor` API
```csharp
//Create the actor class
public class GreetingActor : UntypedActor
{
    protected override void OnReceive(object message)
    {        
        message
            .Match()
            //this can be done with "if (message is Greet)" if you prefer
            .With<Greet>(m => Console.WriteLine("Hello {0}!", m.Who));
    }
}
```
####..or using the `TypedActor` API
```csharp
public class GreetingActor : TypedActor , IHandle<Greet>
{
    public void Handle(Greet greet)
    {
        Console.WriteLine("Hello {0}!", greet.Who);
    }
}
```


####Usage:
```csharp
//create a new actor system (a container for your actors)
var system = ActorSystem.Create("MySystem");
//create your actor and get a reference to it.
//this will be an "ActorRef", which is not a reference to the actual actor instance
//but rather a client or proxy to it
var greeter = system.ActorOf<GreetingActor>("greeter");
//send a message to the actor
greeter.Tell(new Greet("World"));
```
See also:
- [[Untyped actors]].
- [[Typed actors]].

## Hello World using the F# API

whitespace and arrows pew pew