Notification in android

Above android oreo oro API level 26 it is little bit hard to create notifications beacuse for each notification we have to create channels.

What is channel in notificatons.
  Channel gives the users to fine control over the which notification category he wants to receive.

 Before android oreo user can disable the notification, which disables the whole app notifications.

//Create notification channel

    const val CHANNEL_ID_1 = "chnnelId1"
    const val CHANNEL_ID_2 = "chnnelId2"

    fun createNotificationChannel(application: Application){
        if(Build.VERSION.SDK_INT >= Build.VERSION_CODES.O){
            val channel1 = NotificationChannel(
                CHANNEL_ID_1,
                "channel 1",

                NotificationManager.IMPORTANCE_LOW
            )
            //channel1.setSound()
            val channel2 = NotificationChannel(
                CHANNEL_ID_2,

                "channel 2",
                NotificationManager.IMPORTANCE_HIGH
            )
            val manager = application.getSystemService(NotificationManager::class.java)
            manager.createNotificationChannel(channel1)
            manager.createNotificationChannel(channel2)
        }
    }


//Create notification

 fun createNotificationInChannelId2(context:Context){
        val notificationManager = NotificationManagerCompat.from(context)
        //creat intent  action when user click on notification
        val contentIntent = Intent(context,MainActivity::class.java)
        val pendingContentIntent = PendingIntent.getActivity(context,0,contentIntent,0)
        val actionIntent = Intent(context, receiver::class.java)
        val pendingActionIntent = PendingIntent.getBroadcast(context,0,actionIntent,PendingIntent.FLAG_UPDATE_CURRENT)
        val notification = NotificationCompat.Builder(context, CHANNEL_ID_2)
            .setSmallIcon(R.drawable.iron)
            .setContentTitle("Notificaton Title")
            .setContentText("notification 2 Content")
            .setAutoCancel(true)//auto cancel noti when clicked to noti
            .setContentIntent(pendingContentIntent)//when user click on noti
            .addAction(icon = R.drawable.joker,title = "Toast",pendingActionIntent)
            .build()
        notificationManager.notify(2,notification)

    }


