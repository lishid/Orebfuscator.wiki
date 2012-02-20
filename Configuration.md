# How to configure Orebfuscator to fit your needs

## Functional point of view

### Ore X-RAY

This plugin's main goal is to prevent ore x-ray. It does so by sending stone or fake ore in their place. This makes sure that players can only see ore when they are exposed to them.

Both engine mode 1 and 2 can be used to prevent this kind of hacking.

### Texture-pack/see-through X-RAY

There is one way to prevent this kind of hacking with the plugin.

By using EngineMode 1 and InitialRadius 0, all ore, exposed or not, will be hidden no matter what. They are only revealed when a player touch them. This ensure that any ore will show up as stone unless the player actually hits it.

The controversy here is that non-hacking players might have difficulty finding ore since they are changed to stone even if exposed. Server admins are to instruct players to 'hit' the stone, and ores around the said block will be revealed.

Using this kind of obfuscation, one should consider increasing the value of UpdateRadius (to 3 or even 4) in order to reveal more blocks on hit. Beware that doing so might slightly increase bandwidth and processor usage.

### [[ChunkScrambler]]

ChunkScrambler should always be enabled if you want to fully prevent x-ray hacking. It changes location of ores so that it's not possible for hackers to predict their location based on the seed of the world.

## Resource point of view

###