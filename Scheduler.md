For more info see real Akka's documentation:
http://doc.akka.io/docs/akka/snapshot/java/scheduler.html

```csharp
var system = ActorSystem.Create("MySystem");
var someActor = system.ActorOf<SomeActor>("someActor");
var someMessage = new SomeMessage() {...};
system.Scheduler.Schedule(TimeSpan.FromSeconds(0),TimeSpan.FromSeconds(5),someActor, someMessage);
```

The above example will schedule "someMessage" to be sent to "someActor" every 5 seconds.
