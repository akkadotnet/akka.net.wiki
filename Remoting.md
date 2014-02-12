Remoting lets you communicate with actors across systems and over networks.

Server:
```csharp
var config = ConfigurationFactory.ParseString(@"
# we use real Akka Hocon notation configs
akka { 
    actor {
        #FQCN in .NET contains assembly name, thus we need to use quotes becuase of the comma
        provider = "Pigeon.Remote.RemoteActorRefProvider, Pigeon.Remote"
    }
    remote {
        #this is the host and port the ActorSystem will listen to for connections
        server {
            host : 127.0.0.1
            port : 8080
        }
    }
}
");

using (var system = ActorSystem.Create("MyServer",config,new RemoteExtension())) 
{
    Console.ReadLine();
}
```
Client:
```csharp
var system = ActorSystem.Create("MyClient");
//get a reference to the remote actor
var greeter = system.ActorSelection("akka.tcp://MyServer@localhost:8080/user/greeter");    
//send a message to the remote actor
greeter.Tell(new Greet { Who = "Roger" });
```