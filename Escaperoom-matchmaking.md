# Context
Currently the people in the Nerdland Discord track who has played which escape room in a Google sheet. Based on the tracking sheet they can then make an informed decision as to which escaperoom to play with which players.

The idea behind the matchmaking is to:
* move the tracking to the bot
* let the bot do the assignment of people to teams who play a certain escaperoom

# Overview
To implement this, the following items need to be implemented in the bot:
1. A system for tracking escaperooms played by Nerdland users.
1. Commands that enable users to log their escaperooms played.
1. Commands that enable user to see which escaperooms a specific user has player or which users have played a specific escaperoom
1. Commands that initiate and validate matchmaking based on the algorithm below

# Tracking
Tracking can be done by migrating the data currently held in the Google Sheet to a simple csv maintained by the bot (easy way to read in, alter, and 
write out using the pandas library if necessary).
Schema of this CSV would be: `user|tabletop|escaperoom1|escaperoom2|escaperoom3|...|...|...` where _escaperoom_ column names would depend on the configuration list below.

A configuration file will also need to be added to hold the available escaperooms and their associated emojis

Command _?Escape_ returns the user with a list of actions he/she can take:
* log played escaperoom
* list escaperooms by player
* list players by escaperoom
* initiate matchmaking

# logging
when the user chooses the option to log a played escaperoom, the following steps follow:
1. bot presents list of escaperooms (based on configuration file)
1. user chooses escaperoom played (Bob: through emoji reactions or through message, not sure of best approach here)
1. bot asks for confirmation
1. user confirms
1. bot increases count for user/escaperoom combination with 1

# listing 
## per user
When a user chooses to list the escaperooms by player, the following steps follow:
1. bot asks for username
1. user answers with username
1. bot replies with list of escaperooms played by chosen user and the number of plays

## per escaperoom
When a user chooses to list the players by escaperoom, the following steps follow:
1. bot presents list of escaperooms (similar to logging)
1. user chooses escaperoom
1. bot replies with list of players who played the escaperoom and the number of plays

# Matchmaking
When a user chooses to initiate a matchmaking, the following steps follow:
1. bot asks when game will start
1. user sets starttime
1. bot puts out a message asking people to register by reacting with an emoji
1. bot closes registration after 1 minute
1. bot checks if constraints on usernames are satisfied and reports back to user
1. bot asks (if group to large) to split into teams
1. user confirms or denies team split
1. bot calculates optimal Escaperoom assignment to teams and reports back to user (see algorithm)
1. user confirms
1. all participants get message from bot that escaperoom will start at chosen starttime and who they will be playing with

## Hard rules and contstraints
Minimum team size: XXX
Maximum team size: YYY

Bot should always prefer rooms that have already been played for smaller groups.
Bot should only use rooms that have not yet been played much for larger groups.
(large/small groups to be defined)

## Algorithm
### Group split logic
If the groups need to be split, the following logic will be followed to do so and balance them out.
```
Filter dataframe to only retain the data of the participants registered

aggregate per player the number of plays (sum all columns)

order by number of plays descending

#for balances assignment
step through list:
   assign user to group 1 on even steps, group 2 on uneven steps

#for experience based assignment
assign top half of list to group 1, bottom half to group 2
```


### Escaperoom selection logic
**_FOR SMALL GROUPS_**

```
Filter dataframe to only retain the data of the participants registered

aggregate for each escaperoom the number of participants who have played this escaperoom.

filter out escaperooms where number of participants == total number of participants in session
#assuming we don't want to play a room that everyone has already played

order escaperooms by number of participants who already played it descending.

iterate through escaperooms: 
    if escaperoom has participant who has plays > 3, discard escaperoom from list

choose first escaperoom in ordered list (this is the room with the most played but no participant has played it more than 3 times)
```

**_FOR LARGE GROUPS_**
```
Filter dataframe to only retain the data of the participants registered

aggregate for each escaperoom the number of participants who have played this escaperoom.

order escaperooms by number of participants who already played it ascending.

pick first escaperoom in ordered list
```