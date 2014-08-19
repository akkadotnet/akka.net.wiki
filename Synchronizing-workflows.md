# Synchronizing workflows

```csharp
public class JobStarted 
{
     public JobStarted () {}
}

public class JobEnded
{
     public JobEnded() {}
}

public class JobSynchronizer
{
     private readonly ActorRef _notifyAllDone;
    
}
```