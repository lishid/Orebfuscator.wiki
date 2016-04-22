Integers:


	EngineMode:
	1 - Replace target blocks with stone.
	2 - Replace target blocks with a random block from RandomBlocks.
	
	
	InitialRadius:
	Radius to search for transparent blocks when the initial chunks are sent.
	Default: 1
	Recommended: less than 3
	
	UpdateRadius:
	This value determines how many blocks within a certain radius will be revealed when a block change.
	Triggered when block is hit, destroyed or changed.
	Default: 2
	Recommended: 2-5
	
	ProcessingThreads:
	Number of threads used to obfuscate chunks.
	Default: NumberOfCores-1
	Recommended: anything from 1 to NumberOfCores-1
	
	MaxLoadedCacheFiles:
	Number of files open for caching
	Default: 64
	
	ProximityHiderDistance:
	Distance used to show blocks hidden by ProximityHider
	Default: 8
	
	ProximityHiderID:
	Block ID used for ProximityHider
	Default: 0 (air)
	
	ProximityHiderEnd:
	ProximityHider will not affect blocks above this y coordinate
	Default: 255

	UseSpecialBlockForProximityHider:
	If true, ProximityHider will only use ProximityHiderID when hiding blocks. Otherwise, it will use the Engine Mode settings.
	Default: true
	
	AirGeneratorMaxChance:
	Chance that the AntiTexturePackAndFreecam feature generates an air block
	Default: 43
	
	OrebfuscatorPriority:
	Orebfuscator thread's priority, 0=LOW, 1=NORMAL, 2=HIGH
	Default: 0

	CompressionLevel:
	Threads sent to clients are compressed, 0=No Compression, 1=Minimal Compression, 9=Maximal Compression
	Default: 1
	Values: 0 - 9

Booleans:

	Enabled:
	Whether to run obfuscation engines or not
	
	UpdateThread:
	Use a separate thread to calculate the blocks to be sent for updates.
	
	UseCache:
	Use a caching system to reduce CPU load.
	
	UseProximityHider:
	Use [[ProximityHider]].
	
	UseSpecialBlockForProximityHider:
	Use the block ID from ProximityHiderID instead of from the Engine (stone for Engine 1 and random block for Engine 2).
	
	LoginNotification:
	Notifies OP and players with permissions that Orebfuscator is disabled for them.
	
	AntiTexturePackAndFreecam:
	Protection against x-ray texture packs and freecam.
	
	DarknessHideBlocks:
	Hide blocks from DarknessObfuscateBlocks when light level is 0
	
	UpdateOnDamage:
	Update nearby blocks when a block is damaged
	
	NoObfuscationForOps:
	Ops have permission to see the real world
	
	NoObfuscationForPermission:
	Permissions node owners have permission to see the real world
	

Lists:
	ObfuscateBlocks:
	Blocks to obfuscate. Put ores and chest here.
	
	RandomBlocks:
	Used when EngineMode is 2
	List of blocks used to randomly replace target blocks with when obfuscating.
	
	ProximityHiderBlocks:
	Blocks to hide for ProximityHider.
	
	DisabledWorlds:
	Worlds that shouldn't have obfuscation.