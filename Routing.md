```csharp
var system = ActorSystem.Create("MySystem");

//create workers
system.ActorOf<Worker>("Worker1");
system.ActorOf<Worker>("Worker2");
system.ActorOf<Worker>("Worker3");
system.ActorOf<Worker>("Worker4");

//create the router using round robin strategy
var router = system.ActorOf(new Props().WithRouter(new RoundRobinGroup(
"user/Worker1", "user/Worker2", "user/Worker3", "user/Worker4")));

//pass messages via the router to the routees
for (int i = 0; i < 20; i++)
{
   router.Tell(i);
}
```

##Router types

###Broadcast

<img src="https://raw.githubusercontent.com/akkadotnet/akka.net/dev/documentation/images/routers/BroadcastRouter.png" height="300px">

###RoundRobin

<img src="https://raw.githubusercontent.com/akkadotnet/akka.net/dev/documentation/images/routers/RoundRobinRouter.png" height="300px">

###ConsistentHash

<img src="https://raw.githubusercontent.com/akkadotnet/akka.net/dev/documentation/images/routers/ConsistentHashRouter.png" height="300px">

###ScatterGatherFirstCompleted

<img src="https://raw.githubusercontent.com/akkadotnet/akka.net/dev/documentation/images/routers/ScatterGatherFirstCompletedRouter.png" height="300px">