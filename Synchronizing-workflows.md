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
     private readonly ActorRef _notifyStatus ;

     //TODO: don't use a counter incase of lost messages.
     //use a dict of actorref , bool for completion status per actor instead
     private int _jobCount; 
    
     public JobSynchronizer(ActorRef notifyStatus)
     {
          SetReceiveTimeout(TimeSpan.FromSeconds(5));
          _notifyStatus = notifyStatus ;
          Receive<SubTaskStarted>(_ => 
          {
             _jobCount ++;
             CheckAllDone();
          });
          Receive<SubTaskEnded>(_ =>
          {
             _jobCount --;
             CheckAllDone();
          });
          Receive<ReceiveTimeout>(_ =>
          {
              //kill timeout
              SetReceiveTimeout(null);
              //
              _notifyStatus.Tell(new TasksFailed());
          });
     }

     void CheckAllDone()
     {
         if(_jobCount == 0)
         {
             _notifyStatus.Tell(new TasksDone());
         }
     }
}
```