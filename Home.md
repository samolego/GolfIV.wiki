# GolfIV

A Fabric anticheat.


## Current checks
* Survival
   * `yesFall` - re-enables `NoFall` damage and checks for `Jesus` hack.
   * `noFly` - detects flying (flight, boatfly) - still experimental.
   * `noSpeed` - detects speed hacks.
   * `antiTimer` - **BAD** timer check. Don't use it. You've been warned!
   * `preventElytraHacks` - prevents some *elytra control* hacks, still messy.
* Creative
    * `preventStrangeCreativeItems` - prevents players in creative from getting NBT items (via hacked client or saved toolbars)

~~Currently players are kicked out if they are detected for hacking. This will probably change in the future.~~