Remoting lets you communicate with actors across systems and over networks.

Server:
```csharp
var config = ConfigurationFactory.ParseString(@"
akka {
    actor {
        provider = ""Akka.Remote.RemoteActorRefProvider, Akka.Remote""
    }

    remote {
        #this is the new upcoming remoting support, which enables multiple transports
        tcp-transport {
            port = 8080
            hostname = localhost
        }
    }
}
");

using (ActorSystem system = ActorSystem.Create("MyServer", config))
{
    system.ActorOf<GreetingActor>("greeter");
    Console.ReadKey();
}

```
Client:
```csharp
var config = ConfigurationFactory.ParseString(@"
akka {
    actor {
        provider = ""Akka.Remote.RemoteActorRefProvider, Akka.Remote""
    }
} 
");

using(var system = ActorSystem.Create("MyClient", config))
{
    //get a reference to the remote actor
    var greeter = system.ActorSelection("akka.tcp://MyServer@localhost:8080/user/greeter");    
    //send a message to the remote actor
    greeter.Tell(new Greet { Who = "Roger" });

    Console.ReadLine();
}
```