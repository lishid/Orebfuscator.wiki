## Configuration Explanation

Integers:


EngineMode:
1 - Obfuscate with stone block
2 - Obfuscate with a random block from RandomBlocks


InitialRadius:
Radius to search for transparent blocks when the initial chunks are sent.
RECOMMENDED VALUE: 3 OR BELOW

UpdateRadius:
Radius of update to let player see ore, Used to expose obfuscated ore
Triggered when on block destroy, on block damage and on creeper explode



Booleans:

Enabled:
Whether to run obfuscation engines or not

DarknessHideBlocks:
Hide blocks from DarknessObfuscateBlocks when light level is 0

UpdateOnDamage:
Update nearby blocks when a block is damaged

UpdateOnExplosion:
Update nearby blocks when a creeper explode

NoObfuscationForPermission:
Permissions node owners have permission to see the real world

NoObfuscationForOps:
Ops have permission to see the real world

UpdateOnBreak:
Update nearby blocks when a block is broken



Lists:

ObfuscateBlocks:
Blocks to obfuscate. Put ores and chests here.

RandomBlocks:
Used when EngineMode is 2
List of blocks used to randomly replace ore/stone/chest/etc with when obfuscating.

DarknessObfuscateBlocks:
Blocks to obfuscate by darkness (light level of 0)
This is independant of ObfuscateBlocks.

LightEmissionBlocks:
Blocks that emits light.
This will be used for Darkness Obfuscated blocks to come back.

TransparentBlocks:
Blocks to be taken as transparent when checked.
Air (0) is taken into account automatically, no need to add it manually.

## Default Configuration:

`Integers:`
`    EngineMode: 2`
`    InitialRadius: 1`
`    UpdateRadius: 2`
`Booleans:`
`    Enabled: true`
`    UpdateOnPhysics: true`
`    DarknessHideBlocks: true`
`    UpdateOnDamage: true`
`    UpdateOnExplosion: true`
`    NoObfuscationForPermission: true`
`    NoObfuscationForOps: true`
`    UpdateOnBreak: true`
`Lists:`
`    ObfuscateBlocks:`
`    - 14`
`    - 15`
`    - 16`
`    - 21`
`    - 54`
`    - 56`
`    - 73`
`    - 74`
`    RandomBlocks:`
`    - 14`
`    - 15`
`    - 16`
`    - 21`
`    - 56`
`    - 73`
`    DarknessObfuscateBlocks:`
`    - 48`
`    - 52`
`    LightEmissionBlocks:`
`    - 10`
`    - 11`
`    - 50`
`    - 51`
`    - 62`
`    - 74`
`    - 76`
`    - 89`
`    - 90`
`    - 91`
`    - 94`
`    TransparentBlocks:`
`    - 6`
`    - 8`
`    - 9`
`    - 10`
`    - 11`
`    - 18`
`    - 20`
`    - 26`
`    - 27`
`    - 28`
`    - 30`
`    - 31`
`    - 32`
`    - 34`
`    - 37`
`    - 38`
`    - 39`
`    - 40`
`    - 44`
`    - 50`
`    - 51`
`    - 52`
`    - 53`
`    - 54`
`    - 55`
`    - 59`
`    - 63`
`    - 64`
`    - 65`
`    - 66`
`    - 67`
`    - 68`
`    - 69`
`    - 70`
`    - 71`
`    - 72`
`    - 75`
`    - 76`
`    - 77`
`    - 78`
`    - 79`
`    - 81`
`    - 83`
`    - 85`
`    - 90`
`    - 92`
`    - 93`
`    - 94`
`    - 96`
`    - 101`
`    - 102`
`    - 104`
`    - 105`
`    - 106`
`    - 107`
`    - 108`
`    - 109`
`    - 111`
`    - 113`
`    - 114`
`    - 115`