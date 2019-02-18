Two pieces will handle workflow:
Game Engine
Validation Engine

Player
* -> Dealer
* (Dealer is a player)
* Player
* number of cards
* value of hand
* chips
* wager
* position

Terminal events are events which end a player's turn.

Terminal Events:
*  Bust Terminal Event
*  Stay Terminal Event
*  ExGame Terminal Event
*  Stop Terminal Event

Hand Change event signals that player's hand has changed.