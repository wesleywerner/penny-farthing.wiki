
# Structure

Each card game is a single `.js` file inside the `/rules` directory. The script declares a object with a name, and a few other required functions, and then calls on the Controller to register the game rule.

We wrap our script in a closure to prevent littering the namespace.

````
/**
 * A rules object that defines the layout of our game, how cards are dealt and win conditions.
 *
 */

;(function(){
  
  var template = { name: 'template' };
  
  template.requestLayout = function() {
    // Requested by the view when the game is started.
  };
  
  template.requestRulesWording = function() {
    // Requested when the player opens the game rules help page.
  };
  
  template.requestDeal = function(dealer, cards) {    
    // Called when a new game is dealt.
  };
  
  template.allowDragEvent = function(dragged) {
    // Determines if dragging one or more cards is allowed.
  };
    
  template.dropEvent = function(dragged, dropped) {
    // After one or more cards are dropped by the user.
  };

  template.setup = function() {
    // Called by the controller once the playfield has been set up.
  };
  
  // Register our game with the engine. It will show up in the games list.
  game.controller.registerGame(template);

})();
````