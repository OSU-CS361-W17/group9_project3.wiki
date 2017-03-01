## Ethan 
         Card:

         Conversation:
         
         Confirmation:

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
 
         Conversation:

         Confirmation:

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
