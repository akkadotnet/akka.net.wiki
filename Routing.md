

```csharp
using (var system = ActorSystem.Create("MySystem"))
{
    system.ActorOf<Worker>("Worker1");
    system.ActorOf<Worker>("Worker2");
    system.ActorOf<Worker>("Worker3");
    system.ActorOf<Worker>("Worker4");

    var actor = system.ActorOf(new Props().WithRouter(new RoundRobinGroup("user/Worker1", "user/Worker2", "user/Worker3", "user/Worker4")));

    for (int i = 0; i < 20; i++)
    {
        actor.Tell(i);
    }

}
```