Configuring the mor1kx core can be a daunting task.  The below is an attempt to explain how each parameter can be configure, what the configuration a does and why you might want to use it.

|Parameter|Description|Default|Values|Usage?|
|---------|-----------|-------|------|------|
|FEATURE_DEBUGUNIT|Enables hardware breakpoints and advanced debug unit interface|`NONE`|`ENABLED` `NONE`|OpenOCD|
|FEATURE_CMOV|Enables the `l.cmov` instruction|`ENABLED`|`ENABLED` `NONE`| |
|FEATURE_ADDC|Enables the 'l.addc` instruction|`ENABLED`|`ENABLED` `NONE`| |
|FEATURE_SRA|Enables the 'l.dra` instruction|`ENABLED`|`ENABLED` `NONE`| |
|FEATURE_ROR|Enables the 'l.ror` instruction|`NONE`|`ENABLED` `NONE`| |
|FEATURE_EXT|Enables the 'l.ext` instruction|`NONE`|`ENABLED` `NONE`| |
|FEATURE_FFL1|Enables the 'l.ffl1` instruction|`ENABLED`|`ENABLED` `NONE`|Linux|
|FEATURE_ATOMIC|Enables the 'l.lwa` and `l.swa` instructions|`ENABLED`|`ENABLED` `NONE`|Linux SMP|

<pre>
        /* hardware breakpoints and debug unit interface for OpenOCD, REQUIRED.  */
        .FEATURE_DEBUGUNIT              ("ENABLED"),

        /* Support for the CMOV instruction, not needed, not used in kernel.  */
        .FEATURE_CMOV                   ("ENABLED"),

        /* Enables cache line snoop and coreid registers, RECOMMENDED.  */
        .FEATURE_MULTICORE              ("ENABLED"),

        /* Enables "traceport" debugging for Verilator we use DEBUG UNIT, not needed.  */
        .FEATURE_TRACEPORT_EXEC         ("ENABLED"),

        /* ICACHE Nice to have, but not required.  */
        .FEATURE_INSTRUCTIONCACHE       ("ENABLED"),
        /* Default cache changes, not sure of background but I recommend
           going with these.  */
        .OPTION_ICACHE_BLOCK_WIDTH      (5),
        .OPTION_ICACHE_SET_WIDTH        (7),
        .OPTION_ICACHE_WAYS             (1),
        .OPTION_ICACHE_LIMIT_WIDTH      (32),

        /* MMUs are REQUIRED. */
        .FEATURE_IMMU                   ("ENABLED"),
        .FEATURE_DMMU                   ("ENABLED"),

        /* DACACHE is Nice to have, but not required.  I saw some bugs in
           this when testing multicore so I disabled it actually!  */
        .FEATURE_DATACACHE              ("ENABLED"),
        /* Again not sure why these are different then defaults.  But I
           recommend going with these sizes.  */
        .OPTION_DCACHE_BLOCK_WIDTH      (5),
        .OPTION_DCACHE_SET_WIDTH        (7),
        .OPTION_DCACHE_WAYS             (1),
        .OPTION_DCACHE_LIMIT_WIDTH      (31),

        /* Control the bus interface,  most openrisc stuff usese wishbone
           but you can use what you like.  */
        .IBUS_WB_TYPE                   ("B3_REGISTERED_FEEDBACK"),
        .DBUS_WB_TYPE                   ("B3_REGISTERED_FEEDBACK"),
        /* The core implementation Cappuccino supports MMU etc, use this
           one. REQUIRED.  */
        .OPTION_CPU0                    ("CAPPUCCINO"),
        /* For the kernel this is needed, but I know you have patches to
           fix this.  */
        .OPTION_RESET_PC                (32'h00000100)
</pre>