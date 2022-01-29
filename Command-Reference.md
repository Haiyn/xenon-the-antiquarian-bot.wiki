## Sessions
* `/start`: Starts an RP in a given channel.

You must supply the channel. The channel must be configured as a valid RP channel. You must supply at least one user/character combo. You can supply up to ten user/character combos for the turn order. 

Each RP session started with this command will receive a turn order post in the turn orders channel. Automated reminders start after the first person has posted a message and uses the `/next` command


* `/next`: Advances your turn in an RP.

Use this command either in the channel where you want to advance your turn or anywhere else if you supply the channel. You can also add an optional message for the next person in the turn order.


* `/finish`: Finishes an ongoing RP session.

Use this command to finish an RP session. You must supply the channel for which session you want to finish it. Finishing a session will stop all automated reminders, remove any timestamps and the turn order post. It will also post a divider message in the rp channel.



## Hiatus
* `/hiatus create`: Creates a hiatus for yourself.

With this command you can create a hiatus for yourself. You must supply a reason. An end date on which it automatically expires ('until') is optional. When you have an active hiatus you will receive extra time to reply after the first automated reminder. This command will create a hiatus alert in the hiatus alert channel.


* `/hiatus edit`: Edit an existing hiatus.

If you want to you extend, shorten or add a date to your active hiatus, you can do it via this command.


* `/hiatus end`: Manually end your hiatus.

If you want to end your hiatus, use this command. You will receive a "welcome back" message that informs you if you have any open replies in RPs. If the reply is overdue, it will be marked as such in the welcome back message.


