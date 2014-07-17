Akka.NET uses the same HOCON notation configuration files as real Akka does.

##HOCON Configuration
####Example config
```javascript
akka {
    actor {
        default-dispatcher.throughput = 20
    }
    remote {
          helios.tcp {
              transport-class = 
                "Akka.Remote.Transport.Helios.HeliosTcpTransport, Akka.Remote"
              transport-protocol = tcp
              port = 8091
              hostname = "127.0.0.1"
          }
    }
}
```

####Using hardcoded HOCON config in C# API
```csharp
var config = ConfigurationFactory.ParseString(@"
akka.remote.helios.tcp {
              transport-class = 
           ""Akka.Remote.Transport.Helios.HeliosTcpTransport, Akka.Remote""
              transport-protocol = tcp
              port = 8091
              hostname = ""127.0.0.1""
          }");

var system = ActorSystem.Create("Mysystem",config);
```

###Using a .NET config file:

>**WARNING:**<br/>
Be extra careful when copying the configuration from hardcoded strings. Be on alert for double quotation marks, which may cause failures during ActorSystem creation.

####Example:

The below string in the .config file is incorrect.
```
provider = ""Akka.Remote.RemoteActorRefProvider, Akka.Remote""
```

This is the correct form.
```
provider = "Akka.Remote.RemoteActorRefProvider, Akka.Remote"
```

####App.config
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="akka" type="Akka.Configuration.Hocon.AkkaConfigurationSection, Akka" />
  </configSections>

  <akka>
    <hocon>
      <![CDATA[
          akka {
            log-config-on-start = off
            stdout-loglevel = INFO
            loglevel = ERROR
            actor {
              provider = "Akka.Remote.RemoteActorRefProvider, Akka.Remote"
              debug {
                  receive = on
                  autoreceive = on
                  lifecycle = on
                  event-stream = on
                  unhandled = on
              }
            }
            remote {
              #this is the new upcoming remoting support, which enables multiple transports
              helios.tcp {
                  transport-class = "Akka.Remote.Transport.Helios.HeliosTcpTransport, Akka.Remote"
                  #applied-adapters = []
                  transport-protocol = tcp
                  port = 8091
                  hostname = "127.0.0.1"
              }
            log-remote-lifecycle-events = INFO
          }
      ]]>
    </hocon>
  </akka>
</configuration>
```
We can now use the ConfigurationManager to retrieve the "akka" section and use it's AkkaConfig property,
which contains the configuration in a form that is used by the ActorSystem.
```csharp
var section = (AkkaConfigurationSection)ConfigurationManager.GetSection("akka");
var system = ActorSystem.Create("Mysystem", section.AkkaConfig);
```
