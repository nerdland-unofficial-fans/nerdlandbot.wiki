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
Schema of this CSV would be: `user|tabletop|escaperoom1|escaperoom2|escaperoom3|...|...|...`

# Commands
* `i_escaped <escaperoom>`: registers that someone played an escaperoom
* `who_escaped [escaperoom]`: lists the people that played an escaperoom
* `where_escaped [@-mention]`: lists the rooms played by someone
* `lets_escape [timeslot]`: plans a escaperoom for that day or reports when there is a game planned. Let's people register by adding reaction emoji
* `start_escape`: kicks off the matchmaking that provides the recommended groups and escaperooms to be played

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

Bot should always prefer rooms that have already been played by others for smaller groups.
Bot should only use rooms that have not yet been played much for larger groups.
(large/small groups to be defined)

## Naive basic logic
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
```
Calculate sum of plays per escaperoom over full list of users (1)

Filter dataframe to only retain the data of the participants registered
Calculate sum of plays per escaperoom over filtered datafame
Filter out escaperooms where sum of plays > 0

join result of (1) into dataframe

order escaperooms by number of plays from (1) descending.

choose first escaperoom in ordered list (this is a room that has not been played by the group but has the most plays by other participants)
```