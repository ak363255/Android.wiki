Reactive programming concepts in android programming

Load into the flows
transform it 
and expose it to the views to display


why we use flow ?
  Analogy --> suppose panchu lives on a mountain
and panchu wants fresh water from the lake, he brought up 
the bucket and went to the lake and down again with water.
But some time lake is dry and panchu wasted time
walking up to the lake and find other sources of water.
After doing multiple times he realized it would be much 
better to create some kind of infrastructre.
So next time when he went up to the lake he install a pipe
and if he needs more water ,he checked lake is 
not dry and just open the tap.
Once he knows how to install the pipe he 
can combined multiple sources of water .


Instead of  requesting data,  we can observe it observing the
data is like installing pipes, and any update to source of data
will flow down  to the views automatically. 
You don't have to go the lake anymore.

We call this system that uses this patterns called
Reactive Patterns.
Because observers react automatically to the things in being
observed.
This is less prone to error and easier to manage.

Kotlin Flow<T> --> come with coroutine library


producer------------------->consumer

Creating Flow

Some library provide  data as a  flow eg:-
 DataStore,Retrofit,Room,WorkManager.flow

Flow builder

val latestMessage:Flow<List<Message>> = flow{

  while(true){
    val _userMessages = messageApi.fetchLatestMessages();
    emit(userMessages)//emit result to flow
    delay(refreshIntervalMs) //Suspends for some time
  }
}

Modify stream of Flows and transform it

val userMessages:Flow<MessageUiModel> = 
    _userMessages.latestMessages
    .map{userMessages ->
          userMessages.toUiModel() 
    }
    .filter{messageUiModel->

    }
    .catch{e->
         e.printStackTrace()

    }
 Collecting flows

collect is suspend block so it should be executed in being
Coroutine blocks

 userMessages.collect{messages->
      listAdapter.submitList(messages)
 }

 when we apply a terminal operator(collect) to flow
 then the flow is created and start emitting the value;

This is referred as cold flows.
LifeCycle aware alternatives.

Flow<T>.asLiveData():LiveData

LifeCycle.repeatOnLifecycle(state)
Flow<T>.flowWithLifeCycle(lifecycle,state)

lifecycleScope.launch{
  repeatOnLlifecycle(Lifecycle.State.STARTED){
    viewmodel.userMessages.collect{messages->
      listAdapter.submitList(messages)
    }
  }
}

when we need to launch multiple coroutine inside repeatOnLlifecycle

lifecycleScope.launch{
  repeatOnLlifecycle(Lifecycle.State.STARTED){
    launch{
      viewmodel.userMessages.collect{messages->
      listAdapter.submitList(messages)
    }
    launch{
      viewmodel.userMessages.collect{messages->
      listAdapter.submitList(messages)
    }
  }
}

when we have only one flows to collect we can use this.fetchLatestMessages
lifecycleScope.lauch{
  viewmodel._userMessages
           .flowWithLifeCycle(lifecycle,State.STARTED)
           .collect{messages->
               listAdapter.submitList(messages)
           }
}

















