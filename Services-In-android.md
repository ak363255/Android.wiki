Services in android

Application component that executes tasks in background
     Some run on UI thread, some on seperate background thread.
     All services are disconnected from the user interface.
     Don't have to worry about configuration changes.
     Communicate with Ui with broadcast messages.

   Types of Service

**Scheduled Service**   **Started Service **  ** Bound Service**   **Intent Service**
  Started by           Started by        Started by      Started by
 
  Job Schedular      Android component       Android component    Android component


Scheuled Service

Introduced in API 21 i.e Android 5.0
 . Can't be used for below API 21 
. To run or execute a task
   . based on certain specified conditions
   . not at specific time
. Replacement of Alarm manager
   . As it was time specific not condition specific
. Examples
  . Sync data with server only when connected to wifi
  . Start downloading the file only when device plugged in


Started Service

Started by android component(Activity/Receiver/Provider/Service)
  .startService()
. When started , can run in background indefinitely
  .Even when the component that started it is also destroyed.
.Performs a single operation
.By default , does not return anything back to caller
  . use result receiver, broadcastreciver or bound service instead
.Should call stop self() or stop service() after the task is finished

Bound Service

Started by android component(Activity/Reciver/Provider/Service)
   .StartService()

. Exists as long as there is at least one component bound to it
  . when all the calling components are destroyed , the service is 
also destroyed.

. Continously interact with calling component.
.by default it has mechanism to result result back to caller

Intent Service

. Started by android component
  .startService()

.Used to accomplish a single long running task
 .Run on its seperate background thread
 . destroyed when the task finishes.

.Broadcast Receiver is used to communicated with ui.


Creating a Started Service


Subclass--> Service
Override some methods
  . onStartCommand()
     .Should be overriden for started service.
     . Once excecuted, the service will run either stopself() or stopService()
  . onBind()
    . Always required
     . For a started service ,return null.


Services in android

It is one of the four components in android, services are used to do long running task on background threads
Services has its own life cycle, it is disconnected from ui interfaces.

Types of services

1.Scheduled services
2.Started services
3.Intent services
4.Bound services

Scheduled services---> started by job Schedular, it is introduced in api level 21. 
                       job schedular does not supported by api level below 21
                        we can start a job based on some conditions or constraints.

Started service --> started by android component, by default started services run on
                    ui thread. it does not stop automatically after  finished its task
                    we can interact started services with Ui interfaces using Result Receiver
                    or Broadcast manager.

Intent service----> started by android component, by default started services run on background 
                   thread, intent service stops automatically after  finished its task.
                   we can interact intent started services with ui interfaces using Result receiver
                  or Broadcast manager.

Bound service --> started by android component, by default bound services run on ___ thread
                  bound services runs until atleast one component should be attached to bound
                  services, if there is no component attaches to bound services, bound services will
                 be destroyed.












