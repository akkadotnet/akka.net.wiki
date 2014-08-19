# Synchronizing workflows

```csharp

//add whatever contextual information necessary for
//jobs in these classes
public class SubTaskStarted {}
public class SubTaskEnded {}
public class TasksDone {} 
public class TasksFailed {} 

public class JobSynchronizer
{
     private readonly ActorRef _notifyAllDone;
     private int _jobCount;
    
     public JobSynchronizer(ActorRef notifyAllDone)
     {
          SetReceiveTimeout(TimeSpan.FromSeconds(5));
          _notifyAllDone = notifyAllDone;
          Receive<SubTaskStarted>(_ => 
          {
             _jobCount ++;
          });
          Receive<SubTaskEnded>(_ =>
          {
             _jobCount --;
          });
          Receive<ReceiveTimeout>(_ =>
          {
          });
     }

     void CheckAllDone()
     {
         if(_jobCount == 0)
         {
             notifyAllDone.Tell(new AllDone());
         }
     }
}
```