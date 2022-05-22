Jetpack compose



What is jetpack compse?
 Compose is runtime declartive UI toolkit
 It is 100% written in kotlin and require
 kotlin compiler plugin
 Build by android ui toolkit team

 Unbundled from OS and it is open source
 we can go look at the source code;

 declartive runtime UI
   why do we need compiler plugin for this;


   Declartive


what do we mean by declartive


  Declartive vs Imperative

  Lets take an example supoose we have an
   envelope and a card if we have messages and
   a badge if we have unread messages and a fire symbol
   if unread messages is greater than 99;

   How would you implement this in imperative way?

   fun updateCount(count:Int){
        if(count >0 && !hasBadge()){
          addBadge()
        }else if(count ==0 && hasBadge()){
          removeBadge();
        }
        if(count>99 && !hasFire()){
          addFire();
          setBadgeText("99+")
        }else if(count <=99 && hasFire()){
          removeFire()
        }
        if(count >0 && !hasPaper()){
          addPaper();
        }else if(count ==0 && hasPaper()){
          removePaper()
        }

   }

   It will something look like this that is just pseudocode;

   If you do in imperative system you write a function 
   that takes new count and what it does is it looks at 
   the current state of the UI and check what is was that is 
   what it should be and make some changes as result 
   of this and actually you have to go all these different
   cases adding and removing and updating all the things
   So this looks fairly simple but in reality it might be
   more complex

   Doing same thing in Declartive language 

   fun BadgeEnvelope(count:Int){
     Envelope(fire = count >99, paper = count >0){
       if(count>0){
         Badge(text = "$count")
       }
     }
   }

  The idea here is just like a function thats receive a count
   we only look at the current state of the UI


   You want to describe your ui should look Like
   right now for any value;
   So we write code that is independent of previous
   state and it handles all of the states.


   @composable fun 

   -- "positional Memoization"
   -- "Recomposition"


   What is positional Memoization ?
     
     @composable
     fun counter(){

      val count = state{0};
      Button(
        text = "count :${count.value}"
        onPress = {count.value :=1}
        )
     }

Lets see what compiler does when it runs

add synthetic composer $composer:Composer and a $key:Int
$key unique identifier for that call site.
fun Counter($composer:Composer,$key:Int){
  $composer.start($key)
  val count = state($composer,123){0}
  Button(
       $composer:Composer,
       456,
       text = "count:${count.value}",
       onPress = {count.value +=1}
    )
  $composer.end()

}

Utilize this to create positiona Memoization
  caching the resutl of the function based on given
  data.

Remember fun structure
  @composable
  fun <T>remember(vararg inputs:Any?,calculation:()->T):T

  @Composable

  val x = remember{Math.random()}

  @Model 
  class State<T>(var value:T)
  @Composeable
  fun <T> state(initial:()->T) = remember{State(initial())}

  state fun is just a wrapper utitlity method over remember
  we are just remebering the allocation of state instance;

  
  Recomposition

  Compose function has the abilty to reinvoke themselves;

   @Composeable
   fun counter(){

    val count  = state{0}//auto subscribe to this compose
    //@Model
    //it return class State<T>{
       val value :T
    // }
       //it return state object that is annonated
       // with @Model
     
     //class that is annonated with @Model
// it is a special class. where compose can read 
//and write the property of that class.



   }

   @Composeable
   fun Messages (liveMsgs:LiveData<MessageData>){
    val msgs = liveMsgs.observe()//automatically subscribe this compose
    for(msg in msgs){
      Message(msg)
    }
   }


implementation of observe Function
 
 @Composeable
 fun  <T> LiveData<T>.observe():T{
  val result = state{value}
  onCommit(this){
    val observer = Observer{
      result.value = it
    }
    observeForever(observer)
    onDispose{removeObserver(observer)}
  }
  return result.value
 }



 

Jepack compose gotchas

1. Something to remember

Find what is the problem with this code ?

@Composable

fun ContactList(
   contacts:List<Contact>,
 comparator :Comparator<Contact>,
modifier:Modifier = Modifier
){
   LazyColumn(
       modifier
){

   items(contacts.sortedWith(comparator)){contact->
    ......
}

}
  
}

List will be resorted with recomposition every time

LazyColumn recompose every time when a row appear in the screen 
because when a new row appears LazyColumn composition scope is invalidated and recompose
Because our sort is inside the lazyColumn scope it will resorted on every recomposition.

We can use remember function to cache expensive operations and ensure only run when they neded.


2.Key Piece

Define a key in lazyColumn by default use position as a key
This can be very bad performance when items moves in the list, every item after it will also be 
recompose

Use the key parameter to provide a unique key for each item.


3.Deriveing change

Q, Designer ask to add a button to move top of the list when list is being scrolled down.

We can do this easily by reading LazyListState of firstVisibleIndex and based on that we will
hide or show the button.

But there is catch because lazy list update its LazyListState on every frame of every 
scroll and we reading LazyListState we are introducing large amount of recomposition 
that we don’t we need.

For the show button we only need firstVisbleItemIndex changes from to 0


compose provide a fun deriveStateOf() will take care of frequently changing list state.
 And buffer those changes to only the ones we need.


4. Procrastination

Designer ask to continously animate the background color between cyan and magenta.
 This can be done easily

val color by animateColorBetween( Color.Cyan,Color.Magenta)
Box(Modifier.fillmaxSize().background(color))

Here we ask compose to do much more work than necessary.

First lets understand how compose works.

Composition has three primary phases
1. Compositoin
2. Layout
3. Draw

In the first phase of composition composables function are executed.

This phase creates and updates the content of our application.


In the second phase in layout --> Compositon defined by composables is measured 
and place where it will appear on the screen.

In the third phase actual graphic instruction are issued to draw the content to the canvas.

These three phases are repeated on every frame, if the data does not changes one more phases can
be skipped.

Since in our case color is changes in every frame composition will occur with every frame.

We are only drawing the background on boxes it would be nice to redraw the box in the new color
and skipping the composition and layout phases together.

Defer reading state untill you need it.

Val color by animateColorBetween(Color.Cyan,Color.Magenta)
Box(
    Modifier
.fillMaxSize()
.drawBehind{
  drawRect(color)
}

)

In this version we use drawBehind instead of background
drawBehind takes the function instance that is called during the draw
phase of compose.

So only the draw will phase need to change when the color changes.

So require only draw phase need to recomposed and allowing compose to skip
both composition and layout phase.

Recoposition starts at he begining of any compositional function


5. Backward write concepts in compose

Very important concepts in jetpack compose.

Lets understand by using this code and what is the problem with this code.

Var  balance by remember{mutableStateOf(0)}
balance = 0
for (transaction in transactions){
      Row{
         balance += transaction
       Text(“Transaction :${transaction} Balance : ${balance}”)
}
}

Main thread of our application is much busier than expected.
We expect that main thread shoud be idle as our screen does not changing.

Composition is occuring on every frame and never seems to stop.


The problem turns out to be the line to update the balance.

This code violates the core assumption of compoose.

Compose assumes that once a value has been read, it will not changes untill after composition 
completes.

You should never write to value that has already been read in the compostion.

Writing the data that is alrady being read is what we call a backwards write.

And it violates the core assumption of compose. And might cause recomposition
to occur on every frame,



When the composition thinks it is out of date it will shedule a new composition for the next frame.

Better version of a code.

Va balance = remember(transaction){
  transaction.runningReduce{
       a,b ->a+b
}
}

for ((transaction,balance) in transaction.zip(blalnce)){
      Text(“Transaction:${transaction} Balance ${balance}”)
}  



State in compose


State is any value in an app that can change over time.

State should always be mutated outside the scope of a composable function or in side effects.
Composables can run frequently and in any order.

@Composable fun CarItem()

For to reusable CartItem() it should recieve recive a quantity from outside , it should not a private quantity .

It means quantity is not own by cartItem--> So cartItem should not mutate the quantity when it interacts with with user.
It should notify the caller to update its states.

Who is responsible for each item quantities.

State Hoisting--> it is a pattern to make it less statefull therefore more reusable in our app.

Stateless composable is a composable that does not hold any private state at all.


SideEffects --> Do non compose things in compose code.(network calls)


LaunchedEffects()
rememberCoroutineScope()
rememberUpdatedStae()

rememberUpdatedState is used when we want to keep an updated reference to a variable in a long-running side-effect without having the side-effect to restart on recomposition
DisposalEffect()
sideEffects()--> Called after every successfull recompostion.
ProduceStae()
derivedStateOf()









































