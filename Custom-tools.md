In ModPE there is no capabilities to create a tool. Fortunately, there are workarounds you can use anyway! This page has examples of custom tools. Currently there is no custom bow, however I may be able to do this in future.  

**## Custom sword**  

`
var yourSwordId = 4000;
var yourSwordDamage = 3; //Bear in mind that this is in half-hearts and would be 4 as the attack does 1 damage by default.

function newLevel() {
  ModPE.setItem(yourSwordId, "stick", 0, "Jab Stick");
}

function attackHook(attacker, victim) {
  if(attacker==Player.getEntity()&&Player.getCarriedItem()==yourSwordId) {
    Entity.setHealth(victim, Entity.getHealth(victim)-yourSwordDamage);
  }
}
`

**## Custom tool**  
This can work with any tool (pickaxe, axe, shovel)  

In this example I make a pickaxe.  
`
var yourToolId = 3999;

//Put into oldDestroyTimes the block id and its destroy time in the format of [id, time]. Find destroy times on this page: http://minecraft.gamepedia.com/Breaking#Blocks_by_hardness - look at hardness.
var oldDestroyTimes = [[1, 1.5]];

//Put into newDestroyTimes the block id and the desired time you want in the same format as oldDestroyTimes'.
var newDestroyTimes = [[1, 0.1]];
//In this case I said that my pickaxe can only destroy stone extremely fast. This workaround allows you to choose any block you want - so I could have dirt as one if I wanted.

var changedDestroyTimes = false;

function newLevel() {
  ModPE.setItem(yourToolId, "blaze_rod", 0, "Stone Roaster");
}

function modTick() {
  if(Player.getCarriedItem()==yourToolId&&changedDestroyTimes==false) {
    for(var i = 0; i < newDestroyTimes.length; i++) {
      Block.setDestroyTime(newDestroyTimes[i][0], newDestroyTimes[i][1]);
    }
  } else if(Player.getCarriedItem()!=yourToolId&&changedDestroyTimes==true) {
    for(var i = 0; i < oldDestroyTimes.length; i++) {
      Block.setDestroyTime(oldDestroyTimes[i][0], oldDestroyTimes[i][1]);
    }
  }
}
`

**Bows may be added in future.**