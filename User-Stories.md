Welcome to the group19_project1 wiki!

# Sprint #1 User Stories: #

1.

**Card:**
As a player I want to fire so I can shoot my opponent.

**Conversation:** 
"How many times can the player fire?"

"The player should only be able to fire one shot per round"

"Where can the player fire?"

"Any location on the grid they have not already fired at"

"What happens if a player fires at the same spot twice?"

"They should loose their turn or be forced to choose another location to fire at."

**Confirmation:**
The user should receive a response when firing. The user should not be able to fire more than once per round. The user should not be able to fire at the same spot twice (Clarification: if the user fires at the same spot twice the AI will not fire and the shot will not be recorded again).

2.

**Card:**
As a player I want to be able to place my ships so I can strategize against my opponent. 

**Conversation:**
"Should the user be able to place the ships wherever they want?"

"The user should be able to place the ships in any location, as long as they are not overlapping, are only placed horizontally or vertically, and don't go off the edge of the board."

"Should the user be able to select which ships they place?"

"The order that the ships are placed should be predetermined, and the user just has to decide where each one goes."

**Confirmation:**

The user should be able to select a location to place a ship, and it shouldn't work if the user tries to place the ship diagonally or off the edge. It should also not work if the user tries to place the ship anywhere it would overlap an already placed ship. 

3.

**Card:**
As a user, I would like an AI opponent so that another human being is not required in order to play the game.

**Conversation:**
"Will this be a smart AI?"

"It will have a small amount of logic built into its decisions, but it won't be as smart as most humans"

"Will facing an AI be the default option?"

"Yes, the server will assume that you are trying to play with an AI"

"Who will have the first move?"

"The User shall always more first"

"How will the ships be placed?"

"The AI will randomly place their ships into valid locations"

**Confirmation:**
After a user declares a position to fire upon, they will receive back the result of that hit as well as the AI's move and result.  The AI shouldn't perform any moves that the user would not be able to do.


4.

**Card:**

As a user, I would like to when the game is over so that I know when the game is complete.


**Conversation:**

"How will I know when the game is over?"

"The application will determine when either players fleet has been depleted, which in turn determines that the game is over."


"Will I know which one of the players won the game?"

"Yes, once a fleet has been terminated, the game will evaluate who has more remaining ships, which will be the winner of the match. "


"Is there ever the possibility of a tie?"

"No, because of the turn based nature of the game of battleship, one person will always destroy a fleet first. "


**Confirmation:**

The game will end once a fleet has been terminated. In order to determine a winner the application will evaluate who has more ships left, once one of the players has 0 remaining ships. Because it is a turn based game, there will never be a tie. 

