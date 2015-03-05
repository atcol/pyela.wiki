# Pyela Chat TODO-list 
## Before you start
To ensure that there aren't multiple persons working on the same TODO-item, please create an issue for the item with yourself as the owner and add a reference next to the item in the list below (or ask someone do it for you if you don't have the necessary permissions).
## 0.5 release
  * ~~Put bot-related code into src/bots and remove from pyela core~~
  * ~~Graphical cleanup, see issue #9~~
    * ~~Examples: The chat area needs borders and the send button looks horrible~~
  * ~~ctrl+q to quit? Done!~~
  * ~~Enter to log in in the login window, currently you have to press the button with the mouse to log in~~
  * ~~Active chat channel handling~~
    * ~~The active channel is the one you talk in when you say @hi~~
    * ~~The message SET_ACTIVE_CHANNEL is used to notify the server of this, see chat.c:166 in the official client source for more details~~
    * ~~The active channel should be the one that is selected in the channel list~~
    * This is done, but the current implementation needs a review
  * ~~Add an event handler for LOG_IN_OK to properly detect successful logins?~~
    * ~~This allows us to display errors for failed logins in the login popup instead of in the main window which usually is in the background while logging in.~~
    * ~~Solved by handling LOG_IN_NOT_OK and YOU_DONT_EXIST~~
  * ~~Create a popup dialog when wrong login credentials are entered instead of displaying the error message in the chat window in the background~~
  * ~~Convert special characters in the input text to EL's own character map before sending it to the server~~
    * Done, but requires some testing
  * ~~Add support for CHAT_POPUP and CHAT_MODPM messages.~~

## 0.6 release
  * ~~Split chat/gui/chat.py into more files, similar to bots/~~
  * ~~Proper coloured text handling~~
    * This requires some more parsing of input text, but should be relatively easy to do
  * ~~'//' handling to reply to the last person who messaged you~~
  * ~~Ingame clock~~
    * Currently done by a digital clock. Perhaps a graphical one can be added as well?
  * Settings dialog:
    * Log chat
    * Where to store logs
    * etc.
  * Options XML (or ini) file to save the settings
  * AFK feature, including auto-reply to PMs
  * Configurable sound on PMs, name mentioned, etc.
  * Basic command entry support (#ping, #loc)

## 0.7 release
  * About dialog
  * Configurable server list instead of manual server address and port selection
  * Translatable GUI using gettext?
  * Make it more obvious that the minimap can be zoomed. Some sort of graphical indicator showing the zoom level.

## 0.8 release 
  * Local proxy support?

## Nice-to-have 
  * Text names for channels that have a name
    * Channel 3 is "Market", for example
    * Should be stored in an XML file or something like that
  * ~~Names of objects on the radar on mouseover~~
    * ~~This may require a lot of work~~
    * This can be improved by not using the GTK tooltips, but it may not be necessary
  * List of nearby characters/NPCs/animals?
  * Chat log
  * Feature to remember username/password
  * Display emotes as text, e.g. `*`Placid waves`*`
  * Load the ingame tab maps for the minimap

## List of configuration options
  * Auto-AFK time
  * AFK-autoreply and message
  * Sound on new message
  * Logging (and where to store logs?)
  * Default server and port