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

