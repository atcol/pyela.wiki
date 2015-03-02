# Introduction
This page contains some general notes on what is required for the implementation of proxy functionality in the Pyela Chat client.

# Information sent to the client upon regular login

This is the information required to set up the client to an initial working state. This is most likely the biggest challenge. Once this is implemented properly, all that is required is to forward all network messages to the connected client.

The following list is taken from the Kyrel project and may be out of date.
 * GET_YOUR_SIGILS
 * GET_ACTIVE_SPELL_LIST
 * NEW_MINUTE
 * SYNC_CLOCK (unused, no point in sending this)
 * YOU_ARE (client's actor id)
 * CHANGE_MAP (filename of the actor's current map)
 * HERE_YOUR_INVENTORY
 * HERE_YOUR_STATS
 * GET_KNOWLEDGE_LIST
 * LOG_IN_OK
 * GET_ACTIVE_CHANNELS
 * GET_ITEMS_COOLDOWN
 * ADD_NEW_ENHANCED_ACTOR (nearby actors)

This is currently tracked by Pyela or Pyela Chat:
 * NEW_MINUTE
 * YOU_ARE
 * CHANGE_MAP
 * GET_ACTIVE_CHANNELS
 * ADD_NEW_ENHANCED_ACTOR can be emulated by sending the SEND_ME_MY_ACTORS packet.