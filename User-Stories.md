## Ethan 
         Card 1: 
         - As a player, I want the scan, fire, and new game buttons disabled until all the ships are placed so that the game logic isn't broken.
         Conversation:
         - Implement an isShipPlaced() function in the front end. When displaying the game state, check to see if all the ships are placed before enabling buttons
         - Make sure only place and randomize buttons are available when all ships aren't placed
         Confirmation:
         - Check that place and randomize buttons are only available when ships aren't placed
         - Check that fire, scan, and new game buttons are only available when all ships are placed.

         Card 2: 
         - As a player, I want a central info box to display alerts so that intrusive HTML alerts don't ruin the flow of gameplay
         Conversation:
         - Put a text area in-between the two game-boards
         - Whenever a alert occurs, shade the text box yellow and display the message

         Confirmation:
         - Check that the alerts occur when somebody wins
         - Check that alerts occur when a scan is run
         - Check that alerts occur when invalid ship placement happens

## Hunter
         Card:
         - As a player, I don't want to be able to place ships on top of each other by accident

         Conversation:
         - Implement an alert when the user tries to place a ship that overlaps another ship
         - This will work in addition to the current error checking that doesn't allow ships to be place oob

         Confirmation:
         - Check ships aren't allowed to overlap
         - Check the ship isn't placed

## Francisco 
         Card: 
         - As a player, I want to have civilian ships that sink with one hit, so that the Battleship game is more interesting.
 
         Conversation:
         - create a civilian class that inherits from ship and is armor less and has no stealth
         - one hit should count as hitting every cell in that ship
         - clipper and dinghy are the only civilian ships in the game
 
         Confirmation:
         - check that one hit anywhere on a civilian ship sinks it
         - check that this function only happens to civilian ships


## Will
         Card: 
         - As a player, I want to be able to place military ships that evade scans so that the game is more interesting to play.
 
         Conversation:
         - Implement MilitaryShip class that inherits from ship and contains a stealth attribute
         - Scan should ignore military ships
         - Only battleship and submarine types are military ships

         Confirmation:
         - Check that the scan ignores military ships
         - Check that military ships require all cells to be hit in order to sink
