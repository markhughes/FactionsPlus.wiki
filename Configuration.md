# Configuration

The default configuration is well documented. Please read the comments for information. 


jails:

    # Should jails be enabled?
    enabled: false
    
    # Warm up time for the jail command (in seconds)
    warmup: 5
    
    # How long (in minutes) a player must be jailed for before they can be released.
    minimumSentence: 3
    

warps:

    # Should warps be enabled?
    enabled: false
    
    # Check the enemies (counted in blocks) in a distance and disallow using a warp if they're near by
    distanceCheckForEnemies: 12.0
    
    # Time (in seconds) before a player is teleported. Recommended minimum 6 seconds.
    warmUp: 6
    

rules:

    # Should rules be enabled?
    enabled: false
    
    # Maximum rules per faction
    max: 10
    

commandblock:

    # Radius to check for enemy players to block a command
    inRadiusOf: 4.0
    
    # Commands to block (seperate with space and comma)
    commands: 
    
    