In Android framwork four key component that need to be understand for to be truly effective app developers.
 They are:-
 Activity
 Services
 BroadCast Receivers
 Content Providers

 In this tutorial we will understand Content Providers 

 what is content providers
   Sharing and accessing application data using application data 
   Using content provider two different aap can read and write data source (SQL)

   Reason to use Content Providers.
     Allow many apps to access, use and modify a single data source securely, if you do not use content provider this data will be  just limited to your app.
     And when other apps using and accessing your data using content provider they are doing in managed and secure way
     Because content provider is a single class through which all the request will be made.


     Steps to access content provider
     1. Add read permission of your content provider in manifest file.
     2. Get the content resolver
      what is content resolver- There are many content providers in app like contact content provider, calandar content provider or alrams etc and my app is not the only app running in device there are other apps also using the content provider in parallel , managing what content provider to talking to which app and keeping all the data in sync -- to manage all things Content resolver comes into the picture

        using content resolver we can do crud operation 

        How content Resolver read data from other apps ->Using URI
          URI - Uniform Resource Identifier
          uri encode the location of exact piece of data in your data.
          content://com.example.udacity.droidtermsexample/terms

          the first part-- content://------>content provider prefix standard way to start uri's in android app
          the second part-- com.example.udacity.droidtermsexample -->critically important part of URI which specify which content provider to use, it is called content Authority of the URI. From this content provider knows which content provider to actually communicate with.

          the third part-->terms it is a string that identifies exactly what data in the content provider that you are interested in accessing


          content://com.example.udacity.droidtermsexample/terms/#
           -- Uri end with path terms and having any no appened in path eg:-content://com.example.udacity.droidtermsexample/terms/2

           content://com.example.udacity.droidtermsexample/terms/*
            any string after terms/ 

            URI mathcer-- determines what kind of uri the content provider receives and map the uri to integer constant.
            














   

