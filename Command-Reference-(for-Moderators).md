## Sessions
* `/start`: Starts an RP in a given channel.

You must supply the channel. The channel must be configured as a valid RP channel. You must supply at least one user/character combo. You can supply up to ten user/character combos for the turn order. 

Each RP session started with this command will receive a turn order post in the turn orders channel. Automated reminders start after the first person has posted a message and uses the `/next` command


* `/finish`: Finishes an ongoing RP session.

Use this command to finish an RP session. You must supply the channel for which session you want to finish it. Finishing a session will stop all automated reminders, remove any timestamps and the turn order post. It will also post a divider message in the rp channel.


* `/edit`: Edit the turn order of an ongoing RP.
  * `add`: Add a user with their character to an ongoing RP in a channel.
  * `remove`: Remove someone in the turn order of a channel. You only need to supply the channel and the bot will ask you which user you want to remove.
  * `set`: Manually set the current turn for anyone in the turn order. You need to supply the channel. Use `True` for the notify parameter if you want the person you set the current turn to to receive a notification and reminders. Use `False` if you just want to set the current turn without making any noise for anyone. (This is useful for example for fixing a busted turn order)

## Character Lists
* `/oc`: Manage Original Characters.
  * `add`: Add a new original character by supplying all required parameters. It will add the new entry to the OC list in the OC list channel.
  * `remove`: Remove an original character. You need to supply the game in which the OC is that you want to remove. The bot will then query you which character you want to remove.

* `/cc`: Manage Canon Characters.
  * `add`: Add a new canon character. If you say they are available, you cannot supply a claimer. If you say they are claimed or temporarily claimed, you must supply the claimer parameter. It will add the new entry to the Canon Character list in the Canon character list channel.
  * `remove`: Remove a canon character. You need to supply the game in which the character is that you want to remove. The bot will then query you which character you want to remove.
  * `assign`: Assign a canon character to someone. If you want to (re-)assign a (temporarily) claimed or available character to someone, use this command. You must supply the user and whether it is a temporary or full claim. The bot will then query you which character you want to assign to them.
  * `unassign`: Unassign a claim on a character. If someone doesn't want their canon character anymore (or leaves the server), use this command to make the character show up as available again.


## Questions of the Day
* `/qotdamin`: Manage the QOTD queue.
  * `show`: You can look at all currently queued QOTDs with this command. They are sorted in the order that they will be posted (oldest first).
  * `remove`: If someone added a duplicate question or something that doesn't make sense, use this command to remove it. The bot will query you which question you want to remove.
  * `edit`: If you want to fix a typo or grammar or anything else in a submitted question, use this command. You must supply the edited question. The bot will then query you which question you want to edit.
