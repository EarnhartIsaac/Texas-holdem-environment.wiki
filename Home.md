Welcome to the Texas-holdem-environment wiki!

### Below is a list of methods to utilize the tools

#### The poker table constructor 
*PokerTable(number of players, amount of chips, ante=0, big blind=0, small blind=0)*

A straight forward initialization of a texas holden table and its variables

#### start_round
*start_round() -> bool*

When a round has gone by the pokertable will stop play and another round can be started
with a simple call of the start_round method. start_round must also be called to start the
first round after a PokerTable object has been instantiated

#### take_action
*take_action(player_id, action, bet=0) -> int*

To have a player perform an action the take_action method is called and the game automatically
continues to the next turn.

**player_id** := an integer in [0,number of players) that is unique to the player, assign these in whatever order you wish

**action**    := an integer 0 or 1. 0 for folding, 1 for any kind of betting including calls, checks, raises, and initial bets

**bet**       := an integer for the number of chips to add to bet, disregarded if the action is folding

invalid calls will default to certain actions i.e.

if the players must add in 20 chips to bet, but uses action=1 and bet=0 the user will still bet 20 chips, and if the user does not
have 20 chips they will go all in.

if a player uses action=1 with an added bet that is larger than what they have they will also go all in.

#### Environment getters
 





