## Global Settings

### Integers
|Key|Description|Default Value
|---|---|---|
|EngineMode|1 - Replace target blocks with specified block<br>2 - Replace target blocks with a random block|2
|MaxLoadedCacheFiles|Number of files open for caching|64
|DeleteCacheFilesAfterDays|Number of days of "inactivity" of cache file after which it will be automatically deleted.<br>When specified 0 then feature is disabled|0
|InitialRadius|Radius to search for transparent blocks when the initial chunks are sent. Recommended to set value less than 3.|1
|UpdateRadius|This value determines how many blocks within a certain radius will be revealed when a block change.<br>Triggered when block is hit, destroyed or changed. Recommended to set value less than 4.|2

### Boolean
|Key|Description|Default Value
|---|---|---|
|Enabled|Whether to run obfuscation engines or not|true
|UseCache|Use a caching system to reduce CPU load.|true
|UpdateOnDamage|Update nearby blocks when a block is damaged|true
|NoObfuscationForOps|Ops have permission to see the real world|false
|NoObfuscationForPermission|Permissions node owners have permission to see the real world|false
|NoObfuscationForMetadata|When it has True value then players with tag specified in NoObfuscationForMetadataTagName see non-obuscated world.<br>Useful for NPC players (for example in Citizens plugin)|true
|LoginNotification|Notifies OP and players with permissions that Orebfuscator is disabled for them.|true

### Lists
|Key|Description|Default Value
|---|---|---|
|TransparentBlocks|Custom list of blocks which should be considered as transparent.|
|NonTransparentBlocks|Custom list of blocks which should be considered as non-transparent.

### Strings
|Key|Description|Default Value
|---|---|---|
|CacheLocation|Relative path to the folder where cache files will be stored.|orebfuscator_cache
|NoObfuscationForMetadataTagName|Look at NoObfuscationForMetadata description for details|NPC