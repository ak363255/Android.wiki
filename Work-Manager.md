 Work Manager in Android.


 The recommendation solution for long running work on Android
 is WorkManger.

 Work Manager Basics:

 Work manager is an android API that lets you to schedule
 long running task reliably. 
 Using work manager we can:
 -->Schedule tasks with constraints
 ---> Chain work requests


Previously there are different job scheduling API,
Some of these API's only worked on specific Android 
versions or if google play services were installed.

Work manager work with all android versions since Ice Cream 
Snadwich regardless of whether goggle play services is 
installed.

we can schedule task based on certained constraints and tasks only run 
if constaints are meet.

We can also chain work request, so that work runs sequentially.


For work manager we focus mainly for two class.

1. Worker Class
2. Work Request class

Worker class is class where we defined the work we want to 
perform in the background.

we do so by creating our own worker class and override 
doWork() method.
This mehtod run Asynchronously on background thread.
It means it does not block the user from interactiing with the app. 

doWork method eventually return Result to know wheter work 
is successfull or not. 

We can also include an output to the result as a part of the result. 

these result function are overloaded. 
It acceptes work manager data object, data object serve 
as a structured key value storage, that we can pass around. 


The easies way of create data objects 

workOf("key","value") by using workOf extension function. 

There is an hard upper limit of how many bytes we can pass 

around the data objects. 


When we chain task output of first will be available as a input 
to the second tasks. 

Once we defined the work what we need to do, we need 
to actually scheduled it with work Manager by using work Request. 

The workManager Service is responsible for scheduling for
all the work request. 

Work request class allow us to define how and when we want 
our work to be executed. 

Get work Manager Instance. 
workManager:WorkManager = WorkManager.getInstance(application)



Create one time work request 

val oneTimeWorkRequest = OneTimeWorkRequest<WorkerClass>
                         .setInputData(createInputData())
                        .addTag("")

        workManager.beginWith(oneTimeWorkRequest).enque() 


    Work manager also help us to run task periodically, 
     for eg:- download data after every 24 hours, to do this use 
     periodically work request. 

Chain work request . 

val workOne = OneTimeWorkRequest<WorkerClass>()
              .setInputData(createInputData())
              .addTag("")

val workTwo = OneTimeWorkRequest.from(WorkerClass::class.java)

workermanager.beginWith(workOne).then(workTwo).enquee()

To ensure that we schedule work that is unique we can use beginUnique api. 
instead of begin with 

workManager.beginUniqueWork(
                       UNIQUE_TAG,
                       ExistingWorkPolicy.KEEP,
                       workOne).then(workTwo).enquee()


For the last work we need to know the work has finised running 

we can do that by getting a live data tha holds a list of 
 work Info. 

 WorkInfo let us know the status of work info. 
 whether it is blocked, cancelled, enqueed, failed or running,succeed. 


We can get the work info by three different ways. 
1. Using the unique Id of a work Request . 

2.) Using work request unique chaining
3.) Using the tag of a name of a work request that we add. 


val outPutworkInfoItems:LiveData<List<WorkInfo>> = 
          workManager.getWorkInfoByTagLiveData(TAG_OUTPUT)



our next goal is to show a loading indicator when work is running. 

So in our activity class we should observe outPutworkInfoItems live data. 

private fun  workInfoObserver():Observer<List<WorkInfo>>{
   return Observer{listOfWorkInfo->

     if(listOfWorkInfo.isNullOrEmpty()){
      return@Observer
     }
     val workInfo = listOfWorkInfo[0]
     if(workInfo.state.isFinished){
          showWorkFinished()
     }else{
       showLoadingIndicator()
     }

   }
}

