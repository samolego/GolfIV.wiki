# GolfIV

A Fabric anticheat.


## Current checks
* Survival
   * `yesFall` - re-enables `NoFall` damage and checks for `Jesus` hack
   * `noFly` - disables flying (flight, boatfly) - still experimental
   * `spped` - not yet in config, but disables speed hacks
* Creative
    * `preventStrangeCreativeItems` - prevents players in creative from getting NBT items (via hacked client or saved toolbars)

Currently players are kicked out if they are detected for hacking. This will probably change in the future.